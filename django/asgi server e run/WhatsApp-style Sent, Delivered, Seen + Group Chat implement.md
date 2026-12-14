# Django Channels + Next.js: WhatsApp-style Sent, Delivered, Seen ও Group Chat

আমরা আগের Django REST Framework + SimpleJWT + Django Channels + Redis architecture-এর ওপর ভিত্তি করে একটি reusable chat system তৈরি করব। এতে থাকবে:

1. Sent — মেসেজ server/database-এ সফলভাবে save হয়েছে।
2. Delivered — recipient-এর অন্তত একটি active device/socket মেসেজটি receive করেছে।
3. Seen — recipient conversation খুলে মেসেজটি read করেছে।
4. Group Chat — একাধিক member, group permission, message delivery ও read receipt।
5. Offline support — user offline থাকলেও message database-এ থাকবে; reconnect করলে history পাবে।
6. Multi-device support — একজন user-এর একাধিক device থাকলে সব active device-এ delivery/read state sync হবে।

প্রথমে একটি গুরুত্বপূর্ণ পার্থক্য: WhatsApp-এর মতো status বানাতে শুধু WebSocket broadcast যথেষ্ট নয়। প্রতিটি message-এর database state, recipient-specific delivery receipt এবং read receipt রাখতে হবে। Redis শুধু real-time event পাঠাবে; স্থায়ী data থাকবে database-এ।

## 1. Message status কীভাবে কাজ করবে

Sent

Server message save করেছে

Message database-এ persist হওয়ার পর sender-কে ACK পাঠানো হবে।

Delivered

Recipient-এর device message receive করেছে

Recipient-এর active WebSocket connection message receive করার পর delivery receipt তৈরি হবে।

Seen

Recipient conversation-এ message read করেছে

Conversation active/open অবস্থায় message দৃশ্যমান হলে read receipt তৈরি হবে। শুধু socket receive করলেই Seen হবে না।

Group chat-এ status একজনের জন্য নয়, প্রতিটি recipient-এর জন্য আলাদা হবে। উদাহরণ:

| Member | Delivered | Seen   |
| ------ | --------- | ------ |
| User A | Sender    | Sender |
| User B | Yes       | Yes    |
| User C | Yes       | No     |
| User D | No        | No     |

এখানে group message-এর aggregate status হবে: সবাই Seen না করা পর্যন্ত পুরো group-এর জন্য Seen হবে না।

## 2. Project structure

```
backend/
├── config/
│   ├── settings.py
│   ├── asgi.py
│   └── urls.py
├── chat/
│   ├── models.py
│   ├── serializers.py
│   ├── services.py
│   ├── consumers.py
│   ├── routing.py
│   ├── permissions.py
│   ├── views.py
│   └── urls.py
└── manage.py

frontend/
├── app/
│   └── chat/[roomId]/page.jsx
├── hooks/
│   └── useChatSocket.js
└── components/
    └── ChatWindow.jsx
```

এই implementation-এ আমরা আগের `ChatRoom` ও `ChatParticipant` design ব্যবহার করব। যদি আপনার project-এ একই নামে model আগে থেকেই থাকে, duplicate model তৈরি করবেন না—existing model-এর সঙ্গে field ও relation মিলিয়ে নেবেন।

## 3. Backend setup

প্রথমে package install করুন:

```
pip install channels channels-redis daphne djangorestframework
```

Redis চালু রাখুন। Local development-এ Docker ব্যবহার করলে:

```
docker run -d \
  --name chat-redis \
  -p 6379:6379 \
  redis:7-alpine
```

`settings.py`-এ:

```
INSTALLED_APPS = [    "daphne",    "channels",    "rest_framework",    "chat",    # আপনার অন্য apps]ASGI_APPLICATION = "config.asgi.application"CHANNEL_LAYERS = {    "default": {        "BACKEND": "channels_redis.core.RedisChannelLayer",        "CONFIG": {            "hosts": [("127.0.0.1", 6379)],        },    },}
```

Production-এ Redis host, password ও TLS configuration environment variable থেকে নেবেন। Redis public internet-এ expose করবেন না।

## 4. Database models

`chat/models.py`

এখানে চারটি model থাকবে:

- `ChatRoom`: direct অথবা group conversation।
- `ChatParticipant`: room-এর member।
- `ChatMessage`: message content ও sender।
- `MessageReceipt`: প্রতিটি recipient-এর জন্য delivered ও seen timestamp।

```
import uuidfrom django.conf import settingsfrom django.db import modelsclass ChatRoom(models.Model):    DIRECT = "direct"    GROUP = "group"    ROOM_TYPES = [        (DIRECT, "Direct"),        (GROUP, "Group"),    ]    id = models.UUIDField(        primary_key=True,        default=uuid.uuid4,        editable=False,    )    room_type = models.CharField(        max_length=10,        choices=ROOM_TYPES,        default=DIRECT,    )    name = models.CharField(max_length=150, blank=True)    is_active = models.BooleanField(default=True)    created_at = models.DateTimeField(auto_now_add=True)class ChatParticipant(models.Model):    room = models.ForeignKey(        ChatRoom,        on_delete=models.CASCADE,        related_name="participants",    )
```

এখন migration:

```
python manage.py makemigrations chat
python manage.py migrate
```

কেন `MessageReceipt` আলাদা model?

ধরুন একটি group-এ ৫ জন member আছে। Sender ছাড়া বাকি ৪ জনের প্রত্যেকের জন্য একটি করে receipt তৈরি হবে। ফলে আমরা জানতে পারব কে message পেয়েছে এবং কে পড়েছে। একটি message-এর status একটিমাত্র Boolean field দিয়ে group chat-এ সঠিকভাবে বোঝানো যাবে না।

`client_message_id` দিয়ে frontend retry করলে একই message duplicate হওয়ার ঝুঁকি কমে। একই room ও sender-এর জন্য একই client ID আবার এলে database constraint duplicate আটকাবে।

## 5. Message ও receipt service

`chat/services.py`

Database operation-গুলো consumer থেকে আলাদা রাখব, যাতে REST API বা অন্য background task থেকেও reuse করা যায়।

```
import uuidfrom django.contrib.auth import get_user_modelfrom django.db import IntegrityError, transactionfrom django.utils import timezonefrom .models import (    ChatRoom,    ChatParticipant,    ChatMessage,    MessageReceipt,)User = get_user_model()def user_can_access_room(room_id, user_id):    return ChatParticipant.objects.filter(        room_id=room_id,        user_id=user_id,        is_active=True,        room__is_active=True,    ).exists()@transaction.atomicdef create_message(room_id, sender_id, content, client_message_id):    participant = ChatParticipant.objects.select_related("room").filter(        room_id=room_id,        user_id=sender_id,        is_active=True,        room__is_active=True,    ).first()    if not participant:        raise PermissionError("You are not a member of this room.")
```

একটি গুরুত্বপূর্ণ বিষয়: `create_message()`-এ message save এবং recipient receipt তৈরি একই transaction-এ হচ্ছে। ফলে message তৈরি হয়ে receipt তৈরি না হওয়ার মতো partial state এড়ানো যায়।

Production-এ concurrent retry-এর ক্ষেত্রেও unique constraint-এর `IntegrityError` handle করতে হবে। এখানে client ID একই রেখে retry করা হচ্ছে—frontend প্রতিবার নতুন ID তৈরি করবে না।

## 6. WebSocket Consumer

এখন real-time communication তৈরি করব।

`chat/consumers.py`

Client থেকে আমরা এই event-গুলো নেব:

| Event          | কাজ                                   |
| -------------- | ------------------------------------- |
| `send_message` | নতুন message পাঠানো                   |
| `delivered`    | message receive হওয়ার ACK             |
| `seen`         | conversation-এ message read হওয়ার ACK |

Server থেকে পাঠাব:

| Event            | কাজ                            |
| ---------------- | ------------------------------ |
| `chat_message`   | নতুন message                   |
| `receipt_update` | delivered/seen update          |
| `error`          | validation বা permission error |

```
import jsonimport uuidfrom channels.generic.websocket import AsyncJsonWebsocketConsumerfrom channels.db import database_sync_to_asyncfrom .services import (    user_can_access_room,    create_message,    mark_message_delivered,    mark_messages_seen,)class ChatConsumer(AsyncJsonWebsocketConsumer):    async def connect(self):        self.user = self.scope["user"]        self.room_id = self.scope["url_route"]["kwargs"]["room_id"]        if not self.user.is_authenticated:            await self.close(code=4401)            return        allowed = await database_sync_to_async(            user_can_access_room        )(self.room_id, self.user.id)        if not allowed:            await self.close(code=4403)            return        self.room_group_name = f"chat_{self.room_id.hex}"        await self.channel_layer.group_add(            self.room_group_name,
```

এখানে status-এর অর্থ খুব গুরুত্বপূর্ণ:

- `sent`: server message database-এ save করেছে।
- `delivered`: recipient-এর browser/app message receive করার পর ACK পাঠিয়েছে।
- `seen`: recipient conversation-এ message read করেছে।

এখানে `delivered` মানে user message পড়েছে এমন নয়। আর recipient-এর সব device-এ delivery হয়েছে—এমন নিশ্চয়তাও এই basic implementation দেয় না; এটি অন্তত একটি device থেকে ACK পেয়েছে বোঝায়।

## 7. WebSocket routing ও ASGI

`chat/routing.py`

```
from django.urls import pathfrom .consumers import ChatConsumerwebsocket_urlpatterns = [    path(        "ws/chat/<uuid:room_id>/",        ChatConsumer.as_asgi(),    ),]
```

`config/asgi.py`-এ আগের JWT cookie middleware ব্যবহার করুন:

```
import osfrom django.core.asgi import get_asgi_applicationfrom channels.routing import ProtocolTypeRouter, URLRouterfrom channels.security.websocket import AllowedHostsOriginValidatoros.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings")django_asgi_app = get_asgi_application()from chat.routing import websocket_urlpatternsfrom config.middleware import JWTAuthMiddlewareapplication = ProtocolTypeRouter({    "http": django_asgi_app,    "websocket": AllowedHostsOriginValidator(        JWTAuthMiddleware(            URLRouter(websocket_urlpatterns)        )    ),})
```

`JWTAuthMiddleware` আপনার আগের project-এর middleware-ই হবে। এটি HttpOnly `access_token` cookie থেকে JWT validate করবে। WebSocket URL-এর query string-এ access token পাঠাবেন না।

## 8. Group Chat তৈরি ও member management

Group তৈরি এবং member add/remove WebSocket দিয়ে নয়, authenticated REST API দিয়ে করবেন। কারণ group membership একটি permission-sensitive operation।

`chat/views.py`-এ basic group creation:

```
from django.contrib.auth import get_user_modelfrom django.db import transactionfrom rest_framework.views import APIViewfrom rest_framework.response import Responsefrom rest_framework.permissions import IsAuthenticatedfrom rest_framework import statusfrom .models import ChatRoom, ChatParticipantUser = get_user_model()class CreateGroupView(APIView):    permission_classes = [IsAuthenticated]    def post(self, request):        name = request.data.get("name", "").strip()        member_ids = request.data.get("member_ids", [])        if not name:            return Response(                {"error": "Group name is required."},                status=status.HTTP_400_BAD_REQUEST,            )        if not isinstance(member_ids, list) or len(member_ids) > 200:            return Response(                {"error": "Invalid member list."},                status=status.HTTP_400_BAD_REQUEST,            )        # Request user-কে group-এর member হিসেবে যুক্ত করব।        all_member_ids = set(member_ids)        all_member_ids.add(request.user.id)
```

এটি group creation-এর basic version। পরবর্তী production endpoint-গুলোতে আলাদা permission check যোগ করবেন:

- Add member: শুধু group admin।
- Remove member: admin অথবা নিজের membership leave করার অনুমতি।
- Rename group: admin only।
- Group deactivate/delete: admin only।
- Member remove হলে সেই user-এর পরবর্তী WebSocket event ও history access বন্ধ করতে হবে।

`chat/urls.py`

```
from django.urls import pathfrom .views import CreateGroupViewurlpatterns = [    path("groups/", CreateGroupView.as_view(), name="create-group"),]
```

`config/urls.py`:

```
from django.urls import path, includeurlpatterns = [    path("api/chat/", include("chat.urls")),]
```

Group তৈরি করার request:

```
POST /api/chat/groups/
Authorization: Bearer YOUR_ACCESS_TOKEN
Content-Type: application/json
```

```
{
  "name": "Project Team",
  "member_ids": [2, 3, 4]
}
```

Response থেকে `room_id` নিয়ে সবাই একই WebSocket room-এ connect করবে।

## 9. Message history ও status API

WebSocket disconnect হলে frontend REST API থেকে পুরোনো message আনবে। শুধু WebSocket event-এর ওপর নির্ভর করলে offline অবস্থায় পাঠানো message দেখা যাবে না।

`chat/serializers.py`

```
from rest_framework import serializersfrom .models import ChatMessageclass ChatMessageSerializer(serializers.ModelSerializer):    sender_name = serializers.CharField(        source="sender.get_username",        read_only=True,    )    receipts = serializers.SerializerMethodField()    class Meta:        model = ChatMessage        fields = [            "id",            "room",            "sender",            "sender_name",            "content",            "created_at",            "receipts",        ]    def get_receipts(self, message):        return [            {                "user_id": receipt.user_id,                "delivered_at": (                    receipt.delivered_at.isoformat()                    if receipt.delivered_at else None                ),                "seen_at": (                    receipt.seen_at.isoformat()                    if receipt.seen_at else None                ),
```

`chat/views.py`-এ history endpoint যোগ করুন:

```
from rest_framework.generics import ListAPIViewfrom rest_framework.permissions import IsAuthenticatedfrom .models import ChatMessage, ChatParticipantfrom .serializers import ChatMessageSerializerclass ChatHistoryView(ListAPIView):    serializer_class = ChatMessageSerializer    permission_classes = [IsAuthenticated]    def get_queryset(self):        room_id = self.kwargs["room_id"]        is_member = ChatParticipant.objects.filter(            room_id=room_id,            user=self.request.user,            is_active=True,            room__is_active=True,        ).exists()        if not is_member:            return ChatMessage.objects.none()        return (            ChatMessage.objects            .filter(room_id=room_id)            .select_related("sender")            .prefetch_related("receipts")            .order_by("-created_at", "-id")        )
```

এটি basic history endpoint; pagination যোগ করা উচিত। বড় conversation-এর জন্য DRF `CursorPagination` ব্যবহার করুন এবং stable ordering ও pagination boundary test করুন।

`chat/urls.py`-এ:

```
from .views import CreateGroupView, ChatHistoryViewurlpatterns = [    path("groups/", CreateGroupView.as_view()),    path(        "rooms/<uuid:room_id>/messages/",        ChatHistoryView.as_view(),        name="chat-history",    ),]
```

এখন API:

```
GET /api/chat/rooms/ROOM_UUID/messages/
```

এখানে `receipts` field থেকে frontend প্রতিটি group member-এর Delivered ও Seen state জানতে পারবে।

## 10. Next.js WebSocket hook

এখন frontend-এ একটি reusable hook তৈরি করি।

`hooks/useChatSocket.js`

```
"use client";

import { useCallback, useEffect, useRef, useState } from "react";

export default function useChatSocket(roomId) {
  const socketRef = useRef(null);

  const [connected, setConnected] = useState(false);
  const [messages, setMessages] = useState([]);
  const [receiptUpdates, setReceiptUpdates] = useState([]);

  useEffect(() => {
    if (!roomId) return;

    const protocol =
      window.location.protocol === "https:" ? "wss" : "ws";

    const socket = new WebSocket(
      `${protocol}://${window.location.host}/ws/chat/${roomId}/`
    );

    socketRef.current = socket;

    socket.onopen = () => {
      setConnected(true);
    };

    socket.onmessage = (event) => {
      const data = JSON.parse(event.data);

      if (data.type === "chat_message") {
        const message = data.message;

        setMessages((previous) => {
          const exists = previous.some(
            (item) =>
              item.id === message.id ||
              item.client_message_id === message.client_message_id
          );

          if (exists) return previous;

          return [...previous, message];
        });
      }

      if (data.type === "receipt_update") {
        setReceiptUpdates((previous) => [
          ...previous,
          data,
        ]);
      }

      if (data.type === "error") {
        console.error("Chat error:", data.message);
      }
    };

    socket.onclose = () => {
      setConnected(false);
    };

    socket.onerror = (error) => {
      console.error("WebSocket error:", error);
    };

    return () => {
      socket.close();
      socketRef.current = null;
    };
  }, [roomId]);

  const sendEvent = useCallback((payload) => {
    const socket = socketRef.current;

    if (!socket || socket.readyState !== WebSocket.OPEN) {
      return false;
    }

    socket.send(JSON.stringify(payload));
    return true;
  }, []);

  const sendMessage = useCallback((content) => {
    const clientMessageId = crypto.randomUUID();

    const sent = sendEvent({
      type: "send_message",
      content,
      client_message_id: clientMessageId,
    });

    return sent ? clientMessageId : null;
  }, [sendEvent]);

  const markDelivered = useCallback((messageId) => {
    return sendEvent({
      type: "delivered",
      message_id: messageId,
    });
  }, [sendEvent]);

  const markSeen = useCallback((messageIds) => {
    return sendEvent({
      type: "seen",
      message_ids: messageIds,
    });
  }, [sendEvent]);

  return {
    connected,
    messages,
    setMessages,
    receiptUpdates,
    sendMessage,
    markDelivered,
    markSeen,
  };
}
```

Cookie authentication: WebSocket constructor-এ cookie manually পাঠানো হচ্ছে না। Browser same-origin WebSocket connection-এ cookie স্বয়ংক্রিয়ভাবে পাঠায়। আপনার JWT cookie যদি `HttpOnly`, `Secure` ও সঠিক `SameSite` setting-এ থাকে, তাহলে সেটি browser নিজে handle করবে।

গুরুত্বপূর্ণ: এই hook-এর `sendMessage()` প্রতিবার নতুন UUID তৈরি করে। Network failure-এর পর একই message retry করতে চাইলে সেই message-এর original `client_message_id` ধরে রাখতে হবে। নিচের UI example-এ আমরা basic flow দেখাচ্ছি; durable offline outbox পরে যোগ করা উচিত।

## 11. Next.js Chat UI: Sent, Delivered, Seen

`components/ChatWindow.jsx`

এখানে `currentUserId` ও `participantIds` parent page থেকে পাঠাব। `participantIds`-এ sender-সহ room-এর active member IDs থাকবে।

```
"use client";

import { useEffect, useMemo, useState } from "react";
import useChatSocket from "@/hooks/useChatSocket";

export default function ChatWindow({
  roomId,
  currentUserId,
  participantIds,
}) {
  const {
    connected,
    messages,
    setMessages,
    receiptUpdates,
    sendMessage,
    markDelivered,
    markSeen,
  } = useChatSocket(roomId);

  const [text, setText] = useState("");

  // Initial message history
  useEffect(() => {
    let cancelled = false;

    async function loadMessages() {
      try {
        const response = await fetch(
          `/api/chat/rooms/${roomId}/messages/`,
          {
            credentials: "include",
          }
        );

        if (!response.ok) {
          throw new Error("Could not load chat history.");
        }

        const data = await response.json();

        if (!cancelled) {
          // API ordering newest first হলে reverse করে দেখাব।
          setMessages(
            [...data.results || data].reverse()
          );
        }
      } catch (error) {
        console.error(error);
      }
    }

    loadMessages();

    return () => {
      cancelled = true;
    };
  }, [roomId, setMessages]);

  // Recipient-এর device message receive করলে Delivered ACK পাঠাবে।
  useEffect(() => {
    messages.forEach((message) => {
      if (message.sender_id !== currentUserId) {
        markDelivered(message.id);
      }
    });
  }, [messages, currentUserId, markDelivered]);

  // Conversation visible থাকলেই Seen ACK পাঠাব।
  useEffect(() => {
    function markVisibleMessagesSeen() {
      if (document.visibilityState !== "visible") return;

      const incomingIds = messages
        .filter((message) => message.sender_id !== currentUserId)
        .map((message) => message.id);

      if (incomingIds.length > 0) {
        markSeen(incomingIds);
      }
    }

    markVisibleMessagesSeen();

    document.addEventListener(
      "visibilitychange",
      markVisibleMessagesSeen
    );

    return () => {
      document.removeEventListener(
        "visibilitychange",
        markVisibleMessagesSeen
      );
    };
  }, [messages, currentUserId, markSeen]);

  function getStatus(message) {
    if (message.sender_id !== currentUserId) return null;

    const recipients = participantIds.filter(
      (id) => id !== currentUserId
    );

    if (recipients.length === 0) return "Sent";

    const updates = receiptUpdates.filter(
      (item) => item.message_id === message.id
    );

    const deliveredUsers = new Set(
      updates
        .filter((item) =>
          ["delivered", "seen"].includes(item.status)
        )
        .map((item) => item.user_id)
    );

    const seenUsers = new Set(
      updates
        .filter((item) => item.status === "seen")
        .map((item) => item.user_id)
    );

    if (seenUsers.size === recipients.length) {
      return "Seen";
    }

    if (deliveredUsers.size === recipients.length) {
      return "Delivered";
    }

    if (deliveredUsers.size > 0) {
      return `Delivered ${deliveredUsers.size}/${recipients.length}`;
    }

    return "Sent";
  }

  function handleSend() {
    const content = text.trim();

    if (!content || !connected) return;

    const clientMessageId = sendMessage(content);

    if (clientMessageId) {
      setText("");
    }
  }

  return (
    <div className="flex h-[600px] flex-col rounded-xl border">
      <div className="border-b p-3">
        <span>
          {connected ? "Connected" : "Disconnected"}
        </span>
      </div>

      <div className="flex-1 space-y-3 overflow-y-auto p-4">
        {messages.map((message) => {
          const mine = message.sender_id === currentUserId;

          return (
            <div
              key={message.id || message.client_message_id}
              className={`flex ${
                mine ? "justify-end" : "justify-start"
              }`}
            >
              <div className="max-w-[75%] rounded-xl bg-gray-100 p-3">
                <p>{message.content}</p>

                {mine && (
                  <small className="mt-1 block text-right text-gray-500">
                    {getStatus(message)}
                  </small>
                )}
              </div>
            </div>
          );
        })}
      </div>

      <div className="flex gap-2 border-t p-3">
        <input
          value={text}
          onChange={(event) => setText(event.target.value)}
          onKeyDown={(event) => {
            if (event.key === "Enter") handleSend();
          }}
          placeholder="Write a message..."
          className="min-w-0 flex-1 rounded-lg border px-3 py-2"
        />

        <button
          onClick={handleSend}
          disabled={!connected || !text.trim()}
          className="rounded-lg bg-black px-4 py-2 text-white disabled:opacity-50"
        >
          Send
        </button>
      </div>
    </div>
  );
}
```

এটি status flow-এর একটি basic UI। Production-এ history থেকে আসা `receipts`-ও status calculation-এ merge করতে হবে। শুধু বর্তমান WebSocket session-এর `receiptUpdates` ব্যবহার করলে page refresh বা reconnect-এর পর আগের Delivered/Seen status হারিয়ে যাবে।

এছাড়া `markSeen()`-এ শুধু conversation-এর সর্বশেষ দৃশ্যমান message পাঠানো ভালো; বড় history-এর সব message বারবার পাঠানোর দরকার নেই।

## 12. Next.js page

`app/chat/[roomId]/page.jsx`

```
"use client";

import { useParams } from "next/navigation";
import ChatWindow from "@/components/ChatWindow";

export default function ChatPage() {
  const params = useParams();
  const roomId = params.roomId;

  // আপনার existing auth context/store থেকে নেবেন।
  const currentUserId = 1;

  // এই list room members API থেকে আনবেন।
  const participantIds = [1, 2, 3, 4];

  return (
    <main className="mx-auto max-w-3xl p-4">
      <h1 className="mb-4 text-xl font-semibold">
        Group Chat
      </h1>

      <ChatWindow
        roomId={roomId}
        currentUserId={currentUserId}
        participantIds={participantIds}
      />
    </main>
  );
}
```

`currentUserId = 1` ও `participantIds = [1, 2, 3, 4]` এখানে শুধু demo value। বাস্তবে authenticated user API এবং room-members API থেকে আনবেন। Client থেকে পাওয়া user ID কখনো permission যাচাইয়ের জন্য বিশ্বাস করবেন না—backend-এর `scope["user"]`-ই authoritative identity।

## 13. Frontend ও backend-এর message flow

## Message lifecycle

1. Sender → WebSocket

   `send_message` event পাঠায়।
2. Django → Database

   Message ও recipient-দের `MessageReceipt` তৈরি হয়।
3. Django → Room group

   `chat_message` event broadcast হয়। Sender-ও message confirmation পায়।
4. Recipient → Django

   Browser message receive করার পর `delivered` ACK পাঠায়।
5. Django → Database

   Recipient-এর `delivered_at` timestamp update হয়।
6. Recipient → Django

   Conversation visible/open থাকলে `seen` event পাঠায়।
7. Django → Database

   `seen_at` update হয় এবং room-এর connected clients-কে receipt update পাঠানো হয়।

## 14. WebSocket event examples

A. Sender message পাঠাবে

```
{
  "type": "send_message",
  "client_message_id": "e22f35e7-12c4-4ec4-a991-9ddbe0d7c5f8",
  "content": "Hello everyone!"
}
```

B. Server message confirmation দেবে

```
{
  "type": "chat_message",
  "message": {
    "id": "c51f35e7-12c4-4ec4-a991-9ddbe0d7c5f8",
    "sender_id": 1,
    "content": "Hello everyone!",
    "status": "sent"
  }
}
```

C. Recipient Delivered ACK পাঠাবে

```
{
  "type": "delivered",
  "message_id": "c51f35e7-12c4-4ec4-a991-9ddbe0d7c5f8"
}
```

D. Recipient Seen ACK পাঠাবে

```
{
  "type": "seen",
  "message_ids": [
    "c51f35e7-12c4-4ec4-a991-9ddbe0d7c5f8"
  ]
}
```

E. Server receipt update broadcast করবে

```
{
  "type": "receipt_update",
  "message_id": "c51f35e7-12c4-4ec4-a991-9ddbe0d7c5f8",
  "user_id": 2,
  "status": "seen"
}
```

## 15. Test করার নিয়ম

প্রথমে ASGI server চালান:

```
daphne -b 127.0.0.1 -p 8000 config.asgi:application
```

Redis চালু আছে কিনা নিশ্চিত করুন। এরপর দুই বা ততোধিক user দিয়ে পরীক্ষা করুন।

| Test                     | Expected result                   |
| ------------------------ | --------------------------------- |
| User A message পাঠায়     | Message database-এ save হয়        |
| User B online            | User B message পায়                |
| User B ACK পাঠায়         | A-এর কাছে Delivered update আসে    |
| User B chat খোলে         | A-এর কাছে Seen update আসে         |
| User B offline           | Message database-এ থাকে           |
| User B reconnect করে     | History API-তে পুরোনো message পায় |
| Group-এ ৪ জন recipient   | প্রত্যেকের receipt আলাদা থাকে     |
| Non-member connect করে   | WebSocket connection reject হয়    |
| একই client ID দিয়ে retry | Duplicate message তৈরি হয় না      |

## 16. Production-এ যাওয়ার আগে যে বিষয়গুলো অবশ্যই ঠিক করবেন

উপরের কোডটি একটি কার্যকর learning foundation; একে সরাসরি production-ready WhatsApp clone ধরে deploy করা ঠিক হবে না। কয়েকটি গুরুত্বপূর্ণ hardening দরকার:

1. Receipt recovery: Frontend refresh করলে `receiptUpdates` state হারিয়ে যায়। History API-র `receipts` থেকে আগের status পুনরুদ্ধার করতে হবে।
2. Seen accuracy: শুধু page visible হলেই সব message Seen করা ঠিক নয়। `IntersectionObserver` দিয়ে message viewport-এ দৃশ্যমান হলে Seen ACK পাঠান।
3. Membership revocation: User-কে group থেকে remove করলে তার existing WebSocket connection-ও বন্ধ করতে হবে। প্রতিটি incoming event-এ membership recheck করুন অথবা user-specific channel দিয়ে connection revoke করুন।
4. Concurrent retry: একই `client_message_id` দিয়ে একাধিক concurrent request এলে unique constraint-এর `IntegrityError` ধরে existing message ফেরত দিন।
5. Offline queue: Client-side durable outbox রাখুন, যাতে network বিচ্ছিন্ন হলে pending message পরে একই `client_message_id` দিয়ে retry করা যায়।
6. Pagination: বড় chat history cursor pagination-এ আনুন।
7. Multi-device delivery: একই user-এর একাধিক device থাকলে receipt একবার তৈরি হবে, কিন্তু device-level delivery tracking চাইলে আলাদা `Device` ও `DeviceReceipt` model লাগবে।
8. Reliable event publishing: Database save হওয়ার পর Redis broadcast ব্যর্থ হলে event হারাতে পারে। Critical system-এ transactional outbox ও retry worker ব্যবহার করুন।
9. Rate limiting: Message size, send frequency, group size এবং read-receipt batch limit enforce করুন।
10. Security: HTTPS/WSS, trusted origins, JWT expiry/revocation এবং group permission server-side যাচাই করুন।

বিশেষ করে group chat-এর status calculation-এ `Sent`, `Delivered` ও `Seen`-কে recipient count অনুযায়ী হিসাব করতে হবে। উদাহরণস্বরূপ, ৪ জন recipient-এর মধ্যে ২ জন Delivered হলে status হবে `Delivered 2/4`; সবাই Seen করলে হবে `Seen`।

## 17. Project-এর পরবর্তী recommended build order

এখন আপনার system-এর core message lifecycle ও group membership-এর foundation তৈরি হয়েছে। একটি পূর্ণাঙ্গ chat product বানাতে আমি এই ক্রমে এগোনোর পরামর্শ দেব:

| ধাপ | Feature                                         |
| --- | ----------------------------------------------- |
| 1   | Direct chat ও group chat REST APIs সম্পূর্ণ করা |
| 2   | Message history cursor pagination               |
| 3   | Receipt recovery ও accurate Seen detection      |
| 4   | Online/offline presence ও typing indicator      |
| 5   | Reply, edit, delete, reactions                  |
| 6   | Image, video, document upload                   |
| 7   | Group admin, member remove, leave group         |
| 8   | Push notification ও offline message alert       |
| 9   | Multi-device sync ও transactional outbox        |

আমার পরামর্শ: প্রথমে Sent/Delivered/Seen-এর database ও reconnect recovery সম্পূর্ণ করুন। তারপর typing, presence, media এবং notification যোগ করুন। এতে status ভুল দেখানো বা reconnect-এর পর message হারানোর মতো সমস্যা অনেক কম হবে।

---
হ্যাঁ, এই ৯টি ধাপ সম্পন্ন করলে আপনার একটি পূর্ণাঙ্গ, production-oriented real-time chat system-এর মূল feature set তৈরি হবে। তবে শুধু ৯টি ধাপ শেষ করলেই WhatsApp-এর মতো সম্পূর্ণ production-ready হবে না।

এই ৯ ধাপে আপনি পাবেন:

- Direct ও Group Chat
- Sent, Delivered, Seen
- Message history ও pagination
- Online/Offline presence
- Typing indicator
- Reply, Edit, Delete, Reactions
- Image, Video, Document sharing
- Group Admin ও Member Management
- Push Notification ও Offline Alerts
- Multi-device synchronization

আরও ৪টি বিষয় production-এর জন্য নিশ্চিত করবেন:

1. Security ও permission testing
2. Database backup ও recovery
3. Redis failure handling এবং message delivery retry
4. Load testing, monitoring ও logging



Recommended

&#x20;আমার পরামর্শ, ৯টি ধাপ একে একে implement করুন। প্রতিটি ধাপের code, API, WebSocket events, Next.js UI এবং testing সম্পন্ন করে তারপর পরের ধাপে যাবেন।



এভাবে করলে আপনার Django REST Framework + Next.js project-এ reusable chat module তৈরি হবে, যা ভবিষ্যতের অন্য project-এও ব্যবহার করতে পারবেন।