For an e-commerce project, Django Channels is useful for real-time features such as:

- Order-status updates (“Packed”, “Shipped”, “Delivered”)
- Live stock updates
- Admin/customer notifications
- Customer-support chat

Your project is currently a basic Django project, so add Channels like this.

1. Install dependencies:

```bash
source env/bin/activate
pip install "channels[daphne]" channels_redis
```

2. Update `config/settings.py`:

```python
INSTALLED_APPS = [
    "daphne",  # must be first
    # existing Django apps...
]

ASGI_APPLICATION = "config.asgi.application"

CHANNEL_LAYERS = {
    "default": {
        "BACKEND": "channels_redis.core.RedisChannelLayer",
        "CONFIG": {
            "hosts": [("127.0.0.1", 6379)],
        },
    },
}
```

3. Update `config/asgi.py`:

```python
import os

from channels.auth import AuthMiddlewareStack
from channels.routing import ProtocolTypeRouter, URLRouter
from channels.security.websocket import AllowedHostsOriginValidator
from django.core.asgi import get_asgi_application
from django.urls import path

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings")

django_asgi_app = get_asgi_application()

from orders.consumers import OrderStatusConsumer

application = ProtocolTypeRouter({
    "http": django_asgi_app,
    "websocket": AllowedHostsOriginValidator(
        AuthMiddlewareStack(
            URLRouter([
                path(
                    "ws/orders/<int:order_id>/",
                    OrderStatusConsumer.as_asgi(),
                ),
            ])
        )
    ),
})
```

4. Create `orders/consumers.py`:

```python
from channels.generic.websocket import AsyncJsonWebsocketConsumer


class OrderStatusConsumer(AsyncJsonWebsocketConsumer):
    async def connect(self):
        self.order_id = self.scope["url_route"]["kwargs"]["order_id"]

        if not self.scope["user"].is_authenticated:
            await self.close()
            return

        self.group_name = f"order_{self.order_id}"
        await self.channel_layer.group_add(self.group_name, self.channel_name)
        await self.accept()

    async def disconnect(self, close_code):
        await self.channel_layer.group_discard(
            self.group_name, self.channel_name
        )

    async def order_status_changed(self, event):
        await self.send_json({
            "order_id": event["order_id"],
            "status": event["status"],
        })
```

5. When an order’s status changes in a normal Django view, admin action, or signal:

```python
from asgiref.sync import async_to_sync
from channels.layers import get_channel_layer

channel_layer = get_channel_layer()

async_to_sync(channel_layer.group_send)(
    f"order_{order.id}",
    {
        "type": "order_status_changed",
        "order_id": order.id,
        "status": order.status,
    },
)
```

6. Frontend JavaScript:

```javascript
const orderId = 12;
const protocol = window.location.protocol === "https:" ? "wss" : "ws";

const socket = new WebSocket(
  `${protocol}://${window.location.host}/ws/orders/${orderId}/`
);

socket.onmessage = (event) => {
  const data = JSON.parse(event.data);
  document.querySelector("#order-status").textContent = data.status;
};
```

For local Redis:

```bash
docker run --rm -p 6379:6379 redis:7
python manage.py runserver
```

Important: verify that the logged-in user actually owns the order before allowing the WebSocket connection; otherwise someone could change the URL and subscribe to another customer’s updates. Redis is the suitable shared channel layer for production—don’t use an in-memory layer there. [Channels installation](https://channels.readthedocs.io/en/stable/installation.html) · [deployment/channel-layer configuration](https://channels.readthedocs.io/en/latest/deploying.html)


----
