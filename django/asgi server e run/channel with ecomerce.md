যেহেতু তুমি Django REST Framework দিয়ে project করেছ, তাই তোমাকে Django Channels-এর basic না, বরং existing DRF E-commerce project-এ কোথায় কোথায় configuration এবং code update করতে হবে সেটা বুঝিয়ে দিচ্ছি।

সবচেয়ে গুরুত্বপূর্ণ বিষয় হলো: Django Channels integrate করতে তোমার existing DRF-এর সব View, Serializer, Model পরিবর্তন করতে হবে না। শুধু যেসব feature real-time করতে চাও, সেগুলোর সঙ্গে WebSocket integration করবে।

# 1. কোন কোন জায়গায় update করতে হবে?

ধরো তোমার existing E-commerce project:

```
ecommerce/
│
├── config/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│
├── accounts/
├── products/
├── orders/
│   ├── models.py
│   ├── serializers.py
│   ├── views.py
│   └── urls.py
│
├── notifications/
│
└── manage.py
```

Channels integrate করার জন্য নিচের জায়গাগুলো update করবে:

|File|কী পরিবর্তন হবে|
|---|---|
|`requirements.txt`|Channels, Redis install|
|`settings.py`|INSTALLED_APPS, ASGI, Redis config|
|`asgi.py`|ProtocolTypeRouter|
|`routing.py`|WebSocket URL|
|`consumers.py`|WebSocket logic|
|`orders/views.py`|Order create হলে notification|
|`notifications`|Notification feature|
|Frontend JS|WebSocket connection|

# 2. Requirements update

```
pip install channels channels-redis
```

`requirements.txt`

```
Django
djangorestframework
channels
channels-redis
```

Redis চালু করো:

```
docker run -d -p 6379:6379 redis
```

# 3. settings.py update

তোমার existing settings-এর মধ্যে শুধু এগুলো add করবে।

```
INSTALLED_APPS = [    # Existing apps    'rest_framework',    'channels',    'accounts',    'products',    'orders',    'notifications',]ASGI_APPLICATION = 'config.asgi.application'CHANNEL_LAYERS = {    "default": {        "BACKEND": "channels_redis.core.RedisChannelLayer",        "CONFIG": {            "hosts": [("127.0.0.1", 6379)],        },    },}
```

মনে রাখবে: `CHANNEL_LAYERS` হচ্ছে Django Channels-এর communication infrastructure।

# 4. asgi.py update (সবচেয়ে গুরুত্বপূর্ণ)

আগে তোমার `asgi.py` হয়তো এমন ছিল:

```
import osfrom django.core.asgi import get_asgi_applicationos.environ.setdefault(    'DJANGO_SETTINGS_MODULE',    'config.settings')application = get_asgi_application()
```

এখন এটাকে update করবে:

```
import osfrom django.core.asgi import get_asgi_applicationos.environ.setdefault(    'DJANGO_SETTINGS_MODULE',    'config.settings')django_asgi_app = get_asgi_application()from channels.routing import (    ProtocolTypeRouter,    URLRouter)from channels.auth import AuthMiddlewareStackfrom config.routing import websocket_urlpatternsapplication = ProtocolTypeRouter({    "http": django_asgi_app,    "websocket": AuthMiddlewareStack(        URLRouter(websocket_urlpatterns)    ),})
```

এখানে বুঝবে:

- HTTP request → আগের Django/DRF system।
    
- WebSocket request → Channels Consumer।
    
- DRF API আগের মতোই কাজ করবে।
    

# 5. নতুন routing.py তৈরি করবে

`config/routing.py`

```
from django.urls import pathfrom notifications.consumers import (    NotificationConsumer)websocket_urlpatterns = [    path(        "ws/notifications/",        NotificationConsumer.as_asgi()    ),]
```

এখানে WebSocket URL define করা হয়েছে।

# 6. নতুন consumers.py তৈরি করবে

`notifications/consumers.py`

```
import jsonfrom channels.generic.websocket import (    AsyncJsonWebsocketConsumer)class NotificationConsumer(AsyncJsonWebsocketConsumer):    async def connect(self):        self.user = self.scope["user"]        if not self.user.is_authenticated:            await self.close()            return        self.group_name = f"user_{self.user.id}"        await self.channel_layer.group_add(            self.group_name,            self.channel_name        )        await self.accept()    async def disconnect(self, close_code):        if hasattr(self, "group_name"):            await self.channel_layer.group_discard(                self.group_name,                self.channel_name            )    async def send_notification(self, event):
```

এখানে প্রতিটি authenticated user-এর জন্য আলাদা notification group তৈরি হচ্ছে।

উদাহরণ:

```
user_1
user_2
user_3
user_4
```

Important: এই উদাহরণে `AuthMiddlewareStack` Django session authentication ব্যবহার করছে। তোমার DRF যদি JWT authentication ব্যবহার করে, তাহলে WebSocket-এর জন্য আলাদা JWT authentication middleware implement করতে হবে। শুধু DRF-এর JWT configuration করলেই WebSocket authenticated হবে না।

# 7. এবার existing orders/views.py update করবে

ধরো তোমার existing DRF ViewSet আছে:

```
class OrderViewSet(ModelViewSet):    queryset = Order.objects.all()    serializer_class = OrderSerializer
```

এটাকে পুরোপুরি পরিবর্তন করার দরকার নেই।

শুধু order create হওয়ার পর notification পাঠাবে।

```
from asgiref.sync import async_to_syncfrom channels.layers import get_channel_layerfrom rest_framework.viewsets import ModelViewSetfrom .models import Orderfrom .serializers import OrderSerializerclass OrderViewSet(ModelViewSet):    queryset = Order.objects.all()    serializer_class = OrderSerializer    def perform_create(self, serializer):        order = serializer.save(            user=self.request.user        )        channel_layer = get_channel_layer()        async_to_sync(            channel_layer.group_send        )(            f"user_{order.user_id}",            {                "type": "send_notification",                "message": f"Your order #{order.id} was created successfully",                "notification_type": "order_created"            }        )
```

এখন customer order create করলে তার WebSocket connection-এ notification যাবে।

Production-এ database transaction commit হওয়ার পর notification পাঠানোর জন্য `transaction.on_commit()` ব্যবহার করবে।

# 8. Frontend update

তোমার frontend React, Next.js বা plain JavaScript যেটাই হোক, WebSocket connection করতে হবে।

```
const socket = new WebSocket(
    "ws://localhost:8000/ws/notifications/"
);

socket.onopen = () => {
    console.log("WebSocket Connected");
};

socket.onmessage = (event) => {

    const data = JSON.parse(event.data);

    console.log("Notification:", data);

};

socket.onclose = () => {
    console.log("WebSocket Disconnected");
};
```

Production-এ `wss://` ব্যবহার করবে।

# 9. পুরো architecture বুঝে রাখো

React / Next.js Frontend

REST API + WebSocket

HTTP

DRF Views

WebSocket

Consumers

Django ASGI

ProtocolTypeRouter

Redis Channel Layer

Group communication

Connected WebSocket Clients

Real-time notification delivery

# 10. অন্য project-এ apply করার নিয়ম

একবার এই integration বুঝে গেলে:

|Project|কোথায় integrate করবে|
|---|---|
|E-commerce|`orders/views.py`|
|Chat application|`chat/consumers.py`|
|Social media|`posts/views.py`|
|Food delivery|`delivery/views.py`|
|LMS|`courses/views.py`|
|Inventory|`products/views.py`|

একই Channels infrastructure থাকবে। শুধু Consumer, group এবং event logic প্রয়োজন অনুযায়ী পরিবর্তন হবে।

# 11. তোমার জন্য Advanced-level পরবর্তী ধাপ

এখন তোমার জন্য সবচেয়ে গুরুত্বপূর্ণ দুটি বিষয়:

তোমার existing DRF project-এ কোন Authentication ব্যবহার করো?

JWT Authentication (SimpleJWT)

Session Authentication

DRF Token Authentication

তোমার Frontend কোনটা?

React.js

Next.js

Django Template

Continue with my project setup

এরপর তোমাকে JWT WebSocket Authentication, multiple consumers, group management, real-time order tracking এবং production deployment পর্যন্ত শেখানো যাবে।

----
তোমার Stack হচ্ছে:

- Backend: Django + Django REST Framework
- Authentication: JWT (SimpleJWT)
- Frontend: Next.js
- Real-time: Django Channels + WebSocket
- Message Broker: Redis

এখন আমরা existing E-commerce project-এর মধ্যে production-oriented Django Channels integration করব। এমনভাবে তৈরি করব, যাতে পরবর্তীতে Chat, Social Media, Food Delivery, LMS বা অন্য যেকোনো Django project-এ একই architecture ব্যবহার করতে পারো।

আমাদের প্রথম লক্ষ্য হবে:

1. Customer order করলে real-time notification পাবে।
2. Admin নতুন order-এর notification পাবে।
3. Customer নিজের order status live দেখতে পারবে।
4. JWT দিয়ে WebSocket authentication হবে।
5. অন্য user-এর notification কেউ access করতে পারবে না।
6. Redis ব্যবহার করে একাধিক Django worker থেকেও message deliver হবে।

# 1. Final project architecture

Next.js Frontend

REST API + WebSocket + JWT

DRF

Orders / Products

Channels

Consumers

Django ASGI Application

HTTP + WebSocket routing

Redis Channel Layer

Cross-worker message delivery

# 2. Project structure

ধরি তোমার existing project structure এমন:

```
ecommerce/
│
├── config/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── routing.py           # NEW
│
├── accounts/
├── products/
│
├── orders/
│   ├── models.py
│   ├── serializers.py
│   ├── views.py
│   └── urls.py
│
├── notifications/           # NEW APP
│   ├── __init__.py
│   ├── apps.py
│   ├── consumers.py         # NEW
│   ├── middleware.py       # NEW
│   ├── routing.py           # NEW
│   └── services.py          # NEW
│
├── requirements.txt
└── manage.py
```

এখানে `config/routing.py` এবং `notifications/routing.py` আলাদা কাজ করে:

- `config/routing.py` সব WebSocket routes এক জায়গায় combine করে।
- `notifications/routing.py` notification app-এর নিজস্ব routes রাখে।

# 3. Packages install

`requirements.txt`-এ যোগ করো:

```
channels
channels-redis
daphne
djangorestframework
djangorestframework-simplejwt
```

Install:

```
pip install -r requirements.txt
```

নির্দিষ্ট dependency version production-এ pin করবে এবং তোমার Django/Python version-এর সঙ্গে compatibility test করবে।

Redis Docker দিয়ে চালু করো:

```
docker run -d \
  --name ecommerce-redis \
  -p 6379:6379 \
  redis:7-alpine
```

Test:

```
docker exec ecommerce-redis redis-cli ping
```

Expected:

```
PONG
```

# 4. settings.py configuration

এখন existing `config/settings.py` update করো।

প্রথমে Apps:

```
INSTALLED_APPS = [    "daphne",  # Keep near the top    "django.contrib.admin",    "django.contrib.auth",    "django.contrib.contenttypes",    "django.contrib.sessions",    "django.contrib.messages",    "django.contrib.staticfiles",    "rest_framework",    "rest_framework_simplejwt",    "channels",    "accounts",    "products",    "orders",    "notifications",]
```

Channels এবং Redis configuration:

```
ASGI_APPLICATION = "config.asgi.application"CHANNEL_LAYERS = {    "default": {        "BACKEND": "channels_redis.core.RedisChannelLayer",        "CONFIG": {            "hosts": [                "redis://127.0.0.1:6379/0"            ],            "capacity": 1500,            "expiry": 10,        },    },}
```

DRF JWT configuration আগের মতোই থাকবে:

```
REST_FRAMEWORK = {    "DEFAULT_AUTHENTICATION_CLASSES": [        "rest_framework_simplejwt.authentication.JWTAuthentication",    ],    "DEFAULT_PERMISSION_CLASSES": [        "rest_framework.permissions.IsAuthenticated",    ],}
```

এখানে মনে রাখবে:

DRF JWT authentication এবং WebSocket JWT authentication আলাদা।

DRF-এর `JWTAuthentication` automatically WebSocket connection authenticate করে না। তাই আমরা custom middleware তৈরি করব।

Production-এ Redis URL environment variable থেকে নেওয়া ভালো। Redis password এবং production credentials source code-এ রাখবে না।

# 5. Create notifications app

```
python manage.py startapp notifications
```

এখন আমাদের সবচেয়ে গুরুত্বপূর্ণ file:

`notifications/middleware.py`

# 6. JWT Authentication Middleware তৈরি

আমরা এখানে browser-এর জন্য একটি নিরাপদ পদ্ধতি ব্যবহার করব: HttpOnly cookie থেকে JWT access token পড়ব।

কারণ Next.js browser-এর native WebSocket API-তে arbitrary Authorization header পাঠানোর সুবিধা নেই। URL query string-এ JWT দিলে server logs বা monitoring systems-এ token প্রকাশ হওয়ার ঝুঁকি থাকে।

`notifications/middleware.py`

```
from http.cookies import SimpleCookiefrom channels.db import database_sync_to_asyncfrom channels.middleware import BaseMiddlewarefrom rest_framework_simplejwt.authentication import JWTAuthenticationfrom rest_framework_simplejwt.exceptions import InvalidToken, TokenErrorfrom django.contrib.auth.models import AnonymousUser@database_sync_to_asyncdef get_user_from_token(token):    jwt_auth = JWTAuthentication()    try:        validated_token = jwt_auth.get_validated_token(token)        user = jwt_auth.get_user(validated_token)        if not user.is_active:            return AnonymousUser()        return user    except (InvalidToken, TokenError):        return AnonymousUser()class JWTAuthMiddleware(BaseMiddleware):    async def __call__(self, scope, receive, send):        headers = dict(scope.get("headers", []))
```

কীভাবে কাজ করছে?

1. Browser WebSocket connection তৈরি করবে।
2. Middleware request-এর Cookie header পড়বে।
3. `access_token` বের করবে।
4. SimpleJWT token validate করবে।
5. User database থেকে identify করবে।
6. Valid হলে `scope["user"]`-এ user object রাখবে।

Invalid বা expired token হলে user হবে `AnonymousUser`।

এখানে database access asynchronous-safe করার জন্য `database_sync_to_async` ব্যবহার করা হয়েছে।

JWT middleware ready

# 7. WebSocket Consumer তৈরি

এবার notification consumer তৈরি করব।

`notifications/consumers.py`

```
from channels.generic.websocket import AsyncJsonWebsocketConsumerclass NotificationConsumer(AsyncJsonWebsocketConsumer):    async def connect(self):        user = self.scope["user"]        if not user.is_authenticated:            await self.close(code=4401)            return        self.user_group = f"user_{user.id}"        await self.channel_layer.group_add(            self.user_group,            self.channel_name        )        # Admin notification group        if user.is_staff:            await self.channel_layer.group_add(                "admin_notifications",                self.channel_name            )        await self.accept()        await self.send_json({            "event": "connected",            "message": "WebSocket connected successfully"        })    async def disconnect(self, close_code):
```

এখানে একটা গুরুত্বপূর্ণ concept বুঝে রাখো:

```
self.user_group = f"user_{user.id}"
```

Customer ID 10 হলে group:

```
user_10
```

Admin হলে সে নিজের user group-এর পাশাপাশি:

```
admin_notifications
```

group-এও থাকবে।

এতে একই Consumer দিয়ে customer এবং admin উভয়কে notification পাঠানো যায়।

# 8. Notification routing তৈরি

`notifications/routing.py`

```
from django.urls import pathfrom .consumers import NotificationConsumerwebsocket_urlpatterns = [    path(        "ws/notifications/",        NotificationConsumer.as_asgi()    ),]
```

এখন root-level routing তৈরি করো।

`config/routing.py`

```
from notifications.routing import websocket_urlpatternswebsocket_urlpatterns = websocket_urlpatterns
```

তোমার ভবিষ্যতে chat app যোগ হলে এখানেই তার routes combine করতে পারবে।

যেমন:

```
from notifications.routing import (    websocket_urlpatterns as notification_routes)from chat.routing import (    websocket_urlpatterns as chat_routes)websocket_urlpatterns = (    notification_routes + chat_routes)
```

# 9. asgi.py update

এখন সবকিছু ASGI-এর সঙ্গে connect করব।

`config/asgi.py`

```
import osos.environ.setdefault(    "DJANGO_SETTINGS_MODULE",    "config.settings")from django.core.asgi import get_asgi_applicationdjango_asgi_app = get_asgi_application()from channels.routing import ProtocolTypeRouter, URLRouterfrom notifications.middleware import JWTAuthMiddlewarefrom config.routing import websocket_urlpatternsapplication = ProtocolTypeRouter({    "http": django_asgi_app,    "websocket": JWTAuthMiddleware(        URLRouter(websocket_urlpatterns)    ),})
```

এখন architecture:

```
Incoming Request
      |
      v
   ASGI Server
      |
      v
ProtocolTypeRouter
      |
      |-------- HTTP -------> Django + DRF
      |
      |-------- WebSocket --> JWT Middleware
                                  |
                                  v
                              URLRouter
                                  |
                                  v
                              Consumer
```

এখানে তোমার existing `config/urls.py` পরিবর্তন করার প্রয়োজন নেই। REST API routes আগের মতোই থাকবে।

# 10. Security: WebSocket Origin Validation

Production-এ শুধু JWT validation যথেষ্ট নয়। অন্য website থেকে unauthorized WebSocket connection আটকাতে Origin validation করতে হবে।

`config/asgi.py`-এ Channels import update করো:

```
from channels.security.websocket import (    AllowedHostsOriginValidator)
```

তারপর WebSocket configuration এভাবে করো:

```
application = ProtocolTypeRouter({    "http": django_asgi_app,    "websocket": AllowedHostsOriginValidator(        JWTAuthMiddleware(            URLRouter(websocket_urlpatterns)        )    ),})
```

এখন `settings.py`-এ:

```
ALLOWED_HOSTS = [    "api.example.com",    "localhost",    "127.0.0.1",]
```

এটি AllowedHosts-এ থাকা domain-এর Origin-কে validate করে। Production-এ শুধু trusted domain রাখবে।

# 11. Notification service তৈরি

এখন একটা reusable service তৈরি করব।

এটাই সবচেয়ে গুরুত্বপূর্ণ architectural decision।

কারণ তুমি চাও একই notification system যেকোনো app-এ reuse করতে।

`notifications/services.py`

```
from channels.layers import get_channel_layerfrom asgiref.sync import async_to_syncdef send_user_notification(    user_id,    event,    message,    data=None):    channel_layer = get_channel_layer()    async_to_sync(channel_layer.group_send)(        f"user_{user_id}",        {            "type": "send_notification",            "event": event,            "message": message,            "data": data or {},        }    )def send_admin_notification(    event,    message,    data=None):    channel_layer = get_channel_layer()    async_to_sync(channel_layer.group_send)(        "admin_notifications",        {            "type": "send_notification",
```

এখন অন্য app থেকে শুধু function call করলেই notification পাঠানো যাবে।

উদাহরণ:

```
send_user_notification(    user_id=10,    event="order_created",    message="Your order has been created",    data={"order_id": 100})
```

এই function-এর মধ্যে WebSocket connection তৈরি হচ্ছে না। এটি Redis channel layer-এর মাধ্যমে connected consumer-দের কাছে event পাঠাচ্ছে।

# 12. Existing Order API integrate

ধরি তোমার existing `orders/views.py`-এ DRF ViewSet আছে।

আমরা existing API structure নষ্ট করব না।

`orders/views.py`

```
from django.db import transactionfrom rest_framework.viewsets import ModelViewSetfrom rest_framework.permissions import IsAuthenticatedfrom .models import Orderfrom .serializers import OrderSerializerfrom notifications.services import (    send_user_notification,    send_admin_notification)class OrderViewSet(ModelViewSet):    serializer_class = OrderSerializer    permission_classes = [IsAuthenticated]    def get_queryset(self):        user = self.request.user        if user.is_staff:            return Order.objects.all()        return Order.objects.filter(user=user)    def perform_create(self, serializer):        order = serializer.save(            user=self.request.user        )        order_id = order.id
```

এখানে একটা গুরুত্বপূর্ণ বিষয়:

```
transaction.on_commit(notify)
```

কেন ব্যবহার করছি?

ধরো:

1. Order database-এ save হলো।
2. Notification পাঠানো হলো।
3. কিন্তু database transaction rollback হয়ে গেল।

তাহলে customer ভুল notification পেত।

`on_commit()` নিশ্চিত করে transaction সফলভাবে commit হওয়ার পরেই notification পাঠানো হবে।

তবে মনে রাখবে, `on_commit()` notification delivery guarantee করে না। Production-এ critical notification-এর জন্য transactional outbox pattern এবং retry mechanism ব্যবহার করা উচিত।

# 13. Order status update-এ real-time notification

ধরো admin order-এর status update করল।

```
Pending → Processing → Shipped → Delivered
```

এখন customer যেন refresh ছাড়াই status দেখতে পারে।

তোমার `orders/views.py`-এর ViewSet-এ `perform_update()` add করো:

```
def perform_update(self, serializer):    order = serializer.save()    order_id = order.id    user_id = order.user_id    status = order.status    transaction.on_commit(        lambda: send_user_notification(            user_id=user_id,            event="order_status_updated",            message=f"Your order is now {status}",            data={                "order_id": order_id,                "status": status            }        )    )
```

এখন admin যখন DRF API দিয়ে order update করবে, customer সঙ্গে সঙ্গে update পাবে।

Security note: Admin status update-এর endpoint-এ অবশ্যই staff/admin permission রাখতে হবে। Customer যেন নিজের ইচ্ছামতো order status পরিবর্তন করতে না পারে।

আরও ভালো হবে status পরিবর্তন হয়েছে কি না যাচাই করে শুধু তখনই notification পাঠানো।

# 14. Next.js frontend integration

এখন backend-এর সঙ্গে Next.js connect করব।

ধরি তোমার login API:

```
POST /api/token/
```

SimpleJWT default response:

```
{
    "access": "your-access-token",
    "refresh": "your-refresh-token"
}
```

আমরা backend-এ login response-এর access token-টি HttpOnly cookie-তে set করব।

কেন?

JavaScript থেকে `localStorage` বা cookie-তে রাখা JWT WebSocket authentication-এর জন্য ব্যবহার করার বদলে HttpOnly cookie ব্যবহার করলে JavaScript token পড়তে পারে না।

## 14.1 Backend login cookie

`accounts/views.py`-এ login endpoint customize করতে পারো:

```
from rest_framework_simplejwt.views import TokenObtainPairViewclass CookieTokenObtainPairView(TokenObtainPairView):    def post(self, request, *args, **kwargs):        response = super().post(            request,            *args,            **kwargs        )        access_token = response.data.get("access")        refresh_token = response.data.get("refresh")        if access_token:            response.set_cookie(                key="access_token",                value=access_token,                httponly=True,                secure=True,                samesite="Lax",                max_age=300            )        if refresh_token:            response.set_cookie(                key="refresh_token",                value=refresh_token,                httponly=True,                secure=True,                samesite="Lax",                max_age=86400
```

এখানে `300` এবং `86400` শুধু উদাহরণ। তোমার SimpleJWT token lifetime-এর সঙ্গে মিলিয়ে সেট করবে।

`urls.py`:

```
from django.urls import pathfrom accounts.views import CookieTokenObtainPairViewurlpatterns = [    path(        "api/login/",        CookieTokenObtainPairView.as_view(),        name="login"    ),]
```

এটি production-এর সম্পূর্ণ login system নয়। তোমাকে logout-এ cookies clear করতে হবে, refresh endpoint-এ refresh cookie validate করতে হবে এবং refresh token rotation/blacklisting configure করতে হবে।

আরেকটি গুরুত্বপূর্ণ security বিষয়: Cookie authentication ব্যবহার করলে state-changing HTTP endpoints-এর CSRF protection এবং trusted origin configuration সঠিকভাবে করতে হবে।

Local HTTP development-এ `secure=True` cookie browser-এ কাজ নাও করতে পারে। Local testing-এর জন্য `secure=False` রাখবে, কিন্তু production HTTPS-এ অবশ্যই `True`।

## 14.2 Next.js WebSocket hook

`hooks/useNotifications.js`

```
"use client";

import { useEffect, useState } from "react";

export function useNotifications() {

    const [notifications, setNotifications] = useState([]);

    const [connected, setConnected] = useState(false);

    useEffect(() => {

        const socket = new WebSocket(
            process.env.NEXT_PUBLIC_WS_URL
        );

        socket.onopen = () => {
            setConnected(true);
            console.log("WebSocket Connected");
        };

        socket.onmessage = (event) => {

            const data = JSON.parse(event.data);

            if (data.event === "connected") {
                return;
            }

            setNotifications(prev => [
                data,
                ...prev
            ]);

        };

        socket.onclose = () => {
            setConnected(false);
        };

        socket.onerror = (error) => {
            console.error("WebSocket error:", error);
        };

        return () => {
            socket.close();
        };

    }, []);

    return {
        notifications,
        connected
    };
}
```

Environment variable:

`.env.local`

```
NEXT_PUBLIC_WS_URL=wss://api.example.com/ws/notifications/
```

Local development:

```
NEXT_PUBLIC_WS_URL=ws://localhost:8000/ws/notifications/
```

Browser স্বয়ংক্রিয়ভাবে matching domain-এর cookie WebSocket handshake-এ পাঠাবে। তাই একই site-এর trusted backend/frontend domain ব্যবহার করা সবচেয়ে সহজ।

যদি frontend এবং backend cross-site হয়, তাহলে `SameSite=None; Secure`, credentialed CORS, CSRF এবং cookie domain configuration সঠিকভাবে করতে হবে। Cross-site cookie browser-এর third-party cookie restrictions-এর কারণেও বাধাগ্রস্ত হতে পারে।

## 14.3 Next.js notification display

`components/NotificationList.jsx`

```
"use client";

import { useNotifications } from "@/hooks/useNotifications";

export default function NotificationList() {

    const { notifications, connected } =
        useNotifications();

    return (

        <div>

            <p>
                Status: {connected ? "Online" : "Offline"}
            </p>

            <h2>Notifications</h2>

            {notifications.map((item, index) => (

                <div key={index}>

                    <p>{item.message}</p>

                    <small>
                        {item.event}
                    </small>

                </div>

            ))}

        </div>
    );
}
```

এখন customer নতুন order বা status update-এর notification দেখতে পাবে।

Production frontend-এ আরও যা যোগ করবে: automatic reconnect with exponential backoff, duplicate event handling, notification persistence এবং reconnect-এর পর REST API দিয়ে missed notifications fetch করা।

# 15. Production deployment configuration

Development-এ তুমি চালাবে:

```
python manage.py runserver
```

কিন্তু production-এ ASGI server ব্যবহার করবে।

উদাহরণ: Daphne

```
daphne -b 0.0.0.0 -p 8000 config.asgi:application
```

Production architecture:

```
              Nginx
                |
         ----------------
         |              |
       /api/            /ws/
         |              |
      Daphne          Daphne
         |              |
         |         Django Channels
         |              |
         ------ Redis --
                |
             Database
```

Nginx configuration-এর একটি basic example:

```
location / {
    proxy_pass http://127.0.0.1:8000;

    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}

location /ws/ {
    proxy_pass http://127.0.0.1:8000;

    proxy_http_version 1.1;

    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";

    proxy_set_header Host $host;
    proxy_read_timeout 86400;
}
```

Production-এ SSL/TLS, trusted proxy configuration, Redis private network, firewall এবং appropriate worker management নিশ্চিত করবে।

একাধিক Daphne worker চালালে Redis Channel Layer তাদের মধ্যে message communication করবে।

# 16. কীভাবে পরীক্ষা করবে?

এই order অনুসারে test করো:

Backend integration checklist

Testing progress

0/11

Redis চালু আছে

Django settings-এ channels configured

ASGI application load হচ্ছে

JWT middleware valid token identify করছে

Invalid JWT reject হচ্ছে

WebSocket connection authenticated হচ্ছে

Customer user-specific group-এ join হচ্ছে

Admin admin_notifications group-এ join হচ্ছে

Order create করলে notification যাচ্ছে

Order status update করলে notification যাচ্ছে

একাধিক worker-এর মধ্যে Redis message যাচ্ছে

কিছু গুরুত্বপূর্ণ test scenario:

| Test                 | Expected result                     |
| -------------------- | ----------------------------------- |
| Valid JWT            | WebSocket connected                 |
| Expired JWT          | Connection rejected                 |
| No JWT cookie        | 4401                                |
| Customer A order     | Customer A notification             |
| Customer A order     | Admin notification                  |
| Customer B order     | Customer A notification পাবে না     |
| Admin changes status | Relevant customer notification পাবে |

একটা গুরুত্বপূর্ণ production limitation: Redis Pub/Sub-এর মতো Channel Layer delivery স্থায়ীভাবে store করে না। Client offline থাকলে notification হারাতে পারে। তাই database-এ notification save করবে, আর WebSocket-কে শুধু instant delivery mechanism হিসেবে ব্যবহার করবে।

# 17. যেকোনো Django project-এ apply করার reusable formula

এই অংশটা সবচেয়ে ভালোভাবে মনে রাখবে।

| Layer           | Reusable? | কাজ                          |
| --------------- | --------- | ---------------------------- |
| `settings.py`   | Yes       | Channels + Redis             |
| `asgi.py`       | Yes       | HTTP + WebSocket             |
| `middleware.py` | Yes       | JWT Authentication           |
| `routing.py`    | Yes       | WebSocket URL                |
| `consumers.py`  | Partially | Project-specific events      |
| `services.py`   | Yes       | Notification sending         |
| Frontend hook   | Yes       | WebSocket connection         |
| Business views  | No        | Project-specific integration |

উদাহরণ:

Chat application:

```
group_name = f"chat_{room_id}"
```

E-commerce:

```
group_name = f"user_{user_id}"
```

Food delivery:

```
group_name = f"order_{order_id}"
```

তবে group-এ join করার আগে প্রতিটি ক্ষেত্রে user-এর ওই resource access করার permission verify করতে হবে।

# 18. Advanced developer হিসেবে পরবর্তী কোন বিষয়গুলো শিখবে?

আমার recommendation হলো এই ক্রমে:

Django Channels Advanced Roadmap

Recommended

1. JWT WebSocket Authentication

   Cookie-based authentication, token expiry, refresh এবং revocation।
2. Multiple Consumers

   NotificationConsumer, ChatConsumer, OrderTrackingConsumer।
3. Group Management

   User group, admin group, room group, order group এবং authorization।
4. Database + WebSocket

   Notification model, transactional outbox, retry এবং missed events recovery।
5. Celery + Channels + Redis

   Background task থেকে real-time notification।
6. Production Scaling

   Multiple ASGI workers, Redis, Nginx, monitoring এবং deployment।

## আমার একটি পরামর্শ

তোমার জন্য সবচেয়ে ভালো হবে প্রথমে E-commerce-এর একটি complete real-time notification system তৈরি করা। তারপর একই infrastructure দিয়ে Live Chat এবং Live Order Tracking তৈরি করা।

এতে Django Channels-এর প্রায় সব গুরুত্বপূর্ণ concept practicalভাবে শেখা হয়ে যাবে।

পরবর্তী ধাপে আমি তোমাকে E-commerce project-এর জন্য তিনটি আলাদা Consumer (Notification, Chat, OrderTracking), JWT authentication এবং Next.js integration-সহ একটি reusable production architecture তৈরি করে দেখাতে পারি।

------
চলো, এবার তোমার E-commerce project-কে একটি complete Real-time Django Channels Architecture-এ নিয়ে যাই।

এবার আমরা তিনটি আলাদা Consumer তৈরি করব:

1. NotificationConsumer — নতুন Order, Payment, Status Update notification।
2. ChatConsumer — Customer এবং Admin-এর real-time chat।
3. OrderTrackingConsumer — Order-এর live delivery status এবং location update।

আমাদের architecture এমন হবে যেন পরবর্তীতে অন্য Django project-এও একই infrastructure reuse করতে পারো।

# 1. Final architecture

Next.js Frontend

JWT Cookie + WebSocket Hooks

Django ASGI + JWT Middleware

Notification

Consumer 1

Chat

Consumer 2

Tracking

Consumer 3

Redis Channel Layer

Group messaging across ASGI workers

PostgreSQL / Database

Orders, Chat Messages, Notifications, Tracking History

# 2. Final folder structure

```
ecommerce/
│
├── config/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── routing.py
│
├── accounts/
│   └── ...
│
├── orders/
│   ├── models.py
│   ├── views.py
│   └── serializers.py
│
├── notifications/
│   ├── models.py
│   ├── consumers.py
│   ├── routing.py
│   ├── services.py
│   └── serializers.py
│
├── chat/
│   ├── models.py
│   ├── consumers.py
│   ├── routing.py
│   ├── services.py
│   └── serializers.py
│
├── tracking/
│   ├── models.py
│   ├── consumers.py
│   ├── routing.py
│   ├── services.py
│   └── serializers.py
│
└── manage.py
```

আগের ধাপে তৈরি JWT middleware এবং Redis configuration থাকবে। তিনটি app-ই একই authentication infrastructure ব্যবহার করবে।

# 3. Common JWT Authentication

আগের middleware-টি তিনটি Consumer-ই ব্যবহার করবে। তবে এখানে production-এর জন্য একটি গুরুত্বপূর্ণ improvement করব:

- JWT query parameter-এ পাঠাব না।
- HttpOnly cookie থেকে access token নেব।
- Invalid, expired বা inactive user reject করব।
- WebSocket Origin validate করব।

`notifications/middleware.py`-এ common middleware রাখতে পারো, কারণ তিনটি app একই middleware import করবে।

```
from http.cookies import SimpleCookiefrom channels.db import database_sync_to_asyncfrom channels.middleware import BaseMiddlewarefrom django.contrib.auth.models import AnonymousUserfrom rest_framework_simplejwt.authentication import JWTAuthenticationfrom rest_framework_simplejwt.exceptions import InvalidToken, TokenError@database_sync_to_asyncdef get_user(token):    try:        auth = JWTAuthentication()        validated_token = auth.get_validated_token(token)        user = auth.get_user(validated_token)        if not user.is_active:            return AnonymousUser()        return user    except (InvalidToken, TokenError):        return AnonymousUser()class JWTAuthMiddleware(BaseMiddleware):    async def __call__(self, scope, receive, send):        headers = dict(scope.get("headers", []))        cookies = SimpleCookie()        try:
```

এখানে তিনটি Consumer-এর জন্য আলাদা JWT middleware লাগবে না।

# 4. Notification Consumer

প্রথমে Notification model তৈরি করি।

`notifications/models.py`

```
from django.db import modelsfrom django.conf import settingsclass Notification(models.Model):    recipient = models.ForeignKey(        settings.AUTH_USER_MODEL,        on_delete=models.CASCADE,        related_name="notifications"    )    event = models.CharField(max_length=100)    message = models.TextField()    data = models.JSONField(default=dict, blank=True)    is_read = models.BooleanField(default=False)    created_at = models.DateTimeField(auto_now_add=True)    class Meta:        ordering = ["-created_at"]
```

Migration:

```
python manage.py makemigrations notifications
python manage.py migrate
```

`notifications/consumers.py`

```
from channels.generic.websocket import AsyncJsonWebsocketConsumerclass NotificationConsumer(AsyncJsonWebsocketConsumer):    async def connect(self):        user = self.scope["user"]        if not user.is_authenticated:            await self.close(code=4401)            return        self.user_group = f"user_{user.id}"        await self.channel_layer.group_add(            self.user_group,            self.channel_name        )        if user.is_staff:            await self.channel_layer.group_add(                "admin_notifications",                self.channel_name            )        await self.accept()    async def disconnect(self, close_code):        if hasattr(self, "user_group"):            await self.channel_layer.group_discard(                self.user_group,                self.channel_name            )
```

এখানে `notification()` হচ্ছে event handler।

যখন অন্য কোথাও থেকে:

```
"type": "notification"
```

পাঠানো হবে, Channels স্বয়ংক্রিয়ভাবে `notification()` execute করবে।

## Notification service

`notifications/services.py`

```
from asgiref.sync import async_to_syncfrom channels.layers import get_channel_layerfrom .models import Notificationdef notify_user(user_id, event, message, data=None):    data = data or {}    # Save notification in database    notification = Notification.objects.create(        recipient_id=user_id,        event=event,        message=message,        data=data    )    channel_layer = get_channel_layer()    async_to_sync(channel_layer.group_send)(        f"user_{user_id}",        {            "type": "notification",            "event": event,            "message": message,            "data": data        }    )    return notification
```

Admin notification পাঠানোর জন্যও database record তৈরি করার একটি dedicated service রাখবে, যাতে notification history সংরক্ষিত থাকে।

# 5. Chat Consumer

এবার Live Chat তৈরি করব।

প্রথমে দুটি model লাগবে:

- ChatRoom
- ChatMessage

`chat/models.py`

```
import uuidfrom django.db import modelsfrom django.conf import settingsclass ChatRoom(models.Model):    id = models.UUIDField(        primary_key=True,        default=uuid.uuid4,        editable=False    )    participants = models.ManyToManyField(        settings.AUTH_USER_MODEL,        related_name="chat_rooms"    )    created_at = models.DateTimeField(auto_now_add=True)class ChatMessage(models.Model):    room = models.ForeignKey(        ChatRoom,        on_delete=models.CASCADE,        related_name="messages"    )    sender = models.ForeignKey(        settings.AUTH_USER_MODEL,        on_delete=models.CASCADE    )    content = models.TextField()
```

Migration:

```
python manage.py makemigrations chat
python manage.py migrate
```

## Chat Consumer

`chat/consumers.py`

```
from channels.db import database_sync_to_asyncfrom channels.generic.websocket import AsyncJsonWebsocketConsumerfrom .models import ChatRoom, ChatMessageclass ChatConsumer(AsyncJsonWebsocketConsumer):    async def connect(self):        user = self.scope["user"]        if not user.is_authenticated:            await self.close(code=4401)            return        self.room_id = self.scope["url_route"]["kwargs"]["room_id"]        allowed = await self.check_room_access(            self.room_id,            user.id        )        if not allowed:            await self.close(code=4403)            return        self.room_group = f"chat_{self.room_id.hex}"        await self.channel_layer.group_add(            self.room_group,            self.channel_name        )        await self.accept()
```

এখানে Security কেন গুরুত্বপূর্ণ?

ধরো Customer A-এর room ID হলো `abc123`।

Customer B যদি সেই room ID ব্যবহার করে WebSocket connect করতে চায়, তাহলে:

```
ChatRoom.objects.filter(    id=room_id,    participants__id=user_id).exists()
```

তার access থাকবে না।

অর্থাৎ শুধু JWT valid হলেই Chat access পাওয়া যাবে না। Room-এর participant-ও হতে হবে।

Production-এ message rate limiting, spam prevention, moderation এবং message history pagination-ও যোগ করবে।

## Chat routing

`chat/routing.py`

```
from django.urls import pathfrom .consumers import ChatConsumerwebsocket_urlpatterns = [    path(        "ws/chat/<uuid:room_id>/",        ChatConsumer.as_asgi()    ),]
```

# 6. Order Tracking Consumer

এখন live order tracking তৈরি করব।

এখানে একটি গুরুত্বপূর্ণ design decision:

Customer শুধু tracking update receive করবে। Customer নিজে WebSocket দিয়ে order status বা delivery location পরিবর্তন করতে পারবে না।

Location update শুধু authorized delivery partner-এর REST API বা trusted backend service থেকে আসবে।

ধরি existing `orders.Order` model-এ `user` এবং `status` field আছে।

`tracking/models.py`

```
from django.db import modelsfrom django.conf import settingsclass OrderTrackingEvent(models.Model):    order = models.ForeignKey(        "orders.Order",        on_delete=models.CASCADE,        related_name="tracking_events"    )    updated_by = models.ForeignKey(        settings.AUTH_USER_MODEL,        on_delete=models.SET_NULL,        null=True    )    status = models.CharField(max_length=50)    latitude = models.DecimalField(        max_digits=10,        decimal_places=7,        null=True,        blank=True    )    longitude = models.DecimalField(        max_digits=10,        decimal_places=7,        null=True,        blank=True    )    created_at = models.DateTimeField(auto_now_add=True)
```

Migration:

```
python manage.py makemigrations tracking
python manage.py migrate
```

## Tracking Consumer

`tracking/consumers.py`

```
from channels.db import database_sync_to_asyncfrom channels.generic.websocket import AsyncJsonWebsocketConsumerfrom orders.models import Orderclass OrderTrackingConsumer(AsyncJsonWebsocketConsumer):    async def connect(self):        user = self.scope["user"]        if not user.is_authenticated:            await self.close(code=4401)            return        self.order_id = self.scope["url_route"]["kwargs"]["order_id"]        allowed = await self.check_order_access(            self.order_id,            user.id,            user.is_staff        )        if not allowed:            await self.close(code=4403)            return        self.group_name = f"order_tracking_{self.order_id}"        await self.channel_layer.group_add(            self.group_name,            self.channel_name        )        await self.accept()
```

এই example-এ customer নিজের order এবং staff যেকোনো order দেখতে পারবে। Delivery partner-কে অনুমতি দিতে চাইলে `check_order_access()`-এ তোমার Order model-এর assigned delivery user field অনুযায়ী permission যোগ করবে।

# 7. Tracking service

`tracking/services.py`

এই service-টি DRF View, Celery task অথবা অন্য backend service থেকে call করতে পারবে।

```
from asgiref.sync import async_to_syncfrom channels.layers import get_channel_layerfrom .models import OrderTrackingEventdef publish_tracking_update(    order,    status,    updated_by=None,    latitude=None,    longitude=None):    tracking = OrderTrackingEvent.objects.create(        order=order,        updated_by=updated_by,        status=status,        latitude=latitude,        longitude=longitude    )    channel_layer = get_channel_layer()    async_to_sync(channel_layer.group_send)(        f"order_tracking_{order.id}",        {            "type": "tracking_update",            "order_id": order.id,            "status": status,            "latitude": (                float(latitude) if latitude is not None else None            ),            "longitude": (                float(longitude) if longitude is not None else None            )
```

যখন delivery partner location update করবে, তখন backend service থেকে call করবে:

```
publish_tracking_update(    order=order,    status="on_the_way",    updated_by=request.user,    latitude=23.8103,    longitude=90.4125)
```

এখানে latitude এবং longitude শুধু উদাহরণ।

Production-এ delivery partner-এর assigned order যাচাই না করে এই service call করার অনুমতি দেবে না। Location update-এর frequency limit এবং location data retention policy-ও রাখবে।

# 8. তিনটি Routing একসঙ্গে combine

এবার তিনটি app-এর routing combine করব।

`config/routing.py`

```
from notifications.routing import (    websocket_urlpatterns as notification_routes)from chat.routing import (    websocket_urlpatterns as chat_routes)from tracking.routing import (    websocket_urlpatterns as tracking_routes)websocket_urlpatterns = (    notification_routes    + chat_routes    + tracking_routes)
```

`tracking/routing.py`

```
from django.urls import pathfrom .consumers import OrderTrackingConsumerwebsocket_urlpatterns = [    path(        "ws/orders/<int:order_id>/tracking/",        OrderTrackingConsumer.as_asgi()    ),]
```

# 9. Final ASGI configuration

`config/asgi.py`

```
import osos.environ.setdefault(    "DJANGO_SETTINGS_MODULE",    "config.settings")from django.core.asgi import get_asgi_applicationdjango_asgi_app = get_asgi_application()from channels.routing import ProtocolTypeRouter, URLRouterfrom channels.security.websocket import (    AllowedHostsOriginValidator)from notifications.middleware import JWTAuthMiddlewarefrom config.routing import websocket_urlpatternsapplication = ProtocolTypeRouter({    "http": django_asgi_app,    "websocket": AllowedHostsOriginValidator(        JWTAuthMiddleware(            URLRouter(websocket_urlpatterns)        )    ),})
```

এখন তোমার তিনটি WebSocket endpoint:

| Feature        | WebSocket URL                     |
| -------------- | --------------------------------- |
| Notification   | `/ws/notifications/`              |
| Chat           | `/ws/chat/<room_id>/`             |
| Order Tracking | `/ws/orders/<order_id>/tracking/` |

# 10. Next.js reusable WebSocket Hook

এবার Frontend architecture তৈরি করব।

আমরা একটি common hook বানাব, যেটা তিনটি feature-এ reuse করতে পারবে।

`hooks/useWebSocket.js`

```
"use client";

import { useEffect, useRef, useState } from "react";

export function useWebSocket(url) {

    const socketRef = useRef(null);

    const [connected, setConnected] = useState(false);

    const [messages, setMessages] = useState([]);

    useEffect(() => {

        if (!url) return;

        let socket;
        let reconnectTimer;
        let retry = 0;
        let active = true;

        const connect = () => {

            if (!active) return;

            socket = new WebSocket(url);

            socketRef.current = socket;

            socket.onopen = () => {
                retry = 0;
                setConnected(true);
            };

            socket.onmessage = (event) => {

                try {

                    const data = JSON.parse(event.data);

                    setMessages(prev => [
                        ...prev,
                        data
                    ]);

                } catch (error) {
                    console.error("Invalid WS message", error);
                }
            };

            socket.onclose = (event) => {

                setConnected(false);

                if (!active) return;

                // Do not retry authentication/permission failures
                if ([4401, 4403].includes(event.code)) {
                    return;
                }

                const delay = Math.min(
                    1000 * (2 ** retry),
                    30000
                );

                retry++;

                reconnectTimer = setTimeout(
                    connect,
                    delay
                );
            };

            socket.onerror = () => {
                socket.close();
            };
        };

        connect();

        return () => {

            active = false;

            clearTimeout(reconnectTimer);

            socket?.close();

            socketRef.current = null;
        };

    }, [url]);

    const sendMessage = (data) => {

        if (
            socketRef.current?.readyState === WebSocket.OPEN
        ) {
            socketRef.current.send(
                JSON.stringify(data)
            );
        }
    };

    return {
        connected,
        messages,
        sendMessage
    };
}
```

এখানে exponential backoff reconnect আছে।

একটি বিষয়: এই hook-এর `messages` state component-এর lifecycle-এ থাকে। Production application-এ message ID দিয়ে duplicate handling এবং reconnect-এর পর missed data REST API থেকে load করবে।

## 10.1 Notification hook

`hooks/useNotifications.js`

```
"use client";

import { useWebSocket } from "./useWebSocket";

export function useNotifications() {

    return useWebSocket(
        process.env.NEXT_PUBLIC_WS_URL +
        "/ws/notifications/"
    );
}
```

Usage:

```
"use client";

import { useNotifications } from "@/hooks/useNotifications";

export default function NotificationPanel() {

    const { connected, messages } = useNotifications();

    return (
        <div>

            <h2>
                {connected ? "Online" : "Offline"}
            </h2>

            {messages.map((item, index) => (

                <div key={index}>
                    {item.message}
                </div>

            ))}

        </div>
    );
}
```

## 10.2 Chat hook

`hooks/useChat.js`

```
"use client";

import { useWebSocket } from "./useWebSocket";

export function useChat(roomId) {

    const url = roomId
        ? `${process.env.NEXT_PUBLIC_WS_URL}/ws/chat/${roomId}/`
        : null;

    return useWebSocket(url);
}
```

Chat component:

```
"use client";

import { useState } from "react";
import { useChat } from "@/hooks/useChat";

export default function ChatBox({ roomId }) {

    const [message, setMessage] = useState("");

    const { connected, messages, sendMessage } =
        useChat(roomId);

    const handleSend = () => {

        if (!message.trim()) return;

        sendMessage({
            message: message
        });

        setMessage("");
    };

    return (
        <div>

            <p>
                {connected ? "Connected" : "Disconnected"}
            </p>

            {messages.map((item, index) => (

                <p key={index}>
                    {item.message}
                </p>

            ))}

            <input
                value={message}
                onChange={e => setMessage(e.target.value)}
                placeholder="Type message..."
            />

            <button
                disabled={!connected}
                onClick={handleSend}
            >
                Send
            </button>

        </div>
    );
}
```

## 10.3 Order tracking hook

`hooks/useOrderTracking.js`

```
"use client";

import { useWebSocket } from "./useWebSocket";

export function useOrderTracking(orderId) {

    const url = orderId
        ? `${process.env.NEXT_PUBLIC_WS_URL}/ws/orders/${orderId}/tracking/`
        : null;

    return useWebSocket(url);
}
```

Usage:

```
"use client";

import { useOrderTracking } from "@/hooks/useOrderTracking";

export default function OrderTracking({ orderId }) {

    const { connected, messages } =
        useOrderTracking(orderId);

    const latest = messages
        .filter(item => item.event === "tracking_update")
        .at(-1);

    return (

        <div>

            <p>
                Connection: {connected ? "Live" : "Offline"}
            </p>

            {latest && (
                <>
                    <h3>Order Status: {latest.status}</h3>

                    <p>
                        Latitude: {latest.latitude}
                    </p>

                    <p>
                        Longitude: {latest.longitude}
                    </p>
                </>
            )}

        </div>
    );
}
```

এটি tracking data দেখাবে। Real map-এ location দেখাতে Google Maps বা Mapbox-এর মতো mapping library integrate করতে পারবে।

গুরুত্বপূর্ণ: এই তিনটি hook-ই browser-এর native WebSocket API ব্যবহার করে। Browser automatically matching cookie পাঠায়। তাই access token JavaScript-এ expose করার প্রয়োজন নেই।

# 11. Existing DRF Order API থেকে Tracking Event পাঠানো

ধরো Admin order status পরিবর্তন করল।

`orders/views.py`

```
from django.db import transactionfrom tracking.services import publish_tracking_updatedef perform_update(self, serializer):    order = serializer.save()    order_id = order.id    status = order.status    user = self.request.user    transaction.on_commit(        lambda: publish_tracking_update(            order=order,            status=status,            updated_by=user        )    )
```

এখানে শুধু status পরিবর্তন হলেই event পাঠানোর জন্য আগের status-এর সঙ্গে নতুন status compare করবে।

একইভাবে delivery partner-এর location update endpoint থেকে `publish_tracking_update()` call করবে।

# 12. Production security checklist

এই architecture production-এ নেওয়ার আগে নিচের বিষয়গুলো নিশ্চিত করবে।

| Security / Reliability | কী করতে হবে                                 |
| ---------------------- | ------------------------------------------- |
| JWT                    | Expired/revoked token reject                |
| Cookie                 | HttpOnly, Secure, SameSite                  |
| Origin                 | AllowedHostsOriginValidator                 |
| Chat                   | Room participant permission                 |
| Tracking               | Order ownership permission                  |
| Admin                  | Staff permission                            |
| Rate limit             | Chat message ও location updates             |
| Redis                  | Password, private network, TLS where needed |
| Database               | Notification ও chat history persist         |
| Reconnect              | Exponential backoff                         |
| Recovery               | REST API দিয়ে missed events load            |
| Monitoring             | Connection, error ও Redis metrics           |

বিশেষভাবে মনে রাখবে:

- WebSocket connection দীর্ঘসময় খোলা থাকে। JWT connect করার পর expire হলে connection নিজে থেকে বন্ধ হয় না। প্রয়োজন হলে token expiry অনুযায়ী connection close এবং refresh-এর পর reconnect করতে হবে।
- Chat message এবং notification database-এ save করতে হবে।
- Critical event-এর জন্য transactional outbox, retry এবং idempotency implement করবে।
- Redis Channel Layer-কে permanent message storage হিসেবে ব্যবহার করবে না।
- Notification, Chat ও Tracking endpoint-এ per-user connection এবং message rate limit রাখতে হবে।

# 13. Final testing

সব app `INSTALLED_APPS`-এ যুক্ত করো:

```
INSTALLED_APPS = [    "daphne",    "channels",    "rest_framework",    "accounts",    "orders",    "notifications",    "chat",    "tracking",]
```

তারপর:

```
python manage.py makemigrations
python manage.py migrate

python manage.py check

daphne -b 127.0.0.1 -p 8000 config.asgi:application
```

তিনটি URL test করবে:

```
ws://localhost:8000/ws/notifications/

ws://localhost:8000/ws/chat/ROOM_UUID/

ws://localhost:8000/ws/orders/100/tracking/
```

Production-এ `wss://` ব্যবহার করবে।

# 14. এখন পুরো architecture-এর মূল পার্থক্য বোঝো

| বিষয়             | Notification   | Chat              | Order Tracking           |
| ---------------- | -------------- | ----------------- | ------------------------ |
| Group            | `user_10`      | `chat_room_uuid`  | `order_tracking_100`     |
| কে message পাঠায় | Backend        | Customer/Admin    | Backend/Delivery service |
| কে receive করে   | User           | Room participants | Order owner/Admin        |
| Database         | Notification   | ChatMessage       | OrderTrackingEvent       |
| Real-time        | Yes            | Yes               | Yes                      |
| Permission       | User ownership | Room membership   | Order ownership          |

## 15. অন্য project-এ reuse করার নিয়ম

তোমার তৈরি infrastructure এখন তিনটি reusable layer-এ ভাগ করা যায়:

Reusable infrastructure

Core Channels Layer

ASGI, JWT middleware, Redis, common WebSocket hook, deployment configuration

Reusable features

Real-time Features

Notification, Chat, Tracking, Group management

Project-specific

Business Logic

Order, Delivery, Product, Customer, Course, Post ইত্যাদি

উদাহরণ:

- Social Media-তে `NotificationConsumer` reuse করবে, কিন্তু `LikeConsumer` নতুন তৈরি করতে পারবে।
- Food Delivery-তে `OrderTrackingConsumer` reuse করে delivery-specific permission যোগ করবে।
- LMS-এ `ChatConsumer` reuse করে course-based room permission যোগ করবে।

## 16. তোমার Advanced Practice Project

এই চারটি feature implement করলে Django Channels-এর architecture ভালোভাবে আয়ত্তে আসবে।

Project milestones

0/4

1\. Customer ও Admin notification

Order create, payment success, order status update

2\. Live customer support chat

Chat room, message history, online status

3\. Live delivery tracking

Delivery partner location, customer map update

4\. Production deployment

Redis, Daphne, Nginx, multiple workers, monitoring

আমার পরবর্তী recommendation: প্রথমে ChatConsumer-এর জন্য unread message, message history pagination, typing indicator, online/offline presence এবং room permission তৈরি করো। এগুলো শিখলে শুধু E-commerce নয়, যেকোনো professional real-time application তৈরি করার মতো দক্ষতা অর্জন করবে।

------
চলো এবার ChatConsumer-কে professional real-time chat system-এ উন্নীত করি। এবার শুধু message send/receive নয়, বরং WhatsApp বা Messenger-এর মতো chat functionality তৈরি করব।

তোমার existing stack অনুযায়ী implementation হবে:

- Backend: Django + DRF
- Authentication: SimpleJWT + HttpOnly Cookie
- WebSocket: Django Channels
- Broker: Redis
- Frontend: Next.js
- Database: PostgreSQL

আমরা পাঁচটি feature implement করব:

1\. Message History + Pagination

পুরোনো message page-by-page load হবে।

2\. Unread Message

কতগুলো message পড়া হয়নি তা দেখাবে।

3\. Typing Indicator

অন্য user message লিখছে কি না দেখাবে।

4\. Online / Offline Presence

User online নাকি offline তা দেখাবে।

5\. Room Permission

শুধু authorized participant chat access পাবে।

# 1. Complete Chat architecture

```
Next.js
   |
   | REST API
   | WebSocket
   |
Django ASGI
   |
JWT Middleware
   |
ChatConsumer
   |
   |------ Room Permission
   |------ Typing Indicator
   |------ Presence
   |------ Message Events
   |
Redis Channel Layer
   |
PostgreSQL
   |
   |------ ChatRoom
   |------ ChatParticipant
   |------ ChatMessage
   |------ MessageRead
```

এখানে একটি গুরুত্বপূর্ণ design decision: ChatRoom এবং ChatParticipant আলাদা model রাখব। এতে পরবর্তীতে group chat, admin support chat, customer support এবং participant-specific permission সহজ হবে।

# 2. Database models তৈরি

প্রথমে `chat/models.py` আপডেট করো।

```
import uuidfrom django.db import modelsfrom django.conf import settingsclass ChatRoom(models.Model):    id = models.UUIDField(        primary_key=True,        default=uuid.uuid4,        editable=False    )    name = models.CharField(        max_length=255,        blank=True    )    is_active = models.BooleanField(default=True)    created_at = models.DateTimeField(        auto_now_add=True    )class ChatParticipant(models.Model):    ROLE_CHOICES = [        ("customer", "Customer"),        ("admin", "Admin"),        ("support", "Support"),    ]    room = models.ForeignKey(        ChatRoom,
```

এখানে `MessageRead` model কেন আলাদা?

ধরো একটি group chat-এ ৫ জন user আছে। একটি message পাঠানো হলে ৪ জনের প্রত্যেকের read status আলাদা হতে পারে।

```
Message #101

User A: Sent
User B: Read
User C: Read
User D: Unread
User E: Unread
```

এভাবে প্রতিটি message-এর read receipt track করা যায়।

এবার migration:

```
python manage.py makemigrations chat
python manage.py migrate
```

# 3. Room Permission System

এটি সবচেয়ে গুরুত্বপূর্ণ security অংশ।

শুধু UUID জানলেই কেউ যেন chat room access করতে না পারে।

`chat/services.py`

```
from .models import ChatParticipantdef has_room_permission(room_id, user_id):    return ChatParticipant.objects.filter(        room_id=room_id,        user_id=user_id,        room__is_active=True,        is_active=True    ).exists()
```

এখন Consumer থেকে এই function call করতে পারবে।

আরেকটি গুরুত্বপূর্ণ বিষয়: Room creation এবং participant addition শুধু trusted DRF service/API দিয়ে হবে। WebSocket client-কে নিজের ইচ্ছায় অন্য user-কে room-এ যুক্ত করার permission দেবে না।

# 4. Message History + Pagination

আমার recommendation: Message history REST API দিয়ে load করবে, আর নতুন message WebSocket দিয়ে receive করবে।

এটি production application-এর জন্য ভালো pattern।

কারণ:

- পুরোনো message load করার জন্য WebSocket ব্যবহার করার দরকার নেই।
- DRF pagination সহজে ব্যবহার করা যায়।
- WebSocket শুধু real-time events handle করবে।

`chat/serializers.py`

```
from rest_framework import serializersfrom .models import ChatMessageclass ChatMessageSerializer(serializers.ModelSerializer):    sender_name = serializers.CharField(        source="sender.username",        read_only=True    )    class Meta:        model = ChatMessage        fields = [            "id",            "room",            "sender",            "sender_name",            "content",            "created_at"        ]        read_only_fields = [            "id",            "room",            "sender",            "created_at"        ]
```

`chat/pagination.py`

```
from rest_framework.pagination import CursorPaginationclass ChatMessagePagination(CursorPagination):    page_size = 30    ordering = "-created_at"    cursor_query_param = "cursor"
```

Cursor pagination ব্যবহার করলে অনেক message থাকলেও পুরোনো message efficiently load করা যায়। তবে একই timestamp-এর message-এর জন্য stable ordering নিশ্চিত করতে model-এ unique tie-breaker বা composite cursor strategy রাখবে। UUID ID-কে ordering-এ যুক্ত করে সেই ব্যবস্থা করতে পারো।

`chat/views.py`

```
from rest_framework.generics import ListAPIViewfrom rest_framework.permissions import IsAuthenticatedfrom .models import ChatMessagefrom .serializers import ChatMessageSerializerfrom .pagination import ChatMessagePaginationclass ChatHistoryView(ListAPIView):    serializer_class = ChatMessageSerializer    permission_classes = [IsAuthenticated]    pagination_class = ChatMessagePagination    def get_queryset(self):        room_id = self.kwargs["room_id"]        return ChatMessage.objects.filter(            room_id=room_id,            room__is_active=True,            room__participants__user=self.request.user,            room__participants__is_active=True        ).select_related(            "sender"        ).order_by(            "-created_at",            "-id"        )
```

এখানে pagination ordering-এ `-id` যোগ করেছি যাতে একই timestamp-এর message-এর মধ্যে stable ordering পাওয়া যায়। Production-এ custom cursor ordering configuration-ও যাচাই করবে।

`chat/urls.py`

```
from django.urls import pathfrom .views import ChatHistoryViewurlpatterns = [    path(        "rooms/<uuid:room_id>/messages/",        ChatHistoryView.as_view(),        name="chat-history"    ),]
```

`config/urls.py`

```
path("api/chat/", include("chat.urls")),
```

API request:

```
GET /api/chat/rooms/ROOM_UUID/messages/
```

Response:

```
{
    "next": "http://localhost:8000/api/chat/rooms/...",
    "previous": null,
    "results": [
        {
            "id": "message-uuid",
            "sender": 10,
            "sender_name": "customer",
            "content": "Hello",
            "created_at": "2026-11-06T10:00:00Z"
        }
    ]
}
```

Next page load করতে `next` URL ব্যবহার করবে।

# 5. Unread Message System

এখন প্রতিটি user কতগুলো message পড়েনি সেটা বের করব।

ধরি:

```
Room 1

Customer A sends 5 messages.

Customer B:
Unread = 5

Customer B opens chat and reads messages.

Unread = 0
```

## 5.1 Unread count API

`chat/views.py`-এ যোগ করো:

```
from django.db.models import Count, Qfrom rest_framework.views import APIViewfrom rest_framework.response import Responseclass UnreadCountView(APIView):    permission_classes = [IsAuthenticated]    def get(self, request, room_id):        room_access = ChatParticipant.objects.filter(            room_id=room_id,            user=request.user,            is_active=True,            room__is_active=True        ).exists()        if not room_access:            return Response(                {"detail": "Room not found"},                status=404            )        unread = ChatMessage.objects.filter(            room_id=room_id        ).exclude(            sender=request.user        ).exclude(            reads__user=request.user        ).count()        return Response({            "room_id": str(room_id),            "unread_count": unread
```

এখানে `ChatParticipant`, `ChatMessage` এবং `IsAuthenticated` import করতে হবে।

URL:

```
path(    "rooms/<uuid:room_id>/unread/",    UnreadCountView.as_view()),
```

## 5.2 Mark message as read

এখন customer chat open করলে messages read করতে পারবে।

`chat/views.py`

```
from django.utils import timezonefrom django.db import transactionfrom rest_framework.decorators import api_view, permission_classesfrom rest_framework.permissions import IsAuthenticatedfrom rest_framework.response import Responsefrom rest_framework import status@api_view(["POST"])@permission_classes([IsAuthenticated])def mark_messages_read(request, room_id):    has_access = ChatParticipant.objects.filter(        room_id=room_id,        user=request.user,        is_active=True,        room__is_active=True    ).exists()    if not has_access:        return Response(            {"detail": "Room not found"},            status=404        )    message_ids = request.data.get("message_ids", [])    if not isinstance(message_ids, list) or len(message_ids) > 100:        return Response(            {"detail": "Invalid message_ids"},            status=400        )    messages = ChatMessage.objects.filter(        room_id=room_id,
```

এখানে `MessageRead` import করতে হবে।

URL:

```
path(    "rooms/<uuid:room_id>/read/",    mark_messages_read),
```

এখন Next.js থেকে:

```
await fetch(
    `${API_URL}/api/chat/rooms/${roomId}/read/`,
    {
        method: "POST",
        credentials: "include",
        headers: {
            "Content-Type": "application/json",
            "X-CSRFToken": csrfToken
        },
        body: JSON.stringify({
            message_ids: unreadMessageIds
        })
    }
);
```

এখানে `csrfToken` তোমার configured CSRF cookie থেকে নিতে হবে।

Production improvement: `message_ids` শুধু ওই room-এর valid messages কি না যাচাই করবে, যেমন উপরের queryset করছে। আরও ভালো হবে message ID pagination-এর মাধ্যমে read watermark রাখা, যাতে প্রতিবার অনেক ID পাঠাতে না হয়।

# 6. Typing Indicator

এবার WhatsApp-এর মতো typing indicator তৈরি করব।

যখন Customer A লিখবে:

```
Customer A is typing...
```

Customer B-এর screen-এ দেখাবে।

এখানে typing indicator database-এ save করার প্রয়োজন নেই। এটি temporary WebSocket event।

`chat/consumers.py`

আগের ChatConsumer-কে নিচের updated version দিয়ে replace করো:

```
from channels.db import database_sync_to_asyncfrom channels.generic.websocket import AsyncJsonWebsocketConsumerfrom .models import ChatRoom, ChatMessage, ChatParticipantclass ChatConsumer(AsyncJsonWebsocketConsumer):    async def connect(self):        user = self.scope["user"]        if not user.is_authenticated:            await self.close(code=4401)            return        self.user = user        self.room_id = self.scope["url_route"]["kwargs"]["room_id"]        allowed = await self.check_room_access(            self.room_id,            user.id        )        if not allowed:            await self.close(code=4403)            return        self.room_group = f"chat_{self.room_id.hex}"        await self.channel_layer.group_add(            self.room_group,            self.channel_name        )
```

এখানে Client থেকে দুই ধরনের event পাঠাতে পারবে:

Message event:

```
{
    "type": "chat_message",
    "message": "Hello, how are you?"
}
```

Typing event:

```
{
    "type": "typing",
    "is_typing": true
}
```

Typing শেষ হলে:

```
{
    "type": "typing",
    "is_typing": false
}
```

Typing event-এর ক্ষেত্রে client-এর দেওয়া `sender_id` গ্রহণ করছি না। Backend authenticated user থেকে ID নিচ্ছে।

Production-এ typing event throttle করবে এবং client timeout দিয়ে typing state automatically clear করবে। Network disconnect হলে typing state-ও clear করতে হবে।

## Next.js typing implementation

Chat component-এ:

```
const handleTyping = () => {

    sendMessage({
        type: "typing",
        is_typing: true
    });

};
```

Input:

```
<input
    value={message}
    onChange={(e) => {

        setMessage(e.target.value);
        handleTyping();

    }}
    placeholder="Type a message..."
/>
```

Typing event receive:

```
messages.forEach((item) => {

    if (item.type === "typing") {

        console.log(
            item.sender_id,
            item.is_typing
        );

    }

});
```

এটি basic example। Production-এ debounce/throttle এবং inactivity timeout implement করবে, যাতে প্রতিটি keystroke-এ event flood না হয়।

# 7. Online / Offline Presence System

এখন সবচেয়ে interesting feature।

ধরো:

```
Customer A: Online 🟢
Customer B: Offline ⚫
Admin: Online 🟢
```

এখানে শুধু WebSocket connect থাকলেই online বলা যাবে না।

কারণ:

- একজন user একাধিক browser tab খুলতে পারে।
- একজন user mobile ও desktop দুটোতেই online থাকতে পারে।
- Server crash হলে disconnect callback নাও আসতে পারে।

তাই আমরা Redis Sorted Set ব্যবহার করব।

## 7.1 Redis presence service

`chat/presence.py`

```
import osimport timefrom redis.asyncio import Redisredis_client = Redis.from_url(    os.environ.get(        "PRESENCE_REDIS_URL",        "redis://127.0.0.1:6379/1"    ),    decode_responses=True)PRESENCE_TTL = 60async def update_presence(user_id, connection_id):    key = f"presence:user:{user_id}"    now = time.time()    await redis_client.zremrangebyscore(        key,        "-inf",        now    )    await redis_client.zadd(        key,        {            connection_id: now + PRESENCE_TTL        }    )
```

এখানে প্রত্যেক WebSocket connection-এর আলাদা ID থাকবে।

```
presence:user:10

connection-A
connection-B
connection-C
```

একটি tab বন্ধ হলে অন্য tab চালু থাকলে user offline হবে না।

আরও গুরুত্বপূর্ণ: শুধু `expire()` ব্যবহার করলে পুরো Redis key expire হওয়ার আগে disconnected socket-এর stale entry থাকতে পারে। তাই প্রতিবার heartbeat ও presence check-এ expired score remove করছি।

## 7.2 Presence broadcast

`chat/presence.py`-এর সঙ্গে আরেকটি helper তৈরি করো:

```
from channels.db import database_sync_to_asyncfrom .models import ChatParticipant@database_sync_to_asyncdef get_user_room_ids(user_id):    return list(        ChatParticipant.objects.filter(            user_id=user_id,            is_active=True,            room__is_active=True        ).values_list(            "room_id",            flat=True        )    )
```

এখন `ChatConsumer`-এ presence event broadcast করতে পারবে।

`connect()`-এর মধ্যে `group_add()` এবং `accept()`-এর পরে:

```
import uuidfrom .presence import update_presencefrom .presence import get_user_room_idsself.connection_id = str(uuid.uuid4())count = await update_presence(    self.user.id,    self.connection_id)if count == 1:    await self.broadcast_presence(True)
```

Consumer-এর মধ্যে method যোগ করো:

```
async def broadcast_presence(self, is_online):    room_ids = await get_user_room_ids(        self.user.id    )    for room_id in room_ids:        await self.channel_layer.group_send(            f"chat_{room_id.hex}",            {                "type": "presence_event",                "user_id": self.user.id,                "is_online": is_online            }        )async def presence_event(self, event):    if event["user_id"] == self.user.id:        return    await self.send_json({        "type": "presence",        "user_id": event["user_id"],        "is_online": event["is_online"]    })
```

`disconnect()`-এ:

```
from .presence import remove_presenceif hasattr(self, "connection_id"):    count = await remove_presence(        self.user.id,        self.connection_id    )    if count == 0:        await self.broadcast_presence(False)
```

## 7.3 Heartbeat

Server crash অথবা network disconnect-এর ক্ষেত্রে stale connection পরিষ্কার করার জন্য client থেকে প্রতি ২০ সেকেন্ডে heartbeat পাঠাবে।

Consumer-এর `receive_json()`-এ:

```
elif event_type == "heartbeat":    from .presence import update_presence    await update_presence(        self.user.id,        self.connection_id    )
```

Next.js:

```
const heartbeat = setInterval(() => {

    if (socket.readyState === WebSocket.OPEN) {

        socket.send(JSON.stringify({
            type: "heartbeat"
        }));

    }

}, 20000);
```

Component unmount হলে:

```
clearInterval(heartbeat);
```

Redis-এ ৬০ সেকেন্ড TTL থাকায় heartbeat বন্ধ হলে connection-টি পরে stale হয়ে যাবে।

Production note: Redis-এর `zadd` + `zremrangebyscore` + `zcard` operations-গুলো Lua script দিয়ে atomic করা ভালো। উপরের code learning implementation; multi-worker production-এ simultaneous connect/disconnect-এর race condition সামলাতে atomic presence transitions, heartbeat supervision এবং cleanup job যোগ করবে।

# 8. Next.js Complete Chat Component

এবার সব feature এক জায়গায় integrate করব।

`components/ChatRoom.jsx`

```
"use client";

import { useEffect, useRef, useState } from "react";
import { useChat } from "@/hooks/useChat";

export default function ChatRoom({
    roomId,
    initialMessages = []
}) {

    const [message, setMessage] = useState("");

    const [chatMessages, setChatMessages] =
        useState(initialMessages);

    const [typingUsers, setTypingUsers] =
        useState([]);

    const [onlineUsers, setOnlineUsers] =
        useState([]);

    const {
        connected,
        messages,
        sendMessage
    } = useChat(roomId);

    const processed = useRef(new Set());

    // Receive real-time events
    useEffect(() => {

        messages.forEach(item => {

            if (item.type === "chat_message") {

                if (processed.current.has(item.id)) return;

                processed.current.add(item.id);

                setChatMessages(prev => [
                    ...prev,
                    item
                ]);
            }

            if (item.type === "typing") {

                setTypingUsers(prev => {

                    if (item.is_typing) {

                        return [
                            ...new Set([
                                ...prev,
                                item.sender_id
                            ])
                        ];

                    }

                    return prev.filter(
                        id => id !== item.sender_id
                    );

                });

            }

            if (item.type === "presence") {

                setOnlineUsers(prev => {

                    if (item.is_online) {

                        return [
                            ...new Set([
                                ...prev,
                                item.user_id
                            ])
                        ];

                    }

                    return prev.filter(
                        id => id !== item.user_id
                    );

                });

            }

        });

    }, [messages]);

    // Heartbeat
    useEffect(() => {

        if (!connected) return;

        const timer = setInterval(() => {

            sendMessage({
                type: "heartbeat"
            });

        }, 20000);

        return () => clearInterval(timer);

    }, [connected, sendMessage]);

    const handleSend = () => {

        if (!message.trim() || !connected) return;

        sendMessage({
            type: "chat_message",
            message: message.trim()
        });

        setMessage("");

        sendMessage({
            type: "typing",
            is_typing: false
        });

    };

    return (

        <div className="p-4 border rounded-xl">

            <h2>Live Chat</h2>

            <p>
                Status: {connected ? "Online" : "Offline"}
            </p>

            <div className="space-y-3">

                {chatMessages.map(item => (

                    <div key={item.id}>
                        {item.message}
                    </div>

                ))}

            </div>

            {typingUsers.length > 0 && (

                <p className="text-sm text-gray-500">
                    Someone is typing...
                </p>

            )}

            <p>
                Online users: {onlineUsers.length}
            </p>

            <input
                value={message}
                onChange={e => {

                    setMessage(e.target.value);

                    sendMessage({
                        type: "typing",
                        is_typing: true
                    });

                }}
                placeholder="Write message..."
            />

            <button
                disabled={!connected}
                onClick={handleSend}
            >
                Send
            </button>

        </div>
    );
}
```

এটি একটি integration example, সম্পূর্ণ production chat UI নয়। বাস্তবে typing timeout, message deduplication, reconnect recovery, scroll management এবং read receipt handling আলাদা করে implement করবে।

# 9. Chat API endpoints summary

এখন তোমার chat backend-এ এই API structure থাকবে:

| Method | Endpoint                         | কাজ                |
| ------ | -------------------------------- | ------------------ |
| GET    | `/api/chat/rooms/`               | User-এর chat rooms |
| GET    | `/api/chat/rooms/{id}/messages/` | Message history    |
| GET    | `/api/chat/rooms/{id}/unread/`   | Unread count       |
| POST   | `/api/chat/rooms/{id}/read/`     | Mark as read       |

আর WebSocket events:

| Event          | Direction       | কাজ                  |
| -------------- | --------------- | -------------------- |
| `chat_message` | Both            | Message send/receive |
| `typing`       | Both            | Typing indicator     |
| `heartbeat`    | Client → Server | Presence refresh     |
| `presence`     | Server → Client | Online/offline       |
| `read_receipt` | Server → Client | Read status update   |

Read receipt-এর জন্য mark-read API-তে successful database update-এর পরে room group-এ `read_receipt` event পাঠানোর service যোগ করবে। শুধু message ID নয়, কোন user read করেছে সেটিও event-এ পাঠাবে।

# 10. Production Testing Checklist

Professional Chat System

0/14 completed

ChatParticipant দিয়ে room permission যাচাই

Unauthorized user-এর connection reject

Message history cursor pagination

Unread count API

Mark as read API

Typing indicator

Typing timeout

Multiple device presence

Redis heartbeat

Online/offline broadcast

Read receipt event

Reconnect ও missed message recovery

Chat rate limiting

Multiple ASGI workers testing

# 11. Advanced Architecture: কোন কাজ কোথায় হবে?

এটি মনে রাখবে:

| কাজ                      | Technology                 |
| ------------------------ | -------------------------- |
| Old messages             | DRF + Cursor Pagination    |
| New messages             | Channels                   |
| Unread count             | PostgreSQL                 |
| Read receipts            | PostgreSQL + Channels      |
| Typing                   | Channels                   |
| Online presence          | Redis                      |
| Room permission          | Django ORM                 |
| JWT authentication       | Custom Channels Middleware |
| Background notifications | Celery + Channels          |
| Message persistence      | PostgreSQL                 |

সবচেয়ে গুরুত্বপূর্ণ design principle: WebSocket হলো real-time communication layer, database নয়। সব permanent information database-এ রাখবে।

## 12. এবার তোমার জন্য Advanced Challenge

তুমি যেহেতু DRF এবং Next.js জানো, আমি পরবর্তী ধাপে এই তিনটি বিষয় শেখার পরামর্শ দেব:

1. Group Chat: Multiple participants, group admin, member add/remove।
2. Message Delivery Status: Sent → Delivered → Read, WhatsApp-এর মতো।
3. Scalable Presence: Redis atomic operations, multi-server connection management, heartbeat cleanup।

এগুলো implement করতে পারলে তোমার Chat System শুধু E-commerce customer support-এর জন্য নয়, standalone Messenger বা Slack-style application তৈরির ভিত্তিও হয়ে যাবে।

পরবর্তী practical milestone হিসেবে WhatsApp-style Sent, Delivered, Seen + Group Chat implement করাই সবচেয়ে ভালো হবে।

---
