# Django Channels – Installation

এই Topic-এ আমরা শিখব কীভাবে একটি Django Project-এ Django Channels install এবং configure করতে হয়।

আমরা আমাদের আগের E-commerce Dashboard Project-এ Channels setup করব। এখানে Django REST Framework আগের মতোই থাকবে। Channels শুধু Real-time Feature-এর জন্য ব্যবহার করব।

## ১. Django Channels কেন Install করব?

Django-এর default architecture HTTP request-response ভিত্তিক।

কিন্তু আমাদের Project-এ যদি এমন Feature থাকে:

- Live Order Notification
    
- Real-time Chat
    
- Live Dashboard Update
    

তাহলে WebSocket communication দরকার হবে। Django Channels এই কাজটি করতে সাহায্য করে।

## ২. Installation

প্রথমে তোমার Django Project-এর virtual environment activate করবে।

তারপর Terminal-এ লিখবে:

```
pip install channels
```

Redis ব্যবহার করে Channel Layer configure করতে চাইলে Redis support-ও install করবে:

```
pip install channels[daphne]
pip install channels-redis
```

এখানে:

- `channels` — Django Channels-এর মূল package।
    
- `daphne` — ASGI server, যা HTTP ও WebSocket connection handle করতে পারে।
    
- `channels-redis` — Redis-এর মাধ্যমে একাধিক consumer-এর মধ্যে message আদান-প্রদান করতে সাহায্য করে।
    

নতুন setup-এ `channels[daphne]` install করলেই Channels এবং Daphne দুটোই পাওয়া যায়।

## ৩. Project-এর Settings Configure করব

ধরো তোমার Django project structure এমন:

```
ecommerce/
│
├── manage.py
│
├── ecommerce/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── accounts/
├── products/
├── orders/
└── requirements.txt
```

এখানে `ecommerce` হলো তোমার project configuration folder।

### File 1: `ecommerce/settings.py`

`INSTALLED_APPS`-এর একদম শুরুতে `daphne` add করবে।

```
INSTALLED_APPS = [
    "daphne",

    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",

    # Your apps
    "accounts",
    "products",
    "orders",
]
```

তারপর `settings.py`-এর নিচে লিখবে:

```
ASGI_APPLICATION = "ecommerce.asgi.application"
```

এখানে কেন?

- `daphne` Django-কে ASGI server দিয়ে চালাতে সাহায্য করে।
    
- `ASGI_APPLICATION` Django-কে বলে কোন ASGI application থেকে request handle করতে হবে।
    

### File 2: `ecommerce/asgi.py`

Django project তৈরি করার সময় এই file আগে থেকেই থাকে।

এবার file-টি update করবে:

```
import os

from channels.routing import ProtocolTypeRouter
from django.core.asgi import get_asgi_application

os.environ.setdefault(
    "DJANGO_SETTINGS_MODULE",
    "ecommerce.settings"
)

django_asgi_app = get_asgi_application()

application = ProtocolTypeRouter({
    "http": django_asgi_app,
})
```

Code Explanation:

- `get_asgi_application()` → Django-এর মূল ASGI application তৈরি করে।
    
- `ProtocolTypeRouter` → কোন protocol-এর request কোন application handle করবে তা নির্ধারণ করে।
    
- `"http"` → সাধারণ Django HTTP request handle করে।
    

পরবর্তী Consumer ও Routing Topic-এ আমরা এখানে WebSocket configuration যুক্ত করব।

## ৪. Redis কি এখনই Install করতে হবে?

না, বাধ্যতামূলক নয়।

আমাদের Installation Topic-এ Redis ছাড়াই Channels setup করা যাবে।

Redis পরে Channel Layer Topic-এ configure করব।

|Package|কাজ|
|---|---|
|channels|মূল Channels functionality|
|daphne|ASGI server|
|channels-redis|Redis channel layer backend|

সরকারি Installation Guide অনুযায়ী Redis channel layer একটি আলাদা optional configuration।

Channels 4.3.2 documentation+1

## ৫. Installation ঠিকমতো হয়েছে কিনা Check করব

Terminal-এ চালাও:

```
python -m pip show channels
python -m pip show daphne
```

দুটোর package information দেখালে installation হয়েছে।

এবার Django server চালাও:

```
python manage.py runserver
```

সবকিছু ঠিক থাকলে Django server আগের মতোই চালু হবে, তবে এবার Daphne-এর ASGI-compatible development server ব্যবহার করবে।

## ৬. requirements.txt Update করব

যাতে অন্য computer বা server-এ project setup করলেও packages install করা যায়:

```
pip freeze > requirements.txt
```

## ৭. এই Topic শেষে আমাদের File Structure

```
ecommerce/
│
├── manage.py
│
├── ecommerce/
│   ├── settings.py       # Daphne + ASGI settings
│   ├── asgi.py           # ASGI configuration
│   ├── urls.py
│   └── wsgi.py
│
├── accounts/
├── products/
├── orders/
│
└── requirements.txt
```

Installation Complete

## ৮. এই Topic-এ কী শিখলে?

- Channels install করা।
    
- Daphne install করা।
    
- `settings.py` configure করা।
    
- `asgi.py` configure করা।
    
- ASGI application কীভাবে Django-এর সঙ্গে connect হয়।
    
- Redis কেন এখনই বাধ্যতামূলক নয়।
    

Official Documentation: [Django Channels – Installation](https://channels.readthedocs.io/en/stable/installation.html?utm_source=chatgpt.com)।

পরবর্তী Topic-এ আমরা Tutorial অথবা Documentation-এর পরবর্তী Topic Consumers নিয়ে এগোব। তুমি যে Topic-এর নাম বলবে, সেটিই শিখব।

----
# Django Channels – Consumers

Topic 2: Consumers

Django Channels-এর সবচেয়ে গুরুত্বপূর্ণ Topic-গুলোর মধ্যে একটি হলো Consumers।

আমরা আমাদের E-commerce Dashboard Project-এর উদাহরণ দিয়ে শিখব।

## ১. Consumer কী?

সহজ ভাষায়:

Consumer হলো এমন একটি Python class, যেটি WebSocket connection এবং সেই connection-এর মাধ্যমে আসা message handle করে।

সাধারণ Django-তে:

- User API request পাঠায়।
    
- Django request process করে।
    
- Response পাঠায়।
    
- Connection-এর কাজ শেষ হয়।
    

কিন্তু WebSocket-এর ক্ষেত্রে:

- User-এর সঙ্গে server-এর connection তৈরি হয়।
    
- Connection open থাকে।
    
- User এবং server দুই দিকেই message আদান-প্রদান করতে পারে।
    
- Connection বন্ধ না হওয়া পর্যন্ত communication চলতে পারে।
    

### Real Project Example

ধরো, তোমার E-commerce Dashboard-এ Admin বসে আছে।

একজন Customer নতুন Order করল।

তখন:

1. Customer Order API call করল।
    
2. Django Database-এ Order save করল।
    
3. Consumer-এর মাধ্যমে Admin Dashboard-এ notification পাঠানো হলো।
    
4. Admin সঙ্গে সঙ্গে নতুন Order দেখতে পেল।
    

[Design an Order Tracking System. System Requirements | by Ankit Kumar Srivastava | Medium](https://images.openai.com/static-rsc-4/b8mrI2GnOxM-eLByaLgRZ-_lKxZHAgono2HBCP2SPgnKnR-bRqSC82uYav9bgDxEoBzXwNuCyMMpTcI0_HRrTWEU6CR8R35M5aMUyGNXZM02U8CFKsYbEdCSWeghlCt-TPTm5JYEcm_UWyY9X4e920gssrDQkMD_WvKDp8IA_XA?purpose=inline)

[medium.com](https://medium.com/%40ankitviddya/design-an-order-tracking-system-7ddfbe3476d9?utm_source=chatgpt.com)

## ২. Consumer কত প্রকার?

Django Channels-এ প্রধানত দুই ধরনের Consumer ব্যবহার করা হয়।

|Consumer|কাজ|
|---|---|
|Sync Consumer|Synchronous code execute করে|
|Async Consumer|Asynchronous code execute করে|

এছাড়াও WebSocket-এর জন্য কিছু convenient base class আছে:

- `WebsocketConsumer`
    
- `AsyncWebsocketConsumer`
    
- `JsonWebsocketConsumer`
    
- `AsyncJsonWebsocketConsumer`
    

আমাদের Project-এ আমরা `AsyncJsonWebsocketConsumer` ব্যবহার করব।

কেন?

কারণ আমরা JSON format-এ message পাঠাব এবং receive করব। পাশাপাশি asynchronous communication ব্যবহার করতে পারব।

## ৩. Project Folder Structure

আমাদের E-commerce Project-এর `orders` app-এর মধ্যে Consumer তৈরি করব।

```
ecommerce/
│
├── ecommerce/
│   ├── settings.py
│   ├── asgi.py
│   └── urls.py
│
├── orders/
│   ├── __init__.py
│   ├── models.py
│   ├── views.py
│   ├── serializers.py
│   ├── consumers.py       # New File
│   ├── routing.py         # New File
│   └── urls.py
│
└── manage.py
```

এখানে:

- `consumers.py` → WebSocket connection ও message handle করবে।
    
- `routing.py` → WebSocket URL কোন Consumer-এ যাবে তা নির্ধারণ করবে। (এটি Routing Topic-এ বিস্তারিত শিখব।)
    

## ৪. Consumer তৈরি করব

File: orders/consumers.py

ধরো, আমরা Admin Dashboard-এর জন্য Live Order Notification তৈরি করছি।

```
from channels.generic.websocket import (
    AsyncJsonWebsocketConsumer
)


class OrderConsumer(AsyncJsonWebsocketConsumer):

    async def connect(self):

        self.group_name = "admin_orders"

        await self.channel_layer.group_add(
            self.group_name,
            self.channel_name
        )

        await self.accept()

        await self.send_json({
            "message": "Connected successfully"
        })


    async def disconnect(self, close_code):

        await self.channel_layer.group_discard(
            self.group_name,
            self.channel_name
        )


    async def receive_json(self, content, **kwargs):

        message = content.get("message")

        await self.send_json({
            "message": f"You sent: {message}"
        })


    async def order_created(self, event):

        await self.send_json({
            "type": "new_order",
            "order_id": event["order_id"],
            "message": "New order received!"
        })
```

## ৫. Consumer-এর প্রতিটি Method কী কাজ করে?

এটি খুব ভালোভাবে বুঝতে হবে। কারণ Consumer-এর মূল কাজগুলো এই Method-এর মাধ্যমেই হয়।

### A. `connect()`

```
async def connect(self):
    await self.accept()
```

যখন কোনো Frontend WebSocket connection তৈরি করতে চায়, তখন এই Method execute হয়।

উদাহরণ:

Admin Dashboard open করলে WebSocket connection তৈরি হবে।

`accept()` connection গ্রহণ করে।

### B. `disconnect()`

```
async def disconnect(self, close_code):
    print("Connection disconnected")
```

যখন User connection বন্ধ করে, তখন এই Method execute হয়।

যেমন:

- Admin browser বন্ধ করল।
    
- Dashboard থেকে অন্য page-এ চলে গেল।
    
- Internet connection বিচ্ছিন্ন হলো।
    

### C. `receive_json()`

```
async def receive_json(self, content, **kwargs):

    message = content.get("message")

    await self.send_json({
        "message": message
    })
```

যখন Frontend থেকে JSON message আসবে, তখন এই Method execute হবে।

Frontend পাঠাল:

```
{
    "message": "Hello Server"
}
```

Consumer সেই message receive করবে এবং response পাঠাবে।

### D. `send_json()`

এটি JSON format-এ Frontend-এ message পাঠায়।

```
await self.send_json({
    "message": "New Order Received"
})
```

Frontend এই message সঙ্গে সঙ্গে receive করতে পারবে।

### E. `group_add()`

```
await self.channel_layer.group_add(
    "admin_orders",
    self.channel_name
)
```

এটি Consumer-এর বর্তমান connection-কে একটি Group-এ যুক্ত করে।

ধরো, তোমার ৫ জন Admin একই Dashboard-এ login করেছে।

সবাইকে একই notification পাঠাতে চাইলে তাদের একই Group-এ রাখতে পারো।

### F. `group_discard()`

```
await self.channel_layer.group_discard(
    "admin_orders",
    self.channel_name
)
```

এটি কোনো connection-কে Group থেকে সরিয়ে দেয়।

### G. `order_created()`

```
async def order_created(self, event):

    await self.send_json({
        "order_id": event["order_id"]
    })
```

এটি একটি custom event handler।

যখন Channel Layer থেকে `order.created` event আসবে, Channels স্বয়ংক্রিয়ভাবে `order_created()` Method call করবে।

এখানে একটা গুরুত্বপূর্ণ বিষয়:

`group_send()` দিয়ে Event পাঠালে Group-এর সব connected Consumer সেই Event পাবে।

## ৬. Channel Layer Configure করতে হবে

আমাদের Consumer-এ `group_add()` এবং `group_send()` ব্যবহার করছি।

এগুলো কাজ করার জন্য Channel Layer প্রয়োজন।

Development-এর জন্য আপাতত InMemoryChannelLayer ব্যবহার করতে পারো।

File: ecommerce/settings.py

```
CHANNEL_LAYERS = {
    "default": {
        "BACKEND": "channels.layers.InMemoryChannelLayer"
    }
}
```

মনে রাখবে:

- InMemoryChannelLayer শুধু একই process-এর মধ্যে কাজ করে।
    
- Production বা multiple worker-এর জন্য Redis ব্যবহার করবে।
    
- Redis configuration আমরা Channel Layers Topic-এ বিস্তারিত শিখব।
    

## ৭. DRF API থেকে Consumer-এ Notification পাঠাব কীভাবে?

এটাই আমাদের Project-এর সবচেয়ে গুরুত্বপূর্ণ অংশ।

ধরো, Customer Order Create API call করল। Order save হওয়ার পর Admin-দের notification পাঠাতে চাই।

File: orders/views.py

```
from rest_framework.generics import CreateAPIView
from asgiref.sync import async_to_sync
from channels.layers import get_channel_layer

from .models import Order
from .serializers import OrderSerializer


class OrderCreateView(CreateAPIView):

    queryset = Order.objects.all()
    serializer_class = OrderSerializer

    def perform_create(self, serializer):

        order = serializer.save()

        channel_layer = get_channel_layer()

        async_to_sync(channel_layer.group_send)(
            "admin_orders",
            {
                "type": "order.created",
                "order_id": order.id
            }
        )
```

এখানে কী হচ্ছে?

1. `serializer.save()` → Database-এ Order save করছে।
    
2. `get_channel_layer()` → Channel Layer নিয়ে আসছে।
    
3. `group_send()` → `admin_orders` Group-এ Event পাঠাচ্ছে।
    
4. `"type": "order.created"` → Consumer-এর `order_created()` Method execute করছে।
    
5. Admin Dashboard-এ JSON notification পৌঁছে যাচ্ছে।
    

এখানে লক্ষ করো, Order Create API এখনো DRF দিয়েই তৈরি হয়েছে। Channels শুধু notification পাঠানোর কাজ করছে।

## ৮. সম্পূর্ণ Communication Flow

এবার পুরো বিষয়টা একসঙ্গে বোঝো:

Customer

Order Create API call

Django REST Framework

Order Database-এ Save

Channel Layer

admin_orders Group-এ Event পাঠায়

OrderConsumer

order_created() execute করে

Admin Dashboard

Live Order Notification পায়

## ৯. Sync Consumer vs Async Consumer

|বিষয়|Sync|Async|
|---|---|---|
|Class|WebsocketConsumer|AsyncWebsocketConsumer|
|Method|Normal `def`|`async def`|
|I/O operation|Blocking হতে পারে|Non-blocking হতে পারে|
|`await`|ব্যবহার হয় না|ব্যবহার হয়|
|ব্যবহার|Synchronous workflow|Asynchronous workflow|

আমাদের Project-এ `AsyncJsonWebsocketConsumer` ব্যবহার করছি।

## ১০. কোন File-এ কী Code থাকবে?

|File|কাজ|
|---|---|
|`consumers.py`|WebSocket connection handle|
|`routing.py`|WebSocket URL mapping|
|`asgi.py`|ASGI application configuration|
|`settings.py`|Channel Layer configuration|
|`views.py`|DRF API থেকে notification পাঠানো|

## ১১. Consumers Topic-এর গুরুত্বপূর্ণ বিষয়

তোমার মনে রাখতে হবে:

- একটি Consumer একটি WebSocket connection handle করে।
    
- একই Consumer-এর অনেকগুলো connection থাকতে পারে।
    
- Group ব্যবহার করে একাধিক connected user-কে একই Event পাঠানো যায়।
    
- `receive_json()` Frontend থেকে JSON receive করে।
    
- `send_json()` Frontend-এ JSON পাঠায়।
    
- `group_send()` Group-এর connected Consumer-দের Event পাঠায়।
    

Security: বাস্তব Project-এ Admin Group-এ যোগ করার আগে `self.scope["user"]` দিয়ে Authentication ও Admin Permission যাচাই করবে। শুধু Group-এর নাম জানলেই যেন কেউ Admin Notification পেতে না পারে।

## ১২. তোমার শেখা যাচাই করি

প্রশ্ন 1: Frontend থেকে JSON message আসলে কোন Method execute হবে?

connect()

receive_json()

disconnect()

প্রশ্ন 2: একই Notification একাধিক Admin-কে পাঠাতে কোনটি ব্যবহার করবে?

group_send()

accept()

disconnect()

প্রশ্ন 3: Consumer-এর WebSocket connection গ্রহণ করে কোন Method?

send_json()

connect()

group_discard()

Check Answers

পরবর্তী Topic হবে Routing। সেখানে শিখব `routing.py` কীভাবে তৈরি করতে হয়, WebSocket URL কীভাবে Consumer-এর সঙ্গে connect করতে হয় এবং Frontend থেকে কীভাবে connection তৈরি করতে হয়।

---
# Django Channels – Routing

Next Topic: Routing

Django Channels-এর Routing-এর কাজ হলো কোন WebSocket URL-এ connection আসলে কোন Consumer সেই connection handle করবে, তা নির্ধারণ করা।

সহজভাবে বললে:

- URL বলে দেয় কোন Consumer execute হবে।
    
- Consumer connection handle করে।
    
- Routing URL এবং Consumer-এর মধ্যে connection তৈরি করে।
    

আমরা আমাদের E-commerce Dashboard Project দিয়েই শিখব।

## ১. Routing কেন প্রয়োজন?

ধরো, তোমার E-commerce Project-এ দুটি Real-time Feature আছে:

1. Admin Dashboard-এর Live Order Notification।
    
2. Customer এবং Support-এর Live Chat।
    

এখন দুটি আলাদা Consumer আছে:

- `OrderConsumer`
    
- `ChatConsumer`
    

কিন্তু Django কীভাবে বুঝবে কোন URL-এর জন্য কোন Consumer ব্যবহার করতে হবে?

এখানেই Routing দরকার।

WebSocket Routing

`/ws/orders/`

Admin Order Notification

OrderConsumer

`/ws/chat/`

Live Chat

ChatConsumer

অর্থাৎ প্রতিটি WebSocket URL-এর জন্য আলাদা Consumer নির্ধারণ করতে পারবে।

## ২. Project Folder Structure

আমাদের Project এমন হবে:

```
ecommerce/
│
├── manage.py
│
├── ecommerce/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   └── asgi.py
│
├── orders/
│   ├── consumers.py
│   └── routing.py
│
├── chat/
│   ├── consumers.py
│   └── routing.py
│
└── accounts/
```

এখানে:

- `orders/routing.py` → Order-এর WebSocket URL।
    
- `chat/routing.py` → Chat-এর WebSocket URL।
    
- `ecommerce/asgi.py` → সব WebSocket Routing একসঙ্গে connect করবে।
    

## ৩. প্রথমে Consumer তৈরি করি

আগের Topic-এ আমরা `OrderConsumer` তৈরি করেছি। এবার Chat-এর জন্য আরেকটি Consumer তৈরি করি।

File: chat/consumers.py

```
from channels.generic.websocket import AsyncJsonWebsocketConsumer


class ChatConsumer(AsyncJsonWebsocketConsumer):

    async def connect(self):
        await self.accept()

        await self.send_json({
            "message": "Chat connected successfully"
        })

    async def disconnect(self, close_code):
        print("Chat disconnected")

    async def receive_json(self, content, **kwargs):

        message = content.get("message")

        await self.send_json({
            "message": message
        })
```

এটি একটি basic Chat Consumer। আপাতত message receive করে একই user-কে response দেবে।

## ৪. Order Routing তৈরি করি

File: orders/routing.py

```
from django.urls import path

from .consumers import OrderConsumer


websocket_urlpatterns = [
    path(
        "ws/orders/",
        OrderConsumer.as_asgi()
    ),
]
```

এখানে গুরুত্বপূর্ণ বিষয়:

`OrderConsumer.as_asgi()` কেন লিখলাম?

Consumer-কে ASGI application-এ convert করার জন্য `as_asgi()` ব্যবহার করা হয়, যাতে Routing incoming WebSocket connection-কে Consumer-এর কাছে পাঠাতে পারে।

## ৫. Chat Routing তৈরি করি

File: chat/routing.py

```
from django.urls import path

from .consumers import ChatConsumer


websocket_urlpatterns = [
    path(
        "ws/chat/",
        ChatConsumer.as_asgi()
    ),
]
```

এখন আমাদের দুটি WebSocket URL তৈরি হলো:

|WebSocket URL|Consumer|
|---|---|
|`/ws/orders/`|OrderConsumer|
|`/ws/chat/`|ChatConsumer|

## ৬. Main Routing তৈরি করি

এখন দুটি App-এর Routing এক জায়গায় নিয়ে আসব।

File: ecommerce/asgi.py

আগের Installation Topic-এ আমরা `asgi.py` configure করেছিলাম। এবার সেটি update করব।

```
import os

from django.core.asgi import get_asgi_application
from channels.routing import (
    ProtocolTypeRouter,
    URLRouter,
)
from channels.auth import AuthMiddlewareStack

os.environ.setdefault(
    "DJANGO_SETTINGS_MODULE",
    "ecommerce.settings"
)

django_asgi_app = get_asgi_application()

import orders.routing
import chat.routing

application = ProtocolTypeRouter({

    "http": django_asgi_app,

    "websocket": AuthMiddlewareStack(
        URLRouter(
            orders.routing.websocket_urlpatterns
            + chat.routing.websocket_urlpatterns
        )
    ),
})
```

### এবার Code বুঝি

A. ProtocolTypeRouter

```
application = ProtocolTypeRouter({
    "http": django_asgi_app,
    "websocket": AuthMiddlewareStack(...),
})
```

এটি incoming connection-এর Protocol দেখে সিদ্ধান্ত নেয়:

- HTTP হলে Django handle করবে।
    
- WebSocket হলে WebSocket Routing-এ পাঠাবে।
    

B. URLRouter

```
URLRouter(
    orders.routing.websocket_urlpatterns
    + chat.routing.websocket_urlpatterns
)
```

এখানে দুটি App-এর URL pattern একসঙ্গে যুক্ত করেছি।

এখন URL অনুযায়ী সঠিক Consumer execute হবে।

C. AuthMiddlewareStack

```
AuthMiddlewareStack(
    URLRouter(...)
)
```

এটি WebSocket connection-এর সঙ্গে Django session authentication যুক্ত করে।

এর ফলে Consumer-এর মধ্যে:

```
self.scope["user"]
```

দিয়ে connected user-এর পরিচয় পাওয়া যায়।

মনে রাখবে, Authentication পাওয়া আর Permission যাচাই করা এক বিষয় নয়। Admin-only notification-এর জন্য আলাদাভাবে Admin Permission যাচাই করতে হবে।

## ৭. Frontend থেকে WebSocket Connection তৈরি করব

এখন আমাদের React বা JavaScript Frontend থেকে WebSocket URL-এ connect করতে হবে।

ধরো, Admin Dashboard-এর জন্য Order Notification চালু করব।

File: frontend/src/websocket.js

```
const socket = new WebSocket(
    "ws://127.0.0.1:8000/ws/orders/"
);

socket.onopen = () => {
    console.log("WebSocket Connected");
};

socket.onmessage = (event) => {
    const data = JSON.parse(event.data);

    console.log("Received:", data);
};

socket.onerror = (error) => {
    console.log("WebSocket Error:", error);
};

socket.onclose = () => {
    console.log("WebSocket Disconnected");
};
```

এখানে কী হবে?

1. Frontend `/ws/orders/` URL-এ connection তৈরি করবে।
    
2. Django Channels Routing URL match করবে।
    
3. `OrderConsumer` execute হবে।
    
4. Consumer-এর `connect()` Method call হবে।
    
5. `accept()` connection গ্রহণ করবে।
    
6. Frontend message পাবে।
    

Expected response:

```
{
    "message": "Connected successfully"
}
```

এটি আগের Topic-এ তৈরি করা `OrderConsumer` থেকে আসবে।

## ৮. পুরো Project Flow

Frontend

ws://localhost:8000/ws/orders/

ecommerce/asgi.py

ProtocolTypeRouter

orders/routing.py

URL matching

OrderConsumer

connect(), receive_json(), disconnect()

## ৯. Server Run করে Test করব

Terminal-এ:

```
python manage.py runserver
```

তারপর Frontend থেকে WebSocket connection তৈরি করো।

Expected Result

```
WebSocket Connected

Received:
{
    "message": "Connected successfully"
}
```

Development-এর জন্য Daphne-এর ASGI server ব্যবহার হচ্ছে। Production-এ উপযুক্ত ASGI server configure করতে হবে।

## ১০. Routing Topic-এ কোন File কী কাজ করে?

|File|Responsibility|
|---|---|
|`orders/consumers.py`|Order WebSocket handle|
|`orders/routing.py`|Order WebSocket URL|
|`chat/consumers.py`|Chat WebSocket handle|
|`chat/routing.py`|Chat WebSocket URL|
|`ecommerce/asgi.py`|সব Routing connect|
|`settings.py`|Channels configuration|

## ১১. কিছু গুরুত্বপূর্ণ বিষয় মনে রাখবে

- `routing.py` তৈরি করা বাধ্যতামূলক নির্দিষ্ট filename নয়, তবে এটি প্রচলিত convention।
    
- প্রতিটি App-এর আলাদা Routing থাকতে পারে।
    
- `as_asgi()` ব্যবহার করে Consumer-কে routing-এর সঙ্গে connect করতে হয়।
    
- HTTP URL এবং WebSocket URL আলাদা।
    
- WebSocket URL সাধারণত `ws://` অথবা secure connection-এর জন্য `wss://` দিয়ে শুরু হয়।
    
- `AuthMiddlewareStack` ব্যবহার করলে Session Authentication পাওয়া যায়।
    

## ১২. ছোট্ট Practice

নিজে বোঝার চেষ্টা করো:

1. `/ws/chat/` URL কোন Consumer-এ যাবে?

OrderConsumer

ChatConsumer

Django View

2. সব App-এর WebSocket Routing কোথায় connect করব?

settings.py

urls.py

asgi.py

3. Consumer-কে Routing-এর সঙ্গে connect করতে কোন Method লাগে?

as_asgi()

connect()

send_json()

Submit Answers

পরবর্তী Topic: Database Access

সেখানে শিখব:

- Consumer থেকে Database Query কীভাবে করবে।
    
- Async Consumer-এ ORM ব্যবহার করার নিয়ম।
    
- `database_sync_to_async` কী?
    
- Order Database থেকে fetch করে WebSocket-এ কীভাবে পাঠাবে।
    

তুমি যখন `Database Access` বলবে, তখন শুধু এই Topic নিয়েই আমাদের E-commerce Project-এ বাস্তব Code লিখব।

---
# Django Channels – Database Access

Next Topic: Database Access

এই Topic-এ আমরা শিখব কীভাবে Django Channels-এর Consumer থেকে Database-এর Data Read, Create এবং Update করতে হয়।

আমরা আগের E-commerce Project-এর `OrderConsumer` ব্যবহার করব।

এই Topic-এর সবচেয়ে গুরুত্বপূর্ণ বিষয় হলো:

Django Channels-এ আমরা অনেক সময় `AsyncConsumer` বা `AsyncJsonWebsocketConsumer` ব্যবহার করি। কিন্তু Django ORM-এর অনেক Database Operation synchronous।

তাই Async Consumer-এর মধ্যে সরাসরি synchronous ORM ব্যবহার করলে সমস্যা হতে পারে।

এজন্য আমাদের জানতে হবে:

- `database_sync_to_async`
    
- `aget()`
    
- `acreate()`
    
- `afilter()`
    
- `sync_to_async`
    
- `close_old_connections()`
    

## ১. Database Access কেন প্রয়োজন?

ধরো, Admin Dashboard-এ একজন Admin WebSocket-এর মাধ্যমে নতুন Order-এর তথ্য দেখতে চায়।

তখন Consumer-কে Database থেকে Order-এর তথ্য আনতে হবে।

উদাহরণ:

- নতুন Order-এর Details দেখানো।
    
- Order Status Check করা।
    
- Customer Information Fetch করা।
    
- WebSocket থেকে Order Status Update করা।
    

[E-commerce Dashboard Design (Admin Panel) by Md. Enamul Haque Chowdhury (Enam) on Dribbble](https://images.openai.com/static-rsc-4/1ypdBuKbAPeizEBo_6fzgalvLU7mEtc6-Y-syZrWCOFIkGsE0icJledt3MdePJ3kWN2Gjpl-f041sNJ_9zdrSRy8UElh6IqpsC1W1_qGPvC4aoS1z55jWo0dUKLQDOy2s6T7PnpSzpc8H2aMg3zsvPFmrki688QGfitFSWiq9mc?purpose=inline)

[dribbble.com](https://dribbble.com/shots/26548625-E-commerce-Dashboard-Design-Admin-Panel?utm_source=chatgpt.com)

আমাদের Flow হবে:

Frontend WebSocket

Request পাঠাবে

OrderConsumer

Request Receive করবে

Database Access

ORM Query Execute করবে

Database

Order Data Return করবে

Frontend

JSON Response পাবে

## ২. প্রথমে Database Model তৈরি করি

আমাদের E-commerce Project-এ Order Model থাকবে।

File: orders/models.py

```
from django.db import models


class Order(models.Model):

    customer_name = models.CharField(max_length=100)

    total_price = models.DecimalField(
        max_digits=10,
        decimal_places=2
    )

    status = models.CharField(
        max_length=30,
        default="pending"
    )

    created_at = models.DateTimeField(
        auto_now_add=True
    )

    def __str__(self):
        return f"Order #{self.id}"
```

Migration চালাবে:

```
python manage.py makemigrations
python manage.py migrate
```

এখন আমাদের Database-এ Order Table তৈরি হয়েছে।

## ৩. Async Consumer-এর মধ্যে সরাসরি ORM ব্যবহার করা যাবে?

ধরো তুমি এমন Code লিখলে:

```
async def receive_json(self, content, **kwargs):

    orders = Order.objects.all()

    await self.send_json({
        "message": "Orders fetched"
    })
```

এটি ঠিক নয়।

কারণ `Order.objects.all()` একটি synchronous ORM QuerySet তৈরি করে। QuerySet evaluate হলে synchronous Database Access হতে পারে।

Async Consumer-এর মধ্যে synchronous ORM Operation সরাসরি চালালে `SynchronousOnlyOperation` Error হতে পারে।

তাই আমাদের Async-compatible Database Access ব্যবহার করতে হবে।

## ৪. `database_sync_to_async` কী?

এটি Django Channels-এর একটি বিশেষ decorator/wrapper।

এর কাজ হলো synchronous Database Function-কে Async Consumer থেকে নিরাপদভাবে call করার উপযোগী করা।

Import:

```
from channels.db import database_sync_to_async
```

এখন আমরা একটি Database Function তৈরি করব।

File: orders/consumers.py

```
from channels.generic.websocket import AsyncJsonWebsocketConsumer
from channels.db import database_sync_to_async

from .models import Order


class OrderConsumer(AsyncJsonWebsocketConsumer):

    async def connect(self):
        await self.accept()

        await self.send_json({
            "message": "Connected successfully"
        })

    @database_sync_to_async
    def get_orders(self):

        orders = Order.objects.all().values(
            "id",
            "customer_name",
            "total_price",
            "status"
        )

        return list(orders)

    async def receive_json(self, content, **kwargs):

        orders = await self.get_orders()

        await self.send_json({
            "orders": orders
        })
```

### এখানে কী হচ্ছে?

Step 1: Decorator Import

```
from channels.db import database_sync_to_async
```

Database Access-এর জন্য decorator import করলাম।

Step 2: Database Function তৈরি

```
@database_sync_to_async
def get_orders(self):
    orders = Order.objects.all()
    return list(orders.values())
```

এখানে Database Query synchronous function-এর মধ্যে রেখেছি।

Step 3: Async Consumer থেকে Call

```
orders = await self.get_orders()
```

এখানে `await` দিয়ে Database Function-এর result নিচ্ছি।

Step 4: Frontend-এ পাঠানো

```
await self.send_json({
    "orders": orders
})
```

Database থেকে পাওয়া Order JSON আকারে Frontend-এ পাঠানো হচ্ছে।

এটাই মূল Concept

`database_sync_to_async` ব্যবহার করলে synchronous Django ORM-কে Async Consumer থেকে ব্যবহার করতে পারবে।

## ৫. Database থেকে Single Order Fetch করব

ধরো, Admin একটি নির্দিষ্ট Order-এর Details দেখতে চায়।

Frontend পাঠাবে:

```
{
    "action": "get_order",
    "order_id": 15
}
```

এখন Consumer-এ Function তৈরি করব।

File: orders/consumers.py

```
@database_sync_to_async
def get_order(self, order_id):

    try:
        order = Order.objects.get(id=order_id)

        return {
            "id": order.id,
            "customer_name": order.customer_name,
            "total_price": str(order.total_price),
            "status": order.status
        }

    except Order.DoesNotExist:
        return None
```

এখন `receive_json()`-এ call করব:

```
async def receive_json(self, content, **kwargs):

    action = content.get("action")

    if action == "get_order":

        order_id = content.get("order_id")

        order = await self.get_order(order_id)

        if order is None:
            await self.send_json({
                "error": "Order not found"
            })
            return

        await self.send_json({
            "order": order
        })
```

এখানে `str(order.total_price)` ব্যবহার করেছি কারণ Decimal Value JSON-এ সরাসরি পাঠানোর পরিবর্তে String হিসেবে পাঠানো নিরাপদ।

## ৬. Database-এ নতুন Order Create করব

ধরো, WebSocket-এর মাধ্যমে নতুন Order Create করতে চাই।

File: orders/consumers.py

```
@database_sync_to_async
def create_order(self, data):

    order = Order.objects.create(
        customer_name=data["customer_name"],
        total_price=data["total_price"],
        status="pending"
    )

    return {
        "id": order.id,
        "customer_name": order.customer_name,
        "total_price": str(order.total_price),
        "status": order.status
    }
```

এখন Consumer-এর `receive_json()`-এ:

```
async def receive_json(self, content, **kwargs):

    action = content.get("action")

    if action == "create_order":

        order = await self.create_order(content)

        await self.send_json({
            "message": "Order created successfully",
            "order": order
        })
```

বাস্তব Project-এর জন্য সতর্কতা: E-commerce-এ Customer Order Create করার জন্য সাধারণত DRF API ব্যবহার করাই ভালো। WebSocket দিয়ে Order Create করলে অবশ্যই Authentication, Permission, Input Validation এবং Business Rules যাচাই করতে হবে।

## ৭. Database-এর Existing Order Update করব

ধরো, Admin Order Status পরিবর্তন করল।

আগে Order ছিল:

```
Status: pending
```

Admin পরিবর্তন করল:

```
Status: confirmed
```

File: orders/consumers.py

```
@database_sync_to_async
def update_order_status(self, order_id, status):

    try:
        order = Order.objects.get(id=order_id)

        order.status = status

        order.save(update_fields=["status"])

        return {
            "id": order.id,
            "status": order.status
        }

    except Order.DoesNotExist:
        return None
```

Consumer থেকে call:

```
result = await self.update_order_status(
    order_id=15,
    status="confirmed"
)
```

এখানে Database-এর Order Status update হচ্ছে।

বাস্তবে Status পরিবর্তনের আগে allowed status এবং Admin permission যাচাই করতে হবে।

## ৮. Django-এর Native Async ORM Methods

এটি খুব গুরুত্বপূর্ণ।

Django-এর নতুন Version-গুলোতে অনেক ORM Operation-এর Async Version রয়েছে।

যেমন:

|Synchronous ORM|Async ORM|
|---|---|
|`get()`|`aget()`|
|`create()`|`acreate()`|
|`first()`|`afirst()`|
|`count()`|`acount()`|
|`exists()`|`aexists()`|
|`delete()`|`adelete()`|
|`update()`|`aupdate()`|

এগুলো ব্যবহার করতে `database_sync_to_async` সবসময় প্রয়োজন হয় না।

### Example: `aget()`

```
async def get_order(self, order_id):

    try:
        order = await Order.objects.aget(
            id=order_id
        )

        return {
            "id": order.id,
            "customer_name": order.customer_name,
            "status": order.status
        }

    except Order.DoesNotExist:
        return None
```

### Example: `acreate()`

```
async def create_order(self, data):

    order = await Order.objects.acreate(
        customer_name=data["customer_name"],
        total_price=data["total_price"],
        status="pending"
    )

    return order.id
```

### Example: `afilter()`

```
async def get_pending_orders(self):

    orders = Order.objects.filter(
        status="pending"
    )

    result = []

    async for order in orders:
        result.append({
            "id": order.id,
            "customer_name": order.customer_name,
            "status": order.status
        })

    return result
```

কোনটি কখন ব্যবহার করবে?

- Django-এর Async ORM support থাকা Operation → Native async methods ব্যবহার করতে পারো।
    
- Complex synchronous ORM logic → `database_sync_to_async` ব্যবহার করতে পারো।
    
- Multiple Database Operation-সহ transaction → synchronous function-এর মধ্যে transaction রেখে `database_sync_to_async` দিয়ে call করো।
    

মনে রাখবে, সব ORM Operation-এর Async Version নেই। তোমার Django Version অনুযায়ী support যাচাই করবে।

## ৯. `database_sync_to_async` এবং `sync_to_async`-এর পার্থক্য

|বিষয়|database_sync_to_async|sync_to_async|
|---|---|---|
|Package|`channels.db`|`asgiref.sync`|
|কাজ|Database function|সাধারণ sync function|
|Database connection cleanup|করে|নিজে থেকে Channels-এর DB cleanup করে না|
|ORM-এর জন্য|বিশেষভাবে উপযোগী|সাধারণত প্রথম পছন্দ নয়|

Example:

```
from channels.db import database_sync_to_async

from asgiref.sync import sync_to_async
```

Database-এর কাজ হলে Channels-এর `database_sync_to_async` ব্যবহার করাই ভালো।

## ১০. `close_old_connections()` কী?

WebSocket connection দীর্ঘ সময় খোলা থাকতে পারে।

HTTP request-এর মতো WebSocket-এর প্রতিটি message-এর পর স্বয়ংক্রিয়ভাবে একইভাবে Database Connection cleanup হয় না।

এজন্য Channels-এর `aclose_old_connections()` ব্যবহার করতে পারো যখন দীর্ঘ সময় পর Consumer থেকে Database Access করছ।

```
from channels.db import aclose_old_connections

async def receive_json(self, content, **kwargs):

    await aclose_old_connections()

    orders = await self.get_orders()

    await self.send_json({
        "orders": orders
    })
```

এটি প্রয়োজন অনুযায়ী ব্যবহার করবে; প্রতিটি Database Function-এর আগে অকারণে call করার দরকার নেই।

## ১১. Real Project-এ কোন Architecture ব্যবহার করবে?

আমাদের E-commerce Dashboard-এর জন্য আমি এই Architecture Recommend করব:

|কাজ|Technology|
|---|---|
|Customer Order Create|DRF API|
|Order Database Save|Django ORM|
|Order List Fetch|DRF API|
|Live Order Notification|Django Channels|
|Notification-এর জন্য Order Details Fetch|Consumer + Async ORM|
|Admin Status Update|DRF API|
|Status Update Notification|Django Channels|

একটি গুরুত্বপূর্ণ বাস্তব বিষয়: Consumer-এর মধ্যে Database থেকে Order Fetch করে WebSocket-এ পাঠানোর পাশাপাশি DRF API-ও ব্যবহার করতে পারো। একই কাজ দুই জায়গায় অপ্রয়োজনীয়ভাবে duplicate করার দরকার নেই।

## ১২. Final Folder Structure

```
ecommerce/
│
├── ecommerce/
│   ├── settings.py
│   ├── asgi.py
│   └── urls.py
│
├── orders/
│   ├── models.py
│   ├── serializers.py
│   ├── views.py
│   ├── urls.py
│   ├── consumers.py
│   └── routing.py
│
├── chat/
│   ├── consumers.py
│   └── routing.py
│
└── manage.py
```

## ১৩. এই Topic থেকে যা মনে রাখবে

## Database Access Cheat Sheet

- `database_sync_to_async` → Sync ORM-কে Async Consumer থেকে ব্যবহার।
    
- `aget()` → Single Object Fetch।
    
- `acreate()` → New Object Create।
    
- `afilter()` → Multiple Objects Filter।
    
- `acount()` → Object Count।
    
- `aexists()` → Object Exists Check।
    
- `aclose_old_connections()` → প্রয়োজন অনুযায়ী পুরোনো DB Connection cleanup।
    

Official Documentation:

- [Channels – Database Access](https://channels.readthedocs.io/en/stable/topics/databases.html?utm_source=chatgpt.com)
    
- [Django – Asynchronous ORM Queries](https://docs.djangoproject.com/en/stable/topics/db/queries/?utm_source=chatgpt.com#asynchronous-queries)
    

## ১৪. তোমার জন্য Practice

নিজে চেষ্টা করো:

1. Async Consumer-এর মধ্যে synchronous ORM ব্যবহার করতে কোনটি ব্যবহার করবে?

database_sync_to_async

JsonResponse

path

2. একটি Order Async ORM দিয়ে fetch করতে কোনটি ব্যবহার করবে?

Order.objects.get()

Order.objects.aget()

Order.objects.save()

3. দীর্ঘ সময়ের WebSocket connection থেকে Database Access করার আগে প্রয়োজন অনুযায়ী কোনটি ব্যবহার করতে পারো?

aclose_old_connections()

accept()

group_send()

Submit Answers

পরবর্তী Topic-এর নাম বলো। আমরা একইভাবে শুধু সেই Topic নিয়ে বিস্তারিত Code ও Project Implementation শিখব।

----
# Django Channels – Channel Layers

Next Topic: Channel Layers

Django Channels-এর সবচেয়ে গুরুত্বপূর্ণ Concept-গুলোর মধ্যে একটি হলো Channel Layers।

এই Topic ভালোভাবে বুঝলে তুমি বুঝতে পারবে কীভাবে একজন Customer-এর Action থেকে অন্য Admin বা User-এর Browser-এ Real-time Message পাঠানো যায়।

আমরা আগের E-commerce Dashboard Project দিয়েই শিখব।

## ১. Channel Layers কী?

সহজ ভাষায়:

Channel Layer হলো এমন একটি communication system, যার মাধ্যমে একাধিক Consumer-এর মধ্যে Message আদান-প্রদান করা যায়।

ধরো, তোমার E-commerce Dashboard-এ ৩ জন Admin একই সময়ে Login করে আছে।

একজন Customer নতুন Order করল।

তুমি চাও তিনজন Admin-ই সঙ্গে সঙ্গে Notification পাক।

এখন সমস্যা হলো:

প্রতিটি Admin-এর আলাদা WebSocket Connection এবং আলাদা Consumer instance রয়েছে।

একটি Consumer সরাসরি অন্য Consumer-এর সঙ্গে কথা বলতে পারে না।

এখানেই Channel Layer সাহায্য করে।

[Scaling Django Websockets with Channels and Daphne: Building Real-Time Apps That Don’t Break Under Load | by Hash Block | Medium](https://images.openai.com/static-rsc-4/N9JeUZ5AeZmcXBi0ewqej1GOlqAFfs9YN9tMfB-cZ8cnFgDgzYNsL12XFk2GF9cF6W-LFwqC6XGGR_rB3IaQTo7MzyUXkkSuF8JNYyoz18jXjNK9EJhwv9QuZIqmaQbyRhDY4RilxvwX-Gh0iuozDxfpGorYLYLWh3aNG4hsBjU?purpose=inline)

[medium.com](https://medium.com/%40connect.hashblock/scaling-django-websockets-with-channels-and-daphne-building-real-time-apps-that-dont-break-under-753d0ebaa91a?utm_source=chatgpt.com)

## ২. Channel Layers কেন ব্যবহার করব?

ধরো:

|Admin|Connection|
|---|---|
|Admin A|Consumer 1|
|Admin B|Consumer 2|
|Admin C|Consumer 3|

Customer নতুন Order তৈরি করল।

তুমি চাও:

- Admin A Notification পাক।
    
- Admin B Notification পাক।
    
- Admin C Notification পাক।
    

তখন Channel Layer-এর Group ব্যবহার করে একই Message তিনজনকে পাঠাতে পারবে।

Channel Layer ছাড়া এই ধরনের একাধিক Consumer-এর মধ্যে coordinated communication করা কঠিন।

## ৩. Channel Layer-এর গুরুত্বপূর্ণ Components

প্রথমে তিনটি বিষয় বুঝে নাও:

### A. Channel

প্রতিটি Consumer connection-এর জন্য একটি আলাদা Channel Name থাকে।

```
self.channel_name
```

এটি Channels নিজে তৈরি করে।

উদাহরণ:

```
specific.abcd1234!xyz
specific.efgh5678!abc
```

এগুলো কেবল উদাহরণ; বাস্তবে নাম স্বয়ংক্রিয়ভাবে তৈরি হয়।

### B. Group

Group হলো একাধিক Channel-এর একটি Collection।

উদাহরণ:

```
admin_orders
```

তোমার তিনজন Admin এই Group-এ যুক্ত থাকলে Group-এ Message পাঠালে তিনজনই পাবে।

### C. Channel Layer

Channel Layer হলো সেই ব্যবস্থা, যা Channel এবং Group-এর মধ্যে Message আদান-প্রদান পরিচালনা করে।

## ৪. Channel Layer Install করব

আমরা Production-oriented Project-এর জন্য Redis ব্যবহার করব।

Terminal-এ:

```
pip install channels-redis
```

এখানে Redis Server-ও চালু থাকতে হবে।

Local Development-এ Redis চালানোর জন্য Docker ব্যবহার করতে পারো:

```
docker run -d \
  --name ecommerce-redis \
  -p 6379:6379 \
  redis:7
```

Redis server চালু আছে কিনা পরীক্ষা করতে:

```
docker exec -it ecommerce-redis redis-cli ping
```

Expected Output:

```
PONG
```

## ৫. Channel Layer Configure করব

File: ecommerce/settings.py

আগে আমরা InMemoryChannelLayer ব্যবহার করেছিলাম। এখন সেটি Redis দিয়ে Replace করব।

```
CHANNEL_LAYERS = {
    "default": {
        "BACKEND": "channels_redis.core.RedisChannelLayer",

        "CONFIG": {
            "hosts": [
                ("127.0.0.1", 6379),
            ],
        },
    },
}
```

### Code Explanation

BACKEND

```
"BACKEND": "channels_redis.core.RedisChannelLayer"
```

এটি Django-কে বলে Channel Layer হিসেবে Redis ব্যবহার করতে।

HOSTS

```
"hosts": [
    ("127.0.0.1", 6379),
]
```

এখানে Redis Server-এর Host এবং Port দেওয়া হয়েছে।

আমাদের Local Redis:

- Host: `127.0.0.1`
    
- Port: `6379`
    

এখন তোমার Project-এর Channel Layer Redis-এর মাধ্যমে Message আদান-প্রদান করতে পারবে।

## ৬. Consumer-এর মধ্যে Group তৈরি করব

এখন আমরা Admin Dashboard-এর সব WebSocket Connection-কে একই Group-এ যুক্ত করব।

File: orders/consumers.py

```
from channels.generic.websocket import AsyncJsonWebsocketConsumer


class OrderConsumer(AsyncJsonWebsocketConsumer):

    async def connect(self):

        self.group_name = "admin_orders"

        # Admin Group-এ যুক্ত করা
        await self.channel_layer.group_add(
            self.group_name,
            self.channel_name
        )

        # WebSocket Connection Accept
        await self.accept()

    async def disconnect(self, close_code):

        # Group থেকে Connection সরিয়ে দেওয়া
        await self.channel_layer.group_discard(
            self.group_name,
            self.channel_name
        )

    async def order_created(self, event):

        # Group থেকে আসা Event Frontend-এ পাঠানো
        await self.send_json({
            "type": "new_order",
            "order_id": event["order_id"],
            "message": "New Order Received!"
        })
```

### এখানে কী হচ্ছে?

Step 1: Group Name

```
self.group_name = "admin_orders"
```

আমরা একটি Group তৈরি করার জন্য নাম নির্ধারণ করেছি।

Step 2: group_add()

```
await self.channel_layer.group_add(
    self.group_name,
    self.channel_name
)
```

এটি বর্তমান Consumer-এর Channel-কে `admin_orders` Group-এ যুক্ত করে।

Admin A, B, C সবাই connect করলে প্রত্যেকের Channel এই Group-এ যুক্ত হবে।

Step 3: group_discard()

```
await self.channel_layer.group_discard(
    self.group_name,
    self.channel_name
)
```

Admin-এর WebSocket Connection বন্ধ হলে তাকে Group থেকে সরিয়ে দেওয়া হয়।

Step 4: order_created()

এটি একটি Event Handler।

যখন Group-এর মধ্যে `order.created` Event পাঠানো হবে, তখন Channels স্বয়ংক্রিয়ভাবে `order_created()` Method execute করবে।

## ৭. group_send() ব্যবহার করে সবাইকে Notification পাঠাব

এবার Customer নতুন Order করলে Admin Group-এ Notification পাঠাব।

File: orders/views.py

```
from rest_framework.generics import CreateAPIView
from channels.layers import get_channel_layer
from asgiref.sync import async_to_sync

from .models import Order
from .serializers import OrderSerializer


class OrderCreateView(CreateAPIView):

    queryset = Order.objects.all()
    serializer_class = OrderSerializer

    def perform_create(self, serializer):

        order = serializer.save()

        channel_layer = get_channel_layer()

        async_to_sync(channel_layer.group_send)(
            "admin_orders",
            {
                "type": "order.created",
                "order_id": order.id
            }
        )
```

### এখানে সবচেয়ে গুরুত্বপূর্ণ Code:

```
async_to_sync(channel_layer.group_send)(
    "admin_orders",
    {
        "type": "order.created",
        "order_id": order.id
    }
)
```

এখানে দুটি Argument দেওয়া হয়েছে।

1. `"admin_orders"` → কোন Group-এ Message পাঠাবে।
    
2. Event Dictionary → কী Message পাঠাবে।
    

`"type": "order.created"` থেকে Channels `order_created()` Handler খুঁজে বের করে।

মনে রাখবে, `async_to_sync()` ব্যবহার করছি কারণ আমাদের DRF View synchronous এবং `group_send()` asynchronous।

## ৮. Frontend-এ Notification Receive করব

File: frontend/src/websocket.js

```
const socket = new WebSocket(
    "ws://127.0.0.1:8000/ws/orders/"
);

socket.onmessage = (event) => {

    const data = JSON.parse(event.data);

    console.log("New Notification:", data);

};
```

যখন Customer Order করবে, Admin-এর Browser-এ এমন Response আসবে:

```
{
    "type": "new_order",
    "order_id": 25,
    "message": "New Order Received!"
}
```

## Real-time Notification Flow

Customer

Order Create API

Django REST Framework

Order Save

Redis Channel Layer

group_send("admin_orders")

Admin A

Notified

Admin B

Notified

Admin C

Notified

এটাই Channel Layer-এর সবচেয়ে গুরুত্বপূর্ণ ব্যবহার।

## ৯. Channel Layer-এর গুরুত্বপূর্ণ Methods

এই Methods-গুলো ভালোভাবে মনে রাখবে।

|Method|কাজ|
|---|---|
|`channel_layer.send()`|নির্দিষ্ট Channel-এ Message পাঠায়|
|`channel_layer.group_add()`|Channel-কে Group-এ যুক্ত করে|
|`channel_layer.group_discard()`|Channel-কে Group থেকে সরায়|
|`channel_layer.group_send()`|Group-এর সব Channel-এ Event পাঠায়|
|`channel_layer.new_channel()`|নতুন Channel Name তৈরি করে|

### `send()` vs `group_send()`

send():

```
await self.channel_layer.send(
    self.channel_name,
    {
        "type": "notification"
    }
)
```

একটি নির্দিষ্ট Channel-এ Event পাঠায়।

group_send():

```
await self.channel_layer.group_send(
    "admin_orders",
    {
        "type": "order.created",
        "order_id": 25
    }
)
```

একটি Group-এর সব Channel-এ Event পাঠায়।

## ১০. InMemoryChannelLayer vs RedisChannelLayer

আগের Topic-এ আমরা InMemoryChannelLayer শিখেছিলাম। এবার দুটির পার্থক্য বোঝো।

|বিষয়|InMemory|Redis|
|---|---|---|
|Storage|Application Memory|Redis|
|Multiple Workers|Support করে না|Support করে|
|Production|সাধারণত নয়|হ্যাঁ|
|Setup|সহজ|Redis Server প্রয়োজন|
|Shared Communication|একই process|একাধিক process/server|

আমার পরামর্শ: Real Project এবং Production-এর জন্য Redis ব্যবহার করবে।

## ১১. গুরুত্বপূর্ণ Security বিষয়

আমাদের আগের `OrderConsumer`-এ সবাইকে `admin_orders` Group-এ যুক্ত করা হয়েছিল।

কিন্তু বাস্তব Project-এ এটা নিরাপদ নয়।

কারণ Customer-ও যদি `/ws/orders/` URL-এ connect করে, তাহলে তাকে Admin Group-এ যুক্ত করা যাবে না।

তাই `connect()`-এ Permission Check করবে।

```
async def connect(self):

    user = self.scope["user"]

    if not user.is_authenticated:
        await self.close()
        return

    if not user.is_staff:
        await self.close()
        return

    self.group_name = "admin_orders"

    await self.channel_layer.group_add(
        self.group_name,
        self.channel_name
    )

    await self.accept()
```

এখানে:

- Authentication Check হচ্ছে।
    
- Admin Permission Check হচ্ছে।
    
- Permission থাকলেই Group-এ যুক্ত হচ্ছে।
    

বাস্তবে Session Authentication বা Token Authentication অনুযায়ী WebSocket Authentication Configure করতে হবে।

## ১২. আমাদের Project-এর Final Folder Structure

```
ecommerce/
│
├── ecommerce/
│   ├── settings.py
│   ├── asgi.py
│   └── urls.py
│
├── orders/
│   ├── models.py
│   ├── serializers.py
│   ├── views.py
│   ├── consumers.py
│   └── routing.py
│
├── chat/
│   ├── consumers.py
│   └── routing.py
│
└── manage.py
```

## ১৩. Channel Layers থেকে যা মনে রাখবে

## Quick Revision

- Channel: একটি Consumer Connection-এর নিজস্ব Channel।
    
- Group: একাধিক Channel-এর Collection।
    
- Channel Layer: Consumer-দের মধ্যে Communication System।
    
- Redis: Channel Layer-এর Backend।
    
- group_add(): Group-এ যুক্ত করা।
    
- group_discard(): Group থেকে সরানো।
    
- group_send(): Group-এর সবাইকে Event পাঠানো।
    

আরেকটি বিষয়: Channel Layer স্থায়ী Database নয়। Message পাঠানোর জন্য এটি ব্যবহার করবে; Order বা Notification History স্থায়ীভাবে রাখতে Database ব্যবহার করবে।

Official Documentation: [Django Channels – Channel Layers](https://channels.readthedocs.io/en/stable/topics/channel_layers.html?utm_source=chatgpt.com)।

## ১৪. Practice Questions

1. একই Notification ৫ জন Admin-কে পাঠাতে কোন Method ব্যবহার করবে?

send()

group_send()

group_discard()

2. একটি Consumer-কে Group-এ যুক্ত করতে কোন Method ব্যবহার করবে?

group_add()

group_send()

new_channel()

3. Production-এ একাধিক Worker-এর মধ্যে Communication-এর জন্য কোনটি ভালো?

InMemoryChannelLayer

RedisChannelLayer

Local Variable

4. Channel Layer কি স্থায়ীভাবে Order Data সংরক্ষণ করে?

হ্যাঁ

না

Submit Answers

পরবর্তী Documentation Topic-এর নাম বলো। আগের মতোই শুধু সেই Topic নিয়ে বিস্তারিত ব্যাখ্যা, File Name এবং Practical Code দেব।

---
# Django Channels – Sessions (Basic Usage & Session Persistence)

এবার আমরা Django Channels Documentation-এর পরবর্তী Topic Sessions শিখব।

আগের Topic ছিল Channel Layers। এবার শিখব কীভাবে WebSocket Connection-এর সঙ্গে Django Session ব্যবহার করতে হয়।

আমরা আগের E-commerce Dashboard Project দিয়েই Practical Example দেখব।

এই Topic-এ দুটি গুরুত্বপূর্ণ Section রয়েছে:

1. Sessions – Basic Usage
    
2. Session Persistence
    

প্রথমে Sessions কী এবং কেন প্রয়োজন, সেটা বুঝি।

## ১. Django Session কী?

Session হলো এমন একটি ব্যবস্থা, যার মাধ্যমে Server একজন User-এর কিছু তথ্য একাধিক Request-এর মধ্যে সংরক্ষণ করে রাখতে পারে।

ধরো, তোমার E-commerce Website-এ একজন Admin Login করল।

Django Session-এর মাধ্যমে Server জানতে পারবে:

- User Login করেছে কিনা।
    
- কোন User Login করেছে।
    
- User-এর Session এখনও Valid আছে কিনা।
    

উদাহরণ:

```
request.session["user_id"] = 10
```

এখানে Session-এর মধ্যে User ID সংরক্ষণ করা হচ্ছে।

পরবর্তীতে:

```
user_id = request.session.get("user_id")
```

এর মাধ্যমে সেই তথ্য পাওয়া যাবে।

কিন্তু WebSocket-এর ক্ষেত্রে একটি বিষয় মনে রাখতে হবে: WebSocket Connection সাধারণ HTTP Request-এর মতো বারবার নতুন Request তৈরি করে না। তাই Consumer-এর মধ্যে Session ব্যবহারের জন্য Channels-এর Session Middleware প্রয়োজন।

## ২. Sessions Basic Usage

এখন Django Channels-এ Session ব্যবহার করার জন্য Middleware Configure করব।

### Step 1: ASGI Configuration

File: `ecommerce/asgi.py`

আগে আমরা WebSocket Routing Configure করেছিলাম। এবার তার সঙ্গে `SessionMiddlewareStack` যুক্ত করব।

```
import os

from django.core.asgi import get_asgi_application
from channels.routing import ProtocolTypeRouter, URLRouter
from channels.sessions import SessionMiddlewareStack
from channels.security.websocket import AllowedHostsOriginValidator

from orders.routing import websocket_urlpatterns

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "ecommerce.settings")

django_asgi_app = get_asgi_application()

application = ProtocolTypeRouter({
    "http": django_asgi_app,

    "websocket": AllowedHostsOriginValidator(
        SessionMiddlewareStack(
            URLRouter(websocket_urlpatterns)
        )
    ),
})
```

### Code Explanation

১. SessionMiddlewareStack

```
SessionMiddlewareStack(
    URLRouter(websocket_urlpatterns)
)
```

এটি দুটি Middleware একসঙ্গে ব্যবহার করে:

- CookieMiddleware
    
- SessionMiddleware
    

এগুলোর মাধ্যমে WebSocket Connection-এর Cookie থেকে Session Information পাওয়া যায়।

২. AllowedHostsOriginValidator

এটি WebSocket Connection-এর Origin যাচাই করতে সাহায্য করে।

৩. URLRouter

এটি নির্দিষ্ট WebSocket URL অনুযায়ী Consumer নির্বাচন করে।

Official Documentation অনুযায়ী SessionMiddlewareStack-কে ASGI Application-এর উপযুক্ত জায়গায় Wrap করতে হয়।

Channels 4.3.2 documentation

### Step 2: Consumer-এর মধ্যে Session Access করব

File: `orders/consumers.py`

```
from channels.generic.websocket import AsyncJsonWebsocketConsumer


class OrderConsumer(AsyncJsonWebsocketConsumer):

    async def connect(self):

        session = self.scope["session"]

        user_id = session.get("user_id")

        print("User ID:", user_id)

        await self.accept()
```

এখানে সবচেয়ে গুরুত্বপূর্ণ:

```
self.scope["session"]
```

এটি Consumer-এর Session Object Access করে।

এবার:

```
session.get("user_id")
```

এর মাধ্যমে Session থেকে User ID পাওয়া যাচ্ছে।

### Step 3: HTTP View থেকে Session তৈরি করব

File: `accounts/views.py`

```
from django.http import JsonResponse


def create_session(request):

    request.session["user_id"] = 10

    request.session["role"] = "admin"

    return JsonResponse({
        "message": "Session Created"
    })
```

এখানে HTTP Request-এর মাধ্যমে Session তৈরি করা হচ্ছে।

এখন Browser-এর Session Cookie WebSocket Handshake-এর সঙ্গে পাঠানো হলে Channels সেই Session Access করতে পারবে।

গুরুত্বপূর্ণ: বাস্তবে `user_id` বা `role` নিজের ইচ্ছামতো Session-এ বসিয়ে Permission দেওয়া উচিত নয়। Authentication এবং Authorization Server-side-এ যাচাই করতে হবে।

## ৩. Session Persistence কী?

এটি Sessions Topic-এর সবচেয়ে গুরুত্বপূর্ণ অংশ।

Persistence অর্থ হলো কোনো Data পরিবর্তন করার পর সেটি স্থায়ীভাবে Session Store-এ Save করা।

ধরো:

```
session = self.scope["session"]

session["last_action"] = "viewed_orders"
```

এখানে Session-এর Data পরিবর্তন হয়েছে।

কিন্তু একটি সমস্যা আছে।

WebSocket Consumer-এর মধ্যে Session পরিবর্তন করলেই সেটি Automatically Save হয় না।

তাই Session Persistence-এর জন্য আমাদের Manual Save করতে হবে।

Channels 4.3.2 documentation

### Step 1: Session Save করব

File: `orders/consumers.py`

```
from channels.generic.websocket import AsyncJsonWebsocketConsumer


class OrderConsumer(AsyncJsonWebsocketConsumer):

    async def connect(self):

        session = self.scope["session"]

        session["dashboard"] = "admin"

        await session.asave()

        await self.accept()
```

এখানে:

```
session["dashboard"] = "admin"
```

Session Data পরিবর্তন করছে।

আর:

```
await session.asave()
```

পরিবর্তিত Session Data Session Store-এ Save করছে।

Channels-এর বর্তমান Documentation-এ Async Consumer-এর জন্য `asave()` ব্যবহার দেখানো হয়েছে।

Channels 4.3.2 documentation

### Step 2: Session Data Retrieve করব

```
async def receive_json(self, content, **kwargs):

    session = self.scope["session"]

    dashboard = session.get("dashboard")

    await self.send_json({
        "dashboard": dashboard
    })
```

Expected Output:

```
{
    "dashboard": "admin"
}
```

এভাবে Consumer-এর মধ্যে Session Data Read এবং Write করা যায়।

## ৪. HTTP Session vs WebSocket Session

এই পার্থক্যটি ভালোভাবে বুঝতে হবে।

|বিষয়|HTTP|WebSocket|
|---|---|---|
|Session Access|`request.session`|`self.scope["session"]`|
|Session Update|Supported|Supported|
|Automatic Save|HTTP Response-এর সময়|Automatically হয় না|
|Manual Save|সাধারণত প্রয়োজন নেই|প্রয়োজন|
|Save Method|Middleware পরিচালনা করে|`session.asave()`|

Channels 4.3.2 documentation

## ৫. আমাদের E-commerce Project-এ Practical Use Case

ধরো, Admin Dashboard-এ একজন Admin WebSocket Connection তৈরি করল।

আমরা তার Session থেকে User Information নিয়ে Dashboard-এর জন্য ব্যবহার করব।

REAL-TIME SESSION FLOW

Admin Login

Django Authentication

Session Created

Browser receives Session Cookie

WebSocket Connection

Cookie sent during handshake

SessionMiddlewareStack

Session available in scope

Consumer

self.scope["session"]

### একটি গুরুত্বপূর্ণ Security বিষয়

Session পাওয়া গেলেই User-কে Admin ধরে নেওয়া যাবে না।

WebSocket Connection-এর সময় অবশ্যই:

- User authenticated কিনা যাচাই করতে হবে।
    
- User-এর Permission যাচাই করতে হবে।
    
- প্রয়োজন অনুযায়ী Session-এর Validity পুনরায় যাচাই করতে হবে।
    

আর WebSocket-এর মাধ্যমে Session পরিবর্তন করলে Save করতে হবে।

## ৬. গুরুত্বপূর্ণ Methods

|Code|কাজ|
|---|---|
|`request.session`|HTTP Session Access|
|`self.scope["session"]`|Consumer Session Access|
|`session.get()`|Session Data Read|
|`session[key] = value`|Session Data Update|
|`session.save()`|Synchronous Save|
|`session.asave()`|Asynchronous Save|

## ৭. Basic Usage ও Session Persistence-এর পার্থক্য

- Basic Usage: WebSocket Consumer-এর মধ্যে Session কীভাবে Access করতে হয়।
    
- Session Persistence: Consumer-এর পরিবর্তিত Session Data কীভাবে Session Store-এ Save করতে হয়।
    

এই দুটি বিষয়ই Django Channels-এর Sessions Documentation-এর মূল অংশ।

Channels 4.3.2 documentation

## ৮. Quick Revision

1. Django Channels-এ Session Access করতে `self.scope["session"]` ব্যবহার করতে হয়।
    
2. SessionMiddlewareStack Cookie এবং Session Middleware একসঙ্গে Wrap করে।
    
3. HTTP Response-এর ক্ষেত্রে Session Persistence Middleware পরিচালনা করে।
    
4. WebSocket Consumer-এ Session Automatically Save হয় না।
    
5. Async Consumer-এ `await session.asave()` ব্যবহার করা যায়।
    

## ৯. Practice Questions

Sessions Quiz

0/4 answered

1. Django Channels Consumer-এ Session Access করার সঠিক উপায় কোনটি?

request.session

self.scope['session']

self.session

2. SessionMiddlewareStack কী কী Middleware একসঙ্গে ব্যবহার করে?

Authentication ও Routing

Cookie ও Session

Redis ও Database

3. WebSocket Consumer-এ Session পরিবর্তন করলে কী করতে হবে?

কিছুই করতে হবে না

group_send() করতে হবে

Manually Save করতে হবে

4. Async Consumer-এ Session Save করার Method কোনটি?

await session.asave()

await session.group_add()

session.accept()

Submit Answers

Official Documentation: [Django Channels – Sessions](https://channels.readthedocs.io/en/stable/topics/sessions.html?utm_source=chatgpt.com)।

পরবর্তী Documentation Topic: Authentication

পরের Topic-এ আমরা শিখব Django Channels WebSocket-এর মধ্যে Authentication কীভাবে কাজ করে, `AuthMiddlewareStack`, `scope["user"]`, Login এবং Logout কীভাবে Handle করতে হয়।

---
# Django Channels – Authentication

এবার আমরা Django Channels Documentation-এর পরবর্তী Topic Authentication শিখব।

আগের Topics ছিল:

1. Introduction
    
2. Installation
    
3. Tutorial
    
4. Consumers
    
5. Routing
    
6. Database Access
    
7. Channel Layers
    
8. Sessions
    

এখন শিখব কীভাবে Django Channels-এর WebSocket Connection-এ User Authentication কাজ করে।

আমরা আগের E-commerce Dashboard Project দিয়েই সব Practical Example করব।

এই Topic-এর প্রধান তিনটি Section:

1. Django Authentication
    
2. Custom Authentication
    
3. How to Log a User In/Out
    

## ১. Authentication কী?

Authentication হলো কোনো User আসলেই কে, সেটি যাচাই করার প্রক্রিয়া।

ধরো, তোমার E-commerce Website-এ তিন ধরনের User রয়েছে:

|User|Permission|
|---|---|
|Customer|নিজের Order দেখতে পারবে|
|Staff|Order Management করতে পারবে|
|Admin|সম্পূর্ণ Dashboard Access করতে পারবে|

এখন একজন Customer যদি Admin Dashboard-এর WebSocket URL-এ Connect করার চেষ্টা করে, তাহলে তাকে Admin-এর Notification পাঠানো যাবে না।

এখানেই Django Channels Authentication প্রয়োজন।

### HTTP Authentication vs WebSocket Authentication

HTTP Request-এর ক্ষেত্রে আমরা সাধারণত লিখি:

```
request.user
```

কিন্তু WebSocket Consumer-এর ক্ষেত্রে লিখব:

```
self.scope["user"]
```

এটি খুব গুরুত্বপূর্ণ।

Django Channels Authentication Middleware ব্যবহার করে HTTP Session থেকে User Information বের করে WebSocket Consumer-এর Scope-এ যুক্ত করে।

GitHub

## ২. Django Authentication কীভাবে কাজ করে?

Django Channels Standard Django Authentication System Support করে।

এর জন্য আমাদের ব্যবহার করতে হবে:

```
AuthMiddlewareStack
```

### AuthMiddlewareStack কী?

এটি একটি Combined Middleware Stack।

এর মধ্যে তিনটি Middleware রয়েছে:

1. CookieMiddleware
    
2. SessionMiddleware
    
3. AuthMiddleware
    

AuthMiddlewareStack Structure

CookieMiddleware

Browser Cookie Read করে

SessionMiddleware

Session Information Load করে

AuthMiddleware

Authenticated User Identify করে

self.scope["user"]

Consumer-এর মধ্যে User পাওয়া যায়

এখন Practical Configuration করি।

## ৩. AuthMiddlewareStack Configure করব

File: `ecommerce/asgi.py`

আগের Sessions Topic-এ আমরা `SessionMiddlewareStack` ব্যবহার করেছিলাম।

এখন সেটির পরিবর্তে `AuthMiddlewareStack` ব্যবহার করব।

```
import os

from django.core.asgi import get_asgi_application

os.environ.setdefault(
    "DJANGO_SETTINGS_MODULE",
    "ecommerce.settings"
)

django_asgi_app = get_asgi_application()

from channels.routing import (
    ProtocolTypeRouter,
    URLRouter
)

from channels.auth import AuthMiddlewareStack

from channels.security.websocket import (
    AllowedHostsOriginValidator
)

from orders.routing import websocket_urlpatterns


application = ProtocolTypeRouter({

    "http": django_asgi_app,

    "websocket": AllowedHostsOriginValidator(

        AuthMiddlewareStack(

            URLRouter(websocket_urlpatterns)

        )

    ),

})
```

### Code Explanation

Step 1: AuthMiddlewareStack Import

```
from channels.auth import AuthMiddlewareStack
```

এটি Django Authentication System-কে WebSocket-এর সঙ্গে যুক্ত করে।

Step 2: URLRouter

```
URLRouter(websocket_urlpatterns)
```

এটি WebSocket URL অনুযায়ী Consumer নির্বাচন করে।

Step 3: Middleware Wrap

```
AuthMiddlewareStack(
    URLRouter(websocket_urlpatterns)
)
```

এখানে URLRouter-এর মাধ্যমে আসা WebSocket Connection-এর জন্য Authentication Information প্রস্তুত করা হয়।

Step 4: Origin Validation

```
AllowedHostsOriginValidator(...)
```

এটি WebSocket Origin যাচাই করে।

এই Configuration-এ HTTP এবং WebSocket আলাদাভাবে Handle হচ্ছে।

Channels 4.3.2 documentation+1

## ৪. Consumer-এর মধ্যে Authenticated User Access করব

এখন Consumer-এর মধ্যে User Information Access করব।

File: `orders/consumers.py`

```
from channels.generic.websocket import (
    AsyncJsonWebsocketConsumer
)


class OrderConsumer(AsyncJsonWebsocketConsumer):

    async def connect(self):

        user = self.scope["user"]

        if user.is_authenticated:

            print("User:", user.username)

            await self.accept()

        else:

            await self.close()
```

### Code Explanation

১. User Access

```
user = self.scope["user"]
```

এখানে বর্তমান WebSocket Connection-এর User পাওয়া যাচ্ছে।

২. Authentication Check

```
if user.is_authenticated:
```

এটি পরীক্ষা করে User Login করা আছে কিনা।

৩. Connection Accept

```
await self.accept()
```

User Authenticated হলে WebSocket Connection Accept হবে।

৪. Connection Close

```
await self.close()
```

User Authenticated না হলে Connection বন্ধ হবে।

মনে রাখবে, `AnonymousUser`-এর ক্ষেত্রেও `self.scope["user"]` পাওয়া যায়। তাই শুধু User Object আছে কিনা পরীক্ষা করলে হবে না; `is_authenticated` পরীক্ষা করতে হবে।

## ৫. Admin Permission Check করব

এখন আমাদের E-commerce Dashboard-এর বাস্তব Example দেখি।

আমরা চাই:

- Admin Dashboard Access করতে পারবে।
    
- Staff Dashboard Access করতে পারবে।
    
- Customer Admin Dashboard Access করতে পারবে না।
    

File: `orders/consumers.py`

```
from channels.generic.websocket import (
    AsyncJsonWebsocketConsumer
)


class OrderConsumer(AsyncJsonWebsocketConsumer):

    async def connect(self):

        user = self.scope["user"]

        if not user.is_authenticated:

            await self.close()
            return

        if not user.is_staff:

            await self.close()
            return

        await self.accept()

        await self.send_json({
            "message": "Welcome to Admin Dashboard"
        })
```

### এখানে কী হচ্ছে?

প্রথমে Authentication Check হচ্ছে।

```
if not user.is_authenticated:
```

তারপর Staff Permission Check হচ্ছে।

```
if not user.is_staff:
```

দুটি Check Pass করলে WebSocket Connection Accept হচ্ছে।

Important: `is_staff` হলো Django-এর Staff Flag। তোমার Project-এ Admin ও Staff-এর আলাদা Permission থাকলে `user.has_perm()` বা নির্দিষ্ট Group Permission ব্যবহার করবে।

## ৬. Custom Authentication কী?

Django Channels-এর Built-in Authentication সব Project-এর জন্য যথেষ্ট নাও হতে পারে।

ধরো, তোমার Project-এ:

- JWT Authentication ব্যবহার করা হচ্ছে।
    
- Custom Token Authentication রয়েছে।
    
- অন্য কোনো Authentication System রয়েছে।
    

এক্ষেত্রে আমাদের Custom Authentication Middleware তৈরি করতে হতে পারে।

Custom Middleware-এর কাজ হলো Authentication Information যাচাই করে User Object-কে Scope-এর মধ্যে যুক্ত করা।

```
scope["user"] = user
```

এরপর Consumer থেকে আগের মতোই Access করতে পারবে:

```
self.scope["user"]
```

GitHub

### Step 1: Custom Middleware তৈরি করব

File: `accounts/middleware.py`

নিচের উদাহরণটি শুধু Middleware-এর ধারণা বোঝানোর জন্য। এটি Production Authentication System নয়।

```
from django.contrib.auth.models import AnonymousUser


class CustomAuthMiddleware:

    def __init__(self, app):

        self.app = app

    async def __call__(self, scope, receive, send):

        scope = dict(scope)

        scope["user"] = AnonymousUser()

        return await self.app(
            scope,
            receive,
            send
        )
```

এখানে:

```
scope["user"] = AnonymousUser()
```

আমরা Scope-এ একটি Anonymous User যুক্ত করছি।

বাস্তব Custom Authentication-এ Token যাচাই করে Database থেকে User বের করে দিতে হবে। এই উদাহরণে কোনো Token যাচাই করা হচ্ছে না।

### Step 2: Custom Middleware Configure করব

File: `ecommerce/asgi.py`

```
from accounts.middleware import CustomAuthMiddleware

application = ProtocolTypeRouter({

    "websocket": CustomAuthMiddleware(
        URLRouter(websocket_urlpatterns)
    ),

})
```

এটি কেবল Middleware-এর ব্যবহার বোঝানোর ছোট উদাহরণ। বাস্তব Project-এ আগের সম্পূর্ণ ASGI Configuration বজায় রেখে Middleware যুক্ত করতে হবে।

### Custom Authentication-এর গুরুত্বপূর্ণ বিষয়

Official Documentation-এ Query String থেকে User ID নিয়ে User বের করার একটি উদাহরণ রয়েছে।

কিন্তু মনে রাখবে:

```
ws://localhost:8000/ws/chat/?user_id=10
```

শুধু `user_id=10` পাঠিয়ে Authentication করা নিরাপদ নয়। কারণ অন্য কেউ নিজের ইচ্ছামতো অন্য User ID পাঠাতে পারে।

তাই User ID-এর পরিবর্তে Server-side-এ যাচাই করা Authentication Credential ব্যবহার করতে হবে।

GitHub

## ৭. How to Log a User In/Out

এখন Authentication Topic-এর তৃতীয় গুরুত্বপূর্ণ Section।

Django Channels-এ User Login এবং Logout করার জন্য দুটি Function রয়েছে।

```
from channels.auth import login, logout
```

|Function|কাজ|
|---|---|
|`login()`|User-কে Session-এ Login করায়|
|`logout()`|User-কে Session থেকে Logout করায়|

### A. Login Function

ধরো, WebSocket Connection-এর মধ্যে User Login করতে চাচ্ছে।

File: `chat/consumers.py`

```
from channels.auth import login
from channels.db import database_sync_to_async

from django.contrib.auth import authenticate

from channels.generic.websocket import (
    AsyncJsonWebsocketConsumer
)


class ChatConsumer(AsyncJsonWebsocketConsumer):

    async def receive_json(self, content, **kwargs):

        username = content.get("username")
        password = content.get("password")

        user = await database_sync_to_async(
            authenticate
        )(
            username=username,
            password=password
        )

        if user is None:

            await self.send_json({
                "error": "Invalid Credentials"
            })

            return

        await login(self.scope, user)

        await database_sync_to_async(
            self.scope["session"].save
        )()

        await self.send_json({
            "message": "Login Successful"
        })
```

### Code Explanation

Step 1: Credentials Receive

```
username = content.get("username")
password = content.get("password")
```

Frontend থেকে Username এবং Password পাওয়া হচ্ছে।

Step 2: Authenticate

```
user = await database_sync_to_async(
    authenticate
)(
    username=username,
    password=password
)
```

Django-এর `authenticate()` ব্যবহার করে User-এর Credentials যাচাই করা হচ্ছে।

Database-related synchronous কাজটি `database_sync_to_async()` দিয়ে চালানো হচ্ছে।

Step 3: Login

```
await login(self.scope, user)
```

এটি বর্তমান WebSocket Scope-এর Session-এ User Login করে।

Step 4: Session Save

```
await database_sync_to_async(
    self.scope["session"].save
)()
```

WebSocket-এর মধ্যে Login করার পর Session Automatically Save হয় না। তাই এখানে Save করা হচ্ছে।

Channels-এর Documentation-এ এই পদ্ধতিটি দেখানো হয়েছে।

GitHub

Security note

এটি শেখার Example, সরাসরি Production Login Design নয়। বাস্তব Project-এ HTTPS/WSS, Rate Limiting, Credential Protection এবং নিরাপদ Login Flow ব্যবহার করতে হবে। WebSocket-এ Password পাঠানোর বদলে সাধারণত HTTPS Login Endpoint দিয়ে Session তৈরি করে তারপর WebSocket Connect করানো ভালো।

### B. Logout Function

এখন User Logout করব।

```
from channels.auth import logout

from channels.generic.websocket import (
    AsyncJsonWebsocketConsumer
)


class ChatConsumer(AsyncJsonWebsocketConsumer):

    async def receive_json(self, content, **kwargs):

        action = content.get("action")

        if action == "logout":

            await logout(self.scope)

            await database_sync_to_async(
                self.scope["session"].save
            )()

            await self.send_json({
                "message": "Logout Successful"
            })

            await self.close()
```

এখানে:

```
await logout(self.scope)
```

বর্তমান Session থেকে User Logout করে।

এরপর Session Save করা হচ্ছে এবং WebSocket Connection Close করা হচ্ছে।

### C. Long-running WebSocket Connection

একটি গুরুত্বপূর্ণ বিষয় মনে রাখবে।

ধরো, Admin একটি WebSocket Connection তৈরি করে Dashboard-এ বসে আছে।

কিন্তু অন্য Browser Tab থেকে সে Logout করে দিল।

আগের WebSocket Connection তখনও চালু থাকতে পারে।

এজন্য Channels-এর:

```
from channels.auth import get_user
```

ব্যবহার করে প্রয়োজনে বর্তমান User-এর Authentication Status আবার যাচাই করা যায়।

```
user = await get_user(self.scope)

if not user.is_authenticated:

    await self.close()
    return
```

দীর্ঘসময় চালু থাকা Consumer-এর ক্ষেত্রে এটি গুরুত্বপূর্ণ।

GitHub

## ৮. Authentication-এর সম্পূর্ণ Flow

User Login

Django Login System

Session Created

Browser Cookie

WebSocket Connect

Cookie sent with handshake

AuthMiddlewareStack

User Authentication

Consumer

self.scope["user"]

Permission Check

Authenticated + Authorized

Accept

Access Granted

Close

Access Denied

## ৯. গুরুত্বপূর্ণ Methods Quick Revision

|Method / Attribute|কাজ|
|---|---|
|`AuthMiddlewareStack`|Authentication Middleware|
|`self.scope["user"]`|Current User Access|
|`user.is_authenticated`|Login Check|
|`user.is_staff`|Staff Check|
|`user.has_perm()`|Permission Check|
|`login()`|User Login|
|`logout()`|User Logout|
|`get_user()`|Current Session User পুনরায় যাচাই|

## ১০. Authentication Practice Questions

Authentication Quiz

0/6 answered

1. Django Channels Consumer-এ User Access করতে কোনটি ব্যবহার করবে?

request.user

self.scope['user']

self.user_id

2. AuthMiddlewareStack-এর মধ্যে কয়টি Middleware রয়েছে?

২টি

৩টি

৪টি

3. User Login করা আছে কিনা যাচাই করার সঠিক উপায় কোনটি?

user.is_authenticated

user.is_staff

user.is_active_session

4. Channels-এ User Login করার Function কোনটি?

authenticate()

login()

group_add()

5. WebSocket-এর মধ্যে Login করার পর Session কী করতে হবে?

কিছুই না

Manually Save করতে হবে

Redis Flush করতে হবে

6. শুধু URL-এর user_id দিয়ে Authentication করা কি নিরাপদ?

হ্যাঁ

না

Submit Answers

## ১১. Official Documentation

[Django Channels – Authentication](https://channels.readthedocs.io/en/stable/topics/authentication.html?utm_source=chatgpt.com)।

পরবর্তী Documentation Topic: Security

পরের Topic-এ আমরা শিখব:

- WebSocket Security
    
- Origin Validation
    
- AllowedHostsOriginValidator
    
- OriginValidator
    
- WebSocket Authentication Security
    
- Cross-Site WebSocket Hijacking (CSWSH)
    
- Secure WebSocket Connection
    

আগের মতোই E-commerce Dashboard Project দিয়ে File Name, Detailed Explanation এবং Practical Code সহ শিখব।

---
# Django Channels – Security

এবার আমরা Django Channels Documentation-এর পরবর্তী Topic Security শিখব।

আগের Topics-এ আমরা শিখেছি কীভাবে WebSocket Connection তৈরি করতে হয়, Consumer ব্যবহার করতে হয়, Redis Channel Layer Configure করতে হয় এবং User Authentication করতে হয়।

এখন শিখব কীভাবে আমাদের WebSocket Application নিরাপদ রাখতে হয়।

আমরা আগের E-commerce Dashboard Project দিয়েই Practical Example করব।

এই Topic-এ মূলত শিখব:

1. WebSocket Security
    
2. Cross-Site WebSocket Hijacking (CSWSH)
    
3. Origin Validation
    
4. OriginValidator
    
5. AllowedHostsOriginValidator
    
6. Authentication ও Authorization Security
    
7. Secure WebSocket Connection
    

## ১. WebSocket Security কী?

WebSocket Security হলো WebSocket Connection এবং এর মাধ্যমে আদান-প্রদান করা Data-কে অননুমোদিত Access থেকে সুরক্ষিত রাখার ব্যবস্থা।

ধরো, তোমার E-commerce Website-এ Admin Dashboard রয়েছে।

Admin যখন Login করে, তখন সে WebSocket Connection তৈরি করে।

```
const socket = new WebSocket(
    "ws://127.0.0.1:8000/ws/orders/"
);
```

এখন Admin-এর Browser থেকে Server-এ Session Cookie পাঠানো হতে পারে।

সমস্যা হলো, অন্য কোনো Website থেকেও তোমার Domain-এর WebSocket Connection তৈরি করার চেষ্টা করা সম্ভব।

যদি সেই Connection-এর সঙ্গে Admin-এর Browser Cookie পাঠানো হয়, তাহলে নিরাপত্তার ঝুঁকি তৈরি হতে পারে।

এজন্য Django Channels-এ Origin Validation অত্যন্ত গুরুত্বপূর্ণ।

Official Documentation: [Django Channels – Security](https://channels.readthedocs.io/en/stable/topics/security.html?utm_source=chatgpt.com)।

Channels 4.3.2 documentation

## ২. Cross-Site WebSocket Hijacking (CSWSH) কী?

CSWSH-এর পূর্ণরূপ হলো Cross-Site WebSocket Hijacking।

সহজ ভাষায়, অন্য কোনো Website থেকে কোনো User-এর Browser ব্যবহার করে তার নিজের Website-এর WebSocket Connection অননুমোদিতভাবে তৈরি করার ঝুঁকিকে CSWSH বলা হয়।

### একটি Practical Scenario

ধরো:

- তোমার Website: `shop.example.com`
    
- Admin Login করেছে।
    
- Admin-এর Browser-এ Session Cookie রয়েছে।
    
- Admin অন্য একটি Website Visit করল।
    

সেই Website থেকে তোমার WebSocket Endpoint-এ Connection তৈরির চেষ্টা হতে পারে।

যদি Server Origin যাচাই না করে এবং Browser Session Cookie পাঠিয়ে দেয়, তাহলে অননুমোদিত Website Admin-এর WebSocket Connection ব্যবহার করার সুযোগ পেতে পারে।

CSWSH-এর ধারণাগত Flow

Admin Login

Browser-এ Session Cookie রয়েছে

Untrusted Website

অননুমোদিত WebSocket Connection চেষ্টা

Server Origin Validation না করলে

Session-ভিত্তিক Access-এর ঝুঁকি

Sensitive Data Exposure-এর ঝুঁকি

এই ধরনের ঝুঁকি কমানোর জন্য Django Channels-এর `OriginValidator` এবং `AllowedHostsOriginValidator` ব্যবহার করা হয়।

Channels 4.3.2 documentation

## ৩. Origin কী?

Origin হলো কোনো Web Page-এর পরিচয়, যা সাধারণত তিনটি বিষয় দিয়ে নির্ধারিত হয়:

- Scheme
    
- Domain
    
- Port
    

উদাহরণ:

```
https://example.com
```

এখানে:

|বিষয়|Value|
|---|---|
|Scheme|https|
|Domain|example.com|
|Port|Default HTTPS port|

আরেকটি উদাহরণ:

```
http://localhost:8000
```

এখানে Port হলো `8000`।

WebSocket Handshake-এর সময় Browser সাধারণত `Origin` Header পাঠায়।

উদাহরণ:

```
Origin: https://shop.example.com
```

Server এই Origin যাচাই করে বুঝতে পারে Connection কোন Website থেকে এসেছে।

মনে রাখবে: Origin Validation এবং Authentication এক জিনিস নয়।

- Origin Validation যাচাই করে কোন Origin থেকে Connection এসেছে।
    
- Authentication যাচাই করে User কে।
    
- Authorization যাচাই করে User কী করতে পারবে।
    

তিনটিই প্রয়োজন।

## ৪. OriginValidator কী?

Django Channels-এর `OriginValidator` হলো একটি Security Middleware।

এটি WebSocket Connection-এর Origin যাচাই করে।

তুমি চাইলে নির্দিষ্ট Website-কে Allow করতে পারবে।

File: `ecommerce/asgi.py`

```
from channels.security.websocket import OriginValidator
from channels.auth import AuthMiddlewareStack
from channels.routing import ProtocolTypeRouter, URLRouter

from django.core.asgi import get_asgi_application

from orders.routing import websocket_urlpatterns

application = ProtocolTypeRouter({

    "http": get_asgi_application(),

    "websocket": OriginValidator(

        AuthMiddlewareStack(

            URLRouter(websocket_urlpatterns)

        ),

        [
            "https://shop.example.com",
            "https://admin.example.com",
        ]

    ),

})
```

### Code Explanation

Step 1: Import

```
from channels.security.websocket import OriginValidator
```

OriginValidator Import করা হয়েছে।

Step 2: Allowed Origins

```
[
    "https://shop.example.com",
    "https://admin.example.com",
]
```

এখানে আমরা দুটি Origin Allow করেছি।

অন্য কোনো Origin থেকে WebSocket Connection এলে সেটি Reject হবে।

Step 3: Middleware Wrap

```
OriginValidator(
    AuthMiddlewareStack(
        URLRouter(websocket_urlpatterns)
    ),
    [...]
)
```

এখানে প্রথমে Origin যাচাই হবে। এরপর Authentication Middleware এবং URL Routing কাজ করবে।

### OriginValidator-এর গুরুত্বপূর্ণ বিষয়

এখানে তুমি Full Origin অথবা Domain Pattern ব্যবহার করতে পারবে।

উদাহরণ:

```
[
    "https://example.com",
    "https://*.example.com",
]
```

তবে একটি গুরুত্বপূর্ণ বিষয়: Channels-এর Domain Pattern সাধারণত `.example.com` দিয়ে প্রকাশ করা হয়; `*.example.com`-কে সরাসরি সঠিক Wildcard Pattern ধরে নেওয়া যাবে না।

উদাহরণ:

```
[
    ".example.com",
]
```

এটি Subdomain Matching-এর জন্য ব্যবহার করা যায়।

Production-এ যতটুকু প্রয়োজন, ততটুকুই Allow করবে।

Channels 4.3.2 documentation

## ৫. AllowedHostsOriginValidator কী?

এটি Django Channels-এর আরেকটি Security Middleware।

এটি Django-এর `ALLOWED_HOSTS` Setting ব্যবহার করে WebSocket Origin যাচাই করে।

ধরো, তোমার Django Settings-এ রয়েছে:

File: `ecommerce/settings.py`

```
ALLOWED_HOSTS = [
    "shop.example.com",
    "admin.example.com",
]
```

এখন এই Domain-গুলোকে WebSocket Origin Validation-এর জন্য ব্যবহার করতে পারবে।

File: `ecommerce/asgi.py`

```
from channels.security.websocket import (
    AllowedHostsOriginValidator
)

from channels.auth import AuthMiddlewareStack

from channels.routing import (
    ProtocolTypeRouter,
    URLRouter
)

from django.core.asgi import get_asgi_application

from orders.routing import websocket_urlpatterns


django_asgi_app = get_asgi_application()


application = ProtocolTypeRouter({

    "http": django_asgi_app,

    "websocket": AllowedHostsOriginValidator(

        AuthMiddlewareStack(

            URLRouter(websocket_urlpatterns)

        )

    ),

})
```

### এখানে কী হচ্ছে?

```
AllowedHostsOriginValidator(...)
```

এটি Django-এর `ALLOWED_HOSTS` Setting অনুসারে WebSocket Origin যাচাই করে।

এর সুবিধা হলো আলাদাভাবে Origin List লিখতে হচ্ছে না।

### OriginValidator vs AllowedHostsOriginValidator

|বিষয়|OriginValidator|AllowedHostsOriginValidator|
|---|---|---|
|Origin List|নিজে দিতে হয়|ALLOWED_HOSTS ব্যবহার করে|
|Custom Origin|হ্যাঁ|ALLOWED_HOSTS অনুযায়ী|
|Domain Validation|হ্যাঁ|হ্যাঁ|
|Production|ব্যবহারযোগ্য|ব্যবহারযোগ্য|
|Configuration|Explicit|তুলনামূলক সহজ|

আরেকটি গুরুত্বপূর্ণ বিষয়: `AllowedHostsOriginValidator` DEBUG Mode-এ Local Connection স্বয়ংক্রিয়ভাবে Allow করে। Production-এ `DEBUG = False` রাখতে হবে।

Channels 4.3.2 documentation

## ৬. Authentication Security

আগের Topic-এ আমরা শিখেছি:

```
self.scope["user"]
```

এর মাধ্যমে Current User Access করা যায়।

কিন্তু শুধু Authentication Check করলেই Security সম্পূর্ণ হয় না।

আমাদের Authorization-ও Check করতে হবে।

ধরো, Customer Login করেছে।

সে Authenticated, কিন্তু Admin Dashboard Access করার Permission তার নেই।

তাই Consumer-এর মধ্যে Permission Check করতে হবে।

File: `orders/consumers.py`

```
from channels.generic.websocket import (
    AsyncJsonWebsocketConsumer
)


class OrderConsumer(AsyncJsonWebsocketConsumer):

    async def connect(self):

        user = self.scope["user"]

        # Authentication Check
        if not user.is_authenticated:

            await self.close()
            return

        # Authorization Check
        if not user.is_staff:

            await self.close()
            return

        # Connection Accept
        await self.accept()

        await self.send_json({

            "message": "Welcome Admin"

        })
```

### এখানে Security কীভাবে কাজ করছে?

1. প্রথমে User Login করেছে কিনা Check হচ্ছে।
    
2. তারপর Staff Permission Check হচ্ছে।
    
3. Permission থাকলে Connection Accept হচ্ছে।
    
4. Permission না থাকলে Connection Close হচ্ছে।
    

মনে রাখবে: Authentication এবং Authorization আলাদা বিষয়।

## ৭. Group Security

আগের Channel Layers Topic-এ আমরা শিখেছিলাম:

```
self.group_name = "admin_orders"
```

এবং:

```
await self.channel_layer.group_add(
    self.group_name,
    self.channel_name
)
```

কিন্তু বাস্তবে শুধু Group Name জানলেই কাউকে Group-এ যুক্ত করা যাবে না।

প্রথমে Permission Check করতে হবে।

File: `orders/consumers.py`

```
from channels.generic.websocket import (
    AsyncJsonWebsocketConsumer
)


class OrderConsumer(AsyncJsonWebsocketConsumer):

    async def connect(self):

        user = self.scope["user"]

        if not user.is_authenticated:

            await self.close()
            return

        if not user.is_staff:

            await self.close()
            return

        self.group_name = "admin_orders"

        await self.channel_layer.group_add(
            self.group_name,
            self.channel_name
        )

        await self.accept()

    async def disconnect(self, close_code):

        if hasattr(self, "group_name"):

            await self.channel_layer.group_discard(
                self.group_name,
                self.channel_name
            )
```

এখানে শুধু Authenticated Staff-দের Admin Group-এ যুক্ত করা হচ্ছে।

আরও গুরুত্বপূর্ণ বিষয়: কোনো Group-এ যুক্ত হওয়ার পরও প্রতিটি Sensitive Action-এর Permission যাচাই করতে হবে। শুধু Group Membership-কে সব ধরনের Authorization-এর বিকল্প হিসেবে ব্যবহার করবে না।

## ৮. WebSocket Message Validation

আরেকটি গুরুত্বপূর্ণ Security বিষয় হলো Frontend থেকে আসা Data কখনো অন্ধভাবে বিশ্বাস করা যাবে না।

ধরো, Customer Frontend থেকে একটি Order ID পাঠাল।

```
socket.send(JSON.stringify({
    "action": "cancel_order",
    "order_id": 25
}));
```

এখন Server-কে Check করতে হবে:

- Order সত্যিই আছে কিনা।
    
- Order-টি ওই Customer-এর কিনা।
    
- Customer Order Cancel করার Permission রাখে কিনা।
    
- Order ইতোমধ্যে Processed হয়েছে কিনা।
    

File: `orders/consumers.py`

```
from channels.generic.websocket import AsyncJsonWebsocketConsumer


class OrderConsumer(AsyncJsonWebsocketConsumer):

    async def receive_json(self, content, **kwargs):

        user = self.scope["user"]

        if not user.is_authenticated:
            await self.close()
            return

        action = content.get("action")

        if action == "cancel_order":

            order_id = content.get("order_id")

            if not isinstance(order_id, int):
                await self.send_json({
                    "error": "Invalid Order ID"
                })
                return

            await self.send_json({
                "message": "Order request received"
            })
```

এটি শুধু Input Validation-এর প্রাথমিক উদাহরণ। বাস্তবে Database থেকে Order বের করে Ownership এবং Permission যাচাই করার পরেই Cancel করার কাজ করবে।

## ৯. HTTPS vs WSS

Production-এ WebSocket Connection-এর জন্য `wss://` ব্যবহার করবে।

|Protocol|অর্থ|
|---|---|
|`ws://`|সাধারণ WebSocket|
|`wss://`|Secure WebSocket|

Development Example:

```
const socket = new WebSocket(
    "ws://127.0.0.1:8000/ws/orders/"
);
```

Production Example:

```
const socket = new WebSocket(
    "wss://shop.example.com/ws/orders/"
);
```

`wss://` Connection TLS Encryption ব্যবহার করে।

এর মাধ্যমে Browser এবং Server-এর মধ্যে Data নিরাপদভাবে আদান-প্রদান করা যায়।

## ১০. আরও কিছু গুরুত্বপূর্ণ Security Best Practices

|Security|কেন প্রয়োজন|
|---|---|
|Origin Validation|অননুমোদিত Origin Block|
|Authentication|User পরিচয় যাচাই|
|Authorization|Permission যাচাই|
|WSS|Encrypted Communication|
|Input Validation|Invalid Data Block|
|Rate Limiting|অতিরিক্ত Request নিয়ন্ত্রণ|
|Session Validation|User Session যাচাই|
|Access Control|Sensitive Data Protection|
|Error Handling|Sensitive Error Information প্রকাশ না করা|

বিশেষ করে মনে রাখবে:

- WebSocket Message-এর Size Limit রাখবে।
    
- Sensitive Information Log করবে না।
    
- Password বা Secret Token Frontend-এ প্রকাশ করবে না।
    
- User Logout করলে প্রয়োজন অনুযায়ী WebSocket Connection বন্ধ করবে।
    
- প্রতিটি Sensitive Operation-এ Permission যাচাই করবে।
    

## ১১. আমাদের E-commerce Project-এর Final Security Configuration

এখন সবকিছু একসঙ্গে Configure করি।

File: `ecommerce/settings.py`

```
DEBUG = False

ALLOWED_HOSTS = [
    "shop.example.com",
    "admin.example.com",
]
```

File: `ecommerce/asgi.py`

```
import os

from django.core.asgi import get_asgi_application

os.environ.setdefault(
    "DJANGO_SETTINGS_MODULE",
    "ecommerce.settings"
)

django_asgi_app = get_asgi_application()

from channels.auth import AuthMiddlewareStack

from channels.routing import (
    ProtocolTypeRouter,
    URLRouter
)

from channels.security.websocket import (
    AllowedHostsOriginValidator
)

from orders.routing import websocket_urlpatterns


application = ProtocolTypeRouter({

    "http": django_asgi_app,

    "websocket": AllowedHostsOriginValidator(

        AuthMiddlewareStack(

            URLRouter(websocket_urlpatterns)

        )

    ),

})
```

এখানে আমরা তিনটি গুরুত্বপূর্ণ Security Layer ব্যবহার করছি:

1. `AllowedHostsOriginValidator` → Origin Validation।
    
2. `AuthMiddlewareStack` → Authentication।
    
3. Consumer-এর Permission Check → Authorization।
    

এগুলো একসঙ্গে ব্যবহার করলে WebSocket Security অনেক শক্তিশালী হয়।

Channels 4.3.2 documentation+1

## ১২. Security Topic Quick Revision

- CSWSH: Cross-Site WebSocket Hijacking।
    
- Origin: WebSocket Connection কোন Website থেকে এসেছে।
    
- OriginValidator: নির্দিষ্ট Origin Allow করে।
    
- AllowedHostsOriginValidator: Django ALLOWED_HOSTS ব্যবহার করে।
    
- Authentication: User কে যাচাই করে।
    
- Authorization: User কী করতে পারবে যাচাই করে।
    
- WSS: Secure WebSocket Protocol।
    
- Input Validation: Client-এর Data যাচাই করে।
    

## ১৩. Practice Questions

Django Channels Security Quiz

0/6 answered

1. CSWSH-এর পূর্ণরূপ কী?

Cross-Site WebSocket Hijacking

Cross-Server WebSocket Hosting

Client-Side WebSocket Handler

2. নির্দিষ্ট Origin Allow করতে কোন Middleware ব্যবহার করবে?

SessionMiddlewareStack

OriginValidator

AuthMiddlewareStack

3. AllowedHostsOriginValidator কোন Setting ব্যবহার করে?

INSTALLED_APPS

DATABASES

ALLOWED_HOSTS

4. Authentication এবং Authorization-এর পার্থক্য কী?

দুটির কাজ একই

User কে এবং কী করতে পারবে যাচাই করে

শুধু Database যাচাই করে

5. Production WebSocket-এর জন্য কোন Protocol ব্যবহার করবে?

ws://

http://

wss://

6. Authenticated User কি Automatically Admin Permission পায়?

হ্যাঁ

না

Submit Answers

## ১৪. Official Documentation

[Django Channels – Security Documentation](https://channels.readthedocs.io/en/stable/topics/security.html?utm_source=chatgpt.com)।

পরবর্তী Documentation Topic: Testing

পরবর্তী Topic-এ আমরা শিখব:

1. Django Channels Testing কী?
    
2. `WebsocketCommunicator`
    
3. `ApplicationCommunicator`
    
4. WebSocket Connection Test
    
5. Sending and Receiving Messages
    
6. Testing Authentication
    
7. Testing Disconnect
    
8. Practical Test Cases
    

আগের মতোই E-commerce Dashboard Project দিয়ে File Name, বিস্তারিত ব্যাখ্যা এবং Practical Code সহ শিখব।

---
# Django Channels – Testing

এবার আমরা Django Channels Documentation-এর পরবর্তী Topic Testing শিখব।

আগের Topics-এ আমরা শিখেছি:

1. Consumers
    
2. Routing
    
3. Database Access
    
4. Channel Layers
    
5. Sessions
    
6. Authentication
    
7. Security
    

এখন শিখব কীভাবে Django Channels-এর WebSocket Application Test করতে হয়।

আমরা আগের E-commerce Dashboard Project দিয়েই Practical Example করব।

এই Topic-এ মূলত শিখব:

1. Django Channels Testing কী?
    
2. `WebsocketCommunicator`
    
3. `ApplicationCommunicator`
    
4. WebSocket Connection Test
    
5. Sending and Receiving Messages
    
6. Testing Authentication
    
7. Testing Disconnect
    
8. Practical Test Cases
    

## ১. Django Channels Testing কী?

Testing হলো আমাদের Application-এর বিভিন্ন অংশ সঠিকভাবে কাজ করছে কিনা যাচাই করার প্রক্রিয়া।

ধরো, তোমার E-commerce Dashboard-এ একজন Customer নতুন Order তৈরি করল।

তুমি চাও:

- WebSocket Connection সঠিকভাবে তৈরি হবে।
    
- Admin Notification Receive করবে।
    
- সঠিক JSON Response পাঠানো হবে।
    
- Unauthorized User Connection করতে পারবে না।
    
- Connection বন্ধ হলে Consumer সঠিকভাবে Disconnect হবে।
    

এগুলো হাতে হাতে Browser দিয়ে পরীক্ষা না করে Automated Test লিখে যাচাই করতে পারবে।

Django Channels-এর Testing Tools ব্যবহার করে WebSocket Application Test করা যায়।

## ২. Testing-এর জন্য কী Install করতে হবে?

Django Channels Project-এ সাধারণত Django-এর Testing Framework এবং Channels-এর Testing Utilities ব্যবহার করা হয়।

Terminal:

```
pip install channels
```

যদি Django Project আগে থেকেই তৈরি থাকে, তাহলে Channels Install করা থাকতে পারে।

আমাদের প্রয়োজনীয় Import:

```
from channels.testing import WebsocketCommunicator
```

এটি WebSocket Consumer Test করার জন্য ব্যবহার করা হয়।

## ৩. WebsocketCommunicator কী?

`WebsocketCommunicator` হলো Django Channels-এর একটি Testing Utility।

এর মাধ্যমে বাস্তব Browser ছাড়াই WebSocket Consumer-এর সঙ্গে যোগাযোগ করে Test করা যায়।

এটি দিয়ে আমরা:

- WebSocket Connection তৈরি করতে পারি।
    
- Message পাঠাতে পারি।
    
- Server থেকে Response Receive করতে পারি।
    
- Connection Disconnect করতে পারি।
    
- Connection Accept বা Reject হয়েছে কিনা যাচাই করতে পারি।
    

### Basic Syntax

```
from channels.testing import WebsocketCommunicator

communicator = WebsocketCommunicator(
    application,
    "/ws/orders/"
)
```

এখানে:

- `application` হলো ASGI Application।
    
- `/ws/orders/` হলো WebSocket URL।
    

## ৪. আমাদের Consumer তৈরি করব

প্রথমে একটি সহজ Consumer তৈরি করি, যেটি Message Receive করে Response পাঠাবে।

File: `orders/consumers.py`

```
from channels.generic.websocket import AsyncJsonWebsocketConsumer


class OrderConsumer(AsyncJsonWebsocketConsumer):

    async def connect(self):

        await self.accept()

    async def receive_json(self, content, **kwargs):

        message = content.get("message")

        await self.send_json({
            "message": message,
            "status": "success"
        })

    async def disconnect(self, close_code):

        print("WebSocket Disconnected")
```

এখানে তিনটি গুরুত্বপূর্ণ Method রয়েছে:

|Method|কাজ|
|---|---|
|`connect()`|WebSocket Connection তৈরি|
|`receive_json()`|JSON Message Receive|
|`disconnect()`|Connection বন্ধ হলে Execute|

## ৫. WebSocket Routing Configure করব

File: `orders/routing.py`

```
from django.urls import path

from .consumers import OrderConsumer


websocket_urlpatterns = [

    path(
        "ws/orders/",
        OrderConsumer.as_asgi()
    ),

]
```

এবার আমাদের ASGI Application Configure করতে হবে।

File: `ecommerce/asgi.py`

```
import os

from django.core.asgi import get_asgi_application

os.environ.setdefault(
    "DJANGO_SETTINGS_MODULE",
    "ecommerce.settings"
)

django_asgi_app = get_asgi_application()

from channels.routing import ProtocolTypeRouter, URLRouter

from orders.routing import websocket_urlpatterns


application = ProtocolTypeRouter({

    "http": django_asgi_app,

    "websocket": URLRouter(
        websocket_urlpatterns
    ),

})
```

এখন আমাদের WebSocket Consumer Testing-এর জন্য প্রস্তুত।

## ৬. প্রথম WebSocket Connection Test করব

File: `orders/tests.py`

```
from unittest import IsolatedAsyncioTestCase

from channels.testing import WebsocketCommunicator

from ecommerce.asgi import application


class OrderConsumerTests(IsolatedAsyncioTestCase):

    async def test_websocket_connect(self):

        communicator = WebsocketCommunicator(
            application,
            "/ws/orders/"
        )

        connected, subprotocol = await communicator.connect()

        self.assertTrue(connected)

        await communicator.disconnect()
```

### Code Explanation

Step 1: Communicator তৈরি

```
communicator = WebsocketCommunicator(
    application,
    "/ws/orders/"
)
```

আমরা WebSocket URL নির্ধারণ করেছি।

Step 2: Connection তৈরি

```
connected, subprotocol = await communicator.connect()
```

এখানে Connection তৈরি করার চেষ্টা হচ্ছে।

দুটি Value পাওয়া যায়:

- `connected`: Connection সফল হয়েছে কিনা।
    
- `subprotocol`: Negotiated WebSocket Subprotocol।
    

Step 3: Assertion

```
self.assertTrue(connected)
```

Connection সফল হলে Test Pass করবে।

Step 4: Disconnect

```
await communicator.disconnect()
```

Test শেষে Connection বন্ধ করা হচ্ছে।

## ৭. Sending and Receiving Messages Test করব

এবার পরীক্ষা করব Consumer সঠিক Message Receive এবং Response পাঠাচ্ছে কিনা।

File: `orders/tests.py`

```
from unittest import IsolatedAsyncioTestCase

from channels.testing import WebsocketCommunicator

from ecommerce.asgi import application


class OrderConsumerTests(IsolatedAsyncioTestCase):

    async def test_receive_message(self):

        communicator = WebsocketCommunicator(
            application,
            "/ws/orders/"
        )

        connected, _ = await communicator.connect()

        self.assertTrue(connected)

        await communicator.send_json_to({
            "message": "Hello Django Channels"
        })

        response = await communicator.receive_json_from()

        self.assertEqual(
            response,
            {
                "message": "Hello Django Channels",
                "status": "success"
            }
        )

        await communicator.disconnect()
```

### এখানে গুরুত্বপূর্ণ তিনটি Method

১. send_json_to()

```
await communicator.send_json_to({
    "message": "Hello Django Channels"
})
```

Consumer-এর কাছে JSON Message পাঠায়।

২. receive_json_from()

```
response = await communicator.receive_json_from()
```

Consumer থেকে JSON Response Receive করে।

৩. assertEqual()

```
self.assertEqual(response, expected_response)
```

Actual Response এবং Expected Response একই কিনা যাচাই করে।

Expected result

```
{
    "message": "Hello Django Channels",
    "status": "success"
}
```

## ৮. Testing Disconnect

এবার পরীক্ষা করব WebSocket Connection Disconnect করা যায় কিনা।

```
async def test_websocket_disconnect(self):

    communicator = WebsocketCommunicator(
        application,
        "/ws/orders/"
    )

    connected, _ = await communicator.connect()

    self.assertTrue(connected)

    await communicator.disconnect()
```

এখানে `disconnect()` Call করলে WebSocket Connection বন্ধ হবে এবং Consumer-এর `disconnect()` Method Execute হবে।

## ৯. ApplicationCommunicator কী?

`ApplicationCommunicator` হলো আরেকটি Testing Utility।

`WebsocketCommunicator` মূলত WebSocket Connection Test করার জন্য তৈরি।

অন্যদিকে `ApplicationCommunicator` দিয়ে ASGI Application-এর বিভিন্ন Protocol-Level Behaviour Test করা যায়।

যেমন:

- HTTP Application
    
- WebSocket Application
    
- ASGI Event Handling
    
- Application Input এবং Output
    

Import:

```
from channels.testing import ApplicationCommunicator
```

### WebsocketCommunicator vs ApplicationCommunicator

|বিষয়|WebsocketCommunicator|ApplicationCommunicator|
|---|---|---|
|WebSocket Test|হ্যাঁ|হ্যাঁ|
|HTTP Test|না|হ্যাঁ|
|JSON Helper|আছে|নেই|
|Low-level ASGI Event|তুলনামূলক সহজ|সরাসরি|
|ব্যবহার|WebSocket Testing|General ASGI Testing|

আমাদের E-commerce Dashboard-এর সাধারণ WebSocket Test-এর জন্য `WebsocketCommunicator` বেশি সুবিধাজনক।

## ১০. Authentication Test করব

আগের Authentication Topic-এ আমরা শিখেছিলাম:

```
user = self.scope["user"]
```

এবার পরীক্ষা করব Anonymous User-কে WebSocket Connection করতে দেওয়া হচ্ছে কিনা।

আমাদের Consumer:

File: `orders/consumers.py`

```
from channels.generic.websocket import AsyncJsonWebsocketConsumer


class AdminOrderConsumer(AsyncJsonWebsocketConsumer):

    async def connect(self):

        user = self.scope["user"]

        if not user.is_authenticated:

            await self.close()
            return

        if not user.is_staff:

            await self.close()
            return

        await self.accept()
```

ASGI Application-এ Authentication Middleware থাকতে হবে:

```
from channels.auth import AuthMiddlewareStack

from channels.security.websocket import (
    AllowedHostsOriginValidator
)

application = ProtocolTypeRouter({

    "websocket": AllowedHostsOriginValidator(

        AuthMiddlewareStack(
            URLRouter(websocket_urlpatterns)
        )

    ),

})
```

### Anonymous User Test

File: `orders/tests.py`

```
from unittest import IsolatedAsyncioTestCase

from channels.testing import WebsocketCommunicator

from ecommerce.asgi import application


class AuthenticationTests(IsolatedAsyncioTestCase):

    async def test_anonymous_user_rejected(self):

        communicator = WebsocketCommunicator(
            application,
            "/ws/orders/"
        )

        connected, _ = await communicator.connect()

        self.assertFalse(connected)
```

এখানে Anonymous User Connection তৈরি করতে পারবে না।

নোট: এই Test-এর জন্য ASGI Routing-এ `AdminOrderConsumer` যুক্ত থাকতে হবে এবং Middleware Configuration সঠিক হতে হবে। Authenticated Staff ও Customer-এর Test করতে Django Test Client থেকে Session তৈরি করে সেই Cookie WebSocket Handshake-এ পাঠানো যায়।

## ১১. Testing Group Communication

আগের Channel Layers Topic-এ আমরা `group_send()` শিখেছিলাম।

এবার পরীক্ষা করব একই Group-এর একাধিক Consumer Notification পাচ্ছে কিনা।

File: `orders/consumers.py`

```
from channels.generic.websocket import AsyncJsonWebsocketConsumer


class OrderNotificationConsumer(AsyncJsonWebsocketConsumer):

    async def connect(self):

        self.group_name = "admin_orders"

        await self.channel_layer.group_add(
            self.group_name,
            self.channel_name
        )

        await self.accept()

    async def disconnect(self, close_code):

        await self.channel_layer.group_discard(
            self.group_name,
            self.channel_name
        )

    async def order_created(self, event):

        await self.send_json({
            "order_id": event["order_id"],
            "message": "New Order Received"
        })
```

### Group Test

File: `orders/tests.py`

```
from unittest import IsolatedAsyncioTestCase

from channels.testing import WebsocketCommunicator
from channels.layers import get_channel_layer

from ecommerce.asgi import application


class GroupTests(IsolatedAsyncioTestCase):

    async def test_group_notification(self):

        communicator1 = WebsocketCommunicator(
            application,
            "/ws/orders/"
        )

        communicator2 = WebsocketCommunicator(
            application,
            "/ws/orders/"
        )

        connected1, _ = await communicator1.connect()
        connected2, _ = await communicator2.connect()

        self.assertTrue(connected1)
        self.assertTrue(connected2)

        channel_layer = get_channel_layer()

        await channel_layer.group_send(
            "admin_orders",
            {
                "type": "order.created",
                "order_id": 25
            }
        )

        response1 = await communicator1.receive_json_from()
        response2 = await communicator2.receive_json_from()

        self.assertEqual(response1["order_id"], 25)
        self.assertEqual(response2["order_id"], 25)

        await communicator1.disconnect()
        await communicator2.disconnect()
```

এখানে দুটি আলাদা WebSocket Connection একই Group-এ যুক্ত হয়েছে।

তারপর `group_send()` দিয়ে Event পাঠানো হয়েছে।

দুটি Consumer-ই Notification পেয়েছে কিনা যাচাই করা হচ্ছে।

Expected result

দুইজন Admin-ই একই Notification পাবে:

```
{
    "order_id": 25,
    "message": "New Order Received"
}
```

গুরুত্বপূর্ণ: এই Test-এর জন্য `CHANNEL_LAYERS`-এ Test Environment-এ `InMemoryChannelLayer` ব্যবহার করা যায়। এটি একটি Single-process Test; Redis এবং Multiple Worker-এর Production Behaviour যাচাই করে না।

## ১২. Test Run করব

এখন Terminal থেকে Test Execute করব।

```
python manage.py test orders
```

শুধু একটি Test Class Run করতে:

```
python manage.py test orders.tests.OrderConsumerTests
```

সব Project-এর Test Run করতে:

```
python manage.py test
```

### Expected Output

```
Found 4 test(s).

System check identified no issues.

....
----------------------------------------------------------------------
Ran 4 tests

OK
```

Output উদাহরণ। প্রকৃত Test সংখ্যা তোমার লেখা Test-এর ওপর নির্ভর করবে।

## ১৩. আমাদের Project-এর Testing Folder Structure

```
ecommerce/
│
├── ecommerce/
│   ├── settings.py
│   ├── asgi.py
│   └── urls.py
│
├── orders/
│   ├── models.py
│   ├── consumers.py
│   ├── routing.py
│   ├── views.py
│   │
│   └── tests/
│       ├── __init__.py
│       ├── test_consumers.py
│       ├── test_authentication.py
│       ├── test_groups.py
│       └── test_security.py
│
└── manage.py
```

এইভাবে আলাদা আলাদা Test File রাখলে বড় Project Maintain করা সহজ হয়।

## ১৪. গুরুত্বপূর্ণ Testing Methods

|Method|কাজ|
|---|---|
|`WebsocketCommunicator()`|WebSocket Test তৈরি|
|`connect()`|Connection তৈরি|
|`send_json_to()`|JSON Message পাঠানো|
|`receive_json_from()`|JSON Response পাওয়া|
|`send_to()`|Raw Message পাঠানো|
|`receive_from()`|Raw Message পাওয়া|
|`disconnect()`|Connection বন্ধ|
|`assertTrue()`|True যাচাই|
|`assertFalse()`|False যাচাই|
|`assertEqual()`|দুটি Value তুলনা|

## ১৫. Testing-এর সময় যে বিষয়গুলো মনে রাখবে

1. প্রতিটি WebSocket Test শেষে Disconnect করবে।
    
2. Connection সফল হয়েছে কিনা যাচাই করবে।
    
3. Expected এবং Actual Response তুলনা করবে।
    
4. Anonymous User এবং Authenticated User আলাদাভাবে Test করবে।
    
5. Group Communication Test করবে।
    
6. Invalid JSON এবং Invalid Input Test করবে।
    
7. Database ব্যবহার করলে Test Database-এর কথা মাথায় রাখবে।
    
8. Production Redis-এর Behaviour যাচাই করতে আলাদা Integration Test করবে।
    

## ১৬. Quick Revision

- `WebsocketCommunicator` → WebSocket Consumer Test।
    
- `ApplicationCommunicator` → ASGI Application Test।
    
- `connect()` → Connection তৈরি।
    
- `send_json_to()` → JSON পাঠানো।
    
- `receive_json_from()` → JSON Receive।
    
- `disconnect()` → Connection বন্ধ।
    
- `group_send()` → Group Notification Test।
    
- `assertEqual()` → Response যাচাই।
    

## ১৭. Practice Questions

Django Channels Testing Quiz

0/6 answered

1. WebSocket Consumer Test করার জন্য কোনটি ব্যবহার করবে?

WebsocketCommunicator

HttpResponse

JsonResponse

2. Consumer-এর কাছে JSON Message পাঠানোর Method কোনটি?

receive_json_from()

send_json_to()

disconnect()

3. Server থেকে JSON Response পাওয়ার Method কোনটি?

send_json_to()

connect()

receive_json_from()

4. ASGI Application-এর Low-level Testing-এর জন্য কোনটি ব্যবহার করবে?

ApplicationCommunicator

ModelCommunicator

DatabaseCommunicator

5. WebSocket Test শেষে কোন Method ব্যবহার করবে?

accept()

disconnect()

group_add()

6. Django Project-এর Test Run করার Command কোনটি?

python manage.py test

python manage.py startapp test

python manage.py migrate test

Submit Answers

## ১৮. Official Documentation

[Django Channels – Testing Documentation](https://channels.readthedocs.io/en/stable/topics/testing.html?utm_source=chatgpt.com)।

পরবর্তী Documentation Topic: Deployment

পরবর্তী Topic-এ আমরা শিখব:

1. Django Channels Deployment
    
2. Daphne Server
    
3. ASGI Server
    
4. Redis Production Configuration
    
5. Nginx Reverse Proxy
    
6. WebSocket Proxy Configuration
    
7. Production Environment Setup
    
8. Deployment Best Practices
    

আগের মতোই E-commerce Dashboard Project দিয়ে File Name, Detailed Explanation এবং Practical Code সহ শিখব।

----
# Django Channels – Deployment 🚀

এখন আমরা শিখব কীভাবে Django Channels প্রজেক্টকে Local Development থেকে Production Server-এ Deploy করতে হয়।

আগের Topics-গুলোতে আমরা শিখেছি:

1. Channel Layers
    
2. Sessions
    
3. Authentication
    
4. Security
    
5. Testing
    

এখন এই সবকিছু Production Environment-এ চালু করব।

## 1. Development vs Production

Development-এ সাধারণত আমরা চালাই:

```
python manage.py runserver
```

কিন্তু Production-এ `runserver` ব্যবহার করা উচিত নয়। Production-এ আমাদের একটি ASGI Server দরকার।

Django Channels-এর জন্য জনপ্রিয় ASGI Server:

- Daphne
    
- Uvicorn
    
- Hypercorn
    

আমরা এই Tutorial-এ Daphne ব্যবহার করব।

[Scaling Django Websockets with Channels and Daphne: Building Real-Time Apps That Don’t Break Under Load | by Hash Block | Medium](https://images.openai.com/static-rsc-4/N9JeUZ5AeZmcXBi0ewqej1GOlqAFfs9YN9tMfB-cZ8cnFgDgzYNsL12XFk2GF9cF6W-LFwqC6XGGR_rB3IaQTo7MzyUXkkSuF8JNYyoz18jXjNK9EJhwv9QuZIqmaQbyRhDY4RilxvwX-Gh0iuozDxfpGorYLYLWh3aNG4hsBjU?purpose=inline)

[medium.com](https://medium.com/%40connect.hashblock/scaling-django-websockets-with-channels-and-daphne-building-real-time-apps-that-dont-break-under-753d0ebaa91a?utm_source=chatgpt.com)

## 2. Production Architecture

আমাদের E-commerce Dashboard-এর Architecture হবে:

```
             Browser
                |
                | HTTPS / WSS
                |
              Nginx
                |
                | HTTP / WebSocket
                |
              Daphne
                |
                |
         Django Channels
                |
          -------------
          |           |
        Redis       Database
     Channel Layer  PostgreSQL
```

প্রতিটি Component-এর কাজ:

|Component|কাজ|
|---|---|
|Nginx|Reverse Proxy, HTTPS|
|Daphne|ASGI Server|
|Django|Application Logic|
|Redis|Channel Layer|
|PostgreSQL|Database|

## 3. Daphne Install করা

প্রথমে Daphne Install করি:

```
pip install daphne
```

`requirements.txt`-এ রাখো:

```
Django
channels
daphne
channels-redis
psycopg2-binary
```

তারপর:

```
pip install -r requirements.txt
```

## 4. ASGI Configuration

আমাদের Project Structure:

```
ecommerce/
│
├── ecommerce/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── orders/
│   ├── consumers.py
│   └── routing.py
│
└── manage.py
```

`ecommerce/asgi.py`

```
import os

from django.core.asgi import get_asgi_application

os.environ.setdefault(
    "DJANGO_SETTINGS_MODULE",
    "ecommerce.settings"
)

django_asgi_app = get_asgi_application()

from channels.auth import AuthMiddlewareStack
from channels.routing import ProtocolTypeRouter, URLRouter
from channels.security.websocket import AllowedHostsOriginValidator

import orders.routing

application = ProtocolTypeRouter({
    "http": django_asgi_app,

    "websocket": AllowedHostsOriginValidator(
        AuthMiddlewareStack(
            URLRouter(
                orders.routing.websocket_urlpatterns
            )
        )
    ),
})
```

এখানে:

- `ProtocolTypeRouter` HTTP ও WebSocket আলাদা করে।
    
- `AuthMiddlewareStack` WebSocket-এ User Authentication দেয়।
    
- `AllowedHostsOriginValidator` Origin Validation করে।
    
- `URLRouter` WebSocket URL অনুযায়ী Consumer নির্বাচন করে।
    

## 5. Production Settings

`ecommerce/settings.py`

Development-এর মতো Production-এ `DEBUG=True` রাখা যাবে না।

```
DEBUG = False

ALLOWED_HOSTS = [
    "example.com",
    "www.example.com",
]
```

Production-এ Secret Key সরাসরি কোডে না রেখে Environment Variable থেকে নেওয়া ভালো।

```
import os

SECRET_KEY = os.environ.get("DJANGO_SECRET_KEY")
```

Database Configuration-এর উদাহরণ:

```
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": os.environ.get("DB_NAME"),
        "USER": os.environ.get("DB_USER"),
        "PASSWORD": os.environ.get("DB_PASSWORD"),
        "HOST": os.environ.get("DB_HOST"),
        "PORT": os.environ.get("DB_PORT", "5432"),
    }
}
```

## 6. Redis Channel Layer Configuration

Production-এ `InMemoryChannelLayer` ব্যবহার করা উচিত নয়। কারণ এটি একাধিক Server Process-এর মধ্যে Message Share করতে পারে না।

`settings.py`:

```
CHANNEL_LAYERS = {
    "default": {
        "BACKEND": "channels_redis.core.RedisChannelLayer",
        "CONFIG": {
            "hosts": [
                (
                    os.environ.get("REDIS_HOST", "127.0.0.1"),
                    int(os.environ.get("REDIS_PORT", "6379"))
                )
            ],
        },
    },
}
```

Redis Server চালু থাকতে হবে।

Redis Status Check:

```
redis-cli ping
```

Expected Output:

```
PONG
```

Production-এ Redis-কে Public Internet-এ Expose করবে না। Private Network এবং প্রয়োজনীয় Authentication ব্যবহার করবে।

## 7. Daphne দিয়ে Application Run করা

Production Server-এ Project Directory থেকে চালাও:

```
daphne -b 127.0.0.1 -p 8001 ecommerce.asgi:application
```

এখানে:

- `127.0.0.1` = Localhost
    
- `8001` = Daphne Port
    
- `ecommerce.asgi:application` = ASGI Application
    

এখন Daphne HTTP ও WebSocket Connection Handle করতে পারবে।

Production-এ Daphne-কে Process Manager যেমন `systemd` দিয়ে চালু রাখা যায়, যাতে Server Restart হলেও Application আবার চালু হয়।

## 8. Nginx Configuration

Production-এ Nginx Client Request গ্রহণ করে Daphne-তে পাঠাবে।

উদাহরণ Nginx Configuration:

```
server {
    listen 80;
    server_name example.com www.example.com;

    location / {
        proxy_pass http://127.0.0.1:8001;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /ws/ {
        proxy_pass http://127.0.0.1:8001;

        proxy_http_version 1.1;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        proxy_set_header Host $host;
        proxy_read_timeout 86400;
    }
}
```

এখানে গুরুত্বপূর্ণ অংশ:

```
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
```

এগুলো WebSocket Connection Upgrade করতে সাহায্য করে।

`proxy_read_timeout` দীর্ঘস্থায়ী WebSocket Connection-এর জন্য গুরুত্বপূর্ণ হতে পারে।

এটি একটি Basic Configuration। Production-এ HTTPS Certificate, HTTP-to-HTTPS Redirect, Static Files এবং প্রয়োজনীয় Security Headers-ও Configure করতে হবে।

## 9. Frontend থেকে Production WebSocket Connection

Development-এ হয়তো এমন URL ব্যবহার করেছিলে:

```
const socket = new WebSocket(
    "ws://localhost:8000/ws/orders/"
);
```

Production-এ HTTPS Website হলে WebSocket-এর জন্য `wss://` ব্যবহার করবে:

```
const socket = new WebSocket(
    "wss://example.com/ws/orders/"
);
```

মনে রাখবে:

|Protocol|ব্যবহার|
|---|---|
|`ws://`|সাধারণ WebSocket|
|`wss://`|Secure WebSocket|

HTTPS Website থেকে সাধারণত `ws://` ব্যবহার করলে Browser Mixed Content-এর কারণে Connection Block করতে পারে।

## 10. Production Deployment Checklist

Deployment-এর আগে এই বিষয়গুলো যাচাই করবে:

- `DEBUG = False`
    
- `ALLOWED_HOSTS` সঠিক
    
- Secret Key Environment Variable-এ রাখা
    
- PostgreSQL Database Configure করা
    
- Redis Server চালু রাখা
    
- `CHANNEL_LAYERS`-এ Redis ব্যবহার করা
    
- Daphne ASGI Server চালু রাখা
    
- Nginx Reverse Proxy Configure করা
    
- HTTPS Certificate Configure করা
    
- Frontend-এ `wss://` ব্যবহার করা
    
- Database Migration চালানো
    
- Static Files Configure করা
    

Migration:

```
python manage.py migrate
```

Static Files:

```
python manage.py collectstatic
```

Django Deployment Check:

```
python manage.py check --deploy
```

## 11. Complete Deployment Flow

## E-commerce Dashboard Deployment

1. User Browser
    
    Website এবং WebSocket Connection শুরু করে।
    
2. Nginx
    
    HTTP এবং WebSocket Request গ্রহণ করে।
    
3. Daphne
    
    ASGI Request Django Channels-এ পাঠায়।
    
4. Django Consumer
    
    Order Update বা Notification Handle করে।
    
5. Redis
    
    Channel Layer-এর মাধ্যমে Connected Clients-এ Message পাঠায়।
    
6. PostgreSQL
    
    Order এবং অন্যান্য Application Data সংরক্ষণ করে।
    

## 12. Quick Revision

|বিষয়|মনে রাখবে|
|---|---|
|ASGI Server|Daphne / Uvicorn / Hypercorn|
|Reverse Proxy|Nginx|
|Production Channel Layer|Redis|
|Secure WebSocket|`wss://`|
|Production Debug|`False`|
|Database|PostgreSQL|
|Static Files|`collectstatic`|

## 13. Practice Quiz

প্রশ্ন 1: Production-এ Django Channels চালানোর জন্য কোন Server ব্যবহার করা যায়?

Daphne

SQLite

Redis CLI

প্রশ্ন 2: Production Channel Layer হিসেবে কোনটি ব্যবহার করা ভালো?

InMemoryChannelLayer

RedisChannelLayer

FileChannelLayer

প্রশ্ন 3: HTTPS Website-এর WebSocket URL কোনটি হওয়া উচিত?

ws://

wss://

ftp://

প্রশ্ন 4: Nginx-এ WebSocket Upgrade-এর জন্য কোন Header দরকার?

Upgrade

Content-Length

Accept-Language

Check Answers

## 14. Official Documentation

Django Channels Deployment Documentation:

[Channels – Deploying](https://channels.readthedocs.io/en/stable/deploying.html?utm_source=chatgpt.com)

Django Deployment Checklist:

[Django Deployment Checklist](https://docs.djangoproject.com/en/stable/howto/deployment/checklist/?utm_source=chatgpt.com)

পরবর্তী Topic: Performance Optimization

এখানে আমরা শিখব WebSocket Connection, Redis, Consumer এবং Database Query কীভাবে Optimize করতে হয়, যাতে অনেক User একসঙ্গে Dashboard ব্যবহার করলেও Application ভালোভাবে কাজ করে।


----
# Django Channels – Performance Optimization ⚡

এখন আমরা শিখব কীভাবে Django Channels Application-কে Optimize করতে হয়, যাতে অনেক User একসঙ্গে WebSocket ব্যবহার করলেও Application দ্রুত এবং Stable থাকে।

আমাদের উদাহরণ হবে E-commerce Dashboard।

ধরো, Dashboard-এ একসঙ্গে ১,০০০ জন Admin Order Notification, Live Order Status এবং Delivery Update দেখছে। এই অবস্থায় Performance ভালো রাখার জন্য আমাদের কয়েকটি বিষয় Optimize করতে হবে।

## 1. Performance Optimization কেন প্রয়োজন?

Performance ভালো না হলে এমন সমস্যা হতে পারে:

- WebSocket Message দেরিতে পৌঁছানো।
    
- Server CPU ও RAM বেশি ব্যবহার হওয়া।
    
- Redis-এর উপর অতিরিক্ত Load পড়া।
    
- Database Query ধীর হয়ে যাওয়া।
    
- অনেক Connection একসঙ্গে Handle করতে না পারা।
    
- একই Notification বারবার পাঠানো।
    

আমাদের লক্ষ্য:

1. কম Resource ব্যবহার করা।
    
2. দ্রুত Message Delivery নিশ্চিত করা।
    
3. Database Load কমানো।
    
4. বেশি Concurrent Connection Handle করা।
    
5. Application Stable রাখা।
    

## 2. Async Consumer ব্যবহার করা

Channels-এ Consumer সাধারণত দুই ধরনের হতে পারে:

- `SyncConsumer`
    
- `AsyncConsumer`
    

যখন Async Consumer ব্যবহার করবে, তখন Blocking Operation এড়িয়ে চলতে হবে।

খারাপ উদাহরণ:

```
import time
from channels.generic.websocket import AsyncWebsocketConsumer

class OrderConsumer(AsyncWebsocketConsumer):

    async def receive(self, text_data):
        time.sleep(5)

        await self.send(text_data="Order Updated")
```

এখানে `time.sleep(5)` Event Loop Block করে রাখে।

ভালো উদাহরণ:

```
import asyncio
from channels.generic.websocket import AsyncWebsocketConsumer

class OrderConsumer(AsyncWebsocketConsumer):

    async def receive(self, text_data):
        await asyncio.sleep(5)

        await self.send(text_data="Order Updated")
```

এখানে `asyncio.sleep()` Event Loop Block করে না।

মনে রাখবে

- Async Code-এর মধ্যে Blocking Function ব্যবহার করবে না।
    
- `asyncio.sleep()` ব্যবহার করবে, `time.sleep()` নয়।
    
- Blocking কাজ থাকলে সেটিকে উপযুক্ত Sync Thread বা Worker-এ চালাবে।
    

## 3. Database Query Optimize করা

ধরো, আমাদের Order Consumer-এ প্রতিবার Message আসলে Database থেকে Order Load হচ্ছে।

```
from channels.generic.websocket import AsyncJsonWebsocketConsumer
from orders.models import Order

class OrderConsumer(AsyncJsonWebsocketConsumer):

    async def receive_json(self, content):
        order = await Order.objects.aget(
            id=content["order_id"]
        )

        await self.send_json({
            "order_id": order.id,
            "status": order.status
        })
```

এখানে Query প্রয়োজন অনুযায়ী চালানো হচ্ছে। কিন্তু একাধিক সম্পর্কিত Model-এর Data দরকার হলে Query Optimize করা জরুরি।

Django ORM-এ:

- `select_related()` – ForeignKey এবং OneToOne সম্পর্কের জন্য।
    
- `prefetch_related()` – ManyToMany এবং Reverse Relationship-এর জন্য।
    
- `only()` – প্রয়োজনীয় কিছু Field আনার জন্য।
    

উদাহরণ:

```
orders = (
    Order.objects
    .select_related("customer")
    .only(
        "id",
        "status",
        "customer__name"
    )
)
```

Async Consumer-এ Query চালানোর সময় Django-এর Async ORM API ব্যবহার করতে পারো। প্রয়োজন হলে `database_sync_to_async` দিয়েও Sync ORM Operation চালানো যায়।

```
from channels.db import database_sync_to_async

@database_sync_to_async
def get_order(order_id):
    return (
        Order.objects
        .select_related("customer")
        .get(id=order_id)
    )
```

তারপর Consumer-এ:

```
order = await get_order(content["order_id"])
```

এতে Database Access-এর জন্য Sync ORM-কে উপযুক্তভাবে চালানো যায়।

## 4. Redis Channel Layer Optimize করা

আমরা আগে শিখেছি Production-এ Redis Channel Layer ব্যবহার করতে হয়।

`settings.py`:

```
CHANNEL_LAYERS = {
    "default": {
        "BACKEND": "channels_redis.core.RedisChannelLayer",
        "CONFIG": {
            "hosts": [
                ("127.0.0.1", 6379)
            ],
            "capacity": 1500,
            "expiry": 10,
        },
    },
}
```

এখানে:

|Setting|কাজ|
|---|---|
|`hosts`|Redis Server-এর Address|
|`capacity`|Channel-এ সর্বোচ্চ কত Message Queue হতে পারে|
|`expiry`|Channel Message কতক্ষণ সংরক্ষিত থাকবে|

গুরুত্বপূর্ণ: `capacity` এবং `expiry` নিজের Application-এর Message Rate ও Load অনুযায়ী Tune করতে হয়। বড় Value সবসময় ভালো নয়।

Redis-এর Memory, CPU এবং Network Usage Monitor করতে হবে।

## 5. Group ব্যবহার করে Efficient Broadcasting

ধরো, E-commerce Dashboard-এর ৫০০ জন Admin একই Order Update দেখতে চায়।

একজন একজন করে Message পাঠালে অনেক বেশি কাজ করতে হবে।

তাই Group ব্যবহার করা ভালো।

```
from channels.layers import get_channel_layer
from asgiref.sync import async_to_sync

def send_order_update(order_id, status):

    channel_layer = get_channel_layer()

    async_to_sync(channel_layer.group_send)(
        f"order_{order_id}",
        {
            "type": "order_update",
            "status": status
        }
    )
```

Consumer:

```
from channels.generic.websocket import AsyncJsonWebsocketConsumer

class OrderConsumer(AsyncJsonWebsocketConsumer):

    async def connect(self):
        self.order_id = self.scope["url_route"]["kwargs"]["order_id"]

        self.group_name = f"order_{self.order_id}"

        await self.channel_layer.group_add(
            self.group_name,
            self.channel_name
        )

        await self.accept()

    async def order_update(self, event):
        await self.send_json({
            "status": event["status"]
        })

    async def disconnect(self, close_code):
        await self.channel_layer.group_discard(
            self.group_name,
            self.channel_name
        )
```

এখন একই Order Group-এর Connected User-রা Update পাবে।

Group Broadcast Message পাঠানো সহজ করে, কিন্তু প্রতিটি Connected Client-এর কাছে Message পৌঁছানোর কাজ তবুও করতে হয়। তাই অপ্রয়োজনীয় বড় Group এড়িয়ে চলো।

## 6. অপ্রয়োজনীয় Message পাঠানো বন্ধ করা

ধরো, Order-এর Status পরিবর্তন হয়নি, কিন্তু প্রতিবার একই Notification পাঠানো হচ্ছে।

এটি অপ্রয়োজনীয় Load তৈরি করে।

উদাহরণ:

```
def update_order_status(order, new_status):

    if order.status == new_status:
        return False

    order.status = new_status
    order.save(update_fields=["status"])

    return True
```

Status সত্যিই পরিবর্তন হলেই Notification পাঠাবে।

আরও ভালোভাবে, Database Transaction সফল হওয়ার পর `transaction.on_commit()` ব্যবহার করে Notification পাঠানো যায়।

```
from django.db import transaction

with transaction.atomic():
    order.status = "shipped"
    order.save(update_fields=["status"])

    transaction.on_commit(
        lambda: notify_order_update(order.id, "shipped")
    )
```

এখানে `notify_order_update()` তোমার Notification পাঠানোর Function।

## 7. WebSocket Connection Management

প্রতিটি WebSocket Connection Server-এর Resource ব্যবহার করে।

তাই:

- প্রয়োজন না থাকলে Connection বন্ধ করবে।
    
- Consumer-এর `disconnect()`-এ Group থেকে Remove করবে।
    
- অপ্রয়োজনীয় Data Consumer-এ Store করবে না।
    
- Client Disconnect হলে Server-এর Resource Release হতে দেবে।
    
- Heartbeat বা Ping/Pong দিয়ে Connection Health Monitor করতে পারো।
    

উদাহরণ:

```
async def disconnect(self, close_code):
    await self.channel_layer.group_discard(
        self.group_name,
        self.channel_name
    )
```

এতে Consumer-এর Group Membership সরানো হয়।

## 8. Pagination এবং Payload Size ছোট রাখা

ধরো, Dashboard-এ ১০,০০০ Order আছে।

প্রতিবার সব Order WebSocket দিয়ে পাঠানো উচিত নয়।

খারাপ:

```
orders = await get_all_orders()

await self.send_json({
    "orders": orders
})
```

ভালো:

```
orders = await get_orders_page(
    page=1,
    page_size=20
)

await self.send_json({
    "orders": orders
})
```

এতে একবারে কম Data পাঠানো হয়।

আর WebSocket Message-এ শুধু প্রয়োজনীয় Field পাঠাবে।

```
await self.send_json({
    "order_id": order.id,
    "status": order.status
})
```

সম্পূর্ণ Model Data পাঠানোর দরকার নেই।

## 9. Background Task ব্যবহার করা

কিছু কাজ WebSocket Consumer-এর মধ্যে সরাসরি করা উচিত নয়।

যেমন:

- বড় Excel Report তৈরি।
    
- Email পাঠানো।
    
- PDF Invoice তৈরি।
    
- Bulk Order Processing।
    

এসব কাজ Background Worker দিয়ে করানো যায়। যেমন Celery।

[Kafka Can’t Replace Celery (And That’s Okay): PART-1 | by Ajay Malviya | Medium](https://images.openai.com/static-rsc-4/n31Ks438ks2kXXvYOOVgW1AEJ5UFX7WAHf3-5O4osvOl1t6r6bDDo2dPTSJuqh9qOX1FcjGBfcDI-w9Lx652kcSZi-9QdXWL430dE6QoB3NGQ-HCTNcyLYV-rfiXwGN4iS7uFV26HGjt3xb_PHVpRtUCgudMlsvXcBMD1qiKRD8?purpose=inline)

[medium.com](https://medium.com/%40ajeymalviya143/kafka-cant-replace-celery-and-that-s-okay-part-1-940d09367958?utm_source=chatgpt.com)

সাধারণ Flow:

```
Django Consumer / View
          |
          v
     Background Task
          |
          v
      Celery Worker
          |
          v
    Task Completed
          |
          v
    Redis Channel Layer
          |
          v
     WebSocket Client
```

এতে Consumer-কে দীর্ঘ সময় ধরে ভারী কাজ করতে হয় না।

## 10. Performance Monitoring

Optimization করার আগে এবং পরে Performance Measure করতে হবে।

যেসব বিষয় Monitor করবে:

|Metric|কী বোঝায়|
|---|---|
|CPU Usage|Server কত CPU ব্যবহার করছে|
|RAM Usage|Memory Consumption|
|Active Connections|কত WebSocket Connected|
|Message Latency|Message পৌঁছাতে কত সময় লাগছে|
|Redis Memory|Redis কত Memory ব্যবহার করছে|
|Database Query Time|Query কত সময় নিচ্ছে|
|Error Rate|কত Request বা Connection ব্যর্থ হচ্ছে|

Monitoring-এর জন্য ব্যবহার করা যায়:

- Prometheus
    
- Grafana
    
- Django Debug Toolbar (Development)
    
- Application এবং Nginx Logs
    

## 11. Complete Performance Optimization Checklist

Optimization Progress

0/10

Async Consumer-এ Blocking Operation এড়িয়ে চলা

Database Query Optimize করা

Redis Channel Layer Configure ও Monitor করা

Group Broadcasting ব্যবহার করা

Duplicate Notification বন্ধ করা

WebSocket Disconnect সঠিকভাবে Handle করা

Message Payload ছোট রাখা

Pagination ব্যবহার করা

Heavy Task Background Worker-এ পাঠানো

CPU, RAM ও Message Latency Monitor করা

## 12. Quick Revision

- Async Consumer ব্যবহার করলে Event Loop Block করা যাবে না।
    
- Database Query Optimize করতে হবে।
    
- Redis Channel Layer-এর Capacity ও Expiry Tune করতে হবে।
    
- Group দিয়ে Broadcasting করতে হবে।
    
- অপ্রয়োজনীয় Message পাঠানো যাবে না।
    
- WebSocket Connection সঠিকভাবে Manage করতে হবে।
    
- বড় Payload এড়িয়ে চলতে হবে।
    
- Heavy Task Background Worker-এ পাঠাতে হবে।
    
- Monitoring ছাড়া Optimization সম্পূর্ণ নয়।
    

## 13. Practice Quiz

প্রশ্ন 1: Async Consumer-এর মধ্যে কোনটি Event Loop Block করতে পারে?

await asyncio.sleep(2)

time.sleep(2)

await self.send(text_data='Hi')

প্রশ্ন 2: ForeignKey সম্পর্কিত Data দ্রুত Load করতে কোন ORM Method ব্যবহার করা হয়?

select_related()

prefetch_related()

delete()

প্রশ্ন 3: বড় PDF Report তৈরির মতো Heavy Task কোথায় চালানো ভালো?

প্রতিটি WebSocket receive-এর মধ্যে

Background Worker

Browser-এর WebSocket Handler

প্রশ্ন 4: WebSocket Message Payload ছোট রাখার সুবিধা কী?

Network Data কম লাগে

সব Database Query বন্ধ হয়

Redis আর প্রয়োজন হয় না

Submit Quiz

## 14. Official Documentation

- [Django Channels Documentation](https://channels.readthedocs.io/en/stable/?utm_source=chatgpt.com)
    
- [Django Database Optimization](https://docs.djangoproject.com/en/stable/topics/db/optimization/?utm_source=chatgpt.com)
    
- [Channels – Channel Layers](https://channels.readthedocs.io/en/stable/topics/channel_layers.html?utm_source=chatgpt.com)
    

পরবর্তী Topic: Scaling Django Channels

সেখানে আমরা শিখব কীভাবে একাধিক Daphne Server, Redis এবং Load Balancer ব্যবহার করে অনেক বেশি Concurrent WebSocket Connection Handle করা যায়।

---
# Django Channels – Scaling Django Channels 🚀

আগের Topic-এ আমরা শিখেছি কীভাবে Django Channels-এর Performance Optimize করতে হয়। এবার শিখব কীভাবে Application-কে এমনভাবে Scale করতে হয়, যাতে হাজার হাজার User একসঙ্গে WebSocket ব্যবহার করতে পারে।

আমাদের উদাহরণ হবে E-commerce Dashboard।

ধরো, তোমার Dashboard-এ এখন ১০০ জন Admin ব্যবহার করছে। কিছুদিন পর User বেড়ে ১০,০০০ হয়ে গেল। একটি Daphne Server দিয়ে সব Connection Handle করা কঠিন হয়ে যেতে পারে।

এই সমস্যার সমাধান হলো Horizontal Scaling।

## 1. Scaling কী?

Scaling মানে Application-এর Load বাড়লেও যেন Application ভালোভাবে কাজ করতে পারে, সেই ব্যবস্থা করা।

Scaling প্রধানত দুই ধরনের।

### A. Vertical Scaling

একটি Server-এর Hardware Resource বাড়ানো।

যেমন:

- 2 CPU → 8 CPU
    
- 4 GB RAM → 16 GB RAM
    
- ছোট Server → বড় Server
    

[Horizontal vs Vertical Scaling: Which Is Best for Your Web Application?](https://images.openai.com/static-rsc-4/QHHn3VyCofVZlI2rctLuxrFP-VoMxQlvL2i7w9Slv-Rzyf9d4eiDzN7W6pILcTrnOkPEFZ9MJTZhs53UzL0xhObY29eMZTX0AqgoRew9EDJcC1Yr_XdL0Vo4AeuzxYtiza0jvLUXOZ2JDWYnkct754amNASdZzBWj8XkNGOaZTY?purpose=inline)

[bnxt.ai](https://www.bnxt.ai/blog/horizontal-vs-vertical-scaling-which-is-best-for-your-web-application?utm_source=chatgpt.com)

### B. Horizontal Scaling

একাধিক Server ব্যবহার করে Application-এর Load ভাগ করে দেওয়া।

যেমন:

- Daphne Server 1
    
- Daphne Server 2
    
- Daphne Server 3
    
- Redis
    
- Load Balancer
    

[Load Balancing Explained: What It Is, How It Works, and When You Need It | Ayush Sharma](https://images.openai.com/static-rsc-4/uKKa9Kso-of3w3BaRYtDj5t-6Hzec3_dNm8Fg5xrqUA3_Pbvi_ESoGRLBAsPlYkkW4reIDJlXCRdjFE_kSwUlNBpr4A0c5FTHZtZ8rN_sWfT5P8ah2jO6Zf7Ef-c7zsP-UpW-v3vI7jy4wM-iWd1scdr140jGGyXjvNU94FHAb4?purpose=inline)

[aysh.me](https://aysh.me/blogs/load-balancing-complete-guide?utm_source=chatgpt.com)

গুরুত্বপূর্ণ

Django Channels-এর Production Scaling-এর ক্ষেত্রে Horizontal Scaling খুব গুরুত্বপূর্ণ।

## 2. Single Server Architecture

প্রথমে দেখি আমাদের আগের Architecture কেমন ছিল।

```
          Browser
             |
             v
          Nginx
             |
             v
          Daphne
             |
             v
       Django Channels
             |
        -----------
        |         |
      Redis    Database
```

এখানে একটি Daphne Server সব WebSocket Connection Handle করছে।

সমস্যা হতে পারে:

- Server-এর CPU Usage বেড়ে যাওয়া।
    
- RAM Usage বেড়ে যাওয়া।
    
- অনেক Connection Handle করতে না পারা।
    
- Server বন্ধ হলে সব Connection বিচ্ছিন্ন হওয়া।
    

তাই আমাদের একাধিক Daphne Server দরকার।

## 3. Multiple Daphne Server ব্যবহার করা

এবার আমরা তিনটি Daphne Server চালাব।

```
                  Browser
                     |
                     v
                Load Balancer
                     |
          -----------+-----------
          |          |          |
          v          v          v
       Daphne 1   Daphne 2   Daphne 3
          |          |          |
          -----------+-----------
                     |
                     v
              Django Channels
                     |
              --------------
              |            |
              v            v
            Redis       Database
```

এখানে:

|Component|কাজ|
|---|---|
|Load Balancer|Request বিভিন্ন Server-এ পাঠায়|
|Daphne 1|WebSocket Connection Handle করে|
|Daphne 2|WebSocket Connection Handle করে|
|Daphne 3|WebSocket Connection Handle করে|
|Redis|Server-গুলোর মধ্যে Message Share করে|
|Database|Application Data সংরক্ষণ করে|

এখন একটি Server-এর উপর সব Load পড়বে না।

## 4. Redis কেন প্রয়োজন?

এটি Scaling-এর সবচেয়ে গুরুত্বপূর্ণ অংশ।

ধরো:

- Admin A connected আছে Daphne Server 1-এ।
    
- Admin B connected আছে Daphne Server 2-এ।
    
- Admin C connected আছে Daphne Server 3-এ।
    

এখন একটি নতুন Order তৈরি হলো।

তুমি যদি শুধু Daphne Server 1-এর Local Memory-তে Message রাখো, তাহলে Server 2 ও Server 3-এর Consumer সেটি জানতে পারবে না।

এখানেই Redis Channel Layer প্রয়োজন।

[Scaling Django Websockets with Channels and Daphne: Building Real-Time Apps That Don’t Break Under Load | by Hash Block | Medium](https://images.openai.com/static-rsc-4/N9JeUZ5AeZmcXBi0ewqej1GOlqAFfs9YN9tMfB-cZ8cnFgDgzYNsL12XFk2GF9cF6W-LFwqC6XGGR_rB3IaQTo7MzyUXkkSuF8JNYyoz18jXjNK9EJhwv9QuZIqmaQbyRhDY4RilxvwX-Gh0iuozDxfpGorYLYLWh3aNG4hsBjU?purpose=inline)

[medium.com](https://medium.com/%40connect.hashblock/scaling-django-websockets-with-channels-and-daphne-building-real-time-apps-that-dont-break-under-753d0ebaa91a?utm_source=chatgpt.com)

Redis সব Daphne Server-এর জন্য Shared Channel Layer হিসেবে কাজ করে।

`settings.py`:

```
CHANNEL_LAYERS = {
    "default": {
        "BACKEND": "channels_redis.core.RedisChannelLayer",
        "CONFIG": {
            "hosts": [
                "redis://redis:6379/0"
            ],
        },
    },
}
```

এখানে `redis` হলো Redis Service-এর Hostname। Docker Compose ব্যবহার করলে Service Name দিয়ে Redis-এ Connect করা যায়।

মনে রাখবে: Multiple Server-এর জন্য প্রত্যেক Server-এ একই Shared Redis Channel Layer Configure করতে হবে। আলাদা আলাদা InMemory Channel Layer ব্যবহার করলে Server-গুলোর মধ্যে Group Message Share হবে না।

## 5. Group Broadcasting Across Multiple Servers

ধরো, একই Order-এর Update তিনটি Daphne Server-এর User-দের কাছে পৌঁছাতে হবে।

প্রতিটি Consumer একই Group-এ Join করবে।

`orders/consumers.py`:

```
from channels.generic.websocket import AsyncJsonWebsocketConsumer


class OrderConsumer(AsyncJsonWebsocketConsumer):

    async def connect(self):

        self.order_id = (
            self.scope["url_route"]["kwargs"]["order_id"]
        )

        self.group_name = f"order_{self.order_id}"

        await self.channel_layer.group_add(
            self.group_name,
            self.channel_name
        )

        await self.accept()

    async def order_update(self, event):

        await self.send_json({
            "order_id": self.order_id,
            "status": event["status"]
        })

    async def disconnect(self, close_code):

        await self.channel_layer.group_discard(
            self.group_name,
            self.channel_name
        )
```

এখন একটি Order Update পাঠাই:

```
from channels.layers import get_channel_layer
from asgiref.sync import async_to_sync


def notify_order(order_id, status):

    channel_layer = get_channel_layer()

    async_to_sync(channel_layer.group_send)(
        f"order_{order_id}",
        {
            "type": "order_update",
            "status": status
        }
    )
```

Redis-এর মাধ্যমে একই Group-এর বিভিন্ন Server-এ থাকা Consumer-রা Update পেতে পারবে।

একটি গুরুত্বপূর্ণ বিষয়: Group-এর নাম অনুমান করা বা শুধু URL-এর `order_id` দেখে Join করার অনুমতি দেওয়া যাবে না। Consumer-এ User-এর Authentication এবং Order Access Permission যাচাই করতে হবে।

## 6. Load Balancer কীভাবে কাজ করে?

Load Balancer Incoming Request বিভিন্ন Daphne Server-এ পাঠায়।

উদাহরণ:

```
User 1 ─────> Daphne 1

User 2 ─────> Daphne 2

User 3 ─────> Daphne 3

User 4 ─────> Daphne 1

User 5 ─────> Daphne 2
```

Nginx দিয়ে Basic Load Balancing করা যায়।

`nginx.conf`:

```
upstream channels_backend {

    server daphne1:8001;
    server daphne2:8001;
    server daphne3:8001;

}

server {

    listen 80;

    server_name example.com;

    location / {

        proxy_pass http://channels_backend;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;

    }

    location /ws/ {

        proxy_pass http://channels_backend;

        proxy_http_version 1.1;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        proxy_set_header Host $host;

        proxy_read_timeout 86400;
    }
}
```

এখানে `upstream`-এর মধ্যে তিনটি Daphne Server দেওয়া হয়েছে।

Nginx নতুন Connection বিভিন্ন Server-এ পাঠাতে পারে। একটি WebSocket Connection একবার Establish হলে সেটি সেই Backend Server-এর সঙ্গেই থাকে, যতক্ষণ Connection চালু থাকে।

Sticky Session: সাধারণত Channels-এর Redis Group Broadcasting ঠিকভাবে Configure থাকলে WebSocket-এর জন্য Sticky Session বাধ্যতামূলক নয়। তবে অন্য Session বা Application Architecture-এর প্রয়োজনে আলাদা সিদ্ধান্ত লাগতে পারে।

## 7. Docker Compose দিয়ে Multiple Server চালানো

এবার একটি Basic Docker Compose উদাহরণ দেখি।

`docker-compose.yml`:

```
services:

  redis:
    image: redis:7
    restart: always

  daphne1:
    build: .
    command: >
      daphne -b 0.0.0.0 -p 8001
      ecommerce.asgi:application
    depends_on:
      - redis

  daphne2:
    build: .
    command: >
      daphne -b 0.0.0.0 -p 8001
      ecommerce.asgi:application
    depends_on:
      - redis

  daphne3:
    build: .
    command: >
      daphne -b 0.0.0.0 -p 8001
      ecommerce.asgi:application
    depends_on:
      - redis

  nginx:
    image: nginx:latest
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - daphne1
      - daphne2
      - daphne3
```

চালানোর Command:

```
docker compose up -d --build
```

সব Container Status দেখতে:

```
docker compose ps
```

Log দেখতে:

```
docker compose logs -f
```

এটি শেখার জন্য একটি Basic Setup। Production-এ Health Check, Secret Management, Redis Persistence/Availability, Database Service, TLS এবং Nginx Configuration আরও ভালোভাবে করতে হবে।

## 8. Database Scaling

একাধিক Daphne Server থাকলেও সব Server একই Database ব্যবহার করবে।

```
Daphne 1 ──┐
           |
Daphne 2 ──┼────> PostgreSQL
           |
Daphne 3 ──┘
```

Database Load বেশি হলে কিছু কৌশল ব্যবহার করা যায়:

1. Connection Pooling

Database Connection পুনরায় ব্যবহার করতে সাহায্য করে।

2. Query Optimization

`select_related()`, `prefetch_related()` এবং Database Index ব্যবহার করা।

3. Read Replica

Read Query-এর কিছু Load আলাদা Database Replica-তে পাঠানো যায়।

4. Caching

যেসব Data বারবার Read হচ্ছে সেগুলো Cache করা যায়।

তবে মনে রাখবে, Database Scaling এবং WebSocket Scaling আলাদা সমস্যা। দুটোই Monitor করতে হবে।

## 9. Redis Scaling এবং High Availability

Application বড় হলে Redis নিজেও Bottleneck হতে পারে।

তখন বিবেচনা করতে পারো:

- Redis Monitoring
    
- Redis High Availability
    
- Redis Sentinel
    
- Redis Cluster
    
- Memory Usage Monitoring
    
- Network Latency Monitoring
    

তবে `channels_redis`-এর Configuration এবং Redis Cluster Support সম্পর্কে সংশ্লিষ্ট Version-এর Documentation দেখে সিদ্ধান্ত নিতে হবে। Redis Cluster এবং সাধারণ Redis Deployment একইভাবে Configure হয় না।

আরেকটি গুরুত্বপূর্ণ বিষয়: Channel Layer-কে Permanent Message Storage হিসেবে ব্যবহার করবে না।

Channel Layer মূলত Application-এর মধ্যে Message আদান-প্রদানের জন্য। গুরুত্বপূর্ণ Order Event বা Notification হারানো চলবে না এমন হলে সেটি Database বা Durable Message Queue-তে সংরক্ষণ করতে হবে।

## 10. Production Scaling Architecture

[Django Channels & WebSockets: Building Real-Time Features That Scale | Medium](https://images.openai.com/static-rsc-4/D1qpJXH1zPsx4Cae357-0ZH4SbNyEBJVW6aF5Lsa87SI-K66xlUSuOTbHCiIRFqydpKS9KpGLzH1GFGM5dkJgVG7lhrFuqmzDqcu7gSejT8O7qZZBpZA7s8A1R_PLLghgPB6yKwAwuSC9NORJ0q6oXoA2A7imCbr_WOwofRJJ-Q?purpose=inline)

[medium.com](https://medium.com/%40anas-issath/django-channels-websockets-d765f8c81760?utm_source=chatgpt.com)

আমাদের Final Architecture:

```
                 Users
                   |
                   v
              Load Balancer
                   |
          ---------------------
          |         |         |
          v         v         v
       Daphne 1  Daphne 2  Daphne 3
          |         |         |
          ---------+----------
                   |
                   v
              Redis Layer
                   |
          -------------------
          |                 |
          v                 v
      PostgreSQL        Celery Worker
          |                 |
          -------------------
                   |
                   v
             Monitoring
          Prometheus / Grafana
```

এই Architecture-এ:

- Load Balancer Request Distribute করে।
    
- Daphne Server WebSocket Connection Handle করে।
    
- Redis Channel Layer Message Share করে।
    
- PostgreSQL Data Store করে।
    
- Celery Heavy Background Task Handle করে।
    
- Prometheus ও Grafana Performance Monitor করে।
    

## 11. Scaling-এর সময় গুরুত্বপূর্ণ বিষয়

|বিষয়|কী করতে হবে|
|---|---|
|Multiple Daphne|একাধিক ASGI Server চালানো|
|Shared Redis|সব Server-কে একই Channel Layer-এ Connect করা|
|Load Balancer|Incoming Connection Distribute করা|
|Database|Query এবং Connection Optimize করা|
|Security|Authentication ও Authorization যাচাই|
|Monitoring|CPU, RAM, Connection, Latency Monitor|
|Failure Handling|Server Restart ও Recovery ব্যবস্থা|
|Durable Data|গুরুত্বপূর্ণ Event Database-এ রাখা|

## 12. Quick Revision

- Vertical Scaling = একটি Server-এর Resource বাড়ানো।
    
- Horizontal Scaling = একাধিক Server ব্যবহার করা।
    
- Daphne = ASGI Server।
    
- Nginx = Load Balancer ও Reverse Proxy।
    
- Redis = Multiple Daphne Server-এর মধ্যে Channel Message Share করে।
    
- PostgreSQL = Shared Application Data Store।
    
- Celery = Background Task Handle করে।
    
- Monitoring = Scaling-এর ফলাফল পরিমাপ করে।
    

## 13. Practice Quiz

প্রশ্ন 1: Horizontal Scaling বলতে কী বোঝায়?

একটি Server-এর RAM বাড়ানো

একাধিক Server ব্যবহার করা

Database Delete করা

প্রশ্ন 2: Multiple Daphne Server-এর মধ্যে Group Message Share করতে কী প্রয়োজন?

InMemoryChannelLayer

Shared Redis Channel Layer

Local Python Variable

প্রশ্ন 3: একটি WebSocket Connection Establish হওয়ার পর সাধারণত কী হয়?

প্রতিটি Message নতুন Server-এ যায়

Connection একই Backend Server-এ থাকে

Redis Connection বন্ধ হয়ে যায়

প্রশ্ন 4: Channel Layer কি Permanent Message Storage?

হ্যাঁ

না

Submit Quiz

## 14. Official Documentation

- [Django Channels – Deployment](https://channels.readthedocs.io/en/stable/deploying.html?utm_source=chatgpt.com)
    
- [Django Channels – Channel Layers](https://channels.readthedocs.io/en/stable/topics/channel_layers.html?utm_source=chatgpt.com)
    
- [Nginx – Load Balancing](https://nginx.org/en/docs/http/load_balancing.html?utm_source=chatgpt.com)
    
- [Redis – Operations](https://redis.io/docs/latest/operate/?utm_source=chatgpt.com)
    

## পরবর্তী Topic: Advanced WebSocket Architecture

পরবর্তী ধাপে আমরা শিখব:

1. WebSocket Reconnection Strategy
    
2. Heartbeat এবং Ping/Pong
    
3. Message Acknowledgement
    
4. Real-time Notification Architecture
    
5. Multiple Consumer Communication
    
6. Production-ready WebSocket Design
    

এগুলো শেখার পর আমরা একটি Complete Real-time E-commerce Dashboard তৈরি করতে পারব।

----
# Django Channels – Advanced WebSocket Architecture 🚀

এখন আমরা Django Channels-এর Advanced Level-এ প্রবেশ করছি।

আগের Topics-এ আমরা শিখেছি:

1. Channel Layers
    
2. Sessions
    
3. Authentication
    
4. Security
    
5. Testing
    
6. Deployment
    
7. Performance Optimization
    
8. Scaling Django Channels
    

এবার শিখব কীভাবে একটি Production-ready Real-time WebSocket Architecture তৈরি করতে হয়।

আমাদের Project হবে আগের মতোই E-commerce Dashboard।

ধরো, একজন Customer Order Place করল। Admin Dashboard-এ সঙ্গে সঙ্গে Notification আসবে। Admin Order Status পরিবর্তন করলে Customer-এর Browser-এ Live Update যাবে।

এখানে আমাদের WebSocket Architecture এমন হতে হবে, যাতে:

- Connection হারিয়ে গেলে আবার Connect হয়।
    
- Message হারিয়ে গেলে প্রয়োজনমতো আবার পাওয়া যায়।
    
- Duplicate Message তৈরি হলেও একই কাজ দুবার না হয়।
    
- User শুধু নিজের অনুমোদিত Data দেখতে পারে।
    
- অনেক User একসঙ্গে Connected থাকলেও System Stable থাকে।
    

## 1. Advanced WebSocket Architecture কী?

একটি Basic WebSocket Architecture:

```
Browser
   |
   v
WebSocket
   |
   v
Django Consumer
   |
   v
Redis Channel Layer
```

Advanced Architecture:

[Scaling Django Websockets with Channels and Daphne: Building Real-Time Apps That Don’t Break Under Load | by Hash Block | Medium](https://images.openai.com/static-rsc-4/N9JeUZ5AeZmcXBi0ewqej1GOlqAFfs9YN9tMfB-cZ8cnFgDgzYNsL12XFk2GF9cF6W-LFwqC6XGGR_rB3IaQTo7MzyUXkkSuF8JNYyoz18jXjNK9EJhwv9QuZIqmaQbyRhDY4RilxvwX-Gh0iuozDxfpGorYLYLWh3aNG4hsBjU?purpose=inline)

[medium.com](https://medium.com/%40connect.hashblock/scaling-django-websockets-with-channels-and-daphne-building-real-time-apps-that-dont-break-under-753d0ebaa91a?utm_source=chatgpt.com)

```
                 Clients
                    |
                    v
              Load Balancer
                    |
                    v
              Daphne Servers
                    |
                    v
             Django Consumers
                    |
          ----------------------
          |          |         |
          v          v         v
        Redis     Database   Celery
       Channels  PostgreSQL  Workers
          |
          v
    Real-time Events
          |
          v
       Clients
```

এখানে প্রতিটি Component-এর আলাদা দায়িত্ব আছে।

|Component|দায়িত্ব|
|---|---|
|Browser|WebSocket Connection|
|Load Balancer|Connection Distribution|
|Daphne|ASGI Connection Handle|
|Consumer|Message Processing|
|Redis|Channel Communication|
|PostgreSQL|Permanent Data Storage|
|Celery|Background Processing|

## 2. WebSocket Reconnection Strategy

এটি Advanced WebSocket-এর গুরুত্বপূর্ণ একটি বিষয়।

ধরো, Customer Order Tracking Page খুলেছে।

হঠাৎ Internet Connection চলে গেল।

তখন WebSocket Connection Disconnect হয়ে যাবে।

Internet আবার ফিরে এলে WebSocket-কে Reconnect করতে হবে।

### Frontend Reconnection Code

`static/js/websocket.js`

```
let socket = null;

let reconnectAttempts = 0;
let maxReconnectAttempts = 10;

let reconnectTimer = null;

function connectWebSocket() {

    socket = new WebSocket(
        "wss://example.com/ws/orders/"
    );

    socket.onopen = function () {

        console.log("WebSocket Connected");

        reconnectAttempts = 0;
    };

    socket.onmessage = function (event) {

        const data = JSON.parse(event.data);

        console.log("Received:", data);
    };

    socket.onclose = function () {

        console.log("WebSocket Disconnected");

        reconnectWebSocket();
    };

    socket.onerror = function (error) {

        console.error("WebSocket Error:", error);
    };
}

function reconnectWebSocket() {

    if (reconnectAttempts >= maxReconnectAttempts) {
        console.log("Maximum reconnect attempts reached");
        return;
    }

    const baseDelay = 1000;

    const maxDelay = 30000;

    const exponentialDelay = Math.min(
        baseDelay * (2 ** reconnectAttempts),
        maxDelay
    );

    // Add random jitter to avoid simultaneous reconnects
    const jitter = Math.random() * 1000;

    const delay = exponentialDelay + jitter;

    reconnectAttempts++;

    reconnectTimer = setTimeout(
        connectWebSocket,
        delay
    );
}

connectWebSocket();
```

### এখানে কী হচ্ছে?

প্রথমবার Connection বন্ধ হলে:

- ১ সেকেন্ড পর Reconnect চেষ্টা করবে।
    
- এরপর প্রায় ২ সেকেন্ড।
    
- এরপর প্রায় ৪ সেকেন্ড।
    
- এরপর প্রায় ৮ সেকেন্ড।
    
- সর্বোচ্চ Delay প্রায় ৩০ সেকেন্ডের মধ্যে সীমাবদ্ধ থাকবে, সঙ্গে Jitter যোগ হবে।
    

এটাকে বলে Exponential Backoff with Jitter।

একটি গুরুত্বপূর্ণ বিষয়

Production-এ Reconnection Logic আরও উন্নত করতে হবে:

- Reconnect Timer একাধিকবার তৈরি হওয়া আটকাতে হবে।
    
- Page বন্ধ হলে Timer পরিষ্কার করতে হবে।
    
- Authentication Expire হলে পুনরায় Login প্রয়োজন হতে পারে।
    
- Server-এর Maintenance বা Rate Limit হলে Retry Policy মানতে হবে।
    
- Connection সফল হলে Retry Counter Reset করতে হবে।
    

## 3. Heartbeat এবং Ping/Pong

ধরো, Browser এবং Server-এর মধ্যে WebSocket Connection আছে।

কিন্তু User-এর Internet হঠাৎ বন্ধ হয়ে গেল। অনেক সময় Browser সঙ্গে সঙ্গে Disconnect বুঝতে পারে না।

এই সমস্যা সমাধানে Heartbeat ব্যবহার করা যায়।

Heartbeat মানে Client এবং Server নির্দিষ্ট সময় পরপর Connection Health যাচাই করবে।

### Architecture

```
Browser                 Django Server
   |                          |
   |------ heartbeat -------->|
   |                          |
   |<--------- pong -----------|
   |                          |
   |------ heartbeat -------->|
   |                          |
   |<--------- pong -----------|
```

Browser থেকে Application-level Heartbeat পাঠানো:

```
let heartbeatTimer;

function startHeartbeat() {

    heartbeatTimer = setInterval(() => {

        if (socket && socket.readyState === WebSocket.OPEN) {

            socket.send(JSON.stringify({
                type: "heartbeat"
            }));

        }

    }, 30000);
}

function stopHeartbeat() {
    clearInterval(heartbeatTimer);
}
```

Django Consumer:

`orders/consumers.py`

```
from channels.generic.websocket import AsyncJsonWebsocketConsumer


class OrderConsumer(AsyncJsonWebsocketConsumer):

    async def connect(self):

        await self.accept()

    async def receive_json(self, content):

        if content.get("type") == "heartbeat":

            await self.send_json({
                "type": "heartbeat_ack"
            })
```

এখানে Browser প্রতি ৩০ সেকেন্ডে Heartbeat পাঠাচ্ছে।

Server উত্তর দিচ্ছে `heartbeat_ack` দিয়ে।

মনে রাখবে: Browser-এর Native WebSocket API-তে JavaScript থেকে Protocol-level Ping Frame পাঠানোর সরাসরি Method নেই। এখানে আমরা Application-level Heartbeat তৈরি করেছি। ASGI Server বা Proxy-এর নিজস্ব Ping/Pong Configuration-ও থাকতে পারে।

## 4. Message Acknowledgement (ACK)

এবার আরও গুরুত্বপূর্ণ একটি বিষয় শিখি।

ধরো, Customer Order Place করল।

Server Message পাঠাল:

```
{
    "type": "order_update",
    "order_id": 101,
    "status": "shipped"
}
```

কিন্তু Network Problem-এর কারণে Client Message পেল না।

তখন Server কীভাবে বুঝবে Client Message পেয়েছে কি না?

এখানে ব্যবহার হয় Message Acknowledgement বা ACK।

### ACK Flow

```
Client                  Server
  |                        |
  |---- Order Message ---->|
  |                        |
  |<---- ACK Message ------|
  |                        |
  |     Message Confirmed  |
```

উদাহরণ:

Server থেকে পাঠানো Message:

```
{
    "type": "order_update",
    "event_id": "evt-1001",
    "order_id": 101,
    "status": "shipped"
}
```

Client ACK পাঠাবে:

```
{
    "type": "ack",
    "event_id": "evt-1001"
}
```

Django Consumer:

```
async def receive_json(self, content):

    if content.get("type") == "ack":

        event_id = content.get("event_id")

        print("Received ACK:", event_id)

        return
```

এটি শুধু ACK গ্রহণের Basic উদাহরণ।

Production-এ ACK গ্রহণ করলেই Message Permanentভাবে Delivered হয়েছে বলে ধরে নেওয়া যাবে না। গুরুত্বপূর্ণ Event-এর জন্য Delivery State Database-এ সংরক্ষণ করতে হবে।

### ACK কেন প্রয়োজন?

- Client Message পেয়েছে কি না বুঝতে।
    
- Message Delivery Track করতে।
    
- Reconnection-এর পর Pending Message শনাক্ত করতে।
    
- Reliable Notification System তৈরি করতে।
    

## 5. Duplicate Message এবং Idempotency

ধরো, Server একটি Order Update পাঠিয়েছে।

কিন্তু Client ACK পাঠানোর আগেই Network Disconnect হয়ে গেল।

Server আবার একই Message পাঠাতে পারে।

তখন Client একই Notification দুবার পেতে পারে।

এটি সমাধানের একটি পদ্ধতি হলো Idempotency।

Idempotency মানে একই Event একাধিকবার এলেও Application যেন একই কাজ একবারই করে।

উদাহরণ:

```
const processedEvents = new Set();

function handleMessage(data) {

    if (processedEvents.has(data.event_id)) {
        return;
    }

    processedEvents.add(data.event_id);

    if (data.type === "order_update") {

        console.log(
            "Order Updated:",
            data.order_id
        );

    }
}
```

এখানে একই `event_id` দ্বিতীয়বার এলে সেটি Ignore হচ্ছে।

তবে মনে রাখবে, Browser Refresh হলে JavaScript-এর Set হারিয়ে যাবে। তাই গুরুত্বপূর্ণ Business Operation-এর Idempotency Server-side Database-এও নিশ্চিত করতে হবে।

## 6. Message Envelope Design

Advanced Architecture-এ প্রতিটি Message-এর একটি Standard Format থাকা ভালো।

এটিকে Message Envelope বলা যায়।

উদাহরণ:

```
{
    "event_id": "evt-1001",
    "type": "order_update",
    "version": 1,
    "timestamp": "2026-11-07T10:30:00Z",
    "data": {
        "order_id": 101,
        "status": "shipped"
    }
}
```

এখানে:

|Field|কাজ|
|---|---|
|`event_id`|প্রতিটি Event-এর Unique ID|
|`type`|Message-এর ধরন|
|`version`|Message Schema Version|
|`timestamp`|Event তৈরির সময়|
|`data`|মূল Business Data|

এভাবে Standard Message Format রাখলে Frontend এবং Backend-এর মধ্যে Communication সহজ হয়।

## 7. WebSocket Message Validation

Client থেকে আসা যেকোনো Message বিশ্বাস করা যাবে না।

ধরো, একজন Customer এই Message পাঠাল:

```
{
    "type": "update_order",
    "order_id": 101,
    "status": "delivered"
}
```

কিন্তু Customer-এর Order Update করার Permission নেই।

তাই Consumer-এ Validation ও Authorization দরকার।

Basic Example:

```
from channels.generic.websocket import AsyncJsonWebsocketConsumer


class OrderConsumer(AsyncJsonWebsocketConsumer):

    async def receive_json(self, content):

        user = self.scope["user"]

        if not user.is_authenticated:

            await self.close(code=4401)

            return

        message_type = content.get("type")

        if message_type == "heartbeat":

            await self.send_json({
                "type": "heartbeat_ack"
            })

            return

        if message_type == "update_order":

            if not user.is_staff:

                await self.send_json({
                    "type": "error",
                    "message": "Permission denied"
                })

                return

            await self.send_json({
                "type": "success",
                "message": "Request accepted"
            })
```

এটি Basic Permission Check। বাস্তব Project-এ শুধু `is_staff` যথেষ্ট নাও হতে পারে। নির্দিষ্ট Order-এর উপর User-এর Access আছে কি না সেটিও যাচাই করতে হবে।

## 8. Reconnection-এর পর Missed Message Recover করা

এবার একটি Real-world Problem দেখি।

ধরো:

- Customer-এর Order ID = 101
    
- Customer WebSocket-এ Connected।
    
- Internet Disconnect হলো।
    
- এই সময় Order Status তিনবার পরিবর্তিত হলো।
    
- Customer আবার Reconnect করল।
    

তাহলে Customer কীভাবে আগের তিনটি Update পাবে?

এখানে ব্যবহার করা যায় Event History বা Event Replay।

### Event Flow

```
Order Created
     |
     v
Event 1001
     |
     v
Event 1002
     |
     v
Event 1003
     |
     v
Client Disconnect
     |
     v
Client Reconnect
     |
     v
Request Events After 1001
     |
     v
Server Sends 1002, 1003
```

এখানে গুরুত্বপূর্ণ Event Database-এ Store করতে হবে।

ধরো, একটি Model:

`orders/models.py`

```
from django.db import models


class OrderEvent(models.Model):

    order_id = models.IntegerField()

    event_id = models.CharField(
        max_length=100,
        unique=True
    )

    status = models.CharField(
        max_length=30
    )

    created_at = models.DateTimeField(
        auto_now_add=True
    )
```

Client Reconnect করার সময় পাঠাবে:

```
{
    "type": "resume",
    "last_event_id": "evt-1001"
}
```

Server তখন Database থেকে পরবর্তী Event খুঁজে পাঠাবে।

এখানে `event_id`-এর পাশাপাশি Monotonically Increasing Sequence Number ব্যবহার করা আরও সুবিধাজনক হতে পারে। কারণ UUID-ভিত্তিক ID দিয়ে সরাসরি Event Order নির্ধারণ করা যায় না।

মূল ধারণা: Redis Channel Layer Real-time Message আদান-প্রদানের জন্য; Database Event History সংরক্ষণের জন্য।

## 9. Multiple Consumer Communication

একটি বড় Project-এ একাধিক Consumer থাকতে পারে।

যেমন:

```
orders/
    consumers.py

notifications/
    consumers.py

chat/
    consumers.py

delivery/
    consumers.py
```

প্রতিটি Consumer আলাদা দায়িত্ব পালন করবে।

|Consumer|কাজ|
|---|---|
|OrderConsumer|Order Update|
|NotificationConsumer|Notification|
|ChatConsumer|Customer Support Chat|
|DeliveryConsumer|Delivery Tracking|

একটি Consumer থেকে অন্য Consumer-এ Message পাঠানোর জন্য সাধারণত Channel Layer Group ব্যবহার করা যায়।

উদাহরণ:

```
await self.channel_layer.group_send(
    "admin_notifications",
    {
        "type": "notification",
        "message": "New Order Received"
    }
)
```

Notification Consumer:

```
from channels.generic.websocket import AsyncJsonWebsocketConsumer


class NotificationConsumer(AsyncJsonWebsocketConsumer):

    async def connect(self):

        user = self.scope["user"]

        if not user.is_authenticated:
            await self.close(code=4401)
            return

        self.group_name = "admin_notifications"

        await self.channel_layer.group_add(
            self.group_name,
            self.channel_name
        )

        await self.accept()

    async def notification(self, event):

        await self.send_json({
            "message": event["message"]
        })

    async def disconnect(self, close_code):

        if hasattr(self, "group_name"):

            await self.channel_layer.group_discard(
                self.group_name,
                self.channel_name
            )
```

এই উদাহরণে সব Authenticated User একই Group-এ Join করছে। বাস্তবে Admin-only Group হলে `is_staff` বা উপযুক্ত Permission Check করতে হবে। Group Name-এ Sensitive Information রাখা উচিত নয়।

## 10. Backpressure এবং Rate Limiting

ধরো, Server প্রতি সেকেন্ডে ১০০টি Message পাঠাচ্ছে।

কিন্তু Client প্রতি সেকেন্ডে মাত্র ১০টি Message Process করতে পারছে।

তখন Message Queue জমে যেতে পারে।

এই সমস্যাকে Backpressure বলা হয়।

সমাধানের কিছু পদ্ধতি:

1. অপ্রয়োজনীয় Message বাদ দেওয়া।
    
2. একই ধরনের Update একসঙ্গে Batch করা।
    
3. Message Payload ছোট রাখা।
    
4. Client-এর Message Processing Rate নিয়ন্ত্রণ করা।
    
5. Per-user Rate Limiting করা।
    
6. Slow Client-এর জন্য Connection Policy রাখা।
    

উদাহরণ:

একটি Dashboard-এ Order Status প্রতি সেকেন্ডে অনেকবার পরিবর্তন হলেও প্রতিটি Intermediate Update পাঠানো জরুরি নাও হতে পারে। কিছু ক্ষেত্রে সর্বশেষ Status পাঠালেই যথেষ্ট।

তবে Payment, Order Confirmation বা অন্যান্য গুরুত্বপূর্ণ Event কখনো শুধু Performance-এর জন্য বাদ দেওয়া যাবে না।

## 11. Complete Advanced WebSocket Flow

## E-commerce Real-time Event Architecture

1. Customer Order Place করে
    
    Django View বা API Order তৈরি করে।
    
2. Database Event সংরক্ষণ করে
    
    Order এবং প্রয়োজনীয় Event Permanentভাবে Store হয়।
    
3. Background Worker বা Event Publisher
    
    সফল Transaction-এর পর Notification Publish করে।
    
4. Redis Channel Layer
    
    সংশ্লিষ্ট Group-এ Event পাঠায়।
    
5. Django Consumer
    
    Connected Client-দের কাছে Event পাঠায়।
    
6. Frontend
    
    Event গ্রহণ করে UI Update করে এবং প্রয়োজন হলে ACK পাঠায়।
    
7. Reconnect হলে Event Recovery
    
    Client-এর Last Event Position অনুযায়ী Missed Event পাঠানো হয়।
    

## 12. Production-ready WebSocket Architecture Checklist

Architecture Progress

0/12

Exponential Backoff Reconnection Implement করা

Heartbeat Strategy Implement করা

Message Envelope Standard তৈরি করা

Message ID ও Idempotency Implement করা

ACK এবং Delivery State Design করা

Database Event History সংরক্ষণ করা

Reconnect-এর পর Missed Event Recover করা

Authentication ও Authorization যাচাই করা

Rate Limiting Implement করা

Slow Client ও Backpressure Handle করা

WebSocket Connection Monitor করা

Automated WebSocket Tests তৈরি করা

## 13. Quick Revision

|Topic|কাজ|
|---|---|
|Reconnection|Disconnect হলে আবার Connect|
|Exponential Backoff|Retry Delay বাড়ানো|
|Heartbeat|Connection Health Check|
|ACK|Message Receipt Confirmation|
|Idempotency|Duplicate Processing আটকানো|
|Message Envelope|Standard Message Format|
|Event Replay|Missed Message Recover|
|Backpressure|অতিরিক্ত Message Load নিয়ন্ত্রণ|
|Rate Limiting|Message Rate সীমাবদ্ধ করা|

## 14. Practice Quiz

প্রশ্ন 1: WebSocket Disconnect হলে Retry Delay ধীরে ধীরে বাড়ানোর পদ্ধতির নাম কী?

Pagination

Exponential Backoff

Database Index

প্রশ্ন 2: Heartbeat-এর মূল উদ্দেশ্য কী?

Connection Health যাচাই

Database Delete

User Register

প্রশ্ন 3: একই Event একাধিকবার এলেও একই কাজ একবার করার ধারণা কী?

Idempotency

Broadcasting

Routing

প্রশ্ন 4: Reconnect-এর পর Missed Event Recover করতে কী দরকার?

শুধু InMemoryChannelLayer

Permanent Event History

শুধু Browser Console

প্রশ্ন 5: Django Channels-এর Redis Channel Layer কি Permanent Event Storage?

হ্যাঁ

না

Submit Quiz

## 15. Official Documentation

- [Channels – Consumers](https://channels.readthedocs.io/en/stable/topics/consumers.html?utm_source=chatgpt.com)
    
- [Channels – Channel Layers](https://channels.readthedocs.io/en/stable/topics/channel_layers.html?utm_source=chatgpt.com)
    
- [Channels – Security](https://channels.readthedocs.io/en/stable/topics/security.html?utm_source=chatgpt.com)
    
- [MDN – WebSocket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket?utm_source=chatgpt.com)
    

## পরবর্তী ধাপ: Complete Real-time E-commerce Dashboard Project

এখন পর্যন্ত আমরা Django Channels-এর গুরুত্বপূর্ণ Theory এবং Architecture শিখেছি।

পরবর্তী ধাপে সবকিছু একত্র করে একটি বাস্তব Project তৈরি করতে পারি:

[Remos eCommerce Admin Dashboard Figma Template by themesflat | ThemeForest](https://images.openai.com/static-rsc-4/skYl8sPFjfO3lgIGzj2JnneJXv61n4sfJAhW7C1MGpQSoailC03VNWplyB-gLX-8YBzo6ju_3MgD4IAb5Bys7hdEp2a7pLBbhQ9CWO5oRDTHlKlU3zDLiWNOn5JPQDWybhj68mnp-noz3SAmHo0V5aXh-z-HmdNHe_8r6g6y0qM?purpose=inline)

[themeforest.net](https://themeforest.net/item/remos-ecommerce-admin-dashboard-figma-templat/49673102?utm_source=chatgpt.com)

Project Features

- Live Order Notifications
    
- Real-time Order Status
    
- Customer Delivery Tracking
    
- Admin Notification System
    
- WebSocket Reconnection
    
- Redis Channel Layer
    
- Authentication ও Authorization
    
- Message ACK এবং Event Recovery
    
- Docker ও Daphne Deployment
    

এটাই হবে আমাদের Django Channels Learning Series-এর Practical Capstone Project।

---
# Complete Real-time E-commerce Dashboard Project

এবার আমরা আগের Django Channels-এর সব Topics একসঙ্গে ব্যবহার করে একটি বাস্তব Project তৈরি করব।

আমাদের লক্ষ্য শুধু WebSocket Connect করা নয়—একটি Real-time E-commerce Dashboard তৈরি করা, যেখানে Customer ও Admin-এর মধ্যে Live Communication হবে।

[Online Store Builder in UAE | Create Your Ecommerce Website | Storexio](https://images.openai.com/static-rsc-4/tOw9CMs5wKD2_s_C7OXb64RNJnkhltj04iGQ33me4bfB5cXt23zhQHjNKz0b5YLviLFOKMYY-whNoIFFLXTMfo3nD0bTClWq5hrlOWBY1JBhcX9DykwR8URhnRWHjqSySL-iR1OojiGFUuFsmvnutXmZEk4WnrcmcKDSCCYEB1A?purpose=inline)

[storexio.ae](https://storexio.ae/?utm_source=chatgpt.com)

## E-commerce Live Dashboard

Live Orders

নতুন Order সঙ্গে সঙ্গে দেখা যাবে

Notifications

Real-time Notification

Order Tracking

Live Delivery Status

Secure WebSocket

Authentication ও Permission

## 1. Project Features

আমরা নিচের Features তৈরি করব:

|Feature|Description|
|---|---|
|User Authentication|Login ও Logout|
|Order Management|Order Create ও Update|
|Live Notifications|Admin-কে Instant Notification|
|Live Order Tracking|Customer Status দেখতে পারবে|
|WebSocket|Real-time Communication|
|Redis|Channel Layer|
|Message ACK|Message Receipt Confirmation|
|Reconnection|Connection হারালে পুনরায় Connect|
|Event History|পুরোনো Event Recover|
|Security|User Permission Check|
|Testing|WebSocket Automated Test|
|Deployment|Daphne, Redis ও Nginx|

## 2. Technology Stack

আমরা ব্যবহার করব:

|Technology|ব্যবহার|
|---|---|
|Python|Backend Language|
|Django|Backend Framework|
|Django Channels|WebSocket|
|Redis|Channel Layer|
|PostgreSQL|Database|
|JavaScript|Frontend|
|Daphne|ASGI Server|
|Docker|Containerization|
|Nginx|Reverse Proxy|

## 3. Complete Architecture

[Scaling Django Websockets with Channels and Daphne: Building Real-Time Apps That Don’t Break Under Load | by Hash Block | Medium](https://images.openai.com/static-rsc-4/N9JeUZ5AeZmcXBi0ewqej1GOlqAFfs9YN9tMfB-cZ8cnFgDgzYNsL12XFk2GF9cF6W-LFwqC6XGGR_rB3IaQTo7MzyUXkkSuF8JNYyoz18jXjNK9EJhwv9QuZIqmaQbyRhDY4RilxvwX-Gh0iuozDxfpGorYLYLWh3aNG4hsBjU?purpose=inline)

[medium.com](https://medium.com/%40connect.hashblock/scaling-django-websockets-with-channels-and-daphne-building-real-time-apps-that-dont-break-under-753d0ebaa91a?utm_source=chatgpt.com)

```
                    CUSTOMERS
                        |
                        v
                 E-COMMERCE WEBSITE
                        |
                 HTTP / WebSocket
                        |
                        v
                    NGINX
                        |
                        v
                 LOAD BALANCER
                        |
              ---------------------
              |         |         |
              v         v         v
           Daphne 1  Daphne 2  Daphne 3
              |         |         |
              ---------+----------
                        |
                        v
                 DJANGO CHANNELS
                        |
             -----------------------
             |          |          |
             v          v          v
           REDIS    POSTGRESQL   CELERY
          Channel    Database    Worker
           Layer
             |
             v
       REAL-TIME EVENTS
             |
             v
       ADMIN DASHBOARD
```

## 4. Project Folder Structure

আমাদের Project-এর নাম হবে `ecommerce_dashboard`।

```
ecommerce_dashboard/
│
├── manage.py
├── requirements.txt
├── docker-compose.yml
├── Dockerfile
│
├── config/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── accounts/
│   ├── models.py
│   ├── views.py
│   └── urls.py
│
├── orders/
│   ├── models.py
│   ├── consumers.py
│   ├── routing.py
│   ├── services.py
│   ├── views.py
│   ├── urls.py
│   └── tests.py
│
├── notifications/
│   ├── consumers.py
│   └── routing.py
│
├── templates/
│   ├── base.html
│   ├── dashboard.html
│   └── order_tracking.html
│
└── static/
    └── js/
        ├── websocket.js
        └── dashboard.js
```

প্রতিটি App-এর দায়িত্ব:

- `accounts`: User ও Authentication।
    
- `orders`: Order Management এবং Order Tracking।
    
- `notifications`: Live Notifications।
    
- `config`: Django ও ASGI Configuration।
    

## 5. Project Setup

প্রথমে Virtual Environment তৈরি করো।

```
mkdir ecommerce_dashboard

cd ecommerce_dashboard

python -m venv venv
```

Activate করো।

Windows:

```
venv\Scripts\activate
```

Linux / macOS:

```
source venv/bin/activate
```

এবার Package Install করো।

`requirements.txt`

```
Django
channels
channels-redis
daphne
psycopg[binary]
```

Install:

```
pip install -r requirements.txt
```

Django Project তৈরি করো:

```
django-admin startproject config .
```

Apps তৈরি করো:

```
python manage.py startapp accounts
python manage.py startapp orders
python manage.py startapp notifications
```

## 6. Django Settings Configure করা

`config/settings.py`

প্রথমে Installed Apps Configure করো:

```
INSTALLED_APPS = [
    "daphne",

    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",

    "channels",

    "accounts",
    "orders",
    "notifications",
]
```

ASGI Application:

```
ASGI_APPLICATION = "config.asgi.application"
```

Redis Channel Layer:

```
CHANNEL_LAYERS = {
    "default": {
        "BACKEND": "channels_redis.core.RedisChannelLayer",
        "CONFIG": {
            "hosts": [
                "redis://127.0.0.1:6379/0"
            ],
        },
    },
}
```

Development-এ Redis চালু থাকতে হবে।

## 7. Order Model তৈরি করা

এখন আমাদের Order-এর Database Structure তৈরি করতে হবে।

`orders/models.py`

```
from django.db import models
from django.contrib.auth.models import User
import uuid


class Order(models.Model):

    STATUS_CHOICES = [
        ("pending", "Pending"),
        ("confirmed", "Confirmed"),
        ("processing", "Processing"),
        ("shipped", "Shipped"),
        ("delivered", "Delivered"),
        ("cancelled", "Cancelled"),
    ]

    customer = models.ForeignKey(
        User,
        on_delete=models.CASCADE,
        related_name="orders"
    )

    total_amount = models.DecimalField(
        max_digits=10,
        decimal_places=2
    )

    status = models.CharField(
        max_length=20,
        choices=STATUS_CHOICES,
        default="pending"
    )

    created_at = models.DateTimeField(
        auto_now_add=True
    )

    updated_at = models.DateTimeField(
        auto_now=True
    )

    def __str__(self):
        return f"Order #{self.id}"
```

এবার Order Event Model তৈরি করব। এটি Event History রাখবে।

```
class OrderEvent(models.Model):

    event_id = models.UUIDField(
        default=uuid.uuid4,
        unique=True,
        editable=False
    )

    order = models.ForeignKey(
        Order,
        on_delete=models.CASCADE,
        related_name="events"
    )

    status = models.CharField(
        max_length=20
    )

    created_at = models.DateTimeField(
        auto_now_add=True
    )

    class Meta:
        ordering = ["id"]
```

এখানে:

- `Order` = মূল Order Data।
    
- `OrderEvent` = Order-এর প্রতিটি Status Change-এর History।
    
- `event_id` = প্রতিটি Event-এর Unique Identifier।
    

Migration চালাও:

```
python manage.py makemigrations
python manage.py migrate
```

## 8. WebSocket Routing তৈরি করা

`orders/routing.py`

```
from django.urls import re_path

from .consumers import OrderConsumer


websocket_urlpatterns = [

    re_path(
        r"ws/orders/(?P<order_id>\d+)/$",
        OrderConsumer.as_asgi()
    ),

]
```

এখন WebSocket URL হবে:

```
ws://localhost:8000/ws/orders/1/
```

Production-এ:

```
wss://example.com/ws/orders/1/
```

## 9. Order Consumer তৈরি করা

এটি আমাদের Project-এর সবচেয়ে গুরুত্বপূর্ণ অংশ।

`orders/consumers.py`

```
from channels.generic.websocket import AsyncJsonWebsocketConsumer
from channels.db import database_sync_to_async

from .models import Order, OrderEvent


class OrderConsumer(AsyncJsonWebsocketConsumer):

    async def connect(self):

        self.user = self.scope["user"]

        # Authentication check
        if not self.user.is_authenticated:
            await self.close(code=4401)
            return

        self.order_id = self.scope[
            "url_route"
        ]["kwargs"]["order_id"]

        # Order permission check
        allowed = await self.has_order_access()

        if not allowed:
            await self.close(code=4403)
            return

        self.group_name = f"order_{self.order_id}"

        await self.channel_layer.group_add(
            self.group_name,
            self.channel_name
        )

        await self.accept()

        await self.send_json({
            "type": "connection_established",
            "message": "Connected successfully"
        })

    @database_sync_to_async
    def has_order_access(self):

        return Order.objects.filter(
            id=self.order_id
        ).filter(
            customer=self.user
        ).exists() or self.user.is_staff

    async def receive_json(self, content):

        message_type = content.get("type")

        # Heartbeat
        if message_type == "heartbeat":

            await self.send_json({
                "type": "heartbeat_ack"
            })

            return

        # ACK
        if message_type == "ack":

            event_id = content.get("event_id")

            await self.send_json({
                "type": "ack_received",
                "event_id": event_id
            })

            return

        await self.send_json({
            "type": "error",
            "message": "Unsupported message type"
        })

    async def order_update(self, event):

        await self.send_json({
            "type": "order_update",
            "event_id": event["event_id"],
            "order_id": self.order_id,
            "status": event["status"]
        })

    async def disconnect(self, close_code):

        if hasattr(self, "group_name"):

            await self.channel_layer.group_discard(
                self.group_name,
                self.channel_name
            )
```

এই Consumer কী করছে?

1. User Authenticated কি না যাচাই করছে।
    
2. User নির্দিষ্ট Order দেখতে পারে কি না যাচাই করছে।
    
3. Order-এর Group-এ Join করছে।
    
4. Heartbeat Message Handle করছে।
    
5. ACK Message গ্রহণ করছে।
    
6. Order Update Client-কে পাঠাচ্ছে।
    
7. Disconnect হলে Group থেকে বের হচ্ছে।
    

এখানে ACK শুধু গ্রহণ করা হচ্ছে; এটি এখনো Permanent Delivery Confirmation নয়। সেটি পরের ধাপে উন্নত করব।

## 10. ASGI Configuration

`config/asgi.py`

```
import os

os.environ.setdefault(
    "DJANGO_SETTINGS_MODULE",
    "config.settings"
)

from django.core.asgi import get_asgi_application

django_asgi_app = get_asgi_application()

from channels.auth import AuthMiddlewareStack
from channels.routing import (
    ProtocolTypeRouter,
    URLRouter
)
from channels.security.websocket import (
    AllowedHostsOriginValidator
)

import orders.routing


application = ProtocolTypeRouter({

    "http": django_asgi_app,

    "websocket": AllowedHostsOriginValidator(

        AuthMiddlewareStack(

            URLRouter(
                orders.routing.websocket_urlpatterns
            )

        )

    ),

})
```

এখানে:

- HTTP Request Django Handle করবে।
    
- WebSocket Request Channels Handle করবে।
    
- `AuthMiddlewareStack` User Authentication করবে।
    
- `AllowedHostsOriginValidator` Origin Validation করবে।
    

## 11. Order Update Service তৈরি করা

এবার Admin যখন Order Status Update করবে, তখন Customer-এর Browser-এ Notification পাঠাতে হবে।

`orders/services.py`

```
from asgiref.sync import async_to_sync
from channels.layers import get_channel_layer

from django.db import transaction

from .models import OrderEvent


def publish_order_update(order_id, event_id, status):

    channel_layer = get_channel_layer()

    async_to_sync(channel_layer.group_send)(
        f"order_{order_id}",
        {
            "type": "order_update",
            "event_id": str(event_id),
            "status": status
        }
    )


def create_order_event(order, new_status):

    event = OrderEvent.objects.create(
        order=order,
        status=new_status
    )

    transaction.on_commit(
        lambda: publish_order_update(
            order.id,
            event.event_id,
            new_status
        )
    )

    return event
```

এখানে গুরুত্বপূর্ণ বিষয় হলো `transaction.on_commit()`।

Database Transaction সফল হওয়ার পরেই WebSocket Notification পাঠানো হবে।

## 12. Frontend WebSocket তৈরি করা

এবার Customer-এর Browser WebSocket-এর সঙ্গে Connect হবে।

`static/js/websocket.js`

```
let socket = null;

let reconnectAttempts = 0;

const maxReconnectAttempts = 10;

let reconnectTimer = null;

function connectOrderSocket(orderId) {

    const protocol =
        window.location.protocol === "https:"
        ? "wss:"
        : "ws:";

    const url =
        `${protocol}//${window.location.host}` +
        `/ws/orders/${orderId}/`;

    socket = new WebSocket(url);

    socket.onopen = function () {

        console.log("WebSocket Connected");

        reconnectAttempts = 0;

        startHeartbeat();
    };

    socket.onmessage = function (event) {

        const data = JSON.parse(event.data);

        handleWebSocketMessage(data);
    };

    socket.onclose = function () {

        stopHeartbeat();

        console.log("WebSocket Disconnected");

        reconnectWebSocket(orderId);
    };

    socket.onerror = function (error) {

        console.error("WebSocket Error", error);
    };
}
```

এখন Message Handle করব।

```
function handleWebSocketMessage(data) {

    if (data.type === "connection_established") {

        console.log(data.message);

        return;
    }

    if (data.type === "heartbeat_ack") {

        return;
    }

    if (data.type === "order_update") {

        updateOrderStatus(data.status);

        socket.send(JSON.stringify({

            type: "ack",

            event_id: data.event_id

        }));

    }

}
```

Status Update Function:

```
function updateOrderStatus(status) {

    const element = document.getElementById(
        "order-status"
    );

    if (element) {

        element.textContent = status;

    }

}
```

Heartbeat:

```
let heartbeatTimer = null;

function startHeartbeat() {

    stopHeartbeat();

    heartbeatTimer = setInterval(() => {

        if (
            socket &&
            socket.readyState === WebSocket.OPEN
        ) {

            socket.send(JSON.stringify({
                type: "heartbeat"
            }));

        }

    }, 30000);

}

function stopHeartbeat() {

    if (heartbeatTimer) {

        clearInterval(heartbeatTimer);

        heartbeatTimer = null;
    }

}
```

Reconnection:

```
function reconnectWebSocket(orderId) {

    if (reconnectAttempts >= maxReconnectAttempts) {
        return;
    }

    if (reconnectTimer) {
        return;
    }

    const delay = Math.min(
        1000 * (2 ** reconnectAttempts),
        30000
    );

    const jitter = Math.random() * 1000;

    reconnectAttempts++;

    reconnectTimer = setTimeout(() => {

        reconnectTimer = null;

        connectOrderSocket(orderId);

    }, delay + jitter);

}
```

শেষে Connect করো:

```
connectOrderSocket(1);
```

এখানে `1` হলো Order ID। বাস্তবে এটি Django Template থেকে Dynamicভাবে পাঠাবে।

## 13. Dashboard HTML

`templates/order_tracking.html`

```
<!DOCTYPE html>
<html>
<head>
    <title>Order Tracking</title>
</head>

<body>

    <h1>Order Tracking</h1>

    <h3>
        Order Status:
        <span id="order-status">
            Waiting...
        </span>
    </h3>

    <script src="/static/js/websocket.js"></script>

</body>
</html>
```

এটি একটি Basic UI। পরে Bootstrap বা React দিয়ে সুন্দর Dashboard তৈরি করা যাবে।

## 14. Redis চালু করা

Docker ব্যবহার করে Redis চালাতে পারো:

```
docker run -d \
  --name ecommerce-redis \
  -p 6379:6379 \
  redis:7
```

Redis Check:

```
docker exec -it ecommerce-redis redis-cli ping
```

Expected Output:

```
PONG
```

## 15. Project Run করা

প্রথম Terminal-এ Django Server:

```
python manage.py runserver
```

Development-এর জন্য Daphne-এর পরিবর্তে `runserver` ব্যবহার করতে চাইলে Channels-এর Development Server Integration-এর জন্য `daphne` app `INSTALLED_APPS`-এ থাকা প্রয়োজন।

অথবা সরাসরি Daphne চালাতে পারো:

```
daphne -b 127.0.0.1 -p 8000 config.asgi:application
```

এখন Browser-এ:

```
http://localhost:8000/
```

WebSocket URL:

```
ws://localhost:8000/ws/orders/1/
```

## 16. Project Testing Plan

প্রথমে নিচের Testগুলো করবে:

|Test|Expected Result|
|---|---|
|Anonymous User Connect|Connection Reject|
|Customer নিজের Order Connect|Connection Allow|
|অন্য Customer-এর Order|Connection Reject|
|Order Status Update|Live Message|
|Heartbeat|ACK Response|
|Disconnect|Group থেকে Remove|
|Redis বন্ধ|Channel Layer Error|
|Reconnect|নতুন Connection Establish|

গুরুত্বপূর্ণ: এখন পর্যন্ত আমরা Project-এর মূল WebSocket Foundation তৈরি করেছি। Event History Model আছে, কিন্তু Reconnect-এর পর Missed Event Replay, Persistent ACK Tracking, Admin Notification Group এবং Automated Tests এখনো Implement করা হয়নি। এগুলো পরের Development Phase-এ যুক্ত হবে।

## 17. পরবর্তী Development Phases

## Project Roadmap

1. Foundation
    
    Phase 1 – Core Backend
    
    Django Setup, Models, ASGI, Redis, Consumer ও Basic WebSocket।
    
2. Phase 2 – Order Management
    
    Order Create, Update, Admin API ও Customer Tracking।
    
3. Phase 3 – Notifications
    
    Admin Notification, Group Broadcasting ও Live Dashboard।
    
4. Phase 4 – Reliability
    
    ACK Persistence, Event Replay, Idempotency ও Reconnection।
    
5. Phase 5 – Security
    
    Authentication, Authorization, Origin Validation ও Rate Limiting।
    
6. Phase 6 – Testing
    
    WebsocketCommunicator, Integration Tests ও Failure Tests।
    
7. Phase 7 – Deployment
    
    Docker, Multiple Daphne, Redis, Nginx ও Production Deployment।
    

## 18. এখন তোমার প্রথম কাজ

প্রথমে Phase 1-এর Setup সম্পন্ন করো।

Setup Checklist

Completed

0/6

Virtual Environment তৈরি করেছি

Django ও Channels Install করেছি

Django Project ও তিনটি App তৈরি করেছি

Redis চালু করেছি

Order Model তৈরি করেছি

ASGI ও WebSocket Routing Configure করেছি

তোমার প্রথম লক্ষ্য: Django Server এবং Redis চালু করে একটি Authenticated WebSocket Connection সফল করা।

এরপর আমরা Phase 2-তে Order API, Admin Dashboard এবং Customer-এর Live Order Tracking সম্পূর্ণ করব।

---
# Phase 2 – Order API, Admin Dashboard ও Customer Live Order Tracking

এই Phase-এ আমরা Phase 1-এর Django Channels Project-কে একটি ব্যবহারযোগ্য E-commerce Order System-এ রূপ দেব।

এবার তিনটি প্রধান অংশ তৈরি করব:

1. Order API: Customer Order তৈরি ও নিজের Order দেখতে পারবে।
    
2. Admin Dashboard: Admin সব Order দেখতে এবং Status পরিবর্তন করতে পারবে।
    
3. Live Order Tracking: Admin Status পরিবর্তন করলেই Customer-এর Browser-এ WebSocket দিয়ে সঙ্গে সঙ্গে Update পৌঁছাবে।
    

আমাদের Expected Workflow

1. Customer Order তৈরি করবে।
    
2. Order Database-এ Save হবে।
    
3. Admin Dashboard-এ নতুন Order দেখা যাবে।
    
4. Admin Order Status পরিবর্তন করবে।
    
5. Backend Database-এ নতুন Status Save করবে।
    
6. Redis Channel Layer দিয়ে Customer-কে Event পাঠাবে।
    
7. Customer-এর Dashboard Live Update হবে।
    

## 1. Phase 2-এর Project Structure

আগের Project-এর মধ্যে নিচের ফাইলগুলো তৈরি বা Update করব:

```
ecommerce_dashboard/
│
├── config/
│   ├── urls.py
│   └── settings.py
│
├── orders/
│   ├── models.py
│   ├── views.py
│   ├── services.py
│   ├── urls.py
│   ├── consumers.py
│   └── routing.py
│
├── templates/
│   ├── admin_dashboard.html
│   └── order_tracking.html
│
└── static/
    └── js/
        ├── admin_dashboard.js
        └── order_tracking.js
```

আমরা আগের Phase-এর `Order`, `OrderEvent` Model এবং `OrderConsumer` ব্যবহার করব।

## 2. Order API তৈরি করা

প্রথমে API-তে কী কী Endpoint থাকবে তা দেখে নিই।

|Method|Endpoint|কাজ|
|---|---|---|
|POST|`/api/orders/`|নতুন Order তৈরি|
|GET|`/api/orders/`|নিজের Order List|
|GET|`/api/orders/<id>/`|নির্দিষ্ট Order দেখা|
|POST|`/api/orders/<id>/status/`|Admin Status Update|

এখানে Customer শুধু নিজের Order দেখতে পারবে। Admin Status Update করতে পারবে।

### `orders/services.py`

আগের Service-টি Update করব। Database Update এবং Event Creation একই Transaction-এর মধ্যে থাকবে।

```
from django.db import transaction
from asgiref.sync import async_to_sync
from channels.layers import get_channel_layer

from .models import Order, OrderEvent


@transaction.atomic
def update_order_status(order_id, new_status):

    order = Order.objects.select_for_update().get(
        id=order_id
    )

    if order.status == new_status:
        return order, None

    order.status = new_status
    order.save(update_fields=["status", "updated_at"])

    event = OrderEvent.objects.create(
        order=order,
        status=new_status
    )

    transaction.on_commit(
        lambda: publish_order_update(
            order.id,
            event.event_id,
            new_status
        )
    )

    return order, event


def publish_order_update(order_id, event_id, status):

    channel_layer = get_channel_layer()

    async_to_sync(channel_layer.group_send)(
        f"order_{order_id}",
        {
            "type": "order_update",
            "event_id": str(event_id),
            "status": status
        }
    )
```

এখানে কী হচ্ছে?

- `select_for_update()` একই Order-এ concurrent update নিয়ন্ত্রণে সাহায্য করে।
    
- Order Status পরিবর্তন হচ্ছে।
    
- `OrderEvent`-এ History তৈরি হচ্ছে।
    
- Transaction Commit হওয়ার পর WebSocket Event পাঠানো হচ্ছে।
    

অর্থাৎ Database Update ব্যর্থ হলে Notification পাঠানো হবে না।

## 3. Order API Views

এখন `orders/views.py` তৈরি করব।

এখানে Django-এর built-in `JsonResponse` ব্যবহার করছি। তাই আলাদা Django REST Framework Install করার প্রয়োজন নেই।

### 3.1 Customer-এর Order List ও Create API

`orders/views.py`

```
import json

from decimal import Decimal, InvalidOperation

from django.http import JsonResponse
from django.views.decorators.http import require_http_methods
from django.contrib.auth.decorators import login_required
from django.views.decorators.csrf import csrf_protect

from .models import Order
```

নতুন Order তৈরি:

```
@login_required
@csrf_protect
@require_http_methods(["POST"])
def create_order(request):

    try:
        data = json.loads(request.body)

        amount = Decimal(str(data.get("total_amount")))

        if not amount.is_finite() or amount <= 0:
            return JsonResponse(
                {"error": "Invalid order amount"},
                status=400
            )

    except (json.JSONDecodeError, InvalidOperation,
            TypeError, ValueError):
        return JsonResponse(
            {"error": "Invalid request data"},
            status=400
        )

    order = Order.objects.create(
        customer=request.user,
        total_amount=amount,
        status="pending"
    )

    return JsonResponse({
        "message": "Order created successfully",
        "order": {
            "id": order.id,
            "total_amount": str(order.total_amount),
            "status": order.status
        }
    }, status=201)
```

এখানে Customer-এর ID Request থেকে নেওয়া হচ্ছে না। `request.user` থেকে নেওয়া হচ্ছে। এতে অন্য User-এর নামে Order তৈরি করার সুযোগ কমে।

Demo limitation

এই উদাহরণে Customer শুধু `total_amount` পাঠাচ্ছে। বাস্তব E-commerce-এ Server-কে Cart ও Product Price যাচাই করে মোট মূল্য হিসাব করতে হবে। Browser থেকে পাঠানো Price-কে বিশ্বাস করা যাবে না।

### 3.2 Customer-এর Order List API

একজন Customer শুধু নিজের Order দেখতে পারবে।

```
@login_required
@require_http_methods(["GET"])
def order_list(request):

    orders = Order.objects.filter(
        customer=request.user
    ).order_by("-created_at")

    results = []

    for order in orders:

        results.append({
            "id": order.id,
            "total_amount": str(order.total_amount),
            "status": order.status,
            "created_at": order.created_at.isoformat()
        })

    return JsonResponse({
        "orders": results
    })
```

### 3.3 নির্দিষ্ট Order Details API

```
@login_required
@require_http_methods(["GET"])
def order_detail(request, order_id):

    order = Order.objects.filter(
        id=order_id
    ).filter(
        customer=request.user
    ).first()

    if order is None and request.user.is_staff:
        order = Order.objects.filter(
            id=order_id
        ).first()

    if order is None:
        return JsonResponse(
            {"error": "Order not found"},
            status=404
        )

    return JsonResponse({
        "id": order.id,
        "total_amount": str(order.total_amount),
        "status": order.status,
        "created_at": order.created_at.isoformat()
    })
```

এখানে অন্য Customer-এর Order ID অনুমান করলেও তার Order Details পাওয়া যাবে না।

### 3.4 Admin Status Update API

```
from django.views.decorators.http import require_POST
from django.contrib.admin.views.decorators import staff_member_required

from .services import update_order_status
```

```
@login_required
@staff_member_required
@csrf_protect
@require_POST
def update_status(request, order_id):

    try:
        data = json.loads(request.body)
        new_status = data.get("status")

    except (json.JSONDecodeError, AttributeError):
        return JsonResponse(
            {"error": "Invalid JSON"},
            status=400
        )

    valid_statuses = dict(Order.STATUS_CHOICES)

    if new_status not in valid_statuses:
        return JsonResponse(
            {"error": "Invalid status"},
            status=400
        )

    try:
        order, event = update_order_status(
            order_id,
            new_status
        )

    except Order.DoesNotExist:
        return JsonResponse(
            {"error": "Order not found"},
            status=404
        )

    return JsonResponse({
        "message": "Order updated successfully",
        "order_id": order.id,
        "status": order.status,
        "event_id": str(event.event_id) if event else None
    })
```

`staff_member_required` নিশ্চিত করে যে শুধু Staff/Admin এই Endpoint ব্যবহার করতে পারবে।

## 4. API URL Configure করা

`orders/urls.py`

```
from django.urls import path

from . import views

urlpatterns = [

    path(
        "",
        views.order_list,
        name="order-list"
    ),

    path(
        "create/",
        views.create_order,
        name="create-order"
    ),

    path(
        "<int:order_id>/",
        views.order_detail,
        name="order-detail"
    ),

    path(
        "<int:order_id>/status/",
        views.update_status,
        name="update-order-status"
    ),

]
```

`config/urls.py`

```
from django.contrib import admin
from django.urls import path, include

from orders import page_views

urlpatterns = [

    path("admin/", admin.site.urls),

    path("api/orders/", include("orders.urls")),

    path(
        "dashboard/",
        page_views.admin_dashboard,
        name="admin-dashboard"
    ),

    path(
        "orders/<int:order_id>/track/",
        page_views.order_tracking,
        name="order-tracking"
    ),

]
```

এখন Page View তৈরি করতে হবে।

## 5. Admin Dashboard ও Customer Tracking Views

`orders/page_views.py`

```
from django.shortcuts import render, get_object_or_404
from django.contrib.admin.views.decorators import staff_member_required
from django.contrib.auth.decorators import login_required

from .models import Order


@staff_member_required
def admin_dashboard(request):

    return render(
        request,
        "admin_dashboard.html"
    )


@login_required
def order_tracking(request, order_id):

    order = get_object_or_404(
        Order,
        id=order_id
    )

    if (
        order.customer_id != request.user.id
        and not request.user.is_staff
    ):
        from django.http import HttpResponseForbidden
        return HttpResponseForbidden("Access denied")

    return render(
        request,
        "order_tracking.html",
        {"order": order}
    )
```

এখানে Page Load করার আগেই Permission Check হচ্ছে। শুধু Frontend-এ Button Hide করলেই Security নিশ্চিত হয় না।

## 6. Admin Dashboard তৈরি করা

এখন Admin Dashboard-এ Order List দেখাব।

[E-Commerce - Order Management by Filllo Design Agency on Dribbble](https://images.openai.com/static-rsc-4/Y5QofeiVjwoZ8yWODOrFVG9mkGGzC81WCs7cU0nYtDsDoj5oRFYB-QlOZJ4b4JUyY4Mw7u1XqSvs3c452zSf212RSZhJpXVbDU0H6-1ItleTa7z9PvGSF2AahDfqkdT07FyS37MH5KYz07EGDFWomnH7n_HQiMfkg2NEG3A4Qv0?purpose=inline)

[dribbble.com](https://dribbble.com/shots/23950346-E-Commerce-Order-Management?utm_source=chatgpt.com)

`templates/admin_dashboard.html`

```
<!DOCTYPE html>
<html>
<head>
    <title>Admin Dashboard</title>
</head>

<body>

    <h1>E-commerce Admin Dashboard</h1>

    {% csrf_token %}

    <h2>Orders</h2>

    <button onclick="loadOrders()">
        Refresh Orders
    </button>

    <table border="1" cellpadding="10">

        <thead>
            <tr>
                <th>Order ID</th>
                <th>Customer</th>
                <th>Amount</th>
                <th>Status</th>
                <th>Action</th>
            </tr>
        </thead>

        <tbody id="orders-table">
        </tbody>

    </table>

    <script src="/static/js/admin_dashboard.js"></script>

</body>
</html>
```

এখন JavaScript দিয়ে API থেকে Order Load করব।

`static/js/admin_dashboard.js`

```
const csrfToken = document.querySelector(
    "[name=csrfmiddlewaretoken]"
).value;


async function loadOrders() {

    const response = await fetch("/api/orders/");

    if (!response.ok) {
        alert("Could not load orders");
        return;
    }

    const data = await response.json();

    const table = document.getElementById(
        "orders-table"
    );

    table.replaceChildren();

    data.orders.forEach(order => {

        const row = document.createElement("tr");

        const values = [
            order.id,
            order.total_amount,
            order.status
        ];

        const customerCell = document.createElement("td");
        customerCell.textContent = "Customer order";

        values.forEach(value => {
            const cell = document.createElement("td");
            cell.textContent = value;
            row.appendChild(cell);
        });

        row.insertBefore(customerCell, row.children[1]);

        const actionCell = document.createElement("td");

        const select = document.createElement("select");

        [
            "pending",
            "confirmed",
            "processing",
            "shipped",
            "delivered",
            "cancelled"
        ].forEach(status => {

            const option = document.createElement("option");

            option.value = status;
            option.textContent = status;
            option.selected = status === order.status;

            select.appendChild(option);
        });

        const button = document.createElement("button");

        button.textContent = "Update";

        button.addEventListener("click", () => {
            updateOrderStatus(order.id, select.value);
        });

        actionCell.append(select, button);

        row.appendChild(actionCell);

        table.appendChild(row);

    });

}


async function updateOrderStatus(orderId, status) {

    const response = await fetch(
        `/api/orders/${orderId}/status/`,
        {
            method: "POST",

            headers: {
                "Content-Type": "application/json",
                "X-CSRFToken": csrfToken
            },

            body: JSON.stringify({
                status: status
            })
        }
    );

    const data = await response.json();

    if (!response.ok) {
        alert(data.error || "Update failed");
        return;
    }

    alert("Order updated successfully");

    loadOrders();
}


loadOrders();
```

একটি গুরুত্বপূর্ণ বিষয়: এই API-এর `/api/orders/` Endpoint Customer-এর নিজের Order List ফেরত দেয়। Admin Dashboard-এর জন্য আমাদের আলাদা Admin List Endpoint দরকার। সেটি এখন যোগ করি।

### Admin-এর জন্য আলাদা Order List API

`orders/views.py`-এ যোগ করো:

```
@login_required
@staff_member_required
@require_http_methods(["GET"])
def admin_order_list(request):

    orders = Order.objects.select_related(
        "customer"
    ).order_by("-created_at")

    results = []

    for order in orders:

        results.append({
            "id": order.id,
            "customer": order.customer.username,
            "total_amount": str(order.total_amount),
            "status": order.status,
            "created_at": order.created_at.isoformat()
        })

    return JsonResponse({
        "orders": results
    })
```

`orders/urls.py`-এ যোগ করো:

```
path(
    "admin/",
    views.admin_order_list,
    name="admin-order-list"
),
```

এখন `admin_dashboard.js`-এর প্রথম fetch পরিবর্তন করো:

```
const response = await fetch("/api/orders/admin/");
```

এবং Customer Cell-এর জন্য:

```
const values = [
    order.id,
    order.customer,
    order.total_amount,
    order.status
];
```

এবার Admin সব Customer-এর Order দেখতে পারবে।

## 7. Customer Live Order Tracking

[Order Tracking Page by Torikul islam on Dribbble](https://images.openai.com/static-rsc-4/rai8ORb1VdSIMUFCYFBC1ZRR9szM51dgc8nFkFKQAkx98K6D7NvhoIxhxsTmIIDtOiFHdQrAMF4cqHAveCSMGwfvADzEKBGrretAGI6jlPjFpo8E1m-vA8fljq32P_i63kIz0HRM3hLpByzD6GjlAxwSMEU_LrjMsYBmyzkgc5c?purpose=inline)

[dribbble.com](https://dribbble.com/shots/22835101-Order-Tracking-Page?utm_source=chatgpt.com)

Customer যখন Tracking Page খুলবে, তখন Order Status দেখাবে। Admin Status Update করলে WebSocket-এর মাধ্যমে Customer-এর Page Update হবে।

`templates/order_tracking.html`

```
<!DOCTYPE html>
<html>
<head>
    <title>Live Order Tracking</title>
</head>

<body>

    <h1>Order Tracking</h1>

    <p>
        Order ID:
        <strong>{{ order.id }}</strong>
    </p>

    <p>
        Total:
        {{ order.total_amount }}
    </p>

    <h2>
        Current Status:
        <span id="order-status">
            {{ order.status }}
        </span>
    </h2>

    <p id="connection-status">
        Connecting...
    </p>

    {% csrf_token %}

    <script>
        const orderId = {{ order.id }};
    </script>

    <script src="/static/js/order_tracking.js"></script>

</body>
</html>
```

### 7.1 Customer WebSocket JavaScript

`static/js/order_tracking.js`

```
let socket = null;

let reconnectAttempts = 0;

const maxReconnectAttempts = 10;

let reconnectTimer = null;
let heartbeatTimer = null;

let manuallyClosed = false;


function connectWebSocket() {

    const protocol =
        window.location.protocol === "https:"
        ? "wss:"
        : "ws:";

    const url =
        `${protocol}//${window.location.host}` +
        `/ws/orders/${orderId}/`;

    socket = new WebSocket(url);

    socket.onopen = function () {

        reconnectAttempts = 0;

        document.getElementById(
            "connection-status"
        ).textContent = "Connected";

        startHeartbeat();
    };


    socket.onmessage = function (event) {

        const data = JSON.parse(event.data);

        if (data.type === "order_update") {

            document.getElementById(
                "order-status"
            ).textContent = data.status;

            // ACK sent to server
            socket.send(JSON.stringify({
                type: "ack",
                event_id: data.event_id
            }));

        }

        if (data.type === "connection_established") {

            console.log(data.message);

        }

    };


    socket.onclose = function () {

        stopHeartbeat();

        document.getElementById(
            "connection-status"
        ).textContent = "Disconnected";

        if (!manuallyClosed) {
            reconnect();
        }

    };

}


function startHeartbeat() {

    stopHeartbeat();

    heartbeatTimer = setInterval(() => {

        if (socket.readyState === WebSocket.OPEN) {

            socket.send(JSON.stringify({
                type: "heartbeat"
            }));

        }

    }, 30000);

}


function stopHeartbeat() {

    if (heartbeatTimer !== null) {

        clearInterval(heartbeatTimer);

        heartbeatTimer = null;

    }

}


function reconnect() {

    if (reconnectAttempts >= maxReconnectAttempts) {

        document.getElementById(
            "connection-status"
        ).textContent = "Reconnect limit reached";

        return;
    }

    if (reconnectTimer !== null) {
        return;
    }

    const delay = Math.min(
        1000 * (2 ** reconnectAttempts),
        30000
    );

    const jitter = Math.random() * 1000;

    reconnectAttempts++;

    reconnectTimer = setTimeout(() => {

        reconnectTimer = null;

        connectWebSocket();

    }, delay + jitter);

}


window.addEventListener("beforeunload", () => {

    manuallyClosed = true;

    if (reconnectTimer !== null) {
        clearTimeout(reconnectTimer);
    }

    stopHeartbeat();

    if (socket) {
        socket.close();
    }

});


connectWebSocket();
```

এখন Customer-এর Page-এ Status Live Update হবে।

## 8. Admin Dashboard JavaScript-এর Final Version

আগের JavaScript-এ Customer Column-টি আলাদাভাবে Insert করার কারণে Column Duplicate হতে পারে। তাই `static/js/admin_dashboard.js`-এ এই পরিষ্কার Version ব্যবহার করো:

```
const csrfToken = document.querySelector(
    "[name=csrfmiddlewaretoken]"
).value;


async function loadOrders() {

    const response = await fetch("/api/orders/admin/");

    if (!response.ok) {
        alert("Could not load orders");
        return;
    }

    const data = await response.json();

    const table = document.getElementById("orders-table");

    table.replaceChildren();

    data.orders.forEach(order => {

        const row = document.createElement("tr");

        [
            order.id,
            order.customer,
            order.total_amount,
            order.status
        ].forEach(value => {

            const cell = document.createElement("td");

            cell.textContent = value;

            row.appendChild(cell);

        });

        const actionCell = document.createElement("td");

        const select = document.createElement("select");

        const statuses = [
            "pending",
            "confirmed",
            "processing",
            "shipped",
            "delivered",
            "cancelled"
        ];

        statuses.forEach(status => {

            const option = document.createElement("option");

            option.value = status;
            option.textContent = status;
            option.selected = status === order.status;

            select.appendChild(option);

        });

        const button = document.createElement("button");

        button.textContent = "Update";

        button.addEventListener("click", () => {

            updateOrderStatus(order.id, select.value);

        });

        actionCell.append(select, button);

        row.appendChild(actionCell);

        table.appendChild(row);

    });

}


async function updateOrderStatus(orderId, status) {

    const response = await fetch(
        `/api/orders/${orderId}/status/`,
        {
            method: "POST",

            headers: {
                "Content-Type": "application/json",
                "X-CSRFToken": csrfToken
            },

            body: JSON.stringify({
                status: status
            })
        }
    );

    const data = await response.json();

    if (!response.ok) {

        alert(data.error || "Update failed");

        return;
    }

    alert("Order updated successfully");

    loadOrders();

}


loadOrders();
```

এখন Admin Dashboard-এর Table Column হবে:

```
Order ID | Customer | Amount | Status | Action
```

## 9. Customer Order তৈরি করে পরীক্ষা করা

Customer Login করা অবস্থায় Browser Console থেকে:

```
const csrfToken = document.querySelector(
    "[name=csrfmiddlewaretoken]"
).value;

fetch("/api/orders/create/", {

    method: "POST",

    headers: {
        "Content-Type": "application/json",
        "X-CSRFToken": csrfToken
    },

    body: JSON.stringify({
        total_amount: "1500.00"
    })

})
.then(response => response.json())
.then(data => console.log(data));
```

সফল হলে Response এমন হবে:

```
{
    "message": "Order created successfully",
    "order": {
        "id": 1,
        "total_amount": "1500.00",
        "status": "pending"
    }
}
```

এবার Customer-এর Order List দেখতে:

```
GET /api/orders/
```

Admin-এর সব Order দেখতে:

```
GET /api/orders/admin/
```

Admin Status Update করতে:

```
POST /api/orders/1/status/
```

Request Body:

```
{
    "status": "shipped"
}
```

## 10. End-to-End Testing

এবার বাস্তবে পুরো Workflow পরীক্ষা করো।

Manual Testing Scenario

1. Customer Login
    
    Customer Account দিয়ে Login করো।
    
2. Order Create
    
    `/api/orders/create/` ব্যবহার করে Order তৈরি করো।
    
3. Admin Login
    
    Staff Account দিয়ে `/dashboard/` খোলো।
    
4. Customer Tracking
    
    Customer-এর Browser-এ `/orders/1/track/` খোলো।
    
5. Admin Status Update
    
    Admin Dashboard থেকে `pending` পরিবর্তন করে `shipped` করো।
    
6. Live Result
    
    Customer-এর Tracking Page-এ `shipped` দেখা উচিত।
    

Expected Result

Admin Dashboard

# shipped

Order Status Updated

Customer Tracking

# shipped

Live WebSocket Update

## 11. Phase 2-এর গুরুত্বপূর্ণ সীমাবদ্ধতা

এই Phase-এ Customer-এর Live Order Tracking এবং Admin-এর Order Management তৈরি হলো। তবে কয়েকটি বিষয় পরের Phase-এ উন্নত করতে হবে:

- নতুন Order তৈরি হলে Admin Dashboard-এ Live Notification এখনো যুক্ত হয়নি।
    
- ACK শুধু গ্রহণ করা হচ্ছে; Database-এ Delivery Confirmation সংরক্ষণ হচ্ছে না।
    
- WebSocket Reconnect হলে Missed Event Replay এখনো তৈরি হয়নি।
    
- Order-এর Product Items ও Cart Integration এখনো নেই।
    
- Admin Dashboard-এর Order List এখন Manual Refresh-এর ওপর নির্ভর করছে।
    

বাস্তব Production System-এ এগুলো গুরুত্বপূর্ণ।

## 12. Phase 2 Quick Revision

|প্রশ্ন|উত্তর|
|---|---|
|Order তৈরি করে কোন API?|`POST /api/orders/create/`|
|নিজের Order List?|`GET /api/orders/`|
|Admin-এর Order List?|`GET /api/orders/admin/`|
|Status Update করে কে?|Staff/Admin|
|Live Update পাঠায় কে?|Django Channels Consumer|
|Redis-এর কাজ কী?|Channel Layer Message Delivery|
|`transaction.on_commit()` কেন?|Database Commit-এর পর Event পাঠাতে|

## 13. ছোট Quiz

1. Customer-এর Order তৈরি করার সময় User ID কোথা থেকে নেওয়া উচিত?

Request JSON থেকে

request.user থেকে

URL থেকে

2. Admin Order Status Update করার Permission কার থাকা উচিত?

যেকোনো User

শুধু Anonymous User

Staff/Admin

3. Order Update-এর Notification কখন পাঠানো উচিত?

Database Commit হওয়ার পরে

Database Save করার আগেই

Browser Load হওয়ার আগে

4. Customer-এর Browser-এ Live Status Update কোন প্রযুক্তি পাঠায়?

HTML

WebSocket

CSS

Check Answers

## পরবর্তী ধাপ: Phase 3 – Real-time Admin Notifications

পরের Phase-এ আমরা তৈরি করব:

1. Admin Notification Consumer।
    
2. `admins` Group Broadcasting।
    
3. নতুন Order তৈরি হলে Admin-এর Browser-এ Live Notification।
    
4. Dashboard-এ Notification Counter।
    
5. নতুন Order এলে Table Auto Refresh।
    
6. Notification History।
    

Official Documentation:

- [Django Channels Consumers](https://channels.readthedocs.io/en/stable/topics/consumers.html?utm_source=chatgpt.com)
    
- [Django Authentication](https://docs.djangoproject.com/en/stable/topics/auth/?utm_source=chatgpt.com)
    
- [Django Transactions](https://docs.djangoproject.com/en/stable/topics/db/transactions/?utm_source=chatgpt.com)
    

Phase 2-এর মূল লক্ষ্য: Admin Status Update করলে Customer-এর Tracking Page-এ Reload ছাড়াই Status পরিবর্তন হওয়া।

----
# Phase 3 – Real-time Admin Notifications

এই Phase-এ আমরা এমন একটি Notification System তৈরি করব, যেখানে Customer নতুন Order তৈরি করলেই Admin Dashboard-এ কোনো Page Reload ছাড়াই Live Notification দেখা যাবে।

Phase 2-তে আমরা Admin থেকে Customer-এর দিকে WebSocket Update পাঠিয়েছি। এবার উল্টো দিকটিও তৈরি করব:

Phase 3-এর Workflow

Customer

নতুন Order তৈরি করে

Django Backend

Order ও Notification Event Save করে

Redis Channel Layer

admins Group-এ Event Broadcast করে

Admin Dashboard

Live Notification

নতুন Order ও Notification Counter Update হয়

আমরা এই Phase-এ তৈরি করব:

1. Admin Notification Database Model
    
2. Admin Notification WebSocket Consumer
    
3. Admin Group Broadcasting
    
4. নতুন Order তৈরি হলে Automatic Notification
    
5. Live Notification Counter
    
6. Dashboard-এর Order Table Auto Refresh
    
7. Notification History API
    

## 1. Notification Model তৈরি করা

প্রথমে Notification Database-এ সংরক্ষণ করব।

এতে Admin পরে Dashboard খুললেও আগের Notification দেখতে পারবে।

`notifications/models.py`

```
from django.db import models
from django.contrib.auth.models import User


class AdminNotification(models.Model):

    notification_types = [
        ("new_order", "New Order"),
        ("order_update", "Order Update"),
    ]

    recipient = models.ForeignKey(
        User,
        on_delete=models.CASCADE,
        related_name="admin_notifications"
    )

    notification_type = models.CharField(
        max_length=30,
        choices=notification_types
    )

    title = models.CharField(
        max_length=200
    )

    message = models.TextField()

    order_id = models.PositiveIntegerField(
        null=True,
        blank=True
    )

    is_read = models.BooleanField(
        default=False
    )

    created_at = models.DateTimeField(
        auto_now_add=True
    )

    class Meta:
        ordering = ["-created_at"]

    def __str__(self):
        return self.title
```

কেন Database Model ব্যবহার করছি?

ধরো Admin-এর Browser বন্ধ ছিল। সেই সময় ৫টি নতুন Order তৈরি হলো।

শুধু WebSocket ব্যবহার করলে Admin Offline থাকাকালে পাঠানো Live Event মিস হতে পারে। Database-এ Notification রাখলে পরে History API দিয়ে সেগুলো দেখা যাবে।

## 2. Migration চালানো

```
python manage.py makemigrations notifications

python manage.py migrate
```

এখন Notification Table তৈরি হবে।

## 3. Admin Group-এর জন্য Notification Consumer

এবার Admin-এর Browser Redis-এর `admins` Group-এ Connect করবে।

`notifications/consumers.py`

```
from channels.generic.websocket import AsyncJsonWebsocketConsumer


class AdminNotificationConsumer(
    AsyncJsonWebsocketConsumer
):

    async def connect(self):

        self.user = self.scope["user"]

        # Authentication Check
        if not self.user.is_authenticated:
            await self.close(code=4401)
            return

        # Admin Permission Check
        if not self.user.is_staff:
            await self.close(code=4403)
            return

        self.group_name = "admins"

        # Join Admin Group
        await self.channel_layer.group_add(
            self.group_name,
            self.channel_name
        )

        await self.accept()

        await self.send_json({
            "type": "connection_established",
            "message": "Admin notification connected"
        })

    async def new_order_notification(self, event):

        await self.send_json({
            "type": "new_order",
            "notification_id": event["notification_id"],
            "title": event["title"],
            "message": event["message"],
            "order_id": event["order_id"]
        })

    async def order_status_notification(self, event):

        await self.send_json({
            "type": "order_update",
            "notification_id": event["notification_id"],
            "title": event["title"],
            "message": event["message"],
            "order_id": event["order_id"]
        })

    async def disconnect(self, close_code):

        if hasattr(self, "group_name"):

            await self.channel_layer.group_discard(
                self.group_name,
                self.channel_name
            )
```

### এখানে গুরুত্বপূর্ণ বিষয়

```
self.group_name = "admins"
```

সব Staff/Admin এই Group-এ Connect করবে।

আর:

```
await self.channel_layer.group_add(
    self.group_name,
    self.channel_name
)
```

Admin-এর WebSocket Channel-কে Group-এর সঙ্গে যুক্ত করবে।

যখন Backend `admins` Group-এ Event পাঠাবে, তখন Group-এর connected Admin-রা Event পাবে।

Security Note: Group-এর নাম জানা মানেই Group-এ প্রবেশের অনুমতি নয়। Consumer-এর `is_staff` Check অত্যন্ত গুরুত্বপূর্ণ।

## 4. Notification WebSocket Routing

`notifications/routing.py`

```
from django.urls import re_path

from .consumers import AdminNotificationConsumer


websocket_urlpatterns = [

    re_path(
        r"ws/admin/notifications/$",
        AdminNotificationConsumer.as_asgi()
    ),

]
```

এখন Admin WebSocket URL:

```
ws://localhost:8000/ws/admin/notifications/
```

Production-এ:

```
wss://example.com/ws/admin/notifications/
```

### ASGI Routing Update

`config/asgi.py`-তে আগের `URLRouter`-এর মধ্যে দুইটি App-এর Routing যুক্ত করো।

```
import orders.routing
import notifications.routing
```

WebSocket অংশটি হবে:

```
"websocket": AllowedHostsOriginValidator(

    AuthMiddlewareStack(

        URLRouter(
            orders.routing.websocket_urlpatterns
            + notifications.routing.websocket_urlpatterns
        )

    )

),
```

এখন একই ASGI Application Order Tracking এবং Admin Notification—দুটিই Handle করবে।

## 5. Admin Notification Service তৈরি করা

এবার Customer নতুন Order তৈরি করলে Admin-দের Notification তৈরি ও Broadcast করব।

প্রথমে `notifications/models.py`-তে একটি Shared Event ID যোগ করো:

```
import uuid
```

`AdminNotification` Model-এর মধ্যে যোগ করো:

```
event_id = models.UUIDField(
    default=uuid.uuid4,
    editable=False,
    db_index=True
)
```

একই Notification Event-এর জন্য সব Admin-এর Record-এ একই `event_id` থাকবে। এতে Browser-এ Event শনাক্ত করা সহজ হবে।

Migration:

```
python manage.py makemigrations notifications
python manage.py migrate
```

এবার `notifications/services.py` তৈরি করো।

```
from asgiref.sync import async_to_sync
from channels.layers import get_channel_layer
from django.contrib.auth import get_user_model
from django.db import transaction
import uuid

from .models import AdminNotification


User = get_user_model()


def notify_admins_new_order(order):

    admins = User.objects.filter(
        is_staff=True,
        is_active=True
    )

    event_id = uuid.uuid4()

    notifications = [

        AdminNotification(
            recipient=admin,
            event_id=event_id,
            notification_type="new_order",
            title="New Order Received",
            message=f"New order #{order.id} has been placed.",
            order_id=order.id
        )

        for admin in admins

    ]

    if not notifications:
        return

    AdminNotification.objects.bulk_create(
        notifications
    )

    transaction.on_commit(
        lambda: broadcast_new_order(
            event_id,
            order.id
        )
    )


def broadcast_new_order(event_id, order_id):

    channel_layer = get_channel_layer()

    async_to_sync(channel_layer.group_send)(
        "admins",
        {
            "type": "new_order_notification",
            "event_id": str(event_id),
            "title": "New Order Received",
            "message": f"New order #{order_id} has been placed.",
            "order_id": order_id
        }
    )
```

এখানে কী হচ্ছে?

1. সব Active Staff User খুঁজে বের করা হচ্ছে।
    
2. প্রত্যেক Admin-এর জন্য Notification Record তৈরি হচ্ছে।
    
3. Database-এ Record Save হচ্ছে।
    
4. Transaction Commit হলে `admins` Group-এ Event পাঠানো হচ্ছে।
    
5. Connected Admin Browser সঙ্গে সঙ্গে Notification পাবে।
    

একই Event সবার কাছে Broadcast হচ্ছে, কিন্তু Notification History প্রত্যেক Admin-এর জন্য আলাদা রাখা হচ্ছে।

## 6. Order Create API-এর সঙ্গে Notification যুক্ত করা

এখন `orders/views.py`-এর `create_order()` Function Update করো।

প্রথমে Import:

```
from django.db import transaction
from notifications.services import notify_admins_new_order
```

তারপর Function-এ `@transaction.atomic` যোগ করো এবং Order তৈরি হওয়ার পর Notification Service Call করো:

```
@login_required
@csrf_protect
@require_http_methods(["POST"])
@transaction.atomic
def create_order(request):

    try:
        data = json.loads(request.body)

        amount = Decimal(
            str(data.get("total_amount"))
        )

        if not amount.is_finite() or amount <= 0:
            return JsonResponse(
                {"error": "Invalid order amount"},
                status=400
            )

    except (
        json.JSONDecodeError,
        InvalidOperation,
        TypeError,
        ValueError
    ):
        return JsonResponse(
            {"error": "Invalid request data"},
            status=400
        )

    order = Order.objects.create(
        customer=request.user,
        total_amount=amount,
        status="pending"
    )

    notify_admins_new_order(order)

    return JsonResponse({

        "message": "Order created successfully",

        "order": {
            "id": order.id,
            "total_amount": str(order.total_amount),
            "status": order.status
        }

    }, status=201)
```

এখন Customer Order তৈরি করলে একই Transaction-এর মধ্যে Order এবং Admin Notification Record তৈরি হবে।

Transaction সফলভাবে Commit হওয়ার পর Admin Group-এ Live Event যাবে।

Integration complete

## 7. Notification History API

Admin যদি Offline থাকে, তবুও সে পরে Notification দেখতে পারবে।

`notifications/views.py`

```
from django.http import JsonResponse
from django.contrib.admin.views.decorators import staff_member_required
from django.views.decorators.http import require_GET

from .models import AdminNotification


@staff_member_required
@require_GET
def notification_list(request):

    notifications = AdminNotification.objects.filter(
        recipient=request.user
    ).order_by("-created_at")[:50]

    results = []

    for item in notifications:

        results.append({

            "id": item.id,
            "event_id": str(item.event_id),
            "title": item.title,
            "message": item.message,
            "order_id": item.order_id,
            "is_read": item.is_read,
            "created_at": item.created_at.isoformat()

        })

    unread_count = AdminNotification.objects.filter(
        recipient=request.user,
        is_read=False
    ).count()

    return JsonResponse({

        "notifications": results,
        "unread_count": unread_count

    })
```

### Notification Read API

Admin Notification দেখলে সেটি Read হিসেবে Mark করতে পারবে।

```
from django.views.decorators.http import require_POST
from django.views.decorators.csrf import csrf_protect


@staff_member_required
@csrf_protect
@require_POST
def mark_notification_read(request, notification_id):

    updated = AdminNotification.objects.filter(
        id=notification_id,
        recipient=request.user
    ).update(is_read=True)

    if not updated:
        return JsonResponse(
            {"error": "Notification not found"},
            status=404
        )

    return JsonResponse({
        "message": "Notification marked as read"
    })
```

এখানে প্রতিটি Admin শুধু নিজের Notification-ই Read করতে পারবে।

## 8. Notification API Routing

`notifications/urls.py`

```
from django.urls import path

from . import views


urlpatterns = [

    path(
        "",
        views.notification_list,
        name="notification-list"
    ),

    path(
        "<int:notification_id>/read/",
        views.mark_notification_read,
        name="notification-read"
    ),

]
```

`config/urls.py`-তে যোগ করো:

```
path(
    "api/notifications/",
    include("notifications.urls")
),
```

এখন API:

|Method|Endpoint|কাজ|
|---|---|---|
|GET|`/api/notifications/`|Notification History|
|POST|`/api/notifications/1/read/`|Mark as Read|

## 9. Admin Notification Consumer Update

আমাদের Consumer-এর আগের Version-এ `notification_id` পাঠানো হয়েছিল। এখন Service থেকে `event_id` পাঠাচ্ছি। তাই `notifications/consumers.py`-এর Handler-গুলো এভাবে Update করো:

```
async def new_order_notification(self, event):

    await self.send_json({

        "type": "new_order",

        "event_id": event["event_id"],

        "title": event["title"],

        "message": event["message"],

        "order_id": event["order_id"]

    })
```

`order_status_notification()` আপাতত প্রয়োজন না হলে বাদ দিতে পারো। পরে Admin-কে Order Status Change-এর Notification পাঠানোর সময় এটি ব্যবহার করব।

## 10. Admin Dashboard UI Update

এবার Dashboard-এ Notification Bell, Unread Counter এবং Notification List যোগ করব।

`templates/admin_dashboard.html`

আগের Table-এর উপরে এই অংশ যোগ করো:

```
<section id="notification-panel">

    <h2>
        Notifications

        <span id="notification-count">
            0
        </span>
    </h2>

    <div id="notification-list">

        <p>Loading notifications...</p>

    </div>

</section>
```

এবার Dashboard-এর নিচে JavaScript File যুক্ত করো:

```
<script src="/static/js/admin_dashboard.js"></script>
```

## 11. Live Notification JavaScript

`static/js/admin_dashboard.js`

আগের Order Table-এর Code রেখে নিচের Notification Code একই ফাইলে যোগ করো।

```
let notificationSocket = null;

let notificationReconnectAttempts = 0;

const notificationMaxRetries = 10;

let notificationReconnectTimer = null;


function connectAdminNotifications() {

    const protocol =
        window.location.protocol === "https:"
        ? "wss:"
        : "ws:";

    const url =
        `${protocol}//${window.location.host}` +
        "/ws/admin/notifications/";

    notificationSocket = new WebSocket(url);


    notificationSocket.onopen = function () {

        console.log("Admin Notification Connected");

        notificationReconnectAttempts = 0;

    };


    notificationSocket.onmessage = function (event) {

        const data = JSON.parse(event.data);

        if (data.type === "new_order") {

            showLiveNotification(data);

            loadNotifications();

            loadOrders();

        }

    };


    notificationSocket.onclose = function () {

        console.log("Notification Socket Disconnected");

        reconnectAdminNotifications();

    };


    notificationSocket.onerror = function (error) {

        console.error("Notification Socket Error", error);

    };

}
```

### 11.1 Live Notification দেখানো

```
function showLiveNotification(data) {

    const message =
        `${data.title}: ${data.message}`;

    // Simple browser alert
    console.log(message);

    // Dashboard notification counter/history
    loadNotifications();

}
```

এখানে Browser Console-এ Message দেখা যাবে। Dashboard-এর Notification List-ও Refresh হবে।

### 11.2 Notification History Load করা

```
async function loadNotifications() {

    const response = await fetch(
        "/api/notifications/"
    );

    if (!response.ok) {
        console.error("Could not load notifications");
        return;
    }

    const data = await response.json();

    const countElement = document.getElementById(
        "notification-count"
    );

    countElement.textContent = data.unread_count;

    const list = document.getElementById(
        "notification-list"
    );

    list.replaceChildren();

    if (data.notifications.length === 0) {

        const empty = document.createElement("p");

        empty.textContent = "No notifications yet.";

        list.appendChild(empty);

        return;
    }

    data.notifications.forEach(item => {

        const card = document.createElement("div");

        const title = document.createElement("h4");

        title.textContent = item.title;

        const message = document.createElement("p");

        message.textContent = item.message;

        const status = document.createElement("span");

        status.textContent = item.is_read
            ? "Read"
            : "Unread";

        card.append(title, message, status);

        if (!item.is_read) {

            const button = document.createElement("button");

            button.textContent = "Mark as Read";

            button.addEventListener("click", () => {

                markNotificationRead(item.id);

            });

            card.appendChild(button);

        }

        if (item.order_id) {

            const link = document.createElement("a");

            link.href = `/dashboard/`;

            link.textContent = `Order #${item.order_id}`;

            card.appendChild(link);

        }

        list.appendChild(card);

    });

}
```

### 11.3 Mark Notification as Read

```
async function markNotificationRead(notificationId) {

    const response = await fetch(
        `/api/notifications/${notificationId}/read/`,
        {
            method: "POST",

            headers: {
                "X-CSRFToken": csrfToken
            }
        }
    );

    if (!response.ok) {

        alert("Could not update notification");

        return;
    }

    loadNotifications();

}
```

### 11.4 Reconnection

```
function reconnectAdminNotifications() {

    if (
        notificationReconnectAttempts >=
        notificationMaxRetries
    ) {
        console.log("Reconnect limit reached");
        return;
    }

    if (notificationReconnectTimer !== null) {
        return;
    }

    const delay = Math.min(
        1000 * (2 ** notificationReconnectAttempts),
        30000
    );

    const jitter = Math.random() * 1000;

    notificationReconnectAttempts++;

    notificationReconnectTimer = setTimeout(() => {

        notificationReconnectTimer = null;

        connectAdminNotifications();

    }, delay + jitter);

}
```

### 11.5 সব Function চালু করা

ফাইলের একদম শেষে যোগ করো:

```
loadOrders();

loadNotifications();

connectAdminNotifications();
```

এখন Admin Dashboard খুললেই:

- Order List Load হবে।
    
- পুরোনো Notification Load হবে।
    
- Unread Counter দেখা যাবে।
    
- Admin WebSocket Connect হবে।
    
- নতুন Order তৈরি হলে Notification আসবে।
    
- Order Table Auto Refresh হবে।
    

## 12. পুরো System কীভাবে কাজ করবে?

ধরো Customer একটি নতুন Order তৈরি করল।

## Live Notification Flow

1. Customer Order API
    
    `POST /api/orders/create/`
    
2. Django Database
    
    Order এবং AdminNotification Record তৈরি।
    
3. Transaction Commit
    
    Database Transaction সফল।
    
4. Redis Broadcast
    
    `group_send("admins", event)`
    
5. Admin Consumer
    
    `new_order_notification()` Event Receive করে।
    
6. Admin Browser
    
    WebSocket Message পায় এবং Notification List ও Order Table Refresh করে।
    

## 13. Testing – Phase 3

প্রথমে Django Server ও Redis চালু করো।

```
docker start ecommerce-redis
```

```
python manage.py runserver
```

অথবা Daphne:

```
daphne -b 127.0.0.1 -p 8000 config.asgi:application
```

তারপর দুইটি Browser Session ব্যবহার করো:

- Browser A: Staff/Admin Account
    
- Browser B: Customer Account
    

Testing Steps:

1. Admin Account দিয়ে `/dashboard/` খোলো।
    
2. Browser Console-এ WebSocket Connected হয়েছে কি না দেখো।
    
3. Customer Account দিয়ে Login করো।
    
4. Customer থেকে একটি Order তৈরি করো।
    
5. Admin Dashboard-এ Notification আসছে কি না দেখো।
    
6. Notification Counter বেড়েছে কি না দেখো।
    
7. Order Table-এ নতুন Order দেখা যাচ্ছে কি না দেখো।
    
8. Notification-এ Mark as Read চাপো।
    
9. Unread Counter কমেছে কি না দেখো।
    

## 14. Reconnect হলে Notification Sync করা

একটি গুরুত্বপূর্ণ উন্নতি যোগ করি।

WebSocket Disconnect থাকা অবস্থায় নতুন Order তৈরি হতে পারে। তাই Reconnect হওয়ার পর Database থেকে Notification History আবার Load করা উচিত।

`admin_dashboard.js`-এর `onopen` অংশটি এভাবে Update করো:

```
notificationSocket.onopen = function () {

    console.log("Admin Notification Connected");

    notificationReconnectAttempts = 0;

    // Sync missed notifications from database
    loadNotifications();

    // Refresh latest orders
    loadOrders();

};
```

এতে WebSocket Reconnect হলে Dashboard Database-এর সঙ্গে আবার Sync হবে।

## 15. Phase 3 Testing Checklist

Phase 3 Progress

# 0%

0 of 11 tasks completed

AdminNotification Model তৈরি করেছি

Migration সফল হয়েছে

AdminNotificationConsumer তৈরি করেছি

WebSocket Routing ASGI-তে যুক্ত করেছি

Notification Service তৈরি করেছি

Order Create API-তে Notification যুক্ত করেছি

Notification History API কাজ করছে

Admin Dashboard-এ WebSocket Connect হচ্ছে

নতুন Order তৈরি হলে Live Notification আসছে

Mark as Read কাজ করছে

Reconnect হলে Notification History Sync হচ্ছে

## 16. Production-এর জন্য গুরুত্বপূর্ণ বিষয়

এই Phase-এর Notification System একটি কার্যকর Foundation। Production-এ যাওয়ার আগে মনে রাখবে:

- WebSocket Event নিজে Durable Message Queue নয়। Database-এ Notification History রাখাই গুরুত্বপূর্ণ।
    
- একই Event একাধিকবার আসতে পারে—Frontend-এ `event_id` দিয়ে Duplicate বাদ দেওয়া যায়।
    
- অনেক Admin থাকলে প্রতিটি Notification-এর জন্য আলাদা Database Record তৈরি করার খরচ বিবেচনা করতে হবে।
    
- Redis বা Network Failure হলে Broadcast ব্যর্থ হতে পারে। Production-এ Transactional Outbox এবং Retry Worker ব্যবহার করা ভালো।
    
- WebSocket Group-এ শুধু Authorized Staff-দেরই প্রবেশ করতে দিতে হবে।
    
- Notification Message-এ Password, Payment Secret বা Sensitive Data পাঠানো যাবে না।
    

## 17. Quick Revision

|Concept|কাজ|
|---|---|
|`AdminNotification`|Notification Database-এ রাখে|
|`admins` Group|Admin-দের একসঙ্গে Event পাঠায়|
|`group_send()`|Group Broadcast করে|
|`AsyncJsonWebsocketConsumer`|Admin WebSocket Handle করে|
|`transaction.on_commit()`|Commit-এর পর Broadcast করে|
|Notification History API|পুরোনো Notification দেখায়|
|`is_read`|Notification Read হয়েছে কি না রাখে|
|`event_id`|Event শনাক্ত করতে সাহায্য করে|

## 18. Quiz

1. নতুন Order তৈরি হলে Notification কাকে পাঠানো হবে?

সব Customer-কে

Authorized Admin Group-কে

শুধু Order তৈরি করা Customer-কে

2. Admin Offline থাকলে Notification কীভাবে পরে দেখবে?

শুধু WebSocket দিয়ে

Database Notification History দিয়ে

Browser Alert দিয়ে

3. Admin WebSocket-এর জন্য কোন Permission Check দরকার?

is_staff

is_superuser ছাড়া কেউ নয়

শুধু Username

4. কেন transaction.on_commit() ব্যবহার করা হয়েছে?

HTML তৈরি করতে

Commit সফল হওয়ার পরে Broadcast করতে

Redis বন্ধ করতে

Submit Quiz

## পরবর্তী Phase – Phase 4: Reliability & Event Replay

পরের ধাপে আমরা Notification System আরও নির্ভরযোগ্য করব:

1. Persistent ACK Tracking
    
2. Duplicate Event Detection
    
3. Event Replay after Reconnection
    
4. Missed Notification Recovery
    
5. Transactional Outbox Pattern
    
6. Retry Mechanism
    
7. Message Delivery Status
    

Official Documentation:

- [Django Channels – Channel Layers](https://channels.readthedocs.io/en/stable/topics/channel_layers.html?utm_source=chatgpt.com)
    
- [Django Database Transactions](https://docs.djangoproject.com/en/stable/topics/db/transactions/?utm_source=chatgpt.com)
    
- [Django Channels – Consumers](https://channels.readthedocs.io/en/stable/topics/consumers.html?utm_source=chatgpt.com)
    

Phase 3-এর মূল অর্জন: Customer নতুন Order তৈরি করলেই Admin Dashboard-এ Live Notification আসবে এবং Offline থাকলেও Admin পরে Notification History দেখতে পারবে।

---
# Phase 4 – Reliability & Event Replay

এই Phase-এ আমরা আমাদের E-commerce Dashboard-এর Real-time System-কে আরও নির্ভরযোগ্য করব।

আগের Phase-এ Admin Notification এবং Customer Live Order Tracking তৈরি করেছি। কিন্তু WebSocket-এর একটি গুরুত্বপূর্ণ সীমাবদ্ধতা আছে:

WebSocket Connected থাকলেই প্রতিটি Message নিশ্চিতভাবে পৌঁছাবে—এমন নিশ্চয়তা নেই।

উদাহরণ:

- Customer Order তৈরি করল।
    
- Admin-এর Internet Disconnect ছিল।
    
- Redis-এ Notification Broadcast হলো।
    
- Admin সেই মুহূর্তে Connected না থাকায় Live Event পেল না।
    

এখন আমরা এমন ব্যবস্থা তৈরি করব, যাতে Connection ফিরে এলে Database থেকে Missed Event আবার পাওয়া যায়।

## 1. Phase 4-এ কী তৈরি করব?

|Feature|উদ্দেশ্য|
|---|---|
|Persistent ACK|Client Event পেয়েছে কি না সংরক্ষণ|
|Duplicate Detection|একই Event বারবার Process হওয়া ঠেকানো|
|Event Replay|Missed Event আবার পাঠানো|
|Transactional Outbox|Broadcast ব্যর্থ হলেও Event হারানো ঠেকানো|
|Retry Mechanism|ব্যর্থ Broadcast আবার চেষ্টা করা|
|Delivery Tracking|Event-এর Delivery State জানা|

## 2. Reliability Architecture

Django Application

Order / Notification Event তৈরি

PostgreSQL Transaction

Business Data + Outbox Event Save

Outbox Worker

Pending Event খুঁজে Broadcast করে

Redis Channel Layer

WebSocket Group-এ Event পাঠায়

Browser / WebSocket Client

Event Process করে ACK পাঠায়

Delivery Receipt

Database-এ ACK সংরক্ষণ

এখানে তিনটি বিষয় আলাদা করে বুঝতে হবে:

- Outbox: Event Broadcast করার কাজ বাকি আছে কি না।
    
- ACK: Client Event গ্রহণ ও Process করার পর Confirmation দিয়েছে কি না।
    
- Replay: Client-এর কাছে না পৌঁছানো Event আবার পাঠানো।
    

ACK পাওয়া মানেই Customer Event-এর Business Action সম্পন্ন করেছে—এমন নয়। এটি শুধু আমাদের নির্ধারিত Client Processing ধাপের Confirmation।

## 3. Transactional Outbox Model তৈরি করা

আগের Phase-এ আমরা `transaction.on_commit()` দিয়ে Redis-এ Broadcast করেছিলাম। কিন্তু Database Commit হওয়ার পর Redis সাময়িকভাবে বন্ধ থাকলে Broadcast ব্যর্থ হতে পারে।

এবার Outbox Pattern ব্যবহার করব।

`notifications/models.py`-এ যোগ করো:

```
import uuid

from django.db import models


class OutboxEvent(models.Model):

    event_id = models.UUIDField(
        default=uuid.uuid4,
        unique=True,
        editable=False
    )

    event_type = models.CharField(
        max_length=50
    )

    group_name = models.CharField(
        max_length=100
    )

    payload = models.JSONField()

    is_published = models.BooleanField(
        default=False
    )

    attempts = models.PositiveIntegerField(
        default=0
    )

    created_at = models.DateTimeField(
        auto_now_add=True
    )

    published_at = models.DateTimeField(
        null=True,
        blank=True
    )

    next_attempt_at = models.DateTimeField(
        null=True,
        blank=True
    )

    last_error = models.TextField(
        blank=True
    )

    class Meta:
        ordering = ["created_at"]

    def __str__(self):
        return f"{self.event_type}: {self.event_id}"
```

এখানে:

- `event_id`: Event-এর Unique ID।
    
- `event_type`: যেমন `new_order`।
    
- `group_name`: কোন WebSocket Group-এ পাঠাতে হবে।
    
- `payload`: পাঠানোর Message Data।
    
- `is_published`: Broadcast সফল হয়েছে কি না।
    
- `attempts`: কতবার চেষ্টা হয়েছে।
    
- `next_attempt_at`: পরবর্তী Retry কখন হবে।
    
- `last_error`: সর্বশেষ Error।
    

Migration চালাও:

```
python manage.py makemigrations notifications
python manage.py migrate
```

## 4. Persistent Delivery Receipt Model

এখন Client ACK পাঠালে সেটি Database-এ Save করব।

`notifications/models.py`-এ যোগ করো:

```
from django.conf import settings


class DeliveryReceipt(models.Model):

    recipient = models.ForeignKey(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE
    )

    event_id = models.UUIDField()

    received_at = models.DateTimeField(
        auto_now_add=True
    )

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["recipient", "event_id"],
                name="unique_user_event_receipt"
            )
        ]
```

একই User-এর একই Event-এর জন্য দ্বিতীয় Receipt তৈরি হবে না।

Migration:

```
python manage.py makemigrations notifications
python manage.py migrate
```

## 5. Notification তৈরি ও Outbox-এ Save করা

এবার আগের `notifications/services.py`-এর `notify_admins_new_order()` Function পরিবর্তন করো।

```
import uuid

from django.contrib.auth import get_user_model

from .models import AdminNotification, OutboxEvent


User = get_user_model()


def notify_admins_new_order(order):

    admins = User.objects.filter(
        is_staff=True,
        is_active=True
    )

    event_id = uuid.uuid4()

    notifications = [

        AdminNotification(
            recipient=admin,
            event_id=event_id,
            notification_type="new_order",
            title="New Order Received",
            message=f"New order #{order.id} has been placed.",
            order_id=order.id
        )

        for admin in admins

    ]

    if not notifications:
        return

    AdminNotification.objects.bulk_create(
        notifications
    )

    OutboxEvent.objects.create(
        event_id=event_id,
        event_type="new_order",
        group_name="admins",
        payload={
            "type": "new_order_notification",
            "event_id": str(event_id),
            "title": "New Order Received",
            "message": f"New order #{order.id} has been placed.",
            "order_id": order.id
        }
    )
```

এখানে আর সরাসরি Redis-এ Message পাঠাচ্ছি না।

আমরা শুধু Outbox Table-এ Event Save করছি। এটি Order-এর Database Transaction-এর অংশ হওয়া জরুরি।

আগের `create_order()` View-এ `@transaction.atomic` আছে এবং `notify_admins_new_order(order)` Call করা হচ্ছে। সেটি অপরিবর্তিত রাখো।

এখন:

```
Order Save
    |
    v
AdminNotification Save
    |
    v
OutboxEvent Save
    |
    v
Database Commit
```

এই তিনটি Database Operation একই Transaction-এর মধ্যে থাকবে।

## 6. Outbox Worker তৈরি করা

এখন Worker Pending Event খুঁজে Redis-এ পাঠাবে।

নিচের Folder তৈরি করো:

```
notifications/
    management/
        __init__.py
        commands/
            __init__.py
            run_outbox_worker.py
```

`notifications/management/commands/run_outbox_worker.py`

```
import time

from datetime import timedelta

from django.core.management.base import BaseCommand
from django.db import transaction
from django.utils import timezone

from asgiref.sync import async_to_sync
from channels.layers import get_channel_layer

from notifications.models import OutboxEvent


class Command(BaseCommand):

    help = "Publish pending outbox events"

    def handle(self, *args, **kwargs):

        self.channel_layer = get_channel_layer()

        self.stdout.write(
            "Outbox worker started..."
        )

        while True:

            try:
                self.process_events()

            except Exception as error:

                self.stderr.write(str(error))

            time.sleep(2)

    def process_events(self):

        now = timezone.now()

        with transaction.atomic():

            events = list(
                OutboxEvent.objects
                .select_for_update(skip_locked=True)
                .filter(
                    is_published=False
                )
                .filter(
                    models.Q(next_attempt_at__isnull=True)
                    | models.Q(next_attempt_at__lte=now)
                )
                .order_by("created_at")[:20]
            )

            for event in events:

                try:

                    async_to_sync(
                        self.channel_layer.group_send
                    )(
                        event.group_name,
                        event.payload
                    )

                    event.is_published = True
                    event.published_at = timezone.now()
                    event.last_error = ""

                    event.save(
                        update_fields=[
                            "is_published",
                            "published_at",
                            "last_error"
                        ]
                    )

                except Exception as error:

                    event.attempts += 1

                    delay = min(
                        2 ** event.attempts,
                        300
                    )

                    event.next_attempt_at = (
                        timezone.now()
                        + timedelta(seconds=delay)
                    )

                    event.last_error = str(error)[:2000]

                    event.save(
                        update_fields=[
                            "attempts",
                            "next_attempt_at",
                            "last_error"
                        ]
                    )

                    self.stderr.write(
                        f"Event retry scheduled: {event.event_id}"
                    )
```

উপরের Code-এ `models.Q` ব্যবহার করা হয়েছে। তাই ফাইলের Import-এ এটি যোগ করো:

```
from django.db import models, transaction
```

এবং আগের `from django.db import transaction` Import-টি সরিয়ে দাও।

Worker কী করছে?

1. Pending Outbox Event খুঁজছে।
    
2. Redis Channel Layer-এ Broadcast করছে।
    
3. সফল হলে `is_published=True` করছে।
    
4. ব্যর্থ হলে `attempts` বাড়াচ্ছে।
    
5. Exponential Backoff দিয়ে Retry Schedule করছে।
    

Implementation note

এটি শেখার জন্য একটি Single-Worker ভিত্তিক Outbox উদাহরণ। এখানে Redis Call চলাকালে Database Row Lock ধরে রাখা হচ্ছে। Production-এ একাধিক Worker চালাতে হলে Claim/Lease ও Timeout পদ্ধতি ব্যবহার করা ভালো। আর `group_send()` সফল হওয়া মানে Browser Message পেয়েছে—এমন নয়; সে জন্যই আলাদা ACK দরকার।

## 7. Worker চালানো

Django Server-এর পাশাপাশি নতুন Terminal খুলে চালাও:

```
python manage.py run_outbox_worker
```

এখন Customer Order তৈরি করলে:

- Database-এ Order Save হবে।
    
- Notification Save হবে।
    
- Outbox Event Save হবে।
    
- Worker Event Redis-এ পাঠাবে।
    
- Admin Browser Live Notification পাবে।
    

## 7.1 Admin Consumer-এ Persistent ACK যুক্ত করা

এখন Admin Browser Event Process করার পর ACK পাঠাবে। Server সেই ACK Database-এ Save করবে।

`notifications/consumers.py`-এ Import যোগ করো:

```
from channels.db import database_sync_to_async

from .models import AdminNotification, DeliveryReceipt
```

Consumer Class-এর মধ্যে এই Method যোগ করো:

```
@database_sync_to_async
def save_ack(self, event_id):

    notification = AdminNotification.objects.filter(
        recipient=self.user,
        event_id=event_id
    ).first()

    if notification is None:
        return False

    DeliveryReceipt.objects.get_or_create(
        recipient=self.user,
        event_id=event_id
    )

    return True
```

এবার Consumer-এর `receive_json()` Method যোগ করো:

```
async def receive_json(self, content):

    if content.get("type") == "ack":

        event_id = content.get("event_id")

        try:
            import uuid
            event_id = uuid.UUID(str(event_id))

        except (ValueError, TypeError):
            await self.send_json({
                "type": "error",
                "message": "Invalid event ID"
            })
            return

        saved = await self.save_ack(event_id)

        await self.send_json({
            "type": "ack_received",
            "event_id": str(event_id),
            "saved": saved
        })

        return
```

এখন ACK পাঠালে Database-এ Receipt তৈরি হবে।

## 8. Admin Browser থেকে ACK পাঠানো

আগের Admin JavaScript-এর `onmessage` Function Update করো:

```
notificationSocket.onmessage = function (event) {

    const data = JSON.parse(event.data);

    if (data.type === "new_order") {

        showLiveNotification(data);

        loadNotifications();

        loadOrders();

        // Send ACK after handling the event
        if (
            notificationSocket.readyState ===
            WebSocket.OPEN
        ) {

            notificationSocket.send(
                JSON.stringify({
                    type: "ack",
                    event_id: data.event_id
                })
            );

        }

    }

};
```

এখন Event Handle করার পরে Browser ACK পাঠাবে।

মনে রাখবে: ACK পাঠানো মানেই Server সেটি Save করেছে—এমন নয়। Browser-কে `ack_received` Response দেখে প্রয়োজনে আবার চেষ্টা করতে হবে। আমরা নিচের Replay পদ্ধতিতে একই Event পুনরায় পেলে Duplicate তৈরি না করে Handle করব।

## 9. Event Replay – Missed Event আবার পাঠানো

এবার Customer-এর Order Tracking-এর জন্য Event Replay তৈরি করব।

আমাদের আগের `OrderEvent` Model-এ `id` একটি Auto Incrementing Primary Key। এটি Event Sequence হিসেবে ব্যবহার করতে পারি।

উদাহরণ:

```
Order #1

Sequence 1 → pending
Sequence 2 → confirmed
Sequence 3 → processing
Sequence 4 → shipped
Sequence 5 → delivered
```

Customer-এর Browser যদি Sequence 2 পর্যন্ত দেখে Connection হারায়, Reconnect-এর পরে Sequence 3 থেকে নতুন Event চাইতে পারবে।

### 9.1 Order Consumer-এ Replay Method

`orders/consumers.py`-এ Import যোগ করো:

```
from channels.db import database_sync_to_async

from .models import Order, OrderEvent
```

Consumer Class-এর মধ্যে:

```
@database_sync_to_async
def get_events_after(self, last_sequence):

    return list(
        OrderEvent.objects.filter(
            order_id=self.order_id,
            id__gt=last_sequence
        ).order_by("id").values(
            "id",
            "event_id",
            "status"
        )[:100]
    )
```

এখন `receive_json()` Method-এ Replay Support যোগ করো:

```
async def receive_json(self, content):

    message_type = content.get("type")

    if message_type == "resume":

        try:
            last_sequence = int(
                content.get("last_sequence", 0)
            )

            if last_sequence < 0:
                raise ValueError

        except (ValueError, TypeError):
            await self.send_json({
                "type": "error",
                "message": "Invalid sequence"
            })
            return

        events = await self.get_events_after(
            last_sequence
        )

        for event in events:

            await self.send_json({
                "type": "order_update",
                "sequence": event["id"],
                "event_id": str(event["event_id"]),
                "order_id": self.order_id,
                "status": event["status"],
                "replayed": True
            })

        return

    if message_type == "heartbeat":

        await self.send_json({
            "type": "heartbeat_ack"
        })

        return

    if message_type == "ack":

        await self.send_json({
            "type": "ack_received",
            "event_id": content.get("event_id")
        })

        return

    await self.send_json({
        "type": "error",
        "message": "Unsupported message type"
    })
```

এখন Client `resume` Message পাঠালে Server সেই Sequence-এর পরের Eventগুলো পাঠাবে।

Event Replay added

## 10. Order Update-ও Outbox দিয়ে পাঠানো

আগের Phase-এ Order Status Update সরাসরি `group_send()` করেছিল। এখন সেটিও Outbox-এর মাধ্যমে পাঠাব, যাতে Admin Notification এবং Customer Order Update—দুটিরই Broadcast Retry করা যায়।

`orders/services.py`-এ `update_order_status()` Function-এর Import Update করো:

```
from notifications.models import OutboxEvent
```

এবার Function-টি এভাবে Update করো:

```
from django.db import transaction

from .models import Order, OrderEvent


@transaction.atomic
def update_order_status(order_id, new_status):

    order = Order.objects.select_for_update().get(
        id=order_id
    )

    if order.status == new_status:
        return order, None

    order.status = new_status

    order.save(
        update_fields=["status", "updated_at"]
    )

    event = OrderEvent.objects.create(
        order=order,
        status=new_status
    )

    OutboxEvent.objects.create(
        event_id=event.event_id,
        event_type="order_update",
        group_name=f"order_{order.id}",
        payload={
            "type": "order_update",
            "event_id": str(event.event_id),
            "sequence": event.id,
            "status": new_status
        }
    )

    return order, event
```

এখন Order Update-এর Event এবং Outbox Record একই Transaction-এ Save হবে।

পুরোনো `publish_order_update()` Function আর প্রয়োজন নেই। সেটি সরিয়ে দিতে পারো।

### Order Consumer-এর Event Handler Update

`orders/consumers.py`:

```
async def order_update(self, event):

    await self.send_json({
        "type": "order_update",
        "event_id": event["event_id"],
        "sequence": event["sequence"],
        "order_id": self.order_id,
        "status": event["status"],
        "replayed": False
    })
```

এখন Outbox Worker Redis-এ Event পাঠালে Consumer সেটি Browser-এ Forward করবে।

## 11. Customer Browser-এ Sequence Save করা

Customer-এর Browser সর্বশেষ কোন Event পর্যন্ত Process করেছে, সেটি সংরক্ষণ করতে হবে।

`static/js/order_tracking.js`-এ নিচের Logic ব্যবহার করো।

```
const sequenceKey = `order_${orderId}_last_sequence`;

function getLastSequence() {

    return Number(
        localStorage.getItem(sequenceKey) || 0
    );

}


function saveLastSequence(sequence) {

    const current = getLastSequence();

    if (sequence > current) {

        localStorage.setItem(
            sequenceKey,
            String(sequence)
        );

    }

}
```

এবার WebSocket `onopen`-এ Replay Request পাঠাও:

```
socket.onopen = function () {

    reconnectAttempts = 0;

    document.getElementById(
        "connection-status"
    ).textContent = "Connected";

    socket.send(JSON.stringify({

        type: "resume",

        last_sequence: getLastSequence()

    }));

    startHeartbeat();

};
```

Message Handle করার সময়:

```
socket.onmessage = function (event) {

    const data = JSON.parse(event.data);

    if (data.type === "order_update") {

        const lastSequence = getLastSequence();

        // Ignore an already processed event
        if (data.sequence <= lastSequence) {
            return;
        }

        document.getElementById(
            "order-status"
        ).textContent = data.status;

        // Save only after updating the UI
        saveLastSequence(data.sequence);

        socket.send(JSON.stringify({

            type: "ack",

            event_id: data.event_id

        }));

    }

};
```

কীভাবে কাজ করছে?

ধরো Customer সর্বশেষ Sequence `2` পর্যন্ত পেয়েছিল।

তারপর Internet Disconnect হলো। Admin আরও দুইটি Status Update করল:

```
Sequence 1 → pending
Sequence 2 → confirmed
Sequence 3 → processing
Sequence 4 → shipped
```

Reconnect হলে Browser পাঠাবে:

```
{
  "type": "resume",
  "last_sequence": 2
}
```

Server পাঠাবে:

```
Sequence 3 → processing
Sequence 4 → shipped
```

এভাবে Customer Missed Event Recover করতে পারবে।

Replay limit

এই উদাহরণে প্রতি Replay Request-এ সর্বোচ্চ ১০০টি Event পাঠানো হচ্ছে। ১০০টির বেশি Missed Event থাকলে Pagination/Cursor দিয়ে পরবর্তী Batch চাইতে হবে।

## 12. Duplicate Event Detection

Network সমস্যায় একই Event একাধিকবার আসতে পারে।

আমাদের দুইটি Protection আছে:

1. Customer Tracking-এ Sequence Number।
    
2. Admin Notification-এ `event_id`।
    

Admin Browser-এর জন্য `static/js/admin_dashboard.js`-এ যোগ করো:

```
function getProcessedEvents() {

    try {

        return new Set(
            JSON.parse(
                localStorage.getItem(
                    "processed_admin_events"
                ) || "[]"
            )
        );

    } catch {

        return new Set();

    }

}


function markEventProcessed(eventId) {

    const processed = getProcessedEvents();

    processed.add(eventId);

    const recentEvents = Array.from(
        processed
    ).slice(-500);

    localStorage.setItem(
        "processed_admin_events",
        JSON.stringify(recentEvents)
    );

}
```

তারপর Notification Message Handle করার সময়:

```
if (data.type === "new_order") {

    const processed = getProcessedEvents();

    if (processed.has(data.event_id)) {
        return;
    }

    showLiveNotification(data);

    markEventProcessed(data.event_id);

    loadNotifications();

    loadOrders();

    notificationSocket.send(JSON.stringify({

        type: "ack",

        event_id: data.event_id

    }));

}
```

এটি Browser-এর একটি Basic Duplicate Guard। Production-এ Server-Side Idempotency এবং Database Receipt-কে মূল ভিত্তি হিসেবে ব্যবহার করবে। Browser-এর `localStorage` একা যথেষ্ট নয়।

## 13. Customer Order ACK Database-এ Save করা

এখন Customer-এর ACK-ও Persistent করব।

`orders/consumers.py`-এ Import যোগ করো:

```
from notifications.models import DeliveryReceipt
```

Consumer Class-এর মধ্যে এই Method যোগ করো:

```
@database_sync_to_async
def save_order_ack(self, event_id):

    event = OrderEvent.objects.filter(
        order_id=self.order_id,
        event_id=event_id
    ).first()

    if event is None:
        return False

    DeliveryReceipt.objects.get_or_create(
        recipient=self.user,
        event_id=event_id
    )

    return True
```

এখন `receive_json()`-এর ACK অংশটি Replace করো:

```
if message_type == "ack":

    import uuid

    try:
        event_id = uuid.UUID(
            str(content.get("event_id"))
        )

    except (ValueError, TypeError):
        await self.send_json({
            "type": "error",
            "message": "Invalid event ID"
        })
        return

    saved = await self.save_order_ack(event_id)

    await self.send_json({
        "type": "ack_received",
        "event_id": str(event_id),
        "saved": saved
    })

    return
```

এখন:

- Customer শুধু তার Order-এর Event-এর ACK দিতে পারবে।
    
- একই Event-এর ACK একাধিকবার এলে Duplicate Receipt তৈরি হবে না।
    
- ACK Database-এ থাকবে।
    

এখানে `DeliveryReceipt`-এর `UniqueConstraint` আমাদের Duplicate Receipt আটকায়।

## 14. Delivery Status API

এখন Admin জানতে পারবে কোন Notification Event-এর ACK এসেছে।

`notifications/views.py`-এ যোগ করো:

```
from django.db.models import Count, Q

from .models import AdminNotification, DeliveryReceipt
```

```
@staff_member_required
@require_GET
def notification_delivery_status(request, event_id):

    notification = AdminNotification.objects.filter(
        recipient=request.user,
        event_id=event_id
    ).first()

    if notification is None:
        return JsonResponse(
            {"error": "Notification not found"},
            status=404
        )

    acknowledged = DeliveryReceipt.objects.filter(
        recipient=request.user,
        event_id=event_id
    ).exists()

    return JsonResponse({
        "event_id": str(event_id),
        "acknowledged": acknowledged
    })
```

`notifications/urls.py`:

```
path(
    "delivery/<uuid:event_id>/",
    views.notification_delivery_status,
    name="notification-delivery-status"
),
```

API:

```
GET /api/notifications/delivery/<event_id>/
```

Response:

```
{
  "event_id": "a-valid-event-uuid",
  "acknowledged": true
}
```

এটি Admin-এর নিজের Notification-এর ACK Status দেখায়।

## 15. Phase 4 Testing

এবার পুরো System পরীক্ষা করো।

### Test A – Outbox Delivery

1. Redis চালু করো।
    
2. Django Server চালু করো।
    
3. Outbox Worker চালু করো।
    
4. Customer দিয়ে নতুন Order তৈরি করো।
    
5. Admin Dashboard-এ Notification দেখো।
    
6. Django Admin বা Database থেকে `OutboxEvent` Table দেখো।
    

Expected:

```
is_published = True
attempts = 0
published_at = <timestamp>
```

### Test B – Redis Failure ও Retry

1. Redis বন্ধ করো।
    
2. নতুন Order তৈরি করো।
    
3. Outbox Worker-এর Error Log দেখো।
    
4. `OutboxEvent` Table-এ `attempts` বেড়েছে কি না দেখো।
    
5. Redis আবার চালু করো।
    
6. Worker-কে Retry করতে দাও।
    

Expected:

```
attempts = 1 or more
is_published = False
```

Redis ফিরে এলে:

```
is_published = True
published_at = <timestamp>
```

### Test C – Event Replay

1. Customer-এর Tracking Page খোলো।
    
2. কয়েকটি Order Status Update করো।
    
3. Browser-এর Network থেকে WebSocket Connection বন্ধ করো।
    
4. Admin আরও Status Update করুক।
    
5. WebSocket Reconnect করো।
    
6. Customer-এর Tracking Page-এর Status দেখো।
    

Expected: Browser সর্বশেষ সংরক্ষিত Sequence-এর পরের Eventগুলো পাবে।

### Test D – Persistent ACK

1. Admin Notification গ্রহণ করুক।
    
2. Browser থেকে ACK পাঠাও।
    
3. Database-এর `DeliveryReceipt` Table দেখো।
    
4. একই ACK আবার পাঠাও।
    
5. দ্বিতীয় Receipt তৈরি হয়েছে কি না পরীক্ষা করো।
    

Expected: একই User ও Event-এর জন্য একটি Receipt-ই থাকবে।

## 16. গুরুত্বপূর্ণ Reliability Concepts

|বিষয়|অর্থ|
|---|---|
|At-most-once|Message হারাতে পারে, Duplicate কম|
|At-least-once|Retry-এর কারণে Duplicate আসতে পারে|
|Exactly-once|পুরো Distributed System-এ নিশ্চিত করা কঠিন|
|Idempotency|একই Event আবার Process হলেও Duplicate Effect না হওয়া|
|Event Replay|Missed Event পুনরায় পাঠানো|
|Outbox Pattern|Business Data ও Event একই Transaction-এ Save করা|

আমাদের System-এর Delivery Model: Outbox Retry এবং Event Replay দিয়ে আমরা At-least-once ধরনের Delivery লক্ষ্য করছি। তাই Consumer ও Client-কে Idempotent হতে হবে। এটিকে Exactly-once Delivery বলা যাবে না।

### Production-এ আরও যে বিষয়গুলো খেয়াল করবে

- Outbox Worker-এর জন্য PostgreSQL ব্যবহার করো। `skip_locked=True` সব Database Backend-এ সমর্থিত নয়।
    
- Worker একাধিক হলে Claim/Lease এবং Lock Timeout যুক্ত করো।
    
- `localStorage`-এর Sequence শুধু একই Browser-এর জন্য সুবিধাজনক; অন্য Device-এ Sync করতে Server-Side Cursor প্রয়োজন।
    
- Replay-এর ১০০ Event Limit-এর জন্য Cursor Pagination যোগ করো।
    
- দীর্ঘদিনের Outbox Event ও Receipt-এর Retention Policy তৈরি করো।
    
- Redis Broadcast সফল হওয়ার পর Worker Database Update করার আগেই Crash করলে Event আবার পাঠানো হতে পারে। তাই Duplicate Handling বাধ্যতামূলক।
    

## 17. Phase 4 Quick Revision

```
Order Created
     |
     v
Database Transaction
     |
     +---- Order
     |
     +---- Notification
     |
     +---- Outbox Event
               |
               v
          Outbox Worker
               |
               v
             Redis
               |
               v
          WebSocket
               |
               v
            Browser
               |
               v
              ACK
               |
               v
       Delivery Receipt
```

## 18. Quiz

1. Outbox Pattern-এর প্রধান উদ্দেশ্য কী?

CSS Update করা

Database Event ও Business Data একই Transaction-এ Save করা

WebSocket বন্ধ করা

2. Client ACK না দিলে কী করা যেতে পারে?

Event History থেকে Replay

Database Delete

User Logout

3. একই Event একাধিকবার এলে কী প্রয়োজন?

Idempotency

আরও HTML

নতুন User

4. `is_published=True` কী বোঝায়?

Browser নিশ্চিতভাবে Event Process করেছে

Channel Layer-এ Publish Call সফল হয়েছে

Customer Payment করেছে

Check Answers

## পরবর্তী Phase – Phase 5: Advanced Security

পরের ধাপে আমরা তৈরি করব:

1. WebSocket Rate Limiting
    
2. Message Validation ও Schema
    
3. Object-Level Authorization
    
4. Secure Group Subscription
    
5. Session Expiration Handling
    
6. CSWSH Protection
    
7. Production Security Checklist
    

Documentation:

- [Channels – Channel Layers](https://channels.readthedocs.io/en/stable/topics/channel_layers.html?utm_source=chatgpt.com)
    
- [Django Transactions](https://docs.djangoproject.com/en/stable/topics/db/transactions/?utm_source=chatgpt.com)
    
- [Django Constraints](https://docs.djangoproject.com/en/stable/ref/models/constraints/?utm_source=chatgpt.com)
    

Phase 4-এর অর্জন: এখন আমাদের Project-এ Outbox Retry, Persistent ACK, Duplicate Detection এবং Sequence-Based Event Replay-এর Foundation তৈরি হয়েছে।

---
# Phase 5: Advanced Security — Django Channels

এই Phase-এ আমরা Real-time E-commerce Dashboard-কে আরও নিরাপদ করব। আগের Phase 4-এ আমরা Outbox, ACK এবং Event Replay তৈরি করেছি। এবার নিশ্চিত করব—কোনো ব্যবহারকারী যেন অন্যের Order দেখতে না পারে, WebSocket-এ অতিরিক্ত Message পাঠিয়ে সিস্টেমকে ব্যস্ত করতে না পারে, কিংবা নিজের ইচ্ছামতো Group-এ Join করতে না পারে।

## 1. Security Architecture

Secure WebSocket flow

Customer / Admin Browser

Origin Validation + Authentication

Authorization + Message Validation

Rate Limit + Business Logic

Redis Channel Layer / Database

মূল নীতি: Authentication বলে তুমি কে, Authorization বলে তুমি কী করতে পারবে।

## 2. Object-Level Authorization

সবচেয়ে গুরুত্বপূর্ণ নিরাপত্তা হলো—Customer শুধু নিজের Order দেখতে পারবে।

`orders/consumers.py`

```
from channels.generic.websocket import AsyncJsonWebsocketConsumer
from channels.db import database_sync_to_async
from django.contrib.auth.models import AnonymousUser
from .models import Order


class OrderConsumer(AsyncJsonWebsocketConsumer):

    async def connect(self):
        self.user = self.scope["user"]
        self.order_id = self.scope["url_route"]["kwargs"]["order_id"]

        if not self.user.is_authenticated:
            await self.close(code=4401)
            return

        allowed = await self.can_access_order()

        if not allowed:
            await self.close(code=4403)
            return

        self.group_name = f"order_{self.order_id}"

        await self.channel_layer.group_add(
            self.group_name,
            self.channel_name
        )

        await self.accept()

    @database_sync_to_async
    def can_access_order(self):
        return Order.objects.filter(
            id=self.order_id
        ).filter(
            customer=self.user
        ).exists() or self.user.is_staff

    async def disconnect(self, close_code):
        if hasattr(self, "group_name"):
            await self.channel_layer.group_discard(
                self.group_name,
                self.channel_name
            )
```

এখানে:

- Login না করা user → `4401`
    
- অন্যের Order access করতে চাইলে → `4403`
    
- নিজের Order অথবা Staff user → connection অনুমোদিত
    

গুরুত্বপূর্ণ

`customer=self.user` আপনার `Order` model-এর field name অনুযায়ী পরিবর্তন করবেন। আপনার model-এ `user` থাকলে `customer`-এর জায়গায় `user` লিখবেন।

আরও একটি বিষয়: শুধু `connect()`-এ permission check করলেই সবসময় যথেষ্ট নয়। Consumer-এর প্রতিটি sensitive action-এ প্রয়োজনীয় permission পুনরায় যাচাই করতে হবে।

## 3. Client থেকে User ID বিশ্বাস করবেন না

এটি ভুল:

```
const socket = new WebSocket(
  `wss://example.com/ws/orders/${orderId}/?user_id=10`
);
```

কারণ Browser থেকে পাঠানো `user_id` পরিবর্তন করা যায়।

সঠিক পদ্ধতি:

```
user = self.scope["user"]
```

Server-side session বা authentication middleware থেকে পাওয়া user-ই ব্যবহার করবেন।

## 4. Origin Validation এবং CSWSH Protection

Malicious website যেন আপনার authenticated browser session ব্যবহার করে WebSocket connection তৈরি করতে না পারে, সে জন্য Origin validation দরকার।

`ecommerce/asgi.py`

```
from channels.auth import AuthMiddlewareStack
from channels.routing import ProtocolTypeRouter, URLRouter
from channels.security.websocket import OriginValidator
from django.core.asgi import get_asgi_application

from orders.routing import websocket_urlpatterns

django_asgi_app = get_asgi_application()

application = ProtocolTypeRouter({
    "http": django_asgi_app,

    "websocket": OriginValidator(
        AuthMiddlewareStack(
            URLRouter(websocket_urlpatterns)
        ),
        [
            "https://shop.example.com",
            "https://admin.example.com",
        ]
    ),
})
```

এখানে production domain ছাড়া অন্য Origin থেকে WebSocket connection অনুমোদিত হবে না।

- `OriginValidator`: নির্দিষ্ট Origin allow করে।
    
- `AllowedHostsOriginValidator`: `ALLOWED_HOSTS`-এর ভিত্তিতে Origin যাচাই করে।
    
- Origin validation Authentication-এর বিকল্প নয়।
    

## 5. Message Schema Validation

Client যেকোনো JSON পাঠাতে পারে। তাই প্রতিটি message-এর structure ও value যাচাই করতে হবে।

`orders/consumers.py`

```
ALLOWED_MESSAGE_TYPES = {
    "heartbeat",
    "resume",
    "ack",
}


def validate_message(data):
    if not isinstance(data, dict):
        return False

    message_type = data.get("type")

    if message_type not in ALLOWED_MESSAGE_TYPES:
        return False

    if message_type == "heartbeat":
        return True

    if message_type == "resume":
        sequence = data.get("last_sequence")
        return (
            isinstance(sequence, int)
            and not isinstance(sequence, bool)
            and sequence >= 0
        )

    if message_type == "ack":
        event_id = data.get("event_id")
        return isinstance(event_id, str) and len(event_id) <= 36

    return False
```

Consumer-এর `receive_json()`-এ:

```
async def receive_json(self, content):
    if not validate_message(content):
        await self.send_json({
            "type": "error",
            "message": "Invalid message"
        })
        return

    message_type = content["type"]

    if message_type == "heartbeat":
        await self.send_json({"type": "pong"})

    elif message_type == "resume":
        await self.get_events_after(
            content["last_sequence"]
        )

    elif message_type == "ack":
        await self.save_order_ack(content["event_id"])
```

এটি একটি ছোট validation example। আপনার আগের `resume` ও `ack` handler-এর authorization এবং UUID validation-ও বজায় রাখতে হবে।

## 6. WebSocket Rate Limiting

একজন Client যেন খুব দ্রুত অনেক Message পাঠিয়ে server-এর ওপর চাপ তৈরি করতে না পারে, সেজন্য rate limiting ব্যবহার করব।

প্রথমে Redis-ভিত্তিক counter ব্যবহার করা যায়। উদাহরণে প্রতি user-এর জন্য ১০ সেকেন্ডে সর্বোচ্চ ৩০টি message অনুমোদন করা হয়েছে।

`orders/rate_limit.py`

```
import time
from django.core.cache import cache


def is_rate_limited(user_id, limit=30, window=10):
    current_window = int(time.time() // window)
    key = f"ws_rate:{user_id}:{current_window}"

    count = cache.get(key, 0)

    if count >= limit:
        return True

    cache.set(key, count + 1, timeout=window + 1)
    return False
```

Consumer-এ ব্যবহার:

```
from .rate_limit import is_rate_limited

async def receive_json(self, content):
    limited = await database_sync_to_async(
        is_rate_limited
    )(self.user.id)

    if limited:
        await self.send_json({
            "type": "error",
            "message": "Too many messages. Try again later."
        })
        return

    # এরপর message validation ও processing
```

Production সতর্কতা: Django cache-এর `get()` ও `set()` একসঙ্গে atomic নয়। একাধিক worker একই সময়ে request পেলে limit অতিক্রম হতে পারে। Production-এ Redis Lua script বা atomic `INCR` + expiry ব্যবহার করুন। শুধু authenticated user নয়, প্রয়োজন অনুযায়ী IP এবং connection-ভিত্তিক limit-ও রাখুন।

## 7. Message Size Limit

বড় JSON message গ্রহণ করলে memory ও processing-এর ওপর চাপ পড়তে পারে।

Application-level validation-এর একটি উদাহরণ:

```
import json

MAX_MESSAGE_SIZE = 8 * 1024  # 8 KB

async def receive(self, text_data=None, bytes_data=None):
    if text_data is None:
        await self.close(code=4400)
        return

    if len(text_data.encode("utf-8")) > MAX_MESSAGE_SIZE:
        await self.close(code=4400)
        return

    try:
        content = json.loads(text_data)
    except json.JSONDecodeError:
        await self.close(code=4400)
        return

    await self.receive_json(content)
```

আপনার Consumer যদি `AsyncJsonWebsocketConsumer` হয়, তাহলে `receive()` override করার সময় framework-এর message handling-এর সঙ্গে যেন conflict না হয়, তা পরীক্ষা করবেন। বাস্তবে WebSocket server বা reverse proxy-তেও message/frame size limit configure করা উচিত। Application-level check একা যথেষ্ট নয়।

## 8. Sensitive Data Protection

WebSocket payload-এ কখনোই অপ্রয়োজনীয় sensitive data পাঠাবেন না।

ভুল উদাহরণ:

```
await self.send_json({
    "customer_name": order.customer.name,
    "phone": order.customer.phone,
    "address": order.shipping_address,
    "payment_details": order.payment_details,
    "status": order.status,
})
```

Customer tracking-এর জন্য প্রয়োজনীয় তথ্যটুকু পাঠান:

```
await self.send_json({
    "type": "order_update",
    "order_id": order.id,
    "status": order.status,
    "sequence": event.id,
})
```

Admin-এর প্রয়োজনীয় তথ্যও শুধু অনুমোদিত Staff-কে পাঠাবেন। Password, session key, access token বা payment credentials WebSocket message-এ পাঠাবেন না।

## 9. Session Expiry ও Secure Cookies

WebSocket connection একবার তৈরি হওয়ার পর session expire হলেও connection স্বয়ংক্রিয়ভাবে বন্ধ হবে—এমন নিশ্চয়তা নেই।

তাই sensitive action-এর আগে user/session validity পুনরায় যাচাই করার ব্যবস্থা রাখুন। দীর্ঘস্থায়ী connection-এর ক্ষেত্রে নির্দিষ্ট সময় পর authorization refresh বা connection বন্ধ করার policy তৈরি করুন।

Production settings:

`ecommerce/settings.py`

```
DEBUG = False

SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True

SESSION_COOKIE_HTTPONLY = True
CSRF_COOKIE_HTTPONLY = True

SESSION_COOKIE_SAMESITE = "Lax"
CSRF_COOKIE_SAMESITE = "Lax"
```

`HttpOnly` session cookie-কে JavaScript থেকে পড়া কঠিন করে, কিন্তু এটি XSS-এর সব ঝুঁকি দূর করে না। HTTPS ব্যবহার করুন এবং production-এ WebSocket URL হবে `wss://`।

## 10. Security Logging

Security event log রাখুন, কিন্তু password, session cookie, token বা sensitive payload log করবেন না।

```
import logging

logger = logging.getLogger(__name__)


def log_ws_access_denied(user_id, order_id):
    logger.warning(
        "WebSocket access denied",
        extra={
            "user_id": user_id,
            "order_id": order_id,
        }
    )
```

যেসব ঘটনা monitor করবেন:

- বারবার authentication failure
    
- অন্যের Order access করার চেষ্টা
    
- Invalid message type
    
- Rate limit অতিক্রম
    
- অস্বাভাবিক connection/disconnection
    
- অপ্রত্যাশিত group subscription attempt
    

## 11. Security Testing

`orders/tests/test_ws_security.py`

```
from channels.testing import WebsocketCommunicator
from django.test import TransactionTestCase

from ecommerce.asgi import application


class OrderWebSocketSecurityTests(TransactionTestCase):

    async def test_anonymous_user_rejected(self):
        communicator = WebsocketCommunicator(
            application,
            "/ws/orders/1/"
        )

        connected, _ = await communicator.connect()

        self.assertFalse(connected)
```

এই test-এ anonymous connection reject হচ্ছে কি না পরীক্ষা করা হয়েছে। তবে এটি আপনার ASGI authentication setup-এর ওপর নির্ভরশীল। আরও নির্ভরযোগ্য test-এর জন্য authenticated user, অন্য customer-এর Order এবং Staff user তৈরি করে পৃথক test লিখবেন।

অতিরিক্ত test case:

|Test|Expected result|
|---|---|
|Anonymous user|Connection reject|
|Customer নিজের Order|Connection allowed|
|Customer অন্যের Order|Connection reject|
|Staff user|অনুমোদিত access|
|Invalid message type|Message reject|
|Invalid sequence|Message reject|
|Rate limit অতিক্রম|Message reject|
|Unauthorized ACK|ACK reject|

## 12. Production Security Checklist

- `DEBUG = False`
    
- HTTPS এবং `wss://` ব্যবহার
    
- WebSocket Origin validation চালু
    
- `AuthMiddlewareStack` ব্যবহার
    
- প্রতিটি Order-এর Object-Level Authorization
    
- Client থেকে পাওয়া `user_id` বিশ্বাস না করা
    
- প্রতিটি Message-এর schema validation
    
- Redis-ভিত্তিক atomic rate limiting
    
- Message size limit
    
- Sensitive data payload থেকে বাদ
    
- Session expiry ও permission revalidation
    
- Security event logging
    
- Unauthorized ACK এবং Event Replay পরীক্ষা
    

## 13. Quick Revision

|Security Feature|কাজ|
|---|---|
|Authentication|User কে যাচাই করে|
|Authorization|User কী করতে পারবে নির্ধারণ করে|
|Origin Validation|অনুমোদিত website থেকে connection নিশ্চিত করে|
|Message Validation|Message-এর structure ও value যাচাই করে|
|Rate Limiting|অতিরিক্ত message নিয়ন্ত্রণ করে|
|Object-Level Permission|নির্দিষ্ট Order-এর access নিয়ন্ত্রণ করে|
|Secure Cookies|Cookie সুরক্ষিত রাখতে সাহায্য করে|
|Security Logging|সন্দেহজনক activity পর্যবেক্ষণ করে|

## 14. Interactive Quiz

প্রশ্ন 1. Customer অন্যের Order দেখতে চাইলে কোন Security Check প্রয়োজন?

Origin Validation

Object-Level Authorization

Heartbeat

প্রশ্ন 2. WebSocket-এ Client পাঠানো user_id বিশ্বাস করা উচিত?

হ্যাঁ

না

প্রশ্ন 3. একাধিক worker-এ নির্ভরযোগ্য rate limiting-এর জন্য কোনটি ভালো?

সাধারণ get() + set()

Redis atomic INCR বা Lua script

প্রশ্ন 4. Origin Validation কি Authentication-এর বিকল্প?

হ্যাঁ

না

উত্তর যাচাই করো

## 15. Official Documentation

- [Channels — Security](https://channels.readthedocs.io/en/stable/topics/security.html?utm_source=chatgpt.com)
    
- [Channels — Authentication](https://channels.readthedocs.io/en/stable/topics/authentication.html?utm_source=chatgpt.com)
    
- [Django Security](https://docs.djangoproject.com/en/stable/topics/security/?utm_source=chatgpt.com)
    
- [Django Cache Framework](https://docs.djangoproject.com/en/stable/topics/cache/?utm_source=chatgpt.com)
    

## পরবর্তী Phase

Phase 6: Production Monitoring & Observability

এখানে শিখব:

1. Django Channels Logging
    
2. Redis Monitoring
    
3. WebSocket Connection Metrics
    
4. Error Tracking
    
5. Prometheus ও Grafana
    
6. Production Health Checks
    
7. Performance Alerts
    

এভাবে আমাদের Real-time E-commerce Dashboard Project-এর Security অংশ সম্পন্ন হবে।

---
# Phase 6: Production Monitoring & Observability — Django Channels

এই Phase-এ আমরা শিখব কীভাবে Production-এ থাকা Real-time E-commerce Dashboard-এর স্বাস্থ্য পর্যবেক্ষণ করতে হয়।

আগের Phase-গুলোতে আমরা তৈরি করেছি:

- Django Channels WebSocket
    
- Redis Channel Layer
    
- Admin Real-time Notifications
    
- Customer Live Order Tracking
    
- Outbox, ACK ও Event Replay
    
- Advanced Security
    

এখন আমাদের প্রশ্ন হবে:

- কতজন Customer WebSocket-এ Connected?
    
- Redis কাজ করছে কি না?
    
- WebSocket Message পাঠাতে কত সময় লাগছে?
    
- Outbox Event জমে যাচ্ছে কি না?
    
- কতগুলো Message ব্যর্থ হচ্ছে?
    
- Server কখন সমস্যা করছে?
    

## 1. Monitoring vs Observability

Monitoring: আগে থেকে নির্ধারিত Metric দেখে সিস্টেমের অবস্থা বোঝা।

Observability: Logs, Metrics ও Traces ব্যবহার করে অজানা সমস্যার কারণ খুঁজে বের করা।

Three pillars of Observability

Logs

কী ঘটেছে?

Metrics

কতবার বা কত দ্রুত?

Traces

কোথায় সময় লাগছে?

## 2. Django Structured Logging

প্রথমে Django-তে logging configure করব।

`ecommerce/settings.py`

```
LOGGING = {
    "version": 1,
    "disable_existing_loggers": False,

    "formatters": {
        "verbose": {
            "format": (
                "{levelname} {asctime} "
                "{name} {message}"
            ),
            "style": "{",
        },
    },

    "handlers": {
        "console": {
            "class": "logging.StreamHandler",
            "formatter": "verbose",
        },
    },

    "loggers": {
        "django": {
            "handlers": ["console"],
            "level": "INFO",
            "propagate": True,
        },

        "orders": {
            "handlers": ["console"],
            "level": "INFO",
            "propagate": False,
        },

        "notifications": {
            "handlers": ["console"],
            "level": "INFO",
            "propagate": False,
        },
    },
}
```

এখন `orders/consumers.py`-এ:

```
import logging

logger = logging.getLogger("orders")


class OrderConsumer(AsyncJsonWebsocketConsumer):

    async def connect(self):
        logger.info(
            "Order WebSocket connection attempt"
        )

        # Existing authentication
        # and authorization logic
```

Disconnect হলে:

```
async def disconnect(self, close_code):
    logger.info(
        "Order WebSocket disconnected",
        extra={
            "user_id": getattr(self.user, "id", None),
            "order_id": getattr(self, "order_id", None),
            "close_code": close_code,
        }
    )

    # Existing group_discard logic
```

মনে রাখবেন: Log-এ password, session cookie, token বা payment information রাখবেন না। Production-এ JSON structured logging ব্যবহার করলে Log Search ও Filtering সহজ হয়।

## 3. Important Production Metrics

আমাদের Dashboard-এর জন্য কয়েকটি Metric খুব গুরুত্বপূর্ণ।

|Metric|কী বোঝায়|
|---|---|
|`websocket_connections_active`|বর্তমানে কতটি WebSocket connection চালু|
|`websocket_connections_total`|মোট connection attempt|
|`websocket_messages_received_total`|কতটি message এসেছে|
|`websocket_messages_sent_total`|কতটি message পাঠানো হয়েছে|
|`websocket_message_errors_total`|কতটি message processing error হয়েছে|
|`websocket_message_latency_seconds`|Message processing-এ কত সময় লাগছে|
|`outbox_pending_events`|কতটি Outbox Event অপেক্ষায় আছে|
|`outbox_publish_failures_total`|কতবার Event publish ব্যর্থ হয়েছে|
|`redis_up`|Redis সচল কি না|

এগুলো আমাদের application-specific Metric-এর উদাহরণ। এগুলো Django Channels নিজে থেকে তৈরি করে না; আমাদের instrumentation যোগ করতে হবে।

## 4. Prometheus Integration

Prometheus দিয়ে application metrics সংগ্রহ করব।

Install:

```
pip install prometheus-client
```

`ecommerce/metrics.py`

```
from prometheus_client import Counter, Gauge, Histogram

WEBSOCKET_ACTIVE = Gauge(
    "websocket_connections_active",
    "Currently active WebSocket connections",
    ["consumer"]
)

WEBSOCKET_CONNECTIONS = Counter(
    "websocket_connections_total",
    "Total WebSocket connection attempts",
    ["consumer", "result"]
)

WEBSOCKET_MESSAGES = Counter(
    "websocket_messages_total",
    "Total WebSocket messages",
    ["consumer", "direction", "result"]
)

WEBSOCKET_LATENCY = Histogram(
    "websocket_message_latency_seconds",
    "WebSocket message processing time",
    ["consumer"]
)

OUTBOX_PENDING = Gauge(
    "outbox_pending_events",
    "Number of pending outbox events"
)

OUTBOX_FAILURES = Counter(
    "outbox_publish_failures_total",
    "Outbox publish failures"
)
```

এই Metric-গুলো আমাদের application-এর বিভিন্ন অংশ থেকে update করতে হবে।

### 4.1 Connection Count Track করা

`orders/consumers.py`

```
from ecommerce.metrics import (
    WEBSOCKET_ACTIVE,
    WEBSOCKET_CONNECTIONS,
)

async def connect(self):
    if not self.scope["user"].is_authenticated:
        WEBSOCKET_CONNECTIONS.labels(
            consumer="order",
            result="rejected"
        ).inc()

        await self.close(code=4401)
        return

    # Existing authorization check goes here.

    self.metrics_connected = False

    await self.channel_layer.group_add(
        self.group_name,
        self.channel_name
    )

    await self.accept()

    self.metrics_connected = True

    WEBSOCKET_ACTIVE.labels(
        consumer="order"
    ).inc()

    WEBSOCKET_CONNECTIONS.labels(
        consumer="order",
        result="accepted"
    ).inc()
```

Disconnect:

```
async def disconnect(self, close_code):
    if getattr(self, "metrics_connected", False):
        WEBSOCKET_ACTIVE.labels(
            consumer="order"
        ).dec()

        self.metrics_connected = False

    # Existing group_discard logic
```

গুরুত্বপূর্ণ

এই Gauge প্রতিটি Daphne process-এর local memory-তে থাকে। একাধিক Daphne worker থাকলে সব worker-এর metric Prometheus-এ আলাদাভাবে scrape করতে হবে এবং aggregate করতে হবে। Process restart হলে Gauge reset হবে। এটি global connection registry নয়।

### 4.2 Message Processing Latency

Message processing কত সময় নিচ্ছে তা মাপব।

```
import time

from ecommerce.metrics import WEBSOCKET_LATENCY


async def receive_json(self, content):
    start = time.perf_counter()

    try:
        # Existing validation
        # Existing business logic
        # Existing ACK / resume handling

        pass

    finally:
        WEBSOCKET_LATENCY.labels(
            consumer="order"
        ).observe(
            time.perf_counter() - start
        )
```

এটি একটি instrumentation pattern। আপনার existing `receive_json()`-এর logic-এর জায়গায় `pass` বসাবেন না; সেই logic-কে `try/finally`-এর মধ্যে রাখবেন।

## 5. Metrics Endpoint তৈরি করা

Prometheus যেন Django application থেকে metrics সংগ্রহ করতে পারে, তার জন্য একটি endpoint দরকার।

`ecommerce/metrics_views.py`

```
from django.http import HttpResponse
from prometheus_client import (
    CONTENT_TYPE_LATEST,
    generate_latest,
)


def metrics_view(request):
    response = HttpResponse(
        generate_latest(),
        content_type=CONTENT_TYPE_LATEST,
    )

    return response
```

`ecommerce/urls.py`

```
from django.urls import path
from .metrics_views import metrics_view

urlpatterns = [
    path("internal/metrics/", metrics_view),
]
```

এখন endpoint:

```
http://localhost:8000/internal/metrics/
```

এটি production-এ public internet-এর জন্য উন্মুক্ত রাখবেন না। Prometheus বা trusted monitoring network-এর জন্য সীমাবদ্ধ রাখুন। Metrics endpoint-এ user ID, order ID-এর মতো high-cardinality label যোগ করবেন না।

## 6. Outbox Monitoring

আমাদের Phase 4-এর Outbox Worker-এর জন্য monitoring খুব জরুরি।

যদি Redis বন্ধ থাকে, তাহলে Outbox Event publish হতে পারবে না। Pending Event বাড়তে থাকবে।

`notifications/monitoring.py`

```
from django.db.models import Q
from django.utils import timezone

from .models import OutboxEvent
from ecommerce.metrics import OUTBOX_PENDING


def update_outbox_metrics():
    pending = OutboxEvent.objects.filter(
        Q(is_published=False),
        Q(next_attempt_at__lte=timezone.now())
    ).count()

    OUTBOX_PENDING.set(pending)
```

Outbox Worker-এর periodic monitoring task থেকে এই function call করতে পারেন।

যেসব Metric monitor করবেন:

- Pending Event Count
    
- Oldest Pending Event Age
    
- Publish Failure Count
    
- Retry Count
    
- Event Publish Duration
    

শুধু Pending Count দেখলে হবে না। একটি Event অনেকক্ষণ ধরে আটকে থাকলেও সেটি গুরুত্বপূর্ণ সমস্যা।

## 7. Redis Monitoring

আমাদের Django Channels-এর Redis Channel Layer-এর ওপর নির্ভরশীল। Redis সমস্যা করলে WebSocket broadcast-ও প্রভাবিত হতে পারে।

Redis CLI দিয়ে পরীক্ষা:

```
redis-cli ping
```

সফল হলে:

```
PONG
```

Redis-এর অবস্থা দেখতে:

```
redis-cli INFO
```

কিছু গুরুত্বপূর্ণ Redis metric:

|Metric|অর্থ|
|---|---|
|`used_memory`|Redis কত memory ব্যবহার করছে|
|`connected_clients`|Redis-এ কত client connected|
|`blocked_clients`|কত client blocking operation-এ আছে|
|`rejected_connections`|কত connection reject হয়েছে|
|`instantaneous_ops_per_sec`|প্রতি সেকেন্ডে Redis operation|
|`keyspace_hits`|Cache key hit|
|`keyspace_misses`|Cache key miss|

`channels_redis`-এর channel layer key এবং সাধারণ cache key একই Redis instance-এ থাকলে memory ও eviction policy বিশেষভাবে পরীক্ষা করতে হবে। Channel layer-এর data অপ্রত্যাশিতভাবে evict হলে message delivery সমস্যা হতে পারে।

## 8. Grafana Dashboard

Grafana দিয়ে Prometheus metrics সুন্দর Dashboard-এ দেখতে পারব।

[Set up and observe a Spring Boot application with Grafana Cloud, Prometheus, and OpenTelemetry | Grafana Labs](https://images.openai.com/static-rsc-4/jSFKw49JCpWrWcf_zG1n1enwWi54laQj_3YAMk551z_NF9_-5nmf02g2294aCymgGJrGBUemn9BmD9JD5QHnmcv570chjQZrTdEwB1r-_mzMHS_UiCRwpmw-2xtE_izdSYKoP4FVj-lsVI2SABd4ZNAKzeo5d6uwr32Y_I_0Stg?purpose=inline)

[Setup Redis Monitoring with Grafana in Docker Compose | by IT | Medium](https://images.openai.com/static-rsc-4/8h_v25i7mseI_xSfvEV56Dv9_WMGi965EeIbI4zt8cLMoLWLvQoOCAPdpSiWGUG18ZVrilkEaGMgSHkpPfKL-XBSR6gy9BVlMsAmkZGLa9J-6EZn00MleSx4ix-GnuEBz0AppMyZ4-76sJVGvqf8nDO6AKxLlSUr6bO_Eib6Uu0?purpose=inline)

[Application Observability | Grafana Cloud | Grafana Labs](https://images.openai.com/static-rsc-4/vP4A5d2xZirEeuQWg2LDfR-7pI9Hsq3k4IB9-lTpq5YU2cr5zwKI01I_31Jg53Ghe5kI-SyBX9Z8QPwqG4UDsT89QK_luINIW2KiGm4QKrzm8Wy080M0vS68nydrx7LD7cXzFO4XB2-1eLQ9T2docf3jS-QBciRA_qInzRKRGjo?purpose=inline)

7

আমাদের E-commerce Dashboard-এর জন্য এই Panel-গুলো তৈরি করা যায়:

1. Active WebSocket Connections
    
2. WebSocket Message Rate
    
3. Message Error Rate
    
4. Message Latency — p95
    
5. Redis Memory Usage
    
6. Redis Connected Clients
    
7. Outbox Pending Events
    
8. Oldest Pending Event Age
    

উদাহরণ PromQL:

```
websocket_connections_active
```

প্রতি সেকেন্ডে message:

```
rate(websocket_messages_total[5m])
```

Message processing latency-এর p95:

```
histogram_quantile(
  0.95,
  sum by (le) (
    rate(websocket_message_latency_seconds_bucket[5m])
  )
)
```

Outbox pending events:

```
outbox_pending_events
```

Prometheus histogram-এর bucket configuration যথাযথ না হলে latency quantile-ও যথাযথ হবে না।

## 9. Health Checks

Application চালু আছে কি না এবং Redis-এর মতো dependency কাজ করছে কি না—দুটো আলাদা করে পরীক্ষা করব।

`ecommerce/health.py`

```
from django.http import JsonResponse
from django.db import connection
from django.core.cache import cache


def health_check(request):
    checks = {}

    # Database check
    try:
        with connection.cursor() as cursor:
            cursor.execute("SELECT 1")
        checks["database"] = "ok"
    except Exception:
        checks["database"] = "error"

    # Cache / Redis check
    try:
        cache.set("health_check", "ok", timeout=10)
        checks["cache"] = (
            "ok" if cache.get("health_check") == "ok"
            else "error"
        )
    except Exception:
        checks["cache"] = "error"

    healthy = all(
        value == "ok" for value in checks.values()
    )

    return JsonResponse(
        {
            "status": "ok" if healthy else "error",
            "checks": checks,
        },
        status=200 if healthy else 503,
    )
```

`ecommerce/urls.py`

```
from django.urls import path
from .health import health_check

urlpatterns = [
    path("health/", health_check),
]
```

এখন:

```
GET /health/
```

সম্ভাব্য response:

```
{
  "status": "ok",
  "checks": {
    "database": "ok",
    "cache": "ok"
  }
}
```

নোট: এই উদাহরণে `cache` পরীক্ষা হচ্ছে, সরাসরি Channels-এর Redis channel layer পরীক্ষা নয়। Production-এ channel layer-এর জন্য আলাদা synthetic test বা controlled health probe রাখুন। Health endpoint-এ বিস্তারিত exception বা secret প্রকাশ করবেন না।

## 10. Error Tracking

Sentry দিয়ে Production error track করা যায়।

Install:

```
pip install sentry-sdk
```

`ecommerce/settings.py` বা application startup configuration-এ:

```
import os
import sentry_sdk

sentry_sdk.init(
    dsn=os.environ.get("SENTRY_DSN"),
    traces_sample_rate=0.1,
)
```

এখানে `traces_sample_rate=0.1` মানে sampled tracing-এর জন্য আনুমানিক ১০% transaction নির্বাচন করা হবে। এটি error capture-এর sample rate নয়।

Sentry-তে দেখতে পারবেন:

- Exception ও stack trace
    
- Error frequency
    
- কোন endpoint-এ error হচ্ছে
    
- Performance bottleneck
    
- Release অনুযায়ী error পরিবর্তন
    

Sentry-তে event পাঠানোর আগে sensitive data scrubbing configure করুন।

## 11. Distributed Tracing

ধরা যাক Customer একটি Order তৈরি করল।

এরপর:

```
Customer
   |
   v
Django REST API
   |
   v
PostgreSQL
   |
   v
Outbox Worker
   |
   v
Redis
   |
   v
Daphne
   |
   v
Admin Browser
```

এখন প্রশ্ন হলো—এই পুরো flow-তে কোথায় বেশি সময় লাগছে?

Distributed tracing-এর মাধ্যমে একটি operation-এর বিভিন্ন অংশে সময় মাপা যায়। এজন্য OpenTelemetry ব্যবহার করতে পারেন।

Official documentation:

[OpenTelemetry Documentation](https://opentelemetry.io/docs/?utm_source=chatgpt.com)

Production-এ trace context API request থেকে Outbox Worker এবং downstream operation-এ propagate করার ব্যবস্থা করতে হবে। WebSocket connection দীর্ঘস্থায়ী হওয়ায় প্রতিটি message-কে আলাদা span হিসেবে trace করা অনেক সময় বেশি কার্যকর।

## 12. Alerting — সমস্যা হলে Notification

শুধু Dashboard দেখলেই হবে না। সমস্যা হলে স্বয়ংক্রিয় Alert আসা উচিত।

কিছু উদাহরণ Alert Rule:

|Condition|Alert|
|---|---|
|Redis unavailable|Critical|
|Outbox pending বেশি|Warning|
|Message error rate বেড়ে গেছে|Warning|
|p95 latency বেড়ে গেছে|Warning|
|Active connection হঠাৎ কমে গেছে|Warning|
|Database unavailable|Critical|

Prometheus Alerting Rule-এর উদাহরণ:

`monitoring/alerts.yml`

```
groups:
  - name: ecommerce-alerts

    rules:
      - alert: RedisUnavailable
        expr: redis_up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Redis is unavailable"

      - alert: OutboxBacklog
        expr: outbox_pending_events > 100
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Outbox queue is growing"

      - alert: HighWebSocketLatency
        expr: |
          histogram_quantile(
            0.95,
            sum by (le) (
              rate(
                websocket_message_latency_seconds_bucket[5m]
              )
            )
          ) > 1
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "WebSocket p95 latency is above 1 second"
```

এগুলো উদাহরণ threshold। বাস্তবে Traffic, SLA ও স্বাভাবিক baseline অনুযায়ী threshold ঠিক করতে হবে।

## 13. Monitoring Architecture

Django + Daphne + Redis + PostgreSQL + Outbox Worker

Application ও Infrastructure

Logs / Metrics / Traces

Logs

Log collector

Metrics

Prometheus

Traces

OpenTelemetry

Grafana + Alerting

Dashboard, Visualization ও Alerts

Developer / Operations Team

## 14. Project Folder Structure

আমাদের monitoring-related files এভাবে সাজানো যেতে পারে:

```
ecommerce/
│
├── ecommerce/
│   ├── settings.py
│   ├── urls.py
│   ├── metrics.py
│   ├── metrics_views.py
│   └── health.py
│
├── orders/
│   ├── consumers.py
│   └── monitoring.py
│
├── notifications/
│   ├── models.py
│   ├── monitoring.py
│   └── management/
│       └── commands/
│           └── run_outbox_worker.py
│
└── monitoring/
    ├── prometheus.yml
    └── alerts.yml
```

## 15. Production Monitoring Checklist

- Django structured logging চালু
    
- WebSocket connection metrics সংগ্রহ
    
- Message processing latency track
    
- Message error count track
    
- Redis health ও memory monitor
    
- Outbox pending count monitor
    
- Oldest pending event age track
    
- Health check endpoint তৈরি
    
- Prometheus scrape configure
    
- Grafana dashboard তৈরি
    
- Critical alert configure
    
- Sentry error tracking configure
    
- Sensitive data log ও metrics থেকে বাদ
    
- Multi-worker metrics সঠিকভাবে aggregate
    

## 16. Quick Revision

|Technology|মূল কাজ|
|---|---|
|Django Logging|Application event রেকর্ড|
|Prometheus|Metrics সংগ্রহ|
|Grafana|Metrics Dashboard|
|Redis INFO|Redis health ও performance তথ্য|
|Sentry|Error tracking|
|OpenTelemetry|Distributed tracing|
|Health Check|Service availability পরীক্ষা|
|Alerting|সমস্যা হলে notification|

## 17. Interactive Quiz

প্রশ্ন 1. Observability-এর তিনটি প্রধান Pillar কী?

HTML, CSS, JS

Logs, Metrics, Traces

Redis, Django, Nginx

প্রশ্ন 2. Prometheus-এর প্রধান কাজ কী?

Metrics সংগ্রহ

Database তৈরি

WebSocket connection তৈরি

প্রশ্ন 3. Grafana কী কাজে ব্যবহার হয়?

Authentication

Dashboard ও Visualization

ORM query

প্রশ্ন 4. Outbox Pending Events বাড়তে থাকলে কী বোঝাতে পারে?

সব Event দ্রুত publish হচ্ছে

Worker বা Redis-এ সমস্যা হতে পারে

Customer logout করেছে

প্রশ্ন 5. Distributed Tracing কী বুঝতে সাহায্য করে?

Request-এর কোন অংশে সময় লাগছে

User-এর password

CSS layout

উত্তর যাচাই করো

## 18. Official Documentation

- [Prometheus Documentation](https://prometheus.io/docs/introduction/overview/?utm_source=chatgpt.com)
    
- [Grafana Documentation](https://grafana.com/docs/?utm_source=chatgpt.com)
    
- [Sentry Documentation](https://docs.sentry.io/?utm_source=chatgpt.com)
    
- [OpenTelemetry Documentation](https://opentelemetry.io/docs/?utm_source=chatgpt.com)
    
- [Redis Management](https://redis.io/docs/latest/operate/oss_and_stack/management/?utm_source=chatgpt.com)
    

## পরবর্তী Phase: Phase 7 — Final Production Project & Deployment Audit

পরবর্তী Phase-এ আমাদের পুরো Real-time E-commerce Dashboard একসঙ্গে যাচাই করব:

1. Complete Architecture Review
    
2. Django + Daphne + Redis Integration
    
3. PostgreSQL ও Outbox Reliability
    
4. Admin Notification ও Customer Tracking
    
5. Security Audit
    
6. Monitoring Dashboard
    
7. Production Deployment Checklist
    
8. Final End-to-End Testing
    

Phase 6 সম্পন্ন। এবার আমাদের লক্ষ্য হবে সবগুলো অংশ একত্র করে Production-ready project হিসেবে যাচাই করা।

---
# Phase 7 — Final Production Project & Deployment Audit

এই Phase-এ আমাদের Django Channels Real-time E-commerce Dashboard Project-এর সবগুলো অংশ একসঙ্গে Review, Test এবং Production Deployment-এর জন্য Audit করব।

আগের Phase-গুলোতে আমরা তৈরি করেছি:

1. Channel Layers ও Redis
    
2. Sessions ও Authentication
    
3. WebSocket Security
    
4. Testing ও Deployment
    
5. Performance Optimization
    
6. Scaling ও Advanced WebSocket Architecture
    
7. Complete E-commerce Dashboard
    
8. Admin Real-time Notifications
    
9. Reliability ও Event Replay
    
10. Advanced Security
    
11. Production Monitoring & Observability
    

এখন লক্ষ্য হলো—কোনো গুরুত্বপূর্ণ অংশ বাদ পড়েছে কি না, একাধিক Server-এ কাজ করবে কি না, এবং ব্যর্থতা ঘটলে কীভাবে Recovery হবে তা যাচাই করা।

## 1. Final System Architecture

Customer Browser + Admin Dashboard

REST API / WebSocket / HTTPS / WSS

Nginx Load Balancer

TLS, Routing, WebSocket Upgrade

Daphne 1

Daphne 2

Django + Channels

REST API, Consumers, Authentication, Authorization

Redis

Channel Layer

PostgreSQL

Orders, Events, Outbox, Receipts

Outbox Worker + Monitoring

Retry, ACK, Replay, Prometheus, Grafana, Logs

এখানে একটি গুরুত্বপূর্ণ বিষয়: WebSocket message হলো real-time delivery mechanism; PostgreSQL হলো business data ও event history-এর স্থায়ী উৎস। Redis-কে permanent event database হিসেবে ব্যবহার করব না।

## 2. Final Project Folder Structure

প্রস্তাবিত project structure:

```
ecommerce/
│
├── ecommerce/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   ├── wsgi.py
│   ├── metrics.py
│   └── health.py
│
├── orders/
│   ├── models.py
│   ├── views.py
│   ├── serializers.py
│   ├── consumers.py
│   ├── routing.py
│   ├── services.py
│   └── tests/
│
├── notifications/
│   ├── models.py
│   ├── consumers.py
│   ├── routing.py
│   ├── services.py
│   ├── monitoring.py
│   └── management/
│       └── commands/
│           └── run_outbox_worker.py
│
├── frontend/
│   ├── admin-dashboard.js
│   └── order-tracking.js
│
├── monitoring/
│   ├── prometheus.yml
│   └── alerts.yml
│
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── .env.example
```

এটি একটি প্রস্তাবিত organization; আগের Phase-এ তৈরি করা সব file-এর নাম বা location ঠিক এমন নাও হতে পারে।

## 3. Production Settings Audit

`ecommerce/settings.py`

```
import os

DEBUG = False

SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]

ALLOWED_HOSTS = [
    "shop.example.com",
    "admin.example.com",
]

CSRF_TRUSTED_ORIGINS = [
    "https://shop.example.com",
    "https://admin.example.com",
]

SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True

SESSION_COOKIE_HTTPONLY = True
SESSION_COOKIE_SAMESITE = "Lax"

CSRF_COOKIE_SAMESITE = "Lax"
```

Redis Channel Layer:

```
CHANNEL_LAYERS = {
    "default": {
        "BACKEND": "channels_redis.core.RedisChannelLayer",
        "CONFIG": {
            "hosts": [
                os.environ["REDIS_URL"]
            ],
            "capacity": 100,
            "expiry": 60,
        },
    },
}
```

Production configuration-এ নিশ্চিত করুন:

- Secret key environment variable থেকে আসছে।
    
- Debug বন্ধ।
    
- Database credentials source code-এ নেই।
    
- Redis URL secret হিসেবে সংরক্ষিত।
    
- HTTPS এবং WSS সক্রিয়।
    
- Allowed hosts ও Origin নির্দিষ্ট।
    
- Static files ও media files সঠিকভাবে serve হচ্ছে।
    

`capacity` ও `expiry`-এর মান workload অনুযায়ী tune করবেন। এগুলো reliability guarantee নয়; channel layer message হারানোর ঝুঁকি এবং queue pressure বোঝার জন্য monitoring প্রয়োজন।

## 4. ASGI Configuration Audit

`ecommerce/asgi.py`

```
import os

os.environ.setdefault(
    "DJANGO_SETTINGS_MODULE",
    "ecommerce.settings"
)

from django.core.asgi import get_asgi_application

django_asgi_app = get_asgi_application()

from channels.auth import AuthMiddlewareStack
from channels.routing import ProtocolTypeRouter, URLRouter
from channels.security.websocket import OriginValidator

from orders.routing import websocket_urlpatterns as order_routes
from notifications.routing import websocket_urlpatterns as notification_routes

websocket_routes = order_routes + notification_routes

application = ProtocolTypeRouter({
    "http": django_asgi_app,

    "websocket": OriginValidator(
        AuthMiddlewareStack(
            URLRouter(websocket_routes)
        ),
        [
            "https://shop.example.com",
            "https://admin.example.com",
        ],
    ),
})
```

এখানে `get_asgi_application()` আগে call করা হয়েছে, যাতে Django app initialization-এর আগে model import সংক্রান্ত সমস্যা না হয়।

যাচাই করবেন:

- Order Consumer-এ Customer ownership check আছে।
    
- Admin Consumer-এ Staff permission check আছে।
    
- `disconnect()`-এ Group থেকে consumer remove হয়।
    
- Client নিজের ইচ্ছামতো group name পাঠাতে পারে না।
    
- `resume` এবং `ack` message-এ authorization check হয়।
    
- WebSocket routing path ও frontend URL একই।
    

## 5. Database Models Audit

আমাদের project-এ অন্তত এই ধরনের data model থাকার কথা:

|Model|দায়িত্ব|
|---|---|
|`Order`|Order-এর মূল তথ্য ও বর্তমান status|
|`OrderEvent`|Order status history ও sequence|
|`AdminNotification`|Admin-এর notification history|
|`OutboxEvent`|Publish করার অপেক্ষায় থাকা event|
|`DeliveryReceipt`|User-এর event ACK history|

সম্পর্কের ধারণা:

```
Order
  |
  +---- OrderEvent
  |
  +---- OutboxEvent

AdminNotification
  |
  +---- DeliveryReceipt
```

### Database Audit Checklist

- `event_id` unique কি না।
    
- `OrderEvent`-এর sequence/order স্থিতিশীল কি না।
    
- `DeliveryReceipt`-এ recipient + event unique constraint আছে কি না।
    
- `OutboxEvent`-এ retry ও publish status সংরক্ষিত হচ্ছে কি না।
    
- Order-এর Customer ownership field সঠিক কি না।
    
- Notification API শুধু সংশ্লিষ্ট recipient-এর data ফেরত দিচ্ছে কি না।
    
- প্রয়োজনীয় ForeignKey ও index আছে কি না।
    

উদাহরণ:

```
class DeliveryReceipt(models.Model):
    recipient = models.ForeignKey(
        "auth.User",
        on_delete=models.CASCADE
    )

    event_id = models.UUIDField()

    received_at = models.DateTimeField(
        auto_now_add=True
    )

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["recipient", "event_id"],
                name="unique_user_event_receipt"
            )
        ]
```

আপনার User model যদি custom হয়, তাহলে `"auth.User"`-এর পরিবর্তে `settings.AUTH_USER_MODEL` ব্যবহার করুন।

## 6. Outbox Worker Reliability Audit

Phase 4-এ আমরা Outbox Worker তৈরি করেছি। Production-এ এটি খুব গুরুত্বপূর্ণ।

সঠিক flow:

Database Transaction

Order + OrderEvent + OutboxEvent

Outbox Worker

Claim pending event

Redis group_send()

WebSocket Consumer

Browser receives event and sends ACK

DeliveryReceipt saved in database

Production-এ এই চারটি বিষয় বিশেষভাবে পরীক্ষা করবেন:

A. Worker Claiming

একাধিক Worker যেন একই Outbox Event একসঙ্গে process না করে। PostgreSQL-এ `select_for_update(skip_locked=True)` ব্যবহার করা যায়, অথবা lease/claim mechanism তৈরি করা যায়।

B. Retry

Redis publish ব্যর্থ হলে retry হবে। Retry delay বাড়বে এবং নির্দিষ্ট সর্বোচ্চ সীমা থাকবে। বারবার ব্যর্থ Event আলাদা করে alert করতে হবে।

C. Duplicate Event

Redis-এ message পৌঁছানোর পর Worker database-এ `is_published=True` save করার আগে crash করলে Event আবার publish হতে পারে।

তাই:

- `event_id` স্থায়ী রাখুন।
    
- Client ও Consumer-এ idempotency বজায় রাখুন।
    
- `DeliveryReceipt`-এ unique constraint রাখুন।
    
- Duplicate message-কে নিরাপদে handle করুন।
    

D. ACK-এর অর্থ

`group_send()` সফল হওয়া মানেই Browser message পেয়েছে—এমন নয়। ACK database-এ save হওয়ার পরেই নির্দিষ্ট user-এর receipt নিশ্চিত হবে।

## 7. Docker ও Service Deployment Audit

Production deployment-এ সাধারণত এই Service থাকবে:

```
nginx
  |
  +---- daphne
  |
  +---- django-api

redis
postgres
outbox-worker
prometheus
grafana
```

একটি basic Docker Compose service layout:

`docker-compose.yml`

```
services:

  redis:
    image: redis:7
    restart: unless-stopped

  web:
    build: .
    command: >
      gunicorn ecommerce.wsgi:application
      --bind 0.0.0.0:8000
    env_file:
      - .env
    depends_on:
      - redis
    restart: unless-stopped

  daphne:
    build: .
    command: >
      daphne -b 0.0.0.0 -p 8001
      ecommerce.asgi:application
    env_file:
      - .env
    depends_on:
      - redis
    restart: unless-stopped

  outbox-worker:
    build: .
    command: >
      python manage.py run_outbox_worker
    env_file:
      - .env
    depends_on:
      - redis
    restart: unless-stopped
```

এটি শেখার জন্য একটি basic service layout, সম্পূর্ণ production Compose নয়। Production-এ আরও configure করতে হবে:

- PostgreSQL service বা managed database
    
- Nginx TLS configuration
    
- Persistent database volume ও backup
    
- Redis persistence/HA strategy, প্রয়োজন অনুযায়ী
    
- Health checks
    
- Resource limits
    
- Internal network ও firewall
    
- Container image version pinning
    
- Secret management
    
- Log collection
    

`depends_on` service startup order নির্ধারণে সাহায্য করে, কিন্তু Redis বা Database সত্যিই ready—এ নিশ্চয়তা দেয় না। Health check এবং retry logic যোগ করুন।

### Daphne ও Gunicorn-এর কাজ আলাদা

|Server|কাজ|
|---|---|
|Gunicorn|WSGI HTTP application|
|Daphne|ASGI application, HTTP ও WebSocket|
|Nginx|Reverse proxy ও TLS termination|

আপনার HTTP API-ও ASGI stack দিয়ে চালাতে চাইলে Daphne-তেই HTTP ও WebSocket উভয় traffic চালানো যায়। Gunicorn WSGI এবং Daphne ASGI—দুটো ব্যবহার করা একটি সম্ভাব্য architecture, বাধ্যতামূলক নয়।

## 8. Nginx WebSocket Proxy Audit

একটি basic WebSocket proxy location:

```
location /ws/ {
    proxy_pass http://daphne_backend;

    proxy_http_version 1.1;

    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
}
```

Upstream:

```
upstream daphne_backend {
    server daphne1:8001;
    server daphne2:8001;
}
```

এটি basic configuration। বাস্তব deployment-এ TLS, health-aware load balancing, graceful shutdown, connection draining এবং timeout policy যাচাই করতে হবে। `proxy_read_timeout` বেশি রাখলেই connection সবসময় সচল থাকবে না; heartbeat ও reconnect mechanism-ও প্রয়োজন।

## 9. Final End-to-End Testing

এখন পুরো project-কে Customer ও Admin—দুই দিক থেকে পরীক্ষা করব।

## Test Scenario 1: Customer Order তৈরি করে

1. Customer login করবে।
    
2. Order API call করবে।
    
3. PostgreSQL-এ Order তৈরি হবে।
    
4. একই transaction-এ `OrderEvent` ও `OutboxEvent` তৈরি হবে।
    
5. Outbox Worker Event publish করবে।
    
6. Admin WebSocket-এ Notification পাবে।
    
7. Admin Notification history API-তেও Event দেখা যাবে।
    

Expected

Order এবং Outbox Event database-এ থাকবে; Admin notification delivery হবে।

## Test Scenario 2: Admin Order Status পরিবর্তন করে

1. Admin login করবে।
    
2. Admin Dashboard-এ Order দেখবে।
    
3. Status `processing` থেকে `shipped` করবে।
    
4. Database-এ Order ও OrderEvent update হবে।
    
5. Outbox Worker Event publish করবে।
    
6. Customer WebSocket-এ live update পাবে।
    
7. Customer ACK পাঠাবে।
    
8. DeliveryReceipt database-এ save হবে।
    

Expected

Customer refresh ছাড়াই status update দেখতে পাবে।

## Test Scenario 3: WebSocket Disconnect ও Replay

1. Customer tracking page খুলবে।
    
2. WebSocket connect হবে।
    
3. কয়েকটি status update আসবে।
    
4. Network disconnect হবে।
    
5. Admin আরও একটি status update করবে।
    
6. Customer reconnect করবে।
    
7. Browser `last_sequence` পাঠাবে।
    
8. Consumer পরবর্তী event replay করবে।
    
9. Customer নতুন sequence সংরক্ষণ করবে।
    

Expected

Disconnect-এর সময় তৈরি হওয়া event replay হবে, যদি event database-এ থাকে এবং replay retention-এর মধ্যে থাকে।

## Test Scenario 4: Redis Failure

1. Redis সাময়িকভাবে unavailable করুন।
    
2. Customer Order তৈরি করুন।
    
3. Database transaction সফল হচ্ছে কি না পরীক্ষা করুন।
    
4. Outbox Event pending থাকছে কি না দেখুন।
    
5. Redis পুনরায় চালু করুন।
    
6. Worker retry করছে কি না দেখুন।
    
7. Event publish ও ACK হচ্ছে কি না যাচাই করুন।
    

Expected

Redis সাময়িকভাবে বন্ধ থাকলেও Order data হারাবে না; Worker retry করে delivery পুনরায় শুরু করবে।

## 10. Deployment Commands

Deployment-এর আগে:

```
python manage.py check
```

Production checks:

```
python manage.py check --deploy
```

Migration তৈরি ও প্রয়োগ:

```
python manage.py makemigrations
python manage.py migrate
```

Static files:

```
python manage.py collectstatic --noinput
```

Automated tests:

```
python manage.py test
```

ASGI server:

```
daphne -b 0.0.0.0 -p 8001 ecommerce.asgi:application
```

Outbox Worker:

```
python manage.py run_outbox_worker
```

Production-এ এই process-গুলো Supervisor, systemd বা container orchestrator দিয়ে পরিচালনা করুন। Terminal-এ manually চালিয়ে রেখে দেওয়া নির্ভরযোগ্য deployment strategy নয়।

## 11. Backup ও Recovery Plan

Production-এ শুধু application চালু থাকলেই হবে না; database নষ্ট হলে Recovery Plan থাকতে হবে।

|Component|Backup / Recovery|
|---|---|
|PostgreSQL|নিয়মিত backup ও point-in-time recovery|
|Redis|Channel Layer-এর data-কে স্থায়ী business record হিসেবে ধরবেন না|
|OutboxEvent|PostgreSQL-এ সংরক্ষণ ও retry|
|OrderEvent|Event history retention policy|
|Media files|আলাদা backup|
|Environment secrets|নিরাপদ secret manager-এ সংরক্ষণ|

PostgreSQL backup-এর একটি উদাহরণ:

```
pg_dump -Fc ecommerce_db > ecommerce_backup.dump
```

Restore test:

```
pg_restore -d ecommerce_restore ecommerce_backup.dump
```

Backup তৈরি হয়েছে—এটুকু যথেষ্ট নয়। নিয়মিত আলাদা environment-এ restore করে পরীক্ষা করুন।

## 12. Production Deployment Audit Checklist

নিচের Checklist দিয়ে পুরো project audit করুন।

Audit Progress

# 0/28

Application

DEBUG=False এবং Secret Key environment থেকে আসে

Production database configuration সঠিক

Migrations সফলভাবে প্রয়োগ হয়েছে

Static ও media files সঠিকভাবে serve হচ্ছে

WebSocket

Daphne ASGI application চালু

Origin validation চালু

Authentication ও object-level authorization পরীক্ষা করা

Group join ও disconnect logic পরীক্ষা করা

Reconnect ও heartbeat কাজ করছে

Reliability

Outbox Worker process supervisor দিয়ে পরিচালিত

Retry ও duplicate event handling পরীক্ষা করা

ACK database-এ save হচ্ছে

Event Replay ও sequence cursor পরীক্ষা করা

Outbox backlog monitoring চালু

Security

HTTPS ও WSS চালু

Secure cookies ও CSRF protection চালু

Message validation ও size limit আছে

Rate limiting atomic implementation দিয়ে করা

Sensitive data log বা payload-এ নেই

Observability

Structured logging চালু

Prometheus metrics scrape হচ্ছে

Grafana dashboard তৈরি

Health check ও Redis monitoring আছে

Error tracking ও alerts configure করা

Operations

Database backup ও restore test সম্পন্ন

Redis recovery strategy নির্ধারিত

Deployment rollback plan আছে

Load test ও graceful shutdown test করা হয়েছে

0% checklist marked complete

Reset

এই Checklist-এ tick দেওয়া মানে তোমার নিজের audit অনুযায়ী item যাচাই হয়েছে। এটি স্বয়ংক্রিয় security বা deployment certification নয়।

## 13. গুরুত্বপূর্ণ Production Pitfalls

আগের Phase-গুলোর কিছু implementation Production-এ নেওয়ার আগে আরও শক্তিশালী করতে হবে।

|বিষয়|Production-এর জন্য করণীয়|
|---|---|
|Outbox Worker|Database lock দীর্ঘসময় ধরে না রেখে lease/claim mechanism বিবেচনা|
|Rate Limiting|Redis atomic counter বা Lua script ব্যবহার|
|Prometheus Gauge|একাধিক Daphne process-এর metric সঠিকভাবে aggregate|
|Metrics Endpoint|Trusted monitoring network-এ সীমাবদ্ধ|
|Health Check|Database, cache ও channel layer আলাদা করে পরীক্ষা|
|Event Replay|Pagination, retention ও sequence consistency|
|ACK|User-scoped authorization ও unique constraint|
|Redis|Memory, eviction policy ও availability monitor|
|Logging|Secret ও ব্যক্তিগত তথ্য redact|
|Deployment|Graceful shutdown, rollback ও restore test|

একটি গুরুত্বপূর্ণ সীমাবদ্ধতা: এই tutorial-এর code snippets একত্র করলেই সরাসরি Production-ready application হয়ে যায় না। তোমার বাস্তব Model, URL routing, permissions, database backend, frontend এবং environment configuration-এর সঙ্গে মিলিয়ে integration test করতে হবে।

## 14. Final Knowledge Quiz

প্রশ্ন 1. Business Order এবং OrderEvent স্থায়ীভাবে কোথায় রাখা উচিত?

Redis Channel Layer

PostgreSQL

Browser localStorage

প্রশ্ন 2. Outbox Worker Redis-এ Event publish করার পর DB update-এর আগে crash করলে কী হতে পারে?

Duplicate Event publish হতে পারে

Order নিজে থেকেই delete হবে

কোনো সমস্যা হতে পারে না

প্রশ্ন 3. WebSocket-এর জন্য কোন server ASGI application চালাতে পারে?

Daphne

শুধু Gunicorn WSGI

শুধু PostgreSQL

প্রশ্ন 4. Redis সাময়িকভাবে বন্ধ হলে কোন ব্যবস্থা Event delivery পুনরুদ্ধারে সাহায্য করবে?

শুধু Browser refresh

Outbox retry worker

CSS reload

প্রশ্ন 5. Database backup-এর পর সবচেয়ে জরুরি অতিরিক্ত কাজ কী?

Restore test করা

Backup file rename করা

সব log delete করা

Final Quiz Submit

## 15. Official Documentation

- [Django Channels](https://channels.readthedocs.io/en/stable/?utm_source=chatgpt.com)
    
- [Channels Deployment](https://channels.readthedocs.io/en/stable/deploying.html?utm_source=chatgpt.com)
    
- [Django Deployment Checklist](https://docs.djangoproject.com/en/stable/howto/deployment/checklist/?utm_source=chatgpt.com)
    
- [Docker Compose](https://docs.docker.com/compose/?utm_source=chatgpt.com)
    
- [Prometheus](https://prometheus.io/docs/?utm_source=chatgpt.com)
    
- [Grafana](https://grafana.com/docs/?utm_source=chatgpt.com)
    
- [PostgreSQL](https://www.postgresql.org/docs/?utm_source=chatgpt.com)
    

## 16. Django Channels Course — Final Revision

Phase 1–7 সম্পন্ন

|Phase|Topic|
|---|---|
|1|Channel Layers ও Redis|
|2|Sessions ও Authentication|
|3|Security|
|4|Testing ও Deployment|
|5|Performance Optimization ও Scaling|
|6|Advanced WebSocket Architecture|
|7|Complete E-commerce Project, Reliability, Monitoring ও Final Audit|

তোমার পরবর্তী বাস্তব কাজ: Checklist-এর সব item বাস্তবে পরীক্ষা করে একটি staging environment-এ সম্পূর্ণ End-to-End Test চালাও। বিশেষ করে Redis failure, Worker crash, duplicate event, reconnect এবং database restore পরীক্ষা করো।

তোমার বাস্তব project-এর `settings.py`, `asgi.py`, Models এবং Docker configuration দিলে সেগুলোর ওপর ভিত্তি করে একটি নির্দিষ্ট Production Code Review ও Deployment Audit করা যাবে।

---
# Next.js থেকে Django Channels-এর WebSocket endpoint integrate করা খুবই সহজ। DRF API-এর মতো `fetch()` ব্যবহার করবে না; WebSocket-এর জন্য JavaScript-এর `WebSocket()` constructor ব্যবহার করবে।

তোমার Django E-commerce project-এর ১০টি endpoint Next.js-এ কীভাবে connect করবে, ধাপে ধাপে দেখাচ্ছি।

## ১. Project architecture

Next.js Frontend

React Components + WebSocket Client

WebSocket connection

Django Channels

ASGI → routing.py → Consumer

Redis Channel Layer

Real-time event distribution

ধরি:

- Next.js চলছে: `http://localhost:3000`
    
- Django চলছে: `http://127.0.0.1:8000`
    
- WebSocket endpoint: `ws://127.0.0.1:8000/ws/orders/15/`
    

## ২. Next.js-এ WebSocket URL configure করো

Project root-এ `.env.local` তৈরি করো:

```
NEXT_PUBLIC_WS_URL=ws://127.0.0.1:8000
NEXT_PUBLIC_API_URL=http://127.0.0.1:8000
```

Production-এ HTTPS website হলে WebSocket URL হবে `wss://your-domain.com`।

## ৩. একটি reusable WebSocket Hook তৈরি করো

একই WebSocket connection logic বারবার না লিখে একটি custom hook তৈরি করতে পারো।

File: `src/hooks/useWebSocket.js`

```
"use client";

import { useEffect, useRef, useState } from "react";

export default function useWebSocket(endpoint) {
    const socketRef = useRef(null);

    const [data, setData] = useState(null);
    const [connected, setConnected] = useState(false);

    useEffect(() => {
        if (!endpoint) return;

        const baseUrl = process.env.NEXT_PUBLIC_WS_URL;

        const socket = new WebSocket(
            `${baseUrl}${endpoint}`
        );

        socketRef.current = socket;

        socket.onopen = () => {
            setConnected(true);
            console.log("WebSocket connected");
        };

        socket.onmessage = (event) => {
            const response = JSON.parse(event.data);
            setData(response);
        };

        socket.onclose = () => {
            setConnected(false);
            console.log("WebSocket disconnected");
        };

        socket.onerror = (error) => {
            console.error("WebSocket error:", error);
        };

        return () => {
            socket.close();
            socketRef.current = null;
        };

    }, [endpoint]);

    const sendMessage = (message) => {
        if (socketRef.current?.readyState === WebSocket.OPEN) {
            socketRef.current.send(JSON.stringify(message));
        }
    };

    return {
        data,
        connected,
        sendMessage,
    };
}
```

এই hook-এর সুবিধা:

- WebSocket connect করবে।
    
- Server থেকে message receive করবে।
    
- Connection status জানাবে।
    
- Client থেকে message পাঠাতে পারবে।
    
- Component unmount হলে connection close করবে।
    

এটি একটি minimal hook; reconnect এবং authentication handling পরে যোগ করতে হবে।

## ৪. Order Tracking integrate করো

File: `src/app/orders/[id]/tracking/page.jsx`

```
"use client";

import { useParams } from "next/navigation";
import useWebSocket from "@/hooks/useWebSocket";

export default function OrderTrackingPage() {

    const params = useParams();
    const orderId = params.id;

    const {
        data,
        connected
    } = useWebSocket(`/ws/orders/${orderId}/`);

    return (
        <div>
            <h1>Order Tracking</h1>

            <p>
                Connection:
                {connected ? " Connected" : " Disconnected"}
            </p>

            {data && (
                <div>
                    <h3>Live Order Update</h3>

                    <p>
                        Status: {data.data?.status}
                    </p>
                </div>
            )}
        </div>
    );
}
```

এখন browser-এ এই URL খুলবে:

```
http://localhost:3000/orders/15/tracking
```

Next.js স্বয়ংক্রিয়ভাবে Django-তে এই WebSocket endpoint-এ connect করবে:

```
ws://127.0.0.1:8000/ws/orders/15/
```

## ৫. বাকি ১০টি endpoint কীভাবে ব্যবহার করবে?

তোমার তৈরি করা reusable hook দিয়েই সবগুলো connect করতে পারবে।

|Feature|Next.js hook ব্যবহার|
|---|---|
|Order Tracking|`useWebSocket("/ws/orders/15/")`|
|Admin Notification|`useWebSocket("/ws/admin/notifications/")`|
|Customer Notification|`useWebSocket("/ws/notifications/")`|
|Live Chat|`useWebSocket("/ws/chat/10/")`|
|Product Stock|`useWebSocket("/ws/products/15/stock/")`|
|Live Cart|`useWebSocket("/ws/cart/")`|
|Payment Status|`useWebSocket("/ws/payments/20/")`|
|Delivery Tracking|`useWebSocket("/ws/delivery/5/")`|
|Admin Dashboard|`useWebSocket("/ws/admin/dashboard/")`|
|Live Product Update|`useWebSocket("/ws/products/")`|

এখানে `15`, `10`, `20`, `5` শুধু উদাহরণ ID।

## ৬. Next.js থেকে Django-তে message পাঠানো

ধরো Live Chat-এর ক্ষেত্রে client message পাঠাবে।

```
"use client";

import useWebSocket from "@/hooks/useWebSocket";

export default function ChatPage() {

    const {
        data,
        connected,
        sendMessage
    } = useWebSocket("/ws/chat/10/");

    const sendChat = () => {
        sendMessage({
            message: "Hello Django!"
        });
    };

    return (
        <div>
            <h2>Live Chat</h2>

            <p>
                {connected ? "Online" : "Offline"}
            </p>

            <button
                onClick={sendChat}
                disabled={!connected}
            >
                Send Message
            </button>

            <pre>
                {JSON.stringify(data, null, 2)}
            </pre>
        </div>
    );
}
```

Django Consumer-এ message receive করতে হবে:

```
async def receive_json(self, content):
    message = content.get("message")

    # Validate and authorize message here

    await self.send_json({
        "type": "chat_message",
        "message": message
    })
```

এটি শুধু demonstration। Production chat-এ message validate করে database-এ save করতে হবে এবং room membership যাচাই করতে হবে।

## ৭. Authentication-এর গুরুত্বপূর্ণ বিষয়

তোমার Django-তে যদি `AuthMiddlewareStack` ব্যবহার করা থাকে, তাহলে browser-এর WebSocket connection-এ একই domain-এর session cookie পাঠানো সম্ভব।

তবে মনে রাখবে:

- Next.js ও Django ভিন্ন origin হলে cookie-এর `SameSite`, `Secure`, domain এবং CORS/CSRF configuration ঠিক করতে হবে।
    
- WebSocket-এর ক্ষেত্রে Origin validation-ও configure করতে হবে।
    
- DRF JWT authentication নিজে থেকে Django Channels WebSocket-এ কাজ করে না।
    
- শুধু frontend থেকে পাঠানো `user_id` বিশ্বাস করবে না। Server-side authenticated user থেকে পরিচয় যাচাই করবে।
    

## ৮. তোমার Next.js project-এর recommended structure

```
frontend/
│
├── src/
│   ├── app/
│   │   ├── orders/
│   │   │   └── [id]/
│   │   │       └── tracking/
│   │   │           └── page.jsx
│   │   │
│   │   ├── chat/
│   │   ├── notifications/
│   │   └── admin/
│   │
│   ├── hooks/
│   │   └── useWebSocket.js
│   │
│   ├── services/
│   │   ├── api.js
│   │   └── websocket.js
│   │
│   └── components/
│       ├── OrderTracker.jsx
│       ├── NotificationBell.jsx
│       └── ChatBox.jsx
│
└── .env.local
```

## ৯. DRF API ও WebSocket একসঙ্গে ব্যবহার

E-commerce-এ সাধারণত দুটোই প্রয়োজন:

|কাজ|ব্যবহার|
|---|---|
|Product list load|DRF GET|
|Cart item add|DRF POST|
|Order create|DRF POST|
|Order history|DRF GET|
|Live order status|WebSocket|
|Live notification|WebSocket|
|Live chat|WebSocket|
|Live stock update|WebSocket|

Recommended flow:

1. Next.js DRF API দিয়ে Order তৈরি করবে।
    
2. Django database-এ Order save করবে।
    
3. Django Channels event publish করবে।
    
4. Next.js WebSocket দিয়ে live update পাবে।
    
5. Page refresh হলেও DRF API দিয়ে সর্বশেষ Order status load করতে পারবে।
    

পরবর্তী গুরুত্বপূর্ণ বিষয়: Next.js এবং Django আলাদা port-এ চললে Session Authentication ও WebSocket Cookie কীভাবে configure করতে হয়, সেটি শেখা দরকার। কারণ সেটি ঠিক না থাকলে WebSocket connect হলেও `scope["user"]` anonymous হতে পারে।

---
হ্যাঁ, অবশ্যই! Next.js + Django REST Framework + Django Channels—তিন জায়গাতেই JWT Authentication ব্যবহার করতে পারবে।

তবে একটা গুরুত্বপূর্ণ বিষয়: DRF-এর JWT authentication নিজে থেকে Django Channels WebSocket connection-এ কাজ করে না। WebSocket-এর জন্য আলাদা JWT Authentication Middleware তৈরি করতে হবে।

তোমার E-commerce project-এর জন্য architecture হবে:

Next.js Frontend

JWT Access Token

HTTP / HTTPS

Bearer Token

WS / WSS

JWT Authentication

DRF

JWT Authentication

Channels

Custom JWT Middleware

Django User

Authenticated user identity

## ১. WebSocket-এর জন্য JWT কীভাবে পাঠাবে?

Browser-এর native `WebSocket()` API-তে সরাসরি `Authorization` header সেট করা যায় না।

তাই তোমার জন্য সবচেয়ে ভালো পদ্ধতি:

Recommended

HttpOnly Cookie-তে JWT রাখা।

এতে:

- Next.js login করার সময় Django JWT তৈরি করবে।
    
- Django access token HttpOnly cookie-তে রাখবে।
    
- Browser WebSocket handshake-এর সময় cookie স্বয়ংক্রিয়ভাবে পাঠাবে।
    
- Django Channels middleware JWT যাচাই করবে।
    
- যাচাই সফল হলে `scope["user"]` authenticated user হবে।
    

URL-এ JWT পাঠানোর প্রয়োজন হবে না।

## ২. Django-তে JWT package install

আমরা `djangorestframework-simplejwt` ব্যবহার করব।

```
pip install djangorestframework-simplejwt
```

`settings.py`

```
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework_simplejwt.authentication.JWTAuthentication",
    ],
}
```

## ৩. WebSocket JWT Middleware তৈরি করো

File: `config/middleware.py`

```
from channels.middleware import BaseMiddleware
from channels.db import database_sync_to_async

from rest_framework_simplejwt.tokens import AccessToken
from rest_framework_simplejwt.exceptions import TokenError

from django.contrib.auth import get_user_model
from http.cookies import SimpleCookie


@database_sync_to_async
def get_user_from_token(token):
    try:
        access_token = AccessToken(token)

        User = get_user_model()

        return User.objects.get(
            id=access_token["user_id"]
        )

    except (TokenError, KeyError, User.DoesNotExist):
        return None


class JWTAuthMiddleware(BaseMiddleware):

    async def __call__(self, scope, receive, send):

        headers = dict(scope["headers"])

        cookie_header = headers.get(b"cookie", b"").decode()

        cookies = SimpleCookie()
        cookies.load(cookie_header)

        token = None

        if "access_token" in cookies:
            token = cookies["access_token"].value

        scope["user"] = (
            await get_user_from_token(token)
            if token else None
        )

        return await super().__call__(
            scope, receive, send
        )
```

এখানে `access_token` হলো cookie-এর নাম। তোমার login endpoint-এও একই নাম ব্যবহার করতে হবে।

## ৪. ASGI-তে Middleware connect করো

File: `config/asgi.py`

```
import os

from django.core.asgi import get_asgi_application

os.environ.setdefault(
    "DJANGO_SETTINGS_MODULE",
    "config.settings"
)

django_asgi_app = get_asgi_application()

from channels.routing import ProtocolTypeRouter, URLRouter
from channels.security.websocket import OriginValidator

from config.middleware import JWTAuthMiddleware
from config.routing import websocket_urlpatterns


application = ProtocolTypeRouter({

    "http": django_asgi_app,

    "websocket": OriginValidator(
        JWTAuthMiddleware(
            URLRouter(websocket_urlpatterns)
        ),
        ["http://localhost:3000"],
    ),

})
```

এখানে শুধু তোমার অনুমোদিত frontend origin গ্রহণ করা হচ্ছে। Production-এ নিজের HTTPS frontend origin বসাবে।

## ৫. Consumer-এ authenticated user যাচাই করো

File: `orders/consumers.py`

```
from channels.generic.websocket import AsyncJsonWebsocketConsumer


class OrderConsumer(AsyncJsonWebsocketConsumer):

    async def connect(self):

        user = self.scope["user"]

        if not user or not user.is_authenticated:
            await self.close(code=4001)
            return

        self.order_id = self.scope["url_route"]["kwargs"]["order_id"]

        # এখানে database থেকে Order ownership যাচাই করবে
        allowed = await self.check_order_permission(
            user.id,
            self.order_id
        )

        if not allowed:
            await self.close(code=4003)
            return

        self.group_name = f"order_{self.order_id}"

        await self.channel_layer.group_add(
            self.group_name,
            self.channel_name
        )

        await self.accept()

    async def disconnect(self, close_code):

        if hasattr(self, "group_name"):
            await self.channel_layer.group_discard(
                self.group_name,
                self.channel_name
            )
```

`check_order_permission()` এখানে তোমার database ownership-checking method হবে। সেটি `database_sync_to_async` দিয়ে implement করতে হবে।

## ৬. Next.js থেকে WebSocket connect

যদি Django login endpoint `access_token` HttpOnly cookie সেট করে, তাহলে:

```
"use client";

const socket = new WebSocket(
    "ws://127.0.0.1:8000/ws/orders/15/"
);

socket.onopen = () => {
    console.log("JWT authenticated WebSocket connected");
};

socket.onmessage = (event) => {
    console.log(JSON.parse(event.data));
};
```

Browser স্বয়ংক্রিয়ভাবে matching cookie পাঠাবে। JavaScript থেকে HttpOnly cookie পড়তে বা সেট করতে হবে না।

## ৭. Security checklist

- JWT access token HttpOnly cookie-তে রাখবে।
    
- Production-এ `Secure=True` ব্যবহার করবে।
    
- Cookie-এর `SameSite` ও domain configuration ঠিক করবে।
    
- WebSocket Origin validation চালু রাখবে।
    
- Token expiry এবং invalid token যাচাই করবে।
    
- প্রতিটি Consumer-এ resource ownership যাচাই করবে।
    
- URL query parameter-এ JWT পাঠাবে না; এতে logs বা monitoring-এ token ফাঁস হতে পারে।
    
- JWT revoke/refresh এবং logout-এর ব্যবস্থা রাখবে।
    

একটি গুরুত্বপূর্ণ বিষয়: Next.js `localhost:3000` এবং Django `127.0.0.1:8000` ব্যবহার করলে host আলাদা। Cookie sharing-এর জন্য development-এ একই hostname ব্যবহার করো—যেমন দুটোতেই `localhost`। আলাদা site হলে `SameSite=None; Secure` এবং HTTPS প্রয়োজন হতে পারে।

## তোমার E-commerce project-এর জন্য recommended authentication flow

1. Next.js → Django login API।
    
2. Django → JWT তৈরি করে HttpOnly cookie সেট করবে।
    
3. Next.js → DRF API-তে request পাঠাবে।
    
4. Django DRF → JWT যাচাই করবে।
    
5. Next.js → WebSocket connect করবে।
    
6. Django Channels middleware → JWT যাচাই করে `scope["user"]` সেট করবে।
    
7. Consumer → user permission যাচাই করে connection accept করবে।
    

পরবর্তী ধাপে সবচেয়ে ভালো হবে: Login API, JWT Cookie, Refresh Token, Logout এবং WebSocket JWT Middleware—সব একসঙ্গে একটি সম্পূর্ণ working authentication system তৈরি করা।

----
আমরা তোমার Next.js + Django REST Framework + Django Channels E-commerce project-এর জন্য সম্পূর্ণ JWT Authentication System তৈরি করব।

এখানে থাকবে:

1. Login API
2. Access Token ও Refresh Token
3. HttpOnly JWT Cookies
4. DRF Cookie-based Authentication
5. Refresh Token API
6. Logout API
7. WebSocket JWT Middleware
8. Next.js থেকে Login, API Request ও WebSocket Connection

আমরা `djangorestframework-simplejwt` ব্যবহার করব।

## ১. Authentication architecture

Next.js Frontend

Login / API / WebSocket

DRF

Login, Refresh, Logout

Channels

JWT Middleware

Django User Authentication

Authenticated user + permissions

Token strategy:

| Token         | Cookie          | মেয়াদ (উদাহরণ)               |
| ------------- | --------------- | ---------------------------- |
| Access Token  | `access_token`  | ১০ মিনিট                     |
| Refresh Token | `refresh_token` | ৭ দিন                        |
| CSRF Token    | `csrftoken`     | Django configuration অনুযায়ী |

Access Token দিয়ে API ও WebSocket authenticate হবে। Access Token expire হলে Refresh Token দিয়ে নতুন token নেওয়া হবে।

## ২. Package install

Django project-এর virtual environment-এ:

```
pip install django djangorestframework
pip install djangorestframework-simplejwt
pip install channels channels-redis daphne
pip install django-cors-headers
```

Refresh Token blacklist করতে SimpleJWT-এর blacklist app ব্যবহার করব।

## ৩. Django settings configure করো

File: `config/settings.py`

```
INSTALLED_APPS = [    "daphne",    "django.contrib.admin",    "django.contrib.auth",    "django.contrib.contenttypes",    "django.contrib.sessions",    "django.contrib.messages",    "django.contrib.staticfiles",    "rest_framework",    "rest_framework_simplejwt",    "rest_framework_simplejwt.token_blacklist",    "channels",    "corsheaders",    "accounts",    "orders",]
```

Middleware:

```
MIDDLEWARE = [    "django.middleware.security.SecurityMiddleware",    "corsheaders.middleware.CorsMiddleware",    "django.contrib.sessions.middleware.SessionMiddleware",    "django.middleware.common.CommonMiddleware",    "django.middleware.csrf.CsrfViewMiddleware",    "django.contrib.auth.middleware.AuthenticationMiddleware",    "django.contrib.messages.middleware.MessageMiddleware",    "django.middleware.clickjacking.XFrameOptionsMiddleware",]
```

Next.js development address:

```
ALLOWED_HOSTS = [    "localhost",    "127.0.0.1",]CORS_ALLOWED_ORIGINS = [    "http://localhost:3000",]CORS_ALLOW_CREDENTIALS = TrueCSRF_TRUSTED_ORIGINS = [    "http://localhost:3000",]
```

REST Framework:

```
REST_FRAMEWORK = {    "DEFAULT_AUTHENTICATION_CLASSES": [        "accounts.authentication.CookieJWTAuthentication",    ],    "DEFAULT_PERMISSION_CLASSES": [        "rest_framework.permissions.IsAuthenticated",    ],}
```

JWT settings:

```
from datetime import timedeltaSIMPLE_JWT = {    "ACCESS_TOKEN_LIFETIME": timedelta(minutes=10),    "REFRESH_TOKEN_LIFETIME": timedelta(days=7),    "ROTATE_REFRESH_TOKENS": True,    "BLACKLIST_AFTER_ROTATION": True,    "AUTH_HEADER_TYPES": ("Bearer",),    "UPDATE_LAST_LOGIN": True,}
```

Channels configuration:

```
ASGI_APPLICATION = "config.asgi.application"CHANNEL_LAYERS = {    "default": {        "BACKEND": "channels_redis.core.RedisChannelLayer",        "CONFIG": {            "hosts": [                ("127.0.0.1", 6379),            ],        },    },}
```

## ৪. Cookie configuration তৈরি করো

File: `accounts/cookies.py`

```
ACCESS_COOKIE = "access_token"REFRESH_COOKIE = "refresh_token"ACCESS_COOKIE_MAX_AGE = 10 * 60REFRESH_COOKIE_MAX_AGE = 7 * 24 * 60 * 60COOKIE_SECURE = False  # Local development onlyCOOKIE_SAMESITE = "Lax"def set_auth_cookies(response, access, refresh=None):    response.set_cookie(        key=ACCESS_COOKIE,        value=access,        max_age=ACCESS_COOKIE_MAX_AGE,        httponly=True,        secure=COOKIE_SECURE,        samesite=COOKIE_SAMESITE,        path="/",    )    if refresh:        response.set_cookie(            key=REFRESH_COOKIE,            value=refresh,            max_age=REFRESH_COOKIE_MAX_AGE,            httponly=True,            secure=COOKIE_SECURE,            samesite=COOKIE_SAMESITE,            path="/api/auth/",        )def clear_auth_cookies(response):
```

এখানে গুরুত্বপূর্ণ বিষয়:

- Access cookie-এর path `/`, তাই WebSocket `/ws/...` connection-এও cookie যাবে।
- Refresh cookie শুধু `/api/auth/` endpoint-এ পাঠানো হবে।
- JavaScript HttpOnly token পড়তে পারবে না।
- Development-এ `COOKIE_SECURE=False`; production HTTPS-এ `True` করবে।

## ৫. DRF Cookie JWT Authentication তৈরি করো

SimpleJWT-এর default `JWTAuthentication` Authorization header থেকে token নেয়। আমরা সেটিকে extend করে HttpOnly cookie থেকেও token পড়ব।

File: `accounts/authentication.py`

```
from rest_framework_simplejwt.authentication import JWTAuthenticationfrom rest_framework.authentication import CSRFCheckfrom rest_framework.exceptions import PermissionDeniedclass CookieJWTAuthentication(JWTAuthentication):    def authenticate(self, request):        raw_token = request.COOKIES.get("access_token")        if raw_token is None:            # Authorization header fallback            return super().authenticate(request)        validated_token = self.get_validated_token(raw_token)        user = self.get_user(validated_token)        # Cookie-based authentication needs CSRF protection        if request.method not in ("GET", "HEAD", "OPTIONS", "TRACE"):            self.enforce_csrf(request)        return user, validated_token    def enforce_csrf(self, request):        check = CSRFCheck(lambda req: None)        check.process_request(request)        reason = check.process_view(            request,            None,            (),            {}
```

এখন DRF API request-এ access cookie থাকলে সেটি দিয়ে authentication হবে।

কেন CSRF check? Browser নিজে cookie পাঠায়। তাই কোনো অন্য website যেন তোমার authenticated user-এর হয়ে POST, PATCH বা DELETE request করতে না পারে, তার জন্য CSRF protection জরুরি।

## ৬. CSRF Token API তৈরি করো

File: `accounts/views.py`

```
from django.http import JsonResponsefrom django.views.decorators.csrf import ensure_csrf_cookie@ensure_csrf_cookiedef csrf_token_view(request):    return JsonResponse({        "detail": "CSRF cookie set"    })
```

Next.js প্রথমে এই endpoint call করে CSRF cookie পাবে।

## ৭. Login API তৈরি করো

Login API-তে username/password যাচাই করে Access এবং Refresh Token তৈরি করব। Token response body-তে না দিয়ে HttpOnly cookie-তে রাখব।

File: `accounts/views.py`

আগের CSRF view-এর নিচে যোগ করো:

```
from django.utils.decorators import method_decoratorfrom django.views.decorators.csrf import csrf_protectfrom rest_framework.views import APIViewfrom rest_framework.permissions import AllowAnyfrom rest_framework.response import Responsefrom rest_framework import statusfrom rest_framework_simplejwt.serializers import TokenObtainPairSerializerfrom .cookies import set_auth_cookies@method_decorator(csrf_protect, name="dispatch")class LoginView(APIView):    authentication_classes = []    permission_classes = [AllowAny]    def post(self, request):        serializer = TokenObtainPairSerializer(            data=request.data        )        serializer.is_valid(raise_exception=True)        access = serializer.validated_data["access"]        refresh = serializer.validated_data["refresh"]        response = Response({            "message": "Login successful",        })        set_auth_cookies(            response,
```

Request body:

```
{
    "username": "customer1",
    "password": "your-password"
}
```

Response:

```
{
    "message": "Login successful"
}
```

Browser cookie-তে Access এবং Refresh Token থাকবে। JavaScript response body থেকে token পাবে না।

## ৮. Refresh Token API তৈরি করো

Access Token expire হলে Next.js এই endpoint call করবে।

File: `accounts/views.py`

```
from rest_framework_simplejwt.serializers import (    TokenRefreshSerializer)from .cookies import (    REFRESH_COOKIE,    set_auth_cookies,    clear_auth_cookies,)@method_decorator(csrf_protect, name="dispatch")class RefreshView(APIView):    authentication_classes = []    permission_classes = [AllowAny]    def post(self, request):        refresh = request.COOKIES.get(REFRESH_COOKIE)        if not refresh:            return Response(                {"detail": "Refresh token missing"},                status=status.HTTP_401_UNAUTHORIZED            )        serializer = TokenRefreshSerializer(            data={"refresh": refresh}        )        try:            serializer.is_valid(raise_exception=True)        except Exception:            response = Response(                {"detail": "Refresh token invalid or expired"},
```

এখানে SimpleJWT-এর `ROTATE_REFRESH_TOKENS=True` থাকার কারণে refresh করলে নতুন Refresh Token-ও তৈরি হবে এবং পুরোনোটি blacklist হবে।

## ৯. Logout API তৈরি করো

Logout-এর সময় Refresh Token blacklist করে cookies delete করব।

File: `accounts/views.py`

```
from rest_framework_simplejwt.tokens import RefreshTokenfrom rest_framework_simplejwt.exceptions import TokenError@method_decorator(csrf_protect, name="dispatch")class LogoutView(APIView):    authentication_classes = []    permission_classes = [AllowAny]    def post(self, request):        refresh = request.COOKIES.get(REFRESH_COOKIE)        if refresh:            try:                token = RefreshToken(refresh)                token.blacklist()            except TokenError:                pass        response = Response({            "message": "Logout successful"        })        clear_auth_cookies(response)        return response
```

Logout-এর পর:

- Refresh Token blacklist হবে।
- Access ও Refresh cookie delete হবে।
- পুরোনো Access Token expiry পর্যন্ত cryptographically valid থাকতে পারে। তাই sensitive action-এর permission check এবং প্রয়োজনে access-token revocation strategy-ও দরকার।

## ১০. Accounts URL configure করো

File: `accounts/urls.py`

```
from django.urls import pathfrom .views import (    csrf_token_view,    LoginView,    RefreshView,    LogoutView,)urlpatterns = [    path("csrf/", csrf_token_view),    path("login/", LoginView.as_view()),    path("refresh/", RefreshView.as_view()),    path("logout/", LogoutView.as_view()),]
```

File: `config/urls.py`

```
from django.urls import path, includeurlpatterns = [    path("api/auth/", include("accounts.urls")),]
```

এখন তোমার authentication endpoints:

| Method | Endpoint             | কাজ         |
| ------ | -------------------- | ----------- |
| GET    | `/api/auth/csrf/`    | CSRF cookie |
| POST   | `/api/auth/login/`   | Login       |
| POST   | `/api/auth/refresh/` | Refresh     |
| POST   | `/api/auth/logout/`  | Logout      |

## ১১. WebSocket JWT Middleware তৈরি করো

এখন Channels-এর জন্য আলাদা middleware তৈরি করব।

File: `config/middleware.py`

```
from http.cookies import SimpleCookiefrom channels.middleware import BaseMiddlewarefrom channels.db import database_sync_to_asyncfrom django.contrib.auth import get_user_modelfrom django.contrib.auth.models import AnonymousUserfrom rest_framework_simplejwt.tokens import AccessTokenfrom rest_framework_simplejwt.exceptions import TokenError@database_sync_to_asyncdef get_user_from_token(token):    try:        access_token = AccessToken(token)        User = get_user_model()        user = User.objects.get(            pk=access_token["user_id"]        )        if not user.is_active:            return AnonymousUser()        return user    except (        TokenError,        KeyError,        get_user_model().DoesNotExist,    ):        return AnonymousUser()
```

এই middleware:

1. Browser-এর cookie পড়বে।
2. `access_token` বের করবে।
3. JWT signature ও expiry যাচাই করবে।
4. Database থেকে User খুঁজবে।
5. User-কে `scope["user"]`-এ রাখবে।

## ১২. ASGI-তে JWT Middleware যুক্ত করো

File: `config/asgi.py`

```
import osos.environ.setdefault(    "DJANGO_SETTINGS_MODULE",    "config.settings")from django.core.asgi import get_asgi_applicationdjango_asgi_app = get_asgi_application()from channels.routing import ProtocolTypeRouter, URLRouterfrom channels.security.websocket import OriginValidatorfrom config.middleware import JWTAuthMiddlewarefrom config.routing import websocket_urlpatternsapplication = ProtocolTypeRouter({    "http": django_asgi_app,    "websocket": OriginValidator(        JWTAuthMiddleware(            URLRouter(websocket_urlpatterns)        ),        ["http://localhost:3000"],    ),})
```

এখানে `OriginValidator` শুধু অনুমোদিত frontend origin থেকে WebSocket connection গ্রহণ করবে।

## ১৩. Consumer-এ JWT authenticated user ব্যবহার করো

File: `orders/consumers.py`

```
from channels.generic.websocket import AsyncJsonWebsocketConsumerclass OrderConsumer(AsyncJsonWebsocketConsumer):    async def connect(self):        user = self.scope["user"]        if not user.is_authenticated:            await self.close(code=4001)            return        self.order_id = self.scope["url_route"]["kwargs"]["order_id"]        allowed = await self.check_order_permission(            user.id,            self.order_id        )        if not allowed:            await self.close(code=4003)            return        self.group_name = f"order_{self.order_id}"        await self.channel_layer.group_add(            self.group_name,            self.channel_name        )        await self.accept()        await self.send_json({            "type": "connection_established",            "message": "Authenticated successfully"
```

এখানে `customer_id` তোমার Order model-এর field অনুযায়ী মিলিয়ে নেবে।

Security: শুধু JWT valid হলেই Order দেখা যাবে না। ওই Order ব্যবহারকারীর নিজের কি না, সেটাও যাচাই করা হচ্ছে।

## ১৪. Next.js থেকে Login এবং Refresh integrate করো

এখন frontend-এর অংশ তৈরি করব।

ধরি Next.js চলছে `localhost:3000` এবং Django চলছে `localhost:8000`।

File: `.env.local`

```
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_WS_URL=ws://localhost:8000
```

Next.js server restart করবে `.env.local` পরিবর্তনের পর।

### A. CSRF helper তৈরি করো

File: `src/lib/csrf.js`

```
export function getCsrfToken() {
    const item = document.cookie
        .split("; ")
        .find(row => row.startsWith("csrftoken="));

    return item ? decodeURIComponent(item.split("=")[1]) : "";
}
```

CSRF cookie JavaScript থেকে পড়া যায়, কিন্তু JWT cookies HttpOnly হওয়ায় পড়া যায় না।

### B. Authentication API তৈরি করো

File: `src/services/auth.js`

```
const API = process.env.NEXT_PUBLIC_API_URL;

import { getCsrfToken } from "@/lib/csrf";


export async function initializeCsrf() {

    await fetch(`${API}/api/auth/csrf/`, {
        method: "GET",
        credentials: "include",
    });
}


export async function login(username, password) {

    const response = await fetch(
        `${API}/api/auth/login/`,
        {
            method: "POST",

            credentials: "include",

            headers: {
                "Content-Type": "application/json",
                "X-CSRFToken": getCsrfToken(),
            },

            body: JSON.stringify({
                username,
                password,
            }),
        }
    );

    const data = await response.json();

    if (!response.ok) {
        throw new Error(data.detail || "Login failed");
    }

    return data;
}


export async function refreshToken() {

    const response = await fetch(
        `${API}/api/auth/refresh/`,
        {
            method: "POST",
            credentials: "include",

            headers: {
                "X-CSRFToken": getCsrfToken(),
            },
        }
    );

    if (!response.ok) {
        throw new Error("Session expired. Please login again.");
    }

    return response.json();
}


export async function logout() {

    const response = await fetch(
        `${API}/api/auth/logout/`,
        {
            method: "POST",
            credentials: "include",

            headers: {
                "X-CSRFToken": getCsrfToken(),
            },
        }
    );

    if (!response.ok) {
        throw new Error("Logout failed");
    }

    return response.json();
}
```

### C. Login Page তৈরি করো

File: `src/app/login/page.jsx`

```
"use client";

import { useState } from "react";
import { useRouter } from "next/navigation";

import {
    initializeCsrf,
    login,
} from "@/services/auth";


export default function LoginPage() {

    const router = useRouter();

    const [username, setUsername] = useState("");
    const [password, setPassword] = useState("");
    const [error, setError] = useState("");

    async function handleLogin(e) {

        e.preventDefault();
        setError("");

        try {

            await initializeCsrf();

            await login(username, password);

            router.push("/dashboard");

        } catch (err) {

            setError(err.message);

        }
    }

    return (
        <main>
            <h1>Login</h1>

            <form onSubmit={handleLogin}>

                <input
                    value={username}
                    onChange={e => setUsername(e.target.value)}
                    placeholder="Username"
                />

                <input
                    type="password"
                    value={password}
                    onChange={e => setPassword(e.target.value)}
                    placeholder="Password"
                />

                <button type="submit">
                    Login
                </button>

            </form>

            {error && <p>{error}</p>}
        </main>
    );
}
```

Login successful হলে browser-এ cookie থাকবে। Next.js JavaScript token দেখতে পাবে না—এটাই HttpOnly cookie-এর উদ্দেশ্য।

## ১৫. DRF API call করার reusable function

File: `src/services/api.js`

```
import { refreshToken } from "@/services/auth";
import { getCsrfToken } from "@/lib/csrf";

const API = process.env.NEXT_PUBLIC_API_URL;


export async function apiFetch(endpoint, options = {}) {

    const method = (options.method || "GET").toUpperCase();

    const headers = {
        ...options.headers,
    };

    if (options.body && !headers["Content-Type"]) {
        headers["Content-Type"] = "application/json";
    }

    if (!["GET", "HEAD", "OPTIONS", "TRACE"].includes(method)) {
        headers["X-CSRFToken"] = getCsrfToken();
    }

    const makeRequest = () => fetch(`${API}${endpoint}`, {
        ...options,
        method,
        headers,
        credentials: "include",
    });

    let response = await makeRequest();

    if (response.status === 401) {

        try {
            await refreshToken();
            response = await makeRequest();

        } catch {
            throw new Error("Please login again");
        }
    }

    if (!response.ok) {
        throw new Error(`API error: ${response.status}`);
    }

    return response.json();
}
```

ব্যবহার:

```
import { apiFetch } from "@/services/api";

const orders = await apiFetch("/api/orders/");
```

এখন প্রতিটি DRF request-এ আলাদা করে JWT token পাঠাতে হবে না।

নোট: একই সময়ে অনেক API request 401 দিলে একাধিক refresh request হতে পারে। বড় application-এ refresh request single-flight করে নিয়ন্ত্রণ করবে।

## ১৬. Next.js থেকে WebSocket connect

File: `src/hooks/useOrderSocket.js`

```
"use client";

import { useEffect, useState } from "react";

const WS = process.env.NEXT_PUBLIC_WS_URL;


export default function useOrderSocket(orderId) {

    const [data, setData] = useState(null);
    const [connected, setConnected] = useState(false);

    useEffect(() => {

        if (!orderId) return;

        const socket = new WebSocket(
            `${WS}/ws/orders/${orderId}/`
        );

        socket.onopen = () => {
            setConnected(true);
        };

        socket.onmessage = (event) => {
            setData(JSON.parse(event.data));
        };

        socket.onclose = () => {
            setConnected(false);
        };

        socket.onerror = (error) => {
            console.error("WebSocket error", error);
        };

        return () => {
            socket.close();
        };

    }, [orderId]);

    return {
        data,
        connected,
    };
}
```

ব্যবহার:

```
"use client";

import useOrderSocket from "@/hooks/useOrderSocket";

export default function TrackingPage() {

    const {
        data,
        connected
    } = useOrderSocket(15);

    return (
        <div>
            <h1>Order Tracking</h1>

            <p>
                {connected ? "Connected" : "Disconnected"}
            </p>

            <pre>
                {JSON.stringify(data, null, 2)}
            </pre>
        </div>
    );
}
```

Browser WebSocket handshake-এর সময় matching cookie পাঠাবে। WebSocket constructor-এ token বা Authorization header দেওয়ার প্রয়োজন নেই।

গুরুত্বপূর্ণ: WebSocket connection একবার তৈরি হওয়ার পর Access Token expire হলেও connection নিজে থেকে বন্ধ হয় না। কিন্তু নতুন connection বা reconnect-এর সময় token আবার যাচাই হবে। Expiry হলে নিরাপদভাবে reconnect করার আগে refresh endpoint call করবে।

## ১৭. Consumer-এর database permission method ঠিক করো

আগের Consumer code-এ database helper-টি এভাবে লিখবে, যাতে `database_sync_to_async` সঠিকভাবে কাজ করে।

File: `orders/consumers.py`

```
from channels.db import database_sync_to_asyncfrom channels.generic.websocket import AsyncJsonWebsocketConsumerfrom .models import Orderclass OrderConsumer(AsyncJsonWebsocketConsumer):    async def connect(self):        user = self.scope["user"]        if not user.is_authenticated:            await self.close(code=4001)            return        self.order_id = self.scope["url_route"]["kwargs"]["order_id"]        allowed = await self.check_order_permission(            user.id,            self.order_id        )        if not allowed:            await self.close(code=4003)            return        self.group_name = f"order_{self.order_id}"        await self.channel_layer.group_add(            self.group_name,            self.channel_name        )        await self.accept()
```

## ১৮. Database migration এবং server চালাও

Blacklist app-এর database table তৈরি করতে হবে।

```
python manage.py migrate
```

Redis চালু করো। এরপর Django Daphne server:

```
daphne -b 127.0.0.1 -p 8000 config.asgi:application
```

Next.js:

```
npm run dev
```

## ১৯. সম্পূর্ণ Authentication Flow Test করো

## Authentication test checklist

Progress

0/9

GET /api/auth/csrf/ → CSRF cookie পাওয়া

POST /api/auth/login/ → Login successful

Browser cookie-তে access_token ও refresh_token তৈরি

GET /api/orders/ → Authenticated API response

POST /api/auth/refresh/ → নতুন access ও refresh cookie

WebSocket /ws/orders/15/ → Authenticated connection

অন্যের Order ID → Connection rejected

POST /api/auth/logout/ → Cookies deleted

পুরোনো Refresh Token → Rejected

Reset checklist

## ২০. Production security — অবশ্যই মনে রাখবে

Development-এর জন্য উপরের configuration একটি শিক্ষামূলক starting point। Production-এ যাওয়ার আগে:

| বিষয়            | Production configuration                       |
| --------------- | ---------------------------------------------- |
| Cookie Secure   | `True`                                         |
| HTTPS           | বাধ্যতামূলক                                    |
| WebSocket       | `wss://`                                       |
| Cookie SameSite | Deployment অনুযায়ী `Lax` বা `None`             |
| Allowed Origin  | শুধু নিজের frontend domain                     |
| Refresh Token   | Rotation + Blacklist                           |
| CSRF            | সব unsafe cookie-authenticated request-এ যাচাই |
| Rate Limiting   | Login ও Refresh endpoint-এ                     |
| Logout          | Refresh token blacklist                        |
| WebSocket       | Connection এবং message authorization           |

আরও দুটি গুরুত্বপূর্ণ বিষয়:

1. Refresh Token Revocation: Logout করলে Refresh Token blacklist হবে, কিন্তু ইতোমধ্যে তৈরি Access Token তার expiry পর্যন্ত বৈধ থাকতে পারে। দ্রুত revocation দরকার হলে token version বা denylist strategy যোগ করতে হবে।
2. WebSocket Re-authentication: WebSocket connection দীর্ঘ সময় খোলা থাকলে Access Token expire হওয়ার সময় connection বন্ধ করে refresh ও reconnect করার ব্যবস্থা রাখবে। Reconnect-এর পরও প্রতিটি resource permission আবার যাচাই করবে।

Cookie domain সতর্কতা: `localhost` এবং `127.0.0.1` মিশিয়ে ব্যবহার করবে না। Development-এ Next.js ও Django উভয়ের জন্য `localhost` ব্যবহার করো। Cross-origin cookie request-এ `credentials: "include"`, CORS credentials এবং CSRF configuration একসঙ্গে ঠিক থাকতে হবে।

## তোমার Authentication System-এর চূড়ান্ত folder structure

```
backend/
│
├── config/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   ├── routing.py
│   └── middleware.py
│
├── accounts/
│   ├── views.py
│   ├── urls.py
│   ├── cookies.py
│   └── authentication.py
│
├── orders/
│   ├── models.py
│   ├── consumers.py
│   └── routing.py
│
└── manage.py


frontend/
│
└── src/
    ├── app/
    │   └── login/
    │       └── page.jsx
    │
    ├── hooks/
    │   └── useOrderSocket.js
    │
    ├── lib/
    │   └── csrf.js
    │
    └── services/
        ├── auth.js
        └── api.js
```

সবশেষে: এই architecture-এ DRF ও Django Channels একই JWT cookie ব্যবহার করছে। অর্থাৎ আলাদা Session Authentication দরকার হচ্ছে না; তবে DRF-এর Cookie JWT Authentication এবং Channels-এর JWT Middleware আলাদাভাবে token যাচাই করছে।

Official documentation:

- [Simple JWT](https://django-rest-framework-simplejwt.readthedocs.io/en/latest/?utm_source=chatgpt.com)
- [Django Channels Authentication](https://channels.readthedocs.io/en/stable/topics/authentication.html?utm_source=chatgpt.com)
- [Django CSRF Protection](https://docs.djangoproject.com/en/stable/howto/csrf/?utm_source=chatgpt.com)
- [HTTP Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies?utm_source=chatgpt.com)
----
