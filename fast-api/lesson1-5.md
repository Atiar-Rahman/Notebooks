# FastAPI Professional Course — Lesson 01



Lesson 01 / 30

Beginner level

60 minutes



# Introduction to FastAPI & API Architecture

আজ থেকে আমরা FastAPI শেখা শুরু করছি। আমি তোমাকে একজন experienced Python backend developer যেভাবে junior developer-কে mentor করে, সেভাবেই শেখাব।

আজকের lesson-এ শুধু FastAPI কী তা জানব না; বরং একটি API কীভাবে কাজ করে, FastAPI কেন তৈরি হয়েছে, Django REST Framework থেকে এর পার্থক্য কী এবং FastAPI-এর ভিতরের architecture কীভাবে কাজ করে তা বুঝব।

## আজকের learning objectives

এই lesson শেষে তুমি পারবে:

1. API এবং REST API ব্যাখ্যা করতে।
2. FastAPI কী এবং কেন ব্যবহার করা হয় বুঝতে।
3. Client-server architecture বুঝতে।
4. HTTP Request ও Response ব্যাখ্যা করতে।
5. ASGI, WSGI এবং Uvicorn-এর পার্থক্য বুঝতে।
6. FastAPI ও Django REST Framework তুলনা করতে।
7. একটি basic FastAPI application তৈরি করতে।

## 1. What is an API?

API-এর পূর্ণরূপ হলো Application Programming Interface।

সহজ ভাষায়, API হলো এমন একটি communication interface যার মাধ্যমে দুটি software system একে অপরের সঙ্গে যোগাযোগ করতে পারে।

ধরো, তুমি একটি e-commerce website তৈরি করেছ।

তোমার application-এ রয়েছে:

- Next.js frontend
- Python backend
- PostgreSQL database

তোমার frontend-এ যখন products দেখাতে হবে, তখন frontend সরাসরি database-এর সঙ্গে যোগাযোগ করবে না। Backend-এর API-কে request পাঠাবে।

[APIs Without Tears: A Gentle Intro to FastAPI | by chaithanya k | Medium](https://images.openai.com/static-rsc-4/3cktEMypu2oPgJ5HJPd3SxpPZSW0RqMUPlGIfj8KWbibJuUDIkdOTUqg2kr1THVfXk6Q797-1GfSh-p5RB_U47HYf4IcZLCO-Un1f8CQaaXwg5mGxuBJZ1k_OB82lHAzd45Is5zH0LRWY6_NSF7Oa1ZgLGHYHhSASO7URz2JSMM?purpose=inline)

[medium.com](https://medium.com/%40cchaithanya83/apis-without-tears-a-gentle-intro-to-fastapi-ba3667a10bd3?utm_source=chatgpt.com)

এখানে তিনটি প্রধান অংশ:

| Component     | কাজ                       |
| ------------- | ------------------------- |
| Client        | Request পাঠায়             |
| API / Backend | Request process করে       |
| Database      | Data store ও retrieve করে |

উদাহরণ:

তোমার Next.js frontend এই URL-এ request পাঠাল:

```
GET /api/products/
```

Backend database থেকে products নিয়ে JSON response পাঠাবে:

```
{
    "products": [
        {
            "id": 1,
            "name": "Laptop",
            "price": 75000
        },
        {
            "id": 2,
            "name": "Keyboard",
            "price": 2500
        }
    ]
}
```

এখানে frontend জানে না database কীভাবে কাজ করছে। সে শুধু API-এর মাধ্যমে data গ্রহণ করছে।

Developer concept: API হলো frontend এবং backend-এর মধ্যে একটি contract বা communication boundary।

## 2. What is a REST API?

REST-এর পূর্ণরূপ হলো Representational State Transfer।

এটি একটি architectural style, যার কিছু নির্দিষ্ট design principle আছে।

REST API সাধারণত HTTP protocol ব্যবহার করে client ও server-এর মধ্যে communication করে।

### HTTP Methods

| Method | Purpose              | Example              |
| ------ | -------------------- | -------------------- |
| GET    | Data retrieve        | Get products         |
| POST   | New data create      | Create product       |
| PUT    | Full resource update | Replace product      |
| PATCH  | Partial update       | Update product price |
| DELETE | Delete resource      | Delete product       |

একটি বাস্তব উদাহরণ:

```
GET     /api/products/
POST    /api/products/
GET     /api/products/10/
PUT     /api/products/10/
PATCH   /api/products/10/
DELETE  /api/products/10/
```

এখানে:

- `/api/products/` হলো collection endpoint।
- `/api/products/10/` হলো নির্দিষ্ট product resource।

### HTTP Status Codes

Backend response-এর সঙ্গে status code পাঠায়।

| Code | Meaning               |
| ---- | --------------------- |
| 200  | OK                    |
| 201  | Created               |
| 204  | No Content            |
| 400  | Bad Request           |
| 401  | Unauthorized          |
| 403  | Forbidden             |
| 404  | Not Found             |
| 422  | Unprocessable Content |
| 500  | Internal Server Error |

উদাহরণ:

যদি product সফলভাবে তৈরি হয়, তাহলে সাধারণত:

```
HTTP/1.1 201 Created
```

আর product পাওয়া না গেলে:

```
HTTP/1.1 404 Not Found
```

Important: REST এবং FastAPI একই জিনিস নয়। REST হলো architectural style, আর FastAPI হলো Python framework, যা দিয়ে REST API তৈরি করা যায়।

## 3. What is FastAPI?

[Fastapi Logo PNG Vector (SVG) Free Download](https://images.openai.com/static-rsc-4/3234HTtfzpYlSxRStZofhOPAbMcq24eqzXzCmLLM7WIVxLsZgXUEDAHX5FEZ6_pwX4f6_FFhefFmdZIf9HCiPALAISHFx3ad7X1_68DqY8SxTzcwx-svS4XGrPLCDSWT5g-kyGw2JwSjoIP_469N7hdrYI7MqKc-P4NvzXiUa8U?purpose=inline)

FastAPI

Python web framework for APIs

[Official documentation](https://fastapi.tiangolo.com/?utm_source=chatgpt.com)

FastAPI হলো Python-এর একটি modern web framework, যা API তৈরি করার জন্য ব্যবহৃত হয়।

এটি Python type hints ব্যবহার করে:

- Request validation
- Response serialization
- Automatic API documentation
- Dependency injection
- Async endpoint support

### Why FastAPI?

ধরো, তুমি একটি user registration API তৈরি করবে।

তোমাকে নিশ্চিত করতে হবে:

- Name অবশ্যই string হবে।
- Email valid হতে হবে।
- Age integer হতে হবে।
- Password-এর নির্দিষ্ট validation থাকতে হবে।

FastAPI-এর সঙ্গে Pydantic ব্যবহার করে এসব validation করা যায়।

আরেকটি গুরুত্বপূর্ণ সুবিধা হলো, FastAPI স্বয়ংক্রিয়ভাবে OpenAPI schema এবং Swagger UI documentation তৈরি করে।

### FastAPI-এর মূল technologies

| Technology | Responsibility                    |
| ---------- | --------------------------------- |
| FastAPI    | API framework                     |
| Starlette  | ASGI web toolkit                  |
| Pydantic   | Data validation and serialization |
| Uvicorn    | ASGI server                       |
| OpenAPI    | API specification                 |
| Swagger UI | Interactive API documentation     |

এগুলো কীভাবে একসঙ্গে কাজ করে, সেটি পরের অংশে বুঝব।

## 4. FastAPI internal architecture

এটি একজন backend developer-এর জন্য খুব গুরুত্বপূর্ণ অংশ।

একটি FastAPI application-এর ভিতরে request কীভাবে process হয়, সেটি বোঝা দরকার।

[I Traced a FastAPI Request Byte-by-Byte — What I Found Shocked Me | by Hash Block | Medium](https://images.openai.com/static-rsc-4/E5zr3rHnPqq1WZ4raqtdvjbuAOl2gY31mrhvB5RLv-OSDMzUG-uHTVYlOfaVNMC6Mu-95YVG1k1QALaCIESizK-gJYUJTnsgyVv8DrDchFE_K4IU-GnZfQjza150ueFZfKIwM9uoZ3uWJ39Dkc_ifTpZiSd3p7wxq3nbbR-KtZQ?purpose=inline)

[medium.com](https://medium.com/%40connect.hashblock/i-traced-a-fastapi-request-byte-by-byte-what-i-found-shocked-me-3342f1870a2d?utm_source=chatgpt.com)

ধরো, browser থেকে request পাঠানো হলো:

```
GET http://127.0.0.1:8000/products/10
```

এরপর কী ঘটে?

Step 1 — Uvicorn receives request

Uvicorn হলো ASGI server। এটি incoming HTTP connection গ্রহণ করে এবং ASGI application-এর কাছে request পাঠায়।

Step 2 — FastAPI receives request

FastAPI request-এর path, method, headers, query parameters ইত্যাদি নিয়ে কাজ করে।

Step 3 — Route matching

FastAPI দেখে `/products/10` কোন endpoint-এর সঙ্গে match করে।

Step 4 — Validation

যদি endpoint-এ `product_id: int` থাকে, তাহলে FastAPI নিশ্চিত করে যে path parameter integer হিসেবে গ্রহণযোগ্য।

Pydantic request body-এর validation ও data conversion-এ সাহায্য করে।

Step 5 — Dependency Injection

Endpoint-এর প্রয়োজনীয় dependencies থাকলে FastAPI সেগুলো resolve করে। যেমন database session বা authenticated user।

Step 6 — Execute business logic

তোমার Python function execute হয়।

Step 7 — Response serialization

Response model নির্ধারিত থাকলে data validate ও serialize হয়।

Step 8 — Return response

Client JSON response এবং HTTP status code পায়।

এটাই FastAPI-এর সাধারণ request-response lifecycle।

## 5. ASGI vs WSGI

এই দুটি term backend development-এ খুব গুরুত্বপূর্ণ।

### WSGI

WSGI-এর পূর্ণরূপ:

Web Server Gateway Interface।

এটি Python web server এবং Python web application-এর মধ্যে synchronous communication-এর একটি standard interface।

Django-এর traditional synchronous deployment-এ WSGI ব্যবহার করা হয়।

উদাহরণ:

```
Client
  |
  v
Gunicorn
  |
  v
WSGI
  |
  v
Django Application
```

### ASGI

ASGI-এর পূর্ণরূপ:

Asynchronous Server Gateway Interface।

এটি Python application এবং server-এর মধ্যে communication-এর modern standard interface।

ASGI synchronous ও asynchronous দুই ধরনের application-ই support করে।

FastAPI সাধারণত ASGI interface ব্যবহার করে।

```
Client
  |
  v
Uvicorn
  |
  v
ASGI
  |
  v
FastAPI
  |
  v
Starlette
```

| Feature                | WSGI        | ASGI         |
| ---------------------- | ----------- | ------------ |
| Primary model          | Synchronous | Sync + Async |
| Async support          | Native নয়   | Native       |
| WebSocket              | Native নয়   | Supported    |
| Long-lived connections | Limited     | Supported    |
| Common server          | Gunicorn    | Uvicorn      |

মনে রাখবে: ASGI মানেই সব code automatically faster হবে না। Async code সঠিকভাবে ব্যবহার করতে হয়।

## 6. What is Uvicorn?

Uvicorn হলো একটি ASGI server।

FastAPI নিজে সরাসরি network socket listen করে না। Uvicorn-এর মতো server application-টিকে HTTP requests গ্রহণ করার পরিবেশ দেয়।

উদাহরণ:

```
pip install "fastapi[standard]"
```

Development server চালানোর জন্য:

```
fastapi dev main.py
```

এখানে:

- `fastapi` হলো CLI command।
- `dev` development mode চালু করে।
- `main.py` হলো application file।

Uvicorn সরাসরি চালাতেও পারো:

```
uvicorn main:app --reload
```

এখানে:

| Part     | Meaning                        |
| -------- | ------------------------------ |
| uvicorn  | ASGI server                    |
| main     | Python file                    |
| app      | FastAPI application instance   |
| --reload | Code change হলে server restart |

## 7. FastAPI vs Django REST Framework

তুমি যেহেতু DRF জানো, এই তুলনাটি তোমার জন্য বিশেষ গুরুত্বপূর্ণ।

| Concept              | Django REST Framework      | FastAPI                     |
| -------------------- | -------------------------- | --------------------------- |
| Framework            | Django-based               | ASGI-based                  |
| API endpoint         | APIView / ViewSet          | Path operation              |
| Validation           | Serializer                 | Pydantic                    |
| ORM                  | Django ORM                 | SQLAlchemy or others        |
| Routing              | URL patterns / Routers     | FastAPI routers             |
| Authentication       | DRF authentication classes | Security dependencies       |
| Permissions          | Permission classes         | Dependencies / custom logic |
| Middleware           | Django middleware          | ASGI middleware             |
| API docs             | Usually extra integration  | Automatic OpenAPI           |
| Dependency injection | Less central               | Built-in                    |

### Practical comparison

DRF-এ তুমি লিখতে পারো:

```
from rest_framework.decorators import api_viewfrom rest_framework.response import Response@api_view(["GET"])def home(request):    return Response({        "message": "Hello from DRF"    })
```

FastAPI-তে একই কাজ:

```
from fastapi import FastAPIapp = FastAPI()@app.get("/")def home():    return {        "message": "Hello from FastAPI"    }
```

লক্ষ্য করো:

- DRF-এ `@api_view` ব্যবহার করেছ।
- FastAPI-তে `@app.get()` ব্যবহার করেছ।
- DRF-এ `Response()` ব্যবহার করেছ।
- FastAPI সাধারণ Python dictionary-কে JSON response হিসেবে return করতে পারে।

এখানে FastAPI তোমার Python function-কে HTTP endpoint হিসেবে register করছে।

## 8. First FastAPI application — Practical implementation

এবার নিজের Ubuntu system-এ একটি application তৈরি করব।

### Step 1: Project create

```
mkdir fastapi-course
cd fastapi-course
```

### Step 2: Virtual environment

```
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install dependencies

```
pip install "fastapi[standard]"
```

Verify:

```
pip show fastapi
pip show uvicorn
pip show pydantic
```

### Step 4: Create main.py

```
from fastapi import FastAPIapp = FastAPI(    title="FastAPI Learning API",    description="My first FastAPI application",    version="1.0.0")@app.get("/")def home():    return {        "message": "Welcome to FastAPI",        "status": "success"    }@app.get("/about")def about():    return {        "framework": "FastAPI",        "language": "Python",        "developer": "Atiar"    }@app.get("/hello/{name}")def say_hello(name: str):    return {        "message": f"Hello, {name}!"    }
```

iframe

### Step 5: Run application

```
fastapi dev main.py
```

Expected output-এর মূল অংশ:

```
Uvicorn running on http://127.0.0.1:8000
Application startup complete.
```

### Step 6: Test endpoints

Browser-এ যাও:

```
http://127.0.0.1:8000/
```

Expected JSON:

```
{
    "message": "Welcome to FastAPI",
    "status": "success"
}
```

এবার:

```
http://127.0.0.1:8000/about
```

এবং:

```
http://127.0.0.1:8000/hello/Atiar
```

Expected:

```
{
    "message": "Hello, Atiar!"
}
```

### Step 7: Swagger documentation

Browser-এ open করো:

```
http://127.0.0.1:8000/docs
```

[Configuração da Operação de Rota - FastAPI](https://images.openai.com/static-rsc-4/kPLvvtZp3tJ2xfWY0FMR7narLfG63FEbhj5ShelTlmXEFklcDWWhzcdCwwBPMhGJ0Cl3H37siUg5avfQHkThNFlkcMdB6tukwhYB6vCBWYrPKO4m1XwozkWYnia83gQubDplbR9GcQ2f23H-ge0PhmkJqCb-fbHRksozgHgGgm0?purpose=inline)

[fastapi.tiangolo.com](https://fastapi.tiangolo.com/pt/tutorial/path-operation-configuration/?utm_source=chatgpt.com)

এখানে তুমি:

- সব API endpoint দেখতে পারবে।
- HTTP methods দেখতে পারবে।
- Request পাঠাতে পারবে।
- Response দেখতে পারবে।
- Status code পরীক্ষা করতে পারবে।

এটি FastAPI-এর অন্যতম সুবিধা।

## 9. Important concepts you must understand

আজকের কয়েকটি গুরুত্বপূর্ণ technical term:

| Term          | Explanation                                              |
| ------------- | -------------------------------------------------------- |
| Endpoint      | নির্দিষ্ট API address ও operation                        |
| Route         | URL এবং function-এর mapping                              |
| Decorator     | Function-এর আচরণ পরিবর্তন বা register করার Python syntax |
| ASGI          | Async-capable Python application interface               |
| Server        | HTTP request গ্রহণ করে application-এ পৌঁছে দেয়           |
| Serialization | Python data থেকে JSON-এর মতো format তৈরি                 |
| Validation    | Input data সঠিক কি না পরীক্ষা                            |
| OpenAPI       | API-এর standard description                              |
| Swagger UI    | API documentation-এর interactive interface               |

## 10. Common mistakes and professional best practices

Mistake 1: FastAPI object তৈরি না করা

ভুল:

```
from fastapi import FastAPI@app.get("/")def home():    return {"message": "Hello"}
```

এখানে `app` define করা হয়নি।

সঠিক:

```
from fastapi import FastAPIapp = FastAPI()@app.get("/")def home():    return {"message": "Hello"}
```

Mistake 2: ভুল server command

```
uvicorn main.py
```

এটি সঠিক নয়।

সঠিক:

```
uvicorn main:app --reload
```

Mistake 3: সব business logic endpoint-এর মধ্যে লেখা

শুরুতে ছোট function-এ logic লেখা যায়। কিন্তু বড় project-এ business logic আলাদা service layer-এ রাখা উচিত।

Professional best practices:

1. প্রতিটি endpoint-এর দায়িত্ব পরিষ্কার রাখবে।
2. Meaningful URL naming ব্যবহার করবে।
3. Appropriate HTTP methods ও status codes ব্যবহার করবে।
4. Sensitive information কখনো source code-এ hardcode করবে না।
5. Production environment-এ `--reload` ব্যবহার করবে না।
6. Project বড় হলে routers, schemas, services আলাদা করবে।

## 11. Interview questions

নিজে উত্তর দেওয়ার চেষ্টা করবে।

Q1. What is FastAPI?

Expected answer: FastAPI is a modern Python web framework for building APIs using Python type hints.

Q2. What is the difference between FastAPI and Django REST Framework?

Expected answer: FastAPI is an ASGI-based API framework with built-in dependency injection and automatic OpenAPI documentation. DRF is built on Django and provides serializers, viewsets, authentication and permissions integrated with Django.

Q3. What is ASGI?

Expected answer: ASGI is an interface specification between asynchronous-capable Python web servers and applications.

Q4. What is Uvicorn?

Expected answer: Uvicorn is an ASGI server used to run FastAPI applications.

Q5. What is Pydantic?

Expected answer: Pydantic is a Python library used for data validation, parsing and serialization using type annotations.

Q6. What is the difference between REST and FastAPI?

Expected answer: REST is an API architectural style, whereas FastAPI is a Python framework used to implement APIs.

Q7. Does FastAPI automatically create Swagger documentation?

Expected answer: Yes. FastAPI generates OpenAPI documentation automatically and provides Swagger UI at `/docs`.

## 12. Practical assignments

এবার তোমার coding skill পরীক্ষা করব।

Must complete

Task 1 — Welcome API

Endpoint:

```
GET /
```

Expected response:

```
{
    "message": "Welcome to my API",
    "developer": "Your Name"
}
```

Task 2 — About API

Endpoint:

```
GET /about
```

Expected response:

```
{
    "framework": "FastAPI",
    "version": "1.0",
    "purpose": "Learning Backend Development"
}
```

Task 3 — User Greeting API

Endpoint:

```
GET /greet/{username}
```

Example:

```
/greet/Atiar
```

Expected response:

```
{
    "message": "Hello Atiar, welcome to FastAPI!"
}
```

Task 4 — Product API

Endpoint:

```
GET /products
```

Expected response:

```
{
    "products": [
        {
            "id": 1,
            "name": "Laptop",
            "price": 75000
        },
        {
            "id": 2,
            "name": "Mouse",
            "price": 800
        }
    ]
}
```

নিজে code লিখবে। সরাসরি আমার code copy করবে না।

## 13. Homework — Knowledge assessment

Lesson 01 quiz

6 questions

1\. What is an API?

A programming language

An interface for software communication

A database

An operating system

Correct

An API provides an interface through which software systems communicate.

2\. Which server commonly runs FastAPI applications?

Apache only

Uvicorn

MySQL

PostgreSQL

Correct

Uvicorn is an ASGI server.

3\. What is the full form of ASGI?

Application Server Gateway Interface

Asynchronous Server Gateway Interface

Advanced Software Gateway Integration

Application System General Interface

Correct

ASGI stands for Asynchronous Server Gateway Interface.

4\. Which library handles validation in FastAPI?

NumPy

Pandas

Pydantic

Matplotlib

Correct

Pydantic validates and parses structured data.

5\. Which HTTP method is generally used to retrieve data?

POST

DELETE

GET

PATCH

Correct

GET is used to retrieve resources.

6\. What does @app.get('/') do?

Creates a database

Registers a GET route

Installs FastAPI

Starts Uvicorn

Correct

The decorator registers a GET path operation.

# Score: 6/6

Try again

## 14. Lesson 01 completion checklist

My lesson progress

# 0/9

I understand what an API is.

I understand REST API and HTTP methods.

I understand FastAPI architecture.

I understand ASGI, WSGI and Uvicorn.

I can explain FastAPI vs DRF.

I installed FastAPI successfully.

I created and ran main.py.

I tested my endpoints using Swagger UI.

I completed all four practical assignments.

## 15. Next lesson preview

[Web Scraping with Python: from Fundamentals to Practice | HasData](https://images.openai.com/static-rsc-4/UMqoGhtUifvPY285uFL30SrMYW99Ep2pI_xEUdPUUZtOMzHgZvAExy3IqGUcDV_OS-rTsntTEiV8LAugdqosvS4rznlrwbCC4UvCxtqzywcHsNiLlU3EXhn96RRZIyW1OSU_NasDFDsLsiiezQAUtditROT0BuoNwiCsj7Ql7ZU?purpose=inline)

Lesson 02

Installation, Virtual Environment & Uvicorn

- Python environment management
- pip and dependency management
- FastAPI installation
- Uvicorn configuration
- Development vs production server
- Requirements.txt
- Troubleshooting on Ubuntu

আজকের লক্ষ্য: প্রথমে নিজের হাতে `main.py` তৈরি করবে, চারটি assignment complete করবে এবং quiz দেবে।

তোমার code এখানে পাঠালে আমি একজন senior backend developer-এর মতো review করব—ভুল, code quality, architecture এবং improvement suggestions দেখিয়ে দেব।

🐍Send my next FastAPI lesson tomorrowTap to set up

-------
# FastAPI Professional Course — Lesson 02



Lesson 02 / 30

Beginner

60 minutes



# Installation, Virtual Environment & Uvicorn

আজ আমরা FastAPI development environment professionalভাবে configure করব।

একজন backend developer হিসেবে শুধু `pip install fastapi` জানলেই হবে না। তোমাকে বুঝতে হবে:

- Python virtual environment কেন প্রয়োজন?
- `pip` কীভাবে কাজ করে?
- FastAPI কীভাবে install হয়?
- Uvicorn কীভাবে application চালায়?
- Development server এবং production server-এর পার্থক্য কী?
- Project dependencies কীভাবে manage করতে হয়?

আজকের শেষে Ubuntu-তে নিজের FastAPI development environment তৈরি করতে পারবে।

## 1. Learning objectives

এই lesson শেষে তুমি পারবে:

1. Python virtual environment তৈরি ও activate করতে।
2. pip দিয়ে packages install ও manage করতে।
3. FastAPI এবং Uvicorn install করতে।
4. Project dependencies `requirements.txt`-এ সংরক্ষণ করতে।
5. Uvicorn দিয়ে FastAPI server চালাতে।
6. `--reload`, `--host`, `--port` বুঝতে।
7. Development ও production server configuration-এর পার্থক্য বুঝতে।

## 2. Understanding Python environment

প্রথমে একটি বিষয় বোঝো।

ধরো, তোমার Ubuntu computer-এ তিনটি Python project আছে:

- Project A: Django 5.2
- Project B: FastAPI
- Project C: Machine Learning

প্রতিটি project-এর আলাদা dependency এবং package version প্রয়োজন হতে পারে।

যদি সব package global Python environment-এ install করো, তাহলে dependency conflict হতে পারে।

উদাহরণ:

```
Project A
    Django 5.2
    Requests 2.31

Project B
    FastAPI
    Pydantic 2.x

Project C
    TensorFlow
    NumPy
```

একটি project-এর dependency অন্য project-এর সঙ্গে conflict করতে পারে।

এই সমস্যা সমাধানের জন্য ব্যবহার করা হয় Virtual Environment।

## 3. What is a Virtual Environment?

Virtual Environment হলো Python-এর একটি isolated environment, যেখানে নির্দিষ্ট project-এর dependencies আলাদাভাবে রাখা যায়।

[Python Virtual Environments](https://images.openai.com/static-rsc-4/2x17zT7Qr7Du-TD-F7fCih7VCHqUQRrSCOs0DmzVn3k8vlsyzy3dmSuo7J1pxeulAzn5zeUAg0tEkPkCdGow1XRTIy-4Th9sa226jQq9hrjOfQ7a11dGT6WXAEAlUsVTSR0cfXlpRoztECkY_gdqpEUhOO-9eMwwCdneefxKBTE?purpose=inline)

[kevsrobots.com](https://www.kevsrobots.com/resources/how_it_works/virtual-environments.html?utm_source=chatgpt.com)

উদাহরণ:

```
Computer
│
├── Global Python
│
├── Django Project
│   └── django_env/
│       ├── Django
│       └── DRF
│
├── FastAPI Project
│   └── fastapi_env/
│       ├── FastAPI
│       ├── Uvicorn
│       └── Pydantic
│
└── ML Project
    └── ml_env/
        ├── PyTorch
        └── NumPy
```

এখানে প্রতিটি project-এর package আলাদা।

Professional rule: প্রতিটি Python project-এর জন্য আলাদা virtual environment ব্যবহার করবে।

## 4. Ubuntu-তে Python environment setup

আমরা Ubuntu-তে কাজ করব।

### Step 1 — Python version check

Terminal open করে চালাও:

```
python3 --version
```

Expected output:

```
Python 3.12.3
```

তোমার computer-এ অন্য Python 3 version থাকলেও সমস্যা নেই, তবে course-এর জন্য Python 3.12 বা newer compatible version ব্যবহার করতে পারো।

### Step 2 — pip check

```
python3 -m pip --version
```

যদি pip module না থাকে:

```
sudo apt update

sudo apt install python3-pip python3-venv -y
```

### Step 3 — Create project directory

```
mkdir fastapi-course
cd fastapi-course
```

Project directory-এর ভিতরে আছ কি না যাচাই করো:

```
pwd
```

### Step 4 — Create virtual environment

```
python3 -m venv .venv
```

এখানে:

| Part    | Meaning                    |
| ------- | -------------------------- |
| python3 | Python interpreter         |
| -m      | Run a Python module        |
| venv    | Virtual environment module |
| .venv   | Environment directory name |

আমরা `.venv` নাম ব্যবহার করছি, কারণ এটি একটি প্রচলিত professional convention।

### Step 5 — Activate environment

```
source .venv/bin/activate
```

Terminal-এ এমন দেখাবে:

```
(.venv) user@ubuntu:~/fastapi-course$
```

`(.venv)` মানে তোমার virtual environment active।

### Step 6 — Verify Python path

```
which python
```

Expected output:

```
/home/user/fastapi-course/.venv/bin/python
```

এটি অত্যন্ত গুরুত্বপূর্ণ।

যদি `.venv/bin/python` দেখায়, তাহলে virtual environment-এর Python interpreter ব্যবহার হচ্ছে।

### Step 7 — Upgrade pip

```
python -m pip install --upgrade pip
```

মনে রাখবে, আমরা `pip`-এর পরিবর্তে `python -m pip` ব্যবহার করছি।

এতে নিশ্চিত হওয়া যায় যে active Python interpreter-এর সঙ্গে সম্পর্কিত pip-ই ব্যবহার হচ্ছে।

## 5. Install FastAPI and Uvicorn

এখন FastAPI এবং প্রয়োজনীয় packages install করব।

### Step 1 — Install FastAPI

নিশ্চিত করো terminal-এ `(.venv)` active আছে।

```
python -m pip install "fastapi[standard]"
```

কেন `[standard]` ব্যবহার করছি?

FastAPI-এর standard installation extras-এ development-এর জন্য প্রয়োজনীয় CLI, Uvicorn এবং অন্যান্য useful integrations পাওয়া যায়।

### Step 2 — Verify installation

```
python -m pip show fastapi
python -m pip show uvicorn
python -m pip show pydantic
```

তিনটি package-এর information দেখতে পাবে।

### Step 3 — Check installed packages

```
python -m pip list
```

তোমার environment-এ FastAPI, Uvicorn, Pydantic-সহ প্রয়োজনীয় dependencies থাকবে।

### Step 4 — Understand pip commands

| Command                           | কাজ                           |
| --------------------------------- | ----------------------------- |
| `pip install fastapi`             | Package install               |
| `pip uninstall fastapi`           | Package remove                |
| `pip list`                        | Installed packages            |
| `pip show fastapi`                | Package information           |
| `pip freeze`                      | Installed dependency versions |
| `pip install -r requirements.txt` | Requirements install          |
| `pip install --upgrade fastapi`   | Package update                |

Professional tip: সবসময় active environment-এর জন্য `python -m pip` ব্যবহার করার অভ্যাস করো।

## 6. Project structure

এখন আমরা একটি clean project structure তৈরি করব।

```
fastapi-course/
│
├── .venv/
│
├── app/
│   ├── __init__.py
│   └── main.py
│
├── .gitignore
│
└── requirements.txt
```

এখানে:

| File / Folder      | Responsibility                  |
| ------------------ | ------------------------------- |
| `.venv/`           | Python virtual environment      |
| `app/`             | Application source code         |
| `__init__.py`      | Python package marker           |
| `main.py`          | FastAPI application entry point |
| `.gitignore`       | Git-এ কোন files ignore হবে      |
| `requirements.txt` | Project dependencies            |

এখন commands চালাও:

```
mkdir app
touch app/__init__.py
touch app/main.py
touch .gitignore
```

## 7. Create your first professional FastAPI application

`app/main.py` ফাইলে নিচের code লেখো:

```
from fastapi import FastAPIapp = FastAPI(    title="FastAPI Professional Course",    description="Learning FastAPI step by step",    version="1.0.0",)@app.get("/")def home():    return {        "message": "Welcome to FastAPI",        "status": "success",    }@app.get("/health")def health_check():    return {        "status": "healthy",        "service": "FastAPI",    }@app.get("/users/{user_id}")def get_user(user_id: int):    return {        "user_id": user_id,        "name": "Atiar",    }
```

এখানে নতুন করে কয়েকটি বিষয় বুঝে নাও।

`FastAPI()`

এটি FastAPI application instance তৈরি করে।

```
app = FastAPI()
```

`title`

API documentation-এ application-এর নাম দেখাবে।

`description`

API documentation-এ application-এর বিবরণ দেখাবে।

`version`

API-এর version নির্ধারণ করে।

`@app.get("/")`

এটি একটি GET endpoint register করে।

`def home()`

Request এলে এই Python function execute হবে।

`return {}`

Python dictionary return করলে FastAPI সেটিকে JSON response হিসেবে পাঠায়।

## 8. Understanding Uvicorn deeply

এবার একজন backend developer হিসেবে Uvicorn বুঝি।

Uvicorn শুধু একটি command নয়। এটি ASGI server, যা network-level HTTP communication এবং তোমার Python application-এর মধ্যে bridge হিসেবে কাজ করে।

[I Traced a FastAPI Request Byte-by-Byte — What I Found Shocked Me | by Hash Block | Medium](https://images.openai.com/static-rsc-4/E5zr3rHnPqq1WZ4raqtdvjbuAOl2gY31mrhvB5RLv-OSDMzUG-uHTVYlOfaVNMC6Mu-95YVG1k1QALaCIESizK-gJYUJTnsgyVv8DrDchFE_K4IU-GnZfQjza150ueFZfKIwM9uoZ3uWJ39Dkc_ifTpZiSd3p7wxq3nbbR-KtZQ?purpose=inline)

[medium.com](https://medium.com/%40connect.hashblock/i-traced-a-fastapi-request-byte-by-byte-what-i-found-shocked-me-3342f1870a2d?utm_source=chatgpt.com)

### 8.1 Uvicorn installation

যেহেতু আমরা `fastapi[standard]` install করেছি, তাই Uvicorn-ও পাওয়া উচিত।

Verify:

```
uvicorn --version
```

### 8.2 Run FastAPI with Uvicorn

Project root directory থেকে:

```
uvicorn app.main:app --reload
```

এখানে সবচেয়ে গুরুত্বপূর্ণ অংশ:

```
app.main:app
```

এটিকে ভেঙে বুঝি:

| Part   | Meaning                            |
| ------ | ---------------------------------- |
| `app`  | Python package directory           |
| `main` | main.py module                     |
| `:app` | main.py-এর ভিতরের FastAPI instance |

অর্থাৎ:

```
# app/main.pyapp = FastAPI()
```

Uvicorn এই object-টি import করে application চালায়।

### 8.3 Understanding `--reload`

```
uvicorn app.main:app --reload
```

`--reload` development-এর জন্য ব্যবহৃত হয়।

ধরো, তুমি `main.py`-তে পরিবর্তন করলে।

সাধারণত reload-enabled development server পরিবর্তন শনাক্ত করে application process restart করে। তাই প্রতিবার manually server restart করতে হয় না।

Development only

Production-এ `--reload` ব্যবহার করবে না।

### 8.4 Understanding host and port

এবার command:

```
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

এখানে:

| Option     | Meaning                                    |
| ---------- | ------------------------------------------ |
| `--host`   | কোন network interface-এ server listen করবে |
| `--port`   | কোন port-এ server চলবে                     |
| `--reload` | Code change হলে development reload         |

127.0.0.1: শুধু local machine থেকে access করা যায়।

0.0.0.0: সব available network interface-এ listen করে। এটি local network বা container deployment-এ কাজে লাগে। তবে এর অর্থ এই নয় যে firewall বা network configuration ছাড়াই internet থেকে access করা যাবে।

### 8.5 Run on another port

```
uvicorn app.main:app --port 9000 --reload
```

এবার application পাওয়া যাবে:

```
http://127.0.0.1:9000
```

### 8.6 Stop server

Terminal-এ:

```
CTRL + C
```

Server বন্ধ হয়ে যাবে।

## 9. Development server vs Production server

এটি অত্যন্ত গুরুত্বপূর্ণ।

| Feature       | Development               | Production                |
| ------------- | ------------------------- | ------------------------- |
| Purpose       | Coding and debugging      | Real users                |
| Reload        | Enabled                   | Disabled                  |
| Debugging     | Convenient                | Controlled logging        |
| Configuration | Local                     | Environment-based         |
| Security      | Local testing             | Production security       |
| Command       | `fastapi dev app/main.py` | `fastapi run app/main.py` |

FastAPI CLI-এর `dev` এবং `run` commands:

Development:

```
fastapi dev app/main.py
```

Production-oriented mode:

```
fastapi run app/main.py
```

Production deployment-এ worker count, reverse proxy, HTTPS, process management এবং resource limits-ও configure করতে হয়। শুধু `fastapi run` লিখলেই সম্পূর্ণ production infrastructure তৈরি হয়ে যায় না।

For example, Uvicorn-এর worker configuration:

```
uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4
```

এখানে চারটি worker process ব্যবহার করার চেষ্টা করা হবে। Server resource অনুযায়ী worker সংখ্যা নির্ধারণ করতে হয়।

মনে রাখবে, `--reload` এবং `--workers` একসঙ্গে ব্যবহার করা যায় না।

## 10. Understanding requirements.txt

Professional project-এ dependencies সংরক্ষণ করা অত্যন্ত জরুরি।

ধরো, তুমি আজ FastAPI project তৈরি করলে। এক মাস পর অন্য computer-এ project চালাতে চাইলে একই dependencies install করতে হবে।

এজন্য `requirements.txt` ব্যবহার করা হয়।

### Step 1 — Generate requirements

Virtual environment active থাকা অবস্থায়:

```
python -m pip freeze > requirements.txt
```

### Step 2 — View requirements

```
cat requirements.txt
```

উদাহরণ:

```
fastapi==...
uvicorn==...
pydantic==...
```

Versionগুলো তোমার installed environment অনুযায়ী হবে।

### Step 3 — Install dependencies later

অন্য environment-এ:

```
python3 -m venv .venv
source .venv/bin/activate

python -m pip install -r requirements.txt
```

এতে project-এর dependencies install হবে।

Important distinction: `pip freeze` বর্তমান environment-এর installed packages-এর পূর্ণ snapshot তৈরি করে। বড় production project-এ dependency pinning, direct dependencies এবং lock file management আরও carefully করা উচিত।

## 11. Understanding .gitignore

তোমার `.gitignore` ফাইলে লেখো:

```
# Virtual environment
.venv/

# Python cache
__pycache__/
*.py[cod]

# Environment variables
.env

# IDE
.vscode/

# Testing
.pytest_cache/

# Coverage
.coverage
htmlcov/
```

কেন `.venv/` GitHub-এ upload করব না?

কারণ virtual environment-এর মধ্যে অনেক installed files থাকে। এগুলো project source code নয়। অন্য developer `requirements.txt` দিয়ে নিজের environment তৈরি করতে পারবে।

আর `.env` ফাইলে database password, secret key ইত্যাদি থাকতে পারে। তাই সেটিও Git-এ commit করা উচিত নয়।

## 12. Test your application

এবার server চালু করো:

```
uvicorn app.main:app --reload
```

Browser-এ এই URLs পরীক্ষা করো:

| URL                             | Expected result  |
| ------------------------------- | ---------------- |
| `http://127.0.0.1:8000/`        | Welcome message  |
| `http://127.0.0.1:8000/health`  | Healthy status   |
| `http://127.0.0.1:8000/users/1` | User information |
| `http://127.0.0.1:8000/docs`    | Swagger UI       |
| `http://127.0.0.1:8000/redoc`   | ReDoc            |

Terminal থেকেও test করতে পারো:

```
curl http://127.0.0.1:8000/
```

Expected response:

```
{
  "message": "Welcome to FastAPI",
  "status": "success"
}
```

আরেকটি পরীক্ষা:

```
curl http://127.0.0.1:8000/health
```

Expected:

```
{
  "status": "healthy",
  "service": "FastAPI"
}
```

## 13. Common errors and troubleshooting

Experienced developer-দেরও এসব সমস্যায় পড়তে হয়। তাই error বুঝে সমাধান করা শিখবে।

### Error 1: No module named fastapi

```
ModuleNotFoundError: No module named 'fastapi'
```

কারণ: FastAPI active Python environment-এ install করা নেই।

সমাধান:

```
source .venv/bin/activate
python -m pip install "fastapi[standard]"
```

### Error 2: Command uvicorn not found

```
uvicorn: command not found
```

সমাধান:

```
python -m pip install "uvicorn[standard]"
```

তারপর:

```
python -m uvicorn app.main:app --reload
```

### Error 3: Address already in use

```
ERROR: [Errno 98] Address already in use
```

কারণ: Port 8000-এ অন্য process চলছে।

সমাধান:

```
uvicorn app.main:app --port 8001 --reload
```

### Error 4: Could not import module

```
Error loading ASGI app
```

সম্ভাব্য কারণ:

- ভুল directory থেকে command চালাচ্ছ।
- Python module path ভুল।
- FastAPI instance-এর নাম ভুল।

আমাদের structure:

```
fastapi-course/
    app/
        main.py
```

তাই root directory থেকে command:

```
uvicorn app.main:app --reload
```

### Error 5: Externally managed environment

Ubuntu-তে global Python-এ pip install করতে গেলে এই error আসতে পারে।

সমাধান:

```
python3 -m venv .venv
source .venv/bin/activate
python -m pip install "fastapi[standard]"
```

Ubuntu-এর system-managed Python environment force করে modify করার প্রয়োজন নেই।

## 14. FastAPI vs DRF — Environment comparison

তোমার DRF knowledge-এর সঙ্গে মিলিয়ে বিষয়গুলো মনে রাখো।

| Django REST Framework                    | FastAPI                           |
| ---------------------------------------- | --------------------------------- |
| `python -m venv venv`                    | `python -m venv .venv`            |
| `pip install django djangorestframework` | `pip install "fastapi[standard]"` |
| `python manage.py runserver`             | `fastapi dev app/main.py`         |
| Django development server                | Uvicorn development server        |
| `requirements.txt`                       | `requirements.txt`                |
| WSGI / ASGI deployment                   | ASGI deployment                   |

একটি গুরুত্বপূর্ণ বিষয়: Django-ও ASGI deployment support করে। FastAPI-এর সঙ্গে ASGI ব্যবহার করা হয় বলে Django-কে শুধু WSGI framework ভাববে না।

## 15. Practical assignments

Must complete

এবার তোমার হাতে-কলমে কাজ।

Assignment 1 — Environment setup

একটি project তৈরি করো:

```
fastapi-day02/
```

Requirements:

- `.venv` তৈরি করবে।
- Virtual environment activate করবে।
- FastAPI install করবে।
- Uvicorn version check করবে।

Assignment 2 — Application setup

এই structure তৈরি করবে:

```
fastapi-day02/
│
├── .venv/
├── app/
│   ├── __init__.py
│   └── main.py
├── requirements.txt
└── .gitignore
```

Assignment 3 — Create endpoints

তিনটি endpoint তৈরি করবে:

```
GET /
GET /health
GET /developer
```

Expected `/developer` response:

```
{
    "name": "Atiar",
    "role": "Python Backend Developer",
    "framework": "FastAPI"
}
```

Assignment 4 — Server configuration

নিচের command-গুলো নিজে execute করবে:

```
uvicorn app.main:app --reload
```

```
uvicorn app.main:app --port 9000 --reload
```

```
fastapi dev app/main.py
```

তিনটি command-এর মধ্যে পার্থক্য ব্যাখ্যা করবে।

Assignment 5 — Dependency management

```
python -m pip freeze > requirements.txt
```

এরপর নতুন environment তৈরি করে requirements install করে দেখবে।

## 16. Interview questions

1. What is a Python virtual environment?
2. Why should we use a separate virtual environment for each project?
3. What is pip?
4. What is the difference between `pip install` and `pip freeze`?
5. What is Uvicorn?
6. What is the difference between Uvicorn and FastAPI?
7. What does `app.main:app` mean?
8. What is the purpose of `--reload`?
9. What is the difference between development and production servers?
10. Why should `.venv` not be committed to GitHub?
11. What is `requirements.txt`?
12. What happens when you run `uvicorn app.main:app`?

## 17. Knowledge assessment

Lesson 02 quiz

6 questions

1\. What is the purpose of a virtual environment?

Increase internet speed

Isolate project dependencies

Create a database

Compile Python

2\. Which command creates a virtual environment?

python3 -m venv .venv

pip create venv

uvicorn create env

python3 install venv

3\. What is Uvicorn?

Database

Python ORM

ASGI server

Validation library

4\. What does app.main:app mean?

Database connection

Module and application instance

Python package installer

HTTP method

5\. What is --reload used for?

Production scaling

Automatic development reload

Database migration

Authentication

6\. Which file commonly stores Python dependencies?

main.html

database.sql

requirements.txt

config.css

Submit quiz

## 18. Official documentation — Reading materials

এই resources-গুলো আজকের lesson-এর সঙ্গে মিলিয়ে পড়বে।

[FastAPI Logo PNG Vector (SVG) Free Download](https://images.openai.com/static-rsc-4/3234HTtfzpYlSxRStZofhOPAbMcq24eqzXzCmLLM7WIVxLsZgXUEDAHX5FEZ6_pwX4f6_FFhefFmdZIf9HCiPALAISHFx3ad7X1_68DqY8SxTzcwx-svS4XGrPLCDSWT5g-kyGw2JwSjoIP_469N7hdrYI7MqKc-P4NvzXiUa8U?purpose=inline)

FastAPI Official Documentation

- [FastAPI Installation](https://fastapi.tiangolo.com/installation/?utm_source=chatgpt.com)
- [FastAPI CLI](https://fastapi.tiangolo.com/fastapi-cli/?utm_source=chatgpt.com)
- [Uvicorn Documentation](https://www.uvicorn.org/?utm_source=chatgpt.com)
- [Python Virtual Environments](https://docs.python.org/3/library/venv.html?utm_source=chatgpt.com)
- [Pip Documentation](https://pip.pypa.io/en/stable/?utm_source=chatgpt.com)

## 19. Lesson completion checklist

Lesson 02 progress

# 0/11

Python version checked

Created .venv

Activated virtual environment

Installed FastAPI and Uvicorn

Created project folder structure

Created main.py application

Started server using Uvicorn

Tested endpoints using browser and curl

Generated requirements.txt

Completed practical assignments

Completed interview questions and quiz

## Today's 60-minute schedule

| Time      | Activity                         |
| --------- | -------------------------------- |
| 0–15 min  | Virtual environment and Python   |
| 15–25 min | FastAPI installation             |
| 25–40 min | Project structure and coding     |
| 40–50 min | Uvicorn and server configuration |
| 50–55 min | Testing and troubleshooting      |
| 55–60 min | Quiz and revision                |

## Your assignment submission

প্রথমে Ubuntu terminal-এ এই command চালাও:

```
mkdir fastapi-day02
cd fastapi-day02

python3 -m venv .venv
source .venv/bin/activate

python -m pip install "fastapi[standard]"

mkdir app
touch app/__init__.py
touch app/main.py

touch requirements.txt
touch .gitignore
```

তারপর তোমার `main.py` code লিখে server চালাও।

আমার কাছে এই তিনটি জিনিস পাঠাবে:

1. `tree -a -I '.venv|__pycache__'` command-এর output।
2. তোমার সম্পূর্ণ `app/main.py` code।
3. Uvicorn server চালানোর পর terminal output।

আমি তোমার code review করব এবং প্রয়োজন হলে production-level improvements দেখাব।

পরবর্তী Lesson 03: FastAPI Application Structure, ASGI, Application Lifecycle এবং Modular Architecture।

আজকের lesson-এর সবচেয়ে গুরুত্বপূর্ণ শিক্ষা: একজন professional backend developer শুধু API তৈরি করেন না; তিনি development environment, dependency management এবং application execution process-ও সঠিকভাবে বোঝেন।

---
# FastAPI Course — Lesson 03

# Application Structure, ASGI & Modular Architecture

Day 03 / 30

Beginner → Professional

সময়: ১ ঘণ্টা

আজ আমরা FastAPI project কীভাবে professionalভাবে সাজাতে হয়, ASGI কীভাবে কাজ করে এবং একটি বড় application-কে ছোট ছোট module-এ ভাগ করতে হয়—সেগুলো শিখব।

তুমি যেহেতু Django ও Django REST Framework জানো, তাই প্রতিটি গুরুত্বপূর্ণ বিষয় Django-এর সঙ্গে তুলনা করব।

## 1. আজকের Learning Objectives

এই Lesson শেষে তুমি পারবে:

1. FastAPI project-এর folder structure তৈরি করতে।
2. `main.py`, `__init__.py` এবং Python modules বুঝতে।
3. ASGI কী এবং কেন FastAPI ASGI ব্যবহার করে তা ব্যাখ্যা করতে।
4. Uvicorn কীভাবে FastAPI application চালায় বুঝতে।
5. Router ব্যবহার করে application modular করতে।
6. `APIRouter` দিয়ে আলাদা আলাদা API module তৈরি করতে।
7. Django-এর `urls.py`, `views.py` এবং app structure-এর সঙ্গে তুলনা করতে।

## 2. FastAPI Project Structure কেন প্রয়োজন?

ধরো, তুমি একটি E-commerce API তৈরি করবে।

প্রথমে তোমার API-তে থাকবে:

- Products
- Categories
- Users
- Authentication
- Cart
- Orders
- Payments

সব endpoint যদি একটি `main.py` ফাইলে রাখো, তাহলে কিছুদিন পর ফাইলটি অনেক বড় হয়ে যাবে।

Bad structure:

```
fastapi-course/
└── main.py
```

এই ফাইলের মধ্যেই সব product, user, order এবং authentication logic রাখলে maintain করা কঠিন হবে।

Professional modular structure:

```
fastapi-course/
│
├── .venv/
├── app/
│   ├── __init__.py
│   ├── main.py
│   │
│   ├── routers/
│   │   ├── __init__.py
│   │   ├── products.py
│   │   ├── users.py
│   │   └── orders.py
│   │
│   ├── schemas/
│   │   └── __init__.py
│   │
│   ├── models/
│   │   └── __init__.py
│   │
│   ├── services/
│   │   └── __init__.py
│   │
│   └── core/
│       └── __init__.py
│
├── requirements.txt
└── .gitignore
```

এখন প্রতিটি folder-এর দায়িত্ব বুঝি।

| Folder/File | দায়িত্ব                              |
| ----------- | ------------------------------------ |
| `main.py`   | FastAPI application তৈরি ও configure |
| `routers/`  | API endpoints                        |
| `schemas/`  | Pydantic request/response schemas    |
| `models/`   | Database models                      |
| `services/` | Business logic                       |
| `core/`     | Configuration, security ইত্যাদি      |

এটি একটি শেখার উপযোগী modular structure। Project বড় হলে repository, dependencies, database এবং tests-এর জন্য আরও folder যোগ করা যায়।

## 3. Python Module এবং Package

FastAPI বোঝার আগে Python-এর দুটি বিষয় বুঝতে হবে।

Module: একটি Python file-ই একটি module।

উদাহরণ:

```
app/
├── main.py
└── products.py
```

এখানে `main.py` এবং `products.py` দুটি Python module।

Package: সাধারণভাবে একাধিক Python module-কে সংগঠিত করে রাখা directory-কে package বলা হয়।

```
app/
├── __init__.py
├── main.py
└── routers/
    ├── __init__.py
    └── products.py
```

এখানে `app` এবং `routers` package।

`__init__.py` Python-কে directory-টিকে regular package হিসেবে চিনতে সাহায্য করে। আধুনিক Python-এ namespace package-এর কারণে এটি সব ক্ষেত্রে বাধ্যতামূলক নয়, কিন্তু আমাদের project-এ explicitভাবে রাখব।

### Python import কীভাবে কাজ করে?

ধরো `app/routers/products.py` থেকে একটি function import করতে হবে:

```
from app.routers.products import router
```

এখানে:

- `app` = package
- `routers` = sub-package
- `products` = module
- `router` = module-এর variable

## 4. ASGI কী?

আজকের গুরুত্বপূর্ণ বিষয়

ASGI-এর পূর্ণরূপ:

Asynchronous Server Gateway Interface

এটি Python web server এবং Python web application-এর মধ্যে communication standard।

সহজভাবে:

- Browser বা frontend request পাঠায়।
- Web server request গ্রহণ করে।
- ASGI server application-কে request দেয়।
- Application response তৈরি করে।
- Server response client-কে পাঠায়।

FastAPI request lifecycle

Client

Browser / React / Next.js

Uvicorn

ASGI Server — HTTP request গ্রহণ করে

FastAPI Application

Routing, validation, dependencies ও endpoint

Response

JSON / HTTP status code

### ASGI-এর কাজ কী?

ASGI application সাধারণত একটি callable interface অনুসরণ করে:

```
async def application(scope, receive, send):    ...
```

এখানে:

- `scope`: request বা connection সম্পর্কে তথ্য।
- `receive`: incoming event গ্রহণ করে।
- `send`: response বা outgoing event পাঠায়।

FastAPI-এর ভিতরে Starlette এই ASGI interface বাস্তবায়নে গুরুত্বপূর্ণ ভূমিকা রাখে।

### ASGI বনাম WSGI

| বিষয়              | WSGI                             | ASGI                  |
| ----------------- | -------------------------------- | --------------------- |
| মূল ব্যবহার       | Traditional synchronous web apps | Async ও sync web apps |
| Interface         | Synchronous callable             | Asynchronous callable |
| WebSocket         | Standard support নেই             | Support আছে           |
| Example server    | Gunicorn (WSGI workers)          | Uvicorn, Hypercorn    |
| Framework example | Traditional Flask deployment     | FastAPI, Starlette    |

মনে রাখবে: Django-ও ASGI support করে। Django শুধু WSGI framework নয়। Django-তে ASGI deployment-ও করা যায়।

## 5. Uvicorn কীভাবে FastAPI চালায়?

Uvicorn একটি ASGI server। এটি FastAPI application-এর সঙ্গে client-এর যোগাযোগ পরিচালনা করে।

আগের Lesson-এ আমরা এই command ব্যবহার করেছি:

```
uvicorn app.main:app --reload
```

এবার command-টি ভেঙে বুঝি:

| অংশ        | অর্থ                                         |
| ---------- | -------------------------------------------- |
| `uvicorn`  | ASGI server চালু করে                         |
| `app.main` | Python module path                           |
| `:app`     | FastAPI instance-এর নাম                      |
| `--reload` | Code পরিবর্তন হলে development server restart |

উদাহরণ:

```
# app/main.pyfrom fastapi import FastAPIapp = FastAPI()
```

এখানে `app.main:app` বলতে বোঝায়: `app/main.py` module থেকে `app` নামের FastAPI instance load করো।

একটি গুরুত্বপূর্ণ পার্থক্য:

- FastAPI = Web application/framework
- Uvicorn = Application চালানোর ASGI server
- Starlette = FastAPI-এর নিচে থাকা ASGI toolkit/framework
- Pydantic = Data validation ও serialization

## 6. Practical Project তৈরি করি

এখন আমরা একটি modular FastAPI project তৈরি করব।

### Step 1: আগের project directory-তে যাও

যদি Lesson 02-এর project ব্যবহার করো:

```
cd ~/fastapi-course
source .venv/bin/activate
```

যদি project অন্য জায়গায় তৈরি করে থাকো, সেই directory-তে যাবে।

### Step 2: Folder structure তৈরি করো

```
mkdir -p app/routers
touch app/__init__.py
touch app/main.py
touch app/routers/__init__.py
touch app/routers/products.py
touch app/routers/users.py
```

এখন structure হবে:

```
fastapi-course/
├── .venv/
└── app/
    ├── __init__.py
    ├── main.py
    └── routers/
        ├── __init__.py
        ├── products.py
        └── users.py
```

### Step 3: Product Router তৈরি করো

`app/routers/products.py`:

```
from fastapi import APIRouterrouter = APIRouter(    prefix="/products",    tags=["Products"],)@router.get("/")def get_products():    return {        "message": "All products",        "products": [            {                "id": 1,                "name": "Laptop",                "price": 75000,            },            {                "id": 2,                "name": "Keyboard",                "price": 1500,            },        ],    }@router.get("/{product_id}")def get_product(product_id: int):    return {        "product_id": product_id,        "name": "Laptop",        "price": 75000,    }
```

এখানে নতুন বিষয় হলো `APIRouter`।

### APIRouter কী?

`APIRouter` ব্যবহার করে আমরা একটি নির্দিষ্ট resource বা feature-এর endpoints আলাদা module-এ রাখতে পারি।

যেমন:

```
router = APIRouter(    prefix="/products",    tags=["Products"],)
```

- `prefix="/products"`: এই router-এর সব endpoint `/products` দিয়ে শুরু হবে।
- `tags=["Products"]`: Swagger documentation-এ endpoint-গুলো Products group-এ থাকবে।

তাহলে:

```
@router.get("/")
```

এর পূর্ণ URL হবে:

```
GET /products/
```

আর:

```
@router.get("/{product_id}")
```

এর পূর্ণ URL হবে:

```
GET /products/1
```

### Step 4: User Router তৈরি করো

`app/routers/users.py`:

```
from fastapi import APIRouterrouter = APIRouter(    prefix="/users",    tags=["Users"],)@router.get("/")def get_users():    return {        "message": "All users",        "users": [            {                "id": 1,                "name": "Atiar",            },            {                "id": 2,                "name": "Rahim",            },        ],    }@router.get("/{user_id}")def get_user(user_id: int):    return {        "user_id": user_id,        "name": "Atiar",    }
```

এখন users-এর endpoint-গুলো আলাদা module-এ আছে।

### Step 5: Main Application-এ Router Register করো

`app/main.py`:

```
from fastapi import FastAPIfrom app.routers import products, usersapp = FastAPI(    title="My E-commerce API",    description="Learning modular FastAPI architecture",    version="1.0.0",)@app.get("/")def home():    return {        "message": "Welcome to E-commerce API",    }@app.get("/health")def health_check():    return {        "status": "healthy",    }# Register routersapp.include_router(products.router)app.include_router(users.router)
```

এখানে সবচেয়ে গুরুত্বপূর্ণ লাইন:

```
app.include_router(products.router)
```

এর মাধ্যমে Product router-কে মূল FastAPI application-এর সঙ্গে যুক্ত করা হয়েছে।

একইভাবে:

```
app.include_router(users.router)
```

User router-ও যুক্ত হয়েছে।

এখন main.py-তে সব endpoint লিখতে হচ্ছে না। শুধু router register করতে হচ্ছে।

## 7. Application Run এবং Test

Project-এর root directory-তে থাকবে:

```
uvicorn app.main:app --reload
```

অথবা:

```
fastapi dev app/main.py
```

Browser-এ খোলো:

| URL                                | Expected result |
| ---------------------------------- | --------------- |
| `http://127.0.0.1:8000/`           | Welcome message |
| `http://127.0.0.1:8000/health`     | Healthy status  |
| `http://127.0.0.1:8000/products/`  | Product list    |
| `http://127.0.0.1:8000/products/1` | Single product  |
| `http://127.0.0.1:8000/users/`     | User list       |
| `http://127.0.0.1:8000/users/1`    | Single user     |
| `http://127.0.0.1:8000/docs`       | Swagger UI      |

Terminal থেকে পরীক্ষা:

```
curl http://127.0.0.1:8000/products/
```

```
curl http://127.0.0.1:8000/users/1
```

Swagger-এ গিয়ে Products এবং Users নামে আলাদা group দেখতে পাবে।

[python - Description for APIRouter in FastAPI? - Stack Overflow](https://images.openai.com/static-rsc-4/FdPWxnFGyjvVIJFnCDz3zQXa68Ci0AdlAhZmdP6Syd7UwiJ1TVc7fz1nQxqGqV4U_6Huyhsau1iKncj0do1Vk3B8mL1ztlabfQ55QTAIvQm7R_renWcv65wZqqB4oNReoc-UCRxg7h3t3hT0_GJuJMo5X7btsDRBEk9xu53cM1w?purpose=inline)

[stackoverflow.com](https://stackoverflow.com/questions/78543852/description-for-apirouter-in-fastapi?utm_source=chatgpt.com)

## 8. Django REST Framework-এর সঙ্গে তুলনা

তুমি যেহেতু DRF জানো, এই mapping মনে রাখবে:

| Django REST Framework  | FastAPI                                  |
| ---------------------- | ---------------------------------------- |
| `urls.py`              | `APIRouter`                              |
| `views.py`             | Router endpoint functions                |
| `include()`            | `app.include_router()`                   |
| URL namespace/grouping | Router prefix ও tags                     |
| `serializers.py`       | Pydantic schemas                         |
| `models.py`            | SQLAlchemy models (আমাদের শেখার stack-এ) |
| `settings.py`          | Configuration module                     |

DRF-এর উদাহরণ:

```
# urls.pyurlpatterns = [    path("products/", include("products.urls")),]
```

FastAPI-তে:

```
# main.pyapp.include_router(products.router)
```

দুটির উদ্দেশ্য একই ধরনের—application-এর URL routing modular করা। তবে implementation আলাদা।

## 9. Router-এর Advanced Configuration

এখন একটি গুরুত্বপূর্ণ professional pattern দেখি।

ধরো সব product endpoint-এর URL `/api/v1/products/` দিয়ে শুরু হবে।

`main.py`:

```
app.include_router(    products.router,    prefix="/api/v1",)
```

Product router-এর নিজস্ব prefix আগে থেকেই `/products`।

সুতরাং final URL হবে:

```
/api/v1/products/
/api/v1/products/1
```

এভাবে API versioning করা যায়।

আরেকটি বিষয়: `APIRouter`-এ `dependencies`, `responses` এবং `tags`-এর মতো configuration-ও দেওয়া যায়। এগুলো আমরা Dependency Injection ও Security lesson-এ বিস্তারিত শিখব।

## 10. Application Lifecycle — পরিচিতি

একটি application চালু হওয়ার সময় কিছু setup কাজ করতে হয়:

- Database connection তৈরি করা।
- Cache connection প্রস্তুত করা।
- প্রয়োজনীয় resources initialize করা।
- Shutdown-এর সময় resources বন্ধ করা।

FastAPI-তে application lifecycle পরিচালনার জন্য `lifespan` ব্যবহার করা যায়।

এখন একটি ছোট উদাহরণ:

`app/main.py`:

```
from contextlib import asynccontextmanagerfrom fastapi import FastAPI@asynccontextmanagerasync def lifespan(app: FastAPI):    print("Application is starting...")    # Startup work goes here    yield    # Shutdown work goes here    print("Application is shutting down...")app = FastAPI(lifespan=lifespan)@app.get("/")def home():    return {"message": "Hello FastAPI"}
```

এখানে:

- `yield`-এর আগে: startup code।
- `yield`-এর পরে: shutdown code।
- `lifespan=lifespan`: FastAPI application-এ lifecycle handler যুক্ত করা।

এই code-টি আমাদের আগের modular app-এ এখনই বসানোর দরকার নেই। আগে concept বুঝে রাখো। Day 22-এ Middleware ও Lifecycle বিস্তারিত করব।

## 11. Professional Best Practices

একজন backend developer হিসেবে শুরু থেকেই এগুলো অনুসরণ করবে।

1\. `main.py` ছোট রাখবে

`main.py`-তে application configuration এবং router registration থাকবে। Business logic এখানে রাখবে না।

2\. প্রতিটি feature-এর router আলাদা রাখবে

```
routers/
├── products.py
├── users.py
├── orders.py
├── payments.py
└── authentication.py
```

3\. API versioning ব্যবহার করবে

```
/api/v1/products/
/api/v1/users/
/api/v1/orders/
```

4\. Business logic endpoint-এর মধ্যে জমা করবে না

পরবর্তী সময়ে `services/` folder-এ business logic রাখবে।

5\. Circular import এড়িয়ে চলবে

যেমন `products.py` থেকে `main.py` import এবং `main.py` থেকে `products.py` import করলে circular import তৈরি হতে পারে।

Router module-এ `main.py` import করার প্রয়োজন সাধারণত নেই।

## 12. Common Mistakes এবং Troubleshooting

| Error                                              | সম্ভাব্য কারণ                  | সমাধান                             |
| -------------------------------------------------- | ------------------------------ | ---------------------------------- |
| `ModuleNotFoundError: No module named 'app'`       | ভুল working directory          | Project root থেকে command চালাও    |
| `AttributeError: module has no attribute 'router'` | Router variable তৈরি করা হয়নি  | `router = APIRouter()` নিশ্চিত করো |
| `404 Not Found`                                    | Router register করা হয়নি       | `include_router()` যোগ করো         |
| `ImportError`                                      | ভুল import path                | Package/module path পরীক্ষা করো    |
| `Address already in use`                           | Port অন্য process ব্যবহার করছে | অন্য port ব্যবহার করো              |

যদি `app` import সমস্যা হয়, project root-এ গিয়ে চালাও:

```
pwd
ls
python -m uvicorn app.main:app --reload
```

এখানে `pwd` দিয়ে বর্তমান directory এবং `ls` দিয়ে project structure যাচাই করবে।

## 13. Practical Assignment



Homework

&#x20;এখন তোমার কাজ হলো একটি ছোট modular API তৈরি করা।



Project: Mini E-commerce API

Expected structure:

```
fastapi-day03/
├── .venv/
├── app/
│   ├── __init__.py
│   ├── main.py
│   └── routers/
│       ├── __init__.py
│       ├── products.py
│       ├── users.py
│       └── categories.py
├── requirements.txt
└── .gitignore
```

### Task 1 — Product API

`products.py`-তে তৈরি করবে:

- `GET /products/` — সব product দেখাবে।
- `GET /products/{product_id}` — একটি product দেখাবে।
- `GET /products/search/` — product search করবে।

Search endpoint-এর জন্য একটি query parameter ব্যবহার করবে।

উদাহরণ:

```
GET /products/search/?keyword=laptop
```

### Task 2 — User API

`users.py`-তে তৈরি করবে:

- `GET /users/`
- `GET /users/{user_id}`

### Task 3 — Category API

`categories.py`-তে তৈরি করবে:

- `GET /categories/`
- `GET /categories/{category_id}`

### Task 4 — API Versioning

সব router-কে `/api/v1` prefix-এর অধীনে register করবে।

Expected URLs:

```
/api/v1/products/
/api/v1/products/1
/api/v1/products/search/?keyword=laptop

/api/v1/users/
/api/v1/users/1

/api/v1/categories/
/api/v1/categories/1
```

### Task 5 — Swagger Documentation

`/docs` খুলে নিশ্চিত করবে:

- Products
- Users
- Categories

তিনটি আলাদা group দেখাচ্ছে।

## 14. Interview Preparation

এই প্রশ্নগুলো নিজে উত্তর দেওয়ার চেষ্টা করবে।

1. What is ASGI?
2. What is the difference between ASGI and WSGI?
3. What is Uvicorn?
4. Is FastAPI a web server?
5. What is `APIRouter`?
6. Why do we use `app.include_router()`?
7. What is the purpose of `__init__.py`?
8. What is the difference between a Python module and a package?
9. Why should we use modular architecture?
10. What is application lifespan?
11. What is API versioning?
12. Why should business logic not be placed inside `main.py`?

## 15. Quick Quiz

Lesson 03 Quiz

0/5 answered

1\. FastAPI কোন interface ব্যবহার করে?

WSGI

ASGI

CGI

JDBC

2\. Uvicorn কী?

Database

ORM

ASGI server

Python validator

3\. APIRouter-এর প্রধান কাজ কী?

Database তৈরি

Routes modular করা

Password hash করা

Server deploy করা

4\. Router মূল application-এর সঙ্গে যুক্ত করতে কোন method ব্যবহার হয়?

app.register()

app.add()

app.include_router()

app.import()

5\. lifespan function-এ yield-এর আগের অংশ কী?

Shutdown

Startup

Response

Validation

Submit answers

## 16. Lesson Progress

Your progress

# 0%

ASGI এবং WSGI বুঝেছি

Uvicorn-এর কাজ বুঝেছি

Python Module ও Package বুঝেছি

APIRouter দিয়ে Product API তৈরি করেছি

User Router তৈরি করেছি

main.py-তে Router register করেছি

API versioning বুঝেছি

Lifespan-এর ধারণা বুঝেছি

Mini E-commerce API assignment সম্পন্ন করেছি

## 17. Next Lesson — Day 04

# Path Operations & HTTP Methods

পরবর্তী Lesson-এ শিখব:

- Path Operation কী?
- GET, POST, PUT, PATCH, DELETE বিস্তারিত।
- FastAPI endpoint কীভাবে কাজ করে।
- HTTP status codes।
- Path operation decorators।
- একাধিক HTTP method ব্যবহার।
- DRF APIView ও FastAPI endpoint comparison।
- Practical CRUD API তৈরি।

আজকের জন্য তোমার কাজ: Mini E-commerce API তৈরি করে আমাকে নিচের তিনটি জিনিস পাঠাবে:

1. `tree -a -I '.venv|__pycache__'` command-এর output।
2. তোমার `main.py` এবং তিনটি router file-এর code।
3. কোনো error হলে সম্পূর্ণ error message।

আমি তোমার code একজন Backend Developer-এর মতো review করব—architecture, imports, routing, naming এবং best practices যাচাই করে।

----
# FastAPI Course — Lesson 04

# Path Operations & HTTP Methods

Day 04 / 30

Beginner → Professional

সময়: ১ ঘণ্টা

আজ আমরা FastAPI-এর সবচেয়ে গুরুত্বপূর্ণ একটি বিষয় শিখব: Path Operations এবং HTTP Methods।

একজন Backend Developer হিসেবে তোমাকে জানতে হবে:

- Client কীভাবে API request পাঠায়?
- FastAPI কীভাবে request গ্রহণ করে?
- GET, POST, PUT, PATCH, DELETE কখন ব্যবহার করতে হয়?
- একটি endpoint কীভাবে তৈরি হয়?
- HTTP status code কীভাবে return করতে হয়?
- Django REST Framework-এর APIView বা ViewSet-এর সঙ্গে FastAPI কীভাবে আলাদা?

আজকের শেষে আমরা একটি ছোট Product CRUD API তৈরি করব।

## 1. Path Operation কী?

FastAPI-তে নির্দিষ্ট URL এবং HTTP method-এর সঙ্গে যুক্ত function-কে Path Operation বলা হয়।

উদাহরণ:

```
from fastapi import FastAPIapp = FastAPI()@app.get("/products")def get_products():    return {        "message": "All products"    }
```

এখানে:

| Code             | অর্থ                      |
| ---------------- | ------------------------- |
| `@app.get()`     | GET request গ্রহণ করবে    |
| `"/products"`    | API path                  |
| `get_products()` | Endpoint function         |
| `return`         | Client-কে response পাঠাবে |

যখন client এই request পাঠায়:

```
GET /products
```

তখন FastAPI `get_products()` function execute করে।

### Path Operation-এর চারটি গুরুত্বপূর্ণ অংশ

```
@app.get("/products")def get_products():    return {"message": "All products"}
```

1. Decorator: `@app.get()`
2. Path: `/products`
3. Operation function: `get_products()`
4. Response: Dictionary/JSON

মনে রাখবে: FastAPI সাধারণ Python function-কে route-এর সঙ্গে যুক্ত করে API endpoint তৈরি করে।

## 2. HTTP Methods কী?

HTTP Methods দিয়ে client server-কে জানায় সে কী ধরনের operation করতে চায়।

ধরো, তোমার একটি E-commerce application আছে।

তোমার database-এ একটি Product table রয়েছে।

| HTTP Method | কাজ                      | Example             |
| ----------- | ------------------------ | ------------------- |
| GET         | Data পড়া                 | Products দেখা       |
| POST        | নতুন data তৈরি           | নতুন Product        |
| PUT         | সম্পূর্ণ resource update | Product পুরো update |
| PATCH       | আংশিক update             | শুধু price update   |
| DELETE      | Data delete              | Product মুছে ফেলা   |

HTTP Methods — Visual Overview

GET

Read

Product list দেখা

POST

Create

নতুন Product তৈরি

PUT

Replace

সম্পূর্ণ Product update

PATCH

Partial update

শুধু Product price update

DELETE

Delete

Product মুছে ফেলা

### 2.1 GET — Data Read করা

GET request ব্যবহার করা হয় server থেকে data পাওয়ার জন্য।

উদাহরণ:

```
@app.get("/products")def get_products():    return [        {"id": 1, "name": "Laptop"},        {"id": 2, "name": "Keyboard"},    ]
```

Request:

```
GET /products
```

Response:

```
[
  {
    "id": 1,
    "name": "Laptop"
  },
  {
    "id": 2,
    "name": "Keyboard"
  }
]
```

GET request সাধারণত database-এর data পরিবর্তন করে না।

এটিকে HTTP-এর Safe Method বলা হয়।

### 2.2 POST — নতুন Data তৈরি করা

নতুন resource তৈরি করতে POST ব্যবহার করা হয়।

```
@app.post("/products")def create_product():    return {        "message": "Product created",        "product": {            "id": 3,            "name": "Mouse",            "price": 800        }    }
```

Request:

```
POST /products
```

এই endpoint-টি আপাতত fixed response দিচ্ছে। Client-এর পাঠানো data গ্রহণ করা আমরা Lesson 07-এ Pydantic Request Body দিয়ে বিস্তারিত শিখব।

### 2.3 PUT — সম্পূর্ণ Resource Update

ধরো, তোমার Product:

```
{
  "id": 1,
  "name": "Laptop",
  "price": 75000,
  "stock": 10
}
```

তুমি পুরো Product resource update করতে চাও।

```
@app.put("/products/{product_id}")def update_product(product_id: int):    return {        "message": "Product replaced",        "product_id": product_id    }
```

সাধারণত PUT-এ resource-এর সম্পূর্ণ নতুন representation পাঠানো হয়।

### 2.4 PATCH — আংশিক Update

ধরো, শুধু Product-এর price পরিবর্তন করবে।

```
@app.patch("/products/{product_id}")def partial_update_product(product_id: int):    return {        "message": "Product partially updated",        "product_id": product_id    }
```

PATCH ব্যবহার করে resource-এর নির্দিষ্ট অংশ update করা যায়।

### 2.5 DELETE — Resource Delete

```
@app.delete("/products/{product_id}")def delete_product(product_id: int):    return {        "message": "Product deleted",        "product_id": product_id    }
```

Request:

```
DELETE /products/1
```

সাধারণত successful deletion-এর ক্ষেত্রে `204 No Content` status code ব্যবহার করা যায়, যদি response body না পাঠাও।

## 3. HTTP Status Codes

প্রতিটি API response-এর সঙ্গে HTTP status code থাকে। এটি client-কে request-এর ফলাফল জানায়।

| Status | অর্থ                  | কখন ব্যবহার করবে              |
| ------ | --------------------- | ----------------------------- |
| 200    | OK                    | সফল GET বা update             |
| 201    | Created               | নতুন resource তৈরি            |
| 202    | Accepted              | Processing-এর জন্য গ্রহণ      |
| 204    | No Content            | সফল operation, body নেই       |
| 400    | Bad Request           | Invalid request               |
| 401    | Unauthorized          | Authentication প্রয়োজন/ব্যর্থ |
| 403    | Forbidden             | Permission নেই                |
| 404    | Not Found             | Resource পাওয়া যায়নি          |
| 409    | Conflict              | Resource conflict             |
| 422    | Unprocessable Content | Validation error              |
| 500    | Internal Server Error | Server-side unexpected error  |

FastAPI-তে status code সেট করতে পারো:

```
from fastapi import FastAPI, statusapp = FastAPI()@app.post(    "/products",    status_code=status.HTTP_201_CREATED)def create_product():    return {        "message": "Product created successfully"    }
```

এখানে `status.HTTP_201_CREATED` ব্যবহার করা হয়েছে, যাতে code পড়তে সহজ হয়।

## 4. FastAPI-তে HTTP Methods Implement করা

FastAPI-তে প্রতিটি HTTP method-এর জন্য আলাদা decorator রয়েছে।

| Method  | FastAPI decorator |
| ------- | ----------------- |
| GET     | `@app.get()`      |
| POST    | `@app.post()`     |
| PUT     | `@app.put()`      |
| PATCH   | `@app.patch()`    |
| DELETE  | `@app.delete()`   |
| OPTIONS | `@app.options()`  |
| HEAD    | `@app.head()`     |

উদাহরণ:

```
@app.get("/products")def get_products():    pass@app.post("/products")def create_product():    pass@app.put("/products/{product_id}")def update_product(product_id: int):    pass@app.patch("/products/{product_id}")def partial_update_product(product_id: int):    pass@app.delete("/products/{product_id}")def delete_product(product_id: int):    pass
```

এখানে একই `/products` resource-এর জন্য আলাদা HTTP method ব্যবহার করছি।

## 5. Path Operation-এর ভিতরের গুরুত্বপূর্ণ বিষয়

### 5.1 Path

Path হলো URL-এর নির্দিষ্ট অংশ।

```
@app.get("/products/{product_id}")def get_product(product_id: int):    return {"product_id": product_id}
```

এখানে `{product_id}` একটি dynamic path segment।

যখন request হবে:

```
GET /products/10
```

তখন `product_id`-এর value হবে `10`।

### 5.2 Function Name

```
def get_product():    ...
```

এটি endpoint function-এর নাম। তুমি নিজের সুবিধামতো নাম দিতে পারো।

ভালো naming convention:

```
get_products()get_product()create_product()update_product()delete_product()
```

### 5.3 Path Parameter-এর Type

```
@app.get("/products/{product_id}")def get_product(product_id: int):    return {"product_id": product_id}
```

এখানে `int` ব্যবহার করায় FastAPI path parameter validate করবে।

Valid request:

```
GET /products/10
```

Invalid request:

```
GET /products/abc
```

দ্বিতীয় ক্ষেত্রে FastAPI `422 Unprocessable Content` response দেবে।

### 5.4 একই Path-এ একাধিক HTTP Method

```
@app.get("/products")def get_products():    return {"message": "Get products"}@app.post("/products")def create_product():    return {"message": "Create product"}
```

দুটি endpoint-এর path একই, কিন্তু HTTP method আলাদা।

তাই:

```
GET /products
```

এবং

```
POST /products
```

দুটি আলাদা operation হিসেবে কাজ করবে।

## 6. Practical Project: Product CRUD API

এবার আমরা একটি ছোট Product CRUD API তৈরি করব।

আজকের শেখার সুবিধার জন্য database ব্যবহার করব না। Python dictionary-তে temporary data রাখব।



Learning example

&#x20;এই data server restart হলে হারিয়ে যাবে। Production project-এ PostgreSQL বা অন্য database ব্যবহার করতে হবে।



### Step 1: Project structure

আগের Lesson 03-এর project ব্যবহার করো।

```
fastapi-course/
├── .venv/
└── app/
    ├── __init__.py
    ├── main.py
    └── routers/
        ├── __init__.py
        └── products.py
```

### Step 2: Product Router

`app/routers/products.py` ফাইলে লিখবে:

```
from fastapi import APIRouter, HTTPException, Response, statusrouter = APIRouter(    prefix="/products",    tags=["Products"],)# Temporary in-memory dataproducts = {    1: {        "id": 1,        "name": "Laptop",        "price": 75000.0,        "stock": 10,    },    2: {        "id": 2,        "name": "Keyboard",        "price": 1500.0,        "stock": 20,    },}# GET: All products@router.get("/")def get_products():    return list(products.values())# GET: Single product@router.get("/{product_id}")def get_product(product_id: int):    product = products.get(product_id)    if product is None:
```

এই code-এ নতুন বিষয়:

- `HTTPException`: Error response তৈরি করে।
- `status.HTTP_201_CREATED`: HTTP status code নির্ধারণ করে।
- `Response`: সরাসরি HTTP response তৈরি করে।
- `products.get()`: Dictionary থেকে product খোঁজে।
- `del products[product_id]`: Product delete করে।
- `str | None`: Parameter-টি string অথবা `None` হতে পারে।

আরেকটি বিষয়: এখানে `name`, `price`, `stock` সাধারণ scalar parameter, তাই FastAPI এগুলো query parameter হিসেবে গ্রহণ করছে। এখনো আমরা JSON request body ব্যবহার করিনি। সেটি Day 07-এর মূল বিষয়।

### Step 3: Main Application

`app/main.py`:

```
from fastapi import FastAPIfrom app.routers import productsapp = FastAPI(    title="FastAPI E-commerce API",    description="Product CRUD API",    version="1.0.0",)app.include_router(    products.router,    prefix="/api/v1",)@app.get("/")def home():    return {        "message": "Welcome to FastAPI",    }@app.get("/health")def health_check():    return {        "status": "healthy",    }
```

### Step 4: Server চালু করো

```
source .venv/bin/activate
uvicorn app.main:app --reload
```

Swagger খুলবে:

`http://127.0.0.1:8000/docs`

[App using FastAPI, SQLModel, and Docker | Medium](https://images.openai.com/static-rsc-4/NSdxoZRTDtY-ZtV44OjCa3XqXLf7DIIQyrej_e-8Gf6qzmJDuKd5IvQxxD3D4IXr6bEc3BibSWma8CPuOYGrVkDW14br5Ae0kcR8nLXVicuez67KzQ2v37Ikls7nyxzeVr6dA7Wt8QLJnp_2eeOLYbO0jkj4hsnbdH7ck4FkO7k?purpose=inline)

[medium.com](https://medium.com/%40japheth.yates/webapp-essentials-a-simple-app-using-fastapi-sqlmodel-and-docker-242cb7a85552?utm_source=chatgpt.com)

## 7. CRUD API Test করো

এখন Swagger অথবা Terminal থেকে নিচের request-গুলো পরীক্ষা করো।

### Test 1 — GET All Products

```
curl http://127.0.0.1:8000/api/v1/products/
```

Expected response:

```
[
  {
    "id": 1,
    "name": "Laptop",
    "price": 75000.0,
    "stock": 10
  },
  {
    "id": 2,
    "name": "Keyboard",
    "price": 1500.0,
    "stock": 20
  }
]
```

### Test 2 — GET Single Product

```
curl http://127.0.0.1:8000/api/v1/products/1
```

Product ID `1` পাওয়া গেলে Laptop দেখাবে।

Product ID `99` দিলে:

```
{
  "detail": "Product not found"
}
```

Status code হবে `404`।

### Test 3 — POST Create Product

```
curl -X POST \
"http://127.0.0.1:8000/api/v1/products/?name=Mouse&price=800&stock=15"
```

Expected status: `201 Created`।

### Test 4 — PUT Full Update

```
curl -X PUT \
"http://127.0.0.1:8000/api/v1/products/1?name=Gaming%20Laptop&price=90000&stock=5"
```

এতে Product 1-এর সব field নতুন value দিয়ে replace হবে।

### Test 5 — PATCH Partial Update

```
curl -X PATCH \
"http://127.0.0.1:8000/api/v1/products/1?price=85000"
```

এতে শুধু price পরিবর্তন হবে। Name ও stock অপরিবর্তিত থাকবে।

### Test 6 — DELETE Product

```
curl -i -X DELETE \
"http://127.0.0.1:8000/api/v1/products/2"
```

Expected status:

```
HTTP/1.1 204 No Content
```

এখানে response body থাকবে না।

## 8. PUT বনাম PATCH — Interview-এর গুরুত্বপূর্ণ প্রশ্ন

অনেক beginner PUT এবং PATCH-কে একই মনে করে। কিন্তু এদের মধ্যে পার্থক্য আছে।

ধরো, database-এ একটি product আছে:

```
{
  "id": 1,
  "name": "Laptop",
  "price": 75000,
  "stock": 10
}
```

PUT request:

```
{
  "name": "Gaming Laptop",
  "price": 90000,
  "stock": 5
}
```

সম্পূর্ণ resource-এর representation update করা হচ্ছে।

PATCH request:

```
{
  "price": 85000
}
```

শুধু নির্দিষ্ট field update করা হচ্ছে।

| বিষয়       | PUT                             | PATCH                           |
| ---------- | ------------------------------- | ------------------------------- |
| উদ্দেশ্য   | সম্পূর্ণ update/replace         | Partial update                  |
| সব field   | সাধারণত সম্পূর্ণ representation | শুধু পরিবর্তন করা field         |
| Idempotent | হ্যাঁ, সাধারণত                  | Implementation অনুযায়ী হতে পারে |
| Example    | Product পুরো update             | শুধু price update               |

### Idempotency কী?

একই request একাধিকবার পাঠালে final server state একই থাকলে তাকে Idempotent বলা হয়।

উদাহরণ:

```
PUT /products/1
```

একই data দিয়ে ৫ বার request পাঠালেও resource-এর final state একই থাকবে।

DELETE-ও HTTP semantics অনুযায়ী idempotent। প্রথম request resource delete করবে, পরবর্তী request-গুলো resource-কে deleted অবস্থাতেই রাখবে—যদিও server `404` দিতে পারে।

GET-ও Safe এবং Idempotent। POST সাধারণত Safe বা Idempotent নয়।

## 9. FastAPI Request Lifecycle — আজকের Endpoint-এর ভিতরে কী ঘটে?

ধরো, frontend থেকে request পাঠানো হলো:

```
GET /api/v1/products/1
```

FastAPI-এর কাজের ধাপ:

1. Request গ্রহণ

   Uvicorn HTTP request গ্রহণ করে।
2. Route matching

   FastAPI `/api/v1/products/{product_id}` route খুঁজে পায়।
3. Parameter validation

   `product_id`-কে integer হিসেবে validate করে।
4. Endpoint execution

   `get_product()` function চালায়।
5. Response generation

   Dictionary-কে JSON response-এ রূপান্তর করে।
6. Client response

   HTTP status code ও JSON client-কে পাঠায়।

এই lifecycle বুঝলে FastAPI debugging অনেক সহজ হবে।

## 10. Common Mistakes

| ভুল                                | কেন সমস্যা                            | কী করবে                  |
| ---------------------------------- | ------------------------------------- | ------------------------ |
| GET দিয়ে data create করা           | HTTP semantics ভুল                    | POST ব্যবহার             |
| POST দিয়ে data read করা            | অপ্রয়োজনীয় side effect                | GET ব্যবহার              |
| PUT-এ partial update করা           | Full replacement semantics ভাঙতে পারে | PATCH ব্যবহার            |
| সবসময় status 200 দেওয়া             | Client ভুল success status পেতে পারে   | সঠিক status code ব্যবহার |
| Resource না পেলে `None` return করা | অস্পষ্ট response                      | `HTTPException(404)`     |
| সব endpoint `main.py`-তে রাখা      | Maintainability কমে                   | `APIRouter` ব্যবহার      |

আরেকটি গুরুত্বপূর্ণ বিষয়: আজকের CRUD example-এ Python dictionary ব্যবহার করেছি। একাধিক worker/process চালালে প্রত্যেক process-এর dictionary আলাদা হতে পারে। তাই এটি বাস্তব database-এর বিকল্প নয়।

## 11. DRF বনাম FastAPI — একই CRUD ধারণা

Django REST Framework-এ তুমি হয়তো এমন code দেখেছ:

```
from rest_framework.views import APIViewfrom rest_framework.response import Responseclass ProductListView(APIView):    def get(self, request):        return Response({            "message": "Product list"        })    def post(self, request):        return Response({            "message": "Product created"        })
```

FastAPI-তে একই ধরনের কাজ:

```
from fastapi import FastAPIapp = FastAPI()@app.get("/products")def get_products():    return {"message": "Product list"}@app.post("/products")def create_product():    return {"message": "Product created"}
```

মূল পার্থক্য:

- DRF-এ `APIView` class-based approach ব্যবহার করা যায়।
- FastAPI-তে decorator ও Python function দিয়ে সরাসরি endpoint তৈরি করা যায়।
- DRF-এর মতো FastAPI-তেও class-based organization সম্ভব, কিন্তু সাধারণ pattern হলো router ও function-based path operations।
- দুটো framework-ই validation, authentication এবং database integration সমর্থন করে।

## 12. Interview Questions

নিজে উত্তর দেওয়ার চেষ্টা করবে:

1. What is a Path Operation in FastAPI?
2. What is the difference between a path and a query parameter?
3. What is the difference between GET and POST?
4. What is the difference between PUT and PATCH?
5. What does idempotent mean?
6. Which HTTP methods are safe?
7. What is the purpose of `status_code`?
8. What is HTTP 201?
9. When should we return HTTP 204?
10. What happens when a path parameter expects `int` but receives a string?
11. What is the difference between HTTP 401 and 403?
12. Why should GET requests not modify database resources?

## 13. Practical Assignment — Day 04

Required Homework

তোমার Mini E-commerce API-তে এবার নিচের feature যোগ করবে।

Task 1 — Product CRUD

- GET all products
- GET single product
- POST create product
- PUT full update
- PATCH partial update
- DELETE product

Task 2 — Category API

একটি নতুন `categories.py` তৈরি করবে:

```
GET    /api/v1/categories/
GET    /api/v1/categories/{category_id}
POST   /api/v1/categories/
DELETE /api/v1/categories/{category_id}
```

Task 3 — Error Handling

- Product না থাকলে `404`।
- Category না থাকলে `404`।
- Create সফল হলে `201`।
- Delete সফল হলে `204`।

Task 4 — API Testing

Swagger UI ব্যবহার করে সব endpoint পরীক্ষা করবে। প্রতিটি request-এর method, URL, status code এবং response যাচাই করবে।

## 14. Quick Quiz

Knowledge Check

0/6 answered

1\. নতুন resource তৈরি করতে কোন HTTP method ব্যবহার করা হয়?

GET

POST

PATCH

DELETE

2\. শুধু একটি field update করার জন্য কোন method উপযুক্ত?

GET

POST

PUT

PATCH

3\. নতুন resource সফলভাবে তৈরি হলে কোন status code উপযুক্ত?

200

201

204

404

4\. Product পাওয়া না গেলে কোন status code ব্যবহার করবে?

201

204

404

500

5\. কোন method Safe এবং Idempotent?

GET

POST

PATCH

শুধু POST

6\. আজকের CRUD example-এ data কোথায় রাখা হয়েছে?

PostgreSQL

Redis

Python dictionary

MongoDB

Submit quiz

## 15. Lesson Progress

Day 04 Progress

# 0%

Path Operation বুঝেছি

GET এবং POST বুঝেছি

PUT এবং PATCH-এর পার্থক্য বুঝেছি

DELETE এবং HTTP 204 বুঝেছি

HTTP Status Codes বুঝেছি

Product CRUD API তৈরি করেছি

Category API তৈরি করেছি

Swagger দিয়ে API পরীক্ষা করেছি

Assignment সম্পন্ন করেছি

## 16. Next Lesson — Day 05

# Path Parameters & Query Parameters

পরবর্তী Lesson-এ শিখব:

- Path Parameter কী?
- Query Parameter কী?
- কখন Path Parameter ব্যবহার করবে?
- কখন Query Parameter ব্যবহার করবে?
- Optional ও Required parameters।
- Default values।
- Type conversion ও validation।
- Filtering, searching, sorting, pagination।
- DRF `request.query_params` বনাম FastAPI query parameters।

আজকের assignment শেষ হলে তোমার `products.py`, `categories.py` এবং `main.py` পাঠাবে। আমি code review করে ভুলগুলো ঠিক করে দেব এবং production-level improvement দেখাব।

----
# FastAPI Course — Lesson 05

# Path Parameters & Query Parameters

Day 05 / 30

Beginner → Professional

সময়: ১ ঘণ্টা

আজ আমরা FastAPI-এর দুটি অত্যন্ত গুরুত্বপূর্ণ বিষয় শিখব:

1. Path Parameters
2. Query Parameters

এগুলো ভালোভাবে বুঝতে পারলে তুমি E-commerce API-তে product details, filtering, searching, sorting এবং pagination তৈরি করতে পারবে।

তোমার Django REST Framework-এর অভিজ্ঞতার সঙ্গে তুলনা করে প্রতিটি বিষয় ব্যাখ্যা করব।

## 1. URL-এর Structure বুঝি

প্রথমে একটি URL দেখি:

```
https://example.com/api/v1/products/10?category=electronics&limit=20
```

এখানে URL-এর বিভিন্ন অংশ রয়েছে:

URL breakdown

BASE URL

\*\*https\://example.com\*\*

PATH

/api/v1/products/10

QUERY STRING

?category=electronics&limit=20

| অংশ             | Value                  |
| --------------- | ---------------------- |
| Base URL        | `https://example.com`  |
| Path            | `/api/v1/products/10`  |
| Path parameter  | `10`                   |
| Query parameter | `category=electronics` |
| Query parameter | `limit=20`             |

এখন বুঝি Path Parameter এবং Query Parameter কী।

## 2. Path Parameters কী?

Path Parameter হলো URL path-এর মধ্যে থাকা dynamic value।

উদাহরণ:

```
GET /products/10
```

এখানে `10` হলো Product ID।

FastAPI-তে:

```
from fastapi import FastAPI

app = FastAPI()


@app.get("/products/{product_id}")
def get_product(product_id: int):
    return {
        "product_id": product_id,
        "name": "Laptop",
    }
```

এখানে:

- `/products/{product_id}` হলো dynamic path।
- `{product_id}` হলো Path Parameter।
- `product_id: int` হলো Python type annotation।

Request:

```
GET /products/10
```

Response:

```
{
  "product_id": 10,
  "name": "Laptop"
}
```

### Path Parameter কীভাবে কাজ করে?

ধাপে ধাপে:

1. Client `/products/10` request পাঠায়।
2. FastAPI route matching করে।
3. `{product_id}`-এর জায়গায় `10` পায়।
4. `int` type অনুযায়ী value validate করে।
5. `get_product()` function execute করে।
6. JSON response পাঠায়।

### একাধিক Path Parameter

একটি URL-এ একাধিক Path Parameter থাকতে পারে।

```
@app.get("/categories/{category_id}/products/{product_id}")
def get_category_product(
    category_id: int,
    product_id: int,
):
    return {
        "category_id": category_id,
        "product_id": product_id,
    }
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

এখানে:

- `category_id = 5`
- `product_id = 20`

### Path Parameter-এর Type Validation

FastAPI Python type annotation দেখে parameter validate করে।

```
@app.get("/users/{user_id}")
def get_user(user_id: int):
    return {"user_id": user_id}
```

Valid request:

```
/users/10
```

Invalid request:

```
/users/abc
```

Invalid request-এ FastAPI `422 Unprocessable Content` response দেবে।

মনে রাখবে: Path Parameter সাধারণত কোনো নির্দিষ্ট resource identify করতে ব্যবহার করা হয়।

উদাহরণ:

```
/products/10
/users/5
/orders/100
/categories/3
```

## 3. Query Parameters কী?

Query Parameter হলো URL-এর `?` চিহ্নের পরে থাকা key-value pair।

উদাহরণ:

```
GET /products?category=electronics&limit=10
```

এখানে:

- `category=electronics`
- `limit=10`

দুটি Query Parameter।

FastAPI code:

```
@app.get("/products")
def get_products(
    category: str,
    limit: int,
):
    return {
        "category": category,
        "limit": limit,
    }
```

Request:

```
GET /products?category=electronics&limit=10
```

Response:

```
{
  "category": "electronics",
  "limit": 10
}
```

এখানে FastAPI স্বয়ংক্রিয়ভাবে:

- `category`-কে string হিসেবে নেয়।
- `limit`-কে integer হিসেবে নেয়।

### Query Parameter-এর Syntax

```
/path?key1=value1&key2=value2&key3=value3
```

উদাহরণ:

```
/products?category=electronics&min_price=1000&max_price=50000
```

এখানে তিনটি Query Parameter রয়েছে।

## 4. Required বনাম Optional Query Parameters

এটি খুব গুরুত্বপূর্ণ।

### 4.1 Required Query Parameter

```
@app.get("/products")
def get_products(category: str):
    return {"category": category}
```

এখানে `category` দেওয়া বাধ্যতামূলক।

Valid:

```
/products?category=electronics
```

Invalid:

```
/products
```

দ্বিতীয় request-এ FastAPI validation error দেবে।

### 4.2 Optional Query Parameter

Python-এর default value ব্যবহার করলে Query Parameter optional হয়।

```
@app.get("/products")
def get_products(category: str | None = None):
    return {
        "category": category,
    }
```

এখন দুইভাবেই request পাঠাতে পারবে:

```
/products
```

```
/products?category=electronics
```

প্রথম request-এ:

```
{
  "category": null
}
```

দ্বিতীয় request-এ:

```
{
  "category": "electronics"
}
```

### 4.3 Default Value

```
@app.get("/products")
def get_products(limit: int = 10):
    return {
        "limit": limit,
    }
```

এখন:

```
/products
```

Response:

```
{
  "limit": 10
}
```

আর:

```
/products?limit=50
```

Response:

```
{
  "limit": 50
}
```

এখানে `10` হলো default value।

## 5. Path Parameter বনাম Query Parameter

এই পার্থক্যটি অবশ্যই মনে রাখতে হবে।

| বিষয়           | Path Parameter           | Query Parameter               |
| -------------- | ------------------------ | ----------------------------- |
| অবস্থান        | URL path-এর মধ্যে        | `?`-এর পরে                    |
| উদ্দেশ্য       | Resource identify        | Filter বা control             |
| সাধারণ ব্যবহার | Product ID               | Search, filter, sort          |
| Example        | `/products/10`           | `/products?limit=10`          |
| Required       | Path-এর অংশ হলে required | Required বা optional হতে পারে |

### কোনটি কখন ব্যবহার করবে?

Path Parameter ব্যবহার করবে:

```
/products/10
/users/5
/orders/100
```

কারণ এখানে নির্দিষ্ট resource identify করা হচ্ছে।

Query Parameter ব্যবহার করবে:

```
/products?category=electronics
/products?search=laptop
/products?sort=price
/products?page=2&limit=10
```

কারণ এখানে collection-এর data filter বা control করা হচ্ছে।

সহজ নিয়ম

Path = কোন resource?

Example: `/products/10` → Product 10

Query = কীভাবে data চাই?

Example: `/products?limit=10` → সর্বোচ্চ ১০টি product

## 6. Query Parameters-এর Validation

FastAPI-তে `Query()` ব্যবহার করে Query Parameter-এর validation এবং metadata নির্ধারণ করা যায়।

প্রথমে import করো:

```
from fastapi import FastAPI, Query

app = FastAPI()
```

### 6.1 Minimum এবং Maximum Length

ধরো, product search-এর keyword কমপক্ষে ২ অক্ষরের হতে হবে।

```
@app.get("/products/search")
def search_products(
    keyword: str = Query(min_length=2, max_length=50)
):
    return {
        "keyword": keyword,
    }
```

Valid:

```
/products/search?keyword=phone
```

Invalid:

```
/products/search?keyword=a
```

FastAPI নিজেই validation error দেবে।

### 6.2 Numeric Validation

ধরো, `limit` অবশ্যই ১ থেকে ১০০-এর মধ্যে হতে হবে।

```
@app.get("/products")
def get_products(
    limit: int = Query(default=10, ge=1, le=100)
):
    return {
        "limit": limit,
    }
```

এখানে:

- `default=10` → default value।
- `ge=1` → Greater than or Equal to 1।
- `le=100` → Less than or Equal to 100।

Valid:

```
/products?limit=50
```

Invalid:

```
/products?limit=200
```

### 6.3 Query Parameter-এর Description

Swagger documentation আরও পরিষ্কার করতে `description` ব্যবহার করতে পারো।

```
@app.get("/products")
def get_products(
    limit: int = Query(
        default=10,
        ge=1,
        le=100,
        description="Maximum number of products to return",
    )
):
    return {"limit": limit}
```

এতে Swagger UI-তে parameter-এর description দেখাবে।

### 6.4 Alias ব্যবহার

কখনো API-তে parameter-এর নাম এবং Python variable-এর নাম আলাদা রাখতে হয়।

```
@app.get("/products")
def get_products(
    product_name: str = Query(alias="product-name")
):
    return {
        "product_name": product_name,
    }
```

Request:

```
/products?product-name=laptop
```

এখানে URL-এ `product-name` ব্যবহার করলেও Python code-এ `product_name` ব্যবহার করা হচ্ছে।

## 7. একাধিক Query Parameter একসঙ্গে ব্যবহার

বাস্তব E-commerce API-তে অনেক সময় একসঙ্গে filtering প্রয়োজন হয়।

ধরো:

```
/products?category=electronics&min_price=1000&max_price=50000&limit=10
```

FastAPI code:

```
@app.get("/products")
def get_products(
    category: str | None = None,
    min_price: float | None = None,
    max_price: float | None = None,
    limit: int = Query(default=10, ge=1, le=100),
):
    return {
        "category": category,
        "min_price": min_price,
        "max_price": max_price,
        "limit": limit,
    }
```

Response:

```
{
  "category": "electronics",
  "min_price": 1000,
  "max_price": 50000,
  "limit": 10
}
```

এখানে প্রতিটি parameter স্বাধীনভাবে optional বা required হতে পারে।

## 8. Boolean Query Parameter

Boolean Query Parameter ব্যবহার করে কোনো filter চালু বা বন্ধ করতে পারো।

```
@app.get("/products")
def get_products(
    is_available: bool = True,
):
    return {
        "is_available": is_available,
    }
```

Request:

```
/products?is_available=false
```

Response:

```
{
  "is_available": false
}
```

FastAPI সাধারণত `true`, `false`, `1`, `0`-এর মতো boolean representation বুঝতে পারে।

আরও একটি বাস্তব উদাহরণ:

```
@app.get("/products")
def get_products(
    featured: bool | None = None,
):
    return {
        "featured": featured,
    }
```

এখন `featured=true` দিলে featured product filter করা যাবে।

## 9. Multiple Query Values

কখনো একই parameter-এর একাধিক value পাঠাতে হয়।

উদাহরণ:

```
/products?category=electronics&category=computers
```

FastAPI-তে:

```
from typing import Annotated
from fastapi import Query


@app.get("/products")
def get_products(
    category: Annotated[list[str] | None, Query()] = None,
):
    return {
        "categories": category,
    }
```

Response:

```
{
  "categories": [
    "electronics",
    "computers"
  ]
}
```

এখানে `list[str]` ব্যবহার করা হয়েছে, কারণ একই query key থেকে একাধিক value গ্রহণ করতে হবে।

গুরুত্বপূর্ণ: `Query()` দিয়ে FastAPI-কে জানানো হচ্ছে যে এই list একটি Query Parameter, request body নয়।

## 10. Path Parameter-এর Advanced Validation

Query Parameter-এর মতো Path Parameter-ও validate করা যায়।

এবার `Path()` ব্যবহার করব।

```
from typing import Annotated

from fastapi import FastAPI, Path

app = FastAPI()


@app.get("/products/{product_id}")
def get_product(
    product_id: Annotated[int, Path(ge=1)]
):
    return {
        "product_id": product_id,
    }
```

এখানে:

```
Path(ge=1)
```

অর্থাৎ Product ID অবশ্যই ১ বা তার বেশি হতে হবে।

Valid:

```
/products/10
```

Invalid:

```
/products/0
```

এতে validation error আসবে।

### Query() বনাম Path()

| বিষয়       | Query()                    | Path()                  |
| ---------- | -------------------------- | ----------------------- |
| কাজ        | Query Parameter validate   | Path Parameter validate |
| Example    | `limit: int = Query(10)`   | `id: int = Path(ge=1)`  |
| Validation | Length, range, description | Range, description      |
| URL        | `?limit=10`                | `/products/10`          |

## 11. Practical Project — Product Filtering, Searching, Sorting & Pagination

এবার আমরা আগের Lesson 04-এর Product CRUD API-কে উন্নত করব।

আজকের সবচেয়ে গুরুত্বপূর্ণ practical কাজ এটি।

### Step 1: Project Structure

```
fastapi-course/
├── .venv/
└── app/
    ├── __init__.py
    ├── main.py
    └── routers/
        ├── __init__.py
        └── products.py
```

### Step 2: Product Data এবং Endpoint

`app/routers/products.py`:

```
from typing import Annotated

from fastapi import APIRouter, HTTPException, Query

router = APIRouter(
    prefix="/products",
    tags=["Products"],
)


products = [
    {
        "id": 1,
        "name": "Laptop",
        "category": "electronics",
        "price": 75000,
        "stock": 10,
        "featured": True,
    },
    {
        "id": 2,
        "name": "Keyboard",
        "category": "accessories",
        "price": 1500,
        "stock": 20,
        "featured": False,
    },
    {
        "id": 3,
        "name": "Mouse",
        "category": "accessories",
        "price": 800,
        "stock": 30,
        "featured": True,
    },
    {
        "id": 4,
        "name": "Monitor",
        "category": "electronics",
        "price": 25000,
        "stock": 8,
        "featured": True,
    },
    {
        "id": 5,
        "name": "Headphone",
        "category": "audio",
        "price": 3500,
        "stock": 15,
        "featured": False,
    },
]


# IMPORTANT: Static route before /{product_id}
@router.get("/search")
def search_products(
    keyword: Annotated[str, Query(min_length=2)],
):
    result = [
        product
        for product in products
        if keyword.lower() in product["name"].lower()
    ]

    return {
        "keyword": keyword,
        "count": len(result),
        "results": result,
    }


@router.get("/")
def get_products(
    category: str | None = None,
    min_price: float | None = Query(default=None, ge=0),
    max_price: float | None = Query(default=None, ge=0),
    featured: bool | None = None,
    sort_by: str = Query(default="id"),
    order: str = Query(default="asc"),
    page: int = Query(default=1, ge=1),
    limit: int = Query(default=10, ge=1, le=100),
):
    result = products.copy()

    # Category filtering
    if category is not None:
        result = [
            p for p in result
            if p["category"].lower() == category.lower()
        ]

    # Minimum price filtering
    if min_price is not None:
        result = [
            p for p in result
            if p["price"] >= min_price
        ]

    # Maximum price filtering
    if max_price is not None:
        result = [
            p for p in result
            if p["price"] <= max_price
        ]

    # Featured filtering
    if featured is not None:
        result = [
            p for p in result
            if p["featured"] == featured
        ]

    # Sorting
    allowed_sort_fields = {
        "id",
        "name",
        "price",
        "stock",
    }

    if sort_by not in allowed_sort_fields:
        raise HTTPException(
            status_code=400,
            detail="Invalid sort_by field",
        )

    if order not in {"asc", "desc"}:
        raise HTTPException(
            status_code=400,
            detail="Order must be asc or desc",
        )

    result.sort(
        key=lambda p: p[sort_by],
        reverse=(order == "desc"),
    )

    # Pagination
    total = len(result)

    start = (page - 1) * limit
    end = start + limit

    paginated_result = result[start:end]

    return {
        "total": total,
        "page": page,
        "limit": limit,
        "total_pages": (total + limit - 1) // limit,
        "results": paginated_result,
    }


# Dynamic route comes after /search
@router.get("/{product_id}")
def get_product(product_id: int):
    for product in products:
        if product["id"] == product_id:
            return product

    raise HTTPException(
        status_code=404,
        detail="Product not found",
    )
```

### Step 3: Main Application

`app/main.py`:

```
from fastapi import FastAPI

from app.routers import products

app = FastAPI(
    title="E-commerce Product API",
    version="1.0.0",
)

app.include_router(
    products.router,
    prefix="/api/v1",
)


@app.get("/")
def home():
    return {
        "message": "Welcome to E-commerce API"
    }
```

### Step 4: Run Server

```
uvicorn app.main:app --reload
```

Swagger:

```
http://127.0.0.1:8000/docs
```

### Step 3: API Testing

এখন browser বা Swagger থেকে নিচের request-গুলো পরীক্ষা করো।

Test 1 — সব Product

```
GET /api/v1/products/
```

Test 2 — Category Filter

```
GET /api/v1/products/?category=electronics
```

শুধু electronics category-এর product আসবে।

Test 3 — Price Range

```
GET /api/v1/products/?min_price=1000&max_price=30000
```

১০০০ থেকে ৩০০০০-এর মধ্যে price থাকা product আসবে।

Test 4 — Featured Product

```
GET /api/v1/products/?featured=true
```

শুধু featured product আসবে।

Test 5 — Sorting

```
GET /api/v1/products/?sort_by=price&order=asc
```

কম price থেকে বেশি price অনুযায়ী সাজাবে।

Descending:

```
GET /api/v1/products/?sort_by=price&order=desc
```

Test 6 — Pagination

```
GET /api/v1/products/?page=1&limit=2
```

পরের page:

```
GET /api/v1/products/?page=2&limit=2
```

Test 7 — Search

```
GET /api/v1/products/search?keyword=lap
```

Laptop-এর matching result আসবে।

Test 8 — Combined Filtering

```
GET /api/v1/products/?category=electronics&min_price=10000&sort_by=price&order=desc&page=1&limit=5
```

এখানে একসঙ্গে category filtering, minimum price, sorting এবং pagination হচ্ছে।

### Step 4: Expected Pagination Response

ধরো request:

```
GET /api/v1/products/?page=1&limit=2
```

Response-এর structure হবে:

```
{
  "total": 5,
  "page": 1,
  "limit": 2,
  "total_pages": 3,
  "results": [
    {
      "id": 1,
      "name": "Laptop",
      "category": "electronics",
      "price": 75000,
      "stock": 10,
      "featured": true
    },
    {
      "id": 2,
      "name": "Keyboard",
      "category": "accessories",
      "price": 1500,
      "stock": 20,
      "featured": false
    }
  ]
}
```

এখানে pagination-এর formula:

\\[ \text{start}=(page-1)\times limit \\]

\\[ \text{end}=start+limit \\]

উদাহরণ:

| Page | Limit | Start | End |
| ---- | ----- | ----- | --- |
| 1    | 2     | 0     | 2   |
| 2    | 2     | 2     | 4   |
| 3    | 2     | 4     | 6   |

Python slicing:

```
paginated_result = result[start:end]
```

এভাবে result-এর নির্দিষ্ট অংশ পাওয়া যায়।

Production note: বড় database-এর ক্ষেত্রে সব record Python-এ নিয়ে filter/sort করা ঠিক নয়। SQLAlchemy query-এর মধ্যে filtering, sorting এবং pagination করতে হবে। Day 11–15-এ database integration শেখার সময় এটি বাস্তবায়ন করব।

## 12. একটি গুরুত্বপূর্ণ বিষয় — Route Ordering

আমাদের code-এ এই দুটি route আছে:

```
@router.get("/search")
def search_products():
    ...


@router.get("/{product_id}")
def get_product(product_id: int):
    ...
```

কেন `/search` আগে লিখেছি?

ধরো, তুমি প্রথমে লিখলে:

```
@router.get("/{product_id}")
def get_product(product_id: int):
    ...


@router.get("/search")
def search_products():
    ...
```

এখন `/products/search` request এলে প্রথম dynamic route সেটিকে `product_id="search"` হিসেবে match করার চেষ্টা করতে পারে। Integer validation ব্যর্থ হলে `422` আসতে পারে।

তাই সাধারণত specific/static route আগে এবং dynamic route পরে রাখবে।

```
@router.get("/search")
def search_products():
    ...


@router.get("/{product_id}")
def get_product(product_id: int):
    ...
```

এটি খুব গুরুত্বপূর্ণ routing best practice।

## 13. Django REST Framework বনাম FastAPI

তুমি DRF জানো বলে এই তুলনাটি গুরুত্বপূর্ণ।

DRF-এ Query Parameter পড়তে:

```
from rest_framework.views import APIView
from rest_framework.response import Response


class ProductListView(APIView):

    def get(self, request):
        category = request.query_params.get("category")
        limit = request.query_params.get("limit", 10)

        return Response({
            "category": category,
            "limit": limit,
        })
```

FastAPI-তে:

```
@app.get("/products")
def get_products(
    category: str | None = None,
    limit: int = 10,
):
    return {
        "category": category,
        "limit": limit,
    }
```

| বিষয়               | DRF                     | FastAPI                      |
| ------------------ | ----------------------- | ---------------------------- |
| Query access       | `request.query_params`  | Function parameters          |
| Type validation    | Serializer/Filter logic | Type annotation ও validation |
| Default value      | `.get(key, default)`    | Function default             |
| Numeric constraint | Serializer validation   | `Query(ge=1, le=100)`        |
| Documentation      | Schema tools            | OpenAPI integration          |

DRF-এ `request.query_params` ব্যবহার করে তুমি manually parameter পড়তে পারো। FastAPI-তে function signature-এ declare করলেই framework parameter extraction ও validation করে।

## 14. Common Mistakes

| ভুল                                       | সমস্যা                               | সমাধান                                                  |
| ----------------------------------------- | ------------------------------------ | ------------------------------------------------------- |
| Path parameter-কে Query মনে করা           | ভুল URL design                       | `/products/{id}` বনাম `/products?limit=10` বুঝে ব্যবহার |
| Query parameter-এর type না দেওয়া          | ভুল value গ্রহণ হতে পারে             | `int`, `float`, `bool` ব্যবহার                          |
| সব parameter required করা                 | API ব্যবহার কঠিন                     | প্রয়োজন অনুযায়ী default value                           |
| `limit`-এর maximum না রাখা                | অতিরিক্ত data request হতে পারে       | `Query(le=100)`                                         |
| Static route-এর পরে dynamic route না রাখা | Route conflict হতে পারে              | Static route আগে                                        |
| Sorting field validate না করা             | Unexpected behavior বা security risk | Allowed fields-এর allowlist                             |
| বড় dataset Python-এ filter করা            | Performance কমে                      | Database query-তে filter করা                            |

Security note: Sorting-এর জন্য client যে field পাঠাবে সেটি সরাসরি SQL query string-এ বসাবে না। Allowlist ব্যবহার করবে। আমাদের example-এ `allowed_sort_fields` এই কাজ করছে।

## 15. Interview Questions

নিজে উত্তর দেওয়ার চেষ্টা করো:

1. What is a Path Parameter?
2. What is a Query Parameter?
3. What is the difference between Path and Query Parameters?
4. How do you make a Query Parameter optional?
5. What is the purpose of `Query()`?
6. What is the purpose of `Path()`?
7. What does `ge=1` mean?
8. How can you receive multiple values for one Query Parameter?
9. How do you implement pagination?
10. What is the difference between filtering and sorting?
11. Why should static routes be declared before conflicting dynamic routes?
12. Why should pagination limits be restricted?

## 16. Quick Quiz

Day 05 Knowledge Check

0/6 answered

1\. নির্দিষ্ট Product ID দিয়ে Product পেতে কোনটি ভালো?

/products?product_id=10

/products/10

/products?id=10

/products

2\. Query Parameter কোন চিহ্নের পরে থাকে?

\#

@

?

/

3\. একটি optional Query Parameter কীভাবে declare করবে?

limit: int

limit: int = 10

limit: int = None ছাড়া

limit: required

4\. Query(min_length=2) কী করে?

সর্বোচ্চ ২টি character

কমপক্ষে ২টি character

২টি integer

Parameter delete

5\. page=2 এবং limit=10 হলে start কত?

2

10

20

11

6\. Sorting field allowlist ব্যবহারের কারণ কী?

API সুন্দর করা

নিরাপদ ও নিয়ন্ত্রিত sorting

Database delete

Response compress

Submit answers

## 17. Practical Homework

Day 05 Assignment

তোমার Mini E-commerce API-তে নিচের feature তৈরি করবে।

Task 1 — Path Parameters

```
GET /api/v1/products/{product_id}
GET /api/v1/categories/{category_id}
GET /api/v1/orders/{order_id}
```

Task 2 — Query Parameters

Product list-এ যুক্ত করবে:

```
category
min_price
max_price
featured
```

Task 3 — Searching

```
GET /api/v1/products/search?keyword=laptop
```

Task 4 — Sorting

```
GET /api/v1/products/?sort_by=price&order=desc
```

Task 5 — Pagination

```
GET /api/v1/products/?page=1&limit=10
```

Task 6 — Validation

- `page` অবশ্যই ১ বা তার বেশি।
- `limit` ১ থেকে ১০০-এর মধ্যে।
- `min_price` এবং `max_price` negative হতে পারবে না।
- Invalid sorting field দিলে `400`।
- Search keyword কমপক্ষে ২ character হতে হবে।

## 18. Lesson Progress

Day 05 Progress

# 0%

Path Parameters বুঝেছি

Query Parameters বুঝেছি

Required ও Optional parameters বুঝেছি

Query() validation বুঝেছি

Path() validation বুঝেছি

Boolean ও multiple query values বুঝেছি

Filtering implement করেছি

Searching implement করেছি

Sorting implement করেছি

Pagination implement করেছি

Assignment সম্পন্ন করেছি

## 19. Next Lesson — Day 06

# Pydantic Fundamentals & BaseModel

Day 06 থেকে আমরা Request ও Response Data Validation-এর দিকে যাব।

শিখব:

- Pydantic কী?
- Pydantic v2 architecture।
- `BaseModel` কীভাবে কাজ করে?
- Python type hints এবং data validation।
- Field types: `str`, `int`, `float`, `bool`, `list`, `dict`।
- Required ও Optional fields।
- `Field()` ব্যবহার।
- Django REST Framework Serializer বনাম Pydantic Model।
- Practical User এবং Product Schema তৈরি।

আজকের গুরুত্বপূর্ণ লক্ষ্য: Path Parameter ও Query Parameter-এর পার্থক্য নিজের ভাষায় বুঝিয়ে বলতে পারা এবং Product API-তে filtering, searching, sorting ও pagination চালাতে পারা।

তোমার `products.py` কোড পাঠালে আমি line-by-line review করে দেখাব কোথায় improvement দরকার।

