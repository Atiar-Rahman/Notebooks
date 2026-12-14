হ্যাঁ, **অবশ্যই করা যাবে।** বরং এটি **সবচেয়ে জনপ্রিয় architecture**-গুলোর একটি।

তোমার ক্ষেত্রে architecture হবে:

```text
                 Browser
                     │
                     ▼
        Next.js Frontend (React)
                     │
          fetch / axios / Server Actions
                     │
                     ▼
        Django REST Framework API
                     │
              PostgreSQL Database
```

---

# Production Architecture

```text
project/

backend/
│
├── Django
├── DRF
├── PostgreSQL
├── JWT Authentication
├── Redis
├── Celery
└── Docker

frontend/
│
├── Next.js
├── TypeScript
├── Tailwind CSS
├── Axios
├── React Hook Form
├── Zod
└── TanStack Query (React Query) (যদি দরকার হয়)
```

---

# DRF কী করবে?

Backend শুধু API দেবে।

```text
GET    /api/products/

GET    /api/products/5/

POST   /api/login/

POST   /api/register/

GET    /api/profile/

PATCH  /api/profile/

DELETE /api/products/5/
```

---

# Next.js কী করবে?

Next.js শুধুমাত্র UI।

```text
Login Page

Dashboard

Products

Orders

Profile

Settings

Admin Panel
```

সব API DRF থেকে data আনবে।

---

# Example

## DRF API

```http
GET /api/products/
```

Response

```json
[
  {
    "id": 1,
    "title": "Laptop",
    "price": 1500
  },
  {
    "id": 2,
    "title": "Phone",
    "price": 800
  }
]
```

---

## Next.js

```tsx
async function getProducts() {
  const res = await fetch(
    "http://localhost:8000/api/products/",
    {
      cache: "no-store",
    }
  );

  if (!res.ok) {
    throw new Error("Failed to fetch products");
  }

  return res.json();
}

export default async function ProductsPage() {
  const products = await getProducts();

  return (
    <div>
      {products.map((product: any) => (
        <p key={product.id}>
          {product.title}
        </p>
      ))}
    </div>
  );
}
```

---

# Login Example

DRF

```http
POST /api/login/
```

Next.js

```tsx
await fetch(
  "http://localhost:8000/api/login/",
  {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      email,
      password,
    }),
  }
);
```

---

# JWT Authentication

DRF

```text
Login

↓

Access Token

Refresh Token
```

Next.js

```text
Save Cookie

↓

Every Request

↓

Authorization Header
```

Example

```http
Authorization: Bearer access_token
```

---

# Recommended Folder Structure

```text
src/

app/
│
├── (auth)
│
├── dashboard
│
├── products
│
├── orders
│
└── profile

components/

lib/
│
├── api.ts
├── auth.ts
└── fetcher.ts

services/
│
├── product.service.ts
├── auth.service.ts
└── user.service.ts

types/

hooks/

utils/
```

---

# API Layer

`lib/api.ts`

```ts
const API_URL = process.env.NEXT_PUBLIC_API_URL;

export async function apiFetch(
  endpoint: string,
  options?: RequestInit
) {
  const res = await fetch(
    `${API_URL}${endpoint}`,
    options
  );

  if (!res.ok) {
    throw new Error("API Error");
  }

  return res.json();
}
```

---

# Product Service

```ts
import { apiFetch } from "@/lib/api";

export function getProducts() {
  return apiFetch("/products/");
}
```

Page

```tsx
import { getProducts } from "@/services/product.service";

export default async function ProductsPage() {
  const products = await getProducts();

  return (
    <div>
      {products.map((p: any) => (
        <p key={p.id}>{p.title}</p>
      ))}
    </div>
  );
}
```

---

# Authentication Flow

```text
User

↓

Next.js Login Page

↓

DRF Login API

↓

JWT Token

↓

Cookie

↓

Dashboard
```

---

# Development Setup

```text
Frontend

localhost:3000

↓

Backend

localhost:8000
```

তখন DRF-এ **CORS** configure করতে হবে, যাতে `localhost:3000` থেকে request গ্রহণ করা যায়।

---

# তোমার জন্য Best Stack

তুমি যেহেতু আগে থেকেই DRF শিখছ, আমি এই stack-টাই recommend করব:

- **Frontend:** Next.js 15 + TypeScript + Tailwind CSS
- **Backend:** Django REST Framework
- **Database:** PostgreSQL
- **Authentication:** JWT (SimpleJWT) + HttpOnly Cookie (production-এর জন্য ভালো)
- **State Management:** React Context (ছোট project), বড় হলে Zustand
- **Forms:** React Hook Form + Zod
- **Data Fetching:** Next.js `fetch()` (Server Components) + TanStack Query (client-side interactive data-এর জন্য)

---

# তোমার জন্য Learning Order

যেহেতু তোমার Backend আছে, এখন এই ক্রমে Frontend বানাও:

```text
1. Project Setup
        ↓
2. Folder Structure
        ↓
3. Layout
        ↓
4. Authentication
        ↓
5. API Integration
        ↓
6. Dashboard
        ↓
7. CRUD Pages
        ↓
8. Forms
        ↓
9. File Upload
        ↓
10. Role & Permission UI
```

## আমার পরামর্শ

তুমি যেহেতু **Farm Management System**, **Hotel Management System**, এবং **Task Management System**-এর মতো production-level DRF backend নিয়ে কাজ করছ, এখন **Next.js দিয়ে সেই একই backend consume করা** শিখলে full-stack development-এর একটি বাস্তব workflow আয়ত্ত করতে পারবে।

এটি industry-তে খুবই প্রচলিত architecture:

- **DRF = Backend API**
- **Next.js = Frontend**
- **PostgreSQL = Database**

এভাবে frontend ও backend আলাদা থাকায় দুটো independently deploy, scale এবং maintain করা সহজ হয়।

------
হ্যাঁ। যদি তোমার **Backend Django REST Framework (DRF)** হয়, তাহলে Next.js-এ **POST, PUT, PATCH, DELETE** API call করতে পারবে। সাধারণত Next.js frontend থেকে সরাসরি DRF API call করা হয়।

---

# Project Structure

```text
src/
│
├── lib/
│   └── api.ts
│
├── services/
│   └── product.service.ts
│
├── app/
│   └── products/
│       ├── page.tsx
│       ├── create/
│       └── edit/
```

---

# Step 1: API Base

`lib/api.ts`

```ts
const API_URL = process.env.NEXT_PUBLIC_API_URL;

export async function apiFetch(
  endpoint: string,
  options: RequestInit = {}
) {
  const response = await fetch(`${API_URL}${endpoint}`, {
    ...options,
    headers: {
      "Content-Type": "application/json",
      ...(options.headers || {}),
    },
  });

  if (!response.ok) {
    throw new Error("API Request Failed");
  }

  return response.json();
}
```

`.env.local`

```env
NEXT_PUBLIC_API_URL=http://localhost:8000/api
```

---

# GET

```ts
// services/product.service.ts

import { apiFetch } from "@/lib/api";

export async function getProducts() {
  return apiFetch("/products/");
}
```

ব্যবহার:

```tsx
const products = await getProducts();
```

---

# POST (Create)

DRF Endpoint

```http
POST /api/products/
```

Service

```ts
export async function createProduct(data: {
  title: string;
  price: number;
}) {
  return apiFetch("/products/", {
    method: "POST",
    body: JSON.stringify(data),
  });
}
```

ব্যবহার:

```tsx
await createProduct({
  title: "Laptop",
  price: 50000,
});
```

---

# PUT (Full Update)

DRF Endpoint

```http
PUT /api/products/5/
```

Service

```ts
export async function updateProduct(
  id: number,
  data: {
    title: string;
    price: number;
  }
) {
  return apiFetch(`/products/${id}/`, {
    method: "PUT",
    body: JSON.stringify(data),
  });
}
```

ব্যবহার:

```tsx
await updateProduct(5, {
  title: "MacBook",
  price: 150000,
});
```

---

# PATCH (Partial Update)

যদি শুধু একটি field update করতে চাও:

```ts
export async function patchProduct(
  id: number,
  data: Partial<{
    title: string;
    price: number;
  }>
) {
  return apiFetch(`/products/${id}/`, {
    method: "PATCH",
    body: JSON.stringify(data),
  });
}
```

ব্যবহার:

```tsx
await patchProduct(5, {
  price: 120000,
});
```

---

# DELETE

DRF Endpoint

```http
DELETE /api/products/5/
```

Service

```ts
export async function deleteProduct(id: number) {
  return apiFetch(`/products/${id}/`, {
    method: "DELETE",
  });
}
```

ব্যবহার:

```tsx
await deleteProduct(5);
```

---

# React Client Component Example

```tsx
"use client";

import { createProduct } from "@/services/product.service";

export default function ProductForm() {
  async function handleSubmit() {
    await createProduct({
      title: "Keyboard",
      price: 2000,
    });

    alert("Product Created");
  }

  return (
    <button onClick={handleSubmit}>
      Create Product
    </button>
  );
}
```

---

# JWT Token থাকলে

DRF যদি JWT ব্যবহার করে:

```ts
export async function apiFetch(
  endpoint: string,
  options: RequestInit = {}
) {
  const token = "YOUR_ACCESS_TOKEN";

  const response = await fetch(`${API_URL}${endpoint}`, {
    ...options,
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${token}`,
      ...(options.headers || {}),
    },
  });

  return response.json();
}
```

Production-এ token সাধারণত **HttpOnly Cookie** বা নিরাপদ session mechanism থেকে নেওয়া হয়।

---

# Complete Flow

```text
User Click
      │
      ▼
React Form
      │
      ▼
Product Service
      │
      ▼
apiFetch()
      │
      ▼
DRF API
      │
      ▼
Serializer
      │
      ▼
Database
      │
      ▼
JSON Response
      │
      ▼
Next.js UI Update
```

---

# Production Best Practice

```text
Frontend

Page
 │
 ▼
Component
 │
 ▼
Service Layer
 │
 ▼
API Layer
 │
 ▼
Django REST API
 │
 ▼
Database
```

**Page বা Component থেকে সরাসরি `fetch()` না করে Service Layer ব্যবহার করো।** এতে:
- API logic এক জায়গায় থাকে
- Code reuse করা সহজ হয়
- Testing সহজ হয়
- বড় project maintain করা সহজ হয়

---

## তোমার জন্য পরবর্তী ধাপ

যেহেতু তুমি **DRF Backend + Next.js Frontend** শিখছ, আমি একটি **Production-Level CRUD Module** (Product Management) দেখাতে পারি, যেখানে থাকবে:

- ✅ Product List (GET)
- ✅ Product Details (GET)
- ✅ Create Product (POST)
- ✅ Edit Product (PUT/PATCH)
- ✅ Delete Product (DELETE)
- ✅ JWT Login
- ✅ Refresh Token
- ✅ Protected Routes
- ✅ React Hook Form + Zod Validation
- ✅ Next.js 15 App Router structure

এটি করলে বাস্তব project-এর মতো সম্পূর্ণ workflow শিখে যাবে।

-----
অবশ্যই। আমি **DRF Backend + Next.js Frontend** দিয়ে একটি **Production-Level CRUD Example** দেখাচ্ছি।

ধরি তোমার DRF API আছে।

## DRF API

```http
GET     /api/products/
GET     /api/products/1/
POST    /api/products/
PUT     /api/products/1/
DELETE  /api/products/1/
```

---

# Project Structure

```text
src/
│
├── app/
│   └── products/
│       ├── page.tsx
│       ├── ProductList.tsx
│       ├── ProductForm.tsx
│       └── ProductCard.tsx
│
├── services/
│   └── product.service.ts
│
├── lib/
│   └── api.ts
│
└── types/
    └── product.ts
```

---

# Step 1: Product Type

`types/product.ts`

```ts
export interface Product {
    id: number;
    title: string;
    price: number;
}
```

---

# Step 2: API Layer

`lib/api.ts`

```ts
const API = "http://localhost:8000/api";

export async function apiFetch(
    endpoint: string,
    options: RequestInit = {}
) {
    const response = await fetch(`${API}${endpoint}`, {
        ...options,
        headers: {
            "Content-Type": "application/json",
            ...(options.headers || {})
        }
    });

    if (!response.ok) {
        throw new Error("API Error");
    }

    if (response.status === 204) {
        return null;
    }

    return response.json();
}
```

---

# Step 3: Service Layer

`services/product.service.ts`

```ts
import { apiFetch } from "@/lib/api";

export function getProducts() {
    return apiFetch("/products/");
}

export function getProduct(id: number) {
    return apiFetch(`/products/${id}/`);
}

export function createProduct(data: any) {
    return apiFetch("/products/", {
        method: "POST",
        body: JSON.stringify(data)
    });
}

export function updateProduct(id: number, data: any) {
    return apiFetch(`/products/${id}/`, {
        method: "PUT",
        body: JSON.stringify(data)
    });
}

export function deleteProduct(id: number) {
    return apiFetch(`/products/${id}/`, {
        method: "DELETE"
    });
}
```

---

# Step 4: Product Card

`ProductCard.tsx`

```tsx
"use client";

import { Product } from "@/types/product";

interface Props {
    product: Product;
    onDelete: (id: number) => void;
}

export default function ProductCard({
    product,
    onDelete
}: Props) {

    return (
        <div
            style={{
                border: "1px solid gray",
                padding: 10,
                marginBottom: 10
            }}
        >
            <h2>{product.title}</h2>

            <h3>${product.price}</h3>

            <button
                onClick={() => onDelete(product.id)}
            >
                Delete
            </button>
        </div>
    );
}
```

---

# Step 5: Product Form

`ProductForm.tsx`

```tsx
"use client";

import { useState } from "react";
import { createProduct } from "@/services/product.service";

export default function ProductForm({

    refresh

}:{

    refresh:()=>void

}){

    const [title,setTitle]=useState("");

    const [price,setPrice]=useState("");

    async function handleSubmit(){

        await createProduct({

            title,

            price:Number(price)

        });

        setTitle("");

        setPrice("");

        refresh();

    }

    return(

        <div>

            <input

            value={title}

            onChange={(e)=>

            setTitle(e.target.value)

            }

            placeholder="Title"

            />

            <input

            value={price}

            onChange={(e)=>

            setPrice(e.target.value)

            }

            placeholder="Price"

            />

            <button

            onClick={handleSubmit}

            >

            Create

            </button>

        </div>

    )

}
```

---

# Step 6: Product List

`ProductList.tsx`

```tsx
"use client";

import { useEffect,useState } from "react";

import ProductForm from "./ProductForm";

import ProductCard from "./ProductCard";

import {

getProducts,

deleteProduct

} from "@/services/product.service";

import { Product } from "@/types/product";

export default function ProductList(){

const [products,setProducts]=

useState<Product[]>([]);

async function loadProducts(){

const data=

await getProducts();

setProducts(data);

}

useEffect(()=>{

loadProducts();

},[]);

async function handleDelete(

id:number

){

await deleteProduct(id);

loadProducts();

}

return(

<div>

<ProductForm

refresh={loadProducts}

/>

<hr/>

{

products.map(product=>(

<ProductCard

key={product.id}

product={product}

onDelete={handleDelete}

/>

))

}

</div>

)

}
```

---

# Step 7: Page

`page.tsx`

```tsx
import ProductList from "./ProductList";

export default function ProductsPage() {
    return (
        <div>

            <h1>Products</h1>

            <ProductList/>

        </div>
    );
}
```

---

# Flow Diagram

```text
Page

↓

ProductList

↓

GET Products

↓

Show Cards

↓

Create Form

↓

POST

↓

Refresh List

↓

Delete

↓

DELETE API

↓

Refresh List
```

---

# Update (PUT)

Edit Button

```tsx
<button
onClick={()=>

updateProduct(

product.id,

{

title:"New Name",

price:100

}

)

}
>

Update

</button>
```

---

# Complete CRUD

```text
GET

↓

Load Products

-------------------

POST

↓

Create Product

↓

Reload

-------------------

PUT

↓

Update Product

↓

Reload

-------------------

DELETE

↓

Delete Product

↓

Reload
```

---

# Production Version

বাস্তব project-এ আমরা সাধারণত এভাবে করি:

```text
app/

components/
    ProductCard.tsx
    ProductForm.tsx
    ProductTable.tsx

services/
    product.service.ts

hooks/
    useProducts.ts

types/

lib/

utils/
```

এবং আরও যোগ করি:

- React Hook Form
- Zod Validation
- TanStack Query (React Query)
- Axios Interceptor
- JWT Refresh Token
- Toast Notification
- Loading Spinner
- Error Boundary
- Pagination
- Search & Filter

---

## আমি যেটা শেখাব

তুমি যেহেতু **DRF Backend** ব্যবহার করবে, আমি **একটি ১০০% Production-Level Next.js Frontend Architecture** শেখাতে পারি, যেখানে থাকবে:

- 🔐 JWT Authentication (Login, Logout, Refresh Token)
- 👤 User Profile
- 🛡️ Role & Permission
- 📦 Generic CRUD Component
- 📋 Data Table
- 🔍 Search
- 📄 Pagination
- ⚡ Server Components + Client Components
- 🔄 Server Actions (যেখানে প্রযোজ্য)
- 🌐 DRF API Integration
- 🧱 Reusable Service Layer
- 📁 Production Folder Structure

এটি শেখার পর তুমি DRF-এর যেকোনো Backend-এর জন্য production-ready Next.js frontend তৈরি করতে পারবে।

------
দারুণ। তোমার জন্য আমি **Production-Level DRF + Next.js Frontend Course** তৈরি করছি। এটি শেষ করলে তুমি **যেকোনো Django REST Framework Backend-এর জন্য Professional Next.js Frontend** বানাতে পারবে।

---

# Project

আমরা একটি **Task Management System** বানাবো।

Backend (তোমার DRF)

```http
POST    /api/auth/login/
POST    /api/auth/refresh/
POST    /api/auth/logout/

GET     /api/users/me/

GET     /api/tasks/
POST    /api/tasks/

GET     /api/tasks/:id/
PUT     /api/tasks/:id/
PATCH   /api/tasks/:id/
DELETE  /api/tasks/:id/
```

---

# Tech Stack

```text
Next.js 15

TypeScript

Tailwind CSS

Axios

React Hook Form

Zod

JWT

Middleware

Server Components

Client Components
```

---

# Production Folder Structure

```text
src/
│
├── app/
│   ├── (auth)/
│   │   ├── login/
│   │   └── register/
│   │
│   ├── dashboard/
│   │
│   ├── tasks/
│   │   ├── page.tsx
│   │   ├── create/
│   │   ├── [id]/
│   │   │   ├── page.tsx
│   │   │   └── edit/
│   │   └── loading.tsx
│   │
│   ├── layout.tsx
│   └── page.tsx
│
├── components/
│   ├── ui/
│   ├── layout/
│   ├── forms/
│   └── tasks/
│
├── services/
│   ├── auth.service.ts
│   ├── task.service.ts
│   └── user.service.ts
│
├── lib/
│   ├── axios.ts
│   ├── auth.ts
│   └── cookies.ts
│
├── hooks/
│   ├── useAuth.ts
│   └── useTasks.ts
│
├── types/
│
├── utils/
│
└── middleware.ts
```

---

# আমরা কী কী বানাব

## Phase 1

Project Setup

```
Next.js

TypeScript

Tailwind

ESLint

Folder Structure
```

---

## Phase 2

Axios Configuration

```
Base URL

Interceptor

Authorization Header

Refresh Token
```

---

## Phase 3

Authentication

```
Login

Logout

Register

Refresh Token

Middleware

Protected Route
```

---

## Phase 4

Task CRUD

```
List

Details

Create

Edit

Delete
```

---

## Phase 5

Forms

```
React Hook Form

Zod

Validation

Error Message
```

---

## Phase 6

Data Fetching

```
Server Component

Client Component

Loading

Error

Suspense
```

---

## Phase 7

Pagination

```
Search

Filter

Sort

Pagination
```

---

## Phase 8

Dashboard

```
Statistics

Charts

Cards

Recent Tasks
```

---

## Phase 9

Role Permission

```
Admin

Manager

Employee
```

---

## Phase 10

Production

```
Toast

Modal

Confirmation

Skeleton

Optimistic Update
```

---

# API Layer

সব API এক জায়গায় থাকবে।

```
services/

auth.service.ts

task.service.ts

user.service.ts
```

Component কখনো সরাসরি fetch করবে না।

---

# Component Flow

```
Page

↓

TaskList

↓

TaskCard

↓

TaskForm

↓

TaskService

↓

Axios

↓

DRF API
```

---

# Authentication Flow

```
Login

↓

DRF Login API

↓

Access Token

↓

Refresh Token

↓

Cookie

↓

Dashboard
```

---

# CRUD Flow

```
Task List

↓

Click Edit

↓

Form

↓

PUT API

↓

Success

↓

Refresh List
```

---

# আমরা Production Features যোগ করব

✅ JWT Authentication

✅ Refresh Token

✅ Middleware

✅ Protected Route

✅ Axios Interceptor

✅ Reusable Components

✅ Generic Table

✅ Generic Form

✅ Generic Modal

✅ Generic Pagination

✅ Loading Skeleton

✅ Error Boundary

✅ Toast

✅ Search

✅ Filter

✅ Sorting

✅ Pagination

✅ File Upload

---

# Course শেষে তুমি যে Architecture ব্যবহার করবে

```
                Browser
                    │
                    ▼
        Next.js (Frontend)
                    │
              Axios Client
                    │
          JWT + Refresh Token
                    │
                    ▼
         Django REST Framework
                    │
              Business Logic
                    │
              PostgreSQL
```

---

# আমি কীভাবে শেখাব

আমি শুধু ছোট ছোট code snippet দেব না।

আমরা **একটি বাস্তব Production Project** তৈরি করব।

প্রতিটি Phase-এ থাকবে:

- Folder Structure
- Component Design
- TypeScript Types
- API Layer
- Service Layer
- Reusable Components
- Authentication
- CRUD
- Error Handling
- Best Practices

শেষে তোমার কাছে এমন একটি **Production Starter Template** থাকবে, যা ভবিষ্যতে Hotel Management, Farm Management, Hospital Management, ERP, CRM—যেকোনো DRF backend-এর সাথে ব্যবহার করতে পারবে।

এভাবে শেখা বাস্তব কাজের জন্যও অনেক বেশি কার্যকর হবে।

----
চমৎকার। এখন থেকে আমরা **Production Level DRF + Next.js Frontend** তৈরি করব।

> **Rule:** Backend (DRF) আগে থেকেই তৈরি আছে। এখন আমরা শুধুমাত্র **Next.js Frontend** বানাব।

---

# Phase 1: Project Setup (Production Level)

এই Phase শেষে আমাদের কাছে থাকবে একটি clean project structure।

---

# Step 1: Create Next.js Project

```bash
npx create-next-app@latest task-management-frontend
```

CLI প্রশ্নগুলোর উত্তর:

```text
✔ TypeScript? → Yes

✔ ESLint? → Yes

✔ Tailwind CSS? → Yes

✔ src directory? → Yes

✔ App Router? → Yes

✔ Turbopack? → Yes

✔ Import Alias? → Yes (@/*)
```

---

# Step 2: Install Packages

```bash
npm install axios react-hook-form zod @hookform/resolvers
```

পরবর্তী Phase-এ আরও package যোগ করব।

---

# Step 3: Project Structure

```text
src
│
├── app
│   ├── (auth)
│   │   ├── login
│   │   │   └── page.tsx
│   │   └── register
│   │       └── page.tsx
│   │
│   ├── dashboard
│   │   └── page.tsx
│   │
│   ├── tasks
│   │   ├── page.tsx
│   │   ├── create
│   │   │   └── page.tsx
│   │   └── [id]
│   │       ├── page.tsx
│   │       └── edit
│   │           └── page.tsx
│   │
│   ├── layout.tsx
│   ├── globals.css
│   └── page.tsx
│
├── components
│   ├── ui
│   ├── forms
│   ├── layout
│   ├── tasks
│   └── common
│
├── services
│
├── lib
│
├── hooks
│
├── types
│
├── utils
│
├── constants
│
└── middleware.ts
```

---

# Folder Explanation

## app/

সব Route এখানে থাকবে।

```text
app

↓

URL
```

Example

```text
app/tasks/page.tsx

↓

localhost:3000/tasks
```

---

## components/

Reusable Components

```text
Button

Input

Card

Modal

Navbar

Sidebar
```

Example

```text
components

│

├── ui

│      Button.tsx

│      Input.tsx

│      Card.tsx

│

├── layout

│      Sidebar.tsx

│      Navbar.tsx

│

└── tasks

       TaskCard.tsx

       TaskTable.tsx
```

---

## services/

সব API এখানে থাকবে।

```text
auth.service.ts

task.service.ts

user.service.ts
```

Example

```ts
getTasks()

createTask()

updateTask()

deleteTask()
```

Page কখনো সরাসরি API call করবে না।

---

## lib/

Configuration

```text
axios.ts

auth.ts

cookies.ts
```

---

## hooks/

Custom Hooks

```text
useAuth()

useTasks()

usePagination()
```

---

## types/

সব Interface

```ts
Task

User

Role

Permission

LoginResponse
```

---

## utils/

Helper Function

```text
formatDate()

truncate()

calculateAge()
```

---

## constants/

Static Data

```text
API_URL

USER_ROLE

TASK_STATUS
```

---

# Root Layout

```tsx
// src/app/layout.tsx

import "./globals.css";

export default function RootLayout({
    children,
}: Readonly<{
    children: React.ReactNode;
}>) {
    return (
        <html lang="en">
            <body>
                {children}
            </body>
        </html>
    );
}
```

---

# Home Page

```tsx
// app/page.tsx

export default function HomePage() {

    return (

        <div>

            Home Page

        </div>

    );

}
```

---

# Login Page

```tsx
// app/(auth)/login/page.tsx

export default function LoginPage(){

return(

<div>

Login

</div>

)

}
```

---

# Register Page

```tsx
// app/(auth)/register/page.tsx

export default function RegisterPage(){

return(

<div>

Register

</div>

)

}
```

---

# Dashboard

```tsx
export default function DashboardPage(){

return(

<div>

Dashboard

</div>

)

}
```

---

# Tasks

```tsx
export default function TaskPage(){

return(

<div>

Task List

</div>

)

}
```

---

# Create Task

```tsx
export default function CreateTask(){

return(

<div>

Create Task

</div>

)

}
```

---

# Task Details

```tsx
type Props = {
    params: {
        id: string;
    };
};

export default function TaskDetails({
    params,
}: Props){

return(

<div>

Task {params.id}

</div>

)

}
```

---

# Edit Task

```tsx
type Props = {
    params: {
        id: string;
    };
};

export default function EditTask({
    params,
}: Props){

return(

<div>

Edit {params.id}

</div>

)

}
```

---

# Phase 1 শেষে Route

```text
/

/login

/register

/dashboard

/tasks

/tasks/create

/tasks/1

/tasks/1/edit
```

---

# আমাদের Architecture

```text
Browser

↓

Page

↓

Component

↓

Service

↓

Axios

↓

DRF API

↓

Database
```

**এখনও API call করছি না।**

আমরা শুধু Project Structure তৈরি করছি।

---

# এই Phase-এ কী শিখলে?

✅ App Router Structure

✅ Folder Organization

✅ Production Folder Structure

✅ Dynamic Routes

✅ Route Groups

✅ Reusable Components-এর জায়গা

✅ Services Layer

✅ Types

✅ Utils

---

# Phase 1 Checklist

- [x] Next.js Project তৈরি
- [x] TypeScript Configure
- [x] Tailwind Configure
- [x] Folder Structure তৈরি
- [x] Basic Routes তৈরি
- [x] Root Layout তৈরি
- [x] Route Groups ব্যবহার
- [x] Dynamic Route তৈরি

---

# 🎯 Next Phase (Phase 2)

Phase 2-এ আমরা **Axios API Client** তৈরি করব।

সেখানে শিখবে:

- Environment Variables (`.env.local`)
- Axios Instance
- Base URL
- Request Interceptor
- Response Interceptor
- JWT Token Automatically Attach
- Refresh Token Logic
- Global Error Handling

এটি production-level API communication-এর ভিত্তি হবে।

---
দারুণ। **Phase 2** হলো পুরো project-এর সবচেয়ে গুরুত্বপূর্ণ Phase।

> **Goal:** এমন একটি API Client তৈরি করা, যাতে Project-এর যেকোনো জায়গা থেকে DRF API call করা যায়।

---

# Phase 2: Axios API Client (Production Level)

শেষে আমাদের Architecture হবে:

```text
Page
   │
   ▼
Service
   │
   ▼
Axios Client
   │
   ▼
Django REST API
```

> **Rule:** Component কখনো `axios.get()` বা `fetch()` সরাসরি call করবে না।

---

# Step 1: Install Axios

```bash
npm install axios
```

---

# Step 2: Environment Variable

`.env.local`

```env
NEXT_PUBLIC_API_URL=http://127.0.0.1:8000/api
```

যদি Production হয়

```env
NEXT_PUBLIC_API_URL=https://api.example.com/api
```

কখনো URL Hardcode করবে না।

---

# Step 3: Folder Structure

```text
src
│
├── lib
│     ├── axios.ts
│     ├── auth.ts
│     └── cookies.ts
│
├── services
│
└── types
```

---

# Step 4: Axios Instance

`src/lib/axios.ts`

```ts
import axios from "axios";

const api = axios.create({
    baseURL: process.env.NEXT_PUBLIC_API_URL,
    timeout: 10000,
    headers: {
        "Content-Type": "application/json",
    },
});

export default api;
```

এখন Project-এর সব API এই instance ব্যবহার করবে।

---

# Step 5: Test API

ধরি DRF

```
GET /api/tasks/
```

---

Service

```ts
import api from "@/lib/axios";

export async function getTasks() {
    const response = await api.get("/tasks/");
    return response.data;
}
```

---

Page

```tsx
import { getTasks } from "@/services/task.service";

export default async function Page() {

    const tasks = await getTasks();

    return (
        <pre>
            {JSON.stringify(tasks, null, 2)}
        </pre>
    );
}
```

Flow

```
Page

↓

Service

↓

Axios

↓

DRF

↓

JSON
```

---

# Step 6: POST Example

DRF

```
POST /api/tasks/
```

Service

```ts
import api from "@/lib/axios";

export async function createTask(data: any) {

    const response =
        await api.post("/tasks/", data);

    return response.data;

}
```

ব্যবহার

```ts
await createTask({

title:"Learn Next.js",

description:"Chapter 2"

});
```

Axios নিজে থেকেই JSON বানিয়ে পাঠায়।

---

# Step 7: PUT Example

```ts
export async function updateTask(

id:number,

data:any

){

const response=

await api.put(

`/tasks/${id}/`,

data

);

return response.data;

}
```

---

# Step 8: PATCH

```ts
export async function patchTask(

id:number,

data:any

){

const response=

await api.patch(

`/tasks/${id}/`,

data

);

return response.data;

}
```

---

# Step 9: DELETE

```ts
export async function deleteTask(
id:number
){

await api.delete(

`/tasks/${id}/`

);

}
```

---

# Step 10: Service Layer

```
services

│

├── auth.service.ts

├── task.service.ts

└── user.service.ts
```

Example

```ts
import api from "@/lib/axios";

export const TaskService={

getAll(){

return api.get("/tasks/");

},

getOne(id:number){

return api.get(`/tasks/${id}/`);

},

create(data:any){

return api.post("/tasks/",data);

},

update(id:number,data:any){

return api.put(`/tasks/${id}/`,data);

},

delete(id:number){

return api.delete(`/tasks/${id}/`);

}

}
```

এটি Production-এ বেশি ব্যবহার করা হয়।

---

# Step 11: Request Interceptor

ধরি Login করার পরে Token আছে।

প্রতি Request-এ

```
Authorization

Bearer token
```

Attach করতে হবে।

```ts
import axios from "axios";

const api=axios.create({

baseURL:
process.env.NEXT_PUBLIC_API_URL

});

api.interceptors.request.use(

(config)=>{

const token=

localStorage.getItem("access");

if(token){

config.headers.Authorization=

`Bearer ${token}`;

}

return config;

}

);

export default api;
```

Flow

```
Request

↓

Interceptor

↓

Add Token

↓

DRF
```

> **নোট:** `localStorage` Server Component-এ কাজ করে না। Production-এ **HttpOnly Cookie** বেশি নিরাপদ। আমরা Phase 3-এ সেটি ব্যবহার করব।

---

# Step 12: Response Interceptor

যদি

```
401 Unauthorized
```

আসে

↓

Refresh Token দিয়ে নতুন Access Token নেবে।

```ts
api.interceptors.response.use(

(response)=>response,

(error)=>{

if(error.response?.status===401){

console.log("Unauthorized");

}

return Promise.reject(error);

}
);
```

Phase 3-এ Refresh Token Flow যোগ করব।

---

# Step 13: Generic CRUD Pattern

সব Service একই Pattern Follow করবে।

```ts
class BaseService{

get(){}

create(){}

update(){}

delete(){}

}
```

তারপর

```
TaskService

UserService

ProductService

RoleService
```

সব একই Style-এ লিখবে।

---

# Final Flow

```
Task Page

↓

Task Service

↓

Axios Instance

↓

Interceptor

↓

DRF

↓

Database

↓

JSON

↓

React UI
```

---

# Best Practice

## ❌ Wrong

```tsx
"use client";

import axios from "axios";

const response =
await axios.get(...);
```

Component-এর ভিতরে Raw Axios ব্যবহার করা avoid করো।

---

## ✅ Correct

```tsx
const tasks =

await TaskService.getAll();
```

Component জানবে না API কোথায়।

এটাই Clean Architecture।

---

# Interview Questions

### Axios Instance কেন ব্যবহার করি?

এক জায়গায় Base URL, Headers, Timeout, Interceptor Configure করার জন্য।

---

### Service Layer কেন?

Business Logic এবং API Logic আলাদা রাখতে।

---

### Interceptor কী?

Request বা Response Modify করার ব্যবস্থা।

---

### কেন Environment Variable ব্যবহার করি?

Development, Staging এবং Production-এর API URL আলাদা রাখতে।

---

# এই Phase শেষে Structure

```text
src

├── lib

│      axios.ts

│

├── services

│      auth.service.ts

│      task.service.ts

│      user.service.ts

│

├── app

└── components
```

---

# 🎯 Phase 2 Checklist

- ✅ Axios Install
- ✅ Axios Instance
- ✅ Environment Variable
- ✅ GET
- ✅ POST
- ✅ PUT
- ✅ PATCH
- ✅ DELETE
- ✅ Request Interceptor
- ✅ Response Interceptor
- ✅ Service Layer

---

# 🚀 Next Phase (Phase 3): Authentication (JWT + HttpOnly Cookies + Protected Routes)

এখানে আমরা production-level authentication তৈরি করব:

- DRF SimpleJWT Login
- Access Token
- Refresh Token
- HttpOnly Cookie
- Auto Refresh
- Middleware
- Protected Routes
- Logout
- User Profile
- Token Expiration Handling

> **গুরুত্বপূর্ণ:** Phase 3-এ আমরা `localStorage`-এর পরিবর্তে **HttpOnly Cookie** ব্যবহার করব, কারণ production application-এর জন্য এটি বেশি নিরাপদ এবং XSS attack-এর ঝুঁকি কম।

---
# Phase 3: Production Authentication (DRF + Next.js)

এটি পুরো Course-এর **সবচেয়ে গুরুত্বপূর্ণ Phase**।

এখানে আমরা **Production Authentication** বানাব।

> **DRF Backend:** Django REST Framework + SimpleJWT

---

# Authentication Flow

```text
            Login Page
                 │
                 ▼
        POST /api/auth/login/
                 │
                 ▼
          Django REST API
                 │
                 ▼
      Access Token + Refresh Token
                 │
                 ▼
        HttpOnly Cookie (Recommended)
                 │
                 ▼
        Protected Dashboard
```

---

# Backend (DRF)

ধরি তোমার Login API

```http
POST /api/auth/login/
```

Response

```json
{
    "access": "eyJhbGc...",
    "refresh": "eyJhbGc..."
}
```

---

## Project Structure

```text
src/

app/
│
├── (auth)
│     ├── login
│     └── register
│
├── dashboard
│
├── profile
│
└── tasks

services/
    auth.service.ts

lib/
    axios.ts
    auth.ts

middleware.ts

types/
    auth.ts
```

---

# Step 1

## Auth Type

```ts
// types/auth.ts

export interface LoginData {

    email:string;

    password:string;

}

export interface LoginResponse{

    access:string;

    refresh:string;

}
```

---

# Step 2

## Auth Service

```ts
// services/auth.service.ts

import api from "@/lib/axios";

export async function login(

data:{

email:string;

password:string;

}

){

const response=

await api.post(

"/auth/login/",

data

);

return response.data;

}
```

---

# Step 3

## Login Form

```tsx
"use client";

import { useState } from "react";

import { login }

from "@/services/auth.service";

export default function LoginForm(){

const[email,setEmail]=
useState("");

const[password,setPassword]=
useState("");

async function handleLogin(){

const data=

await login({

email,

password

});

console.log(data);

}

return(

<div>

<input

placeholder="Email"

value={email}

onChange={(e)=>

setEmail(e.target.value)

}

/>

<input

type="password"

placeholder="Password"

value={password}

onChange={(e)=>

setPassword(e.target.value)

}

/>

<button

onClick={handleLogin}

>

Login

</button>

</div>

)

}
```

---

# Response

```json
{
    "access":"abc123",
    "refresh":"xyz123"
}
```

---

# Problem

Token কোথায় রাখবে?

অনেকে করে

```ts
localStorage.setItem(

"access",

token

)
```

এটি কাজ করবে,

**কিন্তু Production Best Practice নয়।**

---

# Wrong Architecture

```text
Login

↓

localStorage

↓

Axios
```

---

# Recommended Architecture

```text
Login

↓

Next.js

↓

HttpOnly Cookie

↓

Middleware

↓

Dashboard
```

---

# HttpOnly Cookie কেন?

| localStorage | HttpOnly Cookie |
|--------------|-----------------|
| JavaScript Access করতে পারে | JavaScript Access করতে পারে না |
| XSS Risk বেশি | XSS Risk কম |
| Production-এ কম নিরাপদ | Production-এ বেশি নিরাপদ |

---

# Step 4

## Get Current User

DRF

```http
GET

/api/users/me/
```

Service

```ts
export async function getMe(){

const response=

await api.get(

"/users/me/"

);

return response.data;

}
```

---

# Step 5

## Axios Request Interceptor

```ts
api.interceptors.request.use(

(config)=>{

const token="ACCESS_TOKEN";

if(token){

config.headers.Authorization=

`Bearer ${token}`;

}

return config;

}
);
```

বাস্তবে token cookie/session থেকে আসবে।

---

# Step 6

## Protected Route

Folder

```text
dashboard

↓

Need Login
```

---

Middleware

```text
User

↓

Cookie

↓

Middleware

↓

Dashboard
```

---

`middleware.ts`

```ts
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(
    request: NextRequest
) {

    const token =
        request.cookies.get("access");

    if (
        !token &&
        request.nextUrl.pathname.startsWith(
            "/dashboard"
        )
    ) {

        return NextResponse.redirect(
            new URL(
                "/login",
                request.url
            )
        );

    }

    return NextResponse.next();

}

export const config = {
    matcher: [
        "/dashboard/:path*",
        "/tasks/:path*",
        "/profile/:path*"
    ]
};
```

---

Flow

```text
Dashboard

↓

Middleware

↓

Token আছে?

↓

Yes

↓

Dashboard

---------------

No

↓

Login
```

---

# Logout

Service

```ts
export async function logout(){

await api.post(

"/auth/logout/"

);

}
```

---

Button

```tsx
<button

onClick={logout}

>

Logout

</button>
```

---

# Refresh Token Flow

Access Token

↓

Expired

↓

401

↓

Refresh API

↓

New Access Token

↓

Retry Request

---

Flow

```text
API

↓

401

↓

Refresh Token

↓

New Token

↓

Retry

↓

Success
```

---

# Response Interceptor

```ts
api.interceptors.response.use(

response=>response,

async(error)=>{

if(

error.response?.status===401

){

console.log(

"Need Refresh"

);

}

return Promise.reject(error);

}
);
```

Production-এ এখানে Refresh Logic থাকবে।

---

# Authentication Flow

```text
Login

↓

Access Token

↓

Cookie

↓

Middleware

↓

Dashboard

↓

API Request

↓

Interceptor

↓

DRF
```

---

# Folder

```text
src

app

components

services

│

├── auth.service.ts

│

lib

│

├── axios.ts

├── auth.ts

│

middleware.ts

types
```

---

# Production Flow

```text
User

↓

Login Form

↓

AuthService

↓

Axios

↓

DRF

↓

Access Token

↓

Cookie

↓

Middleware

↓

Dashboard
```

---

# Best Practice

## ❌ Wrong

```text
Component

↓

Axios

↓

API
```

---

## ✅ Correct

```text
Component

↓

Auth Service

↓

Axios

↓

Interceptor

↓

DRF
```

---

# Interview Questions

### JWT কী?

JSON Web Token।

---

### Access Token কী?

Short-lived Token।

---

### Refresh Token কী?

নতুন Access Token পাওয়ার জন্য ব্যবহার হয়।

---

### Middleware কেন?

Protected Route Guard করার জন্য।

---

### Interceptor কেন?

Automatically Token Attach ও Refresh Handle করার জন্য।

---

# ⚠️ গুরুত্বপূর্ণ বিষয় (Production)

উপরের উদাহরণে `const token = "ACCESS_TOKEN"` এবং cookie logic **শুধু concept বোঝানোর জন্য**।

Production-এ সাধারণত:

- DRF → Login সফল হলে **HttpOnly Secure Cookie** সেট করে (অথবা Next.js Backend-for-Frontend layer cookie manage করে)।
- Next.js Middleware সেই cookie পড়ে route protect করে।
- Axios/Server-side request থেকে cookie ব্যবহার করে DRF-এ request পাঠানো হয়।
- Refresh Token-ও নিরাপদ cookie-তে রাখা হয়।

এই architecture localStorage-ভিত্তিক solution-এর তুলনায় অনেক বেশি নিরাপদ।

---

# 🎯 Phase 3 Checklist

- ✅ Login API
- ✅ Auth Service
- ✅ Login Form
- ✅ JWT Concept
- ✅ Access Token
- ✅ Refresh Token
- ✅ HttpOnly Cookie Concept
- ✅ Middleware
- ✅ Protected Route
- ✅ Logout
- ✅ Axios Interceptor

---

# 🚀 পরবর্তী Phase (Phase 4): Complete Task CRUD

Phase 4-এ আমরা একটি **Production-Level Task Module** তৈরি করব, যেখানে থাকবে:

- 📋 Task List
- ➕ Create Task
- ✏️ Edit Task
- 👁️ Task Details
- 🗑️ Delete Task
- 🔍 Search
- 📄 Pagination
- ⚡ Loading & Error Handling
- 🔄 Data Refresh
- 🧩 Reusable Form Component

এটি হবে DRF + Next.js integration-এর প্রথম পূর্ণাঙ্গ feature module।

---
# Phase 4: Production Task CRUD Module (DRF + Next.js)

এবার আমরা **একটি বাস্তব Production Module** বানাব।

এটি শিখে গেলে একই Pattern ব্যবহার করে

- Product
- User
- Hotel
- Farm
- Employee
- Category
- Inventory

সব CRUD বানাতে পারবে।

---

# Backend (DRF)

ধরি তোমার API Ready

```http
GET     /api/tasks/
GET     /api/tasks/1/

POST    /api/tasks/

PUT     /api/tasks/1/

PATCH   /api/tasks/1/

DELETE  /api/tasks/1/
```

---

# Final Architecture

```text
Task Page

↓

TaskList

↓

TaskCard

↓

TaskService

↓

Axios

↓

DRF

↓

Database
```

---

# Folder Structure

```text
src/

app/
│
└── tasks/
    │
    ├── page.tsx
    │
    ├── create/
    │      page.tsx
    │
    ├── [id]/
    │      page.tsx
    │
    └── [id]/
           edit/
               page.tsx

components/
│
└── tasks/
      │
      ├── TaskList.tsx
      ├── TaskCard.tsx
      ├── TaskForm.tsx
      └── DeleteButton.tsx

services/

task.service.ts

types/

task.ts
```

---

# Step 1

## Task Type

```ts
export interface Task{

id:number;

title:string;

description:string;

status:string;

created_at:string;

}
```

---

# Step 2

## Task Service

```ts
import api from "@/lib/axios";

class TaskService{

async getAll(){

const res=

await api.get("/tasks/");

return res.data;

}

async getOne(id:number){

const res=

await api.get(`/tasks/${id}/`);

return res.data;

}

async create(data:any){

const res=

await api.post("/tasks/",data);

return res.data;

}

async update(

id:number,

data:any

){

const res=

await api.put(

`/tasks/${id}/`,

data

);

return res.data;

}

async delete(id:number){

await api.delete(

`/tasks/${id}/`

);

}

}

export default new TaskService();
```

---

# Step 3

## Task List Page

```tsx
import TaskList

from "@/components/tasks/TaskList";

export default function Page(){

return(

<TaskList/>

)

}
```

---

# Step 4

## TaskList Component

```tsx
"use client";

import { useEffect,useState }

from "react";

import TaskService

from "@/services/task.service";

import TaskCard

from "./TaskCard";

export default function TaskList(){

const[tasks,setTasks]=

useState([]);

async function loadTasks(){

const data=

await TaskService.getAll();

setTasks(data);

}

useEffect(()=>{

loadTasks();

},[]);

return(

<div>

{

tasks.map(task=>(

<TaskCard

key={task.id}

task={task}

refresh={loadTasks}

/>

))

}

</div>

)

}
```

---

# Flow

```text
Page

↓

TaskList

↓

GET

↓

Show Card
```

---

# Step 5

## Task Card

```tsx
"use client";

import DeleteButton

from "./DeleteButton";

export default function TaskCard({

task,

refresh

}:any){

return(

<div>

<h2>

{task.title}

</h2>

<p>

{task.description}

</p>

<DeleteButton

id={task.id}

refresh={refresh}

/>

</div>

)

}
```

---

# Step 6

## Delete Button

```tsx
"use client";

import TaskService

from "@/services/task.service";

export default function DeleteButton({

id,

refresh

}:any){

async function handleDelete(){

await TaskService.delete(id);

refresh();

}

return(

<button

onClick={handleDelete}

>

Delete

</button>

)

}
```

---

# Flow

```text
Delete Button

↓

DELETE API

↓

Refresh List
```

---

# Step 7

## Create Form

```tsx
"use client";

import { useState }

from "react";

import TaskService

from "@/services/task.service";

export default function TaskForm({

refresh

}:any){

const[title,setTitle]=

useState("");

const[description,

setDescription]=

useState("");

async function handleSubmit(){

await TaskService.create({

title,

description

});

refresh();

}

return(

<div>

<input

value={title}

onChange={(e)=>

setTitle(

e.target.value

)

}

/>

<textarea

value={description}

onChange={(e)=>

setDescription(

e.target.value

)

}

/>

<button

onClick={handleSubmit}

>

Save

</button>

</div>

)

}
```

---

# Flow

```text
Form

↓

POST

↓

Database

↓

Reload
```

---

# Step 8

## Edit Page

```tsx
"use client";

import {

useEffect,

useState

}

from "react";

import TaskService

from "@/services/task.service";

export default function EditTask({

id

}:{

id:number

}){

const[task,setTask]=

useState<any>();

useEffect(()=>{

TaskService

.getOne(id)

.then(setTask);

},[]);

async function save(){

await TaskService.update(

id,

task

);

}

return(

<div>

<input

value={task?.title||""}

onChange={(e)=>

setTask({

...task,

title:e.target.value

})

}

/>

<button

onClick={save}

>

Update

</button>

</div>

)

}
```

---

# Step 9

## Details Page

```tsx
import TaskService

from "@/services/task.service";

export default async function Page({

params

}:any){

const task=

await TaskService.getOne(

params.id

);

return(

<div>

<h1>

{task.title}

</h1>

<p>

{task.description}

</p>

</div>

)

}
```

---

# CRUD Flow

```text
List

↓

GET

↓

Card

----------------

Create

↓

POST

↓

Reload

----------------

Edit

↓

PUT

↓

Reload

----------------

Delete

↓

DELETE

↓

Reload
```

---

# Production Flow

```text
Task Page

↓

TaskList

↓

TaskCard

↓

TaskService

↓

Axios

↓

DRF

↓

Database
```

---

# Error Handling

```tsx
try{

await TaskService.create(data);

}catch(error){

console.log(error);

}
```

---

# Loading

```tsx
const[loading,

setLoading]=

useState(false);
```

```tsx
setLoading(true);

await TaskService.create(data);

setLoading(false);
```

---

# Confirmation

```tsx
if(

confirm(

"Delete Task?"

)

){

await TaskService.delete(id);

}
```

---

# Better Architecture

```text
Task Page

↓

TaskList

↓

TaskForm

↓

TaskTable

↓

TaskCard

↓

DeleteButton
```

---

# Production Folder

```text
components/

tasks/

TaskForm

TaskTable

TaskCard

TaskModal

DeleteButton

TaskStatus
```

---

# Interview Questions

### PUT এবং PATCH এর পার্থক্য?

PUT পুরো Resource Update করে।

PATCH কিছু Field Update করে।

---

### Service Layer কেন?

API Logic আলাদা রাখার জন্য।

---

### CRUD কী?

Create

Read

Update

Delete

---

### কেন Component থেকে সরাসরি Axios Call করা উচিত না?

Maintainability, Reusability এবং Testing সহজ করার জন্য।

---

# ❌ এই Phase-এ একটি গুরুত্বপূর্ণ সমস্যা আছে

আমি ইচ্ছা করেই একটি সাধারণ CRUD flow দেখিয়েছি, কিন্তু **এটি Production-এর জন্য যথেষ্ট নয়**।

কারণ:

- `useEffect + useState + refresh()` pattern বড় project-এ scale করে না।
- Form validation নেই।
- Error UI নেই।
- Loading state যথেষ্ট ভালো নয়।
- Re-fetching manual।
- Optimistic update নেই।

---

# ✅ Production Version (Phase 5 থেকে)

আমরা এই CRUD-কে upgrade করব:

- ✅ React Hook Form
- ✅ Zod Validation
- ✅ Generic Form Component
- ✅ Loading Button
- ✅ Toast Notification
- ✅ Search
- ✅ Pagination
- ✅ Server Components + Client Components-এর সঠিক ব্যবহার
- ✅ Better Error Handling
- ✅ Reusable Data Table
- ✅ Reusable Modal
- ✅ Clean Architecture

এটাই হবে এমন একটি structure যা বড় DRF + Next.js project-এ ব্যবহার করা যায়।

---
দারুণ। এখন থেকে আমরা **Senior Developer Level** Architecture ব্যবহার করব।

> **Phase 1-4**-এ আমি ইচ্ছা করে সহজ CRUD দেখিয়েছি।
>
> **Production-এ কেউ এভাবে Project করে না।**

এখন আমরা Professional Architecture-এ যাব।

---

# Phase 5: Production Forms (React Hook Form + Zod)

## Problem

আমাদের আগের Form

```tsx
const [title, setTitle] = useState("");
const [description, setDescription] = useState("");
```

তারপর

```tsx
await TaskService.create({
    title,
    description
});
```

এটা ছোট Project-এর জন্য ঠিক আছে।

Production-এ নয়।

---

# Production Form

আমরা ব্যবহার করব

```text
React Hook Form

+

Zod

+

Reusable Component
```

---

# Architecture

```text
Page

↓

TaskForm

↓

React Hook Form

↓

Zod Validation

↓

TaskService

↓

Axios

↓

DRF
```

---

# Install

```bash
npm install react-hook-form

npm install zod

npm install @hookform/resolvers
```

---

# Folder

```
src

components

    forms

        TaskForm.tsx

schemas

    task.schema.ts

services

task.service.ts
```

---

# Step 1

## Schema

```ts
// schemas/task.schema.ts

import { z } from "zod";

export const taskSchema = z.object({

    title: z
        .string()
        .min(3, "Minimum 3 characters"),

    description: z
        .string()
        .min(10, "Minimum 10 characters")

});

export type TaskFormData =
    z.infer<typeof taskSchema>;
```

---

Flow

```
User Input

↓

Zod

↓

Valid?

↓

Yes

↓

Submit
```

---

# Step 2

## Task Form

```tsx
"use client";

import { useForm } from "react-hook-form";

import {

zodResolver

} from "@hookform/resolvers/zod";

import {

taskSchema,

TaskFormData

}

from "@/schemas/task.schema";

import TaskService

from "@/services/task.service";

export default function TaskForm(){

const{

register,

handleSubmit,

formState:{errors}

}=useForm<TaskFormData>({

resolver:

zodResolver(taskSchema)

});

async function onSubmit(

data:TaskFormData

){

await TaskService.create(data);

}

return(

<form

onSubmit={

handleSubmit(onSubmit)

}

>

<input

{...register("title")}

/>

<p>

{errors.title?.message}

</p>

<textarea

{...register(

"description"

)}

/>

<p>

{

errors.description?.message

}

</p>

<button>

Save

</button>

</form>

)

}
```

---

# register()

আগে

```tsx
<input

value={title}

onChange={...}

/>
```

এখন

```tsx
<input

{...register("title")}

/>
```

React Hook Form নিজেই সব Handle করবে।

---

# Validation

ধরি User লিখল

```
ab
```

Schema

```ts
title

↓

minimum

3
```

Result

```
Minimum 3 characters
```

---

# Error UI

```tsx
<p

className="text-red-500"

>

{errors.title?.message}

</p>
```

---

# Submit Flow

```
User

↓

Click Save

↓

Validation

↓

Passed

↓

API

↓

Success
```

---

# Loading Button

```tsx
const{

formState:{

isSubmitting

}

}=useForm();
```

Button

```tsx
<button

disabled={isSubmitting}

>

{

isSubmitting

?

"Saving..."

:

"Save"

}

</button>
```

---

Flow

```
Save

↓

Saving...

↓

Done
```

---

# Reset Form

```tsx
const{

reset

}=useForm();
```

After Submit

```tsx
await TaskService.create(data);

reset();
```

---

# Reusable Input

Production-এ

আমরা Input বারবার লিখি না।

```
components

ui

Input.tsx
```

```tsx
interface Props{

label:string;

error?:string;

register:any;

}

export default function Input({

label,

error,

register

}:Props){

return(

<div>

<label>

{label}

</label>

<input

{...register}

/>

<p>

{error}

</p>

</div>

)

}
```

---

ব্যবহার

```tsx
<Input

label="Title"

register={

register("title")

}

error={

errors.title?.message

}

/>
```

---

Production-এ ১০০টা Form হলেও একই Input Component।

---

# Reusable TextArea

একইভাবে

```
TextArea

Select

Checkbox

DatePicker
```

সব Reusable।

---

# Form Folder

```
components

forms

TaskForm.tsx

ui

Input.tsx

TextArea.tsx

Button.tsx

Select.tsx
```

---

# Service

```tsx
async function onSubmit(

data

){

await TaskService.create(data);

}
```

Component কখনো

```tsx
axios.post(...)
```

করবে না।

---

# Flow

```
TaskForm

↓

Validation

↓

TaskService

↓

Axios

↓

DRF

↓

Database
```

---

# Edit Form

Create

```tsx
<TaskForm/>
```

Edit

```tsx
<TaskForm

defaultValues={task}

/>
```

একই Form

দুই জায়গায়।

---

# Generic Form

Production-এ

```
Create User

Create Product

Create Hotel

Create Task
```

সব Form একই Pattern।

---

# Best Practice

❌

```
useState

useState

useState

useState
```

১০০টা Field?

অসম্ভব।

---

✅

```
React Hook Form
```

---

❌

```
if(title.length<3)
```

---

✅

```
Zod
```

---

❌

```
axios.post
```

Component-এর ভিতরে।

---

✅

```
TaskService.create()
```

---

# Interview Questions

### React Hook Form কেন?

কম re-render, ভালো performance, সহজ form management।

---

### Zod কেন?

Type-safe validation এবং reusable schema।

---

### Resolver কী?

React Hook Form-কে Zod validation-এর সাথে connect করে।

---

### register() কী?

Input-কে React Hook Form-এর সাথে register করে।

---

### isSubmitting কী?

Form submit হওয়ার সময় loading state দেয়।

---

# Final Architecture

```
Page

↓

TaskForm

↓

Input

↓

React Hook Form

↓

Zod

↓

TaskService

↓

Axios

↓

DRF
```

---

# ❌ কিন্তু এখনও Production না

আমাদের এখনও নেই

- Toast
- Modal
- Pagination
- Search
- Generic Table
- Error Boundary
- Role Permission
- Refresh Token
- Middleware
- TanStack Query
- Server Components Strategy

---

# 🚀 এখান থেকেই Course আরও Advanced হবে

**Phase 6** থেকে আমরা Senior React/Next.js Developer-দের Architecture ব্যবহার করব।

## Phase 6 Topics

- ✅ TanStack Query (React Query)
- ✅ Auto Refetch
- ✅ Cache
- ✅ Optimistic Update
- ✅ Mutation
- ✅ Query Invalidation
- ✅ Loading & Error States
- ✅ Pagination
- ✅ Infinite Scroll
- ✅ Search & Filter

> **একটি গুরুত্বপূর্ণ পরামর্শ:** যদি তোমার Next.js frontend **শুধু DRF API consume করে**, তাহলে **TanStack Query (React Query)** শেখা খুবই মূল্যবান। এটি API data caching, loading state, error handling, automatic refetch, mutation, এবং cache invalidation অনেক সহজ করে দেয়। এটি production React application-এ বহুল ব্যবহৃত একটি library।

---
দারুণ। এখন থেকে আমরা **Senior Frontend Engineer** লেভেলের Architecture ব্যবহার করব।

> **Phase 6 = TanStack Query (React Query)**

এটি Next.js + DRF-এর জন্য সবচেয়ে গুরুত্বপূর্ণ library-গুলোর একটি।

---

# কেন TanStack Query?

আগে আমরা লিখেছিলাম:

```tsx
"use client";

const [tasks, setTasks] = useState([]);

useEffect(() => {
    loadTasks();
}, []);
```

Problem:

- ❌ Manual Loading
- ❌ Manual Error Handling
- ❌ Manual Refresh
- ❌ Manual Cache
- ❌ Duplicate Requests

Production-এ আমরা এগুলো নিজেরা লিখি না।

---

# Solution

```text
TanStack Query

↓

API Fetch

↓

Cache

↓

Auto Refetch

↓

UI Update
```

---

# Install

```bash
npm install @tanstack/react-query
```

Devtools (optional)

```bash
npm install @tanstack/react-query-devtools
```

---

# Folder Structure

```text
src/

providers/
    QueryProvider.tsx

hooks/
    useTasks.ts
    useTask.ts

services/
    task.service.ts

components/
    tasks/
```

---

# Step 1: Query Provider

`src/providers/QueryProvider.tsx`

```tsx
"use client";

import {
  QueryClient,
  QueryClientProvider,
} from "@tanstack/react-query";

import { ReactNode, useState } from "react";

export default function QueryProvider({
  children,
}: {
  children: ReactNode;
}) {
  const [queryClient] = useState(
    () => new QueryClient()
  );

  return (
    <QueryClientProvider client={queryClient}>
      {children}
    </QueryClientProvider>
  );
}
```

---

# Step 2: Root Layout

```tsx
import QueryProvider from "@/providers/QueryProvider";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html>
      <body>
        <QueryProvider>
          {children}
        </QueryProvider>
      </body>
    </html>
  );
}
```

এখন পুরো App Query ব্যবহার করতে পারবে।

---

# Step 3: Service

```ts
import api from "@/lib/axios";

class TaskService {
  async getAll() {
    const res = await api.get("/tasks/");
    return res.data;
  }
}

export default new TaskService();
```

---

# Step 4: Custom Hook

`hooks/useTasks.ts`

```tsx
"use client";

import { useQuery } from "@tanstack/react-query";
import TaskService from "@/services/task.service";

export function useTasks() {
  return useQuery({
    queryKey: ["tasks"],
    queryFn: () => TaskService.getAll(),
  });
}
```

---

# Step 5: Component

```tsx
"use client";

import { useTasks } from "@/hooks/useTasks";

export default function TaskList() {
  const {
    data,
    isLoading,
    error,
  } = useTasks();

  if (isLoading) {
    return <p>Loading...</p>;
  }

  if (error) {
    return <p>Error</p>;
  }

  return (
    <div>
      {data.map((task: any) => (
        <p key={task.id}>
          {task.title}
        </p>
      ))}
    </div>
  );
}
```

দেখো,

`useEffect()` নেই।

`useState()` নেই।

---

# Flow

```text
TaskList

↓

useTasks()

↓

React Query

↓

TaskService

↓

Axios

↓

DRF
```

---

# Caching

প্রথমবার

```text
Server

↓

Tasks
```

দ্বিতীয়বার

```text
Cache

↓

Instant
```

আবার API Call হবে না (যদি Cache Valid থাকে)।

---

# Query Key

```tsx
queryKey: ["tasks"]
```

মানে

```text
Cache Name

↓

tasks
```

Single Task

```tsx
queryKey: ["task", id]
```

Example

```tsx
useQuery({
    queryKey:["task",5],
    queryFn:()=>TaskService.getOne(5)
})
```

---

# Create Task (Mutation)

আগে

```tsx
await TaskService.create(data);
```

এখন

```tsx
import { useMutation } from "@tanstack/react-query";
```

```tsx
const mutation = useMutation({
  mutationFn: TaskService.create,
});
```

Submit

```tsx
mutation.mutate({
  title: "Learn Next",
});
```

---

# Loading

```tsx
mutation.isPending
```

Button

```tsx
<button disabled={mutation.isPending}>
  Save
</button>
```

---

# Success

```tsx
useMutation({
  mutationFn: TaskService.create,

  onSuccess() {
    console.log("Saved");
  },
});
```

---

# Refresh List Automatically

আগে

```tsx
loadTasks();
```

Production-এ

```tsx
queryClient.invalidateQueries({
    queryKey:["tasks"]
});
```

মানে

```text
Create Task

↓

Invalidate Cache

↓

Auto GET

↓

Updated List
```

---

# Complete Example

```tsx
"use client";

import { useMutation, useQueryClient } from "@tanstack/react-query";

const queryClient = useQueryClient();

const mutation = useMutation({
  mutationFn: TaskService.create,

  onSuccess: () => {
    queryClient.invalidateQueries({
      queryKey: ["tasks"],
    });
  },
});
```

এখন Create করার পরে List নিজে থেকেই Update হবে।

---

# Delete

```tsx
const mutation = useMutation({
    mutationFn: TaskService.delete,

    onSuccess(){

        queryClient.invalidateQueries({
            queryKey:["tasks"]
        });

    }

});
```

Delete

↓

List Auto Refresh

---

# Update

একই Pattern

```tsx
mutationFn:

TaskService.update
```

---

# Optimistic Update

Production-এ

User

↓

Delete Click

↓

UI থেকে সাথে সাথে Remove

↓

API পরে Call

↓

Success

↓

Done

User অপেক্ষা করে না।

---

# Retry

যদি Network Error

React Query

↓

Retry

↓

Success

নিজেই Handle করতে পারে।

---

# Background Refetch

User

↓

Tab Change

↓

Back

↓

Auto Refresh

---

# Final Architecture

```text
Page

↓

Component

↓

Custom Hook

↓

React Query

↓

TaskService

↓

Axios

↓

DRF
```

---

# Folder Structure

```text
src/

providers/
    QueryProvider.tsx

hooks/
    useTasks.ts
    useTask.ts

services/
    task.service.ts

components/
    TaskList.tsx

schemas/

types/
```

---

# Best Practice

❌

```tsx
useEffect()

↓

Axios

↓

setState()
```

---

✅

```tsx
useQuery()

↓

TaskService

↓

React Query
```

---

# Interview Questions

### React Query কী?

Server State Management Library।

---

### Query Key কী?

Cache Identifier।

---

### Mutation কী?

POST / PUT / PATCH / DELETE Operations।

---

### invalidateQueries() কী?

পুরনো Cache Invalid করে আবার Data Fetch করে।

---

### useQuery() কী?

GET Request Handle করে।

---

### useMutation() কী?

Create, Update, Delete Handle করে।

---

# Senior Developer Architecture

```text
Browser

↓

Page

↓

Component

↓

Custom Hook

↓

React Query

↓

Task Service

↓

Axios

↓

Interceptor

↓

DRF

↓

Database
```

---

## ⚠️ Next.js App Router-এ একটি গুরুত্বপূর্ণ বিষয়

React Query খুব শক্তিশালী হলেও **সব GET request-এর জন্য এটি ব্যবহার করতে হবে—এমন নয়।**

সাধারণ নিয়ম:

- **Server Component** → SEO, public page, initial data, dashboard summary ইত্যাদির জন্য `async` + `fetch()` ব্যবহার করা ভালো।
- **Client Component** → User interaction, search, filter, pagination, live update, CRUD-এর জন্য React Query খুব উপযোগী।

অর্থাৎ Next.js App Router-এ **Server Components এবং React Query একসাথে ব্যবহার করাই production best practice**।

---

# 🚀 পরবর্তী Phase (Phase 7)

Phase 7-এ আমরা শিখব:

- Server Components vs Client Components
- কখন `fetch()` ব্যবহার করবে
- কখন React Query ব্যবহার করবে
- SSR, SSG, ISR
- Hydration
- Suspense
- Streaming
- Loading UI
- Error Boundary

এটি Next.js App Router-এর সবচেয়ে গুরুত্বপূর্ণ অধ্যায়গুলোর একটি।

--------
চমৎকার। **Phase 7** হচ্ছে পুরো Next.js-এর **সবচেয়ে গুরুত্বপূর্ণ Phase**।

> **যদি এই Phase ভালোভাবে বুঝতে পারো, তাহলে Next.js-এর ৮০% Architecture বুঝে যাবে।**

---

# Phase 7: Server Components vs Client Components

অনেকেই ভুল করে পুরো App-এ

```tsx
"use client";
```

লিখে ফেলে।

এটা **React App** বানানোর মতো।

**Next.js এভাবে ব্যবহার করার জন্য তৈরি হয়নি।**

---

# Golden Rule

```text
Server Component
        │
        ▼
Initial Data Fetch

SEO

Static Page

Dashboard

Public Data

────────────────────

Client Component
        │
        ▼
Button

Form

Modal

Search

Filter

Pagination

Dropdown

State

Animation
```

---

# Example Project

```text
Dashboard

↓

Statistics

↓

Tasks

↓

Search

↓

Create Task

↓

Delete Task
```

---

# Folder

```text
app/

dashboard/
      page.tsx

components/

DashboardStats.tsx

TaskList.tsx

SearchBox.tsx

TaskForm.tsx
```

---

# Dashboard Page

```tsx
import DashboardStats from "@/components/DashboardStats";
import TaskList from "@/components/TaskList";

export default function Dashboard() {

    return (
        <>
            <DashboardStats />
            <TaskList />
        </>
    );
}
```

Notice

```tsx
page.tsx
```

এখানে

```tsx
"use client";
```

নেই।

কারণ এটি

Server Component।

---

# Dashboard Stats

```tsx
import TaskService
from "@/services/task.service";

export default async function DashboardStats(){

const stats=

await TaskService.getStatistics();

return(

<div>

Total:

{stats.total}

</div>

);

}
```

Server থেকেই Data আসছে।

Browser API Call করছে না।

---

Flow

```text
Browser

↓

Next.js Server

↓

DRF

↓

HTML Ready

↓

Browser
```

---

# সুবিধা

✅ Fast

✅ SEO

✅ Secure

✅ Less JavaScript

---

# এবার Search

Search-এ

```text
Typing

↓

State

↓

Event

↓

API
```

এগুলো লাগবে।

অর্থাৎ

Client Component।

---

```tsx
"use client";

import { useState } from "react";

export default function SearchBox(){

const[search,setSearch]=

useState("");

return(

<input

value={search}

onChange={(e)=>

setSearch(

e.target.value

)

}

/>

);

}
```

---

# Rule

```text
Typing?

↓

Client
```

---

# Form

```tsx
"use client";
```

কারণ

```text
Input

↓

Button

↓

Submit
```

সব Client Event।

---

# Delete Button

```tsx
"use client";

export default function DeleteButton(){

return(

<button>

Delete

</button>

);

}
```

কারণ

```text
Click

↓

API
```

---

# Modal

Modal

↓

Open

↓

Close

↓

Animation

সব Client।

---

# Pagination

Page Change

↓

Click

↓

API

↓

Update

Client।

---

# Table

Table যদি শুধু Show করে

```text
Tasks
```

Server।

যদি

```text
Sort

Search

Checkbox

Selection
```

থাকে

↓

Client।

---

# Hybrid Architecture

Production-এ

```text
Dashboard Page (Server)

│

├── Dashboard Stats (Server)

│

├── Recent Tasks (Server)

│

├── SearchBox (Client)

│

├── Filter (Client)

│

├── TaskTable (Client)

│

└── Create Button (Client)
```

এটাই Best Practice।

---

# Server Fetch

```tsx
export default async function Page(){

const tasks=

await TaskService.getAll();

return(

<div>

...

</div>

);

}
```

---

# Client Fetch

```tsx
"use client";

const{

data

}=useTasks();
```

---

# কখন কোনটা?

## Server

```text
Home

About

Blog

Dashboard

Product

Category

Profile

Statistics
```

---

## Client

```text
Search

Pagination

CRUD

Button

Input

Dropdown

Calendar

Chart

Toast

Modal
```

---

# Common Mistake

❌

```tsx
"use client";

export default function Page(){

...
}
```

সব Page Client করে ফেলা।

---

Production-এ

```text
90%

Server

10%

Client
```

---

# Another Example

Hotel System

```text
Hotels

↓

Server
```

Hotel Search

```text
Search

↓

Client
```

Booking Form

```text
Form

↓

Client
```

Hotel Details

```text
Server
```

Review Button

```text
Client
```

---

# Farm Management

Dashboard

↓

Server

Charts

↓

Client

Statistics

↓

Server

Add Cow

↓

Client

Delete Cow

↓

Client

Cow List

↓

Server

---

# Task Management

```text
Dashboard

↓

Server

Task List

↓

Server

Search

↓

Client

Task Form

↓

Client

Delete

↓

Client

Task Details

↓

Server
```

---

# Data Flow

```text
Browser

↓

Server Component

↓

DRF

↓

HTML

↓

Browser

↓

Client Component

↓

User Interaction

↓

API

↓

Update UI
```

---

# Interview Questions

### Server Component কী?

Server-এ Render হওয়া React Component।

---

### Client Component কী?

Browser-এ Render হওয়া Component।

---

### কেন Server Component?

SEO, Performance, Security, Less JS।

---

### কেন Client Component?

State, Event, Animation, Form।

---

### সব Page-এ "use client" দেব?

না।

যেখানে দরকার শুধু সেখানে।

---

# Senior Developer Rule

```text
Data Display

↓

Server

--------------

User Interaction

↓

Client
```

এই একটি Rule মনে রাখলেই ৯০% Decision নিতে পারবে।

---

# Final Architecture

```text
Dashboard

(Server)

│

├── Stats (Server)

├── Recent Tasks (Server)

├── Search (Client)

├── Filter (Client)

├── Task Form (Client)

├── Delete Button (Client)

└── Modal (Client)
```

---

# 🎯 Phase 7 Checklist

- ✅ Server Components
- ✅ Client Components
- ✅ Hybrid Architecture
- ✅ Data Fetching Strategy
- ✅ Forms
- ✅ Search
- ✅ Pagination
- ✅ CRUD
- ✅ Performance Best Practices

---

# 🚀 Phase 8 (সবচেয়ে Advanced)

Phase 8-এ আমরা শিখব **Next.js Rendering Strategy**:

- SSR (Server-Side Rendering)
- SSG (Static Site Generation)
- ISR (Incremental Static Regeneration)
- Dynamic Rendering
- `revalidate`
- `cache`
- `no-store`
- Route Segment Config
- Streaming
- Suspense
- Loading UI

এটি Next.js-এর Rendering Engine পুরোপুরি বুঝতে সাহায্য করবে এবং Production Application-এ কখন কোন Rendering Strategy ব্যবহার করতে হবে তা পরিষ্কার করে দেবে।


---------




দারুণ। **Phase 8** হচ্ছে **Next.js Rendering Mastery**।

> এই Phase ভালোভাবে বুঝলে তুমি Next.js-এর Data Fetching এবং Rendering-এর সিদ্ধান্ত নিজেই নিতে পারবে।

---

# Phase 8: Rendering Strategy

Next.js App Router-এ একই `fetch()` বিভিন্নভাবে কাজ করতে পারে।

```tsx
await fetch("http://localhost:8000/api/tasks");
```

প্রশ্ন হলো:

- এটা কি প্রতিবার Server-এ যাবে?
- Cache হবে?
- Static হবে?
- Dynamic হবে?

এর উত্তর নির্ভর করে Rendering Strategy-এর উপর।

---

# Next.js Rendering Types

```text
                Next.js

                    │

     ┌──────────────┼──────────────┐

     │              │              │

    SSG            SSR            ISR

     │              │              │

 Static         Dynamic        Static + Refresh

                    │
                    ▼

           Client-side Fetching
```

---

# 1. Static Rendering (SSG)

ধরো তোমার একটি **About Page** আছে।

DRF API

```http
GET /api/company/
```

Response

```json
{
  "name": "ABC Company",
  "phone": "0123456789"
}
```

Page

```tsx
export default async function AboutPage() {
  const res = await fetch(
    "http://localhost:8000/api/company/"
  );

  const company = await res.json();

  return <h1>{company.name}</h1>;
}
```

যদি Data খুব কম পরিবর্তন হয়,

Next.js এটিকে **Static** বানাতে পারে।

Flow

```text
Build Time

↓

Fetch API

↓

Generate HTML

↓

Serve HTML
```

---

# কখন ব্যবহার করবে?

- About
- Contact
- Privacy Policy
- Terms
- FAQ

---

# 2. Dynamic Rendering (SSR)

ধরো

```http
GET /api/profile/
```

প্রতি User-এর Data আলাদা।

```tsx
export default async function ProfilePage() {
  const res = await fetch(
    "http://localhost:8000/api/profile/",
    {
      cache: "no-store",
    }
  );

  const profile = await res.json();

  return <h1>{profile.name}</h1>;
}
```

`cache: "no-store"`

মানে

```text
Request

↓

Always API

↓

Always Fresh Data
```

---

# কখন?

- Dashboard
- User Profile
- Notifications
- Orders
- Banking

---

# 3. ISR (Incremental Static Regeneration)

ধরো Blog।

প্রতি মিনিটে Update হতে পারে।

```tsx
export default async function BlogPage() {
  const res = await fetch(
    "http://localhost:8000/api/blogs/",
    {
      next: {
        revalidate: 60,
      },
    }
  );

  const blogs = await res.json();

  return <div>...</div>;
}
```

মানে

```text
First Request

↓

Cache

↓

60 sec

↓

Auto Refresh
```

---

# কখন?

- Blog
- News
- Products
- Categories
- Events

---

# Summary

| Type | Data |
|-------|------|
| Static | Rarely changes |
| ISR | Changes every few minutes |
| SSR | Always changes |

---

# cache Options

## Default

```tsx
await fetch(url);
```

Next.js সিদ্ধান্ত নেবে।

---

## no-store

```tsx
await fetch(url, {
  cache: "no-store",
});
```

Always Fresh

---

## force-cache

```tsx
await fetch(url, {
  cache: "force-cache",
});
```

Always Cache

---

# revalidate

```tsx
await fetch(url, {
  next: {
    revalidate: 30,
  },
});
```

৩০ সেকেন্ড পরে Cache Refresh।

---

# Dashboard Example

```text
Dashboard

│

├── Statistics

├── Recent Tasks

├── Notifications

├── Profile
```

Statistics

```text
ISR
```

Profile

```text
SSR
```

Notification

```text
SSR
```

Company Logo

```text
SSG
```

---

# Hotel System

Home

↓

SSG

Hotels

↓

ISR

Hotel Details

↓

ISR

Booking

↓

SSR

Profile

↓

SSR

---

# Farm Management

Cow List

↓

SSR

Dashboard Statistics

↓

ISR

About Farm

↓

SSG

Milk Report

↓

SSR

---

# DRF + Next.js

DRF শুধু JSON দেয়।

```text
DRF

↓

JSON

↓

Next.js

↓

Render Strategy

↓

Browser
```

Rendering Next.js-এর দায়িত্ব।

---

# Streaming

আগে

```text
Wait All Data

↓

Render
```

এখন

```text
Header

↓

Sidebar

↓

Main

↓

Chart
```

যেটা Ready হবে আগে, সেটা আগে Render হবে।

---

# Suspense

```tsx
import { Suspense } from "react";

<Suspense fallback={<p>Loading...</p>}>
  <TaskList />
</Suspense>
```

User Loading UI দেখবে।

---

# loading.tsx

```text
app/

tasks/

loading.tsx
```

```tsx
export default function Loading() {
  return <h1>Loading...</h1>;
}
```

Page Load হওয়ার সময় Next.js নিজেই এটি দেখাবে।

---

# error.tsx

```text
app/

tasks/

error.tsx
```

```tsx
"use client";

export default function Error() {
  return <h1>Something went wrong</h1>;
}
```

যদি Error হয়,

এই Page দেখাবে।

---

# Final Rendering Decision

```text
Does Data Change?

      │

      ▼

Rare?

↓

SSG

------------------

Changes Every Minute?

↓

ISR

------------------

Changes Every Request?

↓

SSR

------------------

User Interaction?

↓

Client Component
```

---

# Production Example

Task Management

```text
Login

↓

SSR

Dashboard

↓

SSR

Statistics

↓

ISR

Task Details

↓

SSR

Company Info

↓

SSG

Search

↓

Client

Task Form

↓

Client

Delete

↓

Client
```

---

# Interview Questions

### SSG কী?

Build Time-এ Page Generate হয়।

---

### SSR কী?

Request-এর সময় Page Generate হয়।

---

### ISR কী?

Static Page নির্দিষ্ট সময় পর Revalidate হয়।

---

### cache: "no-store" কী?

সবসময় Fresh Data Fetch করে।

---

### revalidate কী?

Cache কতক্ষণ Valid থাকবে তা নির্ধারণ করে।

---

# 🎯 Phase 8 Checklist

- ✅ SSG
- ✅ SSR
- ✅ ISR
- ✅ Cache
- ✅ no-store
- ✅ revalidate
- ✅ Streaming
- ✅ Suspense
- ✅ loading.tsx
- ✅ error.tsx

---

# একটি গুরুত্বপূর্ণ সংশোধন

আগে Pages Router-এ SSR/SSG আলাদা API (`getServerSideProps`, `getStaticProps`) দিয়ে করা হতো।

**App Router-এ** Next.js `fetch()`-এর cache behavior, `revalidate`, route configuration এবং Dynamic APIs ব্যবহার করে Rendering Strategy নির্ধারণ করে। তাই App Router-এ মূল বিষয় হলো **Data Fetching Strategy**, শুধু SSR/SSG নাম মুখস্থ করা নয়।

---

## 🚀 পরবর্তী Phase (Phase 9): Advanced Data Fetching & Server Actions

Phase 9-এ আমরা শিখব:

- Server Actions
- Form Actions
- `useActionState`
- `useOptimistic`
- Optimistic UI
- `revalidatePath()`
- `revalidateTag()`
- Cache Tags
- Server Action + DRF Integration
- কখন Server Action ব্যবহার করবে, আর কখন সরাসরি DRF API call করবে

এটি Next.js 15-এর সবচেয়ে আধুনিক Data Mutation Pattern।

---
চমৎকার। এখন আমরা **Phase 9**-এ আসলাম।

এটি **Next.js 15-এর সবচেয়ে Advanced Topic**।

তবে এখানে একটি গুরুত্বপূর্ণ বিষয় আছে।

> **তুমি যেহেতু Backend হিসেবে DRF ব্যবহার করছ, তাই Server Actions সব জায়গায় ব্যবহার করবে না।**

অনেক Tutorial-এ বলে Server Actions দিয়ে সব CRUD করো। **DRF Backend থাকলে সেটা Best Practice নয়।**

---

# Phase 9: Server Actions + DRF Integration

প্রথমে বুঝি Architecture।

## Option 1 (Pure Next.js)

```text
Browser
    │
    ▼
Server Action
    │
    ▼
Database
```

এটা তখন হয় যখন Database Next.js নিজেই ব্যবহার করছে (যেমন Prisma)।

---

## Option 2 (তোমার ক্ষেত্রে)

```text
Browser

↓

Next.js

↓

Server Action

↓

DRF API

↓

PostgreSQL
```

অথবা

```text
Browser

↓

Client Component

↓

Axios

↓

DRF API

↓

Database
```

---

# কখন Server Action ব্যবহার করবে?

যদি

- Contact Form
- Newsletter
- Feedback
- Contact Email

এ ধরনের ছোট Form হয়।

Example

```tsx
"use server";

export async function submitContact(formData: FormData) {
  const name = formData.get("name");

  await fetch("http://localhost:8000/api/contact/", {
    method: "POST",
    body: JSON.stringify({
      name,
    }),
  });
}
```

---

# কিন্তু Task CRUD?

তুমি এখন করছ

```text
Task

↓

Create

Update

Delete
```

এখানে

আমি Server Action ব্যবহার করব না।

আমি ব্যবহার করব

```text
React Hook Form

↓

React Query Mutation

↓

Axios

↓

DRF
```

কারণ

DRF Already API।

---

# Best Architecture

```text
Client Form

↓

React Hook Form

↓

React Query

↓

Axios

↓

DRF
```

এটাই Production।

---

# তাহলে Server Action শিখব কেন?

কারণ

সব Project DRF হয় না।

আর কিছু কিছু কাজে খুব Useful।

---

# Example

ধরি

Newsletter

```tsx
<form action={subscribe}>
```

Server Action

```tsx
"use server";

export async function subscribe(
    formData: FormData
){

const email=

formData.get("email");

console.log(email);

}
```

এখানে Client JS লাগছে না।

---

# useActionState

আগে

```tsx
const [loading,setLoading]
```

এখন

```tsx
const [state,action,isPending]
```

সব Built-in।

---

Example

```tsx
const [state,formAction] =

useActionState(
loginAction,
null
);
```

---

# Form

```tsx
<form action={formAction}>
```

কোন

```tsx
onSubmit
```

নেই।

---

# revalidatePath()

ধরি

Dashboard

↓

New Task

↓

Dashboard আবার Load।

```tsx
import {

revalidatePath

}

from "next/cache";

revalidatePath("/dashboard");
```

এখন Dashboard Cache Refresh।

---

Flow

```text
Create Task

↓

revalidatePath()

↓

Fresh Dashboard
```

---

# revalidateTag()

ধরি

```text
Tasks

Projects

Users
```

প্রত্যেকটার Tag আছে।

```tsx
fetch(url,{

next:{

tags:["tasks"]

}

});
```

Update

↓

```tsx
revalidateTag("tasks");
```

শুধু

Tasks Cache Update হবে।

---

# useOptimistic()

আগে

```text
Click Save

↓

Wait

↓

API

↓

UI
```

এখন

```text
Click Save

↓

UI Update

↓

API

↓

Done
```

User অপেক্ষা করে না।

---

Example

```tsx
const [

optimisticTasks,

addTask

]

=

useOptimistic(tasks);
```

---

# Flow

```text
User

↓

Click

↓

Optimistic UI

↓

API

↓

Success
```

---

# DRF Project-এ ব্যবহার

তোমার

Farm Management

↓

Hotel

↓

ERP

↓

Task

সবগুলোতে

আমি ব্যবহার করব

```text
React Hook Form

↓

React Query

↓

Axios

↓

DRF
```

---

Server Action

আমি রাখব

```text
Contact

Feedback

Newsletter

OTP Verify

Webhook
```

---

# Final Architecture

```text
Task Form

↓

React Hook Form

↓

React Query

↓

Axios

↓

DRF
```

---

# Server Action Architecture

```text
Form

↓

Server Action

↓

DRF

↓

Database
```

---

# কোনটা Faster?

DRF Project-এ

```text
React Query
```

Better।

কারণ

Already REST API আছে।

---

# Interview Questions

## Server Action কী?

Server-এ Execute হওয়া Function।

---

## "use server" কী?

Function-কে Server Action বানায়।

---

## revalidatePath() কী?

একটি Route-এর Cache Refresh করে।

---

## revalidateTag() কী?

নির্দিষ্ট Tag-এর Cache Refresh করে।

---

## useOptimistic() কী?

Optimistic UI Update।

---

# Production Decision Table

| Feature | Best Choice |
|----------|-------------|
| Login | React Hook Form + Axios + DRF |
| CRUD | React Query + Axios |
| Search | React Query |
| Pagination | React Query |
| File Upload | Axios |
| Contact Form | Server Action (optional) |
| Newsletter | Server Action |
| Dashboard | Server Component |
| Statistics | ISR |

---

# ⭐ Senior Developer Rule

যদি Backend **DRF** হয়:

```text
Next.js

↓

React Query

↓

Axios

↓

DRF
```

যদি Backend **Next.js নিজেই** হয়:

```text
Next.js

↓

Server Action

↓

Database
```

---

# 🎯 এখন তুমি যা শিখেছ

তুমি এখন জানো:

- ✅ Next.js Folder Structure
- ✅ Data Fetching
- ✅ Axios
- ✅ DRF Integration
- ✅ Authentication Flow
- ✅ CRUD Architecture
- ✅ React Hook Form
- ✅ Zod
- ✅ React Query
- ✅ Server vs Client Components
- ✅ Rendering (SSR, ISR, SSG)
- ✅ Server Actions-এর সঠিক ব্যবহার

---

## পরবর্তী ধাপ

এখন আমি তোমাকে **Production-Level Admin Dashboard Architecture (Phase 10)** শেখাতে পারি, যেখানে থাকবে:

- Dynamic Sidebar (Role-based)
- Permission-based Menu
- Dashboard Layout
- Generic Data Table
- Search, Filter, Pagination
- Bulk Delete
- Export (Excel/PDF)
- File Upload
- Reusable Modal
- Toast Notifications
- Theme & Settings
- Production Folder Structure

এটি শিখলে তুমি Hotel Management, Farm Management, ERP, CRM, Hospital Management-এর মতো বড় Frontend Project তৈরি করার মতো Architecture আয়ত্ত করে ফেলবে।

---
চমৎকার। **Phase 10** থেকে আমরা আর শুধু Next.js শিখব না, **Production-Level Frontend Architecture** শিখব।

এটি সেই Architecture যেটা বড় কোম্পানিগুলো (ERP, CRM, Hospital, Hotel, Farm, HRM) ব্যবহার করে।

---

# Phase 10: Production Admin Dashboard Architecture

## Final Architecture

```text
Browser
    │
    ▼
Next.js App Router
    │
    ▼
Layout
    │
    ├── Navbar
    ├── Sidebar
    ├── Breadcrumb
    ├── Footer
    └── Main Content
              │
              ▼
          Feature Module
              │
              ▼
      React Query + Axios
              │
              ▼
            DRF API
              │
              ▼
         PostgreSQL
```

---

# Project Structure

```
src/

app/
│
├── (auth)
│
├── (dashboard)
│     │
│     ├── layout.tsx
│     │
│     ├── dashboard/
│     ├── users/
│     ├── roles/
│     ├── permissions/
│     ├── tasks/
│     ├── settings/
│     └── profile/
│
├── api/
└── layout.tsx

components/
│
├── layout/
│      Sidebar.tsx
│      Navbar.tsx
│      Footer.tsx
│      Breadcrumb.tsx
│
├── ui/
│      Button.tsx
│      Input.tsx
│      Modal.tsx
│      Table.tsx
│      Badge.tsx
│      Pagination.tsx
│      SearchInput.tsx
│
├── common/
│      ConfirmDialog.tsx
│      EmptyState.tsx
│      LoadingSpinner.tsx
│
└── features/
       tasks/
       users/
       roles/

services/

hooks/

schemas/

types/

utils/
```

---

# Dashboard Layout

```
----------------------------------------

Navbar

----------------------------------------

Sidebar      |     Main Content

             |

             |

             |

----------------------------------------

Footer

----------------------------------------
```

---

# Layout Component

```tsx
app/(dashboard)/layout.tsx
```

```tsx
import Sidebar from "@/components/layout/Sidebar";
import Navbar from "@/components/layout/Navbar";

export default function DashboardLayout({
    children,
}: {
    children: React.ReactNode;
}) {
    return (
        <>
            <Navbar />

            <div className="flex">

                <Sidebar />

                <main>

                    {children}

                </main>

            </div>
        </>
    );
}
```

সব Dashboard Page এই Layout ব্যবহার করবে।

---

# Sidebar

```
Dashboard

Tasks

Users

Roles

Permissions

Reports

Settings
```

Production-এ Hardcode করা হয় না।

---

## Sidebar Data

```ts
export const menu = [

{
title:"Dashboard",
url:"/dashboard"
},

{
title:"Tasks",
url:"/tasks"
},

{
title:"Users",
url:"/users"
}

];
```

---

Sidebar

```tsx
menu.map(item=>(
<Link
href={item.url}
>
{item.title}
</Link>
))
```

---

# Role Based Sidebar

Admin

```
Dashboard

Users

Roles

Settings
```

Employee

```
Dashboard

Tasks

Profile
```

Manager

```
Dashboard

Tasks

Reports
```

Flow

```
User

↓

Role

↓

Sidebar

↓

Menu
```

---

# Generic Table

Production-এ

Users

Products

Orders

Hotels

Cows

সব Table একই Component।

```
<Table

columns={columns}

data={tasks}

/>
```

---

Columns

```ts
const columns = [

{
header:"Title",
accessor:"title"
},

{
header:"Status",
accessor:"status"
}

];
```

---

# Generic Pagination

একটাই Component।

```
<Pagination

page={page}

total={20}

onChange={setPage}

/>
```

সব Module-এ ব্যবহার হবে।

---

# Generic Search

```
<SearchInput

value={search}

onChange={setSearch}

/>
```

---

Flow

```
Typing

↓

Debounce

↓

React Query

↓

DRF
```

---

# Generic Modal

Delete

↓

Modal

```
<ConfirmDialog

title="Delete Task?"

onConfirm={deleteTask}

/>
```

Users

Products

Hotel

সব জায়গায় একই।

---

# Toast

আগে

```tsx
alert("Saved");
```

Production-এ

```
toast.success(

"Task Created"

);
```

---

# Loading Spinner

```
<Button

loading={isPending}

>

Save

</Button>
```

---

# Empty State

যদি Data না থাকে

```
No Task Found
```

একটা Reusable Component।

---

# Breadcrumb

```
Dashboard

>

Tasks

>

Create
```

Auto Generate করা যায়।

---

# Feature Based Architecture

```
features/

tasks/

components/

hooks/

services/

schemas/

types/

users/

roles/

permissions/
```

এক Feature-এর সব Code এক জায়গায়।

এটি বড় Project-এ খুব জনপ্রিয়।

---

# Data Flow

```
Page

↓

Feature

↓

Hook

↓

React Query

↓

Service

↓

Axios

↓

DRF
```

---

# Farm Management Example

Sidebar

```
Dashboard

Cows

Milk

Employees

Reports

Settings
```

---

# Hotel Management

Sidebar

```
Dashboard

Rooms

Bookings

Guests

Payments

Reports
```

---

# ERP

Sidebar

```
Dashboard

HR

Inventory

Accounting

Sales

CRM
```

---

# Folder Structure (Large Project)

```
src/

features/

tasks/

components/

TaskForm.tsx

TaskTable.tsx

hooks/

useTasks.ts

services/

task.service.ts

schemas/

task.schema.ts

types/

task.ts
```

প্রতিটি Feature Self-contained।

---

# Interview Questions

### Generic Component কেন?

Code Reuse।

---

### Feature Based Structure কেন?

Large Project Maintain করা সহজ।

---

### Sidebar Dynamic কেন?

Role অনুযায়ী Menu পরিবর্তন করা যায়।

---

### কেন Table Reusable?

এক Component সব Module-এ ব্যবহার করা যায়।

---

# Production Architecture

```
Browser

↓

Page

↓

Layout

↓

Feature

↓

Hook

↓

React Query

↓

Service

↓

Axios

↓

Interceptor

↓

DRF

↓

Database
```

---

# তোমার জন্য একটি গুরুত্বপূর্ণ পরামর্শ

তুমি যেহেতু **DRF Backend** নিয়ে Production Project (Farm Management, Hotel Management, Task Management) করতে চাও, আমি Architecture-টা আরও একটু উন্নত করতাম।

আমি **feature-based architecture** ব্যবহার করতাম, যেমন:

```text
src/
├── app/
├── features/
│   ├── auth/
│   ├── tasks/
│   ├── users/
│   └── roles/
├── shared/
│   ├── components/
│   ├── hooks/
│   ├── lib/
│   ├── services/
│   ├── types/
│   └── utils/
```

এখানে:

- `features/` → প্রতিটি business module (tasks, users, roles)
- `shared/` → Button, Modal, API client, shared hooks, utility functions

এই structure বড় project-এ module isolation, scalability এবং maintainability অনেক ভালো দেয়।

---

# 🎓 Next Step

এখন Data Fetching এবং Dashboard Architecture শেষ।

তোমার জন্য সবচেয়ে উপকারী পরবর্তী বিষয় হবে **Production Authentication (HttpOnly Cookie + DRF SimpleJWT + Refresh Token + Middleware + Role-Based Access Control)** পুরোপুরি বাস্তব project-এর মতো implement করা, কারণ এটি ছাড়া Production Application সম্পূর্ণ হয় না।


---------
হ্যাঁ, **অনেক কোম্পানি এবং Developer DRF (Django REST Framework) + Next.js ব্যবহার করে Production Application তৈরি করে।**

এটি একটি খুব জনপ্রিয় Tech Stack।

---

# Architecture

```text
                Browser
                    │
                    ▼
              Next.js Frontend
                    │
      React Query + Axios + Zod
                    │
                    ▼
          Django REST Framework
                    │
     JWT/Auth/Business Logic/API
                    │
                    ▼
            PostgreSQL Database
```

---

# কেন এই Stack জনপ্রিয়?

## 1. Frontend এবং Backend আলাদা

```text
Next.js
↓

UI

React

SEO

Performance

-------------

DRF

↓

API

Authentication

Business Logic

Database
```

এতে Frontend Team এবং Backend Team আলাদাভাবে কাজ করতে পারে।

---

## 2. API Reuse

একই DRF API ব্যবহার করতে পারো

- ✅ Next.js Website
- ✅ Android App
- ✅ iOS App
- ✅ Flutter App
- ✅ React Native App

```text
               DRF API
            /api/v1/tasks

        /        |        \
       /         |         \
Next.js     Flutter     Android
```

---

## 3. Scalability

যদি User ১০০ জন থেকে ১০ লাখ হয়ে যায়,

তখনও Architecture একই থাকে।

---

# বড় Project-এ Structure

```text
Frontend
│
├── Next.js
├── TypeScript
├── Tailwind CSS
├── React Query
├── React Hook Form
├── Zod
└── Axios

Backend
│
├── Django
├── DRF
├── PostgreSQL
├── Redis
├── Celery
├── JWT
└── Docker
```

---

# Authentication

Production-এ সাধারণত

```text
Login

↓

DRF JWT

↓

HttpOnly Cookie

↓

Middleware

↓

Dashboard
```

---

# File Upload

```text
Next.js

↓

Axios

↓

DRF

↓

AWS S3 / Cloudinary

↓

Database
```

---

# Real Time

```text
Next.js

↓

WebSocket

↓

Django Channels

↓

Redis
```

---

# AI Integration

তুমি যেহেতু AI Project করছ,

```text
Next.js

↓

DRF API

↓

PyTorch

↓

AI Model

↓

Prediction

↓

Next.js UI
```

এটা খুব ভালো Architecture।

---

# Hotel Management

```text
Next.js

↓

Booking API

↓

DRF

↓

PostgreSQL
```

---

# Farm Management

```text
Next.js

↓

Cow API

↓

Milk API

↓

Employee API

↓

DRF

↓

Database
```

---

# ERP

```text
Next.js

↓

HR API

Inventory API

Accounting API

↓

DRF
```

---

# Companies সাধারণত কী ব্যবহার করে?

অনেক কোম্পানি এই ধরনের Stack ব্যবহার করে:

- **Next.js + Django REST Framework**
- **React + Django REST Framework**
- **Next.js + FastAPI**
- **Next.js + NestJS**
- **Next.js + Laravel**

অর্থাৎ **Next.js + DRF** একটি সম্পূর্ণ গ্রহণযোগ্য এবং Production-ready Stack।

---

# এই Stack-এর সুবিধা

| Feature | DRF + Next.js |
|---------|---------------|
| SEO | ✅ |
| Type Safety (TS) | ✅ |
| REST API | ✅ |
| Mobile App Support | ✅ |
| AI Integration | ✅ |
| Authentication | ✅ |
| File Upload | ✅ |
| Real-time Support | ✅ (Django Channels) |
| Large Project | ✅ |

---

# তোমার জন্য Recommendation

তুমি যেহেতু আগে বলেছ তুমি বানাতে চাও:

- ✅ Farm Management System
- ✅ Hotel Management System
- ✅ Task Management System
- ✅ AI Surveillance System
- ✅ E-learning Platform

এসবের জন্য আমি এই Stack-ই ব্যবহার করতাম:

```text
Frontend
---------
Next.js 15
TypeScript
Tailwind CSS
shadcn/ui
React Query
React Hook Form
Zod
Axios

Backend
---------
Django
Django REST Framework
SimpleJWT
PostgreSQL
Redis
Celery
Django Channels
Docker

Deployment
----------
Nginx
Gunicorn
Docker
GitHub Actions
AWS / DigitalOcean / Hetzner
```

এটি এমন একটি Production Stack যা ছোট Project থেকে Enterprise ERP পর্যন্ত Scale করতে পারে এবং Python Ecosystem-এর সুবিধাও পুরোপুরি কাজে লাগায়।