যদি **Next.js Data Fetching** ভালোভাবে শিখে ফেলতে পারো, তাহলে Next.js-এর প্রায় 60-70% core concepts আয়ত্ত হয়ে যাবে।

আমি তোমাকে **Beginner → Advanced → Production Level** পর্যন্ত শেখাব।

---

# Next.js Data Fetching Roadmap

```
Level 1
│
├── Fetch API
├── async Server Component
├── cache
├── revalidate
└── no-store

↓

Level 2

├── generateStaticParams
├── generateMetadata
├── Dynamic Route Fetch
├── Parallel Fetch
└── Sequential Fetch

↓

Level 3

├── Route Handler
├── Server Action
├── CRUD
├── Authentication
└── Cookies/Header

↓

Level 4

├── SWR
├── React Query
├── Infinite Scroll
├── Pagination
├── Optimistic Update
└── Streaming

↓

Level 5

├── Loading UI
├── Error UI
├── Suspense
├── Partial Prerendering
├── Cache Tag
├── Revalidate Tag
└── Production Optimization
```

---

# Chapter 1
# Data Fetching Basics

Next.js App Router-এ Data Fetching-এর জন্য সাধারণত `fetch()` ব্যবহার করা হয়।

```
app
│
├── page.tsx
```

```tsx
export default async function Home() {
    const res = await fetch("https://jsonplaceholder.typicode.com/posts");

    const posts = await res.json();

    return (
        <div>
            {posts.map((post:any)=>(
                <h2 key={post.id}>{post.title}</h2>
            ))}
        </div>
    );
}
```

এখানে

```
Browser
      │
      ▼
Next.js Server
      │
      ▼
fetch()
      │
      ▼
API
      │
      ▼
JSON
      │
      ▼
HTML তৈরি
      │
      ▼
Browser
```

এখানে Browser API call করে না।

Next.js Server করে।

---

# Server Component

App Router-এর প্রতিটি Component Default Server Component।

```
app/page.tsx
```

```tsx
export default async function Page() {

    const res = await fetch(API);

    const data = await res.json();

    return <div>{data.name}</div>
}
```

এখানে

```
async

await

fetch()

```

সব Server-এ রান করে।

Browser কিছুই জানে না।

---

# Why async Component?

কারণ

```
fetch()
```

একটি Promise return করে।

```
fetch()
```

↓

```
Promise
```

↓

```
await
```

↓

```
data
```

তাই Component-কে async করতে হয়।

---

# Example

```tsx
export default async function Users(){

    const res=await fetch(API)

    const users=await res.json()

    return(
        <>
        </>
    )
}
```

---

# Client Component এ কি হবে?

```
"use client"
```

দিলে

```tsx
"use client"

export default function Page(){

}
```

এখন

```
async function Page()
```

দেওয়া যাবে না।

কারণ Client Component render হওয়ার সময় Promise return করতে পারে না।

তাই Client Component-এ ব্যবহার করতে হয়

```
useEffect()

+

useState()
```

Example

```tsx
"use client"

import { useEffect, useState } from "react";

export default function Users(){

    const [users,setUsers]=useState([]);

    useEffect(()=>{

        fetch(API)
        .then(res=>res.json())
        .then(setUsers)

    },[])

    return(
        <>
        </>
    )
}
```

---

# Server Fetch vs Client Fetch

| Server Fetch | Client Fetch |
|--------------|--------------|
| Faster First Load | Slower First Load |
| SEO Friendly | SEO কম |
| Secure | Less Secure |
| Token Hide করা যায় | Token Browser-এ যায় |
| HTML Ready | Loading লাগে |

---

# কখন কোনটা?

### Server Fetch

- Blog
- News
- Products
- Dashboard Initial Data
- SEO Page

---

### Client Fetch

- Search
- Live Chat
- Notifications
- Realtime
- Button Click
- Form Submit

---

# Fetch Lifecycle

```
Request

↓

Next Server

↓

fetch()

↓

API

↓

JSON

↓

React Component

↓

HTML

↓

Browser
```

---

# Example Project Structure

```
app
│
├── users
│     ├── page.tsx
│
├── posts
│     ├── page.tsx
│
└── products
      ├── page.tsx
```

users/page.tsx

```tsx
async function getUsers() {
    const res = await fetch(
        "https://jsonplaceholder.typicode.com/users"
    );

    return res.json();
}

export default async function UsersPage() {

    const users = await getUsers();

    return (
        <div>

            {users.map((user:any)=>(
                <p key={user.id}>{user.name}</p>
            ))}

        </div>
    );
}
```

---

# Flow Diagram

```
page.tsx

      │

      ▼

getUsers()

      │

      ▼

fetch()

      │

      ▼

API

      │

      ▼

JSON

      │

      ▼

Return users

      │

      ▼

HTML

      │

      ▼

Browser
```

---

# Production Best Practice

❌ Component-এর ভিতরে সরাসরি `fetch()` না লিখে Data Access Layer তৈরি করা ভালো।

```
lib/
    api.ts
```

```ts
export async function getUsers() {
  const res = await fetch("https://jsonplaceholder.typicode.com/users");

  if (!res.ok) {
    throw new Error("Failed to fetch users");
  }

  return res.json();
}
```

`app/users/page.tsx`

```tsx
import { getUsers } from "@/lib/api";

export default async function UsersPage() {
  const users = await getUsers();

  return (
    <div>
      {users.map((user: any) => (
        <p key={user.id}>{user.name}</p>
      ))}
    </div>
  );
}
```

এভাবে API logic এক জায়গায় থাকে, reuse করা সহজ হয়, এবং testing ও maintenance অনেক সহজ হয়ে যায়।

---

# Mastery Plan

এই বিষয়গুলো ধারাবাহিকভাবে শিখলে Data Fetching-এ শক্ত ভিত্তি তৈরি হবে:

1. Basic `fetch()` ও Server Components ✅
2. Request caching (`force-cache`, `no-store`)
3. Time-based revalidation (`next: { revalidate }`)
4. Static vs Dynamic Rendering
5. Parallel vs Sequential Fetching
6. Dynamic Routes + `generateStaticParams`
7. `generateMetadata()`-এ data fetching
8. Route Handlers (`app/api`)
9. Server Actions
10. SWR / React Query
11. Streaming + Suspense
12. Cache Tags (`revalidateTag`, `revalidatePath`) ও production optimization

এই ক্রমে এগোলে Next.js-এর আধুনিক App Router data fetching নিয়ে production-level দক্ষতা তৈরি হবে।

----------
চমৎকার। এবার **Chapter 2: Next.js Fetch Caching** শিখি। এটি Next.js-এর সবচেয়ে গুরুত্বপূর্ণ বিষয়গুলোর একটি।

---

# Chapter 2: Fetch Caching

## Cache কী?

**Cache** হলো এমন একটি ব্যবস্থা যেখানে একই data বারবার API থেকে না এনে আগে সংরক্ষিত (cached) data ব্যবহার করা হয়।

ধরো তোমার একটি API আছে।

```text
https://api.example.com/products
```

যদি ১০০০ জন user একই page খোলে তাহলে দুইভাবে কাজ হতে পারে।

### Cache ছাড়া

```text
User 1
      \
User 2
       \
User 3 -----> API
       /
User 4
      /
User 5
```

API-তে ৫ বার request গেল।

---

### Cache সহ

```text
User 1
      \
User 2
       \
User 3 ---> Cache ---> API (শুধু ১ বার)
       /
User 4
      /
User 5
```

API-তে মাত্র ১ বার request গেল।

বাকি সবাই Cache থেকে data পেল।

---

# Next.js Default Behavior

Server Component-এ

```tsx
const res = await fetch(API);
```

লিখলে Next.js **GET request**-এর ক্ষেত্রে caching করতে পারে (rendering strategy ও request options-এর উপর নির্ভর করে)।

---

# Example

```tsx
export default async function Products() {
  const res = await fetch(
    "https://dummyjson.com/products"
  );

  const products = await res.json();

  return <div>{products.products.length}</div>;
}
```

প্রথম request

```text
Browser

↓

Next Server

↓

API

↓

Cache
```

পরবর্তী request-এ cached data ব্যবহার করা হতে পারে।

---

# Cache Options

Next.js-এ তিনটি গুরুত্বপূর্ণ cache mode বেশি ব্যবহার করা হয়।

```text
force-cache

no-store

revalidate
```

---

# 1. force-cache

```tsx
await fetch(API, {
    cache: "force-cache"
})
```

এর মানে

```text
আগে Cache দেখো

↓

Cache থাকলে

↓

API Call করবে না
```

Flow

```text
Request

↓

Cache আছে?

↓

Yes

↓

Return Cache
```

যদি Cache না থাকে

```text
Request

↓

Cache নেই

↓

API Call

↓

Cache Save

↓

Return Data
```

এটি সাধারণত static data-এর জন্য ভালো।

উদাহরণ:

- Categories
- Country List
- Blog Archive
- FAQ

---

# 2. no-store

```tsx
await fetch(API,{
    cache:"no-store"
})
```

মানে

```text
Cache ব্যবহার করো না।
```

প্রতি request-এ API call হবে।

Flow

```text
Request

↓

API

↓

Return Data
```

প্রতি Refresh

```text
API

↓

API

↓

API

↓

API
```

ব্যবহার করা হয়:

- Dashboard
- Stock Price
- Live Data
- Notifications
- Admin Panel

---

# Example

```tsx
export default async function Dashboard(){

    const res=await fetch(API,{
        cache:"no-store"
    });

    const data=await res.json();

    return <div>{data.total}</div>
}
```

---

# 3. revalidate

এটি **Incremental Static Regeneration (ISR)**-এর জন্য ব্যবহৃত হয়।

```tsx
await fetch(API,{
    next:{
        revalidate:60
    }
})
```

মানে

```text
60 seconds পর্যন্ত Cache

↓

60 seconds পরে

↓

নতুন API Call
```

Flow

```text
API

↓

Cache

↓

60 Seconds

↓

New API

↓

Update Cache
```

---

# Timeline

```text
0 second

↓

API

↓

Cache Save

↓

30 sec

↓

Cache

↓

59 sec

↓

Cache

↓

61 sec

↓

New API

↓

New Cache
```

---

# Example

```tsx
export default async function News(){

    const res=await fetch(API,{
        next:{
            revalidate:30
        }
    });

    const news=await res.json();

    return(
        <>
        </>
    )
}
```

---

# কখন কোনটা ব্যবহার করবে?

| Situation | Option |
|------------|---------|
| Static Blog | `force-cache` |
| Categories | `force-cache` |
| Live Dashboard | `no-store` |
| Notifications | `no-store` |
| News Website | `revalidate: 60` |
| E-commerce Products | `revalidate: 300` |
| Crypto Price | `no-store` |

---

# Visual Comparison

```text
force-cache

Request
   │
Cache আছে?
   │
 ┌─Yes────────► Return Cache
 │
 └─No─────────► API → Cache → Return
```

---

```text
no-store

Request

↓

API

↓

Return
```

---

```text
revalidate

Request

↓

Cache

↓

Time Expired?

↓

No → Cache

Yes → API → New Cache
```

---

# Production Example

`lib/products.ts`

```tsx
export async function getProducts() {
  const res = await fetch(
    "https://dummyjson.com/products",
    {
      next: {
        revalidate: 300, // 5 minutes
      },
    }
  );

  if (!res.ok) {
    throw new Error("Failed to fetch products");
  }

  return res.json();
}
```

`app/products/page.tsx`

```tsx
import { getProducts } from "@/lib/products";

export default async function ProductsPage() {
  const data = await getProducts();

  return (
    <div>
      {data.products.map((product: any) => (
        <p key={product.id}>{product.title}</p>
      ))}
    </div>
  );
}
```

---

## 🎯 Chapter 2 Summary

- `cache: "force-cache"` → Cache থাকলে সেটাই ব্যবহার করবে।
- `cache: "no-store"` → প্রতিবার নতুন API request করবে।
- `next: { revalidate: n }` → নির্দিষ্ট সময় পর্যন্ত cache, তারপর background-এ নতুন data এনে cache update করবে।

### পরবর্তী Chapter (Chapter 3)

এবার আমরা শিখব **Static Rendering vs Dynamic Rendering**—কখন একটি page build time-এ generate হয়, কখন request time-এ render হয়, এবং কীভাবে data fetching rendering strategy-কে প্রভাবিত করে।

----------
# Chapter 3: Static Rendering vs Dynamic Rendering (Next.js App Router)

এটি Next.js-এর **সবচেয়ে গুরুত্বপূর্ণ concept**। যদি এটি বুঝতে পারো, তাহলে বুঝতে পারবে কেন কিছু page খুব দ্রুত load হয় আর কিছু page প্রতিটি request-এ নতুন data দেখায়।

---

# Real World Example

ধরো তুমি একটি E-commerce Website বানাচ্ছ।

এখানে ৫ ধরনের page আছে।

```text
Home Page

Products

Blog

Dashboard

Profile
```

প্রশ্ন হলো—

**সব page কি একইভাবে render হবে?**

উত্তর: **না।**

কারণ প্রতিটি page-এর data আলাদা ধরনের।

---

# দুই ধরনের Rendering

```text
Next.js Rendering

        │

 ┌──────┴──────┐

 │             │

Static     Dynamic
Rendering   Rendering
```

---

# Static Rendering

Static Rendering মানে—

**Page একবার তৈরি হবে, তারপর সবাই একই HTML পাবে।**

ধরো তোমার Home Page।

```text
Home

↓

Product Categories

↓

Banner

↓

Footer
```

এগুলো দিনে একবারও পরিবর্তন হয় না।

তাহলে কেন প্রতি user-এর জন্য API call করবে?

---

## Static Flow

```text
Build Time

↓

Fetch API

↓

Generate HTML

↓

Save HTML

↓

User

↓

Ready HTML
```

Browser-এ সরাসরি HTML চলে যায়।

---

## Example

```tsx
export default async function Home() {
  const res = await fetch(
    "https://dummyjson.com/products",
    {
      cache: "force-cache",
    }
  );

  const data = await res.json();

  return (
    <div>
      <h1>Products</h1>

      {data.products.map((p: any) => (
        <p key={p.id}>{p.title}</p>
      ))}
    </div>
  );
}
```

---

### Timeline

```text
npm run build

↓

API Call

↓

HTML তৈরি

↓

Deploy

↓

1000 Users

↓

Same HTML
```

মাত্র **একবার** API call।

---

# Dynamic Rendering

এবার Dashboard।

```text
Dashboard

↓

Today's Sales

↓

Today's Orders

↓

Balance

↓

Notifications
```

এগুলো প্রতি minute-এ change হচ্ছে।

এখানে Static Rendering চলবে?

না।

---

## Dynamic Flow

```text
User

↓

Request

↓

Fetch API

↓

Generate HTML

↓

Return
```

প্রতিটি request-এ নতুন data।

---

## Example

```tsx
export default async function Dashboard() {
  const res = await fetch(
    "https://dummyjson.com/products",
    {
      cache: "no-store",
    }
  );

  const data = await res.json();

  return (
    <div>
      <h1>{data.total}</h1>
    </div>
  );
}
```

---

# Visual Comparison

## Static

```text
User A

↓

HTML

User B

↓

Same HTML

User C

↓

Same HTML
```

---

## Dynamic

```text
User A

↓

API

↓

HTML

User B

↓

API

↓

HTML

User C

↓

API

↓

HTML
```

---

# Speed Comparison

## Static

```text
Browser

↓

CDN

↓

HTML
```

অত্যন্ত দ্রুত।

---

## Dynamic

```text
Browser

↓

Next Server

↓

Database/API

↓

HTML
```

তুলনামূলক ধীর, কারণ প্রতিবার data fetch করতে হয়।

---

# SEO Comparison

## Static

```text
Google

↓

Ready HTML

↓

Easy Index
```

SEO-এর জন্য খুব ভালো।

---

## Dynamic

```text
Google

↓

Server Render

↓

HTML

↓

Index
```

SEO ভালোই থাকে, তবে প্রতিটি request-এ server render করতে হয়।

---

# Production Examples

## Static Pages

```text
Home

About

Contact

Pricing

FAQ

Privacy Policy

Terms

Blog Archive
```

---

## Dynamic Pages

```text
Dashboard

Profile

Notifications

Orders

Cart

Messages

Admin Panel

Analytics
```

---

# Hybrid Rendering

বাস্তবে বেশিরভাগ application পুরো Static বা পুরো Dynamic হয় না।

ধরো Home Page।

```text
Banner

↓

Categories

↓

Latest Products

↓

Trending
```

Banner ১ মাসে একবার বদলায়।

Categories সপ্তাহে একবার।

Latest Products প্রতি ৫ মিনিটে।

Trending প্রতি ৩০ সেকেন্ডে।

তাহলে?

সবকিছু Dynamic করবে?

না।

---

## Hybrid Example

```tsx
async function getProducts() {
  const res = await fetch(
    "https://dummyjson.com/products",
    {
      next: {
        revalidate: 300, // 5 minutes
      },
    }
  );

  return res.json();
}

export default async function Home() {
  const data = await getProducts();

  return (
    <>
      <h1>Home</h1>

      {data.products.map((product: any) => (
        <p key={product.id}>{product.title}</p>
      ))}
    </>
  );
}
```

এখানে page পুরোপুরি static নয়, আবার পুরোপুরি dynamic-ও নয়। প্রতি **৫ মিনিট** পর cache refresh হবে।

---

# Rendering Decision Tree

```text
Data কি সব User-এর জন্য একই?

        │
     Yes │ No
        │
        ▼
Static Rendering

        │
        ▼
Data কি মাঝে মাঝে Update হয়?

        │
  Yes   │   No
        │
        ▼
revalidate

-----------------------

User-specific Data?

        │
       Yes
        │
        ▼
Dynamic Rendering
```

---

# বাস্তব Project Mapping

| Page | Rendering |
|-------|-----------|
| Home | Static + `revalidate` |
| Blog List | Static |
| Blog Details | Static + `revalidate` |
| Product List | `revalidate` |
| Product Details | `revalidate` |
| Cart | Dynamic (`no-store`) |
| User Profile | Dynamic |
| Dashboard | Dynamic |
| Notifications | Dynamic |
| Admin Analytics | Dynamic |

---

# Interview Questions

### 1. Static Rendering কী?

Build time-এ HTML generate হয়ে cache/CDN থেকে serve হয়।

---

### 2. Dynamic Rendering কী?

প্রতিটি request-এ server নতুন HTML generate করে।

---

### 3. কখন Static ব্যবহার করবে?

- Blog
- Landing Page
- Documentation
- Marketing Website
- FAQ

---

### 4. কখন Dynamic ব্যবহার করবে?

- Dashboard
- User Profile
- Cart
- Live Data
- Notifications

---

### 5. `cache: "no-store"` কী করে?

প্রতিটি request-এ নতুন data fetch করে, cache ব্যবহার করে না।

---

## 🧠 Chapter 3 Summary

| Feature | Static Rendering | Dynamic Rendering |
|---------|------------------|-------------------|
| Render Time | Build time | Request time |
| Speed | খুব দ্রুত | তুলনামূলক ধীর |
| API Calls | একবার বা revalidate অনুযায়ী | প্রতিটি request-এ |
| SEO | চমৎকার | ভালো |
| Best For | Blog, Docs, Marketing | Dashboard, Profile, Cart |
| Common Fetch Option | `force-cache`, `revalidate` | `no-store` |

---

## ➡️ Chapter 4 Preview

পরবর্তী অধ্যায়ে আমরা **Parallel Fetching vs Sequential Fetching** শিখব। সেখানে দেখব কীভাবে একাধিক API call **একসাথে (Parallel)** করে page load-এর সময় অনেক কমানো যায় এবং কখন **Sequential** fetch ব্যবহার করা উচিত। এটি production-level performance optimization-এর একটি গুরুত্বপূর্ণ বিষয়।

---
# Chapter 4: Parallel Fetching vs Sequential Fetching (Next.js)

এটি **Next.js Performance Optimization**-এর অন্যতম গুরুত্বপূর্ণ বিষয়। Production-এ senior developer-রা সবসময় চেষ্টা করেন **যেখানে সম্ভব Parallel Fetching** ব্যবহার করতে।

---

# Problem Statement

ধরো একটি Dashboard page-এ ৪টি API call করতে হবে।

```text
Users API

Products API

Orders API

Sales API
```

প্রতিটি API response দিতে **2 seconds** সময় নেয়।

প্রশ্ন হলো—

**Page load হতে কত সময় লাগবে?**

এটি নির্ভর করবে তুমি **Sequential** নাকি **Parallel** fetch করছ।

---

# Sequential Fetching

Sequential মানে

> **একটি API শেষ হলে পরের API call হবে।**

Flow

```text
Users API

↓

Products API

↓

Orders API

↓

Sales API
```

---

## Code Example

```tsx
export default async function Dashboard() {
  const usersRes = await fetch("https://dummyjson.com/users");
  const users = await usersRes.json();

  const productsRes = await fetch("https://dummyjson.com/products");
  const products = await productsRes.json();

  const ordersRes = await fetch("https://dummyjson.com/carts");
  const orders = await ordersRes.json();

  const salesRes = await fetch("https://dummyjson.com/posts");
  const sales = await salesRes.json();

  return (
    <div>
      <h2>Users: {users.total}</h2>
      <h2>Products: {products.total}</h2>
      <h2>Orders: {orders.total}</h2>
      <h2>Sales: {sales.total}</h2>
    </div>
  );
}
```

---

# Timeline

ধরি প্রতিটি API = **2 sec**

```text
Users        2s

↓

Products     2s

↓

Orders       2s

↓

Sales        2s

------------------

Total = 8 Seconds
```

---

# Why Slow?

কারণ

```text
await

↓

await

↓

await

↓

await
```

প্রতিটি `await` পরবর্তী request-কে অপেক্ষা করায়।

---

# Parallel Fetching

Parallel মানে

**সব API একসাথে call হবে।**

Flow

```text
Users API ──────┐

Products API ───┤

Orders API ─────┤

Sales API ──────┘
```

সব একসাথে শুরু হবে।

---

## Code Example (Promise.all)

```tsx
export default async function Dashboard() {
  const [usersRes, productsRes, ordersRes, salesRes] =
    await Promise.all([
      fetch("https://dummyjson.com/users"),
      fetch("https://dummyjson.com/products"),
      fetch("https://dummyjson.com/carts"),
      fetch("https://dummyjson.com/posts"),
    ]);

  const users = await usersRes.json();
  const products = await productsRes.json();
  const orders = await ordersRes.json();
  const sales = await salesRes.json();

  return (
    <div>
      <h2>Users: {users.total}</h2>
      <h2>Products: {products.total}</h2>
      <h2>Orders: {orders.total}</h2>
      <h2>Sales: {sales.total}</h2>
    </div>
  );
}
```

---

# Timeline

```text
Users API --------2s------|

Products API -----2s------|

Orders API -------2s------|

Sales API --------2s------|

--------------------------

Total = 2 Seconds
```

---

# Visual Comparison

## Sequential

```text
Request

↓

Users

↓

Products

↓

Orders

↓

Sales

↓

Response
```

⏱ Total = 8 sec

---

## Parallel

```text
Request

↓

Users
Products
Orders
Sales

↓

Response
```

⏱ Total = 2 sec

---

# Performance Comparison

| Method | 4 APIs × 2 sec |
|---------|---------------:|
| Sequential | 8 sec |
| Parallel | 2 sec |

---

# Real Project Example

ধরো Home Page

```text
Banner

Categories

Latest Products

Top Sellers
```

সবগুলো API আলাদা।

---

## Wrong Way

```tsx
const banner = await getBanner();

const categories = await getCategories();

const products = await getProducts();

const sellers = await getTopSellers();
```

---

## Correct Way

```tsx
const [
  banner,
  categories,
  products,
  sellers,
] = await Promise.all([
  getBanner(),
  getCategories(),
  getProducts(),
  getTopSellers(),
]);
```

---

# When to Use Sequential?

সব সময় Parallel ব্যবহার করা যাবে?

**না।**

---

## Example

প্রথম API থেকে User পাওয়া যাবে।

```text
Get User

↓

Get Orders

↓

Get Payments
```

Orders API-তে User ID লাগবে।

Payments API-তে Order ID লাগবে।

---

## Code

```tsx
const user = await getUser();

const orders = await getOrders(user.id);

const payments = await getPayments(orders[0].id);
```

এখানে Parallel সম্ভব না।

কারণ

```text
Orders

needs

User ID
```

---

# Decision Rule

```text
এক API-এর result কি
পরের API-এর input?

        │

    Yes │ No

        │

Sequential

        │

        ▼

Parallel
```

---

# Parallel with Custom Functions

`lib/api.ts`

```ts
export async function getUsers() {
  const res = await fetch("https://dummyjson.com/users");
  return res.json();
}

export async function getProducts() {
  const res = await fetch("https://dummyjson.com/products");
  return res.json();
}
```

---

`app/dashboard/page.tsx`

```tsx
import { getUsers, getProducts } from "@/lib/api";

export default async function Dashboard() {
  const [users, products] = await Promise.all([
    getUsers(),
    getProducts(),
  ]);

  return (
    <>
      <h2>Users: {users.total}</h2>
      <h2>Products: {products.total}</h2>
    </>
  );
}
```

---

# Error Handling

`Promise.all()`-এর একটি সীমাবদ্ধতা আছে।

যদি একটি API fail করে—

```text
Users ✅

Products ❌

Orders ✅

Sales ✅
```

তাহলে পুরো `Promise.all()` reject হবে।

```tsx
try {
  const [users, products] = await Promise.all([
    getUsers(),
    getProducts(),
  ]);
} catch (error) {
  console.error("Failed to load dashboard:", error);
}
```

---

# Promise.allSettled()

যদি চাও একটি API fail করলেও অন্যগুলো কাজ করুক, তাহলে `Promise.allSettled()` ব্যবহার করতে পারো।

```tsx
const results = await Promise.allSettled([
  getUsers(),
  getProducts(),
  getOrders(),
]);

results.forEach((result) => {
  if (result.status === "fulfilled") {
    console.log(result.value);
  } else {
    console.error(result.reason);
  }
});
```

এটি dashboard-এর মতো page-এ অনেক উপকারী, যেখানে কিছু widget fail হলেও পুরো page ভেঙে পড়তে হবে না।

---

# Interview Questions

### 1. Sequential Fetching কী?

একটি request শেষ হলে পরবর্তী request শুরু হয়।

---

### 2. Parallel Fetching কী?

একাধিক request একই সময়ে শুরু হয়।

---

### 3. `Promise.all()` কেন ব্যবহার করি?

Independent API call-গুলো একসাথে execute করে page load দ্রুত করার জন্য।

---

### 4. কখন Sequential ব্যবহার করব?

যখন একটি API-এর output পরবর্তী API-এর input হিসেবে লাগে।

---

### 5. `Promise.all()` এবং `Promise.allSettled()`-এর পার্থক্য কী?

| `Promise.all()` | `Promise.allSettled()` |
|-----------------|------------------------|
| একটি fail করলে পুরো operation fail | সব promise-এর result দেয় |
| Fast fail | Partial success handle করা যায় |

---

# 🏗 Production Best Practices

- ✅ Independent API call হলে `Promise.all()` ব্যবহার করো।
- ✅ Dependent API call হলে Sequential রাখো।
- ✅ Dashboard-এর মতো widget-based UI-তে `Promise.allSettled()` বিবেচনা করো।
- ✅ Fetch logic `lib/`-এ রাখো, `page.tsx`-এ শুধু orchestration করো।
- ✅ `loading.tsx` ও `error.tsx` ব্যবহার করে ভালো user experience দাও।

---

# 🎯 Chapter 4 Summary

| Topic | Use Case |
|--------|----------|
| Sequential Fetching | Dependent API calls |
| Parallel Fetching (`Promise.all`) | Independent API calls |
| `Promise.allSettled` | Partial failure গ্রহণযোগ্য হলে |
| Performance Gain | Page load time উল্লেখযোগ্যভাবে কমে |

---

## ➡️ Chapter 5 Preview

পরবর্তী অধ্যায়ে আমরা **Dynamic Routes + Data Fetching + `generateStaticParams()`** শিখব।

এখানে দেখব কীভাবে:

- `/products/[id]`
- `/blog/[slug]`
- `/users/[username]`

এর মতো dynamic route-এর data fetch করতে হয়, এবং `generateStaticParams()` ব্যবহার করে build time-এ page pre-generate করে performance ও SEO আরও উন্নত করা যায়।

---
# Chapter 5: Dynamic Routes + Data Fetching + `generateStaticParams()`

এটি Next.js App Router-এর **Production Level Feature**। প্রায় সব বড় Next.js project-এ Dynamic Route ব্যবহৃত হয়।

---

# Real Project Example

ধরো তুমি একটি E-commerce website বানাচ্ছ।

Product List Page

```text
/products
```

এখানে

```text
iPhone

Samsung

MacBook

Dell
```

যদি iPhone-এ click করি

```text
/products/1
```

Samsung

```text
/products/2
```

MacBook

```text
/products/3
```

এগুলোকে বলা হয় **Dynamic Route**।

---

# Folder Structure

```text
app
│
├── products
│      │
│      ├── page.tsx
│      │
│      └── [id]
│             │
│             └── page.tsx
```

এখানে

```text
[id]
```

মানে

```text
/products/1

/products/2

/products/3

/products/100
```

সব একই page ব্যবহার করবে।

---

# Route Flow

```text
User

↓

/products/15

↓

[id]

↓

page.tsx

↓

params.id = 15

↓

Fetch Product

↓

HTML
```

---

# Example

```tsx
// app/products/[id]/page.tsx

interface Props {
  params: {
    id: string;
  };
}

export default async function ProductDetails({
  params,
}: Props) {
  const res = await fetch(
    `https://dummyjson.com/products/${params.id}`
  );

  const product = await res.json();

  return (
    <div>
      <h1>{product.title}</h1>

      <h3>${product.price}</h3>
    </div>
  );
}
```

---

# params কোথা থেকে আসে?

যদি URL হয়

```text
/products/25
```

তাহলে

```tsx
params = {
    id: "25"
}
```

---

আর যদি

```text
/blog/next-js
```

তাহলে

```tsx
params = {
    slug: "next-js"
}
```

---

# Blog Example

Folder

```text
app
│
└── blog
      │
      └── [slug]
             │
             └── page.tsx
```

---

Code

```tsx
export default async function Blog({
  params,
}: {
  params: { slug: string };
}) {
  const res = await fetch(
    `https://myapi.com/blog/${params.slug}`
  );

  const blog = await res.json();

  return <h1>{blog.title}</h1>;
}
```

---

# Dynamic Rendering Problem

ধরো

```text
10000 Products
```

প্রতিবার

```text
/products/1

↓

API

↓

HTML
```

এভাবে render হবে।

এটি slow হতে পারে।

---

# Solution

## generateStaticParams()

এটি build time-এ page তৈরি করে রাখে।

---

# Without generateStaticParams

```text
User

↓

/products/5

↓

API

↓

HTML

↓

Browser
```

---

# With generateStaticParams

```text
Build Time

↓

Fetch IDs

↓

Generate HTML

↓

Deploy

↓

User

↓

Ready HTML
```

---

# Example

```tsx
export async function generateStaticParams() {

    const res = await fetch(
        "https://dummyjson.com/products"
    );

    const data = await res.json();

    return data.products.map(
        (product:any)=>({

            id: product.id.toString(),

        })
    );
}
```

---

এটি return করবে

```tsx
[
    { id:"1" },

    { id:"2" },

    { id:"3" },

    { id:"4" }
]
```

Next.js build-এর সময়

```text
/products/1

/products/2

/products/3

/products/4
```

সব HTML তৈরি করে রাখবে।

---

# Complete Example

```tsx
// app/products/[id]/page.tsx

export async function generateStaticParams() {
  const res = await fetch(
    "https://dummyjson.com/products"
  );

  const data = await res.json();

  return data.products.map((product: any) => ({
    id: product.id.toString(),
  }));
}

export default async function Product({
  params,
}: {
  params: { id: string };
}) {
  const res = await fetch(
    `https://dummyjson.com/products/${params.id}`
  );

  const product = await res.json();

  return (
    <>
      <h1>{product.title}</h1>

      <h2>{product.price}</h2>
    </>
  );
}
```

---

# Build Flow

```text
npm run build

↓

generateStaticParams()

↓

Get IDs

↓

1

2

3

4

↓

Generate HTML

↓

Deploy
```

---

# Request Flow

```text
User

↓

/products/2

↓

Ready HTML

↓

Instant Response
```

---

# SEO Advantage

Google যখন

```text
/products/50
```

crawl করবে

তখন

```text
Ready HTML
```

পাবে।

SEO অনেক ভালো হবে।

---

# generateMetadata()

Dynamic Route-এ SEO metadata-ও dynamic করা যায়।

```tsx
export async function generateMetadata({
  params,
}: {
  params: { id: string };
}) {
  const res = await fetch(
    `https://dummyjson.com/products/${params.id}`
  );

  const product = await res.json();

  return {
    title: product.title,
    description: product.description,
  };
}
```

---

যদি

```text
Product Name

↓

iPhone 16
```

তাহলে

Browser Title

```text
iPhone 16
```

---

# Full Flow

```text
User

↓

/products/8

↓

params.id

↓

Fetch Product

↓

HTML

↓

Metadata

↓

Browser
```

---

# Multiple Dynamic Params

Folder

```text
app

└── shop

      └── [category]

             └── [id]

                    └── page.tsx
```

URL

```text
/shop/mobile/15
```

---

params

```tsx
params = {

    category:"mobile",

    id:"15"

}
```

---

# Catch-all Route

```text
[...slug]
```

Folder

```text
app

└── docs

      └── [...slug]

              page.tsx
```

URL

```text
/docs/react/hooks/useState
```

---

params

```tsx
params = {

slug:[
"react",
"hooks",
"useState"
]

}
```

---

# Optional Catch-all

```text
[[...slug]]
```

এটি match করবে

```text
/docs

/docs/react

/docs/react/hooks
```

সব।

---

# Production Folder

```text
app

├── products

│      ├── page.tsx

│      │
│      └── [id]

│             ├── page.tsx

│             ├── loading.tsx

│             ├── error.tsx

│             └── not-found.tsx
```

এভাবে প্রতিটি dynamic route-এর জন্য loading, error এবং not-found UI আলাদাভাবে রাখা যায়।

---

# Interview Questions

### 1. Dynamic Route কী?

`[id]`, `[slug]` ইত্যাদি ব্যবহার করে URL-এর dynamic অংশ handle করা।

---

### 2. `params` কী?

বর্তমান URL-এর dynamic segment-এর value।

---

### 3. `generateStaticParams()` কী?

Build time-এ কোন কোন dynamic page pre-render হবে তার তালিকা return করে।

---

### 4. `generateMetadata()` কী?

Dynamic data ব্যবহার করে page-এর title, description ও অন্যান্য metadata তৈরি করে।

---

### 5. কখন `generateStaticParams()` ব্যবহার করবে?

- Blog Post
- Product Details
- Documentation
- Category Page
- Marketing Pages

যেখানে URL আগে থেকেই জানা থাকে বা build time-এ সংগ্রহ করা যায়।

---

# 🚨 একটি গুরুত্বপূর্ণ আপডেট (Next.js 15+)

Next.js-এর নতুন version-এ `params` asynchronous হতে পারে। তাই অনেক project-এ তুমি এই pattern দেখতে পারো:

```tsx
type Props = {
  params: Promise<{ id: string }>;
};

export default async function ProductPage({ params }: Props) {
  const { id } = await params;

  // ...
}
```

তবে production code-এ কোন pattern ব্যবহার করবে তা তোমার Next.js version-এর উপর নির্ভর করবে।

---

# 🎯 Chapter 5 Summary

| Concept | Purpose |
|---------|---------|
| `[id]` | Dynamic route |
| `params` | URL-এর dynamic value |
| `generateStaticParams()` | Build time-এ page pre-generate |
| `generateMetadata()` | Dynamic SEO metadata |
| `[...slug]` | Catch-all route |
| `[[...slug]]` | Optional catch-all route |

---

## ➡️ Chapter 6 Preview

পরবর্তী অধ্যায়ে আমরা **`generateMetadata()` Mastery** শিখব।

সেখানে দেখব:

- Static Metadata
- Dynamic Metadata
- Open Graph (Facebook/LinkedIn Preview)
- Twitter Cards
- Dynamic Product SEO
- Canonical URL
- Robots
- JSON-LD (Structured Data)

এগুলো production-level SEO-এর জন্য অত্যন্ত গুরুত্বপূর্ণ।

-------
# Chapter 6: `generateMetadata()` Mastery (Production Level SEO)

এখন পর্যন্ত আমরা শিখেছি:

- ✅ Data Fetching
- ✅ Caching
- ✅ Static vs Dynamic Rendering
- ✅ Parallel Fetching
- ✅ Dynamic Routes
- ✅ `generateStaticParams()`

এখন শিখব **SEO-এর সবচেয়ে গুরুত্বপূর্ণ Feature**:

> **`generateMetadata()`**

Production Next.js Project-এ এটা না জানলে SEO ভালোভাবে করা কঠিন।

---

# Metadata কী?

Metadata হলো এমন তথ্য যা **Browser**, **Google**, **Facebook**, **Twitter** ইত্যাদি ব্যবহার করে।

User সাধারণত এটা দেখে না।

Example

```text
<title>iPhone 16 Pro | Apple Store</title>

<meta name="description"
content="Buy iPhone 16 Pro online.">
```

Browser Tab

```text
┌────────────────────────────┐
│ iPhone 16 Pro | Apple Store│
└────────────────────────────┘
```

---

# Static Metadata

যদি About Page হয়।

```text
/about
```

Title সবসময় একই থাকবে।

```tsx
// app/about/page.tsx

import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "About Us",
  description: "Learn more about our company.",
};

export default function AboutPage() {
  return <h1>About Us</h1>;
}
```

---

# Result

```html
<title>About Us</title>

<meta
name="description"
content="Learn more about our company."
>
```

---

# Dynamic Metadata

ধরো Product Details Page।

```text
/products/1
```

Product

```text
iPhone 16
```

---

আর

```text
/products/2
```

Product

```text
Samsung S25
```

---

Title কি একই হবে?

না।

---

তাই

```tsx
generateMetadata()
```

ব্যবহার করব।

---

# Example

```tsx
import type { Metadata } from "next";

type Props = {
  params: {
    id: string;
  };
};

export async function generateMetadata(
  { params }: Props
): Promise<Metadata> {

  const res = await fetch(
    `https://dummyjson.com/products/${params.id}`
  );

  const product = await res.json();

  return {
    title: product.title,
    description: product.description,
  };
}
```

---

Browser Tab

```text
iPhone 16
```

অন্য Product

```text
Samsung S25
```

---

# Page + Metadata

একই data দুইবার fetch করা কি লাগবে?

Example

```tsx
generateMetadata()

↓

Fetch Product
```

এবং

```tsx
Page()

↓

Fetch Product
```

---

হ্যাঁ, কোডে দুই জায়গায় fetch দেখা যায়।

```tsx
export async function generateMetadata({ params }: Props) {
  const product = await getProduct(params.id);

  return {
    title: product.title,
  };
}

export default async function Page({ params }: Props) {
  const product = await getProduct(params.id);

  return <h1>{product.title}</h1>;
}
```

---

## প্রশ্ন

এতে কি API দুইবার call হবে?

**সবসময় নয়।**

যদি একই `fetch()` request হয়, Next.js request memoization ব্যবহার করে একই request reuse করতে পারে।

Production-এ আবারও `getProduct()` helper ব্যবহার করা best practice।

---

# Production Structure

```text
lib

└── products.ts

app

└── products

      └── [id]

            page.tsx
```

---

`lib/products.ts`

```tsx
export async function getProduct(id: string) {
  const res = await fetch(
    `https://dummyjson.com/products/${id}`
  );

  if (!res.ok) {
    throw new Error("Product not found");
  }

  return res.json();
}
```

---

`page.tsx`

```tsx
import type { Metadata } from "next";
import { getProduct } from "@/lib/products";

type Props = {
  params: {
    id: string;
  };
};

export async function generateMetadata(
  { params }: Props
): Promise<Metadata> {

  const product = await getProduct(params.id);

  return {
    title: product.title,
    description: product.description,
  };
}

export default async function ProductPage(
  { params }: Props
) {
  const product = await getProduct(params.id);

  return <h1>{product.title}</h1>;
}
```

---

# Open Graph

Facebook, LinkedIn, WhatsApp link share করলে Preview দেখায়।

Example

```text
┌──────────────────────────┐

📷 Image

iPhone 16

Best Smartphone

example.com

└──────────────────────────┘
```

---

Code

```tsx
return {

  title: product.title,

  description: product.description,

  openGraph: {

    title: product.title,

    description: product.description,

    images: [
      product.thumbnail
    ],

  },

}
```

---

# Twitter Card

```tsx
return {

  twitter: {

    card: "summary_large_image",

    title: product.title,

    description: product.description,

    images: [
      product.thumbnail
    ],

  },

}
```

Twitter/X-এ বড় image preview দেখাবে।

---

# Robots

Google-কে বলো page index করবে কিনা।

```tsx
return {

  robots: {

    index: true,

    follow: true,

  },

}
```

---

যদি Admin Page হয়

```tsx
robots:{

index:false,

follow:false

}
```

Google Index করবে না।

---

# Canonical URL

Duplicate Content এড়াতে।

```tsx
return {

alternates:{

canonical:

"https://example.com/products/1"

}

}
```

---

# Complete Production Example

```tsx
import type { Metadata } from "next";

export async function generateMetadata(
  { params }: { params: { id: string } }
): Promise<Metadata> {

  const product = await getProduct(params.id);

  return {

    title: product.title,

    description: product.description,

    openGraph: {

      title: product.title,

      description: product.description,

      images: [
        product.thumbnail,
      ],

    },

    twitter: {

      card: "summary_large_image",

      title: product.title,

      images: [
        product.thumbnail,
      ],

    },

    robots: {

      index: true,

      follow: true,

    },

  };
}
```

---

# Parent Metadata

Layout-এ

```tsx
export const metadata = {
title:"My Store"
}
```

Page-এ

```tsx
title:"Products"
```

Result

```text
Products | My Store
```

যদি `title.template` ও `title.default` ব্যবহার করো, Layout থেকে title template inherit করা যায়।

---

# Metadata Hierarchy

```text
Root Layout

↓

Dashboard Layout

↓

Page
```

Page-এর metadata Layout-এর metadata override বা merge করতে পারে।

---

# Interview Questions

### 1. metadata object কী?

Static SEO information।

---

### 2. generateMetadata() কী?

Dynamic SEO data তৈরি করার function।

---

### 3. কেন generateMetadata ব্যবহার করি?

Dynamic page-এর title, description, Open Graph ইত্যাদি data অনুযায়ী পরিবর্তন করতে।

---

### 4. Open Graph কী?

Facebook, LinkedIn, WhatsApp-এর link preview metadata।

---

### 5. Twitter Card কী?

Twitter/X-এ rich preview দেখানোর metadata।

---

### 6. Robots metadata কী?

Search engine-কে বলে page index ও link follow করবে কিনা।

---

# Best Practices

✅ `generateMetadata()`-এ helper function (`getProduct`) reuse করো।

✅ Dynamic page-এ meaningful title ও description দাও।

✅ Open Graph image অবশ্যই যোগ করো।

✅ Canonical URL ব্যবহার করো যদি একই content একাধিক URL-এ পাওয়া যায়।

✅ Admin, Login, Dashboard-এর মতো private page-এ `robots.index = false` বিবেচনা করো।

---

# Summary

| Feature | Purpose |
|---------|---------|
| `metadata` | Static SEO |
| `generateMetadata()` | Dynamic SEO |
| `openGraph` | Facebook / LinkedIn / WhatsApp Preview |
| `twitter` | Twitter/X Preview |
| `robots` | Search Engine Control |
| `alternates.canonical` | Duplicate Content প্রতিরোধ |
| Layout Metadata | Shared SEO Configuration |

---

# 📚 Course Progress

```
✅ Chapter 1  Data Fetching Basics
✅ Chapter 2  Fetch Caching
✅ Chapter 3  Static vs Dynamic Rendering
✅ Chapter 4  Parallel vs Sequential Fetching
✅ Chapter 5  Dynamic Routes + generateStaticParams
✅ Chapter 6  generateMetadata Mastery

Next →
🚀 Chapter 7: Route Handlers (app/api) + Backend API Design
```

**Chapter 7**-এ আমরা শিখব কীভাবে Next.js-এর `app/api` ব্যবহার করে production-level REST API তৈরি করা যায়, `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, request validation, response handling, authentication, এবং database integration সহ।

-------
# Chapter 7: Route Handlers (`app/api`) + Production Backend API Design

আজকের Chapter শেষ করলে তুমি বুঝতে পারবে **Next.js শুধু Frontend Framework নয়, Backend API-ও বানাতে পারে।**

---

# Route Handler কী?

আগে `pages/api` ছিল।

App Router-এ

```text
app/api
```

ব্যবহার করা হয়।

Route Handler হলো

> **Next.js-এর Backend API**

---

# Example

আমরা এই API বানাবো।

```text
GET  /api/products

POST /api/products
```

Folder Structure

```text
app
│
├── api
│
│    └── products
│
│          └── route.ts
```

---

# Why route.ts?

Next.js বুঝে

```text
route.ts
```

মানে

এটি একটি API।

যদি

```text
page.tsx
```

হতো

তাহলে HTML Render করত।

---

# First API

```tsx
// app/api/products/route.ts

export async function GET() {
  return Response.json({
    message: "Hello Next.js",
  });
}
```

---

Run

```text
http://localhost:3000/api/products
```

Output

```json
{
    "message":"Hello Next.js"
}
```

---

# Flow

```text
Browser

↓

GET /api/products

↓

route.ts

↓

JSON

↓

Browser
```

---

# Response Object

Example

```tsx
export async function GET() {
  return Response.json({
    success: true,
    message: "Products Loaded",
  });
}
```

Output

```json
{
    "success":true,
    "message":"Products Loaded"
}
```

---

# Static Data Example

```tsx
const products = [
  {
    id: 1,
    name: "Laptop",
  },
  {
    id: 2,
    name: "Phone",
  },
];

export async function GET() {
  return Response.json(products);
}
```

---

# POST Request

Client

```text
POST

/api/products
```

Body

```json
{
    "name":"MacBook",
    "price":1500
}
```

---

Code

```tsx
export async function POST(request: Request) {

    const body = await request.json();

    return Response.json({

        message:"Created",

        data:body

    });

}
```

---

Output

```json
{
    "message":"Created",
    "data":{
        "name":"MacBook",
        "price":1500
    }
}
```

---

# Request Flow

```text
Client

↓

POST

↓

Body

↓

request.json()

↓

Data

↓

Database

↓

Response
```

---

# Multiple Methods

একটি

```text
route.ts
```

ফাইলে

সব Method থাকতে পারে।

```tsx
export async function GET(){}

export async function POST(){}

export async function PUT(){}

export async function DELETE(){}
```

---

# Dynamic API Route

Folder

```text
app

└── api

      └── products

            └── [id]

                  └── route.ts
```

---

URL

```text
/api/products/12
```

---

Code

```tsx
type Props = {
  params: {
    id: string;
  };
};

export async function GET(
  request: Request,
  { params }: Props
) {
  return Response.json({
    productId: params.id,
  });
}
```

Output

```json
{
    "productId":"12"
}
```

---

# POST vs PUT vs PATCH vs DELETE

| Method | কাজ |
|---------|------|
| GET | Data পড়ে |
| POST | নতুন Data তৈরি |
| PUT | পুরো Data Update |
| PATCH | কিছু Field Update |
| DELETE | Data Delete |

---

Example

```text
GET

/api/users
```

↓

সব User

---

```text
GET

/api/users/5
```

↓

একজন User

---

```text
POST

/api/users
```

↓

New User

---

```text
PUT

/api/users/5
```

↓

পুরো User Update

---

```text
PATCH

/api/users/5
```

↓

Email Update

---

```text
DELETE

/api/users/5
```

↓

Delete User

---

# Reading Query Parameters

URL

```text
/api/products?category=phone&page=2
```

Code

```tsx
export async function GET(request: Request) {

    const { searchParams } = new URL(request.url);

    const category =
        searchParams.get("category");

    const page =
        searchParams.get("page");

    return Response.json({

        category,

        page,

    });

}
```

Output

```json
{
    "category":"phone",
    "page":"2"
}
```

---

# Status Code

```tsx
return Response.json(
  {
    message: "Created",
  },
  {
    status: 201,
  }
);
```

---

Not Found

```tsx
return Response.json(
  {
    message: "Not Found",
  },
  {
    status: 404,
  }
);
```

---

Unauthorized

```tsx
return Response.json(
  {
    message: "Unauthorized",
  },
  {
    status: 401,
  }
);
```

---

# Validation

Wrong

```tsx
export async function POST(request: Request){

const body=await request.json()

return Response.json(body)

}
```

---

Correct

```tsx
export async function POST(request: Request){

const body=await request.json()

if(!body.name){

return Response.json(
{
message:"Name Required"
},
{
status:400
}
)

}

return Response.json(body)

}
```

---

# Database Example

```tsx
export async function GET() {

    const products =
        await db.product.findMany();

    return Response.json(products);

}
```

---

POST

```tsx
export async function POST(
request:Request
){

const body=await request.json()

const product=
await db.product.create({

data:body

})

return Response.json(product)

}
```

---

# Production Folder

```text
app

└── api

      ├── auth

      │      ├── login

      │      └── register

      │
      ├── users

      │      ├── route.ts

      │      └── [id]

      │
      ├── products

      │      ├── route.ts

      │      └── [id]

      │
      ├── orders

      │
      └── categories
```

---

# Business Logic আলাদা রাখো

❌ সব code `route.ts`-এ লিখো না।

Wrong

```tsx
route.ts

↓

Database

↓

Validation

↓

Everything
```

---

Correct

```text
app

lib

services

repositories

db
```

Example

```text
app/api/products/route.ts
```

↓

```text
ProductService
```

↓

```text
Repository
```

↓

```text
Database
```

---

Example

```tsx
// app/api/products/route.ts

import { ProductService } from "@/services/product.service";

export async function GET() {
  const products =
    await ProductService.getAll();

  return Response.json(products);
}
```

---

# Error Handling

```tsx
export async function GET() {
  try {

    const products =
      await ProductService.getAll();

    return Response.json(products);

  } catch {

    return Response.json(
      {
        message:
          "Internal Server Error",
      },
      {
        status: 500,
      }
    );
  }
}
```

---

# Interview Questions

### Route Handler কী?

App Router-এর backend API।

---

### Route Handler কোথায় থাকে?

```text
app/api/**/route.ts
```

---

### POST body কিভাবে পড়বে?

```tsx
const body = await request.json();
```

---

### Query Parameter কিভাবে পড়বে?

```tsx
const { searchParams } =
new URL(request.url);
```

---

### Dynamic API Route কিভাবে করবে?

```text
app/api/products/[id]/route.ts
```

---

# Real Production Example

ধরো তুমি একটি Hotel Management System বানাচ্ছ।

```text
GET     /api/hotels

GET     /api/hotels/5

POST    /api/hotels

PATCH   /api/hotels/5

DELETE  /api/hotels/5
```

আর প্রতিটি route-এর flow হবে:

```text
Request
   │
   ▼
Route Handler
   │
   ▼
Validation
   │
   ▼
Service Layer
   │
   ▼
Repository / ORM (Prisma/Drizzle)
   │
   ▼
Database
   │
   ▼
Response
```

---

# Next.js Route Handlers vs Django REST Framework

| Next.js Route Handlers | Django REST Framework |
|-------------------------|-----------------------|
| `route.ts` | `views.py` / ViewSet |
| `Request` | `request` |
| `Response.json()` | `Response()` |
| `GET()` | `list()` / `retrieve()` |
| `POST()` | `create()` |
| `PATCH()` | `partial_update()` |
| `DELETE()` | `destroy()` |

যেহেতু তুমি DRF শিখছ, এই mapping বুঝতে পারলে Next.js backend শেখা অনেক সহজ হবে।

---

# 🎯 Chapter 7 Summary

- ✅ `app/api/.../route.ts` দিয়ে API তৈরি করা যায়।
- ✅ `GET`, `POST`, `PUT`, `PATCH`, `DELETE` একই file-এ define করা যায়।
- ✅ `request.json()` দিয়ে request body পড়া হয়।
- ✅ `new URL(request.url)` দিয়ে query params পড়া হয়।
- ✅ Business logic service layer-এ রাখা production best practice।
- ✅ Route Handler ছোট রাখো, validation ও database logic আলাদা layer-এ রাখো।

---

# 📚 Course Progress

```text
✅ Chapter 1  Data Fetching Basics
✅ Chapter 2  Fetch Caching
✅ Chapter 3  Static vs Dynamic Rendering
✅ Chapter 4  Parallel vs Sequential Fetching
✅ Chapter 5  Dynamic Routes
✅ Chapter 6  generateMetadata
✅ Chapter 7  Route Handlers

Next →
🚀 Chapter 8: Server Actions (Next.js-এর সবচেয়ে শক্তিশালী Feature)
```

Chapter 8-এ আমরা শিখব **Server Actions**, যেখানে আলাদা API route না লিখেই form submit, database insert/update/delete, cache revalidation এবং redirect করার production-level workflow তৈরি করা যায়।

-----
# Chapter 8: Server Actions (Next.js App Router)

এটি **Next.js App Router-এর সবচেয়ে শক্তিশালী Feature**।

Server Actions-এর আগে সাধারণত Flow এমন ছিল:

```text
Client Form
    │
    ▼
fetch("/api/products")
    │
    ▼
Route Handler
    │
    ▼
Database
    │
    ▼
Response
```

অর্থাৎ, **একটি API Route লিখতে হতো।**

কিন্তু Server Actions এ অনেক ক্ষেত্রে API Route লাগেই না।

---

# Server Action কী?

Server Action হলো এমন একটি **Server-side Function** যেটা Client Component বা Server Component থেকে call করা যায়।

এটি শুধুমাত্র Server-এ execute হয়।

---

# Old Way (API Route)

Form

↓

POST

↓

API Route

↓

Database

↓

Response

---

# New Way

Form

↓

Server Action

↓

Database

↓

Done

---

# Example Project

আমরা একটি Todo App বানাবো।

```text
app
│
├── todos
│      ├── page.tsx
│      ├── actions.ts
│      └── TodoForm.tsx
```

---

# Step 1

## actions.ts

```tsx
"use server";

export async function createTodo(formData: FormData) {
  const title = formData.get("title");

  console.log(title);

  // Database Insert হবে এখানে
}
```

---

## `"use server"` কী?

এটি Next.js-কে বলে

```text
এই File-এর Function গুলো

Server-এ চলবে।
```

---

# Step 2

Server Component

```tsx
import TodoForm from "./TodoForm";

export default function Page() {
  return (
    <div>
      <TodoForm />
    </div>
  );
}
```

---

# Step 3

Client Component

```tsx
"use client";

import { createTodo } from "./actions";

export default function TodoForm() {
  return (
    <form action={createTodo}>
      <input
        name="title"
        placeholder="Todo"
      />

      <button>
        Save
      </button>
    </form>
  );
}
```

---

# Flow

```text
Browser

↓

Form Submit

↓

Server Action

↓

Database

↓

Return
```

API Route লাগলো?

**না।**

---

# FormData

ধরো

```html
<input
name="title"
/>

<input
name="price"
/>
```

Server Action

```tsx
"use server";

export async function createProduct(
  formData: FormData
) {
  const title =
    formData.get("title");

  const price =
    formData.get("price");
}
```

---

# Database Example

```tsx
"use server";

import { db } from "@/lib/db";

export async function createProduct(
  formData: FormData
) {

  const title =
    formData.get("title") as string;

  const price =
    Number(
      formData.get("price")
    );

  await db.product.create({
    data: {
      title,
      price,
    },
  });
}
```

---

# Without Server Action

```text
Form

↓

fetch()

↓

POST

↓

API Route

↓

Database
```

---

# With Server Action

```text
Form

↓

Server Action

↓

Database
```

---

# Validation

```tsx
"use server";

export async function createUser(
formData:FormData
){

const name=
formData.get("name");

if(!name){

throw new Error(
"Name Required"
);

}

}
```

---

# Redirect

Save করার পরে

```text
/products
```

এ পাঠাতে চাই।

```tsx
"use server";

import { redirect }
from "next/navigation";

export async function createProduct(
formData:FormData
){

// Save

redirect("/products");

}
```

---

Flow

```text
Save

↓

Redirect

↓

Products Page
```

---

# Cache Problem

ধরো

```text
Products Page
```

Cache-এ আছে।

নতুন Product Add করলে

পুরানো Data দেখাবে।

---

Solution

```text
revalidatePath()
```

---

Example

```tsx
"use server";

import {
revalidatePath
}
from "next/cache";

export async function createProduct(
formData:FormData
){

// Save Database

revalidatePath(
"/products"
);

}
```

---

Flow

```text
Insert

↓

Clear Cache

↓

Next Visit

↓

Fresh Data
```

---

# Update Example

```tsx
"use server";

export async function updateProduct(
id:number,
formData:FormData
){

await db.product.update({

where:{
id
},

data:{

title:
formData.get("title")

}

})

}
```

---

# Delete Example

```tsx
"use server";

export async function deleteProduct(
id:number
){

await db.product.delete({

where:{
id
}

})

}
```

---

Client

```tsx
<button
onClick={()=>
deleteProduct(5)
}
>
Delete
</button>
```

> **Best Practice:** সাধারণত delete/update-ও `<form action={...}>` দিয়ে করা ভালো, কারণ এতে progressive enhancement ও pending state সহজে handle করা যায়।

উদাহরণ:

```tsx
<form action={deleteProduct.bind(null, 5)}>
  <button type="submit">Delete</button>
</form>
```

---

# useFormStatus()

Loading Button

```tsx
"use client";

import {
useFormStatus
}
from "react-dom";

function SubmitButton(){

const {pending}=
useFormStatus();

return(

<button
disabled={pending}
>

{
pending
?
"Saving..."
:
"Save"
}

</button>

)

}
```

---

Form

```tsx
<form action={createProduct}>

<input
name="title"
/>

<SubmitButton/>

</form>
```

---

# useActionState()

Server থেকে validation error বা success message দেখানোর জন্য `useActionState` ব্যবহার করা যায়।

```tsx
"use client";

import { useActionState } from "react";
import { createProduct } from "./actions";

const initialState = {
  message: "",
};

export default function ProductForm() {
  const [state, formAction] =
    useActionState(createProduct, initialState);

  return (
    <form action={formAction}>
      <input name="title" />

      <button>
        Save
      </button>

      <p>{state.message}</p>
    </form>
  );
}
```

Server Action:

```tsx
"use server";

export async function createProduct(
  prevState: { message: string },
  formData: FormData
) {
  const title = formData.get("title");

  if (!title) {
    return {
      message: "Title is required",
    };
  }

  // Save...

  return {
    message: "Product created successfully",
  };
}
```

---

# Authentication

Server Action-এ

```tsx
import { cookies } from "next/headers";
```

বা authentication library (যেমন NextAuth/Auth.js) ব্যবহার করে user verify করা যায়।

```text
User

↓

Cookie

↓

Server Action

↓

Database
```

---

# Production Folder

```text
app

├── products

│     ├── page.tsx

│     ├── actions.ts

│     ├── ProductForm.tsx

│     └── ProductList.tsx

lib

services

db
```

---

# Best Practice

❌ সব Database Logic

```text
actions.ts
```

এ লিখো না।

---

ভালো Architecture

```text
Server Action

↓

ProductService

↓

Repository

↓

Database
```

---

Example

```tsx
"use server";

import { ProductService }
from "@/services/product";

export async function createProduct(
formData:FormData
){

await ProductService.create(
formData
);

revalidatePath(
"/products"
);

}
```

---

# Server Action vs API Route

| Server Action | API Route |
|--------------|-----------|
| Form Submit | Public API |
| Internal CRUD | Mobile App |
| Simple Server Mutation | Third-party Integration |
| Less Boilerplate | External Consumers |

---

# কখন Server Action ব্যবহার করবে?

✅ Form Submit

✅ Login

✅ Registration

✅ Product Create

✅ Update

✅ Delete

✅ Comment

---

# কখন API Route ব্যবহার করবে?

✅ Mobile App

✅ Public API

✅ Third-party Integration

✅ Webhook

✅ External Client

---

# Interview Questions

### Server Action কী?

Server-এ execute হওয়া function যা UI থেকে সরাসরি call করা যায়।

---

### `"use server"` কেন লাগে?

Function-টি server-only হিসেবে mark করার জন্য।

---

### `revalidatePath()` কী?

নির্দিষ্ট route-এর cache invalidate করে যাতে নতুন data দেখা যায়।

---

### `redirect()` কী?

Server Action শেষ হওয়ার পরে অন্য page-এ পাঠানোর জন্য।

---

### Server Action এবং API Route-এর পার্থক্য?

Server Action মূলত **internal UI → server mutations**-এর জন্য, আর API Route হলো **HTTP API** যা external client-ও ব্যবহার করতে পারে।

---

# 🏗 Real Production Flow

```text
Product Form
      │
      ▼
Server Action
      │
      ▼
Validation
      │
      ▼
ProductService
      │
      ▼
Repository
      │
      ▼
Database
      │
      ▼
revalidatePath("/products")
      │
      ▼
redirect("/products")
```

---

# 🎯 Chapter 8 Summary

- ✅ `"use server"` দিয়ে Server Action তৈরি করা হয়।
- ✅ `<form action={serverAction}>` দিয়ে সরাসরি submit করা যায়।
- ✅ `FormData` থেকে input পড়া হয়।
- ✅ `redirect()` দিয়ে navigation করা যায়।
- ✅ `revalidatePath()` দিয়ে cache refresh করা যায়।
- ✅ `useFormStatus()` দিয়ে pending/loading state দেখানো যায়।
- ✅ `useActionState()` দিয়ে validation ও server response UI-তে দেখানো যায়।
- ✅ Business logic service layer-এ রাখা production best practice।

---

# 📚 Course Progress

```text
✅ Chapter 1  Data Fetching Basics
✅ Chapter 2  Fetch Caching
✅ Chapter 3  Static vs Dynamic Rendering
✅ Chapter 4  Parallel vs Sequential Fetching
✅ Chapter 5  Dynamic Routes
✅ Chapter 6  generateMetadata
✅ Chapter 7  Route Handlers
✅ Chapter 8  Server Actions

Next →
🚀 Chapter 9: Loading UI + Suspense + Streaming
```

Chapter 9-এ আমরা শিখব কীভাবে Next.js **page পুরো load হওয়ার আগে** loading UI দেখায়, কীভাবে `Suspense` দিয়ে page-এর আলাদা অংশ independently load করা যায়, এবং কীভাবে **Streaming** ব্যবহার করে perceived performance অনেক উন্নত করা যায়। এটি বড় production application-এর জন্য অত্যন্ত গুরুত্বপূর্ণ।

------
# Chapter 9: Loading UI + Suspense + Streaming (Next.js App Router)

এটি **Next.js App Router-এর সবচেয়ে শক্তিশালী UX (User Experience) Feature**।

যদি এটি বুঝতে পারো, তাহলে Netflix, YouTube, Amazon-এর মতো **fast-feeling UI** তৈরি করতে পারবে।

---

# Problem

ধরো তোমার Dashboard Page-এ ৩টি API call আছে।

```text
Dashboard

├── User Profile (1s)
├── Analytics (5s)
└── Recent Orders (3s)
```

যদি সব data আসার পর page render হয়,

User কী দেখবে?

```text
Blank Screen

5 Seconds

↓

Everything Show
```

এটা খুব খারাপ User Experience।

---

# Solution

Next.js তিনটি Feature দেয়

```text
Loading UI

↓

Suspense

↓

Streaming
```

---

# Loading UI

ধরো তোমার Route

```text
app

└── dashboard

      ├── page.tsx

      └── loading.tsx
```

---

## page.tsx

```tsx
export default async function Dashboard() {

  const res = await fetch(
    "https://dummyjson.com/users",
    {
      cache: "no-store",
    }
  );

  const users = await res.json();

  return (
    <div>

      Dashboard

    </div>
  );
}
```

---

## loading.tsx

```tsx
export default function Loading() {
  return (
    <div>

      Loading Dashboard...

    </div>
  );
}
```

---

# Flow

```text
User

↓

dashboard

↓

loading.tsx

↓

page.tsx Ready

↓

Replace Loading
```

---

Browser

```text
Loading Dashboard...
```

↓

After API

```text
Dashboard
```

---

# Nested Loading

Folder

```text
app

├── dashboard

│      ├── loading.tsx

│      ├── page.tsx

│      │
│      └── settings

│             ├── loading.tsx

│             └── page.tsx
```

---

Dashboard Loading

```text
Loading Dashboard...
```

---

Settings Loading

```text
Loading Settings...
```

Next.js Route অনুযায়ী Loading দেখাবে।

---

# Skeleton Loading

Wrong

```text
Loading...
```

Better

```text
██████████

██████

████████████

██████
```

---

Example

```tsx
export default function Loading() {

  return (

    <div>

      <div className="h-8 w-52 animate-pulse rounded bg-gray-300" />

      <div className="mt-4 h-5 w-full animate-pulse rounded bg-gray-300" />

      <div className="mt-2 h-5 w-4/5 animate-pulse rounded bg-gray-300" />

    </div>

  );

}
```

---

# Suspense

ধরো Page

```text
Profile

Analytics

Orders
```

Analytics Slow

---

Without Suspense

```text
Wait

↓

Wait

↓

Wait

↓

Everything
```

---

With Suspense

```text
Profile

Orders

Loading Analytics...

↓

Analytics Ready
```

---

# Folder

```text
dashboard

├── page.tsx

├── Analytics.tsx

├── Orders.tsx

└── Profile.tsx
```

---

Analytics Component

```tsx
export default async function Analytics(){

const res=
await fetch(API);

const data=
await res.json();

return(

<div>

Analytics

</div>

)

}
```

---

Page

```tsx
import { Suspense } from "react";

import Analytics from "./Analytics";

export default function Dashboard() {

  return (

    <>

      <h1>Dashboard</h1>

      <Suspense
        fallback={
          <p>

            Loading Analytics...

          </p>
        }
      >

        <Analytics/>

      </Suspense>

    </>

  );

}
```

---

Flow

```text
Dashboard

↓

Show Immediately

↓

Analytics Loading

↓

Analytics Ready
```

---

# Multiple Suspense

```tsx
<Suspense
fallback={<p>Loading Profile...</p>}
>

<Profile/>

</Suspense>

<Suspense
fallback={<p>Loading Orders...</p>}
>

<Orders/>

</Suspense>

<Suspense
fallback={<p>Loading Analytics...</p>}
>

<Analytics/>

</Suspense>
```

---

Result

```text
Dashboard

Loading Profile

Loading Orders

Loading Analytics

↓

Profile

↓

Orders

↓

Analytics
```

প্রতিটি Component আলাদা সময়ে render হতে পারে।

---

# Streaming

এটাই Next.js-এর Magic।

---

Without Streaming

```text
Server

↓

Wait All Data

↓

HTML

↓

Browser
```

---

With Streaming

```text
Server

↓

Header

↓

Sidebar

↓

Footer

↓

Profile

↓

Analytics

↓

Orders
```

সব HTML একসাথে না গিয়ে,

**Piece by Piece** Browser-এ আসে।

---

Visual

```text
Request

↓

Header

↓

Sidebar

↓

Content

↓

Analytics

↓

Orders
```

Browser ধীরে ধীরে UI Build করে।

---

# Real Example

Dashboard

```text
Header

Sidebar

Statistics

Chart

Recent Orders

Activity
```

---

Timeline

```text
0 ms

Header

Sidebar

↓

300 ms

Statistics

↓

600 ms

Orders

↓

1500 ms

Chart
```

User কখনও Blank Screen দেখে না।

---

# Slow Component Example

```tsx
async function getData(){

await new Promise(

resolve=>

setTimeout(resolve,5000)

);

return{

name:"Atiar"

};

}
```

---

Component

```tsx
export default async function SlowComponent(){

const data=
await getData();

return(

<h1>

{data.name}

</h1>

)

}
```

---

Page

```tsx
import { Suspense } from "react";

<Suspense

fallback={
<p>

Loading...

</p>
}

>

<SlowComponent/>

</Suspense>
```

Result

```text
Loading...

↓

5 sec

↓

Atiar
```

---

# Error Boundary

Folder

```text
dashboard

├── page.tsx

├── loading.tsx

└── error.tsx
```

---

error.tsx

```tsx
"use client";

export default function Error({

error,

reset,

}:{

error:Error;

reset:()=>void;

}){

return(

<div>

<h2>

Something went wrong.

</h2>

<button
onClick={reset}
>

Retry

</button>

</div>

)

}
```

যদি Page Error দেয়

↓

এই UI দেখাবে।

---

# Loading vs Suspense

| loading.tsx | Suspense |
|-------------|----------|
| পুরো Route | নির্দিষ্ট Component |
| Automatic | Manual |
| Route Level | Component Level |

---

# Production Folder

```text
app

├── dashboard

│      ├── page.tsx

│      ├── loading.tsx

│      ├── error.tsx

│      ├── Analytics.tsx

│      ├── Orders.tsx

│      ├── Profile.tsx

│      └── layout.tsx
```

---

# Best Practice

❌ পুরো Page Suspense-এ রাখো না।

Bad

```tsx
<Suspense>

<Page/>

</Suspense>
```

---

Good

```tsx
<Header/>

<Sidebar/>

<Suspense>

<Analytics/>

</Suspense>

<Suspense>

<Orders/>

</Suspense>
```

কারণ Header এবং Sidebar দ্রুত দেখানো উচিত।

---

# Real Production Flow

```text
User

↓

Dashboard

↓

Header

↓

Sidebar

↓

Loading Analytics

↓

Loading Orders

↓

Analytics Ready

↓

Orders Ready
```

---

# Interview Questions

### loading.tsx কী?

Route Level Loading UI।

---

### Suspense কী?

Slow Component-এর জন্য fallback UI দেখায়।

---

### Streaming কী?

Server HTML ধাপে ধাপে Browser-এ পাঠায়।

---

### loading.tsx এবং Suspense-এর পার্থক্য?

loading.tsx Route Level

Suspense Component Level

---

### কেন Streaming Fast মনে হয়?

কারণ User দ্রুত UI দেখতে শুরু করে,

যদিও সব Data এখনও Load হয়নি।

---

# Dashboard Architecture

```text
Dashboard

│

├── Header

├── Sidebar

├── Stats

├── Analytics

├── Orders

├── Revenue

└── Activity
```

Streaming

```text
Header

↓

Sidebar

↓

Stats

↓

Orders

↓

Revenue

↓

Analytics
```

---

# 🎯 Chapter 9 Summary

| Feature | কাজ |
|----------|-----|
| `loading.tsx` | Route Loading |
| `Suspense` | Component Loading |
| `fallback` | Loading UI |
| Streaming | HTML ধাপে ধাপে পাঠায় |
| `error.tsx` | Error Boundary |
| Skeleton | ভালো Loading Experience |

---

# 📚 Course Progress

```text
✅ Chapter 1  Data Fetching
✅ Chapter 2  Fetch Cache
✅ Chapter 3  Static vs Dynamic
✅ Chapter 4  Parallel Fetch
✅ Chapter 5  Dynamic Routes
✅ Chapter 6  Metadata
✅ Chapter 7  Route Handler
✅ Chapter 8  Server Actions
✅ Chapter 9  Loading + Suspense + Streaming

Next →
🚀 Chapter 10: Cache Tags, revalidateTag(), revalidatePath(), cache(), unstable_cache() (Production Caching Mastery)
```

## 🎁 একটি গুরুত্বপূর্ণ Production Tip

একটি common pattern হলো:

```text
Layout
 ├── Header (Immediate)
 ├── Sidebar (Immediate)
 └── Main Content
      ├── Stats (Suspense)
      ├── Chart (Suspense)
      └── Recent Orders (Suspense)
```

এভাবে page-এর **critical UI আগে render** হয়, আর slow component-গুলো background-এ stream হয়ে আসে। এই pattern বড় Next.js application-এ খুবই জনপ্রিয়।

