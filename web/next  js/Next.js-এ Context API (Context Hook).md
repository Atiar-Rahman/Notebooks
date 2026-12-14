# Next.js Context API — Beginner থেকে Advanced (বাংলায়)

Next.js-এ Context API, `createContext()`, `useContext()` এবং `useState()` কীভাবে কাজ করে, কেন ব্যবহার করতে হয়, এবং বাস্তব প্রজেক্টে কীভাবে implement করতে হয়—আমরা ধাপে ধাপে শিখব।

তুমি যেহেতু Next.js দিয়ে frontend এবং Django REST Framework (DRF) দিয়ে backend তৈরি করতে চাও, তাই উদাহরণগুলো এমনভাবে দেখাব, যেন পরবর্তীতে Authentication, Login, User Profile, Theme এবং Dashboard তৈরি করতে পারো।

## ১. Context API কী?

ধরো, তোমার ওয়েবসাইটে কয়েকটি component আছে:

RootLayout / Provider

User: Atiar · Theme: Dark

Navbar

User name

Sidebar

User role

Profile

User details

Settings

Theme control

এখানে প্রতিটি component-এর প্রয়োজন হতে পারে একই user information অথবা theme।

Context API ব্যবহার না করলে `RootLayout → Navbar → Child → AnotherChild` এভাবে অনেক component-এর মধ্য দিয়ে props পাঠাতে হতে পারে। একে Prop Drilling বলে।

Context API ব্যবহার করলে একটি Provider-এর মধ্যে shared data রাখা যায় এবং তার অধীনে থাকা যেকোনো component সেই data access করতে পারে—মাঝখানের component-এ props পাঠানোর প্রয়োজন ছাড়াই।

### Context API কখন ব্যবহার করবে?

- Authentication state: user login করেছে কি না।
- User information: name, email, role।
- Theme: light/dark mode।
- Language preference: বাংলা/ইংরেজি।
- Shopping cart: cart items এবং quantity।

তবে সব state Context-এ রাখতে হয় না। কোনো state শুধু একটি component-এর প্রয়োজন হলে `useState()` যথেষ্ট।

## ২. Context API-এর মূল তিনটি অংশ

| Function          | কাজ                                                               |
| ----------------- | ----------------------------------------------------------------- |
| `createContext()` | Context তৈরি করে                                                  |
| `Provider`        | কোন component-গুলো shared data access করতে পারবে, তা নির্ধারণ করে |
| `useContext()`    | Context থেকে data ও functions নেয়                                 |

একটি গুরুত্বপূর্ণ বিষয়: Next.js App Router-এ Context তৈরি করে ব্যবহার করতে হলে সাধারণত Context Provider-কে Client Component করতে হয়। কারণ React Context এবং `useContext()` client-side interactivity-এর অংশ।

## ৩. প্রথমে একটি simple example

আমরা একটি counter তৈরি করব। Navbar এবং Counter component একই shared count ব্যবহার করবে।

প্রথমে project structure:

app/\
├── layout.js\
├── page.js\
├── context/\
│   └── CounterContext.js\
└── components/\
&#x20;   ├── Navbar.js\
&#x20;   └── Counter.js

### Step 1: Context তৈরি করো

`app/context/CounterContext.js`

```

"use client";

import { createContext, useContext, useState } from "react";

const CounterContext = createContext(null);

export function CounterProvider({ children }) {
  const [count, setCount] = useState(0);

  function increment() {
    setCount((previousCount) => previousCount + 1);
  }

  function decrement() {
    setCount((previousCount) => previousCount - 1);
  }

  return (
    <CounterContext.Provider
      value={{ count, increment, decrement }}
    >
      {children}
    </CounterContext.Provider>
  );
}

export function useCounter() {
  const context = useContext(CounterContext);

  if (context === null) {
    throw new Error(
      "useCounter must be used inside CounterProvider"
    );
  }

  return context;
}

```

কোডটি বুঝে নাও:

- `"use client"`: ফাইলটিকে Client Component module হিসেবে চিহ্নিত করে।
- `createContext(null)`: নতুন Context তৈরি করে।
- `useState(0)`: প্রথমে count-এর মান `0` রাখে।
- `increment()`: count এক বাড়ায়।
- `decrement()`: count এক কমায়।
- `value={{ count, increment, decrement }}`: data এবং functions সন্তান component-গুলোকে দেয়।
- `useCounter()`: Context ব্যবহারের জন্য একটি custom hook তৈরি করে।

এখানে `CounterContext.Provider` হলো Provider। `CounterProvider` হলো আমাদের তৈরি করা wrapper component।

### Step 2: Root Layout-এ Provider বসাও

`app/layout.js`

```

import { CounterProvider } from "./context/CounterContext";

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <CounterProvider>
          {children}
        </CounterProvider>
      </body>
    </html>
  );
}

```

এখন `CounterProvider`-এর মধ্যে render হওয়া page এবং তার descendants Context-এর data পেতে পারে।

মনে রাখবে: `layout.js` Server Component হিসেবেই থাকতে পারে। পুরো layout-এ `"use client"` যোগ করা দরকার নেই। শুধু Provider-কে Client Component করলেই হবে।

### Step 3: Navbar তৈরি করো

`app/components/Navbar.js`

```

"use client";

import { useCounter } from "../context/CounterContext";

export default function Navbar() {
  const { count } = useCounter();

  return (
    <nav>
      <h2>My Website</h2>
      <p>Current count: {count}</p>
    </nav>
  );
}

```

Navbar নিজে count-এর state তৈরি করেনি। এটি Context থেকে count পেয়েছে।

### Step 4: Counter component তৈরি করো

`app/components/Counter.js`

```

"use client";

import { useCounter } from "../context/CounterContext";

export default function Counter() {
  const { count, increment, decrement } = useCounter();

  return (
    <section>
      <h2>Counter: {count}</h2>

      <button onClick={increment}>Increase</button>
      <button onClick={decrement}>Decrease</button>
    </section>
  );
}

```

### Step 5: Page-এ component ব্যবহার করো

`app/page.js`

```

import Navbar from "./components/Navbar";
import Counter from "./components/Counter";

export default function HomePage() {
  return (
    <main>
      <Navbar />
      <hr />
      <Counter />
    </main>
  );
}

```

এখন `npm run dev` চালিয়ে browser-এ দেখো।

উদাহরণটির সম্ভাব্য UI

## My Website

Count: 0

# Counter: 0

Increase +Decrease −

এটি শেখার জন্য একটি interactive preview। এটি তোমার Next.js project-এর সঙ্গে সংযুক্ত নয়।

ফলাফল: Counter-এ Increase চাপলে `count` বদলাবে। Navbar এবং Counter—দুটিই একই Context-এর পরিবর্তিত মান পাবে এবং পুনরায় render হবে।

## ৪. Context API-এর ভিতরে আসলে কী ঘটে?

এটি ভালোভাবে বুঝলে Context নিয়ে আর বিভ্রান্ত হবে না।

1\. CounterProvider

`count = 0`

2\. Navbar + Counter

`useCounter()` দিয়ে একই Context access

3\. User clicks Increase

`setCount(previousCount => previousCount + 1)`

4\. React re-render

Navbar এবং Counter নতুন count দেখায়

তিনটি বিষয় মনে রাখবে:

1. Context নিজে state পরিবর্তন করে না। আমরা `useState` দিয়ে state পরিবর্তন করি।
2. Provider-এর `value` পরিবর্তিত হলে সেই Context ব্যবহারকারী consumer-গুলো সাধারণত পুনরায় render হয়।
3. Context database নয়। Page refresh করলে সাধারণ `useState`-এর value আবার initial value-তে ফিরে যায়।

## ৫. Next.js-এ Authentication Context তৈরি করা

এবার বাস্তব প্রজেক্টের গুরুত্বপূর্ণ অংশ। তুমি যদি Django REST Framework backend ব্যবহার করো, তাহলে Next.js-এর Context দিয়ে frontend-এ login করা user-এর information ও authentication-related UI state manage করতে পারবে।

ধরো, backend থেকে login-এর পর এমন user data পাওয়া যাচ্ছে:

```
{
  "id": 1,
  "email": "user@example.com",
  "first_name": "Atiar",
  "role": "customer"
}
```

আমাদের প্রয়োজন:

- Login-এর পর user information রাখা।
- Navbar-এ user-এর নাম দেখানো।
- Logout করলে user information clear করা।
- Dashboard-এ user information ব্যবহার করা।
- Page refresh-এর পর session যাচাই করা।

### Step 1: AuthContext তৈরি করো

`app/context/AuthContext.js`

```

"use client";

import {
  createContext,
  useContext,
  useState,
  useEffect,
} from "react";

const AuthContext = createContext(null);

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    async function loadUser() {
      try {
        const response = await fetch("/api/auth/me", {
          credentials: "include",
          cache: "no-store",
        });

        if (response.ok) {
          const data = await response.json();
          setUser(data);
        } else {
          setUser(null);
        }
      } catch (error) {
        console.error("Failed to load user:", error);
        setUser(null);
      } finally {
        setLoading(false);
      }
    }

    loadUser();
  }, []);

  function login(userData) {
    setUser(userData);
  }

  function logout() {
    setUser(null);
  }

  return (
    <AuthContext.Provider
      value={{ user, loading, login, logout }}
    >
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  const context = useContext(AuthContext);

  if (context === null) {
    throw new Error("useAuth must be used inside AuthProvider");
  }

  return context;
}

```

এখানে গুরুত্বপূর্ণ ব্যাখ্যা:

- `user`: বর্তমানে UI-তে ব্যবহৃত user information।
- `loading`: user session যাচাই হচ্ছে কি না।
- `login(userData)`: সফল login-এর পর user state সেট করে।
- `logout()`: frontend-এর user state clear করে।
- `useEffect()`: component mount হওয়ার পর `/api/auth/me` endpoint থেকে session যাচাই করার চেষ্টা করে।

সতর্কতা: `/api/auth/me` এখানে একটি উদাহরণ endpoint। এটি তোমার project-এ তৈরি থাকতে হবে। DRF-এর endpoint সরাসরি ব্যবহার করলে URL এবং cookie/CORS/CSRF configuration অনুযায়ী পরিবর্তন করতে হবে। শুধু `setUser(null)` করলেই backend session বা refresh token বাতিল হয় না।

### Step 2: AuthProvider Root Layout-এ বসাও

`app/layout.js`

```

import { AuthProvider } from "./context/AuthContext";

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <AuthProvider>
          {children}
        </AuthProvider>
      </body>
    </html>
  );
}

```

এখন Provider-এর অধীনে থাকা Client Components `useAuth()` ব্যবহার করতে পারবে।

### Step 3: Navbar-এ user information দেখাও

`app/components/Navbar.js`

```

"use client";

import { useAuth } from "../context/AuthContext";

export default function Navbar() {
  const { user, loading, logout } = useAuth();

  if (loading) {
    return <nav>Checking session...</nav>;
  }

  return (
    <nav>
      {user ? (
        <>
          <span>
            Welcome, {user.first_name || user.email}
          </span>

          <button onClick={logout}>
            Logout
          </button>
        </>
      ) : (
        <a href="/login">Login</a>
      )}
    </nav>
  );
}

```

এখন user login করা থাকলে Navbar-এ নাম দেখাবে। Login না থাকলে Login link দেখাবে।

কিন্তু এই উদাহরণে `logout()` শুধু frontend state পরিষ্কার করে। Production-এ logout button-কে backend logout endpoint-এ request পাঠাতে হবে, যাতে server-side session বা refresh token-ও যথাযথভাবে বাতিল হয়।

### Step 4: Login page থেকে Context update করো

`app/login/LoginForm.js`

```

"use client";

import { useState } from "react";
import { useRouter } from "next/navigation";
import { useAuth } from "../context/AuthContext";

export default function LoginForm() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState("");

  const { login } = useAuth();
  const router = useRouter();

  async function handleSubmit(event) {
    event.preventDefault();
    setError("");

    try {
      const response = await fetch("/api/auth/login", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        credentials: "include",
        body: JSON.stringify({ email, password }),
      });

      const data = await response.json();

      if (!response.ok) {
        setError(data.detail || "Login failed");
        return;
      }

      // Expected: data.user contains the user profile.
      login(data.user);

      router.push("/dashboard");
      router.refresh();
    } catch {
      setError("Unable to connect to the server.");
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="email"
        value={email}
        onChange={(event) => setEmail(event.target.value)}
        placeholder="Email"
        required
      />

      <input
        type="password"
        value={password}
        onChange={(event) => setPassword(event.target.value)}
        placeholder="Password"
        required
      />

      <button type="submit">Login</button>

      {error && <p role="alert">{error}</p>}
    </form>
  );
}

```

এখানে `/api/auth/login` এবং `data.user` হলো উদাহরণ contract। তোমার DRF API যদি `access` ও `refresh` token সরাসরি return করে, তাহলে response handling আলাদা হবে। এই code একাই token-কে নিরাপদ cookie-তে সংরক্ষণ করে না।

Production authentication-এর জন্য সাধারণত httpOnly cookie-তে token রাখার উপযুক্ত server-side ব্যবস্থা, CSRF protection, এবং backend permission checks দরকার। শুধু Context-এর `user` দেখে private API access অনুমোদন করা যাবে না।

## ৬. Next.js Context API-তে ৫টি গুরুত্বপূর্ণ ভুল

ভুল ১: Provider ছাড়া `useContext()` ব্যবহার করা

```
const { user } = useAuth();
```

`AuthProvider`-এর বাইরে এটি ব্যবহার করলে Context-এর value পাওয়া যাবে না। তাই আমরা custom hook-এর মধ্যে error check রেখেছি।

ভুল ২: Client Component-এ `"use client"` না দেওয়া

`useState`, `useEffect`, `useContext`-এর মতো client-side Hook ব্যবহারকারী ফাইলে সাধারণত `"use client"` লাগবে। Directive-টি ফাইলের একেবারে শুরুতে লিখবে।

ভুল ৩: Context-কে permanent storage মনে করা

```
const [user, setUser] = useState(null);
```

Refresh করলে state reset হতে পারে। Session পুনরুদ্ধারের জন্য backend endpoint বা নিরাপদ session mechanism প্রয়োজন।

ভুল ৪: সব component-কে Client Component বানানো

শুধু Context ব্যবহারকারী interactive অংশগুলো Client Component করো। Server Component-এ data fetching, SEO এবং server-side কাজের সুবিধা বজায় রাখো।

ভুল ৫: সব data এক Context-এ রাখা

Authentication, theme এবং cart আলাদা Context-এ রাখলে দায়িত্ব আলাদা থাকে। অপ্রয়োজনীয় state পরিবর্তনে বেশি component re-render হওয়া এড়াতে পারো।

## ৭. Context API বনাম Props বনাম Redux

| বিষয়                | Props             | Context API                          | Redux Toolkit    |
| ------------------- | ----------------- | ------------------------------------ | ---------------- |
| Data পাঠানো         | Parent থেকে child | Provider-এর descendants              | Central store    |
| ছোট component state | ভালো              | সম্ভব                                | সাধারণত অতিরিক্ত |
| Shared auth state   | Props দিয়ে সম্ভব  | ভালো                                 | সম্ভব            |
| জটিল global state   | সীমিত সুবিধা      | সম্ভব, তবে ব্যবস্থাপনা কঠিন হতে পারে | ভালো             |
| Extra setup         | কম                | মাঝারি                               | তুলনামূলক বেশি   |

শুরুতে `useState` + Context API ভালোভাবে শেখো। পরে প্রয়োজন অনুযায়ী Zustand বা Redux Toolkit শিখতে পারবে। সব project-এ Redux লাগবে না।

## ৮. নিজের জ্ঞান যাচাই করো

1\. Context তৈরি করার function কোনটি?

useState()

createContext()

createProvider()

2\. Context-এর data পড়ার জন্য কোন Hook ব্যবহার হয়?

useEffect()

useRouter()

useContext()

3\. Context API কি নিজে database-এর মতো state persist করে?

হ্যাঁ, সবসময়

না, state persistence আলাদাভাবে করতে হয়

শুধু production-এ

4\. Next.js App Router-এ Context Provider কোথায় রাখা ভালো?

প্রয়োজনীয় component-গুলোর উপরে, যেমন layout-এর ভিতরে

প্রতিটি button-এর ভিতরে

শুধু page.js-এর বাইরে

আবার চেষ্টা করো

## ৯. Practice assignment

এই কাজগুলো নিজে implement করার চেষ্টা করো:

### তোমার practice checklist

0/4

Theme Context

Light/Dark mode toggle তৈরি করো। Navbar এবং page—দুই জায়গায় theme পরিবর্তন দেখাও।

Auth Context

user, loading, login(), logout() এবং session loading implement করো।

Protected Dashboard

User login না থাকলে dashboard-এর UI-তে login link দেখাও। Server-side/API authorization আলাদাভাবে নিশ্চিত করো।

DRF Integration

নিজের Django REST Framework API-এর login এবং current-user endpoint যুক্ত করো।

আমার পরামর্শ: প্রথমে Counter Context নিজে তৈরি করো, তারপর Authentication Context। এই দুটো বুঝতে পারলে Theme Context, Cart Context এবং অন্য global state তৈরি করা অনেক সহজ হবে।

পরবর্তী ধাপে সবচেয়ে গুরুত্বপূর্ণ বিষয় হলো Next.js-এ `AuthContext + custom hook + DRF JWT authentication + httpOnly cookie` একসঙ্গে কীভাবে কাজ করে, এবং কোন কাজ Server Component করবে আর কোন কাজ Client Component করবে।


------------
# Next.js + DRF Authentication — Beginner থেকে Production Architecture

এবার আমরা একটি বাস্তব Authentication System তৈরি করব, যেখানে Next.js App Router + Django REST Framework + JWT + httpOnly Cookie + AuthContext + Custom Hook একসঙ্গে কাজ করবে।

এখানে সবচেয়ে গুরুত্বপূর্ণ বিষয় হলো: প্রতিটি technology-এর আলাদা দায়িত্ব আছে। এগুলো বুঝে নিলে login, logout, protected dashboard, page refresh-এর পর session restore এবং secure API request implement করতে পারবে।

## ১. সম্পূর্ণ Authentication Architecture

Browser — Client Components

Login Form · Navbar · AuthContext · useAuth()

Next.js Server / Route Handler

Login · Cookie set/clear · Current user · Refresh token

Django REST Framework

JWT validation · User authentication · Permissions · Database

আমরা এখানে Backend-for-Frontend (BFF) pattern ব্যবহার করব। Browser সরাসরি JWT access token নিয়ে কাজ করবে না। Next.js server browser-এর request এবং DRF API-এর মধ্যে মধ্যস্থতা করবে।

এতে browser-এর JavaScript থেকে httpOnly cookie-এর token পড়া যাবে না। তবে মনে রেখো, cookie-based authentication-এর জন্য CSRF protection, secure cookie settings এবং server-side authorization-ও প্রয়োজন।

## ২. কোন কাজ Server Component করবে, কোন কাজ Client Component করবে?

Server Components

- Cookie থেকে session/token পড়া।
- DRF থেকে current user fetch করা।
- Protected page-এর server-side redirect।
- Private page-এর initial data fetch।

  উদাহরণ: `app/dashboard/page.js`

Client Components

- Login form-এর input state।
- Submit button ও loading state।
- `AuthContext` এবং `useAuth()`।
- Navbar-এ login/logout UI।
- Interactive theme বা menu।

  উদাহরণ: `app/components/LoginForm.js`

মূল নিয়ম: Server Component-এ `useContext()`, `useState()` বা `useEffect()` ব্যবহার করবে না। Server Component থেকে Client Provider-কে wrap করা যায়, কিন্তু Client Context-কে server-side authentication-এর বিকল্প হিসেবে ব্যবহার করা যাবে না।

## ৩. Project structure তৈরি করো

আমাদের উদাহরণটি JavaScript দিয়ে তৈরি হবে।

my-app/\
├── app/\
│   ├── api/\
│   │   └── auth/\
│   │       ├── login/route.js\
│   │       ├── logout/route.js\
│   │       └── me/route.js\
│   ├── components/\
│   │   ├── AuthProvider.js\
│   │   └── Navbar.js\
│   ├── context/\
│   │   └── AuthContext.js\
│   ├── dashboard/\
│   │   └── page.js\
│   ├── login/\
│   │   ├── page.js\
│   │   └── LoginForm.js\
│   ├── lib/\
│   │   └── server-auth.js\
│   ├── layout.js\
│   └── page.js\
└── .env.local

প্রথমে DRF backend-এ Simple JWT configure করো। উদাহরণস্বরূপ, তোমার backend-এর API এমন হতে পারে:

| Endpoint              | Method | কাজ                                  |
| --------------------- | ------ | ------------------------------------ |
| `/api/token/`         | POST   | Email/password দিয়ে JWT নেওয়া        |
| `/api/token/refresh/` | POST   | Refresh token দিয়ে নতুন access token |
| `/api/users/me/`      | GET    | Authenticated user-এর profile        |

এগুলো উদাহরণ URL। তোমার Django project-এ URL ও response schema মিলিয়ে নিতে হবে।

### Environment variable

`.env.local`

```
DJANGO_API_URL=http://127.0.0.1:8000
```

এটি শুধু server-side environment variable। নামের আগে `NEXT_PUBLIC_` দেবে না, কারণ backend URL-সংক্রান্ত server configuration-কে অপ্রয়োজনে browser bundle-এ প্রকাশ করার দরকার নেই।

## ৪. Login API Route: JWT-কে httpOnly Cookie-তে রাখা

ফাইল: `app/api/auth/login/route.js`

এই Route Handler browser থেকে email/password গ্রহণ করবে, DRF-এর token endpoint-এ পাঠাবে এবং token-গুলো cookie-তে রাখবে।

```

import { NextResponse } from "next/server";

export async function POST(request) {
  try {
    const { email, password } = await request.json();

    if (
      typeof email !== "string" ||
      typeof password !== "string" ||
      !email.trim() ||
      !password
    ) {
      return NextResponse.json(
        { detail: "Email and password are required." },
        { status: 400 }
      );
    }

    const response = await fetch(
      `${process.env.DJANGO_API_URL}/api/token/`,
      {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify({ email, password }),
        cache: "no-store",
      }
    );

    const data = await response.json();

    if (!response.ok) {
      return NextResponse.json(
        { detail: "Invalid credentials." },
        { status: 401 }
      );
    }

    if (!data.access || !data.refresh) {
      return NextResponse.json(
        { detail: "Unexpected authentication response." },
        { status: 502 }
      );
    }

    const result = NextResponse.json({ success: true });

    const secure = process.env.NODE_ENV === "production";

    result.cookies.set("access_token", data.access, {
      httpOnly: true,
      secure,
      sameSite: "lax",
      path: "/",
      maxAge: 60 * 5,
    });

    result.cookies.set("refresh_token", data.refresh, {
      httpOnly: true,
      secure,
      sameSite: "lax",
      path: "/",
      maxAge: 60 * 60 * 24,
    });

    return result;
  } catch {
    return NextResponse.json(
      { detail: "Authentication service unavailable." },
      { status: 502 }
    );
  }
}

```

### এখানে কী হচ্ছে?

1. Browser `/api/auth/login`-এ request পাঠায়।
2. Next.js server সেই credentials DRF-এর কাছে পাঠায়।
3. DRF credential যাচাই করে JWT ফেরত দেয়।
4. Next.js `httpOnly` cookie সেট করে।
5. Browser-এ response যায়, কিন্তু JavaScript দিয়ে token পড়া যায় না।

`maxAge` এখানে illustrative; DRF-এর token lifetime ও cookie lifetime সামঞ্জস্যপূর্ণ করতে হবে। Production-এ HTTPS, CSRF defence, login rate limiting এবং cookie-এর উপযুক্ত `secure` configuration নিশ্চিত করবে।

## ৫. AuthContext এবং Custom Hook

এখন browser-এর component-গুলোকে user information দিতে হবে। এখানে Context-এ JWT রাখব না। Context শুধু user profile, loading state এবং authentication UI update করবে।

`app/context/AuthContext.js`

```

"use client";

import {
  createContext,
  useContext,
  useState,
  useEffect,
} from "react";

const AuthContext = createContext(null);

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  async function refreshUser() {
    const response = await fetch("/api/auth/me", {
      credentials: "same-origin",
      cache: "no-store",
    });

    const data = await response.json();

    if (!response.ok) {
      setUser(null);
      return null;
    }

    setUser(data.user);
    return data.user;
  }

  useEffect(() => {
    refreshUser()
      .catch(() => setUser(null))
      .finally(() => setLoading(false));
  }, []);

  async function login(email, password) {
    const response = await fetch("/api/auth/login", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
      credentials: "same-origin",
      body: JSON.stringify({ email, password }),
    });

    const data = await response.json();

    if (!response.ok) {
      throw new Error(data.detail || "Login failed");
    }

    await refreshUser();
  }

  async function logout() {
    try {
      await fetch("/api/auth/logout", {
        method: "POST",
        credentials: "same-origin",
      });
    } finally {
      setUser(null);
    }
  }

  return (
    <AuthContext.Provider
      value={{ user, loading, login, logout, refreshUser }}
    >
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  const context = useContext(AuthContext);

  if (context === null) {
    throw new Error(
      "useAuth must be used inside AuthProvider"
    );
  }

  return context;
}

```

Custom Hook কেন তৈরি করলাম?

প্রতিটি component-এ বারবার `useContext(AuthContext)` না লিখে এখন শুধু লিখতে পারবে:

```
const { user, loading, login, logout } = useAuth();
```

এতে code পরিষ্কার থাকে এবং Provider ব্যবহার না করলে স্পষ্ট error পাওয়া যায়।

## ৬. Provider-কে Layout-এ বসাও

`app/components/AuthProvider.js`

```
"use client";

import { AuthProvider as Provider } from "../context/AuthContext";

export default function AuthProvider({ children }) {
  return <Provider>{children}</Provider>;
}
```

`app/layout.js`

```
import AuthProvider from "./components/AuthProvider";

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <AuthProvider>{children}</AuthProvider>
      </body>
    </html>
  );
}
```

এখানে Root Layout Server Component থাকে, আর `AuthProvider` Client Component। এটাই Next.js-এ Server ও Client Component একসঙ্গে ব্যবহারের একটি সাধারণ pattern।

## ৭. Current User API: Session Restore এবং Token Refresh

এই অংশটি authentication system-এর সবচেয়ে গুরুত্বপূর্ণ অংশগুলোর একটি।

Browser refresh হলে Context-এর `user` state আবার `null` হবে। তাই `/api/auth/me` endpoint-কে cookie ব্যবহার করে user profile ফিরিয়ে দিতে হবে। Access token expired হলে refresh token দিয়ে নতুন access token নিতে হবে।

ফাইল: `app/api/auth/me/route.js`

```

import { cookies } from "next/headers";
import { NextResponse } from "next/server";

const API = process.env.DJANGO_API_URL;

export async function GET() {
  const cookieStore = await cookies();

  let access = cookieStore.get("access_token")?.value;
  const refresh = cookieStore.get("refresh_token")?.value;

  if (!access && !refresh) {
    return NextResponse.json(
      { user: null },
      { status: 401 }
    );
  }

  async function fetchUser(token) {
    return fetch(`${API}/api/users/me/`, {
      headers: {
        Authorization: `Bearer ${token}`,
      },
      cache: "no-store",
    });
  }

  try {
    let profileResponse = access
      ? await fetchUser(access)
      : null;

    let refreshed = false;
    let newAccess = null;
    let newRefresh = null;

    if (!profileResponse?.ok && refresh) {
      const refreshResponse = await fetch(
        `${API}/api/token/refresh/`,
        {
          method: "POST",
          headers: {
            "Content-Type": "application/json",
          },
          body: JSON.stringify({ refresh }),
          cache: "no-store",
        }
      );

      if (refreshResponse.ok) {
        const tokenData = await refreshResponse.json();

        newAccess = tokenData.access;
        newRefresh = tokenData.refresh || null;

        if (newAccess) {
          access = newAccess;
          refreshed = true;
          profileResponse = await fetchUser(access);
        }
      }
    }

    if (!profileResponse?.ok) {
      const result = NextResponse.json(
        { user: null },
        { status: 401 }
      );

      result.cookies.set("access_token", "", {
        httpOnly: true,
        secure: process.env.NODE_ENV === "production",
        sameSite: "lax",
        path: "/",
        maxAge: 0,
      });

      // Clear refresh only if the refresh attempt failed.
      // Do not clear a potentially valid refresh cookie
      // just because the profile endpoint is temporarily down.
      if (refresh && !refreshed) {
        result.cookies.set("refresh_token", "", {
          httpOnly: true,
          secure: process.env.NODE_ENV === "production",
          sameSite: "lax",
          path: "/",
          maxAge: 0,
        });
      }

      return result;
    }

    const user = await profileResponse.json();
    const result = NextResponse.json({ user });

    if (refreshed) {
      const secure = process.env.NODE_ENV === "production";

      result.cookies.set("access_token", newAccess, {
        httpOnly: true,
        secure,
        sameSite: "lax",
        path: "/",
        maxAge: 60 * 5,
      });

      // Simple JWT may rotate refresh tokens when configured.
      if (newRefresh) {
        result.cookies.set("refresh_token", newRefresh, {
          httpOnly: true,
          secure,
          sameSite: "lax",
          path: "/",
          maxAge: 60 * 60 * 24,
        });
      }
    }

    return result;
  } catch {
    return NextResponse.json(
      { detail: "Authentication service unavailable." },
      { status: 502 }
    );
  }
}

```

### এই endpoint-এর flow

- Access token valid হলে DRF থেকে profile নিয়ে return করে।
- Access token expired বা invalid হলে refresh token দিয়ে নতুন access token নেওয়ার চেষ্টা করে।
- Refresh সফল হলে নতুন token cookie-তে রাখে।
- Refresh বা authentication ব্যর্থ হলে user-কে authenticated ধরে না।

এখানে `/api/users/me/`-কে এমন একটি endpoint হতে হবে, যা authenticated user-এর profile ফেরত দেয়। Simple JWT-এর refresh endpoint-এ token rotation চালু থাকলে নতুন refresh token-ও return হতে পারে।

Production note: উপরের উদাহরণটি শিক্ষামূলক baseline। বাস্তবে network failure আর invalid/expired refresh token আলাদা করে handle করবে; temporary DRF outage-এর কারণে valid refresh cookie মুছে দেবে না। Refresh token rotation ও blacklist configuration-ও backend-এ ঠিকমতো করতে হবে।

## ৮. Logout API তৈরি করো

`app/api/auth/logout/route.js`

```

import { cookies } from "next/headers";
import { NextResponse } from "next/server";

export async function POST() {
  const cookieStore = await cookies();

  const result = NextResponse.json({
    success: true,
  });

  const secure = process.env.NODE_ENV === "production";

  for (const name of ["access_token", "refresh_token"]) {
    result.cookies.set(name, "", {
      httpOnly: true,
      secure,
      sameSite: "lax",
      path: "/",
      maxAge: 0,
    });
  }

  return result;
}

```

এটি browser-এর session cookie clear করে। তবে cookie clear করা আর JWT invalidate করা এক জিনিস নয়। Token-এর মেয়াদ শেষ না হওয়া পর্যন্ত token অন্য কোথাও থাকলে সেটি বৈধ থাকতে পারে।

Production-এ প্রয়োজন অনুযায়ী DRF-এর refresh-token blacklist endpoint-ও ব্যবহার করবে এবং cookie-changing request-এ CSRF protection নিশ্চিত করবে।

## ৯. Login Form: Context ব্যবহার করে Login করা

ফাইল: `app/login/LoginForm.js`

```

"use client";

import { useState } from "react";
import { useRouter } from "next/navigation";
import { useAuth } from "../context/AuthContext";

export default function LoginForm() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState("");
  const [submitting, setSubmitting] = useState(false);

  const { login } = useAuth();
  const router = useRouter();

  async function handleSubmit(event) {
    event.preventDefault();
    setError("");
    setSubmitting(true);

    try {
      await login(email, password);

      router.replace("/dashboard");
      router.refresh();
    } catch (err) {
      setError(err.message || "Login failed");
    } finally {
      setSubmitting(false);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="email">Email</label>
      <input
        id="email"
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        autoComplete="username"
        required
      />

      <label htmlFor="password">Password</label>
      <input
        id="password"
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        autoComplete="current-password"
        required
      />

      <button disabled={submitting} type="submit">
        {submitting ? "Logging in..." : "Login"}
      </button>

      {error && <p role="alert">{error}</p>}
    </form>
  );
}

```

ফাইল: `app/login/page.js`

```
import LoginForm from "./LoginForm";

export default function LoginPage() {
  return (
    <main>
      <h1>Login</h1>
      <LoginForm />
    </main>
  );
}
```

Login Form-এ Context-এর `login()` call হবে। সেটি Next.js login route-এ request পাঠাবে, cookie set হবে এবং তারপর current-user endpoint দিয়ে profile load হবে।

## ১০. Server Component দিয়ে Protected Dashboard

এখন গুরুত্বপূর্ণ প্রশ্ন: কেউ login না করেই `/dashboard` URL-এ প্রবেশ করলে কী হবে?

শুধু Client Component-এ `if (!user) redirect` করলে protected content-এর server-side security নিশ্চিত হয় না। তাই Server Component-এও session যাচাই করব।

ফাইল: `app/lib/server-auth.js`

```

import "server-only";
import { cookies } from "next/headers";

const API = process.env.DJANGO_API_URL;

export async function getCurrentUser() {
  const cookieStore = await cookies();

  let access = cookieStore.get("access_token")?.value;
  const refresh = cookieStore.get("refresh_token")?.value;

  async function fetchUser(token) {
    return fetch(`${API}/api/users/me/`, {
      headers: {
        Authorization: `Bearer ${token}`,
      },
      cache: "no-store",
    });
  }

  try {
    let response = access ? await fetchUser(access) : null;

    if (!response?.ok && refresh) {
      const tokenResponse = await fetch(
        `${API}/api/token/refresh/`,
        {
          method: "POST",
          headers: {
            "Content-Type": "application/json",
          },
          body: JSON.stringify({ refresh }),
          cache: "no-store",
        }
      );

      if (tokenResponse.ok) {
        const tokens = await tokenResponse.json();
        access = tokens.access;

        if (access) {
          response = await fetchUser(access);
        }
      }
    }

    if (!response?.ok) {
      return null;
    }

    return await response.json();
  } catch {
    // Simplified example: production code should
    // distinguish service outages from invalid sessions.
    return null;
  }
}

```

এখানে একটি সূক্ষ্ম বিষয় আছে: Server Component cookie পড়তে পারে, কিন্তু render-এর সময় সাধারণভাবে response cookie পরিবর্তন করতে পারে না। তাই এই helper refresh করা access token শুধু বর্তমান request-এর জন্য ব্যবহার করে। Client-side `/api/auth/me` route নতুন cookie persist করার চেষ্টা করবে। Production architecture-এ token refresh-এর জন্য concurrency handling ও server-side error handling আরও শক্ত করতে হবে।

এবার Dashboard তৈরি করো।

`app/dashboard/page.js`

```

import { redirect } from "next/navigation";
import { getCurrentUser } from "../lib/server-auth";

export const dynamic = "force-dynamic";

export default async function DashboardPage() {
  const user = await getCurrentUser();

  if (!user) {
    redirect("/login");
  }

  return (
    <main>
      <h1>Dashboard</h1>

      <p>
        Welcome, {user.first_name || user.email}
      </p>

      <p>Email: {user.email}</p>
      <p>Role: {user.role}</p>
    </main>
  );
}

```

এখন Dashboard server-side user যাচাই করে render হবে। তবে তোমার backend outage হলে এই সরল helper-ও `null` দিতে পারে, ফলে user login page-এ redirect হবে। Production-এ invalid session-এর সঙ্গে upstream server failure আলাদা করে handle করবে।

আরও গুরুত্বপূর্ণ: Dashboard page-এর guard UI access নিয়ন্ত্রণ করে। DRF-এর প্রতিটি private API endpoint-এ authentication এবং permission checks থাকতেই হবে। Client-এর `user.role` বা Context-এর state-কে authorization-এর প্রমাণ হিসেবে বিশ্বাস করবে না।

## ১১. Navbar-এ Login এবং Logout

`app/components/Navbar.js`

```

"use client";

import Link from "next/link";
import { useRouter } from "next/navigation";
import { useAuth } from "../context/AuthContext";

export default function Navbar() {
  const { user, loading, logout } = useAuth();
  const router = useRouter();

  async function handleLogout() {
    await logout();
    router.replace("/login");
    router.refresh();
  }

  if (loading) {
    return <nav>Loading...</nav>;
  }

  return (
    <nav>
      <Link href="/">Home</Link>

      {user ? (
        <>
          <Link href="/dashboard">Dashboard</Link>
          <span>{user.first_name || user.email}</span>
          <button onClick={handleLogout}>Logout</button>
        </>
      ) : (
        <Link href="/login">Login</Link>
      )}
    </nav>
  );
}

```

এটি interactive UI। Navbar-এর login state Context থেকে আসে। Logout হলে API route cookie clear করে, তারপর Context user state clear করে।

## ১২. পুরো Authentication Flow একবার দেখে নাও

Step 1 — Login

Client Form → Next.js `/api/auth/login` → DRF JWT endpoint।

Step 2 — Secure Cookie

Next.js access ও refresh token `httpOnly` cookie-তে রাখে। JavaScript token পড়তে পারে না।

Step 3 — Load Profile

`AuthContext` → `useAuth()` → `/api/auth/me` → DRF current-user endpoint।

Step 4 — Refresh Token

Access token expired হলে server refresh token দিয়ে নতুন access token নেওয়ার চেষ্টা করে।

Step 5 — Protected Dashboard

Server Component session যাচাই করে; DRF API নিজেও প্রতিটি protected request authorize করে।

## ১৩. Production-এ যাওয়ার আগে Security Checklist

Security checklist

0/7

Production-এ HTTPS এবং Secure + HttpOnly cookie ব্যবহার করা

Cookie authentication-এর জন্য CSRF protection ও Origin validation implement করা

Login endpoint-এ rate limiting এবং generic authentication errors রাখা

Refresh token rotation ও blacklist policy ঠিক করা

DRF-এ IsAuthenticated এবং object/role-based permission যাচাই করা

API error, timeout এবং refresh-token concurrency সঠিকভাবে handle করা

Production build-এ protected data ও tokens log না করা

একটি বাস্তব production system-এ আরও কিছু বিষয় গুরুত্বপূর্ণ: CSRF token handling, token rotation-এর সময় একাধিক concurrent request, logout-এর পর refresh-token blacklist, এবং server outage-এর সময় সঠিক error response। উপরের code একটি শেখার foundation, audited production-ready authentication package নয়।

## ১৪. এখন তোমার শেখার সঠিক ক্রম

1. `createContext`, `useContext`, `useState` দিয়ে AuthContext বুঝবে।
2. Next.js Route Handler দিয়ে DRF-এর login endpoint proxy করবে।
3. `httpOnly` cookie সেট ও clear করা শিখবে।
4. `/api/auth/me` দিয়ে current user এবং session restore করবে।
5. Server Component-এ protected page implement করবে।
6. শেষে refresh rotation, CSRF, permissions ও automated tests যোগ করবে।

পরবর্তী বাস্তব ধাপ হিসেবে এই architecture-কে তোমার DRF project-এর সঙ্গে মিলিয়ে নেওয়া সবচেয়ে ভালো হবে—বিশেষ করে তোমার custom User model-এ email login, `role` field এবং Simple JWT-এর প্রকৃত response format অনুযায়ী endpoint ও permission configuration ঠিক করা।

----
# Next.js + Django REST Framework: Custom User, Email Login, JWT ও Role-Based Authentication

এবার আমরা একটি বাস্তব project structure তৈরি করব, যেখানে Django REST Framework হবে authentication-এর মূল backend এবং Next.js হবে frontend ও secure BFF layer।

তোমার লক্ষ্য হবে এমন একটি system তৈরি করা, যেখানে:

- Email ও password দিয়ে login করা যাবে।
- Django Simple JWT access ও refresh token তৈরি করবে।
- Next.js token-গুলো `httpOnly` cookie-তে রাখবে।
- `AuthContext` ও `useAuth()` frontend-এ user information পরিচালনা করবে।
- `user`, `staff`, `admin` role অনুযায়ী permission নির্ধারণ হবে।
- Dashboard server-side authentication যাচাই করবে।
- কেউ নিজের role পরিবর্তন করে admin হতে পারবে না।

প্রথমে architecture-টি বুঝে নাও।

Next.js Client

LoginForm · AuthContext · useAuth()

Next.js Route Handlers

Login proxy · JWT cookies · Current user · Logout

Django REST Framework

Custom User · Simple JWT · Authentication · Permissions

PostgreSQL

User · Password hash · Role · Account status

একটি security rule মনে রাখবে: Next.js-এর Context user-এর তথ্য দেখানোর জন্য; প্রকৃত authorization করবে Django backend।

## Phase 1 — Django Custom User Model

প্রথমে Django backend সঠিকভাবে তৈরি করতে হবে। ধরো, তোমার backend project-এর নাম `config` এবং app-এর নাম `accounts`।

```
python manage.py startapp accounts
pip install djangorestframework djangorestframework-simplejwt
```

`config/settings.py`-তে `accounts` ও DRF যোগ করো।

```
INSTALLED_APPS = [    # Django default apps...    "rest_framework",    "rest_framework_simplejwt",    "accounts",]AUTH_USER_MODEL = "accounts.User"
```

খুব গুরুত্বপূর্ণ: যদি project-এ আগে থেকেই database migration এবং user তৈরি হয়ে থাকে, তাহলে মাঝপথে `AUTH_USER_MODEL` পরিবর্তন করবে না। Existing project-এ custom user model যোগ করার জন্য migration/data migration পরিকল্পনা প্রয়োজন। নতুন project হলে initial migration-এর আগেই এটি নির্ধারণ করো।

### ১.১ User Manager তৈরি করো

`accounts/managers.py`

```
from django.contrib.auth.base_user import BaseUserManagerclass UserManager(BaseUserManager):    use_in_migrations = True    def create_user(self, email, password=None, **extra_fields):        if not email:            raise ValueError("Email is required.")        email = self.normalize_email(email)        user = self.model(            email=email,            **extra_fields,        )        if password:            user.set_password(password)        else:            user.set_unusable_password()        user.save(using=self._db)        return user    def create_superuser(self, email, password=None, **extra_fields):        extra_fields.setdefault("is_staff", True)        extra_fields.setdefault("is_superuser", True)        extra_fields.setdefault("is_active", True)        extra_fields.setdefault("role", "admin")        if extra_fields.get("is_staff") is not True:            raise ValueError("Superuser must have is_staff=True.")        if extra_fields.get("is_superuser") is not True:            raise ValueError("Superuser must have is_superuser=True.")        return self.create_user(email, password, **extra_fields)
```

এখানে `set_password()` ব্যবহার করায় Django password hash করে সংরক্ষণ করবে। কখনো plain-text password database-এ রাখবে না।

### ১.২ Custom User Model তৈরি করো

`accounts/models.py`

```
from django.contrib.auth.models import AbstractUserfrom django.db import modelsfrom .managers import UserManagerclass User(AbstractUser):    class Role(models.TextChoices):        USER = "user", "User"        STAFF = "staff", "Staff"        ADMIN = "admin", "Admin"    username = None    email = models.EmailField(        unique=True,        db_index=True,    )    role = models.CharField(        max_length=20,        choices=Role.choices,        default=Role.USER,    )    USERNAME_FIELD = "email"    REQUIRED_FIELDS = []    objects = UserManager()    def __str__(self):        return self.email
```

এখন email-ই হবে Django-এর login identifier।

`role` এবং `is_staff` এক জিনিস নয়:

- `role="user"`: সাধারণ user।
- `role="staff"`: তোমার application-এর staff user।
- `role="admin"`: application-এর administrator role।
- `is_staff=True`: Django Admin site-এ প্রবেশের জন্য প্রয়োজনীয় flag।
- `is_superuser=True`: Django-এর পূর্ণ permission bypass করার ক্ষমতা।

এগুলো আলাদা রাখলে application role এবং Django Admin access নিয়ন্ত্রণ করা সহজ হয়।

### ১.৩ Migration চালাও

```
python manage.py makemigrations accounts
python manage.py migrate
python manage.py createsuperuser
```

Superuser তৈরির সময় email ও password দেবে। Manager অনুযায়ী তার role `admin` হবে।

## Phase 2 — Email Login ও Simple JWT

### ২.১ JWT configuration

`config/settings.py`

```
from datetime import timedeltaREST_FRAMEWORK = {    "DEFAULT_AUTHENTICATION_CLASSES": [        "rest_framework_simplejwt.authentication.JWTAuthentication",    ],    "DEFAULT_PERMISSION_CLASSES": [        "rest_framework.permissions.IsAuthenticated",    ],}SIMPLE_JWT = {    "ACCESS_TOKEN_LIFETIME": timedelta(minutes=5),    "REFRESH_TOKEN_LIFETIME": timedelta(days=1),    "ROTATE_REFRESH_TOKENS": True,    "BLACKLIST_AFTER_ROTATION": True,}
```

যেহেতু refresh-token rotation চালু করেছি, তাই blacklist app-ও যোগ করতে হবে:

```
INSTALLED_APPS += [    "rest_framework_simplejwt.token_blacklist",]
```

তারপর:

```
python manage.py migrate
```

Simple JWT-এর blacklist app পুরোনো refresh token প্রত্যাখ্যান করতে সাহায্য করে। এটি access token-কে তাৎক্ষণিকভাবে revoke করে না; access token-এর lifetime ও revocation strategy আলাদাভাবে বিবেচনা করবে।

### ২.২ Email-based JWT serializer

`accounts/serializers.py`

```
from django.contrib.auth import authenticatefrom rest_framework import serializersfrom rest_framework_simplejwt.serializers import TokenObtainPairSerializerclass EmailTokenObtainPairSerializer(TokenObtainPairSerializer):    username_field = "email"    def validate(self, attrs):        email = attrs.get("email", "")        # Normalize email consistently with account creation.        attrs["email"] = email.strip().lower()        return super().validate(attrs)
```

`TokenObtainPairSerializer` Django-এর authentication system ব্যবহার করে credential যাচাই করে। যেহেতু আমাদের model-এর `USERNAME_FIELD = "email"`, email হবে authentication identifier।

উপরের serializer-এর `authenticate` import প্রয়োজন নেই; চাইলে সেটি বাদ দিতে পারো। এখানে মূল কাজটি Simple JWT-ই করছে।

### ২.৩ Token view ও user profile endpoint

`accounts/views.py`

```
from rest_framework import serializersfrom rest_framework.generics import RetrieveAPIViewfrom rest_framework.permissions import IsAuthenticatedfrom rest_framework_simplejwt.views import TokenObtainPairViewfrom rest_framework_simplejwt.views import TokenRefreshViewfrom .models import Userfrom .serializers import EmailTokenObtainPairSerializerclass EmailTokenObtainPairView(TokenObtainPairView):    serializer_class = EmailTokenObtainPairSerializerclass UserProfileSerializer(serializers.ModelSerializer):    class Meta:        model = User        fields = [            "id",            "email",            "first_name",            "last_name",            "role",        ]        read_only_fields = fieldsclass CurrentUserView(RetrieveAPIView):    serializer_class = UserProfileSerializer    permission_classes = [IsAuthenticated]    def get_object(self):        return self.request.user
```

এখানে profile serializer-এ password, `is_superuser` অথবা `is_staff` expose করছি না।

### ২.৪ URL configuration

`accounts/urls.py`

```
from django.urls import pathfrom .views import (    CurrentUserView,    EmailTokenObtainPairView,)from rest_framework_simplejwt.views import TokenRefreshViewurlpatterns = [    path("token/", EmailTokenObtainPairView.as_view(), name="token_obtain_pair"),    path("token/refresh/", TokenRefreshView.as_view(), name="token_refresh"),    path("users/me/", CurrentUserView.as_view(), name="current_user"),]
```

`config/urls.py`

```
from django.contrib import adminfrom django.urls import include, pathurlpatterns = [    path("admin/", admin.site.urls),    path("api/", include("accounts.urls")),]
```

এখন backend-এর endpoint-গুলো:

| Endpoint              | Method | কাজ                                  |
| --------------------- | ------ | ------------------------------------ |
| `/api/token/`         | POST   | Email ও password দিয়ে token নেওয়া    |
| `/api/token/refresh/` | POST   | Refresh token দিয়ে নতুন access token |
| `/api/users/me/`      | GET    | Current authenticated user           |

JWT endpoint-এর সফল response সাধারণত এমন হবে:

```
{
  "refresh": "<refresh-token>",
  "access": "<access-token>"
}
```

আর `/api/users/me/` থেকে আসবে:

```
{
  "id": 1,
  "email": "user@example.com",
  "first_name": "Atiar",
  "last_name": "Rahman",
  "role": "user"
}
```

এগুলো response format-এর উদাহরণ, বাস্তব token নয়।

## Phase 3 — Registration ও Role Escalation বন্ধ করা

একটি authentication system-এ বড় security mistake হলো registration request থেকে সরাসরি `role` গ্রহণ করা।

যদি কেউ এমন request পাঠায়:

```
{
  "email": "attacker@example.com",
  "password": "ExampleStrongPassword123!",
  "role": "admin"
}
```

তাহলে backend যেন তাকে admin বানিয়ে না দেয়।

### ৩.১ নিরাপদ registration serializer

`accounts/serializers.py`-তে যোগ করো:

```
from django.contrib.auth import get_user_modelfrom rest_framework import serializersUser = get_user_model()class RegistrationSerializer(serializers.ModelSerializer):    password = serializers.CharField(        write_only=True,        min_length=10,        trim_whitespace=False,    )    class Meta:        model = User        fields = [            "id",            "email",            "password",            "first_name",            "last_name",        ]        read_only_fields = ["id"]    def create(self, validated_data):        return User.objects.create_user(            role=User.Role.USER,            **validated_data,        )
```

এখানে `role` field-টি `fields`-এ নেই। ফলে registration-এর মাধ্যমে client নিজের role নির্ধারণ করতে পারবে না।

Password validation-এর জন্য production-এ Django-এর password validators-ও ব্যবহার করবে; শুধু minimum length যথেষ্ট নয়।

### ৩.২ Registration view যোগ করো

`accounts/views.py`-তে:

```
from rest_framework.generics import CreateAPIViewfrom rest_framework.permissions import AllowAnyfrom .serializers import RegistrationSerializerclass RegistrationView(CreateAPIView):    serializer_class = RegistrationSerializer    permission_classes = [AllowAny]
```

`accounts/urls.py`-তে:

```
from .views import RegistrationViewurlpatterns = [    path("register/", RegistrationView.as_view(), name="register"),    # আগের token, refresh এবং profile routes...]
```

এখন `POST /api/register/` দিয়ে account তৈরি হবে এবং default role হবে `user`।

Production-এ registration-এর পাশাপাশি email verification, duplicate email handling, rate limiting ও account activation policy যোগ করবে।

## Phase 4 — Role-Based Permission

শুধু login করা মানেই admin permission পাওয়া নয়। Django-তে আলাদা permission class তৈরি করো।

`accounts/permissions.py`

```
from rest_framework.permissions import BasePermissionclass IsStaffRole(BasePermission):    def has_permission(self, request, view):        user = request.user        return (            user.is_authenticated            and user.role in ["staff", "admin"]        )class IsAdminRole(BasePermission):    def has_permission(self, request, view):        user = request.user        return (            user.is_authenticated            and user.role == "admin"            and user.is_staff        )
```

এখানে admin permission-এর জন্য `role="admin"` এবং `is_staff=True` দুটোই চাওয়া হয়েছে। তোমার project-এ staff role-এর সংজ্ঞা অনুযায়ী permission policy পরিবর্তন করতে পারো।

উদাহরণ: একটি admin-only API

```
from rest_framework.response import Responsefrom rest_framework.views import APIViewfrom .permissions import IsAdminRoleclass AdminDashboardView(APIView):    permission_classes = [IsAdminRole]    def get(self, request):        return Response({            "message": "Welcome to admin dashboard",        })
```

এই view-এর URL-ও যোগ করতে হবে:

```
path(    "admin-dashboard/",    AdminDashboardView.as_view(),    name="admin-dashboard",)
```

DRF-এ global default হিসেবে `IsAuthenticated` রাখায় private endpoint-গুলো নিরাপদ default পাবে। Public registration ও login-এর মতো endpoint-এ স্পষ্টভাবে `AllowAny` ব্যবহার করতে হবে।

আরেকটি গুরুত্বপূর্ণ নিয়ম: Admin-এর user-management API তৈরি করলে কোনো সাধারণ user-কে `role`, `is_staff` বা `is_superuser` update করার অনুমতি দেবে না। এই fields পরিবর্তন কেবল অনুমোদিত administrative operation দিয়ে হবে।

## Phase 5 — Next.js-এর সঙ্গে Backend যুক্ত করা

এখন DRF-এর প্রকৃত endpoint অনুযায়ী Next.js code মিলিয়ে নিই।

`.env.local`

```
DJANGO_API_URL=http://127.0.0.1:8000
```

এটি Next.js server-এ ব্যবহার হবে। Browser থেকে সরাসরি DRF-এ request পাঠানোর প্রয়োজন নেই।

### ৫.১ Login Route

`app/api/auth/login/route.js`

এই route-এ আগের login implementation ব্যবহার করতে পারো। শুধু নিশ্চিত করবে যে DRF-এ request যাচ্ছে:

```
const response = await fetch(
  `${process.env.DJANGO_API_URL}/api/token/`,
  {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify({ email, password }),
    cache: "no-store",
  }
);
```

DRF-এর response থেকে `access` ও `refresh` নিয়ে `httpOnly` cookies সেট করবে। Browser-কে token response body-তে ফেরত দেবে না।

### ৫.২ Current-user Route

`app/api/auth/me/route.js`-এ profile fetch হবে:

```
const response = await fetch(
  `${process.env.DJANGO_API_URL}/api/users/me/`,
  {
    headers: {
      Authorization: `Bearer ${accessToken}`,
    },
    cache: "no-store",
  }
);
```

এখানে `accessToken` server-এর cookie থেকে পড়বে:

```
import { cookies } from "next/headers";

const cookieStore = await cookies();
const accessToken = cookieStore.get("access_token")?.value;
```

এগুলো Route Handler-এর ভিতরে ব্যবহার করবে, Client Component-এ নয়।

### ৫.৩ AuthContext-এর user shape

DRF-এর profile response অনুযায়ী Context-এ user থাকবে:

```
{
  id: 1,
  email: "user@example.com",
  first_name: "Atiar",
  last_name: "Rahman",
  role: "user"
}
```

তাই Navbar-এ:

```
const { user, loading } = useAuth();

if (loading) return <p>Loading...</p>;

return (
  <nav>
    {user ? (
      <span>
        {user.first_name || user.email}
      </span>
    ) : (
      <a href="/login">Login</a>
    )}
  </nav>
);
```

এখানে Context শুধু frontend state। Admin dashboard-এর প্রকৃত permission DRF-এ verify হবে।

### ৫.৪ Protected Dashboard

`app/dashboard/page.js`

```
import { redirect } from "next/navigation";
import { getCurrentUser } from "../lib/server-auth";

export const dynamic = "force-dynamic";

export default async function DashboardPage() {
  const user = await getCurrentUser();

  if (!user) {
    redirect("/login");
  }

  return (
    <main>
      <h1>Dashboard</h1>
      <p>Welcome, {user.first_name || user.email}</p>
      <p>Role: {user.role}</p>
    </main>
  );
}
```

এখানে `getCurrentUser()` আগের server-side helper-এর মতো cookie থেকে access token নিয়ে `/api/users/me/`-এ request করবে। Access token expired হলে refresh করার logic-ও server-side authentication flow-এর সঙ্গে যুক্ত করতে হবে।

Admin page-এর জন্য শুধু `user.role === "admin"` দেখে UI দেখানো যথেষ্ট নয়। Server-side session check-এর পাশাপাশি admin-এর জন্য একটি backend endpoint ব্যবহার করো, যেখানে `IsAdminRole` permission প্রয়োগ করা আছে।

## Phase 6 — Authentication API পরীক্ষা

Backend চালাও:

```
python manage.py runserver
```

তারপর Postman দিয়ে এই tests করো।

Test 1: Registration

`POST /api/register/`

```
{
  "email": "student@example.com",
  "password": "ExampleStrongPassword123!",
  "first_name": "Student"
}
```

Expected: account তৈরি হবে এবং role হবে `user`।

Test 2: Email Login

`POST /api/token/`

```
{
  "email": "student@example.com",
  "password": "ExampleStrongPassword123!"
}
```

Expected: `access` এবং `refresh` token পাওয়া যাবে।

Test 3: Current User

`GET /api/users/me/`

Header:

```
Authorization: Bearer <access-token>
```

Expected: authenticated user-এর profile পাওয়া যাবে।

Test 4: Role Escalation

Registration request-এ `"role": "admin"` যোগ করো।

Expected: role `admin` হয়ে যাবে না। Serializer-এ role writable field নয়।

## Phase 7 — Production-এর আগে কয়েকটি সংশোধন

1. Email normalization: User creation এবং login—দুই জায়গায় একই email normalization policy ব্যবহার করবে। যদি case-insensitive email login চাও, registration-এও `email.strip().lower()` ব্যবহার করো এবং database-এ case-insensitive uniqueness নিশ্চিত করো।
2. Refresh token rotation: নতুন refresh token ফেরত এলে cookie update করতে হবে। পুরোনো token blacklist করতে হবে।
3. Logout: Cookie clear করার পাশাপাশি refresh token blacklist endpoint-এ পাঠিয়ে server-side invalidation নিশ্চিত করবে।
4. CSRF: Cookie-ভিত্তিক authentication-এর জন্য state-changing request-এ CSRF token এবং trusted Origin validation implement করবে।
5. Role security: সাধারণ user যেন নিজের `role`, `is_staff` বা `is_superuser` পরিবর্তন করতে না পারে—serializer, view এবং permission level-এ নিশ্চিত করবে।
6. Automated tests: Login success/failure, expired token, refresh rotation, logout, anonymous access, role escalation ও admin-only endpoint পরীক্ষা করবে।

### একটি বাস্তব পার্থক্য মনে রাখবে

| Layer                 | দায়িত্ব                                    |
| --------------------- | ------------------------------------------ |
| Django Custom User    | Email, password hash, role, account status |
| Simple JWT            | Access ও refresh token তৈরি/যাচাই          |
| DRF Permission        | কোন user কোন API access করতে পারবে         |
| Next.js Route Handler | Cookie, token proxy, session endpoint      |
| AuthContext           | Frontend-এর user state                     |
| `useAuth()`           | Component-এ authentication state ব্যবহার   |
| Server Component      | Server-side data fetch ও page access check |

এগুলো আলাদা দায়িত্বে রাখলে project maintain করা সহজ হবে এবং authentication-এর ভুলগুলো কমবে।

পরবর্তী কাজ: এই code-গুলো তোমার project-এ বসানোর আগে তোমার বর্তমান Django `User` model, `settings.py`-এর `REST_FRAMEWORK` ও `SIMPLE_JWT` configuration এবং `urls.py` দেখে নিলে migration বা endpoint mismatch এড়ানো যাবে।

তুমি চাইলে তোমার বর্তমান Django `accounts/models.py` এবং `settings.py` এখানে paste করতে পারো—আমি সেগুলোর সঙ্গে মিলিয়ে পরবর্তী implementation সাজিয়ে দেব।


