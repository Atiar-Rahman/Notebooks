# FastAPI Course — Lesson 06

# Pydantic Fundamentals & BaseModel

Day 06 / 30

Beginner → Professional

সময়: ১ ঘণ্টা

আজ থেকে আমরা FastAPI-এর সবচেয়ে গুরুত্বপূর্ণ অংশগুলোর একটি শিখব: Pydantic এবং Data Validation।

তুমি Django REST Framework জানো, তাই Pydantic শেখার সময় DRF Serializer-এর সঙ্গে তুলনা করব।

আজকের মূল লক্ষ্য হলো, frontend থেকে পাঠানো data কীভাবে validate করবে, ভুল data কীভাবে reject করবে এবং Python object-কে কীভাবে JSON response-এ রূপান্তর করবে—সেটা বোঝা।

## 1. Pydantic কী?

Pydantic হলো Python-এর একটি data validation এবং data parsing library।

সহজভাবে:

ধরো, তোমার E-commerce API-তে একটি Product তৈরি করতে হবে।

তুমি চাইছ:

- `name` অবশ্যই string হবে।
- `price` অবশ্যই number হবে।
- `stock` অবশ্যই integer হবে।
- `is_active` অবশ্যই boolean হবে।

Pydantic ব্যবহার করে এই নিয়মগুলো define করতে পারবে।

উদাহরণ:

```
from pydantic import BaseModelclass Product(BaseModel):    name: str    price: float    stock: int    is_active: bool
```

এখানে `Product` হলো একটি Pydantic Model।

এখন data validate করতে পারবে:

```
product = Product(    name="Laptop",    price=75000,    stock=10,    is_active=True,)print(product)
```

Output:

```
name='Laptop' price=75000.0 stock=10 is_active=True
```

এখানে Pydantic `price=75000`-কে `75000.0` হিসেবে convert করেছে।

এটিকে data parsing বা type conversion বলা হয়।

## 2. Pydantic কেন প্রয়োজন?

ধরো, frontend থেকে এই JSON পাঠানো হলো:

```
{
  "name": "Laptop",
  "price": "75000",
  "stock": 10,
  "is_active": true
}
```

এখানে `price` string হিসেবে পাঠানো হয়েছে।

কিন্তু তোমার API-তে price float হওয়া দরকার।

Pydantic validation rules অনুযায়ী compatible input convert করতে পারে। তবে সব ধরনের ভুল data স্বয়ংক্রিয়ভাবে গ্রহণ করবে না।

আরেকটি invalid example:

```
{
  "name": "Laptop",
  "price": "expensive",
  "stock": 10,
  "is_active": true
}
```

`"expensive"`-কে float-এ convert করা যায় না। তাই validation error হবে।

### Pydantic-এর প্রধান কাজ

1. Data validation
2. Type conversion
3. Required field checking
4. Optional field handling
5. Nested data validation
6. Serialization
7. JSON Schema generation

## 3. Pydantic v2 Install ও Version Check

আমাদের course-এ Pydantic v2 ব্যবহার করব।

তুমি আগের Lesson 02-এ `fastapi[standard]` install করেছ। এর সঙ্গে Pydantic ইনস্টল হয়ে থাকার কথা।

Ubuntu terminal:

```
cd ~/fastapi-course

source .venv/bin/activate
```

Version check:

```
python -c "import pydantic; print(pydantic.__version__)"
```

Pydantic আলাদাভাবে install করতে হলে:

```
python -m pip install "pydantic>=2,<3"
```

FastAPI version:

```
python -c "import fastapi; print(fastapi.__version__)"
```

Pydantic documentation:

[Pydantic Official Documentation](https://docs.pydantic.dev/latest/?utm_source=chatgpt.com)

## 4. BaseModel কী?

Pydantic-এর সবচেয়ে গুরুত্বপূর্ণ class হলো `BaseModel`।

তুমি যখন নিজের data model তৈরি করবে, তখন সাধারণত `BaseModel` inherit করবে।

উদাহরণ:

```
from pydantic import BaseModelclass User(BaseModel):    name: str    email: str    age: int
```

এখানে:

- `User` হলো তোমার model।
- `BaseModel` হলো Pydantic-এর base class।
- `name`, `email`, `age` হলো fields।
- `str`, `int` হলো type annotations।

এখন instance তৈরি করো:

```
user = User(    name="Atiar",    email="atiar@example.com",    age=25,)print(user)
```

Output:

```
name='Atiar' email='atiar@example.com' age=25
```

### BaseModel-এর ভিতরে কী হচ্ছে?

যখন তুমি:

```
user = User(    name="Atiar",    email="atiar@example.com",    age=25,)
```

লিখছ, Pydantic:

1. Input data গ্রহণ করে।
2. Model-এর field definitions দেখে।
3. প্রতিটি field-এর type validate করে।
4. প্রয়োজন হলে compatible type conversion করে।
5. Invalid data থাকলে validation error তৈরি করে।
6. সব ঠিক থাকলে model instance তৈরি করে।

Pydantic Validation Flow

Input Data

Dictionary / JSON-like data

Pydantic BaseModel

Field definitions ও validation rules

Valid

Model instance

Invalid

Validation error

## 5. Python Data Types এবং Pydantic Fields

Pydantic model-এ বিভিন্ন Python data type ব্যবহার করা যায়।

| Type    | কাজ             | Example            |
| ------- | --------------- | ------------------ |
| `str`   | Text            | `"Laptop"`         |
| `int`   | Integer         | `100`              |
| `float` | Decimal number  | `99.99`            |
| `bool`  | True/False      | `True`             |
| `list`  | Multiple values | `[1, 2, 3]`        |
| `dict`  | Key-value data  | `{"color": "red"}` |
| `None`  | No value        | `None`             |

উদাহরণ:

```
from pydantic import BaseModelclass Product(BaseModel):    name: str    price: float    stock: int    is_active: bool    tags: list[str]    metadata: dict[str, str]
```

Model instance:

```
product = Product(    name="Laptop",    price=75000,    stock=10,    is_active=True,    tags=["computer", "electronics"],    metadata={        "brand": "Dell",        "color": "Black",    },)print(product)
```

এখানে:

- `tags: list[str]` → string-এর list।
- `metadata: dict[str, str]` → string key এবং string value-এর dictionary।

## 6. Required এবং Optional Fields

এটি খুবই গুরুত্বপূর্ণ।

### 6.1 Required Field

```
class User(BaseModel):    name: str    email: str
```

এখানে `name` এবং `email` দুটিই required।

এভাবে:

```
user = User(name="Atiar")
```

লিখলে validation error হবে, কারণ `email` দেওয়া হয়নি।

### 6.2 Optional Field

Pydantic v2-এ একটি বিষয় বিশেষভাবে মনে রাখবে।

```
class User(BaseModel):    name: str    email: str    phone: str | None = None
```

এখানে:

- `name` required।
- `email` required।
- `phone` optional।

এখন:

```
user = User(    name="Atiar",    email="atiar@example.com",)
```

এটি valid।

`phone` না দিলে value হবে `None`।

খুব গুরুত্বপূর্ণ পার্থক্য:

```
phone: str | None
```

এটি `None` গ্রহণ করতে পারে, কিন্তু field-টি required।

অন্যদিকে:

```
phone: str | None = None
```

এটি `None` গ্রহণ করতে পারে এবং field-টি optional।

### 6.3 Default Value

```
class Product(BaseModel):    name: str    price: float    stock: int = 0    is_active: bool = True
```

এখন:

```
product = Product(    name="Keyboard",    price=1500,)
```

Output:

```
name='Keyboard' price=1500.0 stock=0 is_active=True
```

এখানে `stock` এবং `is_active`-এর default value ব্যবহার হয়েছে।

## 7. Field() — Professional Field Validation

এখন আমরা Pydantic-এর `Field()` শিখব।

`Field()` ব্যবহার করে নির্দিষ্ট field-এর validation rules, default value, description এবং constraints নির্ধারণ করা যায়।

Import:

```
from pydantic import BaseModel, Field
```

উদাহরণ:

```
class Product(BaseModel):    name: str = Field(        min_length=2,        max_length=100,        description="Product name",    )    price: float = Field(        gt=0,        description="Product price must be positive",    )    stock: int = Field(        ge=0,        description="Available stock",    )
```

এখানে:

| Validation       | অর্থ                       |
| ---------------- | -------------------------- |
| `min_length=2`   | কমপক্ষে ২ character        |
| `max_length=100` | সর্বোচ্চ ১০০ character     |
| `gt=0`           | Greater Than 0             |
| `ge=0`           | Greater than or Equal to 0 |
| `lt=100`         | Less Than 100              |
| `le=100`         | Less than or Equal to 100  |
| `default=10`     | Default value 10           |

### একটি Complete Example

```
from pydantic import BaseModel, Fieldclass Product(BaseModel):    name: str = Field(        min_length=2,        max_length=100,    )    price: float = Field(        gt=0,    )    stock: int = Field(        ge=0,        default=0,    )product = Product(    name="Laptop",    price=75000,    stock=10,)print(product)
```

Valid data:

```
Product(    name="Laptop",    price=75000,    stock=10,)
```

Invalid data:

```
Product(    name="A",    price=-100,    stock=-5,)
```

এখানে একাধিক validation error পাওয়া যাবে।

কখন `Field()` ব্যবহার করবে?

- Product name-এর length নির্ধারণ করতে।
- Price negative হওয়া বন্ধ করতে।
- Stock negative হওয়া বন্ধ করতে।
- API documentation-এ field-এর description দিতে।
- Default value নির্ধারণ করতে।

## 8. Pydantic Model থেকে Data বের করা

Pydantic model তৈরি করার পরে বিভিন্নভাবে data access এবং convert করতে পারবে।

ধরো:

```
from pydantic import BaseModelclass User(BaseModel):    name: str    email: str    age: intuser = User(    name="Atiar",    email="atiar@example.com",    age=25,)
```

### 8.1 Attribute Access

```
print(user.name)print(user.email)print(user.age)
```

Output:

```
Atiar
atiar@example.com
25
```

### 8.2 model_dump()

Pydantic model-কে Python dictionary-তে convert করতে:

```
user_data = user.model_dump()print(user_data)
```

Output:

```
{    'name': 'Atiar',    'email': 'atiar@example.com',    'age': 25}
```

### 8.3 model_dump_json()

Pydantic model-কে JSON string-এ convert করতে:

```
json_data = user.model_dump_json()print(json_data)
```

Output:

```
{"name":"Atiar","email":"atiar@example.com","age":25}
```

### 8.4 model_validate()

Python dictionary থেকে Pydantic model তৈরি করতে:

```
user_data = {    "name": "Atiar",    "email": "atiar@example.com",    "age": 25,}user = User.model_validate(user_data)print(user.name)
```

এটি Pydantic v2-এর গুরুত্বপূর্ণ method।

### 8.5 model_validate_json()

JSON string থেকে model তৈরি করতে:

```
json_data = """{    "name": "Atiar",    "email": "atiar@example.com",    "age": 25}"""user = User.model_validate_json(json_data)print(user)
```

### 8.6 model_copy()

একটি model-এর copy তৈরি করতে:

```
updated_user = user.model_copy(    update={"age": 26})print(updated_user)
```

এটি original model পরিবর্তন না করে নতুন model তৈরি করে।

নোট: model_copy(update=...) update values-কে পুনরায় validate করে না। Untrusted input সরাসরি এখানে পাঠাবে না।

## 9. Pydantic Model-এর Nested Structure

বাস্তব API-তে অনেক সময় একটি model-এর ভিতরে অন্য model থাকে।

ধরো, একটি Product-এর category information আছে।

Product:

- id
- name
- price
- category

Category:

- id
- name

এখন model তৈরি করি:

```
from pydantic import BaseModelclass Category(BaseModel):    id: int    name: strclass Product(BaseModel):    id: int    name: str    price: float    category: Category
```

এখন data:

```
product = Product(    id=1,    name="Laptop",    price=75000,    category={        "id": 10,        "name": "Electronics",    },)print(product)
```

Pydantic dictionary-কে nested `Category` model-এ validate করবে।

Nested output:

```
{    "id": 1,    "name": "Laptop",    "price": 75000.0,    "category": {        "id": 10,        "name": "Electronics"    }}
```

এখানে `category` শুধু সাধারণ string নয়। এটি আরেকটি Pydantic model।

এই concept আমরা Day 08-এ আরও বিস্তারিত শিখব।

## 10. Pydantic Model-এর List

একটি API থেকে অনেক Product return করতে চাইলে list of models ব্যবহার করতে পারবে।

```
from pydantic import BaseModelclass Product(BaseModel):    id: int    name: str    price: floatproducts = [    Product(        id=1,        name="Laptop",        price=75000,    ),    Product(        id=2,        name="Keyboard",        price=1500,    ),]print([product.model_dump() for product in products])
```

এখানে list-এর প্রতিটি item একটি Product model।

আরও একটি বিষয়:

```
class ProductList(BaseModel):    products: list[Product]
```

এভাবে একটি model-এর ভিতরে Product-এর list রাখা যায়।

## 11. Pydantic Model বনাম Django REST Framework Serializer

তুমি যেহেতু DRF জানো, এই mapping খুব গুরুত্বপূর্ণ।

### DRF Serializer

```
from rest_framework import serializersclass ProductSerializer(serializers.Serializer):    name = serializers.CharField(max_length=100)    price = serializers.FloatField(min_value=0)    stock = serializers.IntegerField(min_value=0)
```

### Pydantic Model

```
from pydantic import BaseModel, Fieldclass ProductSchema(BaseModel):    name: str = Field(max_length=100)    price: float = Field(ge=0)    stock: int = Field(ge=0)
```

| বিষয়              | DRF Serializer           | Pydantic                  |
| ----------------- | ------------------------ | ------------------------- |
| Base class        | `serializers.Serializer` | `BaseModel`               |
| Field definition  | Serializer fields        | Python type annotations   |
| Validation        | `.is_valid()`            | Model creation/validation |
| Errors            | `.errors`                | `ValidationError`         |
| Python dictionary | `.validated_data`        | `.model_dump()`           |
| JSON schema       | Schema tooling           | Built-in JSON Schema      |
| Framework         | Django REST Framework    | Framework-independent     |

### DRF-এ কীভাবে কাজ করে?

```
serializer = ProductSerializer(data={    "name": "Laptop",    "price": 75000,    "stock": 10,})if serializer.is_valid():    print(serializer.validated_data)else:    print(serializer.errors)
```

### Pydantic-এ কীভাবে কাজ করে?

```
product = ProductSchema(    name="Laptop",    price=75000,    stock=10,)print(product.model_dump())
```

মূল পার্থক্য: DRF Serializer Django ecosystem-এর অংশ। Pydantic স্বাধীন data validation library; FastAPI এটিকে request ও response validation-এ ব্যাপকভাবে ব্যবহার করে।

## 12. FastAPI-এর সঙ্গে Pydantic ব্যবহার

এখন সবচেয়ে গুরুত্বপূর্ণ অংশ।

এতক্ষণ আমরা আলাদাভাবে Pydantic model তৈরি করেছি। এবার FastAPI endpoint-এর সঙ্গে যুক্ত করব।

### Step 1: Project Structure

```
fastapi-course/
│
├── .venv/
│
└── app/
    ├── __init__.py
    ├── main.py
    │
    ├── schemas/
    │   └── __init__.py
    │
    └── routers/
        ├── __init__.py
        └── products.py
```

### Step 2: Product Schema তৈরি

`app/schemas/product.py` ফাইল তৈরি করো:

```
from pydantic import BaseModel, Fieldclass ProductCreate(BaseModel):    name: str = Field(        min_length=2,        max_length=100,    )    price: float = Field(        gt=0,    )    stock: int = Field(        ge=0,        default=0,    )class ProductResponse(BaseModel):    id: int    name: str    price: float    stock: int
```

এখানে দুটি model তৈরি করেছি।

ProductCreate

Frontend থেকে product create করার জন্য input schema।

ProductResponse

Client-কে product information পাঠানোর জন্য output schema।

এখনও response model-এর বিস্তারিত Day 08-এ শিখব।

### Step 3: Product Router

`app/routers/products.py`:

```
from fastapi import APIRouter, HTTPException, statusfrom app.schemas.product import (    ProductCreate,    ProductResponse,)router = APIRouter(    prefix="/products",    tags=["Products"],)products = [    {        "id": 1,        "name": "Laptop",        "price": 75000,        "stock": 10,    }]@router.get("/")def get_products():    return products@router.post(    "/",    response_model=ProductResponse,    status_code=status.HTTP_201_CREATED,)def create_product(product: ProductCreate):    new_id = max(
```

### Step 4: Main Application

`app/main.py`:

```
from fastapi import FastAPIfrom app.routers import productsapp = FastAPI(    title="FastAPI Product API",    version="1.0.0",)app.include_router(    products.router,    prefix="/api/v1",)@app.get("/")def home():    return {        "message": "Welcome to FastAPI",    }
```

### Step 5: Server চালু করো

```
source .venv/bin/activate

uvicorn app.main:app --reload
```

Swagger:

```
http://127.0.0.1:8000/docs
```

POST `/api/v1/products/` পরীক্ষা করো।

Request Body:

```
{
  "name": "Mouse",
  "price": 800,
  "stock": 15
}
```

Expected response:

```
{
  "id": 2,
  "name": "Mouse",
  "price": 800,
  "stock": 15
}
```

এই উদাহরণে Product data এখনও in-memory list-এ রাখা হচ্ছে। Database integration Day 11 থেকে শুরু হবে।

## 13. FastAPI-তে Validation Error পরীক্ষা

এখন আমরা ইচ্ছাকৃতভাবে ভুল data পাঠিয়ে দেখব Pydantic কীভাবে কাজ করে।

Swagger-এর POST `/api/v1/products/` endpoint ব্যবহার করো।

### Test 1 — Valid Data

```
{
  "name": "Laptop",
  "price": 75000,
  "stock": 10
}
```

Expected: 201 Created

### Test 2 — Name খুব ছোট

```
{
  "name": "A",
  "price": 75000,
  "stock": 10
}
```

`name`-এর minimum length 2, তাই validation error হবে।

### Test 3 — Negative Price

```
{
  "name": "Laptop",
  "price": -100,
  "stock": 10
}
```

`price`-এর নিয়ম `gt=0`। Negative price গ্রহণ করা হবে না।

### Test 4 — Negative Stock

```
{
  "name": "Laptop",
  "price": 75000,
  "stock": -5
}
```

`stock`-এর নিয়ম `ge=0`। তাই validation error হবে।

### Test 5 — Wrong Data Type

```
{
  "name": "Laptop",
  "price": "expensive",
  "stock": 10
}
```

`"expensive"`-কে float-এ convert করা সম্ভব নয়। তাই validation error হবে।

### FastAPI কী response দেবে?

সাধারণত status code:

```
422 Unprocessable Content
```

Response-এর structure এমন হতে পারে:

```
{
  "detail": [
    {
      "type": "greater_than",
      "loc": ["body", "price"],
      "msg": "Input should be greater than 0",
      "input": -100
    }
  ]
}
```

এখানে:

| Field   | অর্থ                      |
| ------- | ------------------------- |
| `type`  | কী ধরনের validation error |
| `loc`   | কোন জায়গায় error          |
| `msg`   | Error message             |
| `input` | যে value পাঠানো হয়েছিল    |

একটি request-এ একাধিক field ভুল থাকলে একাধিক validation error পাওয়া যেতে পারে।

## 14. Extra Fields — অপ্রত্যাশিত Data কীভাবে Handle করবে?

ধরো, তোমার Product Schema:

```
class ProductCreate(BaseModel):    name: str    price: float    stock: int
```

কিন্তু frontend পাঠাল:

```
{
  "name": "Laptop",
  "price": 75000,
  "stock": 10,
  "admin": true
}
```

এখানে `admin` field schema-তে নেই।

Pydantic v2-এর default behavior হলো অতিরিক্ত field ignore করা।

কিন্তু অনেক production API-তে unexpected field reject করতে চাও। তখন `ConfigDict` ব্যবহার করতে পারো।

```
from pydantic import BaseModel, ConfigDictclass ProductCreate(BaseModel):    model_config = ConfigDict(        extra="forbid",    )    name: str    price: float    stock: int
```

এখন অতিরিক্ত `admin` field পাঠালে validation error হবে।

`extra`-এর তিনটি গুরুত্বপূর্ণ option:

| Option     | কাজ                           |
| ---------- | ----------------------------- |
| `"ignore"` | Extra field বাদ দেয় (default) |
| `"forbid"` | Extra field reject করে        |
| `"allow"`  | Extra field রাখে              |

Best practice: API input schema-তে কোন policy ব্যবহার করবে তা সচেতনভাবে নির্ধারণ করবে। `"forbid"` অনেক ক্ষেত্রে typo বা unexpected input ধরতে সাহায্য করে।

## 15. Strict Mode — Automatic Type Conversion নিয়ন্ত্রণ

আগে দেখেছি Pydantic কিছু compatible value convert করতে পারে।

উদাহরণ:

```
from pydantic import BaseModelclass Product(BaseModel):    price: floatproduct = Product(price="75000")print(product.price)print(type(product.price))
```

সাধারণ Pydantic validation mode-এ এটি float হিসেবে গ্রহণ হতে পারে।

কিন্তু কখনো তুমি চাইতে পারো, input-এর type অবশ্যই নির্দিষ্ট হতে হবে। তখন strict mode ব্যবহার করা যায়।

```
from pydantic import BaseModel, ConfigDictclass Product(BaseModel):    model_config = ConfigDict(        strict=True,    )    name: str    price: float    stock: int
```

এখন `price`-এর জায়গায় string `"75000"` দিলে validation error হতে পারে, কারণ strict mode-এ string-কে float-এ convert করার অনুমতি দেওয়া হচ্ছে না।

মনে রাখবে: Strict mode সব field-এর ক্ষেত্রে একই ধরনের conversion behavior দেয় না; input type ও validation context অনুযায়ী নিয়ম প্রযোজ্য হয়।

## 16. Pydantic JSON Schema কী?

Pydantic model থেকে JSON Schema তৈরি করা যায়।

উদাহরণ:

```
from pydantic import BaseModel, Fieldclass Product(BaseModel):    name: str = Field(        min_length=2,        max_length=100,    )    price: float = Field(        gt=0,    )    stock: int = Field(        ge=0,    )schema = Product.model_json_schema()print(schema)
```

এটি model-এর structure ও validation rules সম্পর্কে JSON Schema তৈরি করবে।

এর সুবিধা:

- API documentation তৈরি।
- Frontend developer-কে data structure বোঝানো।
- Schema-based tooling ব্যবহার।
- OpenAPI documentation-এ model information প্রকাশ।

FastAPI এই Pydantic schema ব্যবহার করে Swagger UI ও OpenAPI documentation তৈরি করে।

## 17. Pydantic v1 বনাম v2 — গুরুত্বপূর্ণ পরিবর্তন

অনেক পুরোনো tutorial-এ Pydantic v1-এর code দেখতে পারো। তাই পার্থক্যগুলো চিনে রাখবে।

| Pydantic v1    | Pydantic v2                      |
| -------------- | -------------------------------- |
| `.dict()`      | `.model_dump()`                  |
| `.json()`      | `.model_dump_json()`             |
| `.parse_obj()` | `.model_validate()`              |
| `.parse_raw()` | `.model_validate_json()`         |
| `.schema()`    | `.model_json_schema()`           |
| `class Config` | `model_config = ConfigDict(...)` |
| `@validator`   | `@field_validator`               |

উদাহরণ:

পুরোনো:

```
user.dict()
```

নতুন:

```
user.model_dump()
```

আমাদের এই course-এ Pydantic v2-এর syntax ব্যবহার করবে।

## 18. Email Validation — Extra Practical Knowledge

তুমি User Registration API তৈরি করার সময় email validate করতে চাইবে।

Pydantic-এর `EmailStr` ব্যবহার করা যায়।

প্রথমে install:

```
python -m pip install email-validator
```

Code:

```
from pydantic import BaseModel, EmailStrclass UserCreate(BaseModel):    name: str    email: EmailStr
```

Valid:

```
user = UserCreate(    name="Atiar",    email="atiar@example.com",)print(user)
```

Invalid:

```
user = UserCreate(    name="Atiar",    email="invalid-email",)
```

Invalid email হলে validation error হবে।

একটি গুরুত্বপূর্ণ সতর্কতা: Email format valid হওয়া মানেই email address-এর মালিকানা প্রমাণিত নয়। মালিকানা যাচাই করতে email verification process প্রয়োজন। সেটি Authentication module-এ আলোচনা করব।

## 19. আজকের Lesson-এর গুরুত্বপূর্ণ Architecture

এখন তুমি বুঝতে পারছ, FastAPI project-এ আলাদা আলাদা দায়িত্ব রাখা যায়:

```
app/
│
├── main.py
│
├── routers/
│   └── products.py
│
├── schemas/
│   └── product.py
│
├── models/
│   └── product.py
│
└── services/
    └── product_service.py
```

এখানে:

| Layer   | দায়িত্ব                          |
| ------- | -------------------------------- |
| Router  | HTTP request ও response handling |
| Schema  | Input/output data validation     |
| Model   | Database structure               |
| Service | Business logic                   |
| Main    | Application configuration        |

খুব গুরুত্বপূর্ণ পার্থক্য:

`ProductSchema` এবং `Product database model` একই জিনিস নয়।

- Pydantic Schema → API-তে data কেমন হবে।
- SQLAlchemy Model → Database-এ data কেমনভাবে সংরক্ষিত হবে।

পরবর্তী database lessons-এ এই পার্থক্য বাস্তবে ব্যবহার করব।

## 20. Common Mistakes

| ভুল                                      | সমস্যা                         | সমাধান                        |
| ---------------------------------------- | ------------------------------ | ----------------------------- |
| Pydantic v1 syntax ব্যবহার               | v2-তে পুরোনো method            | `model_dump()` ব্যবহার        |
| সব field optional করা                    | Required validation দুর্বল     | প্রয়োজন অনুযায়ী required রাখো |
| `str \\| None`-কে optional মনে করা       | Default না থাকলে required থাকে | `= None` যোগ করো              |
| Negative price allow করা                 | Invalid business data          | `Field(gt=0)`                 |
| Schema ও database model এক করা           | Architecture জটিল হয়           | আলাদা রাখো                    |
| Email validation-কে verification মনে করা | Email ownership প্রমাণ হয় না   | Email verification ব্যবহার    |
| সব extra field গ্রহণ করা                 | Unexpected input সমস্যা        | `extra="forbid"` বিবেচনা করো  |

## 21. Interview Questions

এই প্রশ্নগুলোর উত্তর নিজের ভাষায় দেওয়ার চেষ্টা করবে।

1. What is Pydantic?
2. What is the purpose of `BaseModel`?
3. How does Pydantic validate data?
4. What is the difference between required and optional fields?
5. What is the difference between `str | None` and `str | None = None`?
6. What is the purpose of `Field()`?
7. What is the difference between `gt` and `ge`?
8. What is `model_dump()`?
9. What is the difference between `model_validate()` and `model_validate_json()`?
10. What is a nested Pydantic model?
11. What is `ConfigDict(extra="forbid")`?
12. What is the difference between Pydantic Schema and SQLAlchemy Model?
13. What is the difference between Pydantic v1 and v2?
14. How does FastAPI use Pydantic?

## 22. Practical Assignment — Day 06

Required Homework

এবার নিজের হাতে একটি User এবং Product Schema তৈরি করবে।

### Task 1 — UserCreate Schema

File: `app/schemas/user.py`

Requirements:

| Field     | Type        | Validation         |
| --------- | ----------- | ------------------ |
| name      | str         | 2–100 characters   |
| email     | EmailStr    | Valid email format |
| age       | int         | 18–100             |
| phone     | str or None | Optional           |
| is_active | bool        | Default True       |

### Task 2 — ProductCreate Schema

File: `app/schemas/product.py`

Requirements:

| Field       | Type        | Validation                 |
| ----------- | ----------- | -------------------------- |
| name        | str         | 2–100 characters           |
| price       | float       | Greater than 0             |
| stock       | int         | Greater than or equal to 0 |
| description | str or None | Optional                   |
| is_active   | bool        | Default True               |
| tags        | list[str]   | Default empty list         |

### Task 3 — ProductResponse Schema

Product response-এ থাকবে:

```
id: intname: strprice: floatstock: intis_active: bool
```

### Task 4 — Validation Test

নিচের সবগুলো পরীক্ষা করবে:

- Valid product।
- Negative price।
- Negative stock।
- Name এক character।
- Missing required field।
- Extra field।
- Invalid email।
- Optional field বাদ দিয়ে request।

### Task 5 — Pydantic Methods

এই method-গুলো ব্যবহার করে দেখাবে:

```
model_dump()model_dump_json()model_validate()model_validate_json()model_json_schema()
```

### Expected Folder Structure

```
fastapi-course/
│
├── app/
│   ├── __init__.py
│   ├── main.py
│   │
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── user.py
│   │   └── product.py
│   │
│   └── routers/
│       ├── __init__.py
│       └── products.py
│
└── requirements.txt
```

## 23. Quick Quiz

Day 06 Knowledge Check

0/7 answered

1\. Pydantic-এর প্রধান কাজ কী?

Database management

Data validation ও parsing

Server deployment

Routing

2\. Pydantic model তৈরি করতে কোন class inherit করতে হয়?

FastAPI

APIView

BaseModel

ModelViewSet

3\. Pydantic v2-এ dictionary তৈরি করতে কোন method ব্যবহার হয়?

dict()

model_dump()

parse_obj()

serialize()

4\. কোন declaration-টি optional field তৈরি করে?

phone: str

phone: str | None

phone: str | None = None

phone: None

5\. Field(gt=0) এর অর্থ কী?

শূন্যের সমান

শূন্যের চেয়ে বড়

শূন্যের চেয়ে ছোট

শূন্য অথবা বড়

6\. Pydantic v2-এ extra='forbid' কী করে?

Extra field ignore

Extra field allow

Extra field reject

সব field optional

7\. Pydantic model-এর JSON Schema তৈরির method কোনটি?

model_json_schema()

model_dump()

model_copy()

model_validate()

Submit answers

## 24. Lesson Progress

Day 06 Progress

# 0%

Pydantic কী বুঝেছি

BaseModel ব্যবহার করতে পারি

Python data types বুঝেছি

Required ও Optional fields বুঝেছি

Field() validation বুঝেছি

model_dump() ব্যবহার করেছি

model_validate() ব্যবহার করেছি

Nested model বুঝেছি

DRF Serializer-এর সঙ্গে তুলনা বুঝেছি

FastAPI-এর সঙ্গে Pydantic যুক্ত করেছি

Validation errors পরীক্ষা করেছি

Assignment সম্পন্ন করেছি

## 25. Next Lesson — Day 07

# Request Body & Nested Pydantic Models

পরবর্তী Lesson-এ আমরা শিখব:

1. Request Body কীভাবে কাজ করে।
2. POST request-এ JSON data গ্রহণ।
3. Pydantic model দিয়ে request body validation।
4. Multiple body parameters।
5. `Body()` ব্যবহার।
6. Nested request body।
7. List of objects গ্রহণ।
8. Product create API তৈরি।
9. Frontend React/Next.js থেকে FastAPI-তে JSON পাঠানো।
10. DRF `request.data` বনাম FastAPI request body।

আজকের সবচেয়ে গুরুত্বপূর্ণ বিষয়: `BaseModel`, `Field()`, Required/Optional fields এবং `model_dump()` ভালোভাবে অনুশীলন করবে। এগুলো পরবর্তী প্রায় সব FastAPI lesson-এ ব্যবহার হবে।

তোমার `user.py`, `product.py` এবং validation test-এর code পাঠালে আমি professional code review করে দেব।

----
