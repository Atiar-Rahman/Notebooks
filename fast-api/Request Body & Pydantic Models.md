# **FastAPI Lesson 9: Request Body & Pydantic Models**



Beginner → Advanced

Practical + DRF comparison



আজকের Lesson FastAPI শেখার জন্য অত্যন্ত গুরুত্বপূর্ণ। কারণ বাস্তব API-তে Client থেকে শুধু URL Parameter নয়, JSON data-ও গ্রহণ করতে হয়।

যেমন:

- User Registration
- User Login
- Product Creation
- Product Update
- Order Creation
- Payment Processing

এসব কাজের জন্য আমরা **Request Body এবং Pydantic Models** ব্যবহার করি।

তুমি যেহেতু Django REST Framework জানো, তাই DRF Serializer-এর সঙ্গে তুলনা করে বুঝব।

# **Part 1: Request Body কী?**

ধরো, তুমি একটি নতুন User তৈরি করতে চাও।

তোমার API:

```
POST /users
```

Client Server-এ নিচের JSON data পাঠাবে:

```
{
    "name": "Atiar",
    "email": "atiar@example.com",
    "age": 25
}
```

এই JSON data-কে বলা হয় **Request Body**।

সহজভাবে:

- Path Parameter → URL থেকে data আসে।
- Query Parameter → URL-এর `?` অংশ থেকে data আসে।
- Request Body → HTTP request-এর body থেকে data আসে।

**HTTP Request Structure**

Request Line

`POST /users`

Headers

`Content-Type: application/json`

Request Body

```
{
  "name": "Atiar",
  "email": "atiar@example.com",
  "age": 25
}
```

# **Part 2: Pydantic কী?**

**Pydantic হলো Python-এর একটি data validation এবং data parsing library।**

FastAPI Pydantic ব্যবহার করে Request Body-এর data:

1. গ্রহণ করে।
2. Type validate করে।
3. Required field পরীক্ষা করে।
4. Invalid data শনাক্ত করে।
5. Python object হিসেবে endpoint-এ পাঠায়।
6. API documentation তৈরি করতে সাহায্য করে।

উদাহরণ:

```
from pydantic import BaseModel
class User(BaseModel):    
	name: str    
	email: str    
	age: int
```

এখানে `User` একটি Pydantic Model।

এটি নির্ধারণ করছে যে User data-তে থাকবে:

| Field | Type |
| ----- | ---- |
| name  | str  |
| email | str  |
| age   | int  |

অর্থাৎ Client ভুল data পাঠালে Pydantic validation error তৈরি করবে।

# **Part 3: প্রথম Request Body API তৈরি**

## **Step 1: Project Setup**

Ubuntu Terminal:

```
mkdir fastapi-request-body
cd fastapi-request-body

python3 -m venv venv
source venv/bin/activate

pip install fastapi uvicorn
```

## **Step 2: main.py তৈরি**

```
from fastapi import FastAPI
from pydantic import BaseModel
app = FastAPI()
class User(BaseModel):    
	name: str    
	email: str    
	age: int
	@app.post("/users")
	def create_user(user: User):    
		return {        
			"message": "User created successfully",        
			"user": user    
		}
```

## **Step 3: Server চালাও**

```
uvicorn main:app --reload
```

## **Step 4: Swagger UI দিয়ে পরীক্ষা**

Browser:

```
http://127.0.0.1:8000/docs
```

`POST /users` নির্বাচন করে Try it out ক্লিক করো।

Request Body:

```
{
    "name": "Atiar",
    "email": "atiar@example.com",
    "age": 25
}
```

Response:

```
{
    "message": "User created successfully",
    "user": {
        "name": "Atiar",
        "email": "atiar@example.com",
        "age": 25
    }
}
```

[iT 邦幫忙::一起幫忙解決難題，拯救 IT 人的一天](https://images.openai.com/static-rsc-4/AzjXfJ39SFscerJKvwJHbwyCqKa5j83ja28IYZ8VsHgheddRzYbbc3imEaJJL6M58t1pqWahpH4o2jwwz2xI-Ojp9J-NxJNGDPTfeJCPoS6tYOzzznbzBRJh9TedS7jV15teq8uy7psJbbgtz4niKJpzHXi6bMznhzZ_Z_UXzN0?purpose=inline)

[ithelp.ithome.com.tw](https://ithelp.ithome.com.tw/m/articles/10324121?utm_source=chatgpt.com)

**এখানে গুরুত্বপূর্ণ বিষয়:**

```
def create_user(user: User):
```

FastAPI বুঝতে পারছে:

- `user` একটি Request Body parameter।
- `User` হলো Pydantic Model।
- Request Body JSON থেকে data নিয়ে `User` object তৈরি করতে হবে।

তোমাকে আলাদা করে JSON parsing করতে হচ্ছে না।

# **Part 4: Pydantic Model-এর Internal Working**

এবার বুঝি FastAPI-এর ভিতরে কী ঘটে।

ধরো Client পাঠাল:

```
{
    "name": "Atiar",
    "email": "atiar@example.com",
    "age": 25
}
```

FastAPI-এর processing flow:

**1. Client**

JSON Request পাঠায়

**2. Uvicorn / ASGI**

HTTP Request গ্রহণ করে

**3. FastAPI**

Request Body শনাক্ত করে

**4. Pydantic**

JSON data validate ও parse করে

**5. Endpoint Function**

User object হিসেবে data পায়

**6. Response**

JSON response Client-কে পাঠায়

উদাহরণ:

```
class User(BaseModel):    name: str    age: int
```

যখন Client পাঠায়:

```
{
    "name": "Atiar",
    "age": "25"
}
```

Pydantic সাধারণত compatible string `"25"`-কে integer `25` হিসেবে parse করতে পারে।

কিন্তু:

```
{
    "name": "Atiar",
    "age": "hello"
}
```

এটি integer-এ convert করা সম্ভব নয়। তাই validation error হবে।

**মনে রাখবে:** Pydantic-এর default validation সব ক্ষেত্রে strict নয়। প্রয়োজন হলে `strict=True` ব্যবহার করা যায়।

# **Part 5: Required এবং Optional Fields**

বাস্তব application-এ সব field বাধ্যতামূলক হয় না।

ধরো User Registration-এ:

- Name required
- Email required
- Age optional
- Phone optional

Pydantic Model:

```
from pydantic import BaseModelclass User(BaseModel):    name: str    email: str    age: int | None = None    phone: str | None = None
```

এখানে:

| Field | Required? | Default |
| ----- | --------- | ------- |
| name  | Yes       | নেই     |
| email | Yes       | নেই     |
| age   | No        | None    |
| phone | No        | None    |

Request:

```
{
    "name": "Atiar",
    "email": "atiar@example.com"
}
```

এটিও valid।

### **গুরুত্বপূর্ণ Python Type Annotation**

এই দুটি এক নয়:

```
age: int | None
```

এটি nullable, কিন্তু default না থাকায় field required।

```
age: int | None = None
```

এটি optional এবং default `None`।

এ পার্থক্য Interview-তে প্রায়ই কাজে লাগে।

# **Part 6: Field Validation**

এখন আমরা চাই:

- Name কমপক্ষে 3 অক্ষর।
- Name সর্বোচ্চ 50 অক্ষর।
- Age কমপক্ষে 18।
- Age সর্বোচ্চ 100।
- Email অবশ্যই valid email format হবে।

Pydantic-এর `Field()` ব্যবহার করব।

প্রথমে Email validation-এর জন্য:

```
pip install email-validator
```

সম্পূর্ণ কোড:

```
from fastapi import FastAPIfrom pydantic import BaseModel, Field, EmailStrapp = FastAPI()class User(BaseModel):    name: str = Field(        min_length=3,        max_length=50    )    email: EmailStr    age: int = Field(        ge=18,        le=100    )@app.post("/users")def create_user(user: User):    return {        "message": "User created",        "user": user    }
```

Validation বোঝো:

| Field | Validation    | অর্থ               |
| ----- | ------------- | ------------------ |
| name  | min_length=3  | কমপক্ষে 3 অক্ষর    |
| name  | max_length=50 | সর্বোচ্চ 50 অক্ষর  |
| email | EmailStr      | Valid email format |
| age   | ge=18         | 18 বা বেশি         |
| age   | le=100        | 100 বা কম          |

Invalid Request:

```
{
    "name": "AB",
    "email": "invalid-email",
    "age": 15
}
```

Response: HTTP 422 Unprocessable Entity।

এখানে তিনটি field-এই validation error হতে পারে।

# **Part 7: Nested Pydantic Models**

এটি একটু Advanced Topic।

ধরো, User-এর Address থাকবে।

JSON:

```
{
    "name": "Atiar",
    "email": "atiar@example.com",
    "address": {
        "city": "Dhaka",
        "country": "Bangladesh",
        "postal_code": "1207"
    }
}
```

এখানে Address হলো User-এর ভিতরে আরেকটি object।

এটি Nested Pydantic Model।

কোড:

```
from fastapi import FastAPIfrom pydantic import BaseModel, EmailStrapp = FastAPI()class Address(BaseModel):    city: str    country: str    postal_code: strclass User(BaseModel):    name: str    email: EmailStr    address: Address@app.post("/users")def create_user(user: User):    return {        "name": user.name,        "email": user.email,        "city": user.address.city,        "country": user.address.country    }
```

এখানে:

```
address: Address
```

এর অর্থ হলো `address` field-এ অবশ্যই একটি Address model-এর উপযুক্ত object থাকতে হবে।

আর:

```
user.address.city
```

এভাবে nested object-এর data access করা যায়।

এটি Ecommerce, Hotel Management, Order Management-এর মতো application-এ অনেক কাজে লাগবে।

# **Part 8: List of Nested Models**

ধরো, একটি Order-এর মধ্যে একাধিক Product থাকবে।

Request:

```
{
    "customer_name": "Atiar",
    "products": [
        {
            "product_id": 1,
            "quantity": 2
        },
        {
            "product_id": 2,
            "quantity": 1
        }
    ]
}
```

Pydantic:

```
from pydantic import BaseModel, Fieldclass OrderItem(BaseModel):    product_id: int    quantity: int = Field(ge=1)class Order(BaseModel):    customer_name: str    products: list[OrderItem]@app.post("/orders")def create_order(order: Order):    return {        "customer": order.customer_name,        "total_products": len(order.products),        "products": order.products    }
```

এখানে:

```
products: list[OrderItem]
```

মানে একটি list থাকবে, যেখানে প্রতিটি item `OrderItem` model অনুসরণ করবে।

এভাবে nested list-এর প্রতিটি item-ও validate হবে।

# **Part 9: Pydantic Model দিয়ে Create, Update এবং Partial Update**

এটি Production API-এর জন্য গুরুত্বপূর্ণ।

একটি common mistake হলো Create এবং Update-এর জন্য একই Pydantic Model ব্যবহার করা।

ধরো Create API-তে Name এবং Email বাধ্যতামূলক। কিন্তু Update API-তে শুধু Name পরিবর্তন করতে চাও।

তাহলে আলাদা Schema তৈরি করা ভালো।

```
from pydantic import BaseModel, EmailStrclass UserCreate(BaseModel):    name: str    email: EmailStr    age: intclass UserUpdate(BaseModel):    name: str | None = None    email: EmailStr | None = None    age: int | None = None
```

এখন:

**Create Request:**

```
{
    "name": "Atiar",
    "email": "atiar@example.com",
    "age": 25
}
```

**Update Request:**

```
{
    "name": "Atiar Rahman"
}
```

এখানে Update-এর সময় সব field পাঠানোর প্রয়োজন নেই।

### **exclude_unset কী?**

Partial Update-এ এটি খুব গুরুত্বপূর্ণ।

```
@app.patch("/users/{user_id}")def update_user(user_id: int, user: UserUpdate):    update_data = user.model_dump(exclude_unset=True)    return {        "user_id": user_id,        "updated_fields": update_data    }
```

ধরো Request:

```
{
    "name": "Atiar Rahman"
}
```

তাহলে:

```
user.model_dump(exclude_unset=True)
```

ফলাফল:

```
{    "name": "Atiar Rahman"}
```

শুধু Client যে field পাঠিয়েছে সেটিই পাওয়া যাবে।

অন্যদিকে `exclude_none=True` ব্যবহার করলে None value-গুলোও বাদ যায়। তবে PATCH-এ কোনো field-কে ইচ্ছাকৃতভাবে null করার সুযোগ রাখতে চাইলে এটি সাবধানে ব্যবহার করতে হবে।

# **Part 10: Response Model**

এখন পর্যন্ত আমরা Request Body গ্রহণ করেছি। কিন্তু Production API-তে Client-কে কী data ফেরত দেব, সেটিও নির্ধারণ করতে হয়।

FastAPI-তে `response_model` ব্যবহার করা হয়।

উদাহরণ:

```
from fastapi import FastAPIfrom pydantic import BaseModel, EmailStrapp = FastAPI()class UserCreate(BaseModel):    name: str    email: EmailStr    password: strclass UserResponse(BaseModel):    id: int    name: str    email: EmailStr@app.post("/users", response_model=UserResponse)def create_user(user: UserCreate):    return {        "id": 1,        "name": user.name,        "email": user.email,        "password": user.password    }
```

এখানে Request-এ Password নেওয়া হচ্ছে, কিন্তু Response-এ Password পাঠানো হচ্ছে না।

Response:

```
{
    "id": 1,
    "name": "Atiar",
    "email": "atiar@example.com"
}
```

**কেন এটি গুরুত্বপূর্ণ?**

- Sensitive data প্রকাশ হওয়া প্রতিরোধ করে।
- Response structure নির্দিষ্ট রাখে।
- API documentation তৈরি করে।
- Output validation করে।

মনে রাখবে, `response_model` password hashing বা authentication-এর বিকল্প নয়। Database-এ password কখনো plain text হিসেবে সংরক্ষণ করবে না।

# **Part 11: Pydantic Model vs DRF Serializer**

তুমি যেহেতু DRF জানো, এই তুলনাটি ভালোভাবে বুঝে রাখবে।

| বিষয়               | FastAPI                          | Django REST Framework |
| ------------------ | -------------------------------- | --------------------- |
| Data validation    | Pydantic                         | Serializer            |
| Model declaration  | `BaseModel`                      | `Serializer`          |
| Required field     | Default required                 | `required=True`       |
| Optional field     | `= None`                         | `required=False`      |
| Email validation   | `EmailStr`                       | `EmailField`          |
| Min value          | `Field(ge=...)`                  | `min_value`           |
| Nested data        | Nested BaseModel                 | Nested Serializer     |
| Response filtering | `response_model`                 | Serializer output     |
| Partial update     | `model_dump(exclude_unset=True)` | `partial=True`        |

### **DRF Example**

```
from rest_framework import serializersclass UserSerializer(serializers.Serializer):    name = serializers.CharField(max_length=50)    email = serializers.EmailField()    age = serializers.IntegerField(min_value=18)
```

Validation:

```
serializer = UserSerializer(data=request.data)if serializer.is_valid():    print(serializer.validated_data)else:    print(serializer.errors)
```

### **FastAPI Example**

```
class User(BaseModel):    name: str = Field(max_length=50)    email: EmailStr    age: int = Field(ge=18)@app.post("/users")def create_user(user: User):    return user
```

FastAPI-তে request validation এবং parsing framework-এর request lifecycle-এর সঙ্গে integrated থাকে।

তবে একটি বিষয় মনে রাখবে: Pydantic Model নিজে Django Model বা Database Model নয়। Database-এর সঙ্গে কাজ করার জন্য আলাদা ORM বা database layer প্রয়োজন।

# **Part 12: HTTP Methods এবং Request Body**

বাস্তব API-তে বিভিন্ন HTTP method-এর সঙ্গে Request Body ব্যবহার করা হয়।

| Method | কাজ                      | Request Body          |
| ------ | ------------------------ | --------------------- |
| GET    | Data retrieve            | সাধারণত নেই           |
| POST   | নতুন data create         | সাধারণত থাকে          |
| PUT    | সম্পূর্ণ resource update | সাধারণত থাকে          |
| PATCH  | Partial update           | সাধারণত থাকে          |
| DELETE | Resource delete          | সাধারণত প্রয়োজন হয় না |

উদাহরণ:

```
@app.post("/products")def create_product(product: ProductCreate):    pass@app.put("/products/{product_id}")def update_product(product_id: int, product: ProductUpdate):    pass@app.patch("/products/{product_id}")def partial_update(product_id: int, product: ProductUpdate):    pass
```

HTTP method-এর অর্থ এবং API design-এর নিয়মগুলো মাথায় রাখবে।

# **Part 13: Complete Practical Project — User Management API**

এবার সবকিছু একসঙ্গে ব্যবহার করব।

## **Folder Structure**

```
fastapi-user-api/
│
├── venv/
│
├── main.py
│
└── requirements.txt
```

`requirements.txt`

```
fastapi
uvicorn
email-validator
```

Install:

```
pip install -r requirements.txt
```

## **main.py**

```
from fastapi import FastAPI, HTTPExceptionfrom pydantic import BaseModel, EmailStr, Fieldapp = FastAPI(title="User Management API")# Request Schemaclass UserCreate(BaseModel):    name: str = Field(min_length=3, max_length=50)    email: EmailStr    age: int = Field(ge=18, le=100)# Update Schemaclass UserUpdate(BaseModel):    name: str | None = Field(default=None, min_length=3)    age: int | None = Field(default=None, ge=18, le=100)# Response Schemaclass UserResponse(BaseModel):    id: int    name: str    email: EmailStr    age: int# Temporary storageusers = []next_user_id = 1# Create User@app.post("/users", response_model=UserResponse, status_code=201)def create_user(user: UserCreate):
```

## **API Testing**

Server চালাও:

```
uvicorn main:app --reload
```

Swagger:

```
http://127.0.0.1:8000/docs
```

এই API-তে পাঁচটি operation আছে:

| Method | Endpoint   | কাজ            |
| ------ | ---------- | -------------- |
| POST   | `/users`   | User তৈরি      |
| GET    | `/users`   | সব User        |
| GET    | `/users/1` | নির্দিষ্ট User |
| PATCH  | `/users/1` | User update    |
| DELETE | `/users/1` | User delete    |

Test করার জন্য প্রথমে POST request পাঠাও:

```
{
    "name": "Atiar Rahman",
    "email": "atiar@example.com",
    "age": 25
}
```

তারপর GET `/users` দিয়ে data দেখো।

তারপর PATCH `/users/1`:

```
{
    "name": "Atiar Updated"
}
```

এবার GET `/users/1` দিয়ে পরিবর্তনটি যাচাই করো।



Important

&#x20;এটি শেখার জন্য in-memory implementation। Server restart করলে data হারিয়ে যাবে। Production-এ PostgreSQL-এর মতো database এবং proper service/repository layer ব্যবহার করবে।



# **Part 14: Common Mistakes**

FastAPI শেখার সময় এই ভুলগুলো এড়িয়ে চলবে।

**Mistake 1: Pydantic Model import না করা**

ভুল:

```
class User:    name: str
```

সঠিক:

```
from pydantic import BaseModelclass User(BaseModel):    name: str
```

**Mistake 2: Optional এবং Required গুলিয়ে ফেলা**

```
age: int | None
```

এটি required nullable field।

```
age: int | None = None
```

এটি optional field।

**Mistake 3: Create এবং Update-এর জন্য একই Schema ব্যবহার করা**

আলাদা Schema ব্যবহার করবে:

```
UserCreateUserUpdateUserResponse
```

**Mistake 4: Sensitive information Response-এ পাঠানো**

Password, internal token, secret key কখনো response-এ প্রকাশ করবে না।

**Mistake 5: PATCH-এ&#x20;**`exclude_unset=True`**&#x20;ব্যবহার না করা**

এতে Client যে field পাঠায়নি, সেটিও ভুলভাবে overwrite হওয়ার ঝুঁকি থাকে।

# **Part 15: Interview Preparation**

নিজে উত্তর দেওয়ার চেষ্টা করো।

1. What is Pydantic in FastAPI?
2. What is a Request Body?
3. What is the difference between Pydantic Model and Python Class?
4. What is `BaseModel`?
5. What is the difference between `Field()` and `Query()`?
6. What is the difference between required and optional fields?
7. What is a Nested Pydantic Model?
8. What is `EmailStr`?
9. What is `response_model`?
10. What is the difference between `model_dump()` and `model_dump(exclude_unset=True)`?
11. How does FastAPI handle invalid request body data?
12. What is the difference between PUT and PATCH?

# **Part 16: Your Practical Homework**

এবার তোমার কাজ হলো একটি ছোট Ecommerce Product API তৈরি করা।

**Ecommerce API Homework**

0/8 completed

**1. ProductCreate Schema**

name, description, price, stock, category_id তৈরি করো।

**2. Product Validation**

Price > 0, stock >= 0 এবং name-এর length validation যোগ করো।

**3. ProductResponse Schema**

id, name, price, stock return করো।

**4. Create Product API**

POST /products তৈরি করো।

**5. Update Product API**

PATCH /products/{product_id} তৈরি করো।

**6. Nested Category Schema**

Product-এর মধ্যে category object যোগ করো।

**7. Error Handling**

Product না পাওয়া গেলে 404 return করো।

**8. Swagger Testing**

সব endpoint Swagger UI দিয়ে পরীক্ষা করো।

# **Lesson 9 — What You Learned**

| Topic                  | Status  |
| ---------------------- | ------- |
| Request Body           | Covered |
| Pydantic BaseModel     | Covered |
| Required / Optional    | Covered |
| Field Validation       | Covered |
| EmailStr               | Covered |
| Nested Models          | Covered |
| List of Models         | Covered |
| Create / Update Schema | Covered |
| Partial Update         | Covered |
| Response Model         | Covered |
| DRF Comparison         | Covered |
| Complete CRUD Practice | Covered |

## **Next Lesson: Dependency Injection in FastAPI**

Lesson 10

পরবর্তী Lesson-এ শিখব:

1. Dependency Injection কী?
2. `Depends()` কীভাবে কাজ করে?
3. Reusable dependencies তৈরি।
4. Database dependency।
5. Authentication dependency।
6. Dependency injection-এর internal working।
7. Dependency override এবং testing।
8. DRF-এর সঙ্গে comparison।
9. Production-level project structure।

**বিশেষ গুরুত্ব:** Dependency Injection ভালোভাবে বুঝলে FastAPI-তে clean architecture, authentication এবং database connection পরিচালনা করা অনেক সহজ হবে।

**তোমার পরবর্তী practical লক্ষ্য**

Homework-এর Ecommerce Product API-টি তোমার নিজের হাতে তৈরি করো। Code এখানে পাঠালে আমি experienced backend developer-এর মতো code review, bug fixing, validation এবং architecture improvement দেখিয়ে দেব।

📚আগামীকাল FastAPI Dependency Injection শেখাTap to set up