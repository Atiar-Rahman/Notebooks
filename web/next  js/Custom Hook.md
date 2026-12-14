Next.js / React-এ Custom Hook কীভাবে তৈরি করতে হয়, কীভাবে কাজ করে এবং বাস্তব প্রজেক্টে কীভাবে ব্যবহার করতে হয়—চলো Beginner থেকে Advanced পর্যন্ত উদাহরণসহ শিখি। আমরা JavaScript ব্যবহার করব।

# 1. Custom Hook কী?

Custom Hook হলো এমন একটি JavaScript function, যার মাধ্যমে React-এর built-in Hooks যেমন `useState`, `useEffect` ইত্যাদি ব্যবহার করে তৈরি করা logic একাধিক component-এ reuse করা যায়।

ধরো, তোমার দুটি component আছে:

- `Counter.jsx`
- `ProductCounter.jsx`

দুটিতেই counter logic ব্যবহার করতে হবে। একই logic বারবার না লিখে Custom Hook তৈরি করতে পারো।

useCounter()

Reusable counter logic

Counter.jsx

ProductCounter.jsx

একটি logic, একাধিক component-এ ব্যবহার।

মনে রাখবে: Custom Hook-এর নাম সাধারণত `use` দিয়ে শুরু হয়। যেমন `useCounter`, `useAuth`, `useFetch`, `useDebounce`।

## 2. প্রথম Custom Hook তৈরি করি

প্রথমে একটি সাধারণ counter component তৈরি করি, তারপর সেটির logic Custom Hook-এ সরিয়ে নেব।

### ধাপ ১: Custom Hook তৈরি

ফাইল: `hooks/useCounter.js`

```
import { useState } from "react";

export default function useCounter() {
  const [count, setCount] = useState(0);

  const increment = () => {
    setCount((prev) => prev + 1);
  };

  const decrement = () => {
    setCount((prev) => prev - 1);
  };

  const reset = () => {
    setCount(0);
  };

  return {
    count,
    increment,
    decrement,
    reset,
  };
}
```

এখানে কী হচ্ছে?

| কোড            | কাজ                               |
| -------------- | --------------------------------- |
| `useState(0)`  | Counter-এর initial value `0`      |
| `increment()`  | Count এক বাড়ায়                    |
| `decrement()`  | Count এক কমায়                     |
| `reset()`      | Count আবার `0` করে                |
| `return {...}` | Component-কে state ও function দেয় |

### ধাপ ২: Component-এ ব্যবহার

ফাইল: `components/Counter.jsx`

```
"use client";

import useCounter from "../hooks/useCounter";

export default function Counter() {
  const {
    count,
    increment,
    decrement,
    reset,
  } = useCounter();

  return (
    <div>
      <h2>Count: {count}</h2>

      <button onClick={increment}>
        Increase
      </button>

      <button onClick={decrement}>
        Decrease
      </button>

      <button onClick={reset}>
        Reset
      </button>
    </div>
  );
}
```

Next.js App Router-এ এই component-এ `useState`-ভিত্তিক Custom Hook ব্যবহার হচ্ছে বলে `"use client"` দিতে হবে।

### ধাপ ৩: কীভাবে কাজ করে?

Click

`increment()` function চলে

State

`setCount(prev => prev + 1)`

Render

UI-তে নতুন count দেখা যায়

React component যখন `useCounter()` কল করে, তখন Hook তার নিজস্ব state ও function দেয়। State পরিবর্তিত হলে সংশ্লিষ্ট component আবার render হয়।

## 3. নিজে চালিয়ে দেখো

নিচের interactive counter-টি React-এর একই ধরনের state update কীভাবে কাজ করে তা বোঝার জন্য।

Counter Demo

# 0

&#x20;Decrease IncreaseReset

এটি শেখার জন্য একটি demo; এটি তোমার Next.js project-এর component নয়।

## 4. Custom Hook একাধিক component-এ ব্যবহার

এখন `useCounter()` দুটি component-এ ব্যবহার করো।

```
"use client";

import useCounter from "../hooks/useCounter";

export function CounterA() {
  const { count, increment } = useCounter();

  return (
    <div>
      <h2>Counter A: {count}</h2>
      <button onClick={increment}>Increase A</button>
    </div>
  );
}

export function CounterB() {
  const { count, increment } = useCounter();

  return (
    <div>
      <h2>Counter B: {count}</h2>
      <button onClick={increment}>Increase B</button>
    </div>
  );
}
```

গুরুত্বপূর্ণ বিষয়: `CounterA` এবং `CounterB`-এর state আলাদা থাকবে। A-তে click করলে B-এর count পরিবর্তন হবে না। Custom Hook logic reuse করে, কিন্তু স্বয়ংক্রিয়ভাবে state share করে না।

একাধিক component-এর মধ্যে একই state share করতে চাইলে Context API বা অন্য state-management পদ্ধতি ব্যবহার করা যায়।

## 5. `useEffect` দিয়ে Custom Hook তৈরি

এবার বাস্তব উদাহরণ: Window-এর width জানার জন্য `useWindowWidth` Hook তৈরি করি।

ফাইল: `hooks/useWindowWidth.js`

```
import { useEffect, useState } from "react";

export default function useWindowWidth() {
  const [width, setWidth] = useState(0);

  useEffect(() => {
    function handleResize() {
      setWidth(window.innerWidth);
    }

    handleResize();

    window.addEventListener("resize", handleResize);

    return () => {
      window.removeEventListener(
        "resize",
        handleResize
      );
    };
  }, []);

  return width;
}
```

Component-এ ব্যবহার:

```
"use client";

import useWindowWidth from "../hooks/useWindowWidth";

export default function ScreenInfo() {
  const width = useWindowWidth();

  return (
    <div>
      <p>Window width: {width}px</p>

      {width < 768
        ? <p>Mobile layout</p>
        : <p>Desktop layout</p>}
    </div>
  );
}
```

এখানে তিনটি গুরুত্বপূর্ণ বিষয়:

1. Component প্রথম render-এ width `0` দিয়ে শুরু করে।
2. `useEffect` browser-এ চলার পর window-এর width নেয় এবং resize event শুনতে থাকে।
3. Component unmount হলে cleanup function event listener সরিয়ে দেয়।

এভাবে browser-specific logic একটি reusable Hook-এ রাখা যায়।

## 6. Next.js-এ Custom Hook-এর folder structure

তোমার Next.js App Router project-এ এভাবে রাখতে পারো:

```
my-app/
├── app/
│   ├── layout.js
│   ├── page.js
│   └── products/
│       └── page.js
├── components/
│   ├── Counter.jsx
│   └── ScreenInfo.jsx
└── hooks/
    ├── useCounter.js
    └── useWindowWidth.js
```

`app/page.js` থেকে counter দেখাতে:

```
import Counter from "../components/Counter";

export default function HomePage() {
  return (
    <main>
      <h1>Home Page</h1>
      <Counter />
    </main>
  );
}
```

এখানে `page.js` Server Component থাকতেই পারে। `Counter.jsx` নিজে Client Component, তাই তার ভেতরের state browser-এ কাজ করবে।

## 7. Custom Hook লেখার নিয়ম

- Hook-এর নাম `use` দিয়ে শুরু করো।
- Hook-কে React component অথবা অন্য Custom Hook-এর top level-এ কল করো।
- `if`, loop বা সাধারণ event handler-এর ভেতরে `useState`/`useEffect` কল করবে না।
- Hook-কে সাধারণ utility function ভেবো না; এর মধ্যে React Hooks-এর নিয়ম প্রযোজ্য।
- Custom Hook-এর উদ্দেশ্য হবে reusable stateful logic তৈরি করা।

## 8. এরপর কোন Custom Hook শিখবে?

`useAuth()`

Login status, current user, logout এবং authentication context-এর সঙ্গে কাজ করা। তোমার Django REST Framework backend-এর সঙ্গে বিশেষভাবে কাজে লাগবে।

Learn useAuth

`useFetch()`

API থেকে data fetch করা, loading/error state এবং cleanup সামলানো।

Learn useFetch

`useDebounce()`

Search input-এ প্রতিটি keystroke-এর পরপর API call না করে কিছুক্ষণ অপেক্ষা করে search করা।

Learn useDebounce

আমার পরামর্শ: প্রথমে `useCounter()` ভালোভাবে বোঝো, তারপর `useAuth()` শেখো। এতে তোমার Next.js frontend ও DRF authentication project-এ Custom Hook-এর বাস্তব ব্যবহার পরিষ্কার হবে।

---
Next.js-এ Custom Hook দিয়ে API থেকে data fetching করা খুবই গুরুত্বপূর্ণ। তুমি যেহেতু Django REST Framework (DRF) দিয়ে backend তৈরি করছ, তাই আমরা DRF API থেকে data fetch করার জন্য `useFetch()` Custom Hook তৈরি করব।

আমরা শিখব:

1. Custom Hook তৈরি করা।
2. API থেকে data fetch করা।
3. Loading ও error handle করা।
4. Next.js component-এ Hook ব্যবহার করা।
5. DRF API-এর সঙ্গে integrate করা।
6. Beginner-দের সাধারণ ভুলগুলো এড়ানো।

## 1. কীভাবে কাজ করবে?

Next.js Component

ProductList.jsx

Custom Hook: `useFetch()`

data, loading, error

Django REST Framework API

GET /api/products/

Custom Hook API call করবে এবং component-কে data, loading ও error দেবে। Component শুধু সেই ফলাফল UI-তে দেখাবে।

## 2. প্রথমে Custom Hook তৈরি করো

ফাইল: `hooks/useFetch.js`

```
"use client";

import { useEffect, useState } from "react";

export default function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    if (!url) {
      setLoading(false);
      setError("API URL is required");
      return;
    }

    const controller = new AbortController();

    async function fetchData() {
      setLoading(true);
      setError(null);

      try {
        const response = await fetch(url, {
          method: "GET",
          signal: controller.signal,
        });

        if (!response.ok) {
          throw new Error(
            `HTTP Error: ${response.status}`
          );
        }

        const result = await response.json();

        setData(result);
      } catch (err) {
        if (err.name !== "AbortError") {
          setError(err.message);
        }
      } finally {
        if (!controller.signal.aborted) {
          setLoading(false);
        }
      }
    }

    fetchData();

    return () => {
      controller.abort();
    };
  }, [url]);

  return { data, loading, error };
}
```

### কোডটি কীভাবে কাজ করে?

| কোড                               | কাজ                                                              |
| --------------------------------- | ---------------------------------------------------------------- |
| `useState(null)`                  | API data রাখে                                                    |
| `useState(true)`                  | Request চলার অবস্থা বোঝায়                                        |
| `useState(null)`                  | Error message রাখে                                               |
| `useEffect()`                     | URL পরিবর্তন হলে API request করে                                 |
| `fetch(url)`                      | Backend-এ GET request পাঠায়                                      |
| `response.ok`                     | HTTP response সফল কি না যাচাই করে                                |
| `AbortController`                 | Component unmount বা URL পরিবর্তনের সময় পুরোনো request বাতিল করে |
| `return { data, loading, error }` | Component-কে তিনটি value দেয়                                     |

গুরুত্বপূর্ণ: `fetch()` নিজে HTTP 404 বা 500 হলে reject করে না। তাই `response.ok` পরীক্ষা করা দরকার।

## 3. DRF API থেকে data fetch করো

ধরি, তোমার Django backend-এ এই API আছে:

```
GET http://127.0.0.1:8000/api/products/
```

API response এমন হতে পারে:

```
[
  {
    "id": 1,
    "name": "Laptop",
    "price": "65000.00"
  },
  {
    "id": 2,
    "name": "Keyboard",
    "price": "1500.00"
  }
]
```

এবার Next.js component তৈরি করো।

ফাইল: `components/ProductList.jsx`

```
"use client";

import useFetch from "@/hooks/useFetch";

export default function ProductList() {
  const {
    data,
    loading,
    error,
  } = useFetch(
    "http://127.0.0.1:8000/api/products/"
  );

  if (loading) {
    return <p>Loading products...</p>;
  }

  if (error) {
    return <p>Error: {error}</p>;
  }

  if (!data || data.length === 0) {
    return <p>No products found.</p>;
  }

  return (
    <div>
      <h1>Product List</h1>

      {data.map((product) => (
        <div key={product.id}>
          <h2>{product.name}</h2>
          <p>Price: ৳{product.price}</p>
        </div>
      ))}
    </div>
  );
}
```

এখানে `data` একটি array ধরে নেওয়া হয়েছে। তোমার DRF pagination চালু থাকলে response-এর গঠন আলাদা হতে পারে—যেমন `{ count, results }`। সে ক্ষেত্রে `data.results.map(...)` ব্যবহার করবে।

## 4. Page-এ component ব্যবহার করো

ফাইল: `app/products/page.jsx`

```
import ProductList from "@/components/ProductList";

export default function ProductsPage() {
  return (
    <main>
      <ProductList />
    </main>
  );
}
```

এখানে `page.jsx` Server Component-ই থাকবে। `ProductList.jsx` Client Component, তাই তার মধ্যে Custom Hook ব্যবহার করা যাচ্ছে।

## 5. Request-এর পুরো flow বোঝো

Step 1 — Component render

`loading = true`, তাই UI-তে “Loading products...” দেখাবে।

Step 2 — API request

`fetch()` Django backend-এ GET request পাঠাবে।

Step 3 — Response

JSON response `data`-তে সংরক্ষণ হবে, অথবা error হলে `error` সেট হবে।

Step 4 — UI update

React state পরিবর্তনের কারণে component re-render হবে এবং product list দেখা যাবে।

## 6. Django ও Next.js integration-এর গুরুত্বপূর্ণ বিষয়

তোমার backend ও frontend আলাদা port-এ চললে:

- Django: `http://127.0.0.1:8000`
- Next.js: `http://localhost:3000`

Django-তে Next.js origin-কে অনুমতি দিতে CORS configuration লাগতে পারে। `localhost` ও `127.0.0.1` browser-এর কাছে একই origin নয়।

Production project-এ API URL সরাসরি component-এ না লিখে environment variable ব্যবহার করো।

`.env.local`

```
NEXT_PUBLIC_API_URL=http://127.0.0.1:8000
```

ব্যবহার:

```
const API_URL = process.env.NEXT_PUBLIC_API_URL;

const { data, loading, error } = useFetch(
  `${API_URL}/api/products/`
);
```

`NEXT_PUBLIC_` দিয়ে শুরু হওয়া variable browser bundle-এ প্রকাশিত হয়। তাই এখানে কখনো secret key বা private credential রাখবে না।

আরেকটি বিষয়: এই `useFetch()` শুধু GET request-এর জন্য। POST, PUT, PATCH ও DELETE-এর জন্য সাধারণত আলাদা mutation function বা API service তৈরি করা ভালো। Next.js-এ শুধু data দেখানোর উদ্দেশ্যে অনেক ক্ষেত্রে Server Component থেকে fetch করাও সহজ; তবে interactive client-side UI-তে Custom Hook কার্যকর।

## 7. Beginner-দের সাধারণ ভুল

- `useFetch()`-এর নাম `fetchData()` রাখা—Custom Hook-এর নাম `use` দিয়ে শুরু হওয়া উচিত।
- Component-এর ভেতরে প্রতিবার সরাসরি fetch logic লেখা—reusable logic আলাদা Hook-এ রাখো।
- `response.ok` check না করা।
- `data` আসার আগেই `data.map()` করা।
- `useEffect`-এর dependency array বাদ দেওয়া।
- `AbortController` ব্যবহার না করে পুরোনো request চলতে দেওয়া।
- DRF paginated response-কে array ধরে নেওয়া।
- Browser CORS error-কে Django API-এর data error ভেবে নেওয়া।

পরবর্তী ধাপ: এই `useFetch()` Hook-কে উন্নত করে authentication token, query parameters, search, pagination, refresh এবং POST/PUT/DELETE operations যোগ করলে তোমার DRF + Next.js project-এ আরও বাস্তবভাবে ব্যবহার করতে পারবে।

----
চলো, এবার তোমার Django REST Framework + Next.js JavaScript প্রজেক্টের জন্য একটি reusable API system তৈরি করি। এখানে শুধু `useFetch()` নয়, বরং authentication token, search, pagination, refresh এবং CRUD operations-ও থাকবে।

আমরা production-এর দিকে মাথায় রেখে code সাজাব, যাতে একই API logic প্রতিটি component-এ বারবার লিখতে না হয়।

## 1. আমরা কী তৈরি করব?

Next.js UI

Product list · Search · Pagination · Forms

Custom Hooks

useFetch · useProducts · useMutation

API Service

Token · Query parameters · HTTP errors

Django REST Framework

JWT authentication · Filtering · Pagination · CRUD

আমাদের implementation-এ:

- `GET` — data fetch
- `POST` — নতুন product তৈরি
- `PUT` / `PATCH` — product update
- `DELETE` — product delete
- Search ও pagination — URL query parameters দিয়ে
- Refresh — প্রয়োজন হলে data আবার fetch
- JWT — protected API-তে authentication

একটি গুরুত্বপূর্ণ security বিষয়: browser-এ সংরক্ষিত JWT access token JavaScript দিয়ে পড়া গেলে XSS-এর ঝুঁকিতে চুরি হতে পারে। শেখার জন্য প্রথমে token-কে API service-এ pass করব; বাস্তব production authentication-এ নিরাপদ `HttpOnly` cookie ও server-side proxy/BFF architecture বিবেচনা করা ভালো।

## 2. Project folder structure

```
my-app/
├── app/
│   └── products/
│       └── page.jsx
├── components/
│   ├── ProductList.jsx
│   └── ProductForm.jsx
├── hooks/
│   ├── useFetch.js
│   └── useMutation.js
├── lib/
│   └── api.js
└── .env.local
```

`.env.local`

```
NEXT_PUBLIC_API_URL=http://127.0.0.1:8000
```

Django-তে তোমার API route যদি `/api/products/` হয়, তাহলে এই উদাহরণ সরাসরি মানিয়ে নিতে পারবে।

## 3. API service তৈরি করো

ফাইল: `lib/api.js`

এই ফাইলটি সব HTTP request সামলাবে। ফলে প্রতিটি Hook-এ আলাদাভাবে `fetch()`, JSON parsing ও error handling লিখতে হবে না।

```
const API_URL = process.env.NEXT_PUBLIC_API_URL;

export async function apiRequest(
  path,
  {
    method = "GET",
    token,
    params,
    body,
    signal,
  } = {}
) {
  if (!API_URL) {
    throw new Error("API URL is not configured");
  }

  const url = new URL(
    `${API_URL.replace(/\/$/, "")}/${path.replace(/^\//, "")}`
  );

  if (params) {
    Object.entries(params).forEach(([key, value]) => {
      if (value !== undefined && value !== null && value !== "") {
        url.searchParams.set(key, String(value));
      }
    });
  }

  const headers = {
    Accept: "application/json",
  };

  if (body !== undefined) {
    headers["Content-Type"] = "application/json";
  }

  if (token) {
    headers.Authorization = `Bearer ${token}`;
  }

  const response = await fetch(url.toString(), {
    method,
    headers,
    body: body === undefined ? undefined : JSON.stringify(body),
    signal,
  });

  if (!response.ok) {
    const message = await response.text();

    throw new Error(
      message || `Request failed: ${response.status}`
    );
  }

  if (response.status === 204) {
    return null;
  }

  const contentType = response.headers.get("content-type");

  if (!contentType?.includes("application/json")) {
    return null;
  }

  return response.json();
}
```

এখন `apiRequest()` দিয়ে token, query parameters ও request body-সহ সব ধরনের request পাঠানো যাবে।

উদাহরণ:

```
apiRequest("api/products/", {
  token,
  params: {
    search: "laptop",
    page: 2,
  },
});
```

এটি এমন একটি URL তৈরি করবে:

```
/api/products/?search=laptop&page=2
```

এবং token থাকলে request header-এ পাঠাবে:

```
Authorization: Bearer <access-token>
```

## 4. উন্নত `useFetch()` Custom Hook

ফাইল: `hooks/useFetch.js`

এই Hook-এর দায়িত্ব হলো GET request, loading, error, cancellation ও refresh পরিচালনা করা।

```
"use client";

import { useCallback, useEffect, useState } from "react";
import { apiRequest } from "@/lib/api";

export default function useFetch(path, options = {}) {
  const {
    token = null,
    params = {},
    enabled = true,
  } = options;

  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);
  const [refreshKey, setRefreshKey] = useState(0);

  const queryString = new URLSearchParams(
    Object.entries(params)
      .filter(([, value]) => value !== undefined &&
        value !== null && value !== "")
      .map(([key, value]) => [key, String(value)])
  ).toString();

  const refresh = useCallback(() => {
    setRefreshKey((key) => key + 1);
  }, []);

  useEffect(() => {
    if (!enabled || !path) {
      setLoading(false);
      return;
    }

    const controller = new AbortController();

    async function loadData() {
      setLoading(true);
      setError(null);

      try {
        const result = await apiRequest(
          queryString ? `${path}?${queryString}` : path,
          {
            token,
            signal: controller.signal,
          }
        );

        if (!controller.signal.aborted) {
          setData(result);
        }
      } catch (err) {
        if (!controller.signal.aborted) {
          setError(err.message || "Something went wrong");
        }
      } finally {
        if (!controller.signal.aborted) {
          setLoading(false);
        }
      }
    }

    loadData();

    return () => controller.abort();
  }, [path, queryString, token, enabled, refreshKey]);

  return {
    data,
    loading,
    error,
    refresh,
  };
}
```

### কী কী নতুন হলো?

- `token`: protected API access।
- `params`: search, page, ordering ইত্যাদি।
- `enabled`: প্রয়োজন না হলে request বন্ধ রাখা।
- `refresh()`: একই API আবার fetch করা।
- `AbortController`: পুরোনো request cancel করা।

মনে রাখবে: `params`-এর মানগুলো primitive string/number হিসেবে ব্যবহার করো। প্রতিটি render-এ নতুন object তৈরি হলেও এখানে query string তৈরি করে dependency স্থির রাখা হয়েছে।

## 5. POST, PUT, PATCH ও DELETE-এর জন্য `useMutation()`

GET request data পড়ে। কিন্তু create, update ও delete করার সময় user action-এর পরে request পাঠানো প্রয়োজন। সেজন্য আলাদা mutation Hook ব্যবহার করব।

ফাইল: `hooks/useMutation.js`

```
"use client";

import { useState } from "react";
import { apiRequest } from "@/lib/api";

export default function useMutation(token) {
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  async function mutate(path, options = {}) {
    setLoading(true);
    setError(null);

    try {
      return await apiRequest(path, {
        ...options,
        token,
      });
    } catch (err) {
      setError(err.message || "Request failed");
      throw err;
    } finally {
      setLoading(false);
    }
  }

  return {
    mutate,
    loading,
    error,
  };
}
```

এই Hook-এর `mutate()` function-এ HTTP method ও body পাঠাবে। যেমন:

```
await mutate("api/products/", {
  method: "POST",
  body: {
    name: "Laptop",
    price: "65000.00",
  },
});
```

এখানে error state-এ error রাখা হচ্ছে, আবার caller-এও `throw` করা হচ্ছে—তাই component-এ `try/catch` ব্যবহার করতে হবে।

## 6. Search ও pagination একসঙ্গে ব্যবহার

ধরি, DRF pagination response এভাবে আসে:

```
{
  "count": 42,
  "next": "http://127.0.0.1:8000/api/products/?page=2",
  "previous": null,
  "results": [
    {
      "id": 1,
      "name": "Laptop",
      "price": "65000.00"
    }
  ]
}
```

ফাইল: `components/ProductList.jsx`

```
"use client";

import { useState } from "react";
import useFetch from "@/hooks/useFetch";
import useMutation from "@/hooks/useMutation";

export default function ProductList({ token }) {
  const [searchInput, setSearchInput] = useState("");
  const [search, setSearch] = useState("");
  const [page, setPage] = useState(1);

  const {
    data,
    loading,
    error,
    refresh,
  } = useFetch("api/products/", {
    token,
    params: { search, page },
  });

  const {
    mutate,
    loading: deleting,
    error: mutationError,
  } = useMutation(token);

  async function handleSearch(event) {
    event.preventDefault();
    setPage(1);
    setSearch(searchInput.trim());
  }

  async function handleDelete(id) {
    const confirmed = window.confirm(
      "Delete this product?"
    );

    if (!confirmed) return;

    try {
      await mutate(`api/products/${id}/`, {
        method: "DELETE",
      });

      refresh();
    } catch {
      // Error is available in mutationError.
    }
  }

  const products = Array.isArray(data)
    ? data
    : data?.results ?? [];

  const hasNext = Array.isArray(data)
    ? false
    : Boolean(data?.next);

  const hasPrevious = Array.isArray(data)
    ? page > 1
    : Boolean(data?.previous);

  return (
    <section>
      <h1>Products</h1>

      <form onSubmit={handleSearch}>
        <input
          value={searchInput}
          onChange={(event) =>
            setSearchInput(event.target.value)
          }
          placeholder="Search products..."
        />

        <button type="submit">Search</button>
      </form>

      {loading && <p>Loading products...</p>}
      {error && <p role="alert">{error}</p>}
      {mutationError && (
        <p role="alert">{mutationError}</p>
      )}

      {!loading && !error && products.length === 0 && (
        <p>No products found.</p>
      )}

      {products.map((product) => (
        <article key={product.id}>
          <h2>{product.name}</h2>
          <p>Price: ৳{product.price}</p>

          <button
            disabled={deleting}
            onClick={() => handleDelete(product.id)}
          >
            Delete
          </button>
        </article>
      ))}

      <div>
        <button
          disabled={!hasPrevious || loading}
          onClick={() => setPage((p) => p - 1)}
        >
          Previous
        </button>

        <span> Page {page} </span>

        <button
          disabled={!hasNext || loading}
          onClick={() => setPage((p) => p + 1)}
        >
          Next
        </button>
      </div>
    </section>
  );
}
```

এখানে search submit করলে `search` state বদলাবে। Hook নতুন query parameter অনুযায়ী request করবে। Page বদলালেও একই Hook আবার fetch করবে।

নোট: Search-এর ক্ষেত্রে DRF-এ `SearchFilter` চালু থাকতে হবে। Pagination-এর জন্য pagination class configure করতে হবে। Backend-এ `search_fields` না থাকলে `?search=laptop` নিজে থেকে filtering করবে না।

## 7. POST ও PUT/PATCH দিয়ে product তৈরি ও update

ফাইল: `components/ProductForm.jsx`

```
"use client";

import { useState } from "react";
import useMutation from "@/hooks/useMutation";

export default function ProductForm({
  token,
  product = null,
  onSuccess,
}) {
  const [name, setName] = useState(product?.name ?? "");
  const [price, setPrice] = useState(product?.price ?? "");

  const { mutate, loading, error } = useMutation(token);

  async function handleSubmit(event) {
    event.preventDefault();

    try {
      const isEditing = Boolean(product);

      await mutate(
        isEditing
          ? `api/products/${product.id}/`
          : "api/products/",
        {
          method: isEditing ? "PATCH" : "POST",
          body: { name, price },
        }
      );

      onSuccess?.();
    } catch {
      // Hook-এর error state UI-তে দেখানো হবে।
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={name}
        onChange={(e) => setName(e.target.value)}
        placeholder="Product name"
        required
      />

      <input
        value={price}
        onChange={(e) => setPrice(e.target.value)}
        placeholder="Price"
        type="number"
        min="0"
        step="0.01"
        required
      />

      <button disabled={loading} type="submit">
        {loading
          ? "Saving..."
          : product
            ? "Update Product"
            : "Create Product"}
      </button>

      {error && <p role="alert">{error}</p>}
    </form>
  );
}
```

Create ও update সফল হওয়ার পর list refresh করতে পারো:

```
<ProductForm
  token={token}
  onSuccess={refresh}
/>
```

এটি `ProductList` component-এর ভেতরে বসালে একই component-এর `refresh` function ব্যবহার করা যাবে।

## 8. Authentication token কোথা থেকে আসবে?

যদি তোমার authentication system `AuthContext` দিয়ে access token সরবরাহ করে, তাহলে component-এ সেখান থেকে token নিতে পারো। উদাহরণস্বরূপ, তোমার context যদি `accessToken` return করে:

```
"use client";

import { useAuth } from "@/hooks/useAuth";
import ProductList from "@/components/ProductList";

export default function ProductsPage() {
  const { accessToken } = useAuth();

  if (!accessToken) {
    return <p>Please log in to view products.</p>;
  }

  return <ProductList token={accessToken} />;
}
```

এটি ধরে নিচ্ছে তোমার `useAuth()` Hook-এর API এমন। তোমার প্রকৃত AuthContext-এর property name ভিন্ন হলে সেটি মিলিয়ে নিতে হবে।

আরও নিরাপদ production ব্যবস্থা হলো `HttpOnly` cookie ব্যবহার করে Next.js server-side route/proxy থেকে DRF-এ request পাঠানো। সেক্ষেত্রে browser থেকে JavaScript দিয়ে token পড়তে হবে না।

## 9. Django REST Framework backend configuration

Frontend-এর search ও pagination কাজ করার জন্য DRF-এ প্রয়োজনীয় configuration থাকতে হবে।

`settings.py`-এর প্রাসঙ্গিক অংশ:

```
REST_FRAMEWORK = {    "DEFAULT_AUTHENTICATION_CLASSES": [        "rest_framework_simplejwt.authentication.JWTAuthentication",    ],    "DEFAULT_PERMISSION_CLASSES": [        "rest_framework.permissions.IsAuthenticated",    ],    "DEFAULT_FILTER_BACKENDS": [        "rest_framework.filters.SearchFilter",        "rest_framework.filters.OrderingFilter",    ],    "DEFAULT_PAGINATION_CLASS": (        "rest_framework.pagination.PageNumberPagination"    ),    "PAGE_SIZE": 10,}
```

Product ViewSet-এর উদাহরণ:

```
from rest_framework.viewsets import ModelViewSet
from rest_framework.permissions import IsAuthenticated
from rest_framework.filters import SearchFilter, OrderingFilter
from .models import Product
from .serializers import ProductSerializer
class ProductViewSet(ModelViewSet):    
	serializer_class = ProductSerializer    
	permission_classes = [IsAuthenticated]    
	filter_backends = [SearchFilter, OrderingFilter]    
	search_fields = ["name"]    
	ordering_fields = ["name", "price"]    
	def get_queryset(self):        
		return Product.objects.filter(           
		 owner=self.request.user        
		 )
```

নিজের model অনুযায়ী পরিবর্তন করবে: এখানে `owner` field ধরে নেওয়া হয়েছে। তোমার Product model-এ field-এর নাম আলাদা হলে সেটি ব্যবহার করবে। আর সব authenticated user-কে সব product দেখানোর অনুমতি দিতে চাইলে queryset-এর নিয়মও সেই অনুযায়ী বদলাতে হবে।

এখানে JWT authentication, search ও pagination configure করা হয়েছে। তবে production-এ user permission, ownership, serializer validation, CORS এবং error handling-ও পরীক্ষা করতে হবে।

## 10. শেষবারের মতো architecture বুঝে নাও

| Feature               | দায়িত্ব                                                     |
| --------------------- | ----------------------------------------------------------- |
| `lib/api.js`          | HTTP request, token header ও response parsing               |
| `useFetch.js`         | GET, loading, error, refresh                                |
| `useMutation.js`      | POST, PUT, PATCH, DELETE                                    |
| `ProductList.jsx`     | Search, pagination ও product display                        |
| `ProductForm.jsx`     | Product create/update                                       |
| Django REST Framework | Authentication, permission, filtering ও database operations |

এখন তোমার কাছে একটি reusable API architecture আছে। পরবর্তী উন্নত ধাপ হবে refresh-token expiry handling, 401 response-এ নিরাপদ token refresh, debounced search, এবং একাধিক component-এর মধ্যে server data cache ও synchronization। এগুলো যোগ করার আগে তোমার বর্তমান JWT/AuthContext structure-এর সঙ্গে মিলিয়ে নেওয়া উচিত, যাতে একাধিক জায়গা থেকে একই token refresh request না যায়।