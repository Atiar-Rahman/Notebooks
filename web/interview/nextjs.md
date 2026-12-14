# 200 Most Important Next.js Interview Questions and Answers

This is a comprehensive Next.js interview preparation guide covering Beginner to Advanced, suitable for Junior Frontend Developer, React Developer, Next.js Developer and Full Stack Developer positions.

The questions focus primarily on the modern Next.js App Router architecture, including practical development concepts and real-world applications.

Interview preparation roadmap

Total questions

# 200

| 1. Next.js Fundamentals          | 1–20    |
| -------------------------------- | ------- |
| 2. Routing and Navigation        | 21–40   |
| 3. Components and Rendering      | 41–60   |
| 4. Data Fetching and API         | 61–80   |
| 5. Server Actions and Forms      | 81–100  |
| 6. State Management and Hooks    | 101–120 |
| 7. Authentication and Security   | 121–140 |
| 8. Performance and Optimization  | 141–160 |
| 9. Advanced Next.js              | 161–180 |
| 10. Practical and Scenario-Based | 181–200 |

# Section 1: Next.js Fundamentals (1–20)

1\. What is Next.js?

Next.js is a React-based framework for building full-stack web applications. It provides routing, server-side rendering, static generation, data fetching, API endpoints and performance optimization.

2\. Why do we use Next.js instead of React?

React is a UI library, whereas Next.js is a framework built on React.

Next.js provides:

- File-based routing.
- Server Components.
- Server-side rendering.
- Static site generation.
- Image optimization.
- Built-in backend capabilities.
- SEO optimization.

3\. What are the main features of Next.js?

- App Router.
- Server and Client Components.
- SSR, SSG and ISR.
- File-based routing.
- API Route Handlers.
- Server Actions.
- Image and font optimization.
- Metadata management.

4\. What is the difference between React and Next.js?

| React                             | Next.js                   |
| --------------------------------- | ------------------------- |
| UI library                        | React framework           |
| Routing requires additional setup | Built-in routing          |
| CSR commonly used                 | SSR, SSG, CSR             |
| No built-in backend routing       | Route Handlers            |
| SEO requires additional work      | Built-in metadata support |

5\. What is App Router?

App Router is Next.js's modern routing system based on the `app` directory.

It supports layouts, nested routes, Server Components, loading states, error handling and Server Actions.

6\. What is Pages Router?

Pages Router is the older routing system based on the `pages` directory.

It uses functions such as:

- `getStaticProps()`
- `getServerSideProps()`
- `getStaticPaths()`

7\. What is the difference between App Router and Pages Router?

App Router uses React Server Components and nested layouts. Pages Router uses the older page-based architecture and data-fetching methods.

8\. What is the minimum folder structure of a Next.js application?

```
my-app/
├── app/
│   ├── layout.js
│   ├── page.js
│   └── globals.css
├── public/
├── components/
├── package.json
└── next.config.js
```

9\. What is `page.js`?

`page.js` defines the UI for a particular route.

```
export default function HomePage() {
  return <h1>Welcome to Next.js</h1>;
}
```

10\. What is `layout.js`?

`layout.js` defines shared UI that persists across multiple pages.

```
export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <Navbar />
        {children}
        <Footer />
      </body>
    </html>
  );
}
```

11\. What is the purpose of `next.config.js`?

It is used to configure Next.js features, such as image domains, redirects, rewrites, environment-related build settings and other framework options.

12\. What is the `public` directory?

It stores static assets such as images, icons and files.

Example:

```
public/
  logo.png
  banner.jpg
```

Access:

```
<img src="/logo.png" alt="Logo" />
```

13\. What is the difference between `npm`, `yarn` and `pnpm`?

They are JavaScript package managers.

- npm: Default Node.js package manager.
- Yarn: Alternative package manager.
- pnpm: Uses a content-addressable store to reduce duplicated dependencies.

14\. How do you create a Next.js project?

```
npx create-next-app@latest my-app
```

Using pnpm:

```
pnpm create next-app my-app
```

15\. What is hydration in Next.js?

Hydration is the process through which React attaches event handlers and client-side functionality to HTML generated on the server.

16\. What is the Virtual DOM?

The Virtual DOM is a lightweight representation of the actual DOM. React uses it to calculate UI updates efficiently.

17\. What is JSX?

JSX is a JavaScript syntax extension that allows developers to write HTML-like structures inside JavaScript.

```
const element = <h1>Hello World</h1>;
```

18\. What is TypeScript in Next.js?

TypeScript adds static typing to JavaScript, helping detect errors during development.

```
interface User {
  id: number;
  name: string;
}

function UserProfile({ user }: { user: User }) {
  return <h1>{user.name}</h1>;
}
```

19\. What is the difference between JavaScript and TypeScript?

JavaScript is dynamically typed, whereas TypeScript supports static type checking and additional type features.

20\. Can Next.js be used for full-stack development?

Yes. Next.js supports frontend UI, Route Handlers, Server Actions and server-side logic. It can also integrate with external backends such as Django REST Framework.

# Section 2: Routing and Navigation (21–40)

21\. What is file-based routing?

Next.js automatically creates routes based on the folder structure inside the `app` directory.

```
app/
  page.js
  about/
    page.js
  contact/
    page.js
```

Routes:

```
/
/about
/contact
```

22\. How do you create a dynamic route?

Use square brackets in the folder name.

```
app/
  products/
    [id]/
      page.js
```

Example:

```
export default async function ProductPage({ params }) {
  const { id } = await params;

  return <h1>Product ID: {id}</h1>;
}
```

23\. What is a nested route?

A route inside another route.

```
app/
  dashboard/
    page.js
    settings/
      page.js
```

Routes:

```
/dashboard
/dashboard/settings
```

24\. What is a catch-all route?

A catch-all route captures multiple URL segments.

```
app/blog/[...slug]/page.js
```

Example URL:

```
/blog/technology/react
```

The slug becomes an array:

```
["technology", "react"]
```

25\. What is an optional catch-all route?

It captures zero or more URL segments.

```
app/docs/[[...slug]]/page.js
```

Unlike `[...slug]`, it also matches `/docs`.

26\. What is the difference between dynamic and static routes?

Static routes have predefined paths, such as `/about`.

Dynamic routes use parameters, such as `/products/10`.

27\. What is `Link` in Next.js?

`Link` is used for client-side navigation between routes.

```
import Link from "next/link";

<Link href="/about">About</Link>
```

28\. What is `useRouter()`?

It is a navigation hook from `next/navigation` used in Client Components.

```
"use client";

import { useRouter } from "next/navigation";

export default function Example() {
  const router = useRouter();

  return (
    <button onClick={() => router.push("/dashboard")}>
      Dashboard
    </button>
  );
}
```

29\. What is the difference between `router.push()` and `router.replace()`?

- `push()`: Adds a new entry to browser history.
- `replace()`: Replaces the current history entry.

30\. What is `usePathname()`?

It returns the current URL pathname.

```
"use client";

import { usePathname } from "next/navigation";

const pathname = usePathname();
```

Example output:

```
/dashboard/profile
```

31\. What is `useSearchParams()`?

It reads query parameters from the current URL.

```
"use client";

import { useSearchParams } from "next/navigation";

const searchParams = useSearchParams();
const search = searchParams.get("search");
```

URL:

```
/products?search=laptop
```

32\. What is `useParams()`?

It reads dynamic route parameters inside Client Components.

```
const params = useParams();
console.log(params.id);
```

33\. What is a route group?

Route groups organize routes without affecting the URL.

```
app/
  (auth)/
    login/
      page.js
  (dashboard)/
    dashboard/
      page.js
```

34\. What is a private folder in Next.js?

A folder beginning with `_` is treated as a private implementation folder and excluded from routing.

```
app/
  _components/
    Navbar.jsx
```

35\. What is `loading.js`?

It defines a loading UI for a route segment while its content is loading.

```
export default function Loading() {
  return <p>Loading...</p>;
}
```

36\. What is `error.js`?

It defines an error boundary UI for a route segment.

```
"use client";

export default function Error({ error, reset }) {
  return (
    <div>
      <h2>Something went wrong!</h2>
      <button onClick={() => reset()}>Try again</button>
    </div>
  );
}
```

37\. What is `not-found.js`?

It defines a custom 404 UI for a route segment.

```
export default function NotFound() {
  return <h1>404 - Page Not Found</h1>;
}
```

38\. What is `redirect()`?

It redirects users to another route.

```
import { redirect } from "next/navigation";

export default function Page() {
  redirect("/login");
}
```

39\. What is `generateStaticParams()`?

It generates dynamic route parameters at build time for static generation.

```
export async function generateStaticParams() {
  return [
    { id: "1" },
    { id: "2" },
  ];
}
```

40\. What is parallel routing?

Parallel routing allows multiple pages or route segments to render simultaneously within the same layout using named slots.

Example:

```
app/dashboard/
  layout.js
  @analytics/
  @team/
```

# Section 3: Components and Rendering (41–60)

41\. What is a Server Component?

A Server Component is a React component rendered on the server. In the App Router, components are Server Components by default.

42\. What is a Client Component?

A Client Component supports browser-side interactivity, such as event handlers, React state and browser APIs.

```
"use client";

import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      {count}
    </button>
  );
}
```

43\. What is the difference between Server and Client Components?

| Server Component            | Client Component                |
| --------------------------- | ------------------------------- |
| Runs on server              | Runs in browser after hydration |
| No client-side state hooks  | Supports state hooks            |
| Can access server resources | Can use browser APIs            |
| No event handlers           | Supports event handlers         |
| Default component type      | Requires `"use client"`         |

44\. How do you create a Client Component?

Add `"use client"` at the top of the file.

```
"use client";

export default function Button() {
  return <button onClick={() => alert("Hello")}>Click</button>;
}
```

45\. Can Server Components import Client Components?

Yes. Server Components can render Client Components as children.

46\. Can Client Components import Server Components directly?

A Client Component cannot directly import a Server Component as an ordinary component and preserve its server-only behavior. Instead, a Server Component can render another Server Component and pass it as a `children` or other prop to a Client Component.

47\. What is SSR?

Server-Side Rendering means generating HTML on the server when a request arrives.

48\. What is SSG?

Static Site Generation generates pages ahead of time, typically during the build process.

49\. What is ISR?

Incremental Static Regeneration allows static pages to be regenerated after deployment, based on configured revalidation rules.

50\. What is CSR?

Client-Side Rendering means the browser executes JavaScript to render or update the UI.

51\. What is the difference between SSR and SSG?

SSR generates HTML on the server per request, whereas SSG generates HTML ahead of time.

52\. What is the difference between SSR and CSR?

SSR generates HTML on the server. CSR relies on browser-side JavaScript to render the UI.

53\. What is Streaming in Next.js?

Streaming sends rendered parts of a page progressively instead of waiting for the entire page to finish.

54\. What is Suspense?

Suspense allows React to display fallback content while a component is waiting for something, such as asynchronous data.

```
import { Suspense } from "react";

<Suspense fallback={<p>Loading...</p>}>
  <UserList />
</Suspense>
```

55\. What is a loading skeleton?

A loading skeleton is a placeholder UI displayed while content is loading.

56\. What is `template.js`?

It defines a template for a route segment, similar to a layout, but a new instance is created when navigation occurs.

57\. What is `default.js`?

It provides fallback UI for an unmatched parallel route slot during certain navigation scenarios.

58\. What is `generateMetadata()`?

It dynamically generates page metadata based on route parameters or fetched data.

```
export async function generateMetadata({ params }) {
  const { id } = await params;

  return {
    title: `Product ${id}`,
    description: "Product details",
  };
}
```

59\. What is the Metadata API?

It is Next.js's built-in system for defining SEO-related information, such as title, description, Open Graph and social sharing metadata.

60\. What is a React Fragment?

A Fragment groups multiple elements without adding an extra DOM element.

```
<>
  <h1>Hello</h1>
  <p>Welcome</p>
</>
```

# Section 4: Data Fetching and API Integration (61–80)

61\. How do you fetch data in Next.js?

You can use the built-in `fetch()` function inside Server Components.

```
async function getUsers() {
  const res = await fetch("https://jsonplaceholder.typicode.com/users");

  if (!res.ok) {
    throw new Error("Failed to fetch users");
  }

  return res.json();
}

export default async function UsersPage() {
  const users = await getUsers();

  return (
    <div>
      {users.map(user => (
        <p key={user.id}>{user.name}</p>
      ))}
    </div>
  );
}
```

62\. What is the difference between Server-side and Client-side data fetching?

- Server-side: Data is fetched on the server before rendering.
- Client-side: Data is fetched in the browser using `useEffect`, React Query, SWR or another library.

63\. Can we use `useEffect()` in a Server Component?

No. `useEffect()` is a React client-side hook. You must use a Client Component.

64\. Can we use `async/await` in Server Components?

Yes. Server Components can be asynchronous functions.

```
export default async function Page() {
  const data = await fetchData();

  return <h1>{data.title}</h1>;
}
```

65\. What is the difference between `fetch()` and Axios?

| Fetch                                             | Axios                                     |
| ------------------------------------------------- | ----------------------------------------- |
| Built into JavaScript                             | External library                          |
| No installation needed                            | Requires installation                     |
| Does not automatically reject HTTP error statuses | Rejects non-2xx responses by default      |
| Supports Next.js extended caching options         | Uses Axios configuration and interceptors |

66\. How do you send GET requests?

```
const response = await fetch("/api/users");
const data = await response.json();
```

67\. How do you send POST requests?

```
const response = await fetch("/api/users", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    name: "Atiar",
    email: "atiar@example.com",
  }),
});
```

68\. How do you send PUT requests?

```
await fetch("/api/users/1", {
  method: "PUT",
  headers: {
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    name: "Updated User",
  }),
});
```

69\. How do you send DELETE requests?

```
await fetch("/api/users/1", {
  method: "DELETE",
});
```

70\. How do you integrate Django REST Framework with Next.js?

Next.js communicates with Django REST Framework through HTTP requests.

Architecture:

```
Next.js Frontend
       |
       | HTTP Request
       |
Django REST Framework
       |
       |
PostgreSQL Database
```

Example:

```
const response = await fetch(
  "http://127.0.0.1:8000/api/products/"
);

const products = await response.json();
```

71\. What is caching in Next.js?

Caching stores previously generated or fetched data to improve performance and reduce unnecessary operations.

Next.js supports different caching mechanisms for data, rendered output and browser navigation.

72\. What is `cache: "no-store"`?

It requests fresh data instead of using the persistent Data Cache.

```
const response = await fetch(
  "https://example.com/api/users",
  {
    cache: "no-store",
  }
);
```

73\. What is `cache: "force-cache"`?

It requests that Next.js use the Data Cache when possible.

```
const response = await fetch(url, {
  cache: "force-cache",
});
```

74\. What is `next: { revalidate: 60 }`?

It configures time-based revalidation for cached fetch data.

```
const response = await fetch(url, {
  next: {
    revalidate: 60,
  },
});
```

This means the cached data becomes eligible for revalidation after 60 seconds.

75\. What is `revalidatePath()`?

It invalidates cached data associated with a particular route path.

```
import { revalidatePath } from "next/cache";

revalidatePath("/products");
```

76\. What is `revalidateTag()`?

It invalidates cached data associated with a cache tag.

```
import { revalidateTag } from "next/cache";

revalidateTag("products", "max");
```

77\. What is the difference between `revalidatePath()` and `revalidateTag()`?

- `revalidatePath()` targets a particular route.
- `revalidateTag()` targets cached data associated with a particular tag.

78\. How do you handle API errors in Next.js?

Use `try/catch` and check the HTTP response status.

```
try {
  const response = await fetch(url);

  if (!response.ok) {
    throw new Error("API request failed");
  }

  const data = await response.json();
} catch (error) {
  console.error(error.message);
}
```

79\. How do you implement pagination with an API?

Pass page and limit parameters through the URL.

```
const response = await fetch(
  `/api/products?page=1&limit=10`
);
```

80\. How do you implement search functionality using an API?

Pass the search term as a query parameter.

```
const response = await fetch(
  `/api/products?search=${encodeURIComponent(search)}`
);
```

# Section 5: Server Actions and Forms (81–100)

81\. What are Server Actions?

Server Actions are asynchronous server-side functions that can be invoked from Client or Server Components to perform operations such as database updates and form submissions.

82\. How do you define a Server Action?

Use the `"use server"` directive.

```
"use server";

export async function createUser(formData) {
  const name = formData.get("name");

  console.log(name);
}
```

83\. What is the difference between Server Actions and API Routes?

| Server Actions                         | Route Handlers                    |
| -------------------------------------- | --------------------------------- |
| Server-side functions                  | HTTP endpoints                    |
| Can be invoked by forms and components | Invoked through HTTP              |
| Useful for mutations                   | Useful for REST APIs and webhooks |
| Not general-purpose public endpoints   | Can expose public HTTP endpoints  |

84\. What are Route Handlers?

Route Handlers allow you to create HTTP endpoints inside the `app` directory using `route.js`.

```
app/api/users/route.js
```

85\. How do you create a GET API in Next.js?

```
export async function GET() {
  return Response.json({
    message: "Users fetched successfully",
  });
}
```

86\. How do you create a POST API?

```
export async function POST(request) {
  const body = await request.json();

  return Response.json({
    message: "User created",
    data: body,
  });
}
```

87\. How do you create a PUT API?

```
export async function PUT(request) {
  const body = await request.json();

  return Response.json({
    message: "User updated",
    data: body,
  });
}
```

88\. How do you create a DELETE API?

```
export async function DELETE() {
  return Response.json({
    message: "User deleted",
  });
}
```

89\. What is `NextResponse`?

`NextResponse` is an extension of the Web Response API provided by Next.js.

It supports redirects, rewrites, cookies and other response functionality.

```
import { NextResponse } from "next/server";

export async function GET() {
  return NextResponse.json({
    message: "Success",
  });
}
```

90\. What is `request.json()`?

It reads and parses a JSON request body.

```
const body = await request.json();
```

91\. How do you handle form submission in Next.js?

You can use React state and event handlers, or use Server Actions.

```
"use client";

export default function Form() {
  async function handleSubmit(e) {
    e.preventDefault();

    const formData = new FormData(e.target);

    console.log(formData.get("name"));
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="name" placeholder="Name" />
      <button type="submit">Submit</button>
    </form>
  );
}
```

92\. What is FormData?

FormData is a JavaScript API used to collect form field values.

```
const formData = new FormData(event.target);

const name = formData.get("name");
const email = formData.get("email");
```

93\. How do you validate forms in Next.js?

You can use:

- HTML validation.
- Custom JavaScript validation.
- Zod.
- React Hook Form.
- Server-side validation.

94\. What is Zod?

Zod is a TypeScript-first schema validation library.

```
import { z } from "zod";

const userSchema = z.object({
  name: z.string().min(3),
  email: z.string().email(),
});
```

95\. What is React Hook Form?

React Hook Form is a library for managing form state, validation and submission efficiently.

96\. What is `useActionState()`?

It is a React hook used to manage the result and pending state of an action.

```
"use client";

import { useActionState } from "react";

const [state, formAction, pending] = useActionState(
  createUser,
  { message: "" }
);
```

97\. What is `useFormStatus()`?

It provides the submission status of a parent form, such as whether the form is pending.

```
"use client";

import { useFormStatus } from "react-dom";

function SubmitButton() {
  const { pending } = useFormStatus();

  return (
    <button disabled={pending}>
      {pending ? "Saving..." : "Save"}
    </button>
  );
}
```

98\. What is `useOptimistic()`?

It allows you to display an optimistic UI update before the server operation finishes.

For example, immediately displaying a new comment while it is being saved.

99\. What is optimistic updating?

Optimistic updating means updating the UI immediately while waiting for the server response, then handling success or failure.

100\. How do you refresh data after a Server Action?

You can use `revalidatePath()` or `revalidateTag()` to invalidate cached data. You can also use `router.refresh()` from a Client Component to request a refreshed server-rendered payload.

# Section 6: State Management and React Hooks (101–120)

101\. What is state management?

State management is the process of managing application data that changes over time.

Examples include:

- User authentication.
- Shopping cart.
- Search filters.
- User profile.
- Notifications.

102\. What is `useState()`?

`useState()` is a React hook used to manage local component state.

```
const [count, setCount] = useState(0);
```

103\. What is `useEffect()`?

`useEffect()` is used to synchronize a Client Component with external systems, such as fetching data, event subscriptions and browser APIs.

```
"use client";

import { useEffect } from "react";

useEffect(() => {
  console.log("Component mounted");
}, []);
```

104\. What is `useContext()`?

`useContext()` allows components to access shared context values without passing props through every component.

105\. What is Context API?

Context API is a built-in React feature for sharing data across multiple components.

Example:

```
"use client";

import { createContext, useContext } from "react";

const AuthContext = createContext(null);

export function useAuth() {
  return useContext(AuthContext);
}
```

106\. What is Redux Toolkit?

Redux Toolkit is the recommended approach for managing complex global state with Redux.

107\. What is Zustand?

Zustand is a lightweight state management library for React applications.

108\. What is the difference between Context API and Redux?

| Context API              | Redux Toolkit        |
| ------------------------ | -------------------- |
| Built into React         | External library     |
| Simple shared state      | Complex global state |
| Minimal setup            | Structured store     |
| Limited built-in tooling | Powerful DevTools    |

109\. What is prop drilling?

Prop drilling means passing props through multiple component levels to reach a deeply nested component.

110\. How can you avoid prop drilling?

You can use Context API, Redux Toolkit, Zustand or component composition.

111\. What is a custom hook?

A custom hook is a JavaScript function whose name starts with `use` and that uses React hooks to reuse stateful logic.

Example:

```
import { useState } from "react";

function useCounter() {
  const [count, setCount] = useState(0);

  const increment = () => {
    setCount(prev => prev + 1);
  };

  return { count, increment };
}
```

112\. What is a custom data-fetching hook?

It is a reusable hook that manages API requests, loading states, errors and response data.

Example:

```
"use client";

import { useEffect, useState } from "react";

export function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const controller = new AbortController();

    async function fetchData() {
      try {
        const response = await fetch(url, {
          signal: controller.signal,
        });

        if (!response.ok) {
          throw new Error("Request failed");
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

    return () => controller.abort();
  }, [url]);

  return { data, loading, error };
}
```

113\. What is `useMemo()`?

It memoizes a calculated value between renders when its dependencies have not changed.

114\. What is `useCallback()`?

It memoizes a function definition between renders when its dependencies have not changed.

115\. What is `useRef()`?

It stores a mutable value that persists between renders without triggering a re-render when changed.

116\. What is `useReducer()`?

It manages complex component state using a reducer function and dispatched actions.

117\. What is the difference between `useMemo()` and `useCallback()`?

- `useMemo()` memoizes a calculated value.
- `useCallback()` memoizes a function.

118\. What is SWR?

SWR is a React data-fetching library that provides caching, automatic revalidation and request deduplication.

119\. What is TanStack Query?

TanStack Query is a library for managing asynchronous server state, including caching, mutations, background refetching and pagination.

120\. What is the difference between client state and server state?

- Client state: Data managed locally in the frontend, such as a modal's open/closed status.
- Server state: Data owned by a backend, such as products, orders and user information.

# Section 7: Authentication and Security (121–140)

121\. What is authentication?

Authentication verifies the identity of a user.

Example: Login using email and password.

122\. What is authorization?

Authorization determines what an authenticated user is allowed to access.

Example: An admin can manage users, while a customer can access their own orders.

123\. What is JWT?

JWT (JSON Web Token) is a compact token format commonly used to transmit authentication claims between systems.

124\. What are the three parts of JWT?

JWT contains three parts:

1. Header.
2. Payload.
3. Signature.

125\. What is the difference between access token and refresh token?

- Access token: Used to access protected resources.
- Refresh token: Used to obtain a new access token.

126\. Where should JWT tokens be stored?

For many browser-based applications, secure, HttpOnly cookies are a suitable option.

Important cookie settings include:

- `HttpOnly`
- `Secure`
- `SameSite`

The correct configuration depends on your deployment and authentication architecture.

127\. What is an HttpOnly cookie?

An HttpOnly cookie cannot be accessed through JavaScript using `document.cookie`. It helps protect cookies from being stolen through certain XSS attacks.

128\. What is middleware in Next.js?

Middleware is used to execute logic before a request is completed, such as redirects, URL rewrites and request checks.

In newer Next.js documentation, the convention is called Proxy (`proxy.js`); older projects commonly use `middleware.js`.

129\. How do you protect a dashboard route?

You can check authentication and authorization on the server before rendering protected content.

```
import { cookies } from "next/headers";
import { redirect } from "next/navigation";

export default async function Dashboard() {
  const cookieStore = await cookies();
  const token = cookieStore.get("access_token");

  if (!token) {
    redirect("/login");
  }

  return <h1>Dashboard</h1>;
}
```

This is only an illustration; the token must also be validated by a trusted server.

130\. What is RBAC?

RBAC stands for Role-Based Access Control.

It grants permissions based on user roles.

Example:

```
Admin
  ├── Manage Users
  ├── Manage Products
  └── View Reports

Customer
  ├── View Products
  └── Manage Own Orders
```

131\. What is XSS?

Cross-Site Scripting is a security vulnerability in which malicious scripts are injected into a website and executed in another user's browser.

132\. How can you prevent XSS?

- Avoid unsafe HTML rendering.
- Sanitize untrusted HTML.
- Use appropriate Content Security Policy.
- Avoid inserting untrusted data into executable contexts.

133\. What is CSRF?

Cross-Site Request Forgery tricks an authenticated browser into making an unwanted request to a website.

134\. How can you prevent CSRF?

Use appropriate CSRF tokens, SameSite cookie settings, Origin/Referer validation and secure server-side request handling.

135\. What is CORS?

Cross-Origin Resource Sharing is a browser security mechanism that controls which origins can access resources from another origin.

136\. How do you integrate JWT authentication with Django REST Framework?

A common architecture is:

```
Next.js Login Form
       |
       v
Django Login API
       |
       v
Access + Refresh Tokens
       |
       v
Secure Cookie Handling
       |
       v
Protected API Requests
```

The backend validates the JWT and enforces permissions.

137\. What is an environment variable?

An environment variable stores configuration values outside the source code.

Example:

```
API_URL=http://127.0.0.1:8000
JWT_SECRET=your-secret
```

138\. What is the difference between `NEXT_PUBLIC_` and private environment variables?

- `NEXT_PUBLIC_`: Exposed to browser-side code when bundled.
- Private variables: Available only in server-side environments.

Never expose passwords, private API keys or JWT signing secrets using `NEXT_PUBLIC_`.

139\. What is server-side authentication?

It means verifying the user's identity on the server before providing access to protected resources.

140\. Why should we not rely only on frontend route protection?

Because frontend code can be modified or bypassed. Every protected backend endpoint must independently validate authentication and authorization.

# Section 8: Performance and Optimization (141–160)

141\. What is code splitting?

Code splitting divides application JavaScript into smaller bundles that can be loaded when needed.

142\. What is lazy loading?

Lazy loading delays loading a component or resource until it is needed.

143\. What is `next/dynamic`?

It allows components to be loaded dynamically.

```
"use client";

import dynamic from "next/dynamic";

const Chart = dynamic(
  () => import("./Chart"),
  {
    loading: () => <p>Loading chart...</p>,
  }
);
```

144\. What is the Next.js Image component?

`next/image` provides image optimization features, such as responsive sizing, lazy loading and format optimization.

```
import Image from "next/image";

<Image
  src="/product.jpg"
  alt="Product"
  width={500}
  height={400}
/>
```

145\. What is the difference between `<img>` and `<Image>`?

`<img>` is the standard HTML image element.

`next/image` provides Next.js image optimization and additional performance features.

146\. What is `priority` in Next.js Image?

It is an older Image component option for prioritizing important images. Newer versions provide `preload` for image preloading. Use it selectively for important above-the-fold images.

147\. What is font optimization?

Next.js provides `next/font` to optimize font loading and reduce layout shifts.

```
import { Inter } from "next/font/google";

const inter = Inter({
  subsets: ["latin"],
});
```

148\. What is bundle size optimization?

It means reducing the amount of JavaScript sent to the browser.

Methods include:

- Dynamic imports.
- Removing unused dependencies.
- Tree shaking.
- Code splitting.
- Avoiding unnecessary Client Components.

149\. What is tree shaking?

Tree shaking removes unused code from production bundles.

150\. What is prefetching?

Prefetching loads resources or route data before the user explicitly navigates to them, improving perceived navigation speed.

151\. What is the purpose of `next/link` prefetching?

Next.js can prefetch eligible routes when links enter the viewport, helping make navigation faster.

152\. What is memoization?

Memoization is a technique that stores the result of a calculation to avoid repeating unnecessary work.

153\. What is React.memo()?

`React.memo()` can prevent a component from re-rendering when its props have not changed, subject to its comparison behavior.

154\. What is Core Web Vitals?

Core Web Vitals are Google's user experience performance metrics.

The main metrics are:

- LCP: Largest Contentful Paint.
- INP: Interaction to Next Paint.
- CLS: Cumulative Layout Shift.

155\. What is LCP?

Largest Contentful Paint measures how quickly the largest visible content element appears.

156\. What is CLS?

Cumulative Layout Shift measures unexpected visual layout movement during page loading.

157\. What is INP?

Interaction to Next Paint measures the responsiveness of a page to user interactions.

158\. How do you improve Next.js performance?

- Use Server Components appropriately.
- Optimize images.
- Reduce JavaScript bundles.
- Use caching appropriately.
- Implement pagination.
- Avoid unnecessary re-renders.
- Use lazy loading.
- Optimize database queries.

159\. What is CDN?

A Content Delivery Network distributes content across geographically distributed servers to reduce latency.

160\. What is the difference between build time and runtime?

- Build time: When Next.js compiles and prepares the application.
- Runtime: When the deployed application handles actual requests.

# Section 9: Advanced Next.js Concepts (161–180)

161\. What is Middleware/Proxy in Next.js?

It is a request interception mechanism that allows you to execute logic before a request completes.

Common use cases:

- Authentication checks.
- Redirects.
- Rewrites.
- Request handling.

162\. What is the difference between Middleware and Server Actions?

Middleware/Proxy executes during request processing, whereas Server Actions execute server-side application operations such as creating or updating data.

163\. What is Edge Runtime?

Edge Runtime is a lightweight JavaScript runtime designed to execute code close to users geographically.

164\. What is Node.js Runtime?

Node.js Runtime provides the Node.js environment and supports a wider range of Node.js APIs and packages.

```
export const runtime = "nodejs";
```

165\. What is the difference between Edge and Node.js Runtime?

| Edge Runtime                  | Node.js Runtime                         |
| ----------------------------- | --------------------------------------- |
| Lightweight                   | Full Node.js environment                |
| Limited Node.js APIs          | Supports Node.js APIs                   |
| Suitable for edge workloads   | Suitable for general backend operations |
| Limited package compatibility | Broader package compatibility           |

166\. What are Route Groups?

Route Groups organize application routes without affecting their URL paths.

Example:

```
app/
  (admin)/
    dashboard/
      page.js
  (user)/
    profile/
      page.js
```

167\. What are Intercepting Routes?

Intercepting Routes allow a route to display another route's content within the current layout during certain client-side navigation scenarios.

Example: Opening a photo in a modal while keeping the gallery visible.

168\. What is Parallel Routing?

Parallel Routing allows multiple route segments to render simultaneously using named slots.

169\. What is `instrumentation.js`?

It is a special file used to register monitoring and observability tools when a Next.js server starts.

170\. What is `generateMetadata()` used for in dynamic routes?

It generates SEO metadata dynamically based on route parameters or fetched data.

Example:

```
export async function generateMetadata({ params }) {
  const { id } = await params;

  return {
    title: `Product ${id} | My Store`,
    description: `Details for product ${id}`,
  };
}
```

171\. What is Open Graph metadata?

Open Graph metadata controls how a webpage appears when shared on social platforms.

```
export const metadata = {
  title: "My Website",
  openGraph: {
    title: "My Website",
    description: "My website description",
    images: ["/og-image.png"],
  },
};
```

172\. What is a sitemap in Next.js?

A sitemap helps search engines discover website URLs.

Next.js supports a special `sitemap.js` file.

```
export default function sitemap() {
  return [
    {
      url: "https://example.com",
      lastModified: new Date(),
    },
  ];
}
```

173\. What is `robots.txt`?

It provides instructions to search engine crawlers about which parts of a website they may crawl.

Next.js supports `app/robots.js`.

174\. What is the difference between redirect and rewrite?

- Redirect: Sends the browser to a different URL.
- Rewrite: Internally serves another destination without changing the browser's visible URL.

175\. What is a WebSocket?

WebSocket is a communication protocol that provides a persistent, bidirectional connection between a client and a server.

Common applications:

- Real-time chat.
- Notifications.
- Live order tracking.
- Dashboard updates.

176\. Can Next.js integrate with Django Channels WebSockets?

Yes. A Next.js frontend can connect to a Django Channels WebSocket endpoint.

```
"use client";

import { useEffect } from "react";

export default function Notifications() {
  useEffect(() => {
    const socket = new WebSocket(
      "ws://127.0.0.1:8000/ws/notifications/"
    );

    socket.onmessage = (event) => {
      console.log(JSON.parse(event.data));
    };

    return () => socket.close();
  }, []);

  return <h2>Notifications</h2>;
}
```

177\. What is the difference between REST API and WebSocket?

| REST API                       | WebSocket                      |
| ------------------------------ | ------------------------------ |
| Request-response communication | Bidirectional communication    |
| Usually separate HTTP requests | Persistent connection          |
| Suitable for CRUD operations   | Suitable for real-time updates |
| Stateless request model        | Connection-based communication |

178\. What is PWA?

Progressive Web App is a web application that can provide app-like capabilities, such as installation, offline support and push notifications.

179\. What is internationalization (i18n) in Next.js?

Internationalization allows applications to support multiple languages and regional formats.

Example:

```
app/
  [lang]/
    page.js
```

Routes:

```
/en
/bn
```

180\. How do you deploy a Next.js application?

Common deployment options include:

- Vercel.
- Docker.
- AWS.
- VPS with Nginx.
- Other Node.js hosting platforms.

Typical commands:

```
pnpm build
pnpm start
```

# Section 10: Practical and Scenario-Based Interview Questions (181–200)

These questions are particularly important because interviewers often want to know how you solve actual development problems.

181\. How would you structure a large Next.js application?

I would use a feature-based structure with separate folders for components, services, hooks, contexts, utilities and types.

Example:

```
src/
├── app/
│   ├── (auth)/
│   ├── dashboard/
│   ├── products/
│   └── layout.js
│
├── components/
│   ├── common/
│   └── ui/
│
├── features/
│   ├── auth/
│   ├── products/
│   └── orders/
│
├── hooks/
├── context/
├── services/
├── lib/
└── utils/
```

182\. How would you implement login and registration?

I would create login and registration forms, validate inputs, communicate with the authentication API, handle tokens securely and redirect users after successful authentication.

183\. How would you implement protected routes?

I would validate authentication on the server, use request-level redirects where appropriate and enforce authorization on the backend.

184\. How would you implement role-based dashboards?

I would use role-based authorization and separate dashboard layouts or route groups.

Example:

```
dashboard/
  admin/
  customer/
  manager/
```

Each role must be verified by the backend, not just by frontend navigation.

185\. How would you implement CRUD operations?

I would create separate API service functions for GET, POST, PUT/PATCH and DELETE.

Example:

```
const API_URL = process.env.NEXT_PUBLIC_API_URL;

export async function getProducts() {
  const response = await fetch(
    `${API_URL}/api/products/`
  );

  if (!response.ok) {
    throw new Error("Failed to fetch products");
  }

  return response.json();
}

export async function createProduct(data) {
  const response = await fetch(
    `${API_URL}/api/products/`,
    {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify(data),
    }
  );

  if (!response.ok) {
    throw new Error("Failed to create product");
  }

  return response.json();
}
```

186\. How would you integrate a JWT-protected Django API?

I would configure secure authentication cookies, send authenticated requests from the Next.js server where appropriate, refresh expired access tokens and handle logout.

187\. How would you implement search, filtering and pagination?

I would use URL query parameters and synchronize them with the frontend state.

Example:

```
/products?page=2&limit=10&search=laptop&category=electronics
```

188\. How would you handle API loading and error states?

I would implement three states:

```
Loading → Display Skeleton

Success → Display Data

Error → Display Error Message
```

For Server Components, I would use `loading.js`, `error.js` and appropriate error handling.

189\. How would you implement a shopping cart?

I would use Context API, Redux Toolkit or Zustand to manage cart state.

The cart would contain:

- Product ID.
- Product name.
- Quantity.
- Price.
- Total amount.

The backend should validate prices and calculate final totals.

190\. How would you implement image uploads?

I would use a file input and `FormData` to send the image to a backend endpoint.

```
const formData = new FormData();

formData.append("image", file);

const response = await fetch(
  "http://127.0.0.1:8000/api/upload/",
  {
    method: "POST",
    body: formData,
  }
);
```

Do not manually set the multipart `Content-Type`; the browser needs to set its boundary.

191\. How would you implement real-time notifications?

I would use WebSockets to establish a persistent connection with the backend.

For a Django Channels backend, I would connect to its WebSocket endpoint and listen for incoming notification events.

192\. How would you implement infinite scrolling?

I would fetch paginated data when the user approaches the bottom of the page, using Intersection Observer or a suitable data-fetching library.

193\. How would you prevent unnecessary API calls?

I would use:

- Debouncing for search.
- Caching.
- Request deduplication.
- Pagination.
- Proper dependency management.
- AbortController for cancellable requests.

194\. How would you handle an expired JWT access token?

I would attempt to refresh the access token through a secure refresh endpoint. If refresh fails, I would clear the authentication session and redirect the user to login.

195\. How would you handle environment variables in production?

I would configure environment variables through the deployment platform or server environment rather than committing secrets to Git.

196\. How would you debug a Next.js application?

I would use:

- Browser Developer Tools.
- VS Code debugger.
- Browser console.
- Network tab.
- Next.js development logs.
- Backend logs.
- React Developer Tools.

197\. How would you test a Next.js application?

I would use:

- Jest or Vitest for unit tests.
- React Testing Library for component tests.
- Playwright for end-to-end testing.

198\. What is the difference between development and production mode?

| Development                | Production                    |
| -------------------------- | ----------------------------- |
| `pnpm dev`                 | `pnpm build` and `pnpm start` |
| Fast development feedback  | Optimized application         |
| Development error overlays | Production error handling     |
| Debugging enabled          | Production optimizations      |

199\. What challenges have you faced while working with Next.js?

A good interview answer:

"I have worked with Next.js App Router and Django REST Framework integration. Some challenging areas include understanding Server and Client Components, managing authentication with JWT cookies, handling API requests, implementing reusable custom hooks and managing nested layouts. I solve these problems by separating application logic into reusable components, services and hooks."

200\. Why should we hire you as a Next.js Developer?

A good sample answer:

"I have practical knowledge of React, Next.js, JavaScript and API integration. I can build reusable components, implement CRUD operations, manage application state, integrate REST APIs and work with authentication systems. I also have backend development experience with Django REST Framework, which helps me understand full-stack application architecture."

# How to Prepare for a Next.js Interview

I recommend studying these questions in this order:

| Priority | Topics                               | Importance |
| -------- | ------------------------------------ | ---------- |
| 1        | Fundamentals, Routing                | Very high  |
| 2        | Server vs Client Components          | Very high  |
| 3        | Data Fetching, CRUD, API Integration | Very high  |
| 4        | Hooks, Context API, Custom Hooks     | Very high  |
| 5        | JWT Authentication, Security         | Very high  |
| 6        | Performance Optimization             | High       |
| 7        | Server Actions, Route Handlers       | High       |
| 8        | WebSockets, Deployment, Testing      | High       |

## Practical projects to prepare alongside these questions

For interviews, theoretical knowledge alone is not enough. Practice these five projects:

1. Authentication System: Login, registration, JWT, refresh token, logout and protected routes.
2. E-commerce Application: Product CRUD, cart, orders, search and pagination.
3. Admin Dashboard: Role-based access, charts and reports.
4. Real-time Chat Application: Next.js + Django Channels + WebSockets.
5. Job Portal: Job CRUD, applications, employer dashboard and user dashboard.

## My recommended interview practice

Next.js preparation checklist

Your progress

## 0/6

Learn 200 theoretical questions

Practice 50 coding questions

Build authentication with JWT

Build CRUD with Django REST Framework

Practice Server and Client Components

Complete one full-stack Next.js project

One important recommendation: Pay particular attention to questions 41–80, 101–140 and 181–200. These cover the concepts you will frequently need when developing real Next.js + Django REST Framework applications.

You can also set up daily Next.js interview practice:

📚Daily Next.js interview practiceTap to set up

