
চলো Django Channels একদম Basic থেকে Advanced পর্যন্ত শিখি। এমনভাবে শেখাবো যেন তুমি তোমার existing Django REST Framework (DRF) project-এর সঙ্গে WebSocket integrate করতে পারো।

আমরা একটা Real-time Chat Application তৈরি করব। এর মাধ্যমে Django Channels-এর প্রায় সব গুরুত্বপূর্ণ বিষয় শিখে যাবে।

# Django Channels – Complete Learning Roadmap

## আমাদের শেখার ধাপ

1. Channels কী এবং কেন লাগে?

   HTTP বনাম WebSocket, ASGI, Consumer
2. Django Channels Installation

   Uvicorn, Daphne, Redis configuration
3. First WebSocket Connection

   Routing, Consumer, WebSocket connect/disconnect
4. Real-time Chat Application

   Message send, receive, broadcast
5. Redis Channel Layer

   Group, multiple users, broadcasting
6. Authentication & Security

   JWT, session authentication, permissions
7. DRF + Django Channels

   Existing REST API-এর সঙ্গে WebSocket
8. Production Deployment

   Uvicorn/Daphne, Redis, Nginx, Docker

# Lesson 1: Django Channels কী?

প্রথমে একটা বিষয় বোঝো।

সাধারণ Django বা DRF-এ আমরা HTTP Request-Response পদ্ধতিতে কাজ করি।

## 1. Normal HTTP Request

ধরো, তোমার একটা API আছে:

```
GET /api/messages/
```

ক্লায়েন্ট request পাঠাবে।

Client / Frontend

HTTP Request

Django REST API

HTTP Response (JSON)

Client receives data

এখানে সমস্যা কী?

ধরো, User A এবং User B chat করছে।

User A একটা message পাঠাল। User B-কে সেটা দেখানোর জন্য বারবার API call করতে হতে পারে।

এটাকে Polling বলে।

## 2. WebSocket কীভাবে কাজ করে?

WebSocket-এ Client এবং Server-এর মধ্যে একটি persistent connection তৈরি হয়।

একবার connection তৈরি হলে দুই দিক থেকেই data পাঠানো যায়।

Client A

Client B

Persistent WebSocket Connection

Django Channels Server

Consumer + Channel Layer

Real-time bidirectional communication

উদাহরণ:

- User A message পাঠাবে।
- Django Channels message receive করবে।
- User B-কে সঙ্গে সঙ্গে message পাঠাবে।
- User B-এর নতুন করে API call করতে হবে না।

# Lesson 2: Django Channels-এর Core Components

চারটি গুরুত্বপূর্ণ বিষয় বুঝতে হবে।

| Component     | কাজ                                    |
| ------------- | -------------------------------------- |
| ASGI          | Async server interface                 |
| Consumer      | WebSocket request handle করে           |
| Routing       | কোন URL কোন Consumer-এ যাবে            |
| Channel Layer | একাধিক Consumer-এর মধ্যে communication |

আরেকটি গুরুত্বপূর্ণ বিষয় হলো Redis।

Redis ব্যবহার করে একাধিক server process বা worker-এর মধ্যে message আদান-প্রদান করা যায়।

# Lesson 3: Project Setup

এখন আমরা practical শুরু করব।

ধরি তোমার project structure:

```
myproject/
│
├── manage.py
│
├── config/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
└── chat/
```

### Step 1: Install packages

```
pip install channels channels-redis uvicorn
```

Redis server-ও install এবং run করতে হবে।

Local development-এ Docker দিয়ে Redis চালাতে পারো:

```
docker run -d \
  --name redis \
  -p 6379:6379 \
  redis:7
```

### Step 2: settings.py

প্রথমে `INSTALLED_APPS`-এ channels এবং chat যোগ করো।

```
INSTALLED_APPS = [    'django.contrib.admin',    'django.contrib.auth',    'django.contrib.contenttypes',    'django.contrib.sessions',    'django.contrib.messages',    'django.contrib.staticfiles',    'rest_framework',    'channels',    'chat',]
```

তারপর:

```
ASGI_APPLICATION = 'config.asgi.application'CHANNEL_LAYERS = {    'default': {        'BACKEND': 'channels_redis.core.RedisChannelLayer',        'CONFIG': {            'hosts': [('127.0.0.1', 6379)],        },    },}
```

### Step 3: asgi.py

তোমার `config/asgi.py`:

```
import osfrom django.core.asgi import get_asgi_applicationos.environ.setdefault(    'DJANGO_SETTINGS_MODULE',    'config.settings')django_asgi_app = get_asgi_application()from channels.routing import ProtocolTypeRouter, URLRouterfrom channels.auth import AuthMiddlewareStackimport chat.routingapplication = ProtocolTypeRouter({    'http': django_asgi_app,    'websocket': AuthMiddlewareStack(        URLRouter(            chat.routing.websocket_urlpatterns        )    ),})
```

এখানে কী হচ্ছে?

- `ProtocolTypeRouter`: HTTP এবং WebSocket আলাদা করে।
- `http`: তোমার আগের Django/DRF API handle করে।
- `websocket`: WebSocket request handle করে।
- `AuthMiddlewareStack`: Session-based user authentication দেয়।

অর্থাৎ একই ASGI application দিয়ে তোমার REST API এবং WebSocket দুটোই চলবে।

# Lesson 4: First WebSocket Consumer

এখন `chat/consumers.py` তৈরি করো।

```
import jsonfrom channels.generic.websocket import AsyncWebsocketConsumerclass ChatConsumer(AsyncWebsocketConsumer):    async def connect(self):        await self.accept()        print("WebSocket Connected")    async def disconnect(self, close_code):        print("WebSocket Disconnected")    async def receive(self, text_data):        data = json.loads(text_data)        message = data.get('message')        await self.send(text_data=json.dumps({            'message': message        }))
```

এখানে তিনটি গুরুত্বপূর্ণ method:

1\. connect()

Client WebSocket connection তৈরি করলে execute হয়।

2\. receive()

Client থেকে message আসলে execute হয়।

3\. disconnect()

Client connection বন্ধ করলে execute হয়।

লক্ষ্য করো, এখানে `async def` ব্যবহার করা হয়েছে।

কারণ আমরা `AsyncWebsocketConsumer` ব্যবহার করছি।

# Lesson 5: WebSocket Routing

`chat/routing.py` তৈরি করো।

```
from django.urls import pathfrom .consumers import ChatConsumerwebsocket_urlpatterns = [    path(        'ws/chat/',        ChatConsumer.as_asgi()    ),]
```

এখন তোমার WebSocket URL:

```
ws://localhost:8000/ws/chat/
```

# Lesson 6: Server Run

```
uvicorn config.asgi:application --reload
```

এখন তোমার Django REST API এবং WebSocket একই server-এ চলবে।

# Lesson 7: Test WebSocket

Browser Console-এ গিয়ে এই JavaScript চালাও:

```
const socket = new WebSocket(
    "ws://localhost:8000/ws/chat/"
);

socket.onopen = () => {
    console.log("Connected!");
};

socket.onmessage = (event) => {
    console.log("Received:", event.data);
};

socket.onclose = () => {
    console.log("Disconnected!");
};

socket.send(JSON.stringify({
    message: "Hello Django Channels"
}));
```

নোট: `socket.send()` অবশ্যই `onopen` হওয়ার পরে চালাতে হবে। Console-এ আগে পাঠাতে চাইলে `onopen` callback-এর ভেতরে রাখো।

তুমি response পাবে:

```
{
    "message": "Hello Django Channels"
}
```

Lesson 1–7 Complete

এখন পর্যন্ত আমরা শুধু একটি Client-এর message receive করে সেই Client-কেই ফেরত পাঠিয়েছি। এখনো অন্য user-কে message পাঠানো হচ্ছে না।

# এবার তোমার ছোট্ট পরীক্ষা

পরবর্তী Lesson-এ যাওয়ার আগে এই তিনটি প্রশ্নের উত্তর দাও।

1\. WebSocket-এর প্রধান সুবিধা কী?

প্রতিবার নতুন HTTP request করতে হয়

একটি persistent bidirectional connection থাকে

শুধু database query দ্রুত করে



2\. Django Channels-এ Consumer-এর কাজ কী?

Database তৈরি করা

WebSocket connection ও message handle করা

Static files serve করা



3\. Redis Channel Layer কেন ব্যবহার করি?

একাধিক Consumer-এর মধ্যে message আদান-প্রদানের জন্য

HTML render করার জন্য

Django model তৈরি করার জন্য



Check Answers

পরবর্তী Lesson: Django Channels Group এবং Redis দিয়ে কীভাবে একজন User-এর পাঠানো message একই Chat Room-এর সব User-এর কাছে broadcast করতে হয়, সেটা হাতে-কলমে তৈরি করব।

----
চলো এবার Django Channels-এর সবচেয়ে গুরুত্বপূর্ণ একটি বিষয় শিখি: Channel Layer, Group এবং Redis দিয়ে Real-time Message Broadcasting।

আগের Lesson-এ আমরা একজন User-এর message সেই User-কেই ফেরত পাঠিয়েছিলাম। এবার এমন ব্যবস্থা করব যেন একই Chat Room-এ থাকা সব User message-টি সঙ্গে সঙ্গে পায়।

আমরা একটি বাস্তব Chat Application তৈরি করব।

# Lesson 8: Django Channels Group কী?

প্রথমে একটি Scenario বুঝি।

ধরো, একটি Chat Room আছে:

## Room: developers

Rahim

Online

Karim

Online

Jamal

Online

Rahim পাঠাল:

Hello everyone!

Redis Channel Layer Broadcast

Rahim

Hello everyone!

Karim

Hello everyone!

Jamal

Hello everyone!

এখানে প্রত্যেক User একই Group-এর Member।

Django Channels-এ:

- Channel: একটি Consumer-এর নিজস্ব communication channel।
- Group: একাধিক Channel-এর collection।
- Channel Layer: বিভিন্ন Consumer-এর মধ্যে event আদান-প্রদান করে।
- Redis: Channel Layer-এর message storage ও communication backend হিসেবে কাজ করে।

# Lesson 9: Group কীভাবে কাজ করে?

ধরো, তিনজন User তিনটি আলাদা WebSocket Connection তৈরি করেছে।

```
Rahim  → Consumer A → Channel A
Karim  → Consumer B → Channel B
Jamal  → Consumer C → Channel C
```

এখন সবাই `developers` Group-এ Join করবে।

```
                  Redis
                    |
             developers Group
              /      |      \
             /       |       \
        Channel A Channel B Channel C
           |         |         |
         Rahim     Karim     Jamal
```

এখন Rahim message পাঠালে:

1. Consumer A message receive করবে।
2. Consumer A Redis Channel Layer-এ event পাঠাবে।
3. Redis Group-এর সব Channel-এ event পাঠাবে।
4. প্রত্যেক Consumer event receive করবে।
5. প্রত্যেক User message দেখতে পাবে।

# Lesson 10: Project Configuration

আগের Lesson-এ আমরা Redis configure করেছি।

এবার নিশ্চিত করো `settings.py`-তে এই configuration আছে:

```
CHANNEL_LAYERS = {    "default": {        "BACKEND": "channels_redis.core.RedisChannelLayer",        "CONFIG": {            "hosts": ["redis://127.0.0.1:6379/0"],        },    },}
```

Redis চালু আছে কি না পরীক্ষা করো:

```
docker ps
```

অথবা:

```
redis-cli ping
```

Response:

```
PONG
```

# Lesson 11: ChatConsumer তৈরি করি

এবার আগের `chat/consumers.py` পরিবর্তন করব।

```
import jsonfrom channels.generic.websocket import AsyncWebsocketConsumerclass ChatConsumer(AsyncWebsocketConsumer):    async def connect(self):        self.room_name = self.scope["url_route"]["kwargs"]["room_name"]        self.room_group_name = f"chat_{self.room_name}"        # Join room group        await self.channel_layer.group_add(            self.room_group_name,            self.channel_name        )        await self.accept()    async def disconnect(self, close_code):        # Leave room group        await self.channel_layer.group_discard(            self.room_group_name,            self.channel_name        )    async def receive(self, text_data):        data = json.loads(text_data)        message = data["message"]
```

এখানে প্রতিটি অংশ ভালো করে বোঝো।

### 1. Room Name

```
self.room_name = self.scope["url_route"]["kwargs"]["room_name"]
```

URL থেকে Room Name নিচ্ছি।

যেমন:

```
ws://localhost:8000/ws/chat/developers/
```

এখানে:

```
room_name = "developers"
```

### 2. Group Name

```
self.room_group_name = f"chat_{self.room_name}"
```

এখন Group Name হবে:

```
chat_developers
```

### 3. group_add()

```
await self.channel_layer.group_add(    self.room_group_name,    self.channel_name)
```

এর কাজ হলো বর্তমান WebSocket Connection-কে Group-এর Member করা।

### 4. group_discard()

```
await self.channel_layer.group_discard(    self.room_group_name,    self.channel_name)
```

User Disconnect করলে Group থেকে তার Channel সরিয়ে দেয়।

### 5. group_send()

এটাই সবচেয়ে গুরুত্বপূর্ণ!

```
await self.channel_layer.group_send(    self.room_group_name,    {        "type": "chat_message",        "message": message    })
```

এর মাধ্যমে Group-এর সব Member-এর কাছে Event পাঠানো হয়।

### 6. chat_message()

```
async def chat_message(self, event):
```

এখানে একটি গুরুত্বপূর্ণ বিষয় আছে।

Event-এর:

```
"type": "chat_message"
```

থাকায় Channels নিজে থেকে Consumer-এর `chat_message()` method call করে।

অর্থাৎ `type`-এর নাম এবং method-এর নাম মিলতে হবে।

# Lesson 12: WebSocket Routing

`chat/routing.py`:

```
from django.urls import pathfrom .consumers import ChatConsumerwebsocket_urlpatterns = [    path(        "ws/chat/<str:room_name>/",        ChatConsumer.as_asgi()    ),]
```

এখন আলাদা আলাদা Room তৈরি হবে।

```
ws://localhost:8000/ws/chat/developers/
ws://localhost:8000/ws/chat/python/
ws://localhost:8000/ws/chat/django/
```

একটি Room-এর User অন্য Room-এর message পাবে না।

# Lesson 13: Frontend দিয়ে Test করি

Browser-এর Console-এ এই JavaScript চালাও।

User A:

```
const socketA = new WebSocket(
    "ws://localhost:8000/ws/chat/developers/"
);

socketA.onopen = () => {
    console.log("User A Connected");
};

socketA.onmessage = (event) => {
    console.log("User A:", JSON.parse(event.data));
};
```

User B:

```
const socketB = new WebSocket(
    "ws://localhost:8000/ws/chat/developers/"
);

socketB.onopen = () => {
    console.log("User B Connected");
};

socketB.onmessage = (event) => {
    console.log("User B:", JSON.parse(event.data));
};
```

এবার User A থেকে message পাঠাও:

```
socketA.send(JSON.stringify({
    message: "Hello from Rahim"
}));
```

দেখবে User A এবং User B দুজনেই message পাবে।

Real-time Broadcasting Complete

# Lesson 14: পুরো Flow এক নজরে

User A

Sends WebSocket message

ChatConsumer.receive()

Redis Channel Layer

group_send()

chat_message()

Runs for each group member

User A

User B

User C

# Lesson 15: Important Best Practices

Production project-এ কিছু বিষয় মনে রাখবে:

1. User-এর দেওয়া Room Name validate করবে।
2. Authentication ছাড়া sensitive Chat Room-এ প্রবেশ করতে দেবে না।
3. Message length limit রাখবে।
4. Group-এ Join করার আগে Room permission check করবে।
5. Redis production environment-এ secure রাখবে।
6. গুরুত্বপূর্ণ Message database-এ save করবে।

বিশেষ করে মনে রাখবে: Redis Channel Layer নিজে থেকে Chat Message permanent database-এ save করে না। Message সংরক্ষণ করতে Django ORM ব্যবহার করতে হবে।

আরেকটি বিষয়: Channels Group-এর event পাঠানো সাধারণত at-most-once delivery semantics অনুসরণ করে। তাই গুরুত্বপূর্ণ message-এর ক্ষেত্রে database persistence এবং delivery/acknowledgement strategy দরকার।

# তোমার Practical Assignment

এবার নিজে চেষ্টা করো।

Assignment Checklist

0/5 Complete

একটি developers Chat Room তৈরি করব।

দুইটি WebSocket Connection তৈরি করব।

দুইজনকেই একই Group-এ Join করাব।

User A message পাঠালে User B যেন পায়।

User B Disconnect করলে তাকে Group থেকে remove করব।

# পরবর্তী Lesson 16: Django Channels + Database + DRF

পরবর্তী ধাপে আমরা আরও বাস্তব একটি Chat System তৈরি করব:

- Message database-এ save হবে।
- Sender এবং Receiver থাকবে।
- Chat History REST API দিয়ে পাওয়া যাবে।
- নতুন Message WebSocket দিয়ে Real-time-এ যাবে।
- JWT Authentication ব্যবহার করব।
- Private Chat তৈরি করব।

একটা গুরুত্বপূর্ণ প্রশ্ন: তোমার Frontend কোনটি?

React.js

Next.js

HTML, CSS, JavaScript

Flutter

Vue.js

পরবর্তী Lesson শুরু করি

----
চলো এবার আমরা একটি Production-style Private Real-time Chat Application তৈরি করি, যেখানে Backend হবে Django + DRF + Django Channels এবং Frontend হবে Next.js।

এটি শুধু একটা demo chat হবে না। আমরা এমন architecture তৈরি করব, যেটা ভবিষ্যতে WhatsApp-এর মতো messaging application তৈরির ভিত্তি হিসেবে ব্যবহার করতে পারবে।

আমরা পুরো বিষয়টি ধাপে ধাপে শিখব। প্রতিটি ধাপে কেন কোন code লিখছি, সেটাও বুঝব।

# Project: Real-time Private Chat Application

Technology Stack

Full-stack

Backend

Django

Django REST Framework

Django Channels

Frontend

Next.js

React

WebSocket API

Database

PostgreSQL

Django ORM

Real-time

Redis

ASGI / Uvicorn

# 1. আমরা কী কী Feature তৈরি করব?

| Feature               | Technology           |
| --------------------- | -------------------- |
| User Registration     | DRF                  |
| Login                 | JWT                  |
| User List             | DRF                  |
| Private Chat          | Django Channels      |
| Message Save          | PostgreSQL           |
| Real-time Message     | WebSocket            |
| Chat History          | DRF                  |
| Online Status         | Redis + Channels     |
| Typing Indicator      | WebSocket            |
| Read/Delivered Status | Database + WebSocket |
| Private Room Security | JWT + Permission     |

# 2. পুরো System Architecture বুঝে নাও

এটা সবচেয়ে গুরুত্বপূর্ণ অংশ।

Next.js Frontend

Login, Chat UI, WebSocket Client

HTTP

REST API

Login, Users, History

WebSocket

ASGI

Live Messaging

DRF

Views + Serializers

Channels

Consumers + Routing

PostgreSQL + Redis

Persistent messages + Real-time event distribution

মনে রাখবে:

- DRF ব্যবহার করব Authentication, User List, Chat History এবং অন্যান্য HTTP API-এর জন্য।
- Channels ব্যবহার করব Live Message আদান-প্রদানের জন্য।
- PostgreSQL-এ Message permanently save করব।
- Redis ব্যবহার করব একাধিক WebSocket Consumer-এর মধ্যে Event broadcast করার জন্য।

গুরুত্বপূর্ণ: Redis-এ message পাঠালেই PostgreSQL-এ save হয় না। আমরা আলাদাভাবে database-এ save করব।

# 3. Database Design

প্রথমে Database Structure বুঝি।

আমাদের তিনটি প্রধান Model থাকবে।

## User Model

Django-এর Custom User Model ব্যবহার করব।

## Conversation Model

দুইজন User-এর মধ্যে একটি Private Conversation থাকবে।

## Message Model

প্রতিটি Message একটি Conversation-এর অন্তর্ভুক্ত হবে।

User

id, username, email, password

Conversation

id, created_at

Participants: User A + User B

Message

id, conversation, sender, content, created_at, is_read

সম্পর্কগুলো:

```
User
  |
  | Many-to-Many
  |
Conversation
  |
  | One-to-Many
  |
Message
```

একটি Conversation-এ দুইজন Participant থাকবে। একটি Conversation-এর অনেকগুলো Message থাকবে।

# 4. Backend Project Setup

ধরি আমরা নতুন Django project তৈরি করছি।

```
mkdir realtime-chat
cd realtime-chat

python -m venv venv
```

Virtual environment activate করে:

```
pip install django djangorestframework
pip install channels channels-redis
pip install uvicorn
pip install djangorestframework-simplejwt
pip install psycopg[binary]
```

Django project তৈরি করো:

```
django-admin startproject config .
python manage.py startapp accounts
python manage.py startapp chat
```

আমাদের project structure:

```
realtime-chat/
│
├── manage.py
│
├── config/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── accounts/
│   ├── models.py
│   ├── serializers.py
│   ├── views.py
│   └── urls.py
│
└── chat/
    ├── models.py
    ├── serializers.py
    ├── views.py
    ├── consumers.py
    ├── routing.py
    └── urls.py
```

## 5. settings.py Configuration

`INSTALLED_APPS`:

```
INSTALLED_APPS = [    "django.contrib.admin",    "django.contrib.auth",    "django.contrib.contenttypes",    "django.contrib.sessions",    "django.contrib.messages",    "django.contrib.staticfiles",    "rest_framework",    "channels",    "accounts",    "chat",]
```

JWT Configuration:

```
REST_FRAMEWORK = {    "DEFAULT_AUTHENTICATION_CLASSES": [        "rest_framework_simplejwt.authentication.JWTAuthentication",    ],    "DEFAULT_PERMISSION_CLASSES": [        "rest_framework.permissions.IsAuthenticated",    ],}
```

Channel Layer:

```
ASGI_APPLICATION = "config.asgi.application"CHANNEL_LAYERS = {    "default": {        "BACKEND": "channels_redis.core.RedisChannelLayer",        "CONFIG": {            "hosts": [("127.0.0.1", 6379)],        },    },}
```

PostgreSQL ব্যবহার করলে Database Configuration:

```
DATABASES = {    "default": {        "ENGINE": "django.db.backends.postgresql",        "NAME": "chat_db",        "USER": "postgres",        "PASSWORD": "your_password",        "HOST": "localhost",        "PORT": "5432",    }}
```

এখানে নিজের PostgreSQL credentials ব্যবহার করবে।

# 6. Database Models তৈরি করি

`chat/models.py`

এখানে আমরা Private Conversation-এর জন্য দুটি User FK ব্যবহার করছি। এতে একই User Pair-এর duplicate Conversation ঠেকানো সহজ হয়।

```
from django.db import modelsfrom django.conf import settingsfrom django.db.models import Q, Fclass Conversation(models.Model):    user1 = models.ForeignKey(        settings.AUTH_USER_MODEL,        on_delete=models.CASCADE,        related_name="conversations_as_user1"    )    user2 = models.ForeignKey(        settings.AUTH_USER_MODEL,        on_delete=models.CASCADE,        related_name="conversations_as_user2"    )    created_at = models.DateTimeField(auto_now_add=True)    class Meta:        constraints = [            models.CheckConstraint(                condition=Q(user1__lt=F("user2")),                name="conversation_users_ordered"            ),            models.UniqueConstraint(                fields=["user1", "user2"],                name="unique_private_conversation"            ),        ]    def __str__(self):        return f"{self.user1} - {self.user2}"
```

এখানে গুরুত্বপূর্ণ বিষয়:

আমরা `user1` এবং `user2`-কে সবসময় ID অনুযায়ী ছোট থেকে বড় রাখব।

যেমন:

```
User A ID = 5
User B ID = 9

Conversation:
user1 = 5
user2 = 9
```

User B থেকে User A-কে Conversation তৈরি করতে গেলেও একই pair `(5, 9)` ব্যবহার হবে।

এজন্য duplicate Conversation তৈরি হবে না।

## 7. Conversation Create Service

`chat/services.py` তৈরি করো:

```
from .models import Conversationdef get_or_create_conversation(user_a, user_b):    if user_a.pk == user_b.pk:        raise ValueError("Cannot chat with yourself")    user1, user2 = sorted(        [user_a, user_b],        key=lambda user: user.pk    )    conversation, created = Conversation.objects.get_or_create(        user1=user1,        user2=user2    )    return conversation
```

এখন যেকোনো দুই User-এর মধ্যে একই Conversation পাওয়া যাবে।

# 8. JWT Authentication – DRF

প্রথমে Login API তৈরি করি।

Install করা আছে:

```
pip install djangorestframework-simplejwt
```

`config/urls.py`:

```
from django.urls import path, includefrom rest_framework_simplejwt.views import (    TokenObtainPairView,    TokenRefreshView,)urlpatterns = [    path("api/token/", TokenObtainPairView.as_view()),    path("api/token/refresh/", TokenRefreshView.as_view()),    path("api/chat/", include("chat.urls")),]
```

Login Request:

```
POST /api/token/
Content-Type: application/json
```

```
{
    "username": "rahim",
    "password": "123456"
}
```

Response:

```
{
    "refresh": "your_refresh_token",
    "access": "your_access_token"
}
```

এখন Frontend এই Access Token ব্যবহার করে authenticated API call করতে পারবে।

একটি গুরুত্বপূর্ণ পার্থক্য: DRF-এর JWT Authentication নিজে থেকে WebSocket connection authenticate করে না। Channels-এর জন্য আলাদা JWT middleware তৈরি করতে হবে।

# 9. WebSocket-এর জন্য JWT Middleware

এটি আমাদের Chat Application-এর সবচেয়ে গুরুত্বপূর্ণ অংশগুলোর একটি।

Browser-এর native WebSocket API-তে সাধারণত custom Authorization header সেট করা যায় না।

শেখার সুবিধার জন্য প্রথমে WebSocket URL-এর query parameter দিয়ে JWT পাঠাব।

উদাহরণ:

```
ws://localhost:8000/ws/chat/1/?token=ACCESS_TOKEN
```

`chat/middleware.py`:

```
from urllib.parse import parse_qsfrom channels.db import database_sync_to_asyncfrom channels.middleware import BaseMiddlewarefrom rest_framework_simplejwt.tokens import AccessTokenfrom rest_framework_simplejwt.exceptions import TokenErrorfrom django.contrib.auth import get_user_modelfrom django.contrib.auth.models import AnonymousUserUser = get_user_model()@database_sync_to_asyncdef get_user_from_token(token):    try:        access_token = AccessToken(token)        user_id = access_token["user_id"]        return User.objects.get(            id=user_id,            is_active=True        )    except (TokenError, User.DoesNotExist, KeyError):        return AnonymousUser()class JWTAuthMiddleware(BaseMiddleware):    async def __call__(self, scope, receive, send):        query_string = scope.get(
```

এখন কী হলো?

1. WebSocket connection এলো।
2. Middleware URL থেকে Token নিল।
3. JWT Token Validate করল।
4. Database থেকে User বের করল।
5. User-কে `scope["user"]`-এ রাখল।

এখানে `database_sync_to_async` ব্যবহার করেছি কারণ Django ORM synchronous।

Security note

Query-string token production-এর জন্য আদর্শ নয়। URL logs বা monitoring-এ token প্রকাশ হতে পারে। Production-এ Secure, HttpOnly, SameSite cookie-based JWT authentication বা অন্য নিরাপদ token transport ব্যবহার করবে। Token অবশ্যই short-lived হবে এবং WebSocket connection WSS দিয়ে চলবে।

# 10. Private Chat Consumer

এবার আমাদের আসল কাজ!

`chat/consumers.py`:

```
import jsonfrom channels.generic.websocket import AsyncJsonWebsocketConsumerfrom channels.db import database_sync_to_asyncfrom django.contrib.auth.models import AnonymousUserfrom .models import Conversation, Messageclass PrivateChatConsumer(AsyncJsonWebsocketConsumer):    async def connect(self):        self.user = self.scope["user"]        if not self.user.is_authenticated:            await self.close(code=4001)            return        self.conversation_id = self.scope["url_route"]["kwargs"][            "conversation_id"        ]        # Check conversation permission        conversation = await self.get_conversation()        if conversation is None:            await self.close(code=4003)            return        self.room_group_name = f"private_chat_{self.conversation_id}"        await self.channel_layer.group_add(            self.room_group_name,
```

এখানে খুব ভালো করে তিনটি বিষয় বোঝো।

A. Authentication

```
self.user = self.scope["user"]
```

JWT Middleware থেকে authenticated user পেয়েছি।

B. Authorization

```
conversation = await self.get_conversation()if conversation is None:    await self.close(code=4003)    return
```

User Conversation-এর Participant না হলে তাকে ঢুকতে দেব না।

C. Database + Broadcasting

```
saved_message = await self.save_message(message)
```

প্রথমে PostgreSQL-এ Message Save করছি।

তারপর:

```
await self.channel_layer.group_send(...)
```

এর মাধ্যমে একই Conversation-এর সব WebSocket Connection-এ Message পাঠাচ্ছি।

এখানে Sender-ও তার নিজের message broadcast-এর মাধ্যমে পাবে।

# 11. WebSocket Routing

`chat/routing.py`:

```
from django.urls import pathfrom .consumers import PrivateChatConsumerwebsocket_urlpatterns = [    path(        "ws/chat/<int:conversation_id>/",        PrivateChatConsumer.as_asgi()    ),]
```

`config/asgi.py`:

```
import osos.environ.setdefault(    "DJANGO_SETTINGS_MODULE",    "config.settings")from django.core.asgi import get_asgi_applicationdjango_asgi_app = get_asgi_application()from channels.routing import ProtocolTypeRouter, URLRouterfrom chat.routing import websocket_urlpatternsfrom chat.middleware import JWTAuthMiddlewareapplication = ProtocolTypeRouter({    "http": django_asgi_app,    "websocket": JWTAuthMiddleware(        URLRouter(websocket_urlpatterns)    ),})
```

এখন একই ASGI server-এ HTTP এবং WebSocket দুই ধরনের connection handle হবে।

# 12. DRF দিয়ে Conversation API তৈরি করি

এখন Frontend থেকে User select করে Private Chat শুরু করতে হবে।

আমরা দুটি API তৈরি করব:

| Method | Endpoint                              | কাজ                             |
| ------ | ------------------------------------- | ------------------------------- |
| POST   | `/api/chat/conversations/`            | নতুন Conversation তৈরি বা পাওয়া |
| GET    | `/api/chat/conversations/`            | নিজের সব Conversation           |
| GET    | `/api/chat/conversations/1/messages/` | Chat History                    |

## A. Serializers

`chat/serializers.py`:

```
from rest_framework import serializersfrom .models import Conversation, Messageclass MessageSerializer(serializers.ModelSerializer):    sender_name = serializers.CharField(        source="sender.username",        read_only=True    )    class Meta:        model = Message        fields = [            "id",            "sender",            "sender_name",            "content",            "created_at",            "is_read",        ]class ConversationSerializer(serializers.ModelSerializer):    other_user = serializers.SerializerMethodField()    class Meta:        model = Conversation        fields = [            "id",            "other_user",            "created_at",        ]    def get_other_user(self, obj):
```

## B. API Views

`chat/views.py`:

```
from django.contrib.auth import get_user_modelfrom django.db.models import Qfrom django.shortcuts import get_object_or_404from rest_framework.views import APIViewfrom rest_framework.response import Responsefrom rest_framework.permissions import IsAuthenticatedfrom rest_framework import statusfrom .models import Conversation, Messagefrom .serializers import (    ConversationSerializer,    MessageSerializer,)from .services import get_or_create_conversationUser = get_user_model()class ConversationListCreateAPIView(APIView):    permission_classes = [IsAuthenticated]    def get(self, request):        conversations = Conversation.objects.filter(            Q(user1=request.user) |            Q(user2=request.user)        ).order_by("-created_at")        serializer = ConversationSerializer(            conversations,            many=True,            context={"request": request}
```

এখানে গুরুত্বপূর্ণ:

```
Q(user1=request.user) | Q(user2=request.user)
```

এটি নিশ্চিত করছে, User শুধু নিজের Conversation দেখতে পারবে।

Message History-তে সর্বশেষ ৫০টি Message আনা হচ্ছে।

Production-এ আরও বড় Chat History-এর জন্য cursor বা page-based pagination ব্যবহার করবে।

## C. URL Configuration

`chat/urls.py`:

```
from django.urls import pathfrom .views import (    ConversationListCreateAPIView,    MessageHistoryAPIView,)urlpatterns = [    path(        "conversations/",        ConversationListCreateAPIView.as_view()    ),    path(        "conversations/<int:conversation_id>/messages/",        MessageHistoryAPIView.as_view()    ),]
```

`config/urls.py`:

```
from django.urls import path, includefrom rest_framework_simplejwt.views import (    TokenObtainPairView,    TokenRefreshView,)urlpatterns = [    path("api/token/", TokenObtainPairView.as_view()),    path("api/token/refresh/", TokenRefreshView.as_view()),    path("api/chat/", include("chat.urls")),]
```

# 13. Database Migration

এখন Terminal-এ:

```
python manage.py makemigrations
python manage.py migrate
```

Redis চালু করো:

```
docker start redis
```

তারপর Django ASGI server চালাও:

```
uvicorn config.asgi:application --reload
```

এখন Backend-এর REST API এবং WebSocket প্রস্তুত।

# 14. Next.js Frontend তৈরি করি

এবার Frontend-এর পালা।

Next.js Project তৈরি করো:

```
npx create-next-app@latest frontend
```

আমাদের Frontend Structure:

```
frontend/
│
├── app/
│   ├── login/
│   │   └── page.tsx
│   │
│   ├── chat/
│   │   └── [id]/
│   │       └── page.tsx
│   │
│   └── page.tsx
│
├── components/
│   └── ChatWindow.tsx
│
└── lib/
    └── api.ts
```

## A. API Configuration

`lib/api.ts`:

```
export const API_URL =
  process.env.NEXT_PUBLIC_API_URL ||
  "http://localhost:8000";

export const WS_URL =
  process.env.NEXT_PUBLIC_WS_URL ||
  "ws://localhost:8000";
```

`.env.local`:

```
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_WS_URL=ws://localhost:8000
```

## B. Login Page

`app/login/page.tsx`:

```
"use client";

import { useState } from "react";
import { API_URL } from "@/lib/api";

export default function LoginPage() {

  const [username, setUsername] = useState("");
  const [password, setPassword] = useState("");

  async function handleLogin(e: React.FormEvent) {

    e.preventDefault();

    const response = await fetch(
      `${API_URL}/api/token/`,
      {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify({
          username,
          password,
        }),
      }
    );

    const data = await response.json();

    if (!response.ok) {
      alert("Login failed");
      return;
    }

    // Demo only: production-এ HttpOnly cookie ব্যবহার করবে
    localStorage.setItem("access", data.access);
    localStorage.setItem("refresh", data.refresh);

    window.location.href = "/";
  }

  return (
    <form onSubmit={handleLogin}>
      <h1>Login</h1>

      <input
        placeholder="Username"
        value={username}
        onChange={(e) => setUsername(e.target.value)}
      />

      <input
        type="password"
        placeholder="Password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
      />

      <button type="submit">Login</button>
    </form>
  );
}
```

এখানে `localStorage` শুধু শেখার সুবিধার্থে ব্যবহার করেছি। Production-এ JavaScript-accessible storage-এ দীর্ঘমেয়াদি JWT রাখা XSS-এর ঝুঁকি বাড়ায়। Secure HttpOnly Cookie-based authentication ভালো বিকল্প।

# 15. Next.js WebSocket Chat Component

এখন সবচেয়ে গুরুত্বপূর্ণ অংশ।

`components/ChatWindow.tsx`:

```

"use client";

import { useEffect, useState } from "react";
import { WS_URL } from "@/lib/api";

interface Message {
  id: number;
  message: string;
  sender_id: number;
  created_at: string;
}

interface Props {
  conversationId: number;
  currentUserId: number;
}

export default function ChatWindow({
  conversationId,
  currentUserId,
}: Props) {

  const [messages, setMessages] = useState<Message[]>([]);
  const [input, setInput] = useState("");
  const [connected, setConnected] = useState(false);

  useEffect(() => {

    const token = localStorage.getItem("access");

    if (!token) return;

    let socket: WebSocket;

    // Load previous messages
    async function loadHistory() {

      const response = await fetch(
        `${process.env.NEXT_PUBLIC_API_URL}/api/chat/conversations/${conversationId}/messages/`,
        {
          headers: {
            Authorization: `Bearer ${token}`,
          },
        }
      );

      if (response.ok) {
        const data = await response.json();
        setMessages(data);
      }
    }

    loadHistory();

    // Connect WebSocket
    socket = new WebSocket(
      `${WS_URL}/ws/chat/${conversationId}/?token=${encodeURIComponent(token)}`
    );

    socket.onopen = () => {
      setConnected(true);
      console.log("WebSocket connected");
    };

    socket.onmessage = (event) => {

      const data: Message = JSON.parse(event.data);

      setMessages((previous) => {

        // Prevent duplicate message
        if (previous.some((m) => m.id === data.id)) {
          return previous;
        }

        return [...previous, data];
      });
    };

    socket.onclose = () => {
      setConnected(false);
      console.log("WebSocket disconnected");
    };

    return () => {
      socket.close();
    };

  }, [conversationId]);

  function sendMessage() {

    if (!input.trim()) return;

    // Only send when connected
    if (!socketReady) return;

    socketReady.send(JSON.stringify({
      message: input,
    }));

    setInput("");
  }

  return (
    <div>

      <h2>Private Chat</h2>

      <p>
        Status: {connected ? "Online" : "Offline"}
      </p>

      <div>
        {messages.map((msg) => (

          <div key={msg.id}>

            <strong>
              {msg.sender_id === currentUserId
                ? "You"
                : "Other User"}
            </strong>

            <p>{msg.message ?? msg.content}</p>

          </div>

        ))}
      </div>

      <input
        value={input}
        onChange={(e) => setInput(e.target.value)}
        placeholder="Write message..."
      />

      <button
        onClick={sendMessage}
        disabled={!connected}
      >
        Send
      </button>

    </div>
  );
}

```

একটি ছোট সংশোধন প্রয়োজন: উপরের Component-এ `socketReady`-কে `useEffect`-এর বাইরে ব্যবহার করার জন্য WebSocket instance-টি `useRef`-এ রাখতে হবে। নিচে সেই সঠিক version-এর গুরুত্বপূর্ণ অংশ দেখো:

```
import { useRef } from "react";

// Component-এর ভিতরে:
const socketRef = useRef<WebSocket | null>(null);

// WebSocket তৈরি করার পরে:
socketRef.current = socket;

// Send function:
function sendMessage() {
  const socket = socketRef.current;

  if (!input.trim() || socket?.readyState !== WebSocket.OPEN) {
    return;
  }

  socket.send(JSON.stringify({
    message: input,
  }));

  setInput("");
}

// Cleanup:
return () => {
  socketRef.current?.close();
  socketRef.current = null;
};
```

এভাবে `socketReady`-এর scope সমস্যা থাকবে না। উপরের প্রথম Component-এর `socketReady` reference-গুলো এই `socketRef` implementation দিয়ে প্রতিস্থাপন করবে।

# 16. Chat Page তৈরি করি

`app/chat/[id]/page.tsx`:

```
"use client";

import { useParams } from "next/navigation";
import ChatWindow from "@/components/ChatWindow";

export default function ChatPage() {

  const params = useParams();

  const conversationId = Number(params.id);

  // Demo value; production-এ authenticated profile API থেকে নেবে
  const currentUserId = 1;

  return (
    <main>
      <ChatWindow
        conversationId={conversationId}
        currentUserId={currentUserId}
      />
    </main>
  );
}
```

এখন URL:

```
http://localhost:3000/chat/1
```

এখানে `1` হচ্ছে Conversation ID।

`currentUserId = 1` শুধু demo-এর জন্য। বাস্তবে `/api/me/` endpoint থেকে authenticated user-এর ID নিতে হবে।

# 17. Next.js থেকে Conversation তৈরি

ধরো, User List থেকে তুমি Karim-কে select করলে।

```
async function startChat(userId: number) {

  const token = localStorage.getItem("access");

  const response = await fetch(
    `${API_URL}/api/chat/conversations/`,
    {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        Authorization: `Bearer ${token}`,
      },
      body: JSON.stringify({
        user_id: userId,
      }),
    }
  );

  if (!response.ok) {
    throw new Error("Could not create conversation");
  }

  const conversation = await response.json();

  window.location.href = `/chat/${conversation.id}`;
}
```

এখন User select করলেই Conversation পাওয়া যাবে।

# 18. পুরো Application-এর Workflow

## Private Chat Flow

1. User Login

   Next.js → DRF → JWT Access Token
2. Start Conversation

   Next.js → DRF → PostgreSQL
3. Load Previous Messages

   Next.js → DRF → PostgreSQL
4. Connect WebSocket

   Next.js → ASGI → JWT Middleware
5. Check Permission

   Django নিশ্চিত করবে User Conversation-এর Participant কি না।
6. Send Message

   Next.js → Channels Consumer
7. Save Message

   Consumer → PostgreSQL
8. Broadcast Message

   Consumer → Redis → Group → Other Consumer
9. Receive Message

   Other User-এর Next.js UI-তে message প্রদর্শিত হবে।

# 19. Production-এ যাওয়ার আগে গুরুত্বপূর্ণ বিষয়

এই শিক্ষামূলক implementation-এ মূল architecture তৈরি হয়েছে। Production-ready করতে আরও কিছু কাজ প্রয়োজন।

| বিষয়          | কী করতে হবে                    |
| ------------- | ------------------------------ |
| JWT Security  | HttpOnly Cookie, token expiry  |
| WebSocket     | WSS এবং reconnect              |
| Database      | Message pagination             |
| Security      | Rate limiting, validation      |
| Delivery      | Message acknowledgement        |
| Read Status   | Receiver-এর read event         |
| Online Status | Redis presence tracking        |
| Deployment    | Redis + PostgreSQL + ASGI      |
| Frontend      | WebSocket lifecycle management |

বিশেষ করে দুটি বিষয় মনে রাখবে:

- `onclose` হলে automatic reconnect implement করতে হবে।
- Message save হওয়ার পর broadcast-এর আগে worker crash করলে message database-এ থাকবে, কিন্তু live broadcast নাও হতে পারে। Production-এ reliable event delivery-এর জন্য transactional outbox বা reconciliation strategy বিবেচনা করতে হবে।

এছাড়া Next.js ও Django আলাদা origin-এ থাকলে Django-তে CORS configuration করতে হবে। WebSocket-এর জন্য আলাদাভাবে `OriginValidator` বা `AllowedHostsOriginValidator` ব্যবহার করে origin restrict করবে।

# 20. এখন তোমার Learning Challenge

আমরা পরবর্তী পর্যায়ে তিনটি Advanced Feature যোগ করব।

Feature 1: Online / Offline Status

একজন User WebSocket connect করলে Online এবং disconnect করলে Offline দেখাবে।

Feature 2: Typing Indicator

Rahim যখন message লিখবে, Karim দেখতে পাবে: `Rahim is typing...`

Feature 3: Delivered / Seen Status

Message পাঠানো, পৌঁছানো এবং পড়া হয়েছে কি না দেখাবে।

পরবর্তী কোনটি শিখতে চাও?

Online / Offline Status

Typing Indicator

Delivered / Seen Status

সবগুলো একসাথে — Complete Advanced Chat

পরবর্তী Lesson শুরু করি

আমার পরামর্শ: তিনটি Feature একসাথে শেখো। তাহলে তোমার Chat Application অনেক বেশি বাস্তব ও পূর্ণাঙ্গ হবে।

----------
এবার আমরা তোমার Private Chat Application-কে আরও Advanced করব। এবার তিনটি Feature একসঙ্গে implement করব:

1. Online / Offline Status — কে এখন Online আছে।
2. Typing Indicator — কে Message লিখছে।
3. Delivered / Seen Status — Message পৌঁছেছে এবং পড়া হয়েছে কি না।

আমরা Django Channels + Redis + PostgreSQL + DRF + JWT + Next.js দিয়েই পুরো System তৈরি করব।

এবারের implementation-এ একটা গুরুত্বপূর্ণ বিষয়ও ঠিক করব: একই User-এর একাধিক browser/tab থাকলে Online Status যেন ভুলভাবে Offline না হয়ে যায়।

# 1. Final Architecture

Next.js Chat UI

Messages • Typing • Online • Seen

REST API

History / Authentication

WebSocket

Live Events

Django Channels Consumer

Authentication • Permission • Event Handling

PostgreSQL

Messages / Receipts

Redis

Groups / Presence / Events

আমাদের WebSocket Eventগুলো হবে:

| Event          | কাজ               |
| -------------- | ----------------- |
| `chat_message` | নতুন Message      |
| `typing`       | Typing শুরু       |
| `stop_typing`  | Typing বন্ধ       |
| `presence`     | Online / Offline  |
| `delivered`    | Message পৌঁছেছে   |
| `seen`         | Message পড়া হয়েছে |

# 2. Database Design

আমরা আগের `Conversation` এবং `Message` Model ব্যবহার করব।

এবার Message-এ Delivery এবং Seen Status-এর জন্য আলাদা Model যোগ করব।

কেন আলাদা Model?

কারণ একটি Message Group Chat-এ একাধিক User-কে পাঠানো যেতে পারে। প্রত্যেক Receiver-এর Delivery Status আলাদা হতে পারে। Private Chat দিয়েই শুরু করছি, কিন্তু এই Design পরে Group Chat-এও কাজে লাগবে।

`chat/models.py`:

```
from django.db import modelsfrom django.conf import settingsfrom django.db.models import Q, Fclass Conversation(models.Model):    user1 = models.ForeignKey(        settings.AUTH_USER_MODEL,        on_delete=models.CASCADE,        related_name="conversations_as_user1"    )    user2 = models.ForeignKey(        settings.AUTH_USER_MODEL,        on_delete=models.CASCADE,        related_name="conversations_as_user2"    )    created_at = models.DateTimeField(auto_now_add=True)    class Meta:        constraints = [            models.CheckConstraint(                condition=Q(user1__lt=F("user2")),                name="conversation_users_ordered"            ),            models.UniqueConstraint(                fields=["user1", "user2"],                name="unique_private_conversation"            ),        ]class Message(models.Model):
```

এখন Database Relationship:

```
Conversation
    |
    | 1:N
    |
  Message
    |
    | 1:N
    |
MessageReceipt
    |
    | N:1
    |
  Recipient
```

একটি Message-এর জন্য Receiver-এর Receipt তৈরি হবে।

# 3. Redis Presence Architecture

Online Status-এর জন্য Redis ব্যবহার করব।

একটি গুরুত্বপূর্ণ ভুল এড়িয়ে চলতে হবে:

```
online_users.add(user_id)
```

এভাবে শুধু Online User-এর Set রাখলে একই User-এর দুটি Browser থাকলে একটি Browser Disconnect করলেই User Offline হয়ে যেতে পারে।

তাই আমরা প্রতিটি Connection-এর জন্য আলাদা ID রাখব।

উদাহরণ:

```
User 5
  ├── Connection A
  ├── Connection B
  └── Connection C
```

যতক্ষণ অন্তত একটি Connection থাকবে, User Online থাকবে।

Redis Key:

```
presence:user:5
```

Value:

```
Connection A
Connection B
Connection C
```

এখানে Redis-এর TTL এবং heartbeat ব্যবহার করব, যাতে browser crash করলে stale connection পরিষ্কার করা যায়।

# 3. Redis Presence Service

এবার Redis-এর সঙ্গে কাজ করার জন্য আলাদা Service তৈরি করব।

Install:

```
pip install redis
```

`chat/presence.py`:

```
import timefrom redis.asyncio import Redisredis_client = Redis.from_url(    "redis://127.0.0.1:6379/1",    decode_responses=True)CONNECTION_TTL = 60ADD_SCRIPT = """redis.call('ZREMRANGEBYSCORE', KEYS[1], '-inf', ARGV[1])redis.call('ZADD', KEYS[1], 'NX', ARGV[2], ARGV[3])redis.call('EXPIRE', KEYS[1], ARGV[4])return redis.call('ZCARD', KEYS[1])"""HEARTBEAT_SCRIPT = """redis.call('ZREMRANGEBYSCORE', KEYS[1], '-inf', ARGV[1])redis.call('ZADD', KEYS[1], ARGV[2], ARGV[3])redis.call('EXPIRE', KEYS[1], ARGV[4])return redis.call('ZCARD', KEYS[1])"""REMOVE_SCRIPT = """redis.call('ZREMRANGEBYSCORE', KEYS[1], '-inf', ARGV[1])redis.call('ZREM', KEYS[1], ARGV[2])local count = redis.call('ZCARD', KEYS[1])if count == 0 then    redis.call('DEL', KEYS[1])
```

এখানে আমরা Redis Sorted Set ব্যবহার করেছি।

প্রতিটি Connection-এর সঙ্গে Expiry Timestamp রাখা হচ্ছে।

```
presence:user:5

connection-a → expiry timestamp
connection-b → expiry timestamp
connection-c → expiry timestamp
```

প্রতি ২০ সেকেন্ডে heartbeat পাঠানো হবে।

৬০ সেকেন্ড heartbeat না পেলে connection-টি expired হিসেবে গণ্য হবে।

এতে browser crash হলেও পুরোনো connection অনন্তকাল Online থাকবে না।

# 4. Backend Consumer – Complete Advanced Version

এবার আগের `consumers.py`-কে replace করব।

এখানে থাকবে:

- JWT authentication
- Private conversation permission
- Message persistence
- Message broadcasting
- Online/offline notification
- Typing notification
- Delivered receipt
- Seen receipt
- Heartbeat

`chat/consumers.py`:

```
import uuidfrom channels.generic.websocket import AsyncJsonWebsocketConsumerfrom channels.db import database_sync_to_asyncfrom django.db import transactionfrom django.utils import timezonefrom .models import Conversation, Message, MessageReceiptfrom .presence import (    add_connection,    remove_connection,    heartbeat,    is_online,)class PrivateChatConsumer(AsyncJsonWebsocketConsumer):    async def connect(self):        self.user = self.scope["user"]        if not self.user.is_authenticated:            await self.close(code=4001)            return        self.conversation_id = self.scope["url_route"]["kwargs"][            "conversation_id"        ]        conversation = await self.get_conversation()        if conversation is None:
```

এখানে তিনটি Advanced বিষয় ভালো করে বুঝবে।

১. Message আগে Database-এ Save হচ্ছে।

তারপর Redis Group-এ Broadcast হচ্ছে।

২. Delivered এবং Seen আলাদা।

- Delivered: Receiver-এর WebSocket Consumer Message পেয়েছে।
- Seen: Receiver-এর Client Message পড়ার acknowledgement পাঠিয়েছে।

৩. একই Message একাধিক Tab-এ এলে duplicate receipt তৈরি হবে না।

কারণ `MessageReceipt`-এ Unique Constraint রয়েছে এবং status update idempotent।

একটি সীমাবদ্ধতা মনে রাখবে: Browser বন্ধ হয়ে গেলে `disconnect()` সবসময় execute হয় না। Heartbeat TTL expired connection পরিষ্কার করে, কিন্তু তার Offline event সঙ্গে সঙ্গে broadcast করার জন্য background cleanup worker প্রয়োজন। Production-এ Celery Beat বা অন্য scheduled worker দিয়ে expired presence পরিষ্কার করে status broadcast করবে।

# 5. Frontend – Next.js Advanced Chat

এখন Frontend তৈরি করব।

আমাদের Chat UI-তে থাকবে:

Karim

● Online

Hello! How are you?

10:30 AM

I am fine!

10:31 AM

Karim is typing...

Write a message...

## A. TypeScript Interface

`types/chat.ts`:

```

export interface ChatMessage {
  id: number;
  content: string;
  sender_id: number;
  created_at: string;
  delivered_at: string | null;
  seen_at: string | null;
}

export interface SocketEvent {
  type: string;
  id?: number;
  content?: string;
  sender_id?: number;
  message_id?: number;
  user_id?: number;
  username?: string;
  online?: boolean;
  is_typing?: boolean;
  status?: "delivered" | "seen";
  updated_at?: string;
  created_at?: string;
}

```

## B. Complete ChatWindow Component

এবার আগের ChatWindow-এর পরিবর্তে এই Component ব্যবহার করো।

`components/ChatWindow.tsx`:

```

"use client";

import { useEffect, useRef, useState } from "react";
import { API_URL, WS_URL } from "@/lib/api";
import type { ChatMessage, SocketEvent } from "@/types/chat";

interface Props {
  conversationId: number;
  currentUserId: number;
}

export default function ChatWindow({
  conversationId,
  currentUserId,
}: Props) {

  const [messages, setMessages] = useState<ChatMessage[]>([]);
  const [input, setInput] = useState("");
  const [connected, setConnected] = useState(false);
  const [online, setOnline] = useState(false);
  const [typing, setTyping] = useState(false);

  const socketRef = useRef<WebSocket | null>(null);
  const typingTimer = useRef<ReturnType<typeof setTimeout> | null>(null);
  const isTypingRef = useRef(false);

  useEffect(() => {

    let active = true;
    let socket: WebSocket | null = null;
    let heartbeatTimer: ReturnType<typeof setInterval> | null = null;

    async function initialize() {

      const token = localStorage.getItem("access");

      if (!token) return;

      try {

        // 1. Load chat history
        const response = await fetch(
          `${API_URL}/api/chat/conversations/${conversationId}/messages/`,
          {
            headers: {
              Authorization: `Bearer ${token}`,
            },
          }
        );

        if (!response.ok) {
          throw new Error("Unable to load messages");
        }

        const history: ChatMessage[] = await response.json();

        if (!active) return;

        setMessages(history);

        // 2. Connect WebSocket
        socket = new WebSocket(
          `${WS_URL}/ws/chat/${conversationId}/?token=${encodeURIComponent(token)}`
        );

        socketRef.current = socket;

        socket.onopen = () => {

          if (!active) return;

          setConnected(true);

          heartbeatTimer = setInterval(() => {

            if (socket?.readyState === WebSocket.OPEN) {
              socket.send(JSON.stringify({
                type: "heartbeat"
              }));
            }

          }, 20000);

          // Mark previous incoming messages as seen
          if (document.visibilityState === "visible") {

            history
              .filter(m => m.sender_id !== currentUserId)
              .filter(m => !m.seen_at)
              .forEach(m => {

                socket?.send(JSON.stringify({
                  type: "seen",
                  message_id: m.id
                }));

              });
          }
        };

        // 3. Receive WebSocket events
        socket.onmessage = (event) => {

          const data: SocketEvent = JSON.parse(event.data);

          switch (data.type) {

            case "new_message": {

              if (
                data.id === undefined ||
                data.sender_id === undefined
              ) return;

              const message: ChatMessage = {
                id: data.id,
                content: data.content ?? "",
                sender_id: data.sender_id,
                created_at: data.created_at ?? new Date().toISOString(),
                delivered_at: null,
                seen_at: null,
              };

              setMessages(previous => {

                if (previous.some(m => m.id === message.id)) {
                  return previous;
                }

                return [...previous, message];
              });

              // Receiver acknowledges that message was seen
              if (
                message.sender_id !== currentUserId &&
                document.visibilityState === "visible"
              ) {

                socket?.send(JSON.stringify({
                  type: "seen",
                  message_id: message.id
                }));
              }

              break;
            }

            case "presence_snapshot":
            case "presence": {

              if (data.user_id !== currentUserId && data.online !== undefined) {
                setOnline(data.online);
              }

              break;
            }

            case "typing": {

              if (data.user_id !== currentUserId) {
                setTyping(Boolean(data.is_typing));
              }

              break;
            }

            case "receipt_update": {

              if (
                data.message_id === undefined ||
                !data.status
              ) return;

              setMessages(previous =>
                previous.map(message => {

                  if (message.id !== data.message_id) {
                    return message;
                  }

                  return {
                    ...message,

                    delivered_at:
                      data.status === "delivered"
                        ? data.updated_at ?? message.delivered_at
                        : message.delivered_at,

                    seen_at:
                      data.status === "seen"
                        ? data.updated_at ?? message.seen_at
                        : message.seen_at,
                  };

                })
              );

              break;
            }

          }
        };

        socket.onclose = () => {

          if (!active) return;

          setConnected(false);
          setTyping(false);
          setOnline(false);
        };

        socket.onerror = () => {
          console.error("WebSocket connection error");
        };

      } catch (error) {

        console.error(error);

      }
    }

    initialize();

    return () => {

      active = false;

      if (typingTimer.current) {
        clearTimeout(typingTimer.current);
      }

      if (heartbeatTimer) {
        clearInterval(heartbeatTimer);
      }

      socket?.close();

      socketRef.current = null;

      setConnected(false);
      setTyping(false);

    };

  }, [conversationId, currentUserId]);

  // Send message
  function sendMessage() {

    const socket = socketRef.current;

    if (
      !input.trim() ||
      socket?.readyState !== WebSocket.OPEN
    ) return;

    socket.send(JSON.stringify({
      type: "message",
      content: input.trim(),
    }));

    setInput("");

    stopTyping();
  }

  // Typing indicator
  function handleTyping(value: string) {

    setInput(value);

    const socket = socketRef.current;

    if (socket?.readyState !== WebSocket.OPEN) return;

    if (!isTypingRef.current && value.trim()) {

      isTypingRef.current = true;

      socket.send(JSON.stringify({
        type: "typing"
      }));
    }

    if (typingTimer.current) {
      clearTimeout(typingTimer.current);
    }

    typingTimer.current = setTimeout(() => {
      stopTyping();
    }, 1500);
  }

  function stopTyping() {

    if (typingTimer.current) {
      clearTimeout(typingTimer.current);
      typingTimer.current = null;
    }

    if (!isTypingRef.current) return;

    isTypingRef.current = false;

    const socket = socketRef.current;

    if (socket?.readyState === WebSocket.OPEN) {

      socket.send(JSON.stringify({
        type: "stop_typing"
      }));
    }
  }

  return (

    <div className="max-w-2xl mx-auto border rounded-xl p-4">

      {/* Header */}

      <div className="flex justify-between border-b pb-3">

        <h2 className="font-bold">
          Private Chat
        </h2>

        <span className={online ? "text-green-600" : "text-gray-500"}>
          {online ? "● Online" : "● Offline"}
        </span>

      </div>

      {/* Connection status */}

      <p className="text-sm text-gray-500 py-2">
        {connected ? "Connected" : "Connecting..."}
      </p>

      {/* Messages */}

      <div className="h-96 overflow-y-auto space-y-3 py-4">

        {messages.map(message => {

          const own = message.sender_id === currentUserId;

          return (

            <div
              key={message.id}
              className={`flex ${own ? "justify-end" : "justify-start"}`}
            >

              <div
                className={`rounded-xl p-3 max-w-[80%] ${
                  own
                    ? "bg-blue-600 text-white"
                    : "bg-gray-200 text-black"
                }`}
              >

                <p>{message.content}</p>

                <div className="text-xs mt-2 opacity-75">

                  {new Date(message.created_at).toLocaleTimeString()}

                  {own && (
                    <span className="ml-2">
                      {message.seen_at
                        ? "✓✓ Seen"
                        : message.delivered_at
                        ? "✓✓ Delivered"
                        : "✓ Sent"}
                    </span>
                  )}

                </div>

              </div>

            </div>

          );

        })}

      </div>

      {/* Typing Indicator */}

      {typing && (
        <p className="text-sm text-gray-500 mb-2">
          Other user is typing...
        </p>
      )}

      {/* Message Input */}

      <div className="flex gap-2">

        <input
          value={input}
          onChange={e => handleTyping(e.target.value)}
          onBlur={stopTyping}
          onKeyDown={e => {
            if (e.key === "Enter") sendMessage();
          }}
          placeholder="Write a message..."
          className="border rounded-lg p-2 flex-1"
        />

        <button
          onClick={sendMessage}
          disabled={!connected || !input.trim()}
          className="bg-blue-600 text-white px-5 rounded-lg disabled:opacity-50"
        >
          Send
        </button>

      </div>

    </div>
  );
}

```

এখানে Frontend-এর কাজ:

- `presence` event এলে Online Status update হবে।
- `typing` event এলে Typing Indicator দেখা যাবে।
- `new_message` এলে Message UI-তে যুক্ত হবে।
- `receipt_update` এলে Delivered / Seen Status update হবে।
- প্রতি ২০ সেকেন্ডে Heartbeat যাবে।

নোট: এই Component-এ Seen Event পাঠানো হচ্ছে Chat Window visible থাকলে। Production-এ Tab visibility পরিবর্তন হলে এবং message viewport-এ দৃশ্যমান হলে Seen পাঠানো উচিত। শুধু message receive করলেই সেটি পড়া হয়েছে ধরে নেওয়া সবসময় সঠিক নয়।

# 6. History API Serializer Update

Frontend এখন Message History-তে `delivered_at` এবং `seen_at` চাচ্ছে।

তাই `chat/serializers.py`:

```
from rest_framework import serializersfrom .models import Messageclass MessageSerializer(serializers.ModelSerializer):    delivered_at = serializers.SerializerMethodField()    seen_at = serializers.SerializerMethodField()    class Meta:        model = Message        fields = [            "id",            "sender",            "content",            "created_at",            "delivered_at",            "seen_at",        ]    def get_receipt(self, obj):        user = self.context["request"].user        if obj.conversation.user1_id == user.id:            recipient_id = obj.conversation.user2_id        else:            recipient_id = obj.conversation.user1_id        return next(            (                receipt
```

`chat/views.py`-এর History API-তে QuerySet-টি এমন করবে:

```
messages = (    Message.objects    .filter(conversation=conversation)    .select_related("sender", "conversation")    .prefetch_related("receipts")    .order_by("-created_at")[:50])serializer = MessageSerializer(    reversed(list(messages)),    many=True,    context={"request": request})
```

এতে প্রতিটি Message-এর Receipt আলাদাভাবে Database Query করতে হবে না।

# 7. Current User API

আগের Demo-তে `currentUserId = 1` hardcode করেছিলাম। সেটা বাদ দেব।

`accounts/views.py`:

```
from rest_framework.views import APIViewfrom rest_framework.response import Responsefrom rest_framework.permissions import IsAuthenticatedclass MeAPIView(APIView):    permission_classes = [IsAuthenticated]    def get(self, request):        return Response({            "id": request.user.id,            "username": request.user.username,            "email": request.user.email,        })
```

`accounts/urls.py`:

```
from django.urls import pathfrom .views import MeAPIViewurlpatterns = [    path("me/", MeAPIView.as_view()),]
```

`config/urls.py`-তে যোগ করো:

```
path("api/", include("accounts.urls")),
```

এখন Next.js থেকে authenticated user-এর ID পাওয়া যাবে।

# 8. Next.js Chat Page

`app/chat/[id]/page.tsx`:

```

"use client";

import { useEffect, useState } from "react";
import { useParams } from "next/navigation";

import ChatWindow from "@/components/ChatWindow";
import { API_URL } from "@/lib/api";

export default function ChatPage() {

  const params = useParams();

  const conversationId = Number(params.id);

  const [userId, setUserId] = useState<number | null>(null);

  useEffect(() => {

    async function loadUser() {

      const token = localStorage.getItem("access");

      if (!token) return;

      const response = await fetch(
        `${API_URL}/api/me/`,
        {
          headers: {
            Authorization: `Bearer ${token}`,
          },
        }
      );

      if (!response.ok) return;

      const user = await response.json();

      setUserId(user.id);
    }

    loadUser();

  }, []);

  if (!userId) {
    return <p>Loading chat...</p>;
  }

  return (

    <main className="p-6">

      <ChatWindow
        conversationId={conversationId}
        currentUserId={userId}
      />

    </main>
  );
}

```

# 9. JWT Middleware এবং ASGI Security

আগের Lesson-এর `JWTAuthMiddleware` ব্যবহার করবে। সম্পূর্ণ implementation আবার দিয়ে দিচ্ছি, যাতে এই Project আলাদা করেও চালাতে পারো।

`chat/middleware.py`:

```
from urllib.parse import parse_qsfrom channels.middleware import BaseMiddlewarefrom channels.db import database_sync_to_asyncfrom django.contrib.auth import get_user_modelfrom django.contrib.auth.models import AnonymousUserfrom rest_framework_simplejwt.tokens import AccessTokenfrom rest_framework_simplejwt.exceptions import TokenErrorUser = get_user_model()@database_sync_to_asyncdef get_user(token):    try:        access = AccessToken(token)        return User.objects.get(            id=access["user_id"],            is_active=True        )    except (TokenError, User.DoesNotExist, KeyError):        return AnonymousUser()class JWTAuthMiddleware(BaseMiddleware):    async def __call__(self, scope, receive, send):
```

`config/asgi.py`:

```
import osos.environ.setdefault(    "DJANGO_SETTINGS_MODULE",    "config.settings")from django.core.asgi import get_asgi_applicationdjango_asgi_app = get_asgi_application()from channels.routing import (    ProtocolTypeRouter,    URLRouter)from channels.security.websocket import OriginValidatorfrom chat.middleware import JWTAuthMiddlewarefrom chat.routing import websocket_urlpatternsapplication = ProtocolTypeRouter({    "http": django_asgi_app,    "websocket": OriginValidator(        JWTAuthMiddleware(            URLRouter(websocket_urlpatterns)        ),        [            "http://localhost:3000",        ]    ),
```

এখানে `OriginValidator` শুধু নির্দিষ্ট Frontend Origin থেকে WebSocket connection অনুমোদন করছে।

Production-এ তোমার আসল Frontend Domain বসাবে।

# 10. Django Settings – Final Configuration

`settings.py`-তে এই Configuration নিশ্চিত করো:

```
INSTALLED_APPS = [    "django.contrib.admin",    "django.contrib.auth",    "django.contrib.contenttypes",    "django.contrib.sessions",    "django.contrib.messages",    "django.contrib.staticfiles",    "rest_framework",    "channels",    "accounts",    "chat",]ASGI_APPLICATION = "config.asgi.application"CHANNEL_LAYERS = {    "default": {        "BACKEND": "channels_redis.core.RedisChannelLayer",        "CONFIG": {            "hosts": [                "redis://127.0.0.1:6379/0"            ],        },    },}REST_FRAMEWORK = {    "DEFAULT_AUTHENTICATION_CLASSES": [        "rest_framework_simplejwt.authentication.JWTAuthentication",    ],    "DEFAULT_PERMISSION_CLASSES": [        "rest_framework.permissions.IsAuthenticated",    ],}
```

Frontend এবং Backend আলাদা Origin-এ থাকায় REST API-এর জন্য CORS configure করো:

```
pip install django-cors-headers
```

`settings.py`:

```
INSTALLED_APPS = [    "corsheaders",    # Other apps...]MIDDLEWARE = [    "corsheaders.middleware.CorsMiddleware",    "django.middleware.security.SecurityMiddleware",    # Other middleware...]CORS_ALLOWED_ORIGINS = [    "http://localhost:3000",]
```

এটি REST API-এর CORS Configuration। WebSocket-এর Origin আলাদাভাবে `OriginValidator` দিয়ে নিয়ন্ত্রণ হচ্ছে।

# 11. একটি গুরুত্বপূর্ণ Consumer Correction

আগের Consumer-এর `new_message()` method-এ Delivered Event পাঠানোর আগে Message পাঠানোর order ঠিক রাখা ভালো।

এজন্য এই Version ব্যবহার করবে:

```
async def new_message(self, event):    # First deliver the message to this socket    await self.send_json({        "type": "new_message",        "id": event["id"],        "content": event["content"],        "sender_id": event["sender_id"],        "created_at": event["created_at"],        "delivered_at": event["delivered_at"],        "seen_at": event["seen_at"]    })    # Then acknowledge delivery    if event["sender_id"] != self.user.id:        changed = await self.mark_delivered(            event["id"]        )        if changed:            await self.channel_layer.group_send(                self.room_group_name,                {                    "type": "receipt_update",                    "message_id": event["id"],                    "status": "delivered",                    "updated_at": timezone.now().isoformat()                }            )
```

এতে Receiver-এর WebSocket-এ Message পাঠানোর পর Delivered Receipt broadcast হবে।

# 12. Database Migration এবং Run

এখন সবকিছু প্রস্তুত।

Terminal:

```
python manage.py makemigrations
python manage.py migrate

python manage.py createsuperuser
```

Redis:

```
docker start redis
```

Backend:

```
uvicorn config.asgi:application --host 0.0.0.0 --port 8000 --reload
```

Frontend:

```
cd frontend
npm run dev
```

এখন:

- Backend: `http://localhost:8000`
- Frontend: `http://localhost:3000`
- WebSocket: `ws://localhost:8000`

# 13. পুরো Application কীভাবে Test করবে?

দুটি আলাদা Browser বা Incognito Window খোলো।

## Testing Scenario

Browser A

Rahim

User ID: 1

Browser B

Karim

User ID: 2

Test 1: Online Status

- Rahim এবং Karim একই Conversation খুলবে।
- দুজনের Status Online দেখাবে।\
  Test 2: Typing
- Rahim কিছু লিখতে শুরু করবে।
- Karim দেখতে পাবে `Other user is typing...`\
  Test 3: Message
- Rahim Message পাঠাবে।
- Karim সঙ্গে সঙ্গে Message পাবে।\
  Test 4: Delivered
- Karim-এর Consumer Message receive করবে।
- Rahim-এর UI-তে `✓✓ Delivered` দেখাবে।\
  Test 5: Seen
- Karim Message দেখবে।
- Rahim-এর UI-তে `✓✓ Seen` দেখাবে।\
  Test 6: Offline
- Karim Browser বন্ধ করবে।
- তার শেষ Connection সরানোর পর Rahim Offline Status পাবে।

# 14. Important Production Improvements

এই Project এখন Feature-wise functional learning implementation। Production-এ যাওয়ার আগে নিচের বিষয়গুলো অবশ্যই implement করবে।

| বিষয়                | Production Solution                    |
| ------------------- | -------------------------------------- |
| JWT Security        | HttpOnly Secure Cookie                 |
| WebSocket Security  | WSS + Origin Validation                |
| Redis Presence      | Heartbeat + Expired Connection Cleanup |
| Message Reliability | Transactional Outbox                   |
| Typing              | Rate Limit + Auto Timeout              |
| Seen Status         | Visible Message Acknowledgement        |
| Reconnection        | Exponential Backoff                    |
| Database            | Indexing + Pagination                  |
| Deployment          | Docker + Nginx + Uvicorn               |
| Testing             | WebSocket Integration Tests            |

আরেকটি গুরুত্বপূর্ণ বিষয়: WebSocket-এর Query Parameter-এ JWT পাঠানো এই Tutorial-এর সহজ পদ্ধতি। Production-এ URL-এ Token পাঠানো এড়িয়ে চলবে। Secure HttpOnly Cookie এবং Custom Cookie Authentication Middleware ব্যবহার করবে।

Presence-এর আরেকটি বিষয়: বর্তমান implementation শুধু সংশ্লিষ্ট Private Chat-এর Active Connection-এ Online/Offline event পাঠায়। পুরো Application-এর User List-এ Global Online Status দেখাতে চাইলে Global Presence Group বা আলাদা Presence WebSocket দরকার।

# 15. তোমার Project-এর Final Structure

```
realtime-chat/
│
├── backend/
│   │
│   ├── config/
│   │   ├── settings.py
│   │   ├── urls.py
│   │   ├── asgi.py
│   │   └── wsgi.py
│   │
│   ├── accounts/
│   │   ├── models.py
│   │   ├── serializers.py
│   │   ├── views.py
│   │   └── urls.py
│   │
│   ├── chat/
│   │   ├── models.py
│   │   ├── serializers.py
│   │   ├── views.py
│   │   ├── services.py
│   │   ├── consumers.py
│   │   ├── middleware.py
│   │   ├── presence.py
│   │   ├── routing.py
│   │   └── urls.py
│   │
│   └── manage.py
│
└── frontend/
    │
    ├── app/
    │   ├── login/
    │   │   └── page.tsx
    │   ├── chat/
    │   │   └── [id]/
    │   │       └── page.tsx
    │   └── page.tsx
    │
    ├── components/
    │   └── ChatWindow.tsx
    │
    ├── lib/
    │   └── api.ts
    │
    └── types/
        └── chat.ts
```

# 16. এখন নিজেকে যাচাই করো

Django Channels ভালোভাবে বুঝতে নিচের প্রশ্নগুলো গুরুত্বপূর্ণ।

Advanced Django Channels Quiz

5 Questions

1\. একজন User-এর ৩টি Browser Connection থাকলে একটি Browser Disconnect করলে কী হবে?

User Offline হবে

User Online থাকবে, যদি অন্য Connection থাকে

Redis বন্ধ হয়ে যাবে



2\. MessageReceipt কেন ব্যবহার করছি?

প্রত্যেক Receiver-এর Delivered/Seen Status রাখার জন্য

User Login করার জন্য

WebSocket তৈরি করার জন্য



3\. Typing Indicator-এর জন্য কোন Event ব্যবহার করছি?

HTTP GET

typing এবং stop_typing

database_migrate



4\. WebSocket-এ JWT Middleware-এর কাজ কী?

JWT Validate করে User identify করা

Message UI render করা

Redis install করা



5\. Message কোথায় Permanent Save হচ্ছে?

Redis

Browser localStorage

PostgreSQL



Submit Quiz

আমার পরবর্তী শেখার পরামর্শ: এবার এই Chat Application-টিকে Docker, PostgreSQL, Redis, Django ASGI এবং Next.js দিয়ে Production Deployment করা শেখা উচিত। এতে Development থেকে Live Server পর্যন্ত পুরো Workflow শিখে যাবে।

---
# Django + Next.js Chat Application: Docker দিয়ে Production Deployment

এবার আমরা তোমার Chat Application-টিকে Development Environment থেকে Live Production Server-এ deploy করব। পুরো stack হবে:

Browser / Mobile

Next.js frontend · HTTPS / WSS

Nginx Reverse Proxy

SSL · Static files · Routing

Next.js

Frontend :3000

Django ASGI

Uvicorn :8000

PostgreSQL

Persistent database

Redis

Channels · Presence

আমরা Ubuntu VPS, Docker Compose, PostgreSQL, Redis, Django Channels, Uvicorn, Next.js এবং Nginx ব্যবহার করব। SSL-এর জন্য Let's Encrypt যুক্ত করব।

এই গাইডে ধরে নিচ্ছি তোমার আগের project-এর structure এমন:

```
chat-project/
├── backend/
│   ├── config/
│   ├── accounts/
│   ├── chat/
│   ├── manage.py
│   └── requirements.txt
├── frontend/
│   ├── app/
│   ├── components/
│   ├── package.json
│   └── ...
└── docker-compose.yml
```

নাম বা folder আলাদা হলে নিজের project অনুযায়ী path পরিবর্তন করবে।

## 1. Production Server প্রস্তুত করা

একটি Ubuntu 24.04 VPS নাও। শুরুতে 2 CPU, 4 GB RAM এবং 40 GB SSD দিয়ে ছোট application চালানো যায়; ব্যবহারকারী ও traffic বাড়লে resource বাড়াবে।

SSH দিয়ে server-এ ঢুকো:

```
ssh root@YOUR_SERVER_IP
```

System update:

```
apt update && apt upgrade -y
```

Docker install:

```
apt install -y ca-certificates curl git

install -m 0755 -d /etc/apt/keyrings

curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc

chmod a+r /etc/apt/keyrings/docker.asc
```

Docker repository:

```
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo ${UBUNTU_CODENAME:-$VERSION_CODENAME}) stable" \
  | tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Docker install:

```
apt update

apt install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
```

Check:

```
docker --version
docker compose version
```

Firewall চালু করো:

```
ufw allow OpenSSH
ufw allow 80/tcp
ufw allow 443/tcp
ufw enable
```

গুরুত্বপূর্ণ: PostgreSQL, Redis, Django এবং Next.js-এর internal port public internet-এ expose করব না। বাইরের traffic শুধু Nginx-এর 80 ও 443 port দিয়ে ঢুকবে।

## 2. Production Environment Variables

Backend folder-এ `.env.production` তৈরি করো:

```
DEBUG=False

SECRET_KEY=REPLACE_WITH_A_LONG_RANDOM_SECRET

ALLOWED_HOSTS=api.example.com,example.com,www.example.com

CSRF_TRUSTED_ORIGINS=https://example.com,https://www.example.com,https://api.example.com

DATABASE_NAME=chatdb
DATABASE_USER=chatuser
DATABASE_PASSWORD=REPLACE_WITH_A_LONG_DATABASE_PASSWORD
DATABASE_HOST=db
DATABASE_PORT=5432

REDIS_URL=redis://redis:6379/0

CORS_ALLOWED_ORIGINS=https://example.com,https://www.example.com

JWT_ACCESS_MINUTES=15
JWT_REFRESH_DAYS=7
```

Secret key generate করতে:

```
python -c "import secrets; print(secrets.token_urlsafe(64))"
```

Database password-এর জন্যও আলাদা শক্তিশালী random password ব্যবহার করো।

Frontend-এর `.env.production`:

```
NEXT_PUBLIC_API_URL=https://api.example.com
NEXT_PUBLIC_WS_URL=wss://api.example.com
```



Security

`.env.production` কখনো GitHub-এ push করবে না। `.gitignore`-এ রাখো:



```
.env
.env.*
!.env.example
```

এছাড়া production secret কখনো frontend-এর `NEXT_PUBLIC_` variable-এ রাখবে না—এগুলো browser bundle-এ প্রকাশিত হয়।

## 3. Django Production Configuration

`backend/config/settings.py`-এ environment variables ব্যবহার করো।

```
import osfrom pathlib import Pathfrom datetime import timedeltaBASE_DIR = Path(__file__).resolve().parent.parentSECRET_KEY = os.environ["SECRET_KEY"]DEBUG = os.getenv("DEBUG", "False").lower() == "true"ALLOWED_HOSTS = [    host.strip()    for host in os.getenv("ALLOWED_HOSTS", "").split(",")    if host.strip()]CSRF_TRUSTED_ORIGINS = [    origin.strip()    for origin in os.getenv("CSRF_TRUSTED_ORIGINS", "").split(",")    if origin.strip()]INSTALLED_APPS = [    "daphne",    "django.contrib.admin",    "django.contrib.auth",    "django.contrib.contenttypes",    "django.contrib.sessions",    "django.contrib.messages",    "django.contrib.staticfiles",    "rest_framework",    "corsheaders",    "channels",    "accounts",    "chat",]
```

এখানে `daphne` installed apps-এ যোগ করেছি। ASGI application-এর entry point `config/asgi.py` আগের মতোই থাকবে।

মনে রাখবে: HTTPS terminate করবে Nginx। তাই `SECURE_PROXY_SSL_HEADER` এবং `X-Forwarded-Proto` সঠিকভাবে configure করতে হবে।

### requirements.txt

`backend/requirements.txt`-এ প্রয়োজনীয় package রাখো:

```
Django
djangorestframework
djangorestframework-simplejwt
channels
channels-redis
daphne
psycopg[binary]
django-cors-headers
redis
gunicorn
uvicorn[standard]
```

Production project-এ package version pin করে রাখবে; deployment-এর আগে তোমার tested version-গুলো freeze করো:

```
pip freeze > requirements.txt
```

## 4. Django Dockerfile

`backend/Dockerfile` তৈরি করো:

```
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

RUN mkdir -p /app/staticfiles /app/media

EXPOSE 8000

CMD ["uvicorn", "config.asgi:application", \
     "--host", "0.0.0.0", "--port", "8000"]
```

এখানে আমরা Uvicorn দিয়ে Django ASGI চালাচ্ছি। ফলে HTTP API এবং WebSocket—দুটিই একই ASGI application থেকে serve হবে।

`backend/.dockerignore`:

```
.env
.env.*
__pycache__
*.pyc
.venv
venv
.git
staticfiles
media
```

## 5. Next.js Dockerfile

`frontend/Dockerfile` তৈরি করো:

```
FROM node:22-alpine AS deps

WORKDIR /app

COPY package*.json ./

RUN npm ci


FROM node:22-alpine AS builder

WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY . .

ARG NEXT_PUBLIC_API_URL
ARG NEXT_PUBLIC_WS_URL

ENV NEXT_PUBLIC_API_URL=$NEXT_PUBLIC_API_URL
ENV NEXT_PUBLIC_WS_URL=$NEXT_PUBLIC_WS_URL

RUN npm run build


FROM node:22-alpine AS runner

WORKDIR /app

ENV NODE_ENV=production

RUN addgroup -S nextjs && adduser -S nextjs -G nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nextjs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nextjs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

CMD ["node", "server.js"]
```

`frontend/next.config.ts`:

```
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  output: "standalone",
};

export default nextConfig;
```

যদি তোমার project-এ `next.config.js` থাকে, সেখানেই একই `output: "standalone"` configuration যোগ করবে।

`frontend/.dockerignore`:

```
node_modules
.next
.git
.env
.env.*
npm-debug.log
```

## 6. Docker Compose: পুরো Application একসঙ্গে চালানো

Project root-এ `docker-compose.yml` তৈরি করো:

```
services:
  db:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${DATABASE_NAME}
      POSTGRES_USER: ${DATABASE_USER}
      POSTGRES_PASSWORD: ${DATABASE_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test:
        - CMD-SHELL
        - pg_isready -U ${DATABASE_USER} -d ${DATABASE_NAME}
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - internal

  redis:
    image: redis:7-alpine
    restart: unless-stopped
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5
    networks:
      - internal

  backend:
    build:
      context: ./backend
    restart: unless-stopped
    env_file:
      - ./backend/.env.production
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    volumes:
      - static_volume:/app/staticfiles
      - media_volume:/app/media
    expose:
      - "8000"
    networks:
      - internal

  frontend:
    build:
      context: ./frontend
      args:
        NEXT_PUBLIC_API_URL: ${NEXT_PUBLIC_API_URL}
        NEXT_PUBLIC_WS_URL: ${NEXT_PUBLIC_WS_URL}
    restart: unless-stopped
    expose:
      - "3000"
    networks:
      - internal

  nginx:
    image: nginx:alpine
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./certbot/conf:/etc/letsencrypt:ro
      - ./certbot/www:/var/www/certbot:ro
      - static_volume:/static:ro
      - media_volume:/media:ro
    depends_on:
      - backend
      - frontend
    networks:
      - internal

volumes:
  postgres_data:
  redis_data:
  static_volume:
  media_volume:

networks:
  internal:
    driver: bridge
```

Root folder-এ `.env` তৈরি করো:

```
DATABASE_NAME=chatdb
DATABASE_USER=chatuser
DATABASE_PASSWORD=YOUR_STRONG_DATABASE_PASSWORD

NEXT_PUBLIC_API_URL=https://api.example.com
NEXT_PUBLIC_WS_URL=wss://api.example.com
```

এখানে database এবং Redis-এর port public করা হয়নি। শুধু Nginx public port 80 এবং 443 প্রকাশ করেছে।

## 7. Nginx Reverse Proxy Configuration

Nginx-এর কাজ হবে:

- `example.com` → Next.js
- `api.example.com` → Django ASGI
- `/static/` → Django static files
- `/media/` → uploaded media files
- WebSocket connection → Django ASGI

Folder তৈরি করো:

```
mkdir -p nginx/conf.d certbot/conf certbot/www
```

প্রথমে SSL certificate তৈরি হওয়ার আগে শুধু HTTP configuration ব্যবহার করব।

`nginx/conf.d/default.conf`:

```
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

upstream frontend {
    server frontend:3000;
}

upstream backend {
    server backend:8000;
}

server {
    listen 80;
    server_name example.com www.example.com;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        proxy_pass http://frontend;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

server {
    listen 80;
    server_name api.example.com;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location /static/ {
        alias /static/;
    }

    location /media/ {
        alias /media/;
    }

    location / {
        proxy_pass http://backend;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /ws/ {
        proxy_pass http://backend;
        proxy_http_version 1.1;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_read_timeout 86400;
        proxy_send_timeout 86400;
    }
}
```

এখানে `/ws/` location-টি বিশেষ গুরুত্বপূর্ণ। WebSocket-এর `Upgrade` এবং `Connection` header forward না করলে browser-এর WebSocket handshake ব্যর্থ হতে পারে।

এখন domain-এর DNS provider-এ এই A record যোগ করো:

| Type | Name  | Value        |
| ---- | ----- | ------------ |
| A    | `@`   | তোমার VPS IP |
| A    | `www` | তোমার VPS IP |
| A    | `api` | তোমার VPS IP |

DNS resolve হওয়া পর্যন্ত অপেক্ষা করো। তারপর:

```
docker compose up -d --build
```

Container status:

```
docker compose ps
```

## 8. SSL Certificate: HTTPS এবং WSS চালু করা

Let's Encrypt দিয়ে free SSL certificate তৈরি করব।

প্রথমে HTTP server চালু থাকতে হবে এবং domain VPS-এ point করতে হবে।

```
docker compose exec nginx nginx -t
```

Certbot দিয়ে certificate তৈরি:

```
docker run --rm \
  -v "$(pwd)/certbot/conf:/etc/letsencrypt" \
  -v "$(pwd)/certbot/www:/var/www/certbot" \
  certbot/certbot certonly \
  --webroot \
  -w /var/www/certbot \
  -d example.com \
  -d www.example.com \
  -d api.example.com \
  --email YOUR_EMAIL@example.com \
  --agree-tos \
  --no-eff-email
```

সফল হলে certificate পাওয়া যাবে:

```
certbot/conf/live/example.com/fullchain.pem
certbot/conf/live/example.com/privkey.pem
```

এবার আগের `default.conf`-কে HTTPS configuration দিয়ে replace করো।

`nginx/conf.d/default.conf`:

```
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

upstream frontend {
    server frontend:3000;
}

upstream backend {
    server backend:8000;
}

# Redirect frontend HTTP to HTTPS
server {
    listen 80;
    server_name example.com www.example.com api.example.com;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

# Frontend HTTPS
server {
    listen 443 ssl;
    server_name example.com www.example.com;

    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    location / {
        proxy_pass http://frontend;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
    }
}

# Backend HTTPS + WebSocket
server {
    listen 443 ssl;
    server_name api.example.com;

    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    location /static/ {
        alias /static/;
    }

    location /media/ {
        alias /media/;
    }

    location /ws/ {
        proxy_pass http://backend;
        proxy_http_version 1.1;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;

        proxy_read_timeout 86400;
        proxy_send_timeout 86400;
    }

    location / {
        proxy_pass http://backend;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
    }
}
```

Reload Nginx:

```
docker compose exec nginx nginx -t

docker compose exec nginx nginx -s reload
```

এখন:

- `https://example.com`
- `https://api.example.com`
- `wss://api.example.com/ws/chat/1/`

ব্যবহার করা যাবে।

### SSL certificate renewal

Let's Encrypt certificate সাধারণত 90 দিনের জন্য দেওয়া হয়। Renewal স্বয়ংক্রিয়ভাবে চালানোর জন্য server-এর cron-এ যোগ করো:

```
crontab -e
```

এই line যোগ করো:

```
0 3 * * * cd /path/to/chat-project && docker run --rm -v "$(pwd)/certbot/conf:/etc/letsencrypt" -v "$(pwd)/certbot/www:/var/www/certbot" certbot/certbot renew --webroot -w /var/www/certbot --quiet && docker compose exec -T nginx nginx -s reload
```

`/path/to/chat-project`-এর জায়গায় তোমার আসল project path দেবে।

## 9. Database Migration এবং Static Files

এবার Django-এর database table তৈরি করব।

প্রথমে migration:

```
docker compose exec backend python manage.py migrate
```

Static files:

```
docker compose exec backend python manage.py collectstatic --noinput
```

Admin user:

```
docker compose exec backend python manage.py createsuperuser
```

Django check:

```
docker compose exec backend python manage.py check --deploy
```

যদি warning আসে, production-এ যাওয়ার আগে সেগুলো সমাধান করো।

একটি গুরুত্বপূর্ণ বিষয়: `makemigrations` development machine-এ চালিয়ে migration files Git-এ commit করবে। Production server-এ `migrate` চালাবে। Production-এ migration files তৈরি না করে শুধু commit করা migration apply করবে।

## 10. Frontend-এ API এবং WebSocket URL ঠিক করা

আগের Next.js chat application-এ local URL থাকতে পারে:

```
const API_URL = "http://localhost:8000";
const WS_URL = "ws://localhost:8000";
```

এগুলো বাদ দিয়ে environment variable ব্যবহার করো:

```
const API_URL = process.env.NEXT_PUBLIC_API_URL!;
const WS_URL = process.env.NEXT_PUBLIC_WS_URL!;
```

WebSocket connection:

```
const socket = new WebSocket(
  `${WS_URL}/ws/chat/${conversationId}/?token=${accessToken}`
);
```

HTTP request:

```
const response = await fetch(
  `${API_URL}/api/chat/conversations/`,
  {
    headers: {
      Authorization: `Bearer ${accessToken}`,
    },
  }
);
```

এখানে একটি security improvement জরুরি: আগের tutorial-এ JWT query string দিয়ে WebSocket authentication দেখানো হয়েছিল। Production-এ query string-এ token রাখলে reverse proxy/access log-এ token থেকে যেতে পারে। সম্ভব হলে WebSocket authentication Secure, HttpOnly cookie দিয়ে করো এবং Django middleware-এ cookie থেকে JWT validate করো। Cookie-based auth ব্যবহার করলে CSRF, Origin validation এবং cookie SameSite policy সঠিকভাবে configure করতে হবে।

আরেকটি বিষয়: `NEXT_PUBLIC_` variables Next.js build-এর সময় browser bundle-এ ঢুকে যায়। তাই URL পরিবর্তন করলে নতুন image build করতে হবে।

## 11. Production Deploy করার সম্পূর্ণ Command Sequence

প্রথমবার server-এ project deploy করার জন্য:

```
# 1. Project clone
git clone YOUR_GITHUB_REPOSITORY_URL chat-project

cd chat-project

# 2. Environment files তৈরি ও configure
nano .env
nano backend/.env.production

# 3. Build এবং containers start
docker compose up -d --build

# 4. Database migration
docker compose exec backend python manage.py migrate

# 5. Static files
docker compose exec backend python manage.py collectstatic --noinput

# 6. Django production check
docker compose exec backend python manage.py check --deploy

# 7. Container status
docker compose ps
```

পরবর্তী সময়ে নতুন code deploy করলে:

```
cd chat-project

git pull origin main

docker compose up -d --build

docker compose exec backend python manage.py migrate

docker compose exec backend python manage.py collectstatic --noinput

docker compose exec nginx nginx -t

docker compose exec nginx nginx -s reload
```

Production deployment-এ database backup এবং migration rollback plan ছাড়া বড় schema change deploy করবে না।

## 12. Logs এবং Troubleshooting

Production-এ application error হলে প্রথমেই logs দেখবে।

সব container:

```
docker compose logs -f
```

শুধু Django:

```
docker compose logs -f backend
```

শুধু Next.js:

```
docker compose logs -f frontend
```

শুধু Nginx:

```
docker compose logs -f nginx
```

PostgreSQL:

```
docker compose logs -f db
```

Redis:

```
docker compose logs -f redis
```

কিছু সাধারণ error এবং সমাধান:

| Error                         | সম্ভাব্য কারণ                                       |
| ----------------------------- | --------------------------------------------------- |
| `502 Bad Gateway`             | Backend বা frontend container বন্ধ                  |
| `DisallowedHost`              | `ALLOWED_HOSTS`-এ domain নেই                        |
| `WebSocket connection failed` | Nginx Upgrade header বা ASGI routing সমস্যা         |
| `Connection refused`          | ভুল internal hostname/port অথবা service বন্ধ        |
| `CORS error`                  | `CORS_ALLOWED_ORIGINS`-এ frontend domain নেই        |
| `Invalid HTTP_HOST header`    | Host configuration ভুল                              |
| `relation does not exist`     | Migration apply করা হয়নি                            |
| `SSL certificate error`       | Certificate তৈরি হয়নি, মেয়াদ শেষ বা domain mismatch |

Container-এর ভেতরে ঢুকে debug করতে:

```
docker compose exec backend sh
```

Redis connection test:

```
docker compose exec redis redis-cli ping
```

Expected output:

```
PONG
```

PostgreSQL connection test:

```
docker compose exec db \
  pg_isready -U chatuser -d chatdb
```

## 13. PostgreSQL Backup এবং Restore

Production application-এর সবচেয়ে গুরুত্বপূর্ণ বিষয়গুলোর একটি হলো database backup।

Backup তৈরি:

```
mkdir -p backups

docker compose exec -T db \
  pg_dump -U chatuser -d chatdb \
  > backups/chatdb_$(date +%F_%H-%M).sql
```

Backup file তৈরি হয়েছে কি না:

```
ls -lh backups/
```

Restore করতে:

```
cat backups/chatdb_2026-11-06_03-00.sql | \
docker compose exec -T db \
psql -U chatuser -d chatdb
```

এটি একটি সাধারণ restore উদাহরণ। Production restore করার আগে database-এর backup নিয়ে staging environment-এ পরীক্ষা করবে।

### Automatic daily backup

একটি backup script তৈরি করো:

`backup.sh`

```
#!/bin/bash

set -e

cd /path/to/chat-project

mkdir -p backups

BACKUP_FILE="backups/chatdb_$(date +%F_%H-%M).sql"

docker compose exec -T db \
  pg_dump -U "$DATABASE_USER" -d "$DATABASE_NAME" \
  > "$BACKUP_FILE"

# Keep only the latest 7 days of local backups
find backups -type f -name "chatdb_*.sql" -mtime +7 -delete
```

এখানে shell script-এ `$DATABASE_USER` ও `$DATABASE_NAME` পেতে root `.env` automatically load হবে না। তাই script-এর শুরুতে `.env` load করার ব্যবস্থা যোগ করো:

```
set -a
source .env
set +a
```

তারপর:

```
chmod +x backup.sh
```

Cron-এ প্রতিদিন রাত ৩টায় backup:

```
crontab -e
```

```
0 3 * * * /path/to/chat-project/backup.sh >> /var/log/chat-backup.log 2>&1
```

Production recommendation: Backup শুধু VPS-এ রাখবে না। Encrypted off-site storage-এও পাঠাবে। Backup আছে মানেই নিরাপদ নয়—নিয়মিত restore test করতে হবে।

## 14. Chat Application-এর Production Security

আগের chat system-এ online/offline, typing, delivered এবং seen feature ছিল। Production-এ এগুলো চালানোর আগে নিচের বিষয়গুলো যাচাই করবে।

### Django এবং API Security

- `DEBUG=False`
- `SECRET_KEY` environment variable থেকে আসছে
- `ALLOWED_HOSTS` নির্দিষ্ট domain-এ সীমাবদ্ধ
- JWT access token স্বল্প মেয়াদি
- Refresh token rotation এবং blacklist policy পরীক্ষা করা
- API permission-এ conversation participant যাচাই
- Message length এবং request rate limit
- Admin account-এ শক্তিশালী password ও MFA
- Database port internet-এ প্রকাশ না করা

### WebSocket Security

তোমার `config/asgi.py`-এ WebSocket routing-এর চারপাশে Origin validation রাখতে পারো:

```
from channels.routing import ProtocolTypeRouter, URLRouterfrom channels.security.websocket import OriginValidatorfrom django.core.asgi import get_asgi_applicationfrom chat.middleware import JWTAuthMiddlewarefrom chat.routing import websocket_urlpatternsdjango_asgi_app = get_asgi_application()application = ProtocolTypeRouter({    "http": django_asgi_app,    "websocket": OriginValidator(        JWTAuthMiddleware(            URLRouter(websocket_urlpatterns)        ),        [            "https://example.com",            "https://www.example.com",        ],    ),})
```

`OriginValidator`-এ শুধু তোমার trusted frontend origin রাখবে।

WebSocket consumer-এ অবশ্যই:

1. User authenticated কি না যাচাই।
2. Conversation-এর member কি না যাচাই।
3. অন্য user-এর message access করতে না পারে তা নিশ্চিত করা।
4. Typing event ও message event rate limit করা।
5. Disconnect হলে connection cleanup করা।
6. Reconnect-এর পরে message history ও receipt reconcile করা।

Redis consistency: তোমার আগের presence implementation যদি `redis://redis:6379/1` ব্যবহার করে এবং Channels `redis://redis:6379/0` ব্যবহার করে, সেটি ঠিক আছে—কিন্তু production environment-এ দুই URL-ই একই Redis service-এর দিকে যাচ্ছে কি না যাচাই করবে। Redis database আলাদা হলেও server একই হতে পারে।

### Media Upload Security

যদি chat-এ ছবি বা ফাইল পাঠানোর ব্যবস্থা থাকে:

- File type ও file size server-side validate করবে।
- User upload-কে সরাসরি executable হিসেবে serve করবে না।
- Private files-এর জন্য authenticated download ব্যবহার করবে।
- Production-এ media file persistent volume বা object storage-এ রাখবে।
- User-uploaded file-এর জন্য malware scanning বিবেচনা করবে।

## 15. Production-এ যাওয়ার আগে Chat System Test

এই checklist ধরে browser ও API দিয়ে পরীক্ষা করো।

Deployment Test Checklist

0/16 complete

HTTPS দিয়ে frontend খুলছে

Django API HTTPS দিয়ে response দিচ্ছে

Login এবং JWT authentication কাজ করছে

User A ও User B private conversation তৈরি করতে পারছে

একজনের message অন্যজনের browser-এ real-time যাচ্ছে

Typing indicator কাজ করছে

Online/offline status কাজ করছে

Delivered receipt update হচ্ছে

Seen receipt update হচ্ছে

Browser refresh-এর পর message history থাকছে

এক user অন্য user-এর conversation access করতে পারছে না

WebSocket disconnect এবং reconnect কাজ করছে

PostgreSQL restart-এর পর data অক্ষত আছে

Redis restart-এর পর chat service recover করছে

Daily database backup তৈরি হচ্ছে

SSL renewal পরীক্ষা করা হয়েছে

Reset checklist

## 16. Production Architecture আরও উন্নত করার Roadmap

প্রথম deployment সফল হওয়ার পর এই ধাপগুলো শিখবে:

| ধাপ | কী শিখবে                        | কেন প্রয়োজন                                |
| --- | ------------------------------- | ------------------------------------------ |
| 1   | GitHub Actions CI/CD            | Git push করলেই automated deployment        |
| 2   | Celery + Celery Beat            | Background tasks, stale presence cleanup   |
| 3   | Redis monitoring                | Queue এবং connection monitoring            |
| 4   | Sentry                          | Frontend/backend error tracking            |
| 5   | Prometheus + Grafana            | CPU, RAM, request এবং WebSocket monitoring |
| 6   | Object Storage                  | Image/file upload scaling                  |
| 7   | Database replication            | High availability ও read scaling           |
| 8   | Multiple ASGI workers/instances | বেশি concurrent WebSocket connections      |

একটি গুরুত্বপূর্ণ production detail: তোমার আগের presence implementation-এ Redis connection-এর TTL আছে। Browser crash বা network বিচ্ছিন্ন হলে connection timeout হওয়ার পর status stale হতে পারে। তাই periodic cleanup/heartbeat এবং offline event broadcast-এর জন্য Celery Beat বা সমতুল্য background worker যোগ করবে।

আরও একটি বিষয়: Docker Compose-এর একাধিক backend replica চালালে প্রত্যেক instance-কে একই Redis channel layer ব্যবহার করতে হবে। তখনও presence, message ordering এবং reconnect reconciliation পরীক্ষা করতে হবে।

## 17. Final Production Structure

Deployment শেষ হলে project-এর structure এমন হবে:

```
chat-project/
│
├── backend/
│   ├── config/
│   ├── accounts/
│   ├── chat/
│   ├── Dockerfile
│   ├── .env.production
│   ├── requirements.txt
│   └── manage.py
│
├── frontend/
│   ├── app/
│   ├── components/
│   ├── Dockerfile
│   └── next.config.ts
│
├── nginx/
│   └── conf.d/
│       └── default.conf
│
├── certbot/
│   ├── conf/
│   └── www/
│
├── backups/
├── docker-compose.yml
├── .env
├── .gitignore
└── backup.sh
```

## তুমি এই deployment থেকে যা শিখলে

1. Ubuntu VPS-এ production server প্রস্তুত করা।
2. Django ASGI এবং Next.js-এর Docker image তৈরি করা।
3. PostgreSQL ও Redis container-এ চালানো।
4. Docker Compose দিয়ে পুরো stack manage করা।
5. Nginx reverse proxy এবং WebSocket forwarding।
6. Domain, HTTPS এবং SSL certificate।
7. Production migration ও static files deployment।
8. PostgreSQL backup এবং restore।
9. Production security, logs ও troubleshooting।

আমার পরামর্শ: প্রথমে একটি VPS ও domain নিয়ে এই deployment হাতে-কলমে সম্পন্ন করো। তারপর GitHub Actions দিয়ে CI/CD শেখা সবচেয়ে ভালো পরবর্তী ধাপ হবে।

তোমার domain name এবং VPS provider জানালে এই tutorial-এর `example.com` ও server configuration-গুলো তোমার বাস্তব deployment অনুযায়ী সাজিয়ে দিতে পারব।

----
অবশ্যই! আমরা একদম zero থেকে একটি ছোট Django REST Framework project-এর মধ্যে Django Channels + Redis + WebSocket implement করব।

আমি তোমাকে শুধু code copy-paste করাব না। কোন code কেন লিখছি, কোন অংশ বাদ দিলে কী হবে, এবং অন্য যেকোনো DRF project-এ কীভাবে এই technology যোগ করবে—সব বুঝিয়ে শেখাব।

আমরা একটি ছোট Real-Time Notification App তৈরি করব। এই project-এ তিনটি technology আলাদাভাবে বুঝতে পারবে।

# আমাদের Learning Project: Real-Time Notification App

Django REST Framework

Normal HTTP API

Notification তৈরি ও List দেখানো

Django Channels

WebSocket handling

Client-এর সঙ্গে real-time connection

Redis Channel Layer

Message broker / communication layer

একাধিক WebSocket connection-এর মধ্যে event পাঠানো

আমাদের project-এ দুটি browser থাকবে:

- Browser A: User A login করবে।
- Browser B: User B login করবে।
- User A, User B-কে notification পাঠাবে।
- User B-এর browser refresh না করেই notification পেয়ে যাবে।

প্রথমে authentication ছাড়াই শিখব, পরে user-specific notification করব।

# Part 1: Django Channels কী এবং কেন লাগে?

প্রথমে একটি বিষয় পরিষ্কার করো।

DRF সাধারণত HTTP request-response pattern-এ কাজ করে।

```
Client                  Django DRF
  |                         |
  |------ GET request ----->|
  |                         |
  |<----- JSON response ----|
  |                         |
  Connection ends
```

ধরো তুমি notification API তৈরি করেছ:

```
GET /api/notifications/
```

Frontend request পাঠালে Django response দেবে। কিন্তু Django নিজে থেকে browser-এ নতুন notification পাঠাবে না।

এখানেই WebSocket দরকার।

WebSocket connection একবার establish হলে client ও server দুজনই connection খোলা থাকা অবস্থায় message পাঠাতে পারে।

```
Client                  Django Channels
  |                           |
  |------ Connect ----------->|
  |<----- Connected ----------|
  |                           |
  |<----- Notification -------|
  |                           |
  |------ Message ----------->|
  |                           |
  |<----- Response -----------|
  |                           |
  Connection stays open
```

মনে রাখবে:

- DRF = Normal API
- Channels = Django-তে WebSocket handling
- WebSocket = দুই দিকের real-time communication protocol
- Redis = একাধিক channel/worker-এর মধ্যে communication-এর backend

# Part 2: একটি নতুন Django project তৈরি করো

প্রথমে folder তৈরি করো:

```
mkdir realtime_project

cd realtime_project
```

Virtual environment:

```
python -m venv venv
```

Activate:

Windows:

```
venv\Scripts\activate
```

Linux/Mac:

```
source venv/bin/activate
```

Packages install:

```
pip install django djangorestframework channels
```

এখন Django project তৈরি:

```
django-admin startproject config .
```

একটি app তৈরি:

```
python manage.py startapp notifications
```

এখন folder structure:

```
realtime_project/
│
├── config/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── notifications/
│   ├── migrations/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── consumers.py
│   └── routing.py
│
├── manage.py
└── venv/
```

এখানে নতুন দুটি গুরুত্বপূর্ণ file হবে:

- `consumers.py`
- `routing.py`

এগুলো Django Channels-এর জন্য ব্যবহার করব।

# Part 3: শুধু Django Channels implement করি

এই ধাপে Redis ব্যবহার করব না। প্রথমে বুঝব Channels নিজে কীভাবে কাজ করে।

### Step 1: settings.py

`config/settings.py`-এ:

```
INSTALLED_APPS = [    "django.contrib.admin",    "django.contrib.auth",    "django.contrib.contenttypes",    "django.contrib.sessions",    "django.contrib.messages",    "django.contrib.staticfiles",    "rest_framework",    "channels",    "notifications",]
```

এখন নিচে যোগ করো:

```
ASGI_APPLICATION = "config.asgi.application"
```

এখানে `ASGI_APPLICATION` কেন লাগবে?

Django-এর দুটি interface আছে:

| Interface | কাজ                                           |
| --------- | --------------------------------------------- |
| WSGI      | Traditional HTTP application                  |
| ASGI      | HTTP + WebSocket + asynchronous communication |

Channels ব্যবহার করতে ASGI application entry point দরকার।

### Step 2: asgi.py

`config/asgi.py` খুলে code পরিবর্তন করো:

```
import osfrom django.core.asgi import get_asgi_applicationfrom channels.routing import ProtocolTypeRouter, URLRouterfrom notifications.routing import websocket_urlpatternsos.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings")django_asgi_app = get_asgi_application()application = ProtocolTypeRouter({    "http": django_asgi_app,    "websocket": URLRouter(        websocket_urlpatterns    ),})
```

এখানে সবচেয়ে গুরুত্বপূর্ণ বিষয়:

```
ProtocolTypeRouter
```

এটি request-এর protocol অনুযায়ী ঠিক করে কোন application request handle করবে।

- HTTP হলে Django application।
- WebSocket হলে Channels-এর URLRouter।

### Step 3: consumers.py

`notifications/consumers.py`:

```
from channels.generic.websocket import AsyncWebsocketConsumerimport jsonclass NotificationConsumer(AsyncWebsocketConsumer):    async def connect(self):        await self.accept()        await self.send(            text_data=json.dumps({                "message": "WebSocket Connected Successfully"            })        )    async def disconnect(self, close_code):        print("WebSocket Disconnected")    async def receive(self, text_data):        data = json.loads(text_data)        message = data.get("message")        await self.send(            text_data=json.dumps({                "message": message            })        )
```

এখন প্রতিটি function বুঝে নাও।

1\. connect()

```
async def connect(self):    await self.accept()
```

Browser WebSocket connection request পাঠালে এই function execute হবে।

`accept()` না করলে connection establish হবে না।

2\. disconnect()

```
async def disconnect(self, close_code):    print("WebSocket Disconnected")
```

Browser connection বন্ধ করলে এই function execute হবে।

3\. receive()

```
async def receive(self, text_data):
```

Browser থেকে WebSocket message আসলে এই function execute হবে।

4\. send()

```
await self.send(text_data=json.dumps({    "message": message}))
```

এটি browser-এ message পাঠাবে।

### Step 4: routing.py

`notifications/routing.py`:

```
from django.urls import pathfrom .consumers import NotificationConsumerwebsocket_urlpatterns = [    path(        "ws/notifications/",        NotificationConsumer.as_asgi()    ),]
```

এটি সাধারণ Django `urls.py` নয়। এটি WebSocket routing।

এখানে:

```
NotificationConsumer.as_asgi()
```

Consumer-কে ASGI application হিসেবে তৈরি করে।

### Step 5: Server চালাও

```
python manage.py runserver
```

এখন তোমার প্রথম WebSocket connection test করব।

Browser-এর console খুলে:

```
const socket = new WebSocket(
    "ws://127.0.0.1:8000/ws/notifications/"
);
```

Connection success:

```
socket.onopen = () => {
    console.log("Connected!");
};
```

Message receive:

```
socket.onmessage = (event) => {
    console.log(JSON.parse(event.data));
};
```

Message পাঠাও:

```
socket.send(JSON.stringify({
    message: "Hello Django Channels"
}));
```

Expected output:

```
{
    "message": "Hello Django Channels"
}
```

তুমি এখন Channels implement করতে পারো

এই পর্যায়ে Redis নেই। একটি WebSocket connection establish, receive এবং send করতে পেরেছ।

# Part 4: এবার Redis implement করি

এখন প্রশ্ন:

আমাদের একটি browser connected আছে। কিন্তু যদি একাধিক user connected থাকে?

ধরো:

```
Browser A  ---- WebSocket ---- Django Worker 1

Browser B  ---- WebSocket ---- Django Worker 2
```

এখন Browser A থেকে Browser B-তে message পাঠাতে হবে।

একটি worker অন্য worker-এর connected client-কে কীভাবে খুঁজে পাবে?

এখানে Redis Channel Layer কাজে আসে।

Redis ছাড়া

Django Worker 1

Browser A connected

অন্য worker-এর connection সরাসরি share হয় না

Redis Channel Layer দিয়ে

Worker 1

Browser A

Worker 2

Browser B

Redis Channel Layer

Workers-এর মধ্যে event আদান-প্রদান

### Step 1: Redis install

Windows-এ শেখার জন্য Docker ব্যবহার করা সহজ।

Docker install থাকলে:

```
docker run -d \
  --name realtime-redis \
  -p 6379:6379 \
  redis:7-alpine
```

Check:

```
docker exec -it realtime-redis redis-cli ping
```

Output:

```
PONG
```

### Step 2: channels-redis install

```
pip install channels-redis
```

### Step 3: settings.py

এবার `config/settings.py`-এ যোগ করো:

```
CHANNEL_LAYERS = {    "default": {        "BACKEND": "channels_redis.core.RedisChannelLayer",        "CONFIG": {            "hosts": [                "redis://127.0.0.1:6379/0"            ],        },    },}
```

এখানে:

- `CHANNEL_LAYERS` = Channels-এর message communication configuration।
- `BACKEND` = Redis-based channel layer।
- `hosts` = Redis server address।
- `6379` = Redis default port।
- `/0` = Redis database number 0।

এখন Django Channels Redis ব্যবহার করতে পারবে।

কিন্তু শুধু settings-এ Redis configure করলেই user-to-user broadcast হবে না। তার জন্য Group ব্যবহার করতে হবে।

# Part 5: Channels Group দিয়ে Broadcast করা

ধরো, একই notification room-এ তিনজন user connected:

```
User A ─┐
User B ─┼── notification_room
User C ─┘
```

এখন User A message পাঠালে User B এবং User C-ও message পাবে।

Channels Group এ কাজটি করে।

`notifications/consumers.py`:

```
from channels.generic.websocket import AsyncWebsocketConsumerimport jsonclass NotificationConsumer(AsyncWebsocketConsumer):    async def connect(self):        self.group_name = "notification_room"        await self.channel_layer.group_add(            self.group_name,            self.channel_name        )        await self.accept()        await self.send(            text_data=json.dumps({                "message": "Connected to notification room"            })        )    async def disconnect(self, close_code):        await self.channel_layer.group_discard(            self.group_name,            self.channel_name        )    async def receive(self, text_data):        data = json.loads(text_data)        message = data.get("message", "")
```

### এই তিনটি function খুব ভালো করে বুঝবে

1\. group_add()

```
await self.channel_layer.group_add(    self.group_name,    self.channel_name)
```

বর্তমান WebSocket connection-কে group-এর সদস্য করে।

2\. group_send()

```
await self.channel_layer.group_send(    self.group_name,    {        "type": "send_notification",        "message": message    })
```

Group-এর সব connection-এ event পাঠায়।

3\. group_discard()

```
await self.channel_layer.group_discard(    self.group_name,    self.channel_name)
```

Connection বন্ধ হলে group থেকে বের করে দেয়।

### `type` কেন `send_notification`?

```
{    "type": "send_notification"}
```

Channels এই `type` দেখে consumer-এর:

```
async def send_notification(self, event):
```

function call করে।

অর্থাৎ `type` এবং function name-এর মধ্যে মিল থাকতে হবে।

Redis + Channels Group কাজ করছে

এখন দুইটি browser খুলে একই WebSocket URL connect করো। একটি browser থেকে message পাঠালে অন্য browser-এও message দেখতে পাবে।

# Part 6: DRF API-এর সঙ্গে WebSocket connect করা

এখন পর্যন্ত আমরা browser থেকে WebSocket message পাঠিয়েছি।

কিন্তু বাস্তব project-এ সাধারণত DRF API দিয়ে database-এ notification save করা হবে। তারপর Channels/Redis দিয়ে real-time notification broadcast হবে।

আমরা notification model তৈরি করি।

### Step 1: models.py

`notifications/models.py`:

```
from django.db import modelsclass Notification(models.Model):    title = models.CharField(max_length=200)    message = models.TextField()    created_at = models.DateTimeField(auto_now_add=True)    is_read = models.BooleanField(default=False)    def __str__(self):        return self.title
```

Migration:

```
python manage.py makemigrations

python manage.py migrate
```

### Step 2: serializers.py

`notifications/serializers.py`:

```
from rest_framework import serializersfrom .models import Notificationclass NotificationSerializer(serializers.ModelSerializer):    class Meta:        model = Notification        fields = "__all__"
```

### Step 3: views.py

এখানে DRF API থেকে notification তৈরি করার পর Redis channel layer দিয়ে broadcast করব।

`notifications/views.py`:

```
from rest_framework.views import APIViewfrom rest_framework.response import Responsefrom rest_framework import statusfrom channels.layers import get_channel_layerfrom asgiref.sync import async_to_syncfrom .models import Notificationfrom .serializers import NotificationSerializerclass NotificationCreateAPIView(APIView):    def post(self, request):        serializer = NotificationSerializer(            data=request.data        )        serializer.is_valid(raise_exception=True)        notification = serializer.save()        channel_layer = get_channel_layer()        async_to_sync(channel_layer.group_send)(            "notification_room",            {                "type": "send_notification",                "message": notification.message,                "title": notification.title,
```

এখানে একটি নতুন জিনিস:

```
async_to_sync()
```

DRF-এর `APIView.post()` সাধারণত synchronous function।

কিন্তু Channels-এর `group_send()` asynchronous।

তাই synchronous code থেকে asynchronous function call করার জন্য:

```
from asgiref.sync import async_to_sync
```

ব্যবহার করছি।

### Step 4: Consumer update

এখন consumer-এ title-সহ event পাঠাব:

```
async def send_notification(self, event):    await self.send(text_data=json.dumps({        "title": event["title"],        "message": event["message"],    }))
```

### Step 5: urls.py

`notifications/urls.py`:

```
from django.urls import pathfrom .views import NotificationCreateAPIViewurlpatterns = [    path(        "create/",        NotificationCreateAPIView.as_view(),        name="notification-create"    ),]
```

`config/urls.py`:

```
from django.contrib import adminfrom django.urls import path, includeurlpatterns = [    path("admin/", admin.site.urls),    path(        "api/notifications/",        include("notifications.urls")    ),]
```

### Step 6: API দিয়ে notification পাঠাও

Postman দিয়ে:

```
POST http://127.0.0.1:8000/api/notifications/create/
```

Body:

```
{
    "title": "New Message",
    "message": "You have received a new message!"
}
```

এখন যা হবে:

1. DRF request গ্রহণ করবে।
2. Notification database-এ save হবে।
3. DRF Redis Channel Layer-এ event পাঠাবে।
4. Redis group-এর connected clients-কে event পাঠাবে।
5. Browser সঙ্গে সঙ্গে notification পাবে।

DRF + Channels + Redis একসঙ্গে কাজ করছে

# Part 7: React / Next.js থেকে WebSocket connect

Frontend-এর জন্য একটি সাধারণ JavaScript example:

```
const socket = new WebSocket(
    "ws://127.0.0.1:8000/ws/notifications/"
);

socket.onopen = () => {
    console.log("WebSocket Connected");
};

socket.onmessage = (event) => {

    const data = JSON.parse(event.data);

    console.log("New Notification:", data);

};

socket.onclose = () => {
    console.log("WebSocket Disconnected");
};

socket.onerror = (error) => {
    console.log("WebSocket Error:", error);
};
```

Next.js React component-এর মধ্যে এটি ব্যবহার করার সময় `useEffect` এবং `useRef` ব্যবহার করবে। Component unmount হলে socket বন্ধ করবে।

Production-এ অবশ্যই `wss://` ব্যবহার করবে।

# Part 8: কোন project-এ কীভাবে ব্যবহার করবে?

এই চার্টটি মনে রাখবে:

| তোমার প্রয়োজন                          | কী ব্যবহার করবে                         |
| -------------------------------------- | --------------------------------------- |
| Normal CRUD API                        | DRF                                     |
| Browser-এ live message                 | WebSocket                               |
| Django-তে WebSocket manage             | Channels                                |
| একাধিক worker-এর মধ্যে broadcast       | Redis Channel Layer                     |
| এক room-এর সবাইকে message              | Channels Group                          |
| নির্দিষ্ট user-কে notification         | User-specific Group                     |
| DRF synchronous view থেকে event পাঠানো | `async_to_sync()`                       |
| Async consumer থেকে database query     | `database_sync_to_async()` বা async ORM |

# Part 9: এখন নিজে Practice করো

আমি চাই তুমি নিজে এই তিনটি experiment করো।

তোমার Practical Learning Progress

0 / 3 experiments completed

Experiment 1 — শুধু Channels

Redis ছাড়াই WebSocket connect, receive ও send করো।

Experiment 2 — Redis + Group

দুইটি browser connect করে একটি থেকে message পাঠিয়ে অন্যটিতে দেখো।

Experiment 3 — DRF + Redis

Postman থেকে API call করে connected browser-এ notification পাঠাও।

## ছোট Quiz — তুমি বুঝেছ কি না দেখি

1\. Django project-এ WebSocket route কোথায় define করব?

urls.py

routing.py

models.py

2\. Redis ছাড়া একটি single-worker Channels WebSocket কাজ করতে পারে?

হ্যাঁ

না

3\. DRF synchronous view থেকে group_send call করতে কী ব্যবহার করব?

async_to_sync()

json.loads()

await

4\. Consumer-এ group-এর সব connection-এ event পাঠানোর function কোনটি?

group_add()

group_discard()

group_send()

Check Answers

আমার শেখানোর পদ্ধতি নিয়ে একটি কথা: একসঙ্গে সব advanced feature শেখার চেয়ে এই project-টি তিনটি ধাপে শেষ করা ভালো। প্রথমে Channels, তারপর Redis Group, সবশেষে DRF integration। প্রতিটি ধাপ নিজে run করে output দেখতে হবে।

পরের ধাপে আমরা এই একই project-এ User Authentication + Private User Group implement করব, যাতে User A শুধু User B-কে notification পাঠাতে পারে—সবাইকে নয়।

---
 