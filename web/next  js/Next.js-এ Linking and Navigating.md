Next.js-এ Linking and Navigating মানে হলো এক পেজ থেকে অন্য পেজে যাওয়া, যেমন Home থেকে Products, Products থেকে Product Details, অথবা Login থেকে Register পেজে যাওয়া।

তুমি যেহেতু React জানো এবং Next.js শিখছ, তাই আমরা React-এর `react-router-dom`-এর সঙ্গে পার্থক্য বুঝে বাস্তব কোড দিয়ে শিখব।

## 1. Next.js-এ routing কীভাবে কাজ করে?

Next.js App Router-এ `app` ফোল্ডারের ভেতরে ফোল্ডার ও `page.tsx` ফাইল তৈরি করে route বানানো হয়।

Home page

`app/page.tsx`

/

Products page

`app/products/page.tsx`

/products

Product details

`app/products/[id]/page.tsx`

/products/1

## 2. Project structure তৈরি করো

ধরে নিচ্ছি তুমি Next.js App Router ব্যবহার করছ।

```
my-app/
└── app/
    ├── layout.tsx
    ├── page.tsx
    ├── about/
    │   └── page.tsx
    └── products/
        ├── page.tsx
        └── [id]/
            └── page.tsx
```

প্রতিটি `page.tsx` একটি route তৈরি করবে। যেমন `app/about/page.tsx` থেকে `/about` route পাওয়া যাবে।

## 3. `Link` দিয়ে এক পেজ থেকে অন্য পেজে যাওয়া

Next.js-এ internal navigation-এর জন্য সাধারণত `next/link`-এর `Link` component ব্যবহার করা হয়।

`app/page.tsx` — Home page

```

import Link from "next/link";

export default function HomePage() {
  return (
    <main>
      <h1>Welcome to My Website</h1>

      <nav>
        <Link href="/">Home</Link>
        {" | "}
        <Link href="/about">About</Link>
        {" | "}
        <Link href="/products">Products</Link>
      </nav>
    </main>
  );
}

```

এখানে:

- `import Link from "next/link"` — Next.js-এর navigation component import করে।
- `href="/"` — Home page-এ নিয়ে যায়।
- `href="/about"` — About page-এ নিয়ে যায়।
- `href="/products"` — Products page-এ নিয়ে যায়।

মনে রাখবে: সাধারণ internal navigation-এর জন্য `<a href="/about">`-এর বদলে `<Link href="/about">` ব্যবহার করাই ভালো। এতে Next.js client-side navigation-এর সুবিধা পাওয়া যায়।

## 4. প্রতিটি page-এর কোড লেখো

`app/about/page.tsx`

```

export default function AboutPage() {
  return (
    <main>
      <h1>About Us</h1>
      <p>This is the About page.</p>
    </main>
  );
}

```

`app/products/page.tsx`

```

import Link from "next/link";

export default function ProductsPage() {
  const products = [
    { id: 1, name: "Laptop" },
    { id: 2, name: "Mobile" },
    { id: 3, name: "Keyboard" },
  ];

  return (
    <main>
      <h1>Products</h1>

      {products.map((product) => (
        <div key={product.id}>
          <h2>{product.name}</h2>

          <Link href={`/products/${product.id}`}>
            View Details
          </Link>
        </div>
      ))}
    </main>
  );
}

```

এখানে template literal ব্যবহার করে প্রতিটি product-এর আলাদা URL তৈরি হচ্ছে।

- Laptop → `/products/1`
- Mobile → `/products/2`
- Keyboard → `/products/3`

এবার dynamic route তৈরি করি।

## 5. Dynamic route: `[id]`

ফাইল: `app/products/[id]/page.tsx`

```

type Props = {
  params: Promise<{ id: string }>;
};

export default async function ProductDetails({
  params,
}: Props) {
  const { id } = await params;

  return (
    <main>
      <h1>Product Details</h1>
      <p>Product ID: {id}</p>
    </main>
  );
}

```

Next.js-এর বর্তমান App Router-এ `params` একটি Promise, তাই এখানে `await params` ব্যবহার করা হয়েছে।

উদাহরণ:

| URL             | Output          |
| --------------- | --------------- |
| `/products/1`   | Product ID: 1   |
| `/products/2`   | Product ID: 2   |
| `/products/100` | Product ID: 100 |

এভাবে প্রতিটি product-এর জন্য আলাদা page ফাইল না বানিয়েও একটি dynamic page দিয়ে কাজ করা যায়।

## 6. Button click করে navigate করা — `useRouter()`

কখনো এমন প্রয়োজন হতে পারে যে user একটি button-এ click করলে login page, dashboard অথবা অন্য route-এ চলে যাবে।

এক্ষেত্রে `useRouter()` ব্যবহার করতে পারো।

`app/login/page.tsx`

```

"use client";

import { useRouter } from "next/navigation";

export default function LoginPage() {
  const router = useRouter();

  function handleLogin() {
    // Demo only: real authentication is needed.
    router.push("/dashboard");
  }

  return (
    <main>
      <h1>Login</h1>

      <button onClick={handleLogin}>
        Login
      </button>
    </main>
  );
}

```

`app/dashboard/page.tsx`

```

export default function DashboardPage() {
  return <h1>Dashboard</h1>;
}

```

এখন Login button click করলে `/dashboard` route-এ যাবে। তবে এই উদাহরণটি শুধু navigation দেখায়; এটি প্রকৃত login বা authentication করে না।

### `router.push()` বনাম `router.replace()`

`router.push("/dashboard")`

Browser history-তে নতুন entry যোগ করে। Back button চাপলে আগের page-এ যেতে পারবে।

`router.replace("/dashboard")`

বর্তমান history entry প্রতিস্থাপন করে। Login-এর পর আগের login page-এ ফিরে যাওয়ার সুযোগ এড়াতে এটি কাজে লাগতে পারে।

`router.back()`

Browser-এর আগের history entry-তে যায়।

`router.refresh()`

বর্তমান route-এর server-rendered data আবার fetch করে, যেখানে প্রযোজ্য।

`useRouter()` ব্যবহার করলে `"use client"` দিতে হবে, কারণ এটি Client Component-এর hook।

## 7. কোন ক্ষেত্রে কোনটি ব্যবহার করবে?

| কাজ                          | ব্যবহার                  |
| ---------------------------- | ------------------------ |
| Navbar link                  | `Link`                   |
| Product details link         | `Link`                   |
| Button click-এ navigation    | `useRouter()`            |
| Form submit সফল হলে redirect | `useRouter()`            |
| আগের page-এ ফেরা             | `router.back()`          |
| External website-এ যাওয়া     | `<a href="https://...">` |

External website-এর উদাহরণ:

```
<a
  href="https://github.com"
  target="_blank"
  rel="noopener noreferrer"
>
  Visit GitHub
</a>
```

## 8. এবার নিজে practice করো

## Navigation practice checklist

0/5

Home → About

Link দিয়ে /about page-এ যাও।

Products listing

কমপক্ষে ৩টি product দেখাও এবং প্রতিটির View Details link তৈরি করো।

Dynamic route

/products/10 খুললে Product ID: 10 দেখাও।

Button navigation

একটি button click করলে /dashboard-এ যাও।

Back navigation

একটি Go Back button তৈরি করে router.back() ব্যবহার করো।

সবশেষে terminal-এ চালাও:

```
npm run dev
```

তারপর `http://localhost:3000` খুলে navigation পরীক্ষা করো।

পরবর্তী গুরুত্বপূর্ণ বিষয়: `usePathname()` দিয়ে active navbar link চেনা, nested routes, `redirect()`, এবং Django REST Framework API থেকে পাওয়া data ব্যবহার করে dynamic product details page তৈরি করা। এগুলো শিখলে বাস্তব Next.js application-এ routing আরও ভালোভাবে ব্যবহার করতে পারবে।

---
চলো, এবার Next.js-এর Routing-এর পরবর্তী ধাপগুলো একটি বাস্তব Next.js + Django REST Framework (DRF) E-commerce project দিয়ে শিখি। আমরা `usePathname()`, Nested Routes, `redirect()` এবং API থেকে Dynamic Product Details তৈরি করব।

এই উদাহরণে ধরে নিচ্ছি:

- Next.js App Router ব্যবহার করছ।
- Frontend চলছে `http://localhost:3000`-এ।
- Django REST Framework API চলছে `http://127.0.0.1:8000`-এ।

# 1. `usePathname()` দিয়ে Active Navbar

Navbar-এ যে পেজটি বর্তমানে খোলা আছে, সেটির link আলাদা রঙে দেখাতে `usePathname()` ব্যবহার করবে।

LIVE EXAMPLE — ROUTE SELECTOR

HomeProductsAbout

বর্তমান pathname: /products

এটি ধারণাটি বোঝানোর demo; নিচের কোডটি তোমার প্রকৃত Next.js app-এ কাজ করবে।

## Step 1.1 — Navbar component তৈরি করো

ফাইল: `app/components/Navbar.tsx`

```

"use client";

import Link from "next/link";
import { usePathname } from "next/navigation";

const links = [
  { href: "/", label: "Home" },
  { href: "/products", label: "Products" },
  { href: "/about", label: "About" },
];

export default function Navbar() {
  const pathname = usePathname();

  return (
    <nav className="flex gap-6 p-4">
      {links.map((link) => {
        const isActive =
          link.href === "/"
            ? pathname === "/"
            : pathname === link.href ||
              pathname.startsWith(`${link.href}/`);

        return (
          <Link
            key={link.href}
            href={link.href}
            className={
              isActive
                ? "font-bold text-blue-600"
                : "text-gray-600"
            }
          >
            {link.label}
          </Link>
        );
      })}
    </nav>
  );
}

```

### কোডটি কীভাবে কাজ করে?

- `usePathname()` বর্তমান URL path দেয়, যেমন `/products/12`।
- `pathname === link.href` হলে exact route মেলে।
- `pathname.startsWith(...)` ব্যবহার করায় `/products/12` খুললেও Products navbar active থাকবে।
- Home-এর জন্য আলাদা condition রাখা হয়েছে, যাতে `/products`-এ গেলেও Home active না হয়।

কেন `"use client"`? `usePathname()` একটি React hook। এটি ব্যবহার করা component-কে Client Component করতে হয়।

## Step 1.2 — Navbar-কে সব page-এ দেখাও

ফাইল: `app/layout.tsx`

```

import Navbar from "./components/Navbar";
import type { ReactNode } from "react";

export default function RootLayout({
  children,
}: {
  children: ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        <Navbar />
        {children}
      </body>
    </html>
  );
}

```

এখন Home, Products ও About—সব page-এ Navbar দেখাবে।

# 2. Nested Routes — Parent ও Child Routes

ধরো, তোমার application-এ একটি Dashboard আছে। Dashboard-এর ভেতরে Overview, Products, Orders ও Settings page থাকবে।

Nested Routes দিয়ে এই structure তৈরি করা যায়।

app/dashboard/

`page.tsx`

/dashboard

`layout.tsx`

Shared layout

products/page.tsx

/dashboard/products

orders/page.tsx

/dashboard/orders

settings/page.tsx

/dashboard/settings

## Step 2.1 — Shared Dashboard layout

ফাইল: `app/dashboard/layout.tsx`

```

import Link from "next/link";
import type { ReactNode } from "react";

export default function DashboardLayout({
  children,
}: {
  children: ReactNode;
}) {
  return (
    <div className="p-6">
      <h1 className="mb-4 text-2xl font-bold">
        Admin Dashboard
      </h1>

      <nav className="mb-6 flex gap-4">
        <Link href="/dashboard">Overview</Link>
        <Link href="/dashboard/products">Products</Link>
        <Link href="/dashboard/orders">Orders</Link>
        <Link href="/dashboard/settings">Settings</Link>
      </nav>

      <hr className="mb-6" />

      {children}
    </div>
  );
}

```

## Step 2.2 — Child page তৈরি করো

ফাইল: `app/dashboard/page.tsx`

```
export default function DashboardPage() {
  return <h2>Dashboard Overview</h2>;
}
```

ফাইল: `app/dashboard/products/page.tsx`

```
export default function DashboardProductsPage() {
  return <h2>Manage Products</h2>;
}
```

ফাইল: `app/dashboard/orders/page.tsx`

```
export default function DashboardOrdersPage() {
  return <h2>Manage Orders</h2>;
}
```

`layout.tsx`-এর `{children}` জায়গায় বর্তমান route-এর page render হবে। তাই প্রতিটি child page-এ একই Navbar ও layout আবার লিখতে হবে না।

কখন ব্যবহার করবে? Admin dashboard, account settings, e-commerce category pages এবং একই layout-যুক্ত nested pages তৈরিতে।

# 3. `redirect()` দিয়ে অন্য পেজে পাঠানো

`redirect()` ব্যবহার করে server-side code থেকে user-কে অন্য route-এ পাঠাতে পারো।

যেমন, `/old-products` খুললে `/products`-এ পাঠানো।

ফাইল: `app/old-products/page.tsx`

```

import { redirect } from "next/navigation";

export default function OldProductsPage() {
  redirect("/products");
}

```

এখানে user `/old-products` route-এ গেলে Next.js তাকে `/products`-এ redirect করবে।

### `redirect()` কোথায় কাজে লাগে?

- কোনো পুরোনো route থেকে নতুন route-এ পাঠাতে।
- Server-side condition অনুযায়ী navigation করতে।
- Authentication check-এর পরে উপযুক্ত page-এ পাঠাতে।

উদাহরণ হিসেবে, কোনো server-side page-এ session না থাকলে:

```
import { redirect } from "next/navigation";

export default async function AccountPage() {
  const isLoggedIn = false; // Demo only

  if (!isLoggedIn) {
    redirect("/login");
  }

  return <h1>My Account</h1>;
}
```

এটি একটি demonstration। বাস্তব project-এ `isLoggedIn`-এর জায়গায় server-side session বা token যাচাই করতে হবে। Client থেকে পাঠানো কোনো boolean-কে authentication-এর প্রমাণ হিসেবে বিশ্বাস করবে না।

মনে রাখবে, `redirect()` সাধারণত server-side navigation-এর জন্য; button click-এর handler-এর ভেতরে এটি ব্যবহার না করে `useRouter()` ব্যবহার করবে। Next.js-এর Server Action-এ redirect করলে সেটি action-এর কাজ শেষ হওয়ার পরে ব্যবহার করতে হয়।

# 4. Django REST Framework API থেকে Products আনা

এবার সবচেয়ে গুরুত্বপূর্ণ অংশ: Next.js frontend-কে তোমার Django REST Framework backend-এর সঙ্গে যুক্ত করা।

ধরি, Django API এই URL-এ products return করছে:

`http://127.0.0.1:8000/api/products/`

API response এমন হতে পারে:

```
[
  {
    "id": 1,
    "name": "Laptop",
    "price": "65000.00",
    "description": "Core i5 laptop",
    "image": "http://127.0.0.1:8000/media/laptop.jpg"
  },
  {
    "id": 2,
    "name": "Mobile",
    "price": "25000.00",
    "description": "Android mobile",
    "image": "http://127.0.0.1:8000/media/mobile.jpg"
  }
]
```

এখানে ধরে নিচ্ছি API সরাসরি JSON array return করে। তোমার API যদি pagination ব্যবহার করে, যেমন `{ "results": [...] }`, তাহলে response handling একটু পরিবর্তন করতে হবে।

## Step 4.1 — API base URL সেট করো

Next.js project-এর root directory-তে `.env.local` ফাইল তৈরি করো।

```
DRF_API_URL=http://127.0.0.1:8000
```

এটি server-side code থেকে ব্যবহার করা যাবে। `NEXT_PUBLIC_` prefix না থাকায় সাধারণ client-side bundle-এ এটি expose হয় না।

Environment variable পরিবর্তন করলে Next.js dev server restart করবে।

## Step 4.2 — API fetch function তৈরি করো

ফাইল: `lib/api.ts`

```
const API_URL = process.env.DRF_API_URL;

export type Product = {
  id: number;
  name: string;
  price: string;
  description: string;
  image: string | null;
};

export async function getProducts(): Promise<Product[]> {
  if (!API_URL) {
    throw new Error("DRF_API_URL is not configured");
  }

  const response = await fetch(`${API_URL}/api/products/`, {
    cache: "no-store",
  });

  if (!response.ok) {
    throw new Error("Failed to fetch products from Django");
  }

  return response.json();
}

export async function getProduct(
  id: string,
): Promise<Product | null> {
  if (!API_URL) {
    throw new Error("DRF_API_URL is not configured");
  }

  const response = await fetch(
    `${API_URL}/api/products/${id}/`,
    { cache: "no-store" },
  );

  if (response.status === 404) {
    return null;
  }

  if (!response.ok) {
    throw new Error("Failed to fetch product");
  }

  return response.json();
}
```

এই function-গুলো server-side থেকে API request করার জন্য তৈরি।

- `getProducts()` — সব product আনে।
- `getProduct(id)` — একটি নির্দিষ্ট product আনে।
- `response.ok` — HTTP response সফল হয়েছে কি না পরীক্ষা করে।
- `cache: "no-store"` — request-এর response cache না করে প্রতিবার নতুন data আনে।

বাস্তব project-এ `Product` type-টি তোমার DRF serializer-এর field অনুযায়ী মিলিয়ে নেবে।

## Step 4.3 — Products listing page

`app/products/page.tsx`

```
import Link from "next/link";
import { getProducts } from "@/lib/api";

export default async function ProductsPage() {
  const products = await getProducts();

  return (
    <main className="p-6">
      <h1 className="mb-6 text-2xl font-bold">
        All Products
      </h1>

      <div className="grid grid-cols-1 gap-4 md:grid-cols-3">
        {products.map((product) => (
          <article
            key={product.id}
            className="rounded-lg border p-4"
          >
            <h2 className="text-lg font-semibold">
              {product.name}
            </h2>

            <p>Price: ৳{product.price}</p>

            <Link
              href={`/products/${product.id}`}
              className="mt-3 inline-block text-blue-600"
            >
              View Details
            </Link>
          </article>
        ))}
      </div>
    </main>
  );
}
```

এখানে `ProductsPage` একটি Server Component। তাই API request করার জন্য `useEffect()` বা `"use client"` লাগছে না।

# 5. Dynamic Product Details Page

এখন user যখন `View Details`-এ click করবে, তখন সেই product-এর ID অনুযায়ী Django API থেকে নির্দিষ্ট product আনতে হবে।

উদাহরণ:

- `/products/1` → Product ID 1-এর details
- `/products/2` → Product ID 2-এর details

ফাইল: `app/products/[id]/page.tsx`

```

import { notFound } from "next/navigation";
import { getProduct } from "@/lib/api";

type Props = {
  params: Promise<{ id: string }>;
};

export default async function ProductDetailsPage({
  params,
}: Props) {
  const { id } = await params;

  // Reject invalid IDs
  if (!/^[1-9]\d*$/.test(id)) {
    notFound();
  }

  const product = await getProduct(id);

  if (!product) {
    notFound();
  }

  return (
    <main className="mx-auto max-w-2xl p-6">
      <h1 className="text-3xl font-bold">
        {product.name}
      </h1>

      <p className="mt-3 text-xl">
        Price: ৳{product.price}
      </p>

      <p className="mt-4">
        {product.description}
      </p>

      {product.image && (
        <img
          src={product.image}
          alt={product.name}
          className="mt-5 max-w-sm rounded-lg"
        />
      )}
    </main>
  );
}

```

এই কোডে চারটি গুরুত্বপূর্ণ বিষয় আছে:

1. `params` থেকে URL-এর product ID পাওয়া যায়।
2. `getProduct(id)` Django API-তে request করে।
3. Product না পাওয়া গেলে `notFound()` চালানো হয়।
4. Product পাওয়া গেলে তার নাম, মূল্য, description ও image render হয়।

`notFound()` চালালে Next.js সংশ্লিষ্ট route-এর `not-found.tsx` থাকলে সেটি দেখাবে; না থাকলে default 404 UI দেখাবে। API server unavailable হলে `getProduct()` error throw করবে—সেটি আলাদাভাবে handle করতে হবে।

## 6. Loading ও Error UI তৈরি করো

বাস্তব application-এ API response আসতে সময় লাগতে পারে। তখন loading UI দেখানো এবং request ব্যর্থ হলে error message দেখানো দরকার।

Loading UI: `app/products/[id]/loading.tsx`

```
export default function Loading() {
  return (
    <div className="p-6" role="status">
      Loading product details...
    </div>
  );
}
```

404 UI: `app/products/[id]/not-found.tsx`

```
import Link from "next/link";

export default function ProductNotFound() {
  return (
    <main className="p-6">
      <h1 className="text-2xl font-bold">
        Product Not Found
      </h1>

      <p className="my-3">
        The requested product does not exist.
      </p>

      <Link href="/products" className="text-blue-600">
        Back to Products
      </Link>
    </main>
  );
}
```

Error UI: `app/products/[id]/error.tsx`

```
"use client";

export default function ProductError({
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <div className="p-6">
      <h2>Unable to load product</h2>

      <button
        onClick={() => reset()}
        className="mt-3 rounded bg-blue-600 px-4 py-2 text-white"
      >
        Try Again
      </button>
    </div>
  );
}
```

`loading.tsx` loading state দেখাবে, `not-found.tsx` product না থাকলে দেখাবে এবং `error.tsx` uncaught rendering/data-fetch error হলে recovery UI দেখাবে। এখানে error message ইচ্ছাকৃতভাবে generic রাখা হয়েছে।

## 7. সম্পূর্ণ flow কীভাবে কাজ করছে?

Next.js Products Page

`/products`

DRF API

`GET /api/products/`

Product List

প্রতিটি product-এর View Details link

Dynamic Product Page

`/products/1` → `GET /api/products/1/`

Product Details

Name, price, description, image

এই flow-তে browser-এর পরিবর্তে Next.js server Django API-তে request করছে। তাই server-to-server request-এর ক্ষেত্রে browser CORS restriction প্রযোজ্য নয়। তবে browser থেকে সরাসরি DRF API call করলে Django-তে CORS configuration প্রয়োজন হতে পারে।

আরেকটি গুরুত্বপূর্ণ বিষয়: Docker container-এর ভেতরে Next.js চললে `127.0.0.1:8000` সাধারণত Django container-কে বোঝাবে না। সে ক্ষেত্রে Docker service name দিয়ে API URL সেট করতে হবে।

## 8. এখন তোমার practical task

Implementation checklist

0 of 6

Active Navbar

Home, Products এবং About-এর active state ঠিক করো।

Nested Dashboard

Dashboard-এর মধ্যে Products ও Orders route তৈরি করো।

Redirect

/old-products থেকে /products-এ redirect করো।

DRF integration

Django API থেকে product list fetch করো।

Dynamic details

/products/1 খুলে API থেকে product-এর details দেখাও।

Error handling

404, loading এবং API failure UI পরীক্ষা করো।

তোমার project অনুযায়ী পরের সঠিক ধাপ: তুমি যেহেতু Next.js frontend-এর সঙ্গে Django REST Framework ব্যবহার করতে চাও, তোমার আসল API endpoint, serializer এবং product model-এর field অনুযায়ী integration মিলিয়ে নেওয়া উচিত।

তোমার Django API-এর product list URL কোনটি—`/api/products/`, নাকি অন্য কিছু? তোমার Product serializer ও ViewSet-এর code দিলে আমি তোমার project অনুযায়ী working integration তৈরি করে দিতে পারব।

------
