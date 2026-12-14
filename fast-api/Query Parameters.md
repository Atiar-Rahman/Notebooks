# **FastAPI Lesson: Query Parameters (Query Parameter কী?)**

FastAPI-তে **Query Parameters** ব্যবহার করা হয় URL-এর মাধ্যমে API-তে অতিরিক্ত তথ্য পাঠানোর জন্য। সাধারণত data filtering, searching, sorting এবং pagination-এর কাজে এটি ব্যবহার করা হয়।

যেহেতু তুমি Django REST Framework (DRF) জানো, তাই DRF-এর সঙ্গেও তুলনা করব।

## **1. Query Parameter কী?**

ধরো, তোমার API endpoint:

```
GET /products
```

এখন তুমি শুধু প্রথম 10টি product দেখতে চাও।

তাহলে request হবে:

```
GET /products?skip=0&limit=10
```

এখানে:

- `?` → Query parameter শুরু করে।
- `skip=0` → প্রথম কতটি item বাদ দেবে।
- `limit=10` → সর্বোচ্চ কতটি item ফেরত দেবে।
- `&` → একাধিক query parameter আলাদা করে।

**URL Structure**

## **/products?skip=0&limit=10**

Path

**/products**

Query 1

**skip=0**

Query 2

**limit=10**

## **2. Basic Query Parameter তৈরি**

প্রথমে project তৈরি করো।

```
mkdir fastapi-query
cd fastapi-query

python3 -m venv venv
source venv/bin/activate

pip install fastapi uvicorn
```

`main.py`

```
from fastapi import FastAPIapp = FastAPI()@app.get("/products")def get_products(limit: int = 10):    
	return {        
		"limit": limit,        
		"message": "Products retrieved successfully"    
	}
```

Server চালাও:

```
uvicorn main:app --reload
```

Browser-এ যাও:

```
http://127.0.0.1:8000/products?limit=5
```

Response:

```
{
    "limit": 5,
    "message": "Products retrieved successfully"
}
```

**এখানে কী ঘটছে?**

```
def get_products(limit: int = 10):
```

- `limit` হলো query parameter।
- `int` হলো data type।
- `10` হলো default value।
- User যদি `limit` না পাঠায়, তাহলে FastAPI নিজে থেকে 10 ব্যবহার করবে।

## **3. Multiple Query Parameters**

একসঙ্গে একাধিক query parameter ব্যবহার করা যায়।

```
@app.get("/products")def get_products(    skip: int = 0,    limit: int = 10,    search: str = ""):    return {        "skip": skip,        "limit": limit,        "search": search    }
```

Request:

```
GET /products?skip=10&limit=5&search=laptop
```

Response:

```
{
    "skip": 10,
    "limit": 5,
    "search": "laptop"
}
```

## **4. Optional Query Parameters**

কোনো parameter পাঠানো বাধ্যতামূলক না হলে Optional ব্যবহার করতে পারো।

```
from typing import Optional@app.get("/products")
def get_products(category: Optional[str] = None):    
return {        "category": category    }
```

Request:

```
GET /products
```

Response:

```
{
    "category": null
}
```

অথবা:

```
GET /products?category=electronics
```

Response:

```
{
    "category": "electronics"
}
```

Python 3.10+ এ এভাবেও লেখা যায়:

```
def get_products(category: str | None = None):    return {"category": category}
```

## **5. Query Parameter Validation**

Production API-তে validation খুব গুরুত্বপূর্ণ।

ধরো, তুমি চাও:

- `limit` সর্বনিম্ন 1 হবে।
- `limit` সর্বোচ্চ 100 হবে।
- `skip` negative হতে পারবে না।

FastAPI-এর `Query()` ব্যবহার করব।

```
from fastapi import FastAPI, Queryapp = FastAPI()@app.get("/products")def get_products(    skip: int = Query(default=0, ge=0),    limit: int = Query(default=10, ge=1, le=100)):    return {        "skip": skip,        "limit": limit    }
```

Validation rules:

| Parameter | Validation | অর্থ          |
| --------- | ---------- | ------------- |
| skip      | ge=0       | 0 বা তার বেশি |
| limit     | ge=1       | সর্বনিম্ন 1   |
| limit     | le=100     | সর্বোচ্চ 100  |

যদি request করো:

```
GET /products?limit=500
```

FastAPI automatically HTTP 422 validation error দেবে।

## **6. Real-world Product Filtering API**

এবার আমরা একাধিক Query Parameter ব্যবহার করে একটি বাস্তব উদাহরণ তৈরি করব।

```
from fastapi import FastAPI, Query

app = FastAPI()

products = [
    {"id": 1, "name": "Laptop", "category": "electronics", "price": 800},
    {"id": 2, "name": "Phone", "category": "electronics", "price": 500},
    {"id": 3, "name": "Shirt", "category": "fashion", "price": 30},
    {"id": 4, "name": "Shoes", "category": "fashion", "price": 60},
]


@app.get("/products")
def get_products(
    search: str | None = None,
    category: str | None = None,
    min_price: float | None = Query(default=None, ge=0),
    max_price: float | None = Query(default=None, ge=0),
    skip: int = Query(default=0, ge=0),
    limit: int = Query(default=10, ge=1, le=100)
):

    result = products

    if search:
        result = [
            p for p in result
            if search.lower() in p["name"].lower()
        ]

    if category:
        result = [
            p for p in result
            if p["category"] == category
        ]

    if min_price is not None:
        result = [
            p for p in result
            if p["price"] >= min_price
        ]

    if max_price is not None:
        result = [
            p for p in result
            if p["price"] <= max_price
        ]

    total = len(result)

    result = result[skip:skip + limit]

    return {
        "total": total,
        "skip": skip,
        "limit": limit,
        "results": result
    }
```

Request:

```
GET /products?category=electronics&min_price=400&max_price=900&skip=0&limit=5
```

সম্ভাব্য Response:

```
{
    "total": 2,
    "skip": 0,
    "limit": 5,
    "results": [
        {
            "id": 1,
            "name": "Laptop",
            "category": "electronics",
            "price": 800
        },
        {
            "id": 2,
            "name": "Phone",
            "category": "electronics",
            "price": 500
        }
    ]
}
```

## **7. FastAPI vs Django REST Framework**

| বিষয়            | FastAPI            | DRF                          |
| --------------- | ------------------ | ---------------------------- |
| Query parameter | Function arguments | `request.query_params`       |
| Default value   | `limit: int = 10`  | `request.query_params.get()` |
| Validation      | `Query()`          | Serializer                   |
| Type conversion | Automatic          | Manual বা Serializer         |
| Optional        | `str \\| None`     | `required=False`             |
| Documentation   | Automatic OpenAPI  | Schema tools                 |

DRF উদাহরণ:

```
def get(self, request):
    limit = int(request.query_params.get("limit", 10))
    return Response({"limit": limit})
```

FastAPI:

```
@app.get("/products")
def get_products(limit: int = 10):    
	return {"limit": limit}
```

FastAPI-তে অনেক ক্ষেত্রে type conversion এবং validation framework নিজেই পরিচালনা করে।

## **8. Swagger UI দিয়ে পরীক্ষা**

Browser:

```
http://127.0.0.1:8000/docs
```

[Part 1: Managing Lifespan Events in FastAPI with Redis Example](https://images.openai.com/static-rsc-4/_dpaLbkz08NIvQrkHLP0JkUwuv6arF20WOvwrCH2Z4R_nmTiZn0J-jIRNA26O1D7YPEfdP97h8knB4Few-pmkbkM6t1ocJmmHzE8ewcoTR418r3KMl3xzxk7TgcZBQcQPbDpK_Ao4B_mm8gBhUv1GQhh58gWSrs-elxdCbSQWGk?purpose=inline)

[readmedium.com](https://readmedium.com/part-1-managing-lifespan-events-in-fastapi-with-redis-example-a63db39bc5eb?utm_source=chatgpt.com)

এখানে তুমি:

1. `/products` endpoint নির্বাচন করবে।
2. Try it out ক্লিক করবে।
3. Query parameter-এর value দেবে।
4. Execute করবে।
5. Response দেখবে।

## **9. তোমার জন্য Practical Tasks**

নিজে coding করে নিচের কাজগুলো সম্পন্ন করো।

**Practical checklist**

0/6 completed

GET /users endpoint তৈরি করো।

name query parameter দিয়ে user search করো।

age query parameter দিয়ে minimum age filter করো।

limit এবং skip দিয়ে pagination তৈরি করো।

price range দিয়ে product filter করো।

Query() ব্যবহার করে validation যোগ করো।

## **10. Interview Questions**

1. What are query parameters in FastAPI?
2. What is the difference between path parameters and query parameters?
3. What is the purpose of `Query()`?
4. How do you define optional query parameters?
5. How does FastAPI validate query parameters?
6. How do query parameters help implement pagination?
7. What happens when an invalid integer is passed?

**একটি গুরুত্বপূর্ণ পার্থক্য মনে রাখবে:**

```
/products/10
```

এখানে `10` হলো Path Parameter।

```
/products?id=10
```

এখানে `id` হলো Query Parameter।

## **তোমার পরবর্তী Lesson**

পরবর্তী Lesson 8: **Path Parameters in FastAPI**

এখানে শিখব:

- Path Parameters কীভাবে কাজ করে।
- Dynamic URL তৈরি।
- Type validation।
- UUID এবং integer path parameters।
- Path Parameter বনাম Query Parameter।
- DRF-এর সঙ্গে internal working comparison।

তোমার FastAPI শেখার সময় প্রতিদিন ১ ঘণ্টা ধরে এই lesson-গুলো practical coding সহ চালিয়ে যেতে পারি।

---
# **FastAPI Lesson 8: Path Parameters in FastAPI**



Beginner → Professional

Practical lesson



আজ আমরা শিখব FastAPI-তে **Path Parameters** কীভাবে কাজ করে, কীভাবে dynamic URL তৈরি করতে হয় এবং কীভাবে production-level API-তে ব্যবহার করতে হয়।

তুমি যেহেতু Django REST Framework (DRF) জানো, তাই প্রতিটি গুরুত্বপূর্ণ বিষয় DRF-এর সঙ্গে তুলনা করব।

## **1. Path Parameter কী?**

Path Parameter হলো URL-এর একটি dynamic অংশ, যার মাধ্যমে নির্দিষ্ট resource বা data শনাক্ত করা হয়।

ধরো, তোমার একটি Product API আছে।

```
GET /products/10
```

এখানে:

- `/products/` হলো endpoint।
- `10` হলো Path Parameter।
- `10` দিয়ে Product ID বোঝানো হচ্ছে।

আরও কিছু উদাহরণ:

```
GET /users/5
GET /products/20
GET /orders/100
GET /categories/3
```

প্রতিটি URL-এ ID পরিবর্তন হচ্ছে। এজন্য এগুলোকে Dynamic URL বলা হয়।

## **2. প্রথম Path Parameter তৈরি**

`main.py`

```
from fastapi import FastAPIapp = FastAPI()@app.get("/products/{product_id}")def get_product(product_id: int):    return {        "product_id": product_id,        "message": "Product retrieved successfully"    }
```

Server চালাও:

```
uvicorn main:app --reload
```

Browser-এ যাও:

```
http://127.0.0.1:8000/products/10
```

Response:

```
{
    "product_id": 10,
    "message": "Product retrieved successfully"
}
```

**কোডটি কীভাবে কাজ করছে?**

```
@app.get("/products/{product_id}")
```

এখানে `{product_id}` একটি dynamic URL placeholder।

```
def get_product(product_id: int):
```

FastAPI URL থেকে value সংগ্রহ করে `product_id` argument-এ পাঠায়।

অর্থাৎ:

```
/products/10
      ↓
product_id = 10
      ↓
get_product(product_id=10)
```

## **3. Path Parameter-এর Data Type**

FastAPI Python type annotation ব্যবহার করে Path Parameter validate করে।

| Data type | Example             | ব্যবহার           |
| --------- | ------------------- | ----------------- |
| `int`     | `/users/10`         | Integer ID        |
| `str`     | `/users/atiar`      | Username          |
| `float`   | `/products/10.5`    | Decimal value     |
| `UUID`    | `/users/UUID_VALUE` | Unique identifier |

উদাহরণ:

```
@app.get("/users/{username}")def get_user(username: str):    return {        "username": username    }
```

Request:

```
GET /users/atiar
```

Response:

```
{
    "username": "atiar"
}
```

## **4. Path Parameter Validation**

Production API-তে শুধু data গ্রহণ করলেই হবে না, validation-ও করতে হবে।

FastAPI-তে `Path()` ব্যবহার করে validation করা যায়।

```
from fastapi import FastAPI, Pathapp = FastAPI()@app.get("/products/{product_id}")def get_product(    product_id: int = Path(        ge=1,        le=10000,        description="Product ID must be between 1 and 10000"    )):    return {        "product_id": product_id    }
```

এখানে:

| Validation    | অর্থ                        |
| ------------- | --------------------------- |
| `ge=1`        | Greater than or equal to 1  |
| `le=10000`    | Less than or equal to 10000 |
| `description` | API documentation-এ বিবরণ   |

যদি request করো:

```
GET /products/0
```

FastAPI HTTP 422 validation error দেবে।

এটি নিজে থেকে validation error তৈরি করছে, আলাদা করে `if product_id < 1` লেখার প্রয়োজন নেই।

## **5. UUID Path Parameter**

Professional applications-এ অনেক সময় Integer ID-এর পরিবর্তে UUID ব্যবহার করা হয়।

UUID দেখতে এমন:

```
550e8400-e29b-41d4-a716-446655440000
```

FastAPI-তে UUID validation করার জন্য Python-এর `uuid` module ব্যবহার করতে পারো।

```
from fastapi import FastAPIfrom uuid import UUIDapp = FastAPI()@app.get("/users/{user_id}")def get_user(user_id: UUID):    return {        "user_id": str(user_id),        "type": "UUID"    }
```

Request:

```
GET /users/550e8400-e29b-41d4-a716-446655440000
```

Invalid UUID পাঠালে FastAPI automatic validation error দেবে।

**কেন UUID ব্যবহার করব?**

- Unique identifier তৈরি করা যায়।
- ID অনুমান করা তুলনামূলক কঠিন।
- Distributed systems-এ সুবিধাজনক।
- Public API-তে database-এর sequential ID প্রকাশ না করার বিকল্প।

মনে রাখবে, UUID ব্যবহার করলেই API secure হয়ে যায় না। Authorization অবশ্যই প্রয়োজন।

## **6. Multiple Path Parameters**

একটি URL-এ একাধিক Path Parameter ব্যবহার করা যায়।

ধরো, একটি নির্দিষ্ট category-এর নির্দিষ্ট product বের করতে হবে।

```
@app.get("/categories/{category_id}/products/{product_id}")def get_product(    category_id: int,    product_id: int):    return {        "category_id": category_id,        "product_id": product_id    }
```

Request:

```
GET /categories/5/products/20
```

Response:

```
{
    "category_id": 5,
    "product_id": 20
}
```

এখানে URL hierarchy:

```
/categories/
      |
      5
      |
   /products/
      |
      20
```

এই ধরনের URL Nested Resource API-তে অনেক ব্যবহৃত হয়।

## **7. Path Parameter এবং Query Parameter-এর পার্থক্য**

এটি খুবই গুরুত্বপূর্ণ Interview Topic।

**Path Parameter**

# **/products/10**

নির্দিষ্ট একটি Product শনাক্ত করা।

**Query Parameter**

# **/products?category=electronics**

Product filter করা।

| বিষয়     | Path Parameter    | Query Parameter            |
| -------- | ----------------- | -------------------------- |
| অবস্থান  | URL path          | `?`-এর পরে                 |
| উদ্দেশ্য | Resource identify | Filter, search, pagination |
| Example  | `/users/10`       | `/users?active=true`       |
| FastAPI  | `{user_id}`       | `user_id: int = 10`        |
| DRF      | `kwargs`          | `request.query_params`     |

### **DRF Comparison**

DRF:

```
from rest_framework.views import APIView
from rest_framework.response import Response


class ProductDetailView(APIView):

    def get(self, request, product_id):
        return Response({
            "product_id": product_id
        })
```

URL:

```
path(
    "products/<int:product_id>/",
    ProductDetailView.as_view()
)
```

FastAPI:

```
@app.get("/products/{product_id}")
def get_product(product_id: int):
    return {"product_id": product_id}
```

দুই Framework-এই URL থেকে dynamic value গ্রহণ করা হয়। তবে FastAPI-তে type annotation এবং validation-এর integration অনেক সরাসরি।

## **8. Path Parameter-এর Internal Working**

এবার একজন experienced developer-এর মতো বোঝার চেষ্টা করো FastAPI-এর ভিতরে কী ঘটে।

ধরো, Client request পাঠাল:

```
GET /products/25
```

**1. Client**

GET /products/25

**2. ASGI Server (Uvicorn)**

HTTP request গ্রহণ করে

**3. FastAPI / Starlette Routing**

URL pattern match করে

**4. Parameter Extraction & Validation**

"25" → integer 25

**5. Endpoint Function**

get_product(product_id=25)

**6. JSON Response**

Client-এর কাছে response পাঠায়

আরও বিস্তারিতভাবে:

1. Uvicorn ASGI server হিসেবে HTTP request গ্রহণ করে।
2. Starlette routing উপযুক্ত route খুঁজে বের করে।
3. FastAPI endpoint-এর parameter declaration বিশ্লেষণ করে।
4. Path থেকে পাওয়া string value type অনুযায়ী validate ও convert করে।
5. Validation সফল হলে endpoint function execute হয়।
6. Return value JSON response-এ রূপান্তরিত হয়।

এই প্রক্রিয়ায় FastAPI Pydantic-এর validation system ব্যবহার করে।

## **9. Important: Static Route vs Dynamic Route**

এটি একটি গুরুত্বপূর্ণ routing বিষয়।

ধরো:

```
@app.get("/users/me")
def get_current_user():
    return {"user": "current user"}


@app.get("/users/{user_id}")
def get_user(user_id: int):
    return {"user_id": user_id}
```

এখানে `/users/me` route-টি আগে লিখেছি।

কেন?

কারণ Starlette routes declaration order অনুযায়ী match করতে পারে। Dynamic route আগে থাকলে `/users/me`-কেও `{user_id}` হিসেবে match করার চেষ্টা হতে পারে, ফলে integer validation error হতে পারে।

**Best practice:** Specific static route আগে, general dynamic route পরে লিখবে।

## **10. Real-world Product Detail API**

এবার Database ছাড়াই একটি ছোট Product Detail API তৈরি করব।

`main.py`

```
from fastapi import FastAPI, HTTPException, Path

app = FastAPI()

products = [
    {"id": 1, "name": "Laptop", "price": 800},
    {"id": 2, "name": "Phone", "price": 500},
    {"id": 3, "name": "Keyboard", "price": 50},
]


@app.get("/products")
def get_products():
    return products


@app.get("/products/{product_id}")
def get_product(
    product_id: int = Path(ge=1)
):

    for product in products:
        if product["id"] == product_id:
            return product

    raise HTTPException(
        status_code=404,
        detail="Product not found"
    )
```

Test করো:

```
GET /products/1
```

Response:

```
{
    "id": 1,
    "name": "Laptop",
    "price": 800
}
```

এবার:

```
GET /products/100
```

Response:

```
{
    "detail": "Product not found"
}
```

এখানে আমরা দুটি আলাদা validation করেছি:

- `Path(ge=1)` → ID অবশ্যই 1 বা তার বেশি হতে হবে।
- `HTTPException(404)` → ID valid হলেও database বা data collection-এ product না থাকলে 404 দিতে হবে।

এই দুটির পার্থক্য Production API-তে খুব গুরুত্বপূর্ণ।

## **11. Swagger UI দিয়ে পরীক্ষা**

Browser-এ যাও:

```
http://127.0.0.1:8000/docs
```

[FastAPI-7：详解Path | 刘宇亭的技术博客](https://images.openai.com/static-rsc-4/y_-IqMl600frWAlvFJLHGNwUS7Kq4LPdy9dRdIIWyhpnjILKRpBQopLaCrqy6QZsD7EjWKjgwwtjj9uKPulNr9uCS2nyTWOuTt__aRoHmYmJbAKLU44r3_IXXEyhOAnQ2jIatSsuUQeW1jrq9_f0Jc8gAqlpIAfJyWE1GWPd46A?purpose=inline)

[liu-yuting.github.io](https://liu-yuting.github.io/2023/11/11/python/fastapi/fastapi-7-xiang-jie-path/?utm_source=chatgpt.com)

এখানে তুমি:

- Path Parameter দেখতে পারবে।
- Integer value দিতে পারবে।
- Try it out দিয়ে request পাঠাতে পারবে।
- Response এবং validation error দেখতে পারবে।

## **12. Practical Homework**

এবার তোমার নিজের হাতে coding করতে হবে।

**Homework progress**

0/6

**Task 1:** GET /users/{user_id} endpoint তৈরি করো।

একটি নির্দিষ্ট user return করবে।

**Task 2:** GET /orders/{order_id} endpoint তৈরি করো।

Order ID integer হিসেবে গ্রহণ করবে।

**Task 3:** GET /categories/{category_id}/products/{product_id} তৈরি করো।

দুটি Path Parameter গ্রহণ করবে।

**Task 4:** Path() দিয়ে ID validation যোগ করো।

ID অবশ্যই 1 বা তার বেশি হতে হবে।

**Task 5:** Product না পাওয়া গেলে HTTP 404 দাও।

HTTPException ব্যবহার করবে।

**Task 6:** UUID দিয়ে User Detail API তৈরি করো।

UUID type annotation ব্যবহার করবে।

## **13. Interview Questions**

নিজে উত্তর দেওয়ার চেষ্টা করবে।

1. What are Path Parameters in FastAPI?
2. What is the difference between Path Parameters and Query Parameters?
3. How does FastAPI extract path parameters?
4. What is the purpose of `Path()`?
5. How do you validate UUID path parameters?
6. What happens when an invalid integer is passed?
7. Why should static routes be declared before dynamic routes?
8. What is the difference between HTTP 404 and HTTP 422?

## **14. আজকের Lesson-এর Summary**

| Topic               | কী শিখলে          |
| ------------------- | ----------------- |
| Path Parameter      | Dynamic URL       |
| Type Annotation     | int, str, UUID    |
| Path()              | Validation        |
| Multiple Parameters | Nested resources  |
| HTTPException       | Error handling    |
| Routing             | Static vs Dynamic |
| Internal Working    | Request lifecycle |

## **Next Lesson: Request Body & Pydantic Models**

পরবর্তী Lesson-এ শিখব:

1. Request Body কী?
2. Pydantic BaseModel কী?
3. JSON request গ্রহণ করা।
4. Required ও Optional fields।
5. Field validation।
6. Nested Pydantic Models।
7. DRF Serializer বনাম Pydantic Model।
8. Real-world User Registration API।

এটি FastAPI-এর সবচেয়ে গুরুত্বপূর্ণ বিষয়গুলোর একটি।

**Learning target**

প্রতিদিন ১ ঘণ্টা করে Theory + Coding + Homework চালিয়ে যাও।

📚আগামীকাল FastAPI Request Body lesson অনুশীলনTap to set up

আগামীকাল Request Body ও Pydantic Models নিয়ে নতুন practical lesson শুরু করতে পারি।

----
