তুমি React + TypeScript শেখার জন্য ৫টি lesson দেখতে চাচ্ছ। তাহলে আমরা ৫টি বড় lesson-এ ভাগ করে গুরুত্বপূর্ণ বিষয়গুলো শিখব, যাতে তোমার আগের TypeScript জ্ঞান ব্যবহার করে বাস্তব React project তৈরি করতে পারো।

## React + TypeScript — ৫টি Lesson Roadmap

[React Course for Beginners | Build Real Apps with React & TypeScript](https://images.openai.com/static-rsc-4/IdhY2tQOSYpXzIZwMMhqhfy55eL4zSSs_RyVPRU4l4JRlJmz0XGX0GaENbUe268sQHH_vTLAikJGjc67t6edzaQjvcR2aOyy24uzrEuj_1YVl6DkTeWYCv7scA4EU0MKb2kspDvrB0CNA8766gC_ZunHev6Iw8YnRkdAU7PN1S0?purpose=inline)

### Lesson 1 — Components, Props & State

এখন শুরু করব

React + TypeScript setup, function components, `ReactNode`, props interface, optional props, children, `useState`, union types ও state update।

[From Korea to Australia (Part 2): Building a Todo UI with React and TypeScript | by JEONGWOOSEOK | Medium](https://images.openai.com/static-rsc-4/fJedgx9kpjw_w7V3NogEyowJpNKyFgGPuNbfY11xKM5rJ--WxCNRWfhXhE6ICqvsf1lpHzCaJTAUAVS_NJO-Z3VV1Y4AS7sBjlnk26pakafzY-EAZzRtntREfIDMYFvDPtfJwc0WPwouJHsl22ZJ5XTEansa_ONcBXECRmOwtt4?purpose=inline)

### Lesson 2 — Events, Forms & Validation

`ChangeEvent`, `FormEvent`, input typing, form submission, validation, controlled components এবং reusable form components।

[React useContext and Typescript. Managing global state in React can be a… | by Nick | Medium](https://images.openai.com/static-rsc-4/hqb-qFdSNq6NbaXjTnNMbqgtm7DJQkp4rL8pv837uo4hwotE_sSRwx-3D4RNpGgE28-_LnoqaHfCUq9TbfMvs09da3pqqEY-r4EqY5sbzRpW-dg30lvPeJUs4AtZE_6I4_C_jgFqBu5zfcLpCStbHAYTodKwqgxgehdmOk9fxK4?purpose=inline)

### Lesson 3 — Hooks & State Management

`useEffect`, `useRef`, `useContext`, `useReducer`, custom hooks, async state এবং loading/error handling।

[Use generics in React to make dynamic and flexible components | Total TypeScript](https://images.openai.com/static-rsc-4/yzb_QTKjSMcssyg5DEyXQjZXzKy9b70o0O8Hsi-dH3-qjPkq77kcMnzPo61lizXH4ZzvFrOfVrz6TzBxZ3Lf86-QqMgv4smsXGdUIp7qMyzjNnECvXaewcOuw4XAV5DrvnCXuoQyFUTkyBsZ0Zbjp-d3fYd0uXK_OUiKqWM-KPw?purpose=inline)

### Lesson 4 — Generics, API & Advanced Patterns

Generic components, typed API responses, `fetch`, reusable data tables, Context typing, component composition ও API data validation।

[Build a Shopping Cart using React and TypeScript | by Irving Juárez | Medium](https://images.openai.com/static-rsc-4/fPVBy4pWPOuK9I8GDmVCXn6_W8LUOVd1_pxOlcnIH_kaSpnz7EMe4AlLtPRq81PTICcZpf2AaWYDoD9W6V__ylXb_sBQNj2C4K__eLV_G-6ZH9xPXcMS3l57XmKMyMIBepmAFomTD3cNOZGuinh9PvNq8EscFeHxe3nawETRZ78?purpose=inline)

### Lesson 5 — Practical Project

একটি Product Management Dashboard: typed components, CRUD UI, forms, API integration, search/filter, reusable hooks এবং project structure।

# Lesson 1 — Components, Props & State Deep Dive

এই lesson-এ আমরা বাস্তব code দিয়ে শিখব কীভাবে React component-এ TypeScript ব্যবহার করতে হয়।

## ১. React + TypeScript project তৈরি

টার্মিনালে চালাও:

```
npm create vite@latest react-ts-course -- --template react-ts
cd react-ts-course
npm install
npm run dev
```

Vite আগে থেকেই React ও TypeScript-এর configuration তৈরি করে দেবে।

## ২. প্রথম TypeScript React component

`src/components/UserCard.tsx`

```
interface User {
  id: number;
  name: string;
  email: string;
  isActive: boolean;
}

interface UserCardProps {
  user: User;
}

function UserCard({ user }: UserCardProps) {
  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
      <p>{user.isActive ? "Active" : "Inactive"}</p>
    </div>
  );
}

export default UserCard;
```

### এখানে কী হচ্ছে?

- `interface User` — একজন user-এর data কেমন হবে তা নির্ধারণ করে।
- `UserCardProps` — component কী ধরনের props গ্রহণ করবে তা নির্ধারণ করে।
- `{ user }: UserCardProps` — destructuring-এর মাধ্যমে props নেওয়া হচ্ছে এবং TypeScript দিয়ে type-check করা হচ্ছে।
- `user.name`-এ ভুল করে number পাঠালে TypeScript error দেখাবে।

## ৩. Parent component থেকে props পাঠানো

`src/App.tsx`

```
import UserCard from "./components/UserCard";

function App() {
  const user = {
    id: 1,
    name: "Atiar",
    email: "atiar@example.com",
    isActive: true,
  };

  return (
    <main>
      <h1>User Dashboard</h1>
      <UserCard user={user} />
    </main>
  );
}

export default App;
```

এখানে `App` হলো parent component, আর `UserCard` হলো child component।

Parent-এর `user` object child-এর `user` prop হিসেবে পাঠানো হয়েছে।

## ৪. Optional props ও default value

সব prop বাধ্যতামূলক হতে হবে না।

```
interface ButtonProps {
  label: string;
  variant?: "primary" | "secondary" | "danger";
  disabled?: boolean;
}

function Button({
  label,
  variant = "primary",
  disabled = false,
}: ButtonProps) {
  return (
    <button
      className={`btn btn-${variant}`}
      disabled={disabled}
    >
      {label}
    </button>
  );
}

export default Button;
```

ব্যবহার:

```
<Button label="Save" />
<Button label="Cancel" variant="secondary" />
<Button label="Delete" variant="danger" disabled />
```

`variant?` মানে prop-টি optional। কিন্তু `variant` দেওয়া হলে `"primary"`, `"secondary"` অথবা `"danger"`-এর একটি হতে হবে।

## ৫. `useState`-এ TypeScript

```
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState<number>(0);

  return (
    <div>
      <p>Count: {count}</p>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>

      <button onClick={() => setCount(0)}>
        Reset
      </button>
    </div>
  );
}

export default Counter;
```

TypeScript অনেক সময় initial value থেকে type নিজেই বুঝতে পারে:

```
const [count, setCount] = useState(0);
```

দুই ক্ষেত্রেই `count`-এর type `number` হবে। তবে state-এর initial value যদি `null` হয় বা একাধিক ধরনের value গ্রহণ করে, তখন explicit type দেওয়া গুরুত্বপূর্ণ।

### Union type দিয়ে state

```
import { useState } from "react";

type Status = "idle" | "loading" | "success" | "error";

function StatusExample() {
  const [status, setStatus] = useState<Status>("idle");

  return (
    <div>
      <p>Status: {status}</p>

      <button onClick={() => setStatus("loading")}>
        Load
      </button>

      <button onClick={() => setStatus("success")}>
        Success
      </button>

      <button onClick={() => setStatus("error")}>
        Error
      </button>
    </div>
  );
}
```

এখন `setStatus("pending")` লিখলে TypeScript error হবে, কারণ `"pending"` `Status` type-এর অংশ নয়।

## ৬. Parent থেকে child-এ function পাঠানো

```
interface ChildProps {
  onMessage: (message: string) => void;
}

function Child({ onMessage }: ChildProps) {
  return (
    <button onClick={() => onMessage("Hello from Child")}>
      Send Message
    </button>
  );
}

function Parent() {
  const [message, setMessage] = useState("");

  return (
    <div>
      <p>{message}</p>
      <Child onMessage={setMessage} />
    </div>
  );
}
```

উপরের উদাহরণে `Parent`-এর state পরিবর্তন হচ্ছে child-এর button ক্লিক করলে। তাই child থেকে parent-এর state update করা যায়, কিন্তু state-এর মালিক parent-ই থাকে।

মনে রাখবে: `onMessage: (message: string) => void` হলো function-এর type—এটি বলে function একটি string গ্রহণ করবে এবং তার return value ব্যবহার করার জন্য নির্ধারিত নয়।

## Lesson 1 — Practice Task

Practice checklist

0/5 complete

UserCard component-এ optional age prop যোগ করব।

Button component-এ loading prop যোগ করব।

Counter-এ decrement button যোগ করব।

Status state-এ idle/loading/success/error ব্যবহার করব।

Child component থেকে parent-এর state update করব।

## ছোট Quiz

1\. React component-এর props type করতে কোনটি ব্যবহার করা যায়?

শুধু class

interface অথবা type

শুধু useState

2\. \`variant?: string\`-এ \`?\` কী বোঝায়?

Required prop

Optional prop

Number type

3\. \`useState\<Status>('idle')\` কেন লিখি?

State-এর অনুমোদিত type নির্দিষ্ট করতে

Component hide করতে

API call করতে

Check Answers

পরের lesson হবে Lesson 2 — React + TypeScript Events, Forms & Validation, যেখানে input-এর type, `ChangeEvent`, `FormEvent`, form submit এবং validation দিয়ে একটি বাস্তব registration form তৈরি করব।

---
👍 চলো, আজকে Lesson 2 — React + TypeScript: Events, Forms & Validation Deep Dive শিখি। এই lesson-এ আমরা একটি বাস্তব Registration Form তৈরি করব, যেখানে input typing, event handling, validation এবং submit handling থাকবে।

# Lesson 2: কী কী শিখবে?

`ChangeEvent` — input-এর value পড়া ও type নির্ধারণ

`FormEvent` — form submit handling

Controlled inputs ও typed state

Validation ও error messages

Complete Registration Form project

## ১. React event-এর TypeScript types

JavaScript-এ আমরা সাধারণত লিখি:

```
function handleChange(event) {
  console.log(event.target.value);
}
```

TypeScript-এ `event`-এর type বলে দিলে ভুল ধরতে সুবিধা হয়।

```
import type { ChangeEvent } from "react";

function handleChange(event: ChangeEvent<HTMLInputElement>) {
  console.log(event.target.value);
}
```

এখানে:

- `ChangeEvent` — React-এর input change event-এর type।
- `HTMLInputElement` — সাধারণ HTML input element-এর type।
- `event.target.value` — input-এর বর্তমান value, যার type `string`।

### কোন element-এর জন্য কোন type?

| HTML element     | Event type                         |
| ---------------- | ---------------------------------- |
| `<input>`        | `ChangeEvent<HTMLInputElement>`    |
| `<textarea>`     | `ChangeEvent<HTMLTextAreaElement>` |
| `<select>`       | `ChangeEvent<HTMLSelectElement>`   |
| `<form>`         | `FormEvent<HTMLFormElement>`       |
| `<button>` click | `MouseEvent<HTMLButtonElement>`    |

মনে রাখবে, TypeScript-এ `event`-এর type দেওয়া হয় compile-time checking-এর জন্য; এটি browser event-এর runtime behavior পরিবর্তন করে না।

## ২. Input-এর value কীভাবে state-এ রাখবে?

`src/components/NameInput.tsx`

```
import { useState } from "react";
import type { ChangeEvent } from "react";

function NameInput() {
  const [name, setName] = useState<string>("");

  const handleChange = (event: ChangeEvent<HTMLInputElement>) => {
    setName(event.target.value);
  };

  return (
    <div>
      <label htmlFor="name">Name</label>

      <input
        id="name"
        type="text"
        value={name}
        onChange={handleChange}
        placeholder="Enter your name"
      />

      <p>Your name: {name}</p>
    </div>
  );
}

export default NameInput;
```

কীভাবে কাজ করছে?

1. `useState("")` দিয়ে state তৈরি হচ্ছে।
2. ব্যবহারকারী input-এ কিছু লিখলে `onChange` চলে।
3. `handleChange` input-এর value পড়ে।
4. `setName()` state আপডেট করে।
5. React নতুন value দিয়ে UI render করে।

এটিকে controlled input বলে, কারণ input-এর value React state দ্বারা নিয়ন্ত্রিত।

## ৩. Form submit কীভাবে handle করবে?

```
import type { FormEvent } from "react";

function handleSubmit(event: FormEvent<HTMLFormElement>) {
  event.preventDefault();

  console.log("Form submitted!");
}
```

ব্যবহার:

```
<form onSubmit={handleSubmit}>
  <input type="text" name="username" />

  <button type="submit">Submit</button>
</form>
```

`event.preventDefault()` browser-এর default form submission বন্ধ করে। React-এ আমরা সাধারণত submit event ধরে validation করি, তারপর API-তে data পাঠাই।

# ৪. Complete Registration Form Project

এবার সব বিষয় একসঙ্গে ব্যবহার করি।

## Project structure

```
src/
├── components/
│   └── RegistrationForm.tsx
├── App.tsx
└── main.tsx
```

`src/components/RegistrationForm.tsx`

```

import { useState } from "react";
import type {
  ChangeEvent,
  FormEvent,
} from "react";

interface FormData {
  name: string;
  email: string;
  password: string;
  confirmPassword: string;
}

interface FormErrors {
  name?: string;
  email?: string;
  password?: string;
  confirmPassword?: string;
}

const initialForm: FormData = {
  name: "",
  email: "",
  password: "",
  confirmPassword: "",
};

function RegistrationForm() {
  const [form, setForm] = useState<FormData>(initialForm);
  const [errors, setErrors] = useState<FormErrors>({});
  const [success, setSuccess] = useState("");

  function handleChange(
    event: ChangeEvent<HTMLInputElement>
  ) {
    const { name, value } = event.target;

    setForm((previous) => ({
      ...previous,
      [name]: value,
    }));

    setErrors((previous) => ({
      ...previous,
      [name]: undefined,
    }));

    setSuccess("");
  }

  function validate(): FormErrors {
    const newErrors: FormErrors = {};

    if (form.name.trim().length < 3) {
      newErrors.name = "Name must be at least 3 characters.";
    }

    if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email)) {
      newErrors.email = "Enter a valid email address.";
    }

    if (form.password.length < 8) {
      newErrors.password = "Password must be at least 8 characters.";
    }

    if (form.confirmPassword !== form.password) {
      newErrors.confirmPassword = "Passwords do not match.";
    }

    return newErrors;
  }

  function handleSubmit(
    event: FormEvent<HTMLFormElement>
  ) {
    event.preventDefault();

    const validationErrors = validate();
    setErrors(validationErrors);

    if (Object.keys(validationErrors).length > 0) {
      setSuccess("");
      return;
    }

    // Demo only: do not send or store real passwords this way.
    console.log("Registration data:", {
      name: form.name.trim(),
      email: form.email.trim(),
    });

    setSuccess("Validation successful! Ready to submit to an API.");
    setForm(initialForm);
  }

  return (
    <form onSubmit={handleSubmit} noValidate>
      <h2>Registration</h2>

      <div>
        <label htmlFor="name">Full Name</label>
        <input
          id="name"
          name="name"
          value={form.name}
          onChange={handleChange}
          autoComplete="name"
        />
        {errors.name && <p role="alert">{errors.name}</p>}
      </div>

      <div>
        <label htmlFor="email">Email</label>
        <input
          id="email"
          name="email"
          type="email"
          value={form.email}
          onChange={handleChange}
          autoComplete="email"
        />
        {errors.email && <p role="alert">{errors.email}</p>}
      </div>

      <div>
        <label htmlFor="password">Password</label>
        <input
          id="password"
          name="password"
          type="password"
          value={form.password}
          onChange={handleChange}
          autoComplete="new-password"
        />
        {errors.password && <p role="alert">{errors.password}</p>}
      </div>

      <div>
        <label htmlFor="confirmPassword">Confirm Password</label>
        <input
          id="confirmPassword"
          name="confirmPassword"
          type="password"
          value={form.confirmPassword}
          onChange={handleChange}
          autoComplete="new-password"
        />
        {errors.confirmPassword && (
          <p role="alert">{errors.confirmPassword}</p>
        )}
      </div>

      <button type="submit">Create Account</button>

      {success && <p role="status">{success}</p>}
    </form>
  );
}

export default RegistrationForm;

```

এখানে `name` attribute-এর মানগুলো `FormData`-এর property-গুলোর সঙ্গে মিলতে হবে। কারণ `handleChange`-এ `[name]: value` ব্যবহার করে নির্দিষ্ট property আপডেট করা হচ্ছে।

`src/App.tsx`

```
import RegistrationForm from "./components/RegistrationForm";

function App() {
  return (
    <main>
      <RegistrationForm />
    </main>
  );
}

export default App;
```

Vite project-এ `npm run dev` চালিয়ে browser-এ form-টি পরীক্ষা করো।

## ৫. Validation কীভাবে কাজ করে?

| Field            | Validation rule             |
| ---------------- | --------------------------- |
| Name             | কমপক্ষে ৩টি character       |
| Email            | সাধারণ email format         |
| Password         | কমপক্ষে ৮টি character       |
| Confirm Password | Password-এর সঙ্গে মিলতে হবে |

উদাহরণস্বরূপ, নাম `Ab` দিলে `errors.name`-এ error message থাকবে। সব validation pass করলে success message দেখাবে।

গুরুত্বপূর্ণ: এটি frontend validation-এর demonstration। এটি এখনো user তৈরি করছে না বা backend-এ data পাঠাচ্ছে না। বাস্তব project-এ server-side validation অবশ্যই করতে হবে; password কখনো log, plaintext-এ store বা client-side success-কে নিরাপত্তার নিশ্চয়তা হিসেবে ব্যবহার করবে না।

## ৬. `ChangeEvent` ও `FormEvent`-এর পার্থক্য

`ChangeEvent<HTMLInputElement>`

Input-এর value পরিবর্তন হলে ব্যবহার করবে।

```
function handleChange(
  event: ChangeEvent<HTMLInputElement>
) {
  setName(event.target.value);
}
```

`FormEvent<HTMLFormElement>`

Form submit হলে ব্যবহার করবে।

```
function handleSubmit(
  event: FormEvent<HTMLFormElement>
) {
  event.preventDefault();
}
```

## ৭. Practice tasks

নিজে করে দেখো

0/5

Password visibility toggle যোগ করো।

Email field খালি থাকলে আলাদা error দেখাও।

Select input দিয়ে country নির্বাচন যোগ করো।

Submit চলাকালে button disabled রাখো।

Form valid হলে একটি mock API function call করো।

## ৮. Lesson 2 Quiz

Input change handler-এর সঠিক type কোনটি?

FormEvent\<HTMLFormElement>

ChangeEvent\<HTMLInputElement>

MouseEvent\<HTMLButtonElement>

Form submit-এ preventDefault() কেন ব্যবহার করি?

State মুছতে

Browser-এর default submission বন্ধ করতে

TypeScript compile করতে

Frontend validation কি backend validation-এর বিকল্প?

হ্যাঁ

না

Check Answers

পরবর্তী Lesson 3-এ আমরা `useEffect`, `useRef`, `useContext`, `useReducer` এবং custom hooks TypeScript দিয়ে শিখব।

----
# Lesson 3 — React + TypeScript: Hooks & State Management Deep Dive

এই lesson-এ আমরা `useEffect`, `useRef`, `useContext`, `useReducer` এবং custom hooks TypeScript দিয়ে শিখব। শুধু syntax নয়—কোন পরিস্থিতিতে কোন hook ব্যবহার করবে, কীভাবে type নির্ধারণ করবে, এবং বাস্তব project-এ কীভাবে ব্যবহার করবে, সেগুলোও দেখব।

## Lesson 3-এর roadmap

1\. `useEffect`

API fetch, dependency array, cleanup, loading ও error state, request cancellation।

2\. `useRef`

DOM element reference, input focus, timer ID এবং render না ঘটিয়ে mutable value রাখা।

3\. `useContext`

Props drilling এড়ানো, typed context, authentication ও theme state।

4\. `useReducer`

Action types, discriminated unions, reducer function ও complex state transitions।

5\. Custom Hooks

Reusable logic, typed return values এবং `useFetch`-এর মতো hook তৈরি।

## 1. `useEffect` — Side Effects ও API Fetching

React component render হওয়ার পরে বাইরের কোনো সিস্টেমের সঙ্গে কাজ করতে `useEffect` ব্যবহার করা হয়। যেমন API request, browser event listener বা timer synchronize করা।

### Basic syntax

```
import { useEffect, useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    document.title = `Count: ${count}`;
  }, [count]);

  return (
    <button onClick={() => setCount(c => c + 1)}>
      Count: {count}
    </button>
  );
}

export default Counter;
```

এখানে count পরিবর্তন হলে effect আবার চলে এবং browser tab-এর title update হয়।

### Dependency array বুঝে নাও

| Code                           | কখন effect চলে                                                          |
| ------------------------------ | ----------------------------------------------------------------------- |
| `useEffect(() => {})`          | প্রতিটি committed render-এর পরে                                         |
| `useEffect(() => {}, [])`      | mount-এর পরে; development Strict Mode-এ অতিরিক্ত setup/cleanup হতে পারে |
| `useEffect(() => {}, [count])` | mount-এর পরে এবং `count` পরিবর্তন হলে                                   |

Effect-এর ভেতরে ব্যবহৃত reactive value অনুযায়ী dependencies দিতে হবে। শুধু effect-কে একবার চালানোর উদ্দেশ্যে dependency বাদ দেওয়া সঠিক সমাধান নয়।

### 1.1 TypeScript দিয়ে API fetch

ধরি, আমরা একটি API থেকে user list আনব। API-এর data type নির্ধারণ করব এবং তিনটি state রাখব: `users`, `loading`, `error`।

`src/components/UserList.tsx`

```

import { useEffect, useState } from "react";

interface User {
  id: number;
  name: string;
  email: string;
}

function UserList() {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();

    async function loadUsers() {
      try {
        setLoading(true);
        setError(null);

        const response = await fetch(
          "https://jsonplaceholder.typicode.com/users",
          { signal: controller.signal }
        );

        if (!response.ok) {
          throw new Error(`HTTP error: ${response.status}`);
        }

        const data: unknown = await response.json();

        if (!Array.isArray(data)) {
          throw new Error("Invalid API response");
        }

        // This checks the fields needed by this UI.
        const validUsers = data.filter(
          (item): item is User =>
            typeof item === "object" &&
            item !== null &&
            "id" in item &&
            typeof item.id === "number" &&
            "name" in item &&
            typeof item.name === "string" &&
            "email" in item &&
            typeof item.email === "string"
        );

        setUsers(validUsers);
      } catch (err: unknown) {
        if (err instanceof Error && err.name === "AbortError") {
          return;
        }

        setError(
          err instanceof Error ? err.message : "Something went wrong"
        );
      } finally {
        if (!controller.signal.aborted) {
          setLoading(false);
        }
      }
    }

    void loadUsers();

    return () => {
      controller.abort();
    };
  }, []);

  if (loading) return <p>Loading users...</p>;
  if (error) return <p role="alert">Error: {error}</p>;

  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>
          {user.name} — {user.email}
        </li>
      ))}
    </ul>
  );
}

export default UserList;

```

এখানে গুরুত্বপূর্ণ TypeScript ধারণা:

- `User[]` মানে `User` object-এর array।
- `string | null` মানে error message থাকতে পারে অথবা `null` হতে পারে।
- `unknown` থেকে API response সরাসরি বিশ্বাস করা হচ্ছে না; ব্যবহার করার আগে যাচাই করা হচ্ছে।
- `AbortController` component unmount হলে request cancel করতে সাহায্য করে।
- `response.ok` চেক করে HTTP error ধরছি; `fetch()` নিজে সাধারণত 404 বা 500-এ reject করে না।

এখানে field validation দেখানো হয়েছে। Production application-এ জটিল API response যাচাই করতে Zod-এর মতো runtime schema validator ব্যবহার করা সুবিধাজনক হতে পারে।

### 1.2 কখন `useEffect` ব্যবহার করবে না?

প্রতিটি calculation-এর জন্য effect দরকার হয় না।

```
// অপ্রয়োজনীয় state + effect
const [total, setTotal] = useState(0);

useEffect(() => {
  setTotal(price * quantity);
}, [price, quantity]);
```

এর বদলে:

```
const total = price * quantity;
```

কারণ `total` হলো অন্য state থেকে পাওয়া value। সরাসরি calculate করলে অতিরিক্ত render ও synchronization-এর প্রয়োজন হয় না।

## 2. `useRef` — DOM Reference ও Mutable Value

`useRef` এমন value ধরে রাখে, যা render-এর মধ্যে সংরক্ষিত থাকে; ref-এর `.current` পরিবর্তন করলে সাধারণত component re-render হয় না।

### 2.1 Input focus করা

```
import { useRef } from "react";

function SearchBox() {
  const inputRef = useRef<HTMLInputElement>(null);

  function focusInput() {
    inputRef.current?.focus();
  }

  return (
    <div>
      <input ref={inputRef} type="text" placeholder="Search..." />
      <button onClick={focusInput}>Focus Input</button>
    </div>
  );
}

export default SearchBox;
```

এখানে:

- `HTMLInputElement` বলে ref একটি HTML input-এর reference রাখবে।
- `null` initial value, কারণ প্রথম render-এ DOM element এখনো তৈরি নাও হতে পারে।
- `?.focus()` null থাকলে error না দিয়ে নিরাপদে কাজ করে।

### 2.2 `useState` বনাম `useRef`

| বৈশিষ্ট্য             | `useState`                      | `useRef`                   |
| --------------------- | ------------------------------- | -------------------------- |
| Value পরিবর্তন        | Re-render ঘটায়                 | সাধারণত re-render ঘটায় না |
| UI-তে দেখানোর data    | উপযুক্ত                         | সাধারণত উপযুক্ত নয়        |
| DOM element reference | নয়                             | উপযুক্ত                    |
| Timer ID রাখা         | সম্ভব, তবে সাধারণত প্রয়োজন নেই | উপযুক্ত                    |

### 2.3 Timer ID সংরক্ষণ

```
import { useEffect, useRef, useState } from "react";

function Timer() {
  const [seconds, setSeconds] = useState(0);
  const intervalRef = useRef<number | null>(null);

  function start() {
    if (intervalRef.current !== null) return;

    intervalRef.current = window.setInterval(() => {
      setSeconds(s => s + 1);
    }, 1000);
  }

  function stop() {
    if (intervalRef.current !== null) {
      window.clearInterval(intervalRef.current);
      intervalRef.current = null;
    }
  }

  useEffect(() => {
    return () => {
      if (intervalRef.current !== null) {
        window.clearInterval(intervalRef.current);
      }
    };
  }, []);

  return (
    <div>
      <p>Seconds: {seconds}</p>
      <button onClick={start}>Start</button>
      <button onClick={stop}>Stop</button>
    </div>
  );
}

export default Timer;
```

মনে রাখবে: এই timer browser-side React component-এর উদাহরণ। Next.js-এ `window` ব্যবহার করা component-কে Client Component হতে হবে।

## 3. `useContext` — Props Drilling ছাড়া Shared State

ধরি, একটি application-এ `App → Dashboard → Navbar → Profile` component আছে। প্রত্যেক স্তর দিয়ে `user` prop পাঠানোর পরিবর্তে `Context` ব্যবহার করা যায়।

### 3.1 Typed Context তৈরি

`src/context/AuthContext.tsx`

```

import {
  createContext,
  useContext,
  useState,
} from "react";
import type { ReactNode } from "react";

interface User {
  id: number;
  name: string;
  email: string;
}

interface AuthContextValue {
  user: User | null;
  login: (user: User) => void;
  logout: () => void;
}

const AuthContext = createContext<AuthContextValue | undefined>(
  undefined
);

interface AuthProviderProps {
  children: ReactNode;
}

export function AuthProvider({ children }: AuthProviderProps) {
  const [user, setUser] = useState<User | null>(null);

  function login(nextUser: User) {
    setUser(nextUser);
  }

  function logout() {
    setUser(null);
  }

  return (
    <AuthContext.Provider value={{ user, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth(): AuthContextValue {
  const context = useContext(AuthContext);

  if (context === undefined) {
    throw new Error("useAuth must be used inside AuthProvider");
  }

  return context;
}

```

### 3.2 Application-কে Provider দিয়ে wrap করো

`src/App.tsx`

```
import { AuthProvider } from "./context/AuthContext";
import Profile from "./components/Profile";

function App() {
  return (
    <AuthProvider>
      <Profile />
    </AuthProvider>
  );
}

export default App;
```

`src/components/Profile.tsx`

```
import { useAuth } from "../context/AuthContext";

function Profile() {
  const { user, login, logout } = useAuth();

  if (!user) {
    return (
      <button
        onClick={() =>
          login({
            id: 1,
            name: "Atiar",
            email: "atiar@example.com",
          })
        }
      >
        Demo Login
      </button>
    );
  }

  return (
    <div>
      <h2>Welcome, {user.name}</h2>
      <p>{user.email}</p>
      <button onClick={logout}>Logout</button>
    </div>
  );
}

export default Profile;
```

### কেন `createContext<AuthContextValue | undefined>`?

কারণ Provider-এর বাইরে Context ব্যবহার হলে value অনুপস্থিত থাকতে পারে। `useAuth()` custom hook-এ আমরা সেই পরিস্থিতি যাচাই করছি, যাতে consumer-এর কাছে নিরাপদ ও সুনির্দিষ্ট `AuthContextValue` type পাওয়া যায়।

এই উদাহরণের login শুধু local demo state পরিবর্তন করে। বাস্তব authentication-এর জন্য backend verification, secure session/cookie handling এবং server-side authorization প্রয়োজন। Context নিজে authentication security দেয় না।

## 4. `useReducer` — Complex State Management

যখন state-এর সঙ্গে অনেক action যুক্ত হয়, তখন `useReducer` কাজে লাগে। যেমন cart, order workflow বা multi-step form।

### 4.1 Counter reducer

`src/components/ReducerCounter.tsx`

```

import { useReducer } from "react";

interface CounterState {
  count: number;
}

type CounterAction =
  | { type: "increment" }
  | { type: "decrement" }
  | { type: "reset"; payload: number };

const initialState: CounterState = {
  count: 0,
};

function counterReducer(
  state: CounterState,
  action: CounterAction
): CounterState {
  switch (action.type) {
    case "increment":
      return { count: state.count + 1 };

    case "decrement":
      return { count: state.count - 1 };

    case "reset":
      return { count: action.payload };

    default: {
      const exhaustiveCheck: never = action;
      return exhaustiveCheck;
    }
  }
}

function ReducerCounter() {
  const [state, dispatch] = useReducer(
    counterReducer,
    initialState
  );

  return (
    <div>
      <h2>Count: {state.count}</h2>

      <button onClick={() => dispatch({ type: "increment" })}>
        Increase
      </button>

      <button onClick={() => dispatch({ type: "decrement" })}>
        Decrease
      </button>

      <button
        onClick={() =>
          dispatch({ type: "reset", payload: 0 })
        }
      >
        Reset
      </button>
    </div>
  );
}

export default ReducerCounter;

```

### 4.2 Reducer কীভাবে কাজ করে?

User interaction

Increase button click

dispatch({ type: "increment" })

Action পাঠানো

counterReducer(state, action)

নতুন state তৈরি

React re-render

নতুন count প্রদর্শিত

এখানে `CounterAction` হলো discriminated union। `type: "reset"` action-এ `payload` বাধ্যতামূলক, কিন্তু `increment` action-এ payload দেওয়ার প্রয়োজন নেই।

এভাবে ভুল action TypeScript ধরতে পারে:

```
dispatch({ type: "reset", payload: 10 }); // valid

// TypeScript error:
// dispatch({ type: "reset" });

// TypeScript error:
// dispatch({ type: "increase" });
```

`never`-এর ব্যবহার নিশ্চিত করে যে ভবিষ্যতে নতুন action যোগ করলে reducer-এ তার handling বাদ পড়েছে কি না, TypeScript তা ধরতে সাহায্য করবে।

### `useState` নাকি `useReducer`?

- একটি input value, toggle বা সাধারণ counter: `useState` যথেষ্ট।
- একাধিক সম্পর্কিত state ও action, যেমন cart add/remove/clear: `useReducer` বেশি সংগঠিত হতে পারে।
- পুরো application-এ shared state: প্রয়োজন অনুযায়ী Context, reducer বা অন্য state management পদ্ধতি ব্যবহার করবে। সব state এক জায়গায় রাখার দরকার নেই।

## 5. Custom Hooks — Reusable Logic

Custom hook হলো এমন function, যার নাম `use` দিয়ে শুরু হয় এবং যার ভেতরে React hooks ব্যবহার করা যায়। একই logic একাধিক component-এ পুনর্ব্যবহার করা যায়।

### 5.1 `useToggle` তৈরি করো

`src/hooks/useToggle.ts`

```
import { useState } from "react";

function useToggle(initialValue = false) {
  const [value, setValue] = useState(initialValue);

  function toggle() {
    setValue(previous => !previous);
  }

  return { value, toggle, setValue };
}

export default useToggle;
```

ব্যবহার:

```
import useToggle from "../hooks/useToggle";

function PasswordField() {
  const { value: visible, toggle } = useToggle(false);

  return (
    <div>
      <input type={visible ? "text" : "password"} />
      <button type="button" onClick={toggle}>
        {visible ? "Hide" : "Show"} Password
      </button>
    </div>
  );
}

export default PasswordField;
```

এখন অন্য component-এও `useToggle()` ব্যবহার করতে পারবে। প্রতিটি component নিজের আলাদা state পাবে; custom hook নিজে থেকে state-কে shared করে না।

### 5.2 Generic `useLocalStorage` hook

TypeScript generics ব্যবহার করে reusable hook বানানো যায়। তবে browser storage থেকে পাওয়া data runtime-এ validate করা ছাড়া কোনো type cast-কে নিরাপদ ধরে নেওয়া যাবে না।

`src/hooks/useLocalStorage.ts`

```

import { useEffect, useState } from "react";

function useLocalStorage<T>(
  key: string,
  initialValue: T
): [T, (value: T) => void] {
  const [value, setValue] = useState<T>(() => {
    // Also makes the hook safe to initialize during SSR.
    if (typeof window === "undefined") {
      return initialValue;
    }

    try {
      const saved = window.localStorage.getItem(key);

      if (saved === null) {
        return initialValue;
      }

      // Parsing does not validate the stored data's shape.
      // This basic hook assumes data saved under this key
      // was written by the same application.
      return JSON.parse(saved) as T;
    } catch {
      return initialValue;
    }
  });

  useEffect(() => {
    try {
      window.localStorage.setItem(
        key,
        JSON.stringify(value)
      );
    } catch {
      // Storage may be unavailable or full.
    }
  }, [key, value]);

  return [value, setValue];
}

export default useLocalStorage;

```

ব্যবহার:

```
import useLocalStorage from "../hooks/useLocalStorage";

function ThemeSwitcher() {
  const [theme, setTheme] = useLocalStorage<"light" | "dark">(
    "theme",
    "light"
  );

  return (
    <button
      onClick={() =>
        setTheme(theme === "light" ? "dark" : "light")
      }
    >
      Current theme: {theme}
    </button>
  );
}

export default ThemeSwitcher;
```

গুরুত্বপূর্ণ সীমাবদ্ধতা: এই hook-এর `JSON.parse(saved) as T` একটি type assertion—এটি stored value সত্যিই `T` কি না যাচাই করে না। Storage data পরিবর্তিত হতে পারে, তাই production-এ data shape validate করা উচিত। আর Next.js-এ initial server render ও browser storage-এর value ভিন্ন হলে hydration সমস্যা হতে পারে; সে ক্ষেত্রে initial render-এর পরে storage load করার নকশা ব্যবহার করা ভালো।

## 6. সব Hooks কখন ব্যবহার করবে?

| Hook         | ব্যবহার                                             |
| ------------ | --------------------------------------------------- |
| `useEffect`  | API, timers বা বাইরের system synchronize করা        |
| `useRef`     | DOM reference ও render না ঘটিয়ে mutable value রাখা |
| `useContext` | অনেক component-এর মধ্যে shared value access         |
| `useReducer` | একাধিক action-সহ complex state update               |
| Custom hooks | reusable stateful logic তৈরি                        |

একটি গুরুত্বপূর্ণ নিয়ম: hooks সবসময় component বা custom hook-এর top level-এ call করবে। `if`, loop বা সাধারণ event handler-এর ভেতরে `useState`, `useEffect` ইত্যাদি call করবে না।

## 7. Next.js-এ এই Hooks ব্যবহারের নিয়ম

Next.js App Router-এ `useState`, `useEffect`, `useRef`, `useContext`-এর মতো client-side hooks ব্যবহার করতে হলে সংশ্লিষ্ট component-কে Client Component করতে হয়।

```
"use client";

import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(c => c + 1)}>
      Count: {count}
    </button>
  );
}
```

`"use client"` ফাইলের শুরুতে দিতে হবে, imports-এর আগে। প্রতিটি component-এ এটি দেওয়া বাধ্যতামূলক নয়—শুধু client-side functionality-এর boundary-তে দিলেই হয়। Server Component-এ সাধারণত data fetching এবং server-side কাজ রাখবে।

## 8. Practice Project — Product Dashboard

এই lesson-এর বিষয়গুলো একত্রে ব্যবহার করে একটি ছোট dashboard বানাও।

Implementation checklist

## 0/6

UserList-এ API fetch, loading ও error state implement করো।

Search input-এ useRef দিয়ে focus button তৈরি করো।

AuthContext দিয়ে user login/logout demo তৈরি করো।

useReducer দিয়ে cart-এর add, remove ও clear action তৈরি করো।

useToggle custom hook দিয়ে password visibility তৈরি করো।

TypeScript error না রেখে npm run typecheck বা npm run build চালাও।

## 9. Lesson 3 Quiz

1\. Ref-এর \`.current\` পরিবর্তন করলে সাধারণত কী হয়?

প্রতিবার re-render হয়

সাধারণত re-render হয় না

Component unmount হয়

2\. \`useReducer\`-এর মূল কাজ কী?

Complex state transition পরিচালনা

CSS style তৈরি

API type স্বয়ংক্রিয়ভাবে যাচাই

3\. Custom hook-এর নাম সাধারণত কী দিয়ে শুরু হয়?

get

handle

use

4\. \`useContext\`-এর প্রধান সুবিধা কী?

সব API error মুছে ফেলা

Component-গুলোর মধ্যে shared value access

সব state localStorage-এ রাখা

5\. Next.js App Router-এ \`useState\` ব্যবহারকারী component সাধারণত কী হবে?

Client Component

শুধু Server Component

শুধু API Route

Check Answers

Lesson 3 শেষ করার পরের ধাপ: Lesson 4 — Generics, Typed API Integration & Advanced React Patterns। সেখানে generic reusable components, typed API response, custom data hooks এবং reusable data table তৈরি করব।

---
# Lesson 4 — React + TypeScript: Generics, Typed API Integration & Advanced Patterns

এই lesson-এ আমরা TypeScript-এর generics-কে React-এর বাস্তব কাজের সঙ্গে যুক্ত করব। লক্ষ্য হলো এমন component ও hooks তৈরি করা, যেগুলো একবার লিখে `Product`, `User`, `Order`—বিভিন্ন ধরনের data-এর জন্য ব্যবহার করতে পারবে।

## এই lesson-এ কী শিখবে?

[Use generics in React to make dynamic and flexible components | Total TypeScript](https://images.openai.com/static-rsc-4/yzb_QTKjSMcssyg5DEyXQjZXzKy9b70o0O8Hsi-dH3-qjPkq77kcMnzPo61lizXH4ZzvFrOfVrz6TzBxZ3Lf86-QqMgv4smsXGdUIp7qMyzjNnECvXaewcOuw4XAV5DrvnCXuoQyFUTkyBsZ0Zbjp-d3fYd0uXK_OUiKqWM-KPw?purpose=inline)

Part 1 — Generic Components

`<T>`, generic props, reusable list এবং data table।

[Mastering Data Fetching: Converting fetch to useQuery in React with TypeScript](https://images.openai.com/static-rsc-4/e8K-2hPMyWnqQjbOoi2JI81__YIjMm7qjmQ484BLlTDrFKD2fjy03loxdkPeBMNlrzn3SCw3lFNQ-0LLiJLmhkNElUETUPwyypVug2LQXAY8sS4noi0etCdQ-1-RjAtcPCfGyB5D0SnE3VwuUm-laWKRS6_NgNDwejXTzdg_L1s?purpose=inline)

Part 2 — Typed API Integration

`ApiResponse<T>`, `fetch`, runtime validation এবং loading/error/success state।

[Handling API Errors and Loading States Gracefully in React](https://images.openai.com/static-rsc-4/4EgjXDK_7js3L2KUNrYvGmcZgl5olocdsu8SkhdRpJT49GY9VfahiJGrU_nh8gnWhFWYA7pIzuzaFX-KFJ12nijKh7twBALQzEPL6oXtuaSaOJhOPhlskIuJco7VObA27R-2XGOod9jgkr-4jAtQxjw43-iu-_sg9qU9hWln5Qs?purpose=inline)

Part 3 — Generic Custom Hooks

Reusable `useFetch<T>` hook, typed return values এবং request cancellation।

[React Js Admin Dashboard - Buymeacoffee](https://images.openai.com/static-rsc-4/AHTqrM_mnMQ0RYUPK_5y7_7zMlLjjUwdpBhPXpHjfcEr_FPiYdIZ_rWEZTKts95a7JzNTHKQhcI5dyL_eZeqla1QLxgaBtebrWSte6MMW0uVIjPs4qvTPiNm93Hu3C99eMKq8hVL70utqIqpae5Fj01SjUOVaTVgVDuNqJulAe4?purpose=inline)

Part 4 — Practical Project

Product ও User-এর জন্য একই generic DataTable, search, custom columns এবং API integration।

# Part 1 — Generic React Components

## 1. Generic কী এবং React-এ কেন দরকার?

ধরো, তোমার কাছে দুটি array আছে:

```
const products = [
  { id: 1, name: "Keyboard", price: 1200 },
  { id: 2, name: "Mouse", price: 700 },
];

const users = [
  { id: 1, name: "Atiar", email: "atiar@example.com" },
  { id: 2, name: "Rahim", email: "rahim@example.com" },
];
```

তুমি দুটো array-ই list হিসেবে দেখাতে চাও। আলাদা `ProductList` এবং `UserList` তৈরি করা সম্ভব, কিন্তু list-এর মূল logic একই হলে সেটি বারবার লেখা দরকার নেই।

Generic component-এর সাহায্যে একই component বিভিন্ন data type গ্রহণ করতে পারে।

### 1.1 প্রথমে generic function বুঝো

```
function identity<T>(value: T): T {
  return value;
}

const name = identity("Atiar"); // string
const price = identity(1200);   // number
const active = identity(true);  // boolean
```

এখানে `T` হলো একটি type parameter। TypeScript function call-এর সময় type infer করতে পারে।

React-এও একই ধারণা ব্যবহার করা যায়।

## 2. Generic List component তৈরি

`src/components/GenericList.tsx`

```

import type { ReactNode } from "react";

interface GenericListProps<T> {
  items: T[];
  getKey: (item: T) => string | number;
  renderItem: (item: T) => ReactNode;
  emptyMessage?: string;
}

function GenericList<T>({
  items,
  getKey,
  renderItem,
  emptyMessage = "No data found",
}: GenericListProps<T>) {
  if (items.length === 0) {
    return <p>{emptyMessage}</p>;
  }

  return (
    <ul>
      {items.map((item) => (
        <li key={getKey(item)}>
          {renderItem(item)}
        </li>
      ))}
    </ul>
  );
}

export default GenericList;

```

এখানে তিনটি গুরুত্বপূর্ণ বিষয়:

- `items: T[]` — যেকোনো নির্দিষ্ট type-এর array।
- `getKey: (item: T) => string | number` — প্রতিটি item-এর জন্য React key নির্ধারণ করে।
- `renderItem: (item: T) => ReactNode` — প্রতিটি item কীভাবে UI-তে দেখাবে, তা parent ঠিক করে।

Generic component নিজে `Product` বা `User` সম্পর্কে নির্দিষ্ট কোনো ধারণা রাখে না।

## 3. একই component-এ Product ও User দেখানো

`src/types/product.ts`

```
export interface Product {
  id: number;
  name: string;
  price: number;
  stock: number;
}
```

`src/types/user.ts`

```
export interface User {
  id: number;
  name: string;
  email: string;
}
```

`src/App.tsx`

```

import GenericList from "./components/GenericList";
import type { Product } from "./types/product";
import type { User } from "./types/user";

const products: Product[] = [
  { id: 1, name: "Keyboard", price: 1200, stock: 10 },
  { id: 2, name: "Mouse", price: 700, stock: 20 },
];

const users: User[] = [
  { id: 1, name: "Atiar", email: "atiar@example.com" },
  { id: 2, name: "Rahim", email: "rahim@example.com" },
];

function App() {
  return (
    <main>
      <h2>Products</h2>

      <GenericList
        items={products}
        getKey={(product) => product.id}
        renderItem={(product) => (
          <span>
            {product.name} — ৳{product.price}
          </span>
        )}
      />

      <h2>Users</h2>

      <GenericList
        items={users}
        getKey={(user) => user.id}
        renderItem={(user) => (
          <span>
            {user.name} — {user.email}
          </span>
        )}
      />
    </main>
  );
}

export default App;

```

TypeScript স্বয়ংক্রিয়ভাবে প্রথম component-এ `T = Product` এবং দ্বিতীয়টিতে `T = User` infer করবে।

কেন এটি ভালো? একই list-rendering logic, কিন্তু দুই ধরনের data-র জন্য type safety বজায় থাকছে। `product.price`-এর জায়গায় `product.email` লিখলে TypeScript error দেখাবে।

# Part 2 — Typed API Integration

## 4. API response-এর type নির্ধারণ

বাস্তব project-এ API থেকে data আসে। ধরো, backend এই ধরনের response পাঠায়:

```
{
  "success": true,
  "data": [
    { "id": 1, "name": "Keyboard", "price": 1200, "stock": 10 }
  ],
  "message": "Products loaded"
}
```

এটির TypeScript type তৈরি করি।

`src/types/api.ts`

```
export interface ApiResponse<T> {
  success: boolean;
  data: T;
  message: string;
}

export interface ApiError {
  message: string;
  status?: number;
}
```

এখন:

```
import type { ApiResponse } from "./types/api";
import type { Product } from "./types/product";

type ProductListResponse = ApiResponse<Product[]>;
type SingleProductResponse = ApiResponse<Product>;
```

একটি generic response type দিয়েই বিভিন্ন endpoint-এর response model করা গেল।

মনে রাখবে, interface তৈরি করলেই API response সত্যিই এই shape-এর হবে—এমন নিশ্চয়তা পাওয়া যায় না। TypeScript compile-time checking করে; API data runtime-এ validate করতে হয়।

## 5. API data fetch করার reusable function

`src/services/productApi.ts`

```

import type { Product } from "../types/product";
import type { ApiResponse } from "../types/api";

function isProduct(value: unknown): value is Product {
  if (typeof value !== "object" || value === null) {
    return false;
  }

  if (
    !("id" in value) ||
    !("name" in value) ||
    !("price" in value) ||
    !("stock" in value)
  ) {
    return false;
  }

  return (
    typeof value.id === "number" &&
    typeof value.name === "string" &&
    typeof value.price === "number" &&
    typeof value.stock === "number"
  );
}

export async function fetchProducts(
  signal?: AbortSignal
): Promise<Product[]> {
  const response = await fetch(
    "https://jsonplaceholder.typicode.com/posts",
    { signal }
  );

  if (!response.ok) {
    throw new Error(`Request failed: ${response.status}`);
  }

  const rawData: unknown = await response.json();

  // This demo endpoint returns posts, not products.
  // Map the response into our Product shape for demonstration.
  if (!Array.isArray(rawData)) {
    throw new Error("Invalid API response");
  }

  const products: Product[] = rawData
    .filter(
      (item): item is {
        id: number;
        title: string;
        userId: number;
      } =>
        typeof item === "object" &&
        item !== null &&
        "id" in item &&
        typeof item.id === "number" &&
        "title" in item &&
        typeof item.title === "string" &&
        "userId" in item &&
        typeof item.userId === "number"
    )
    .slice(0, 10)
    .map((post) => ({
      id: post.id,
      name: post.title,
      price: post.userId * 100,
      stock: 10,
    }));

  return products;
}

```

এই উদাহরণে JSONPlaceholder-এর demo post-কে product-এর shape-এ রূপান্তর করা হচ্ছে—এটি বাস্তব ecommerce product API নয়। নিজের Django/DRF API-তে কাজ করার সময় response-এর প্রকৃত field অনুযায়ী type ও validation তৈরি করবে।

`ApiResponse<T>` হলো এমন একটি model, যা generic response-এর shape বোঝায়। উপরের demo endpoint-টি সরাসরি `ApiResponse<Product[]>` ফেরত দিচ্ছে না; তাই সেটিকে ওই type হিসেবে ঘোষণা করা ঠিক হবে না।

## 6. Loading, error ও success state

API call-এর জন্য সাধারণত তিনটি state দরকার:

- `loading`: request চলছে কি না।
- `error`: request ব্যর্থ হয়েছে কি না।
- `data`: সফলভাবে পাওয়া data।

এই তিনটি state অনেক component-এ বারবার লিখতে হয়। তাই এবার একটি generic custom hook তৈরি করব।

# Part 3 — Generic Custom Hook: `useFetch<T>`

## 7. Hook তৈরি

`src/hooks/useFetch.ts`

```

import { useEffect, useState } from "react";

interface FetchState<T> {
  data: T | null;
  loading: boolean;
  error: string | null;
}

export function useFetch<T>(
  url: string,
  parseData: (raw: unknown) => T
): FetchState<T> {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();

    async function load() {
      setLoading(true);
      setError(null);

      try {
        const response = await fetch(url, {
          signal: controller.signal,
        });

        if (!response.ok) {
          throw new Error(`HTTP error: ${response.status}`);
        }

        const raw: unknown = await response.json();
        const parsed = parseData(raw);

        if (!controller.signal.aborted) {
          setData(parsed);
        }
      } catch (err: unknown) {
        if (err instanceof Error && err.name === "AbortError") {
          return;
        }

        if (!controller.signal.aborted) {
          setError(
            err instanceof Error ? err.message : "Unknown error"
          );
        }
      } finally {
        if (!controller.signal.aborted) {
          setLoading(false);
        }
      }
    }

    void load();

    return () => controller.abort();
  }, [url, parseData]);

  return { data, loading, error };
}

```

### এই hook কীভাবে কাজ করে?

- `<T>` বলে দেয় data-এর type component ব্যবহার করার সময় নির্ধারণ করা যাবে।
- `parseData` raw API data যাচাই করে নির্দিষ্ট type-এ রূপান্তর করবে।
- `AbortController` পুরোনো request cancel করতে সাহায্য করে।
- `FetchState<T>` hook-এর return type নির্দিষ্ট করে।

গুরুত্বপূর্ণ: `parseData`-কে component-এর ভেতরে প্রতিবার নতুন function হিসেবে তৈরি করলে effect বারবার চলতে পারে। তাই parser-টি component-এর বাইরে define করব, অথবা `useCallback` ব্যবহার করব।

## 8. Hook ব্যবহার করে Product list

`src/utils/parseProducts.ts`

```
import type { Product } from "../types/product";

export function parseProducts(raw: unknown): Product[] {
  if (!Array.isArray(raw)) {
    throw new Error("Expected an array of products");
  }

  return raw.map((item: unknown) => {
    if (
      typeof item !== "object" ||
      item === null ||
      !("id" in item) ||
      !("name" in item) ||
      !("price" in item) ||
      !("stock" in item) ||
      typeof item.id !== "number" ||
      typeof item.name !== "string" ||
      typeof item.price !== "number" ||
      typeof item.stock !== "number"
    ) {
      throw new Error("Invalid product data");
    }

    return {
      id: item.id,
      name: item.name,
      price: item.price,
      stock: item.stock,
    };
  });
}
```

`src/components/ProductList.tsx`

```

import { useFetch } from "../hooks/useFetch";
import { parseProducts } from "../utils/parseProducts";
import GenericList from "./GenericList";

function ProductList() {
  const { data, loading, error } = useFetch(
    "/api/products/",
    parseProducts
  );

  if (loading) return <p>Loading products...</p>;

  if (error) {
    return <p role="alert">Error: {error}</p>;
  }

  if (!data || data.length === 0) {
    return <p>No products found.</p>;
  }

  return (
    <GenericList
      items={data}
      getKey={(product) => product.id}
      renderItem={(product) => (
        <div>
          <strong>{product.name}</strong>
          <p>Price: ৳{product.price}</p>
          <p>Stock: {product.stock}</p>
        </div>
      )}
    />
  );
}

export default ProductList;

```

এখানে `/api/products/`-কে তোমার backend API URL দিয়ে পরিবর্তন করবে। যদি Django/DRF backend আলাদা port-এ চলে, তাহলে base URL বা Vite proxy configuration লাগতে পারে।

এই design-এ একই `useFetch<T>` hook অন্য data type-এর জন্যও ব্যবহার করা যায়—যেমন `User[]`, `Order[]`। শুধু সঠিক parser দিতে হবে।

# Part 4 — Generic DataTable Component

এবার lesson-এর সবচেয়ে গুরুত্বপূর্ণ অংশ। আমরা এমন একটি table তৈরি করব, যেখানে `Product` এবং `User`—দুটো ধরনের data দেখানো যাবে। Table component জানবে না নির্দিষ্ট data-তে কোন কোন property আছে; parent component column configuration দিয়ে তা নির্ধারণ করবে।

## 9. DataTable-এর types তৈরি

`src/components/DataTable.tsx`

```

import type { ReactNode } from "react";

export interface Column<T> {
  key: string;
  header: string;
  render: (item: T) => ReactNode;
}

interface DataTableProps<T> {
  data: T[];
  columns: Column<T>[];
  getRowKey: (item: T) => string | number;
  emptyMessage?: string;
}

function DataTable<T>({
  data,
  columns,
  getRowKey,
  emptyMessage = "No records found",
}: DataTableProps<T>) {
  return (
    <div style={{ overflowX: "auto" }}>
      <table>
        <thead>
          <tr>
            {columns.map((column) => (
              <th key={column.key} scope="col">
                {column.header}
              </th>
            ))}
          </tr>
        </thead>

        <tbody>
          {data.length === 0 ? (
            <tr>
              <td colSpan={Math.max(columns.length, 1)}>
                {emptyMessage}
              </td>
            </tr>
          ) : (
            data.map((item) => (
              <tr key={getRowKey(item)}>
                {columns.map((column) => (
                  <td key={column.key}>
                    {column.render(item)}
                  </td>
                ))}
              </tr>
            ))
          )}
        </tbody>
      </table>
    </div>
  );
}

export default DataTable;

```

### কেন `Column<T>` ব্যবহার করছি?

প্রতিটি column-এর `render` function একই data type-এর item গ্রহণ করবে। যেমন `Column<Product>`-এ `render` function একটি `Product` পাবে, আর `Column<User>`-এ একটি `User` পাবে।

`key` এখানে column-এর একটি unique identifier। এটি `Product`-এর field name-এর সঙ্গে একই হতে বাধ্য নয়, কারণ আমরা প্রতিটি cell-এর content `render` function দিয়ে নির্ধারণ করছি।

## 10. Product table তৈরি

`src/components/ProductTable.tsx`

```
import DataTable from "./DataTable";
import type { Column } from "./DataTable";
import type { Product } from "../types/product";

interface ProductTableProps {
  products: Product[];
}

const productColumns: Column<Product>[] = [
  {
    key: "name",
    header: "Product Name",
    render: (product) => product.name,
  },
  {
    key: "price",
    header: "Price",
    render: (product) => `৳${product.price}`,
  },
  {
    key: "stock",
    header: "Stock",
    render: (product) => product.stock,
  },
  {
    key: "status",
    header: "Status",
    render: (product) =>
      product.stock > 0 ? "Available" : "Out of stock",
  },
];

function ProductTable({ products }: ProductTableProps) {
  return (
    <DataTable
      data={products}
      columns={productColumns}
      getRowKey={(product) => product.id}
      emptyMessage="No products available"
    />
  );
}

export default ProductTable;
```

## 11. একই table-এ User দেখানো

```
import DataTable from "./DataTable";
import type { Column } from "./DataTable";
import type { User } from "../types/user";

interface UserTableProps {
  users: User[];
}

const userColumns: Column<User>[] = [
  {
    key: "name",
    header: "Name",
    render: (user) => user.name,
  },
  {
    key: "email",
    header: "Email",
    render: (user) => user.email,
  },
];

function UserTable({ users }: UserTableProps) {
  return (
    <DataTable
      data={users}
      columns={userColumns}
      getRowKey={(user) => user.id}
    />
  );
}

export default UserTable;
```

একই `DataTable` component ব্যবহার করেই দুই ধরনের table তৈরি হয়ে গেল। এটি admin dashboard, ecommerce management system এবং CRM-এর মতো application-এ বিশেষভাবে কাজে লাগে।

## 12. Search যুক্ত করা

Reusable table-এর বাইরে search state রাখলে table component-এর দায়িত্ব পরিষ্কার থাকে।

`src/components/ProductManagement.tsx`

```
import { useState } from "react";
import ProductTable from "./ProductTable";
import type { Product } from "../types/product";

interface ProductManagementProps {
  products: Product[];
}

function ProductManagement({
  products,
}: ProductManagementProps) {
  const [search, setSearch] = useState("");

  const filteredProducts = products.filter((product) =>
    product.name.toLowerCase().includes(search.toLowerCase())
  );

  return (
    <section>
      <h2>Product Management</h2>

      <input
        value={search}
        onChange={(event) => setSearch(event.target.value)}
        placeholder="Search products..."
        aria-label="Search products"
      />

      <ProductTable products={filteredProducts} />
    </section>
  );
}

export default ProductManagement;
```

এখানে `filteredProducts` derived data—তাই আলাদা `useEffect` দিয়ে সেটি update করার প্রয়োজন নেই।

# Part 5 — Complete project structure

এখন পর্যন্ত তৈরি করা code-গুলো একসঙ্গে রাখলে structure হবে:

```
src/
├── components/
│   ├── GenericList.tsx
│   ├── DataTable.tsx
│   ├── ProductTable.tsx
│   ├── UserTable.tsx
│   ├── ProductList.tsx
│   └── ProductManagement.tsx
├── hooks/
│   └── useFetch.ts
├── services/
│   └── productApi.ts
├── types/
│   ├── api.ts
│   ├── product.ts
│   └── user.ts
├── utils/
│   └── parseProducts.ts
├── App.tsx
└── main.tsx
```

`App.tsx`-এ demo data দিয়ে table পরীক্ষা করতে পারো:

```
import ProductManagement from "./components/ProductManagement";
import type { Product } from "./types/product";

const products: Product[] = [
  { id: 1, name: "Keyboard", price: 1200, stock: 10 },
  { id: 2, name: "Mouse", price: 700, stock: 0 },
  { id: 3, name: "Monitor", price: 15000, stock: 5 },
];

function App() {
  return (
    <main>
      <h1>Admin Dashboard</h1>
      <ProductManagement products={products} />
    </main>
  );
}

export default App;
```

এটি local demo data ব্যবহার করবে। API-connected version পরীক্ষা করতে `ProductList` ব্যবহার করবে এবং তোমার backend-এ `/api/products/` endpoint থাকতে হবে।

## 13. Advanced concepts — কখন কোনটি ব্যবহার করবে?

| Concept                           | বাস্তব ব্যবহার                                |
| --------------------------------- | --------------------------------------------- |
| `T`                               | Generic component বা function-এর data type    |
| `ApiResponse<T>`                  | বিভিন্ন API response-এর shared structure      |
| `Column<T>`                       | Type-safe table column configuration          |
| `unknown`                         | API থেকে আসা যাচাই না করা data                |
| Type predicate `value is Product` | Runtime validation-এর পর type narrowing       |
| `Promise<T>`                      | Async function-এর return type                 |
| `useFetch<T>`                     | একাধিক data type-এর জন্য reusable fetch logic |

আরও কিছু production consideration:

- API-এর shape পরিবর্তিত হলে runtime validation-ও সেই অনুযায়ী update করতে হবে।
- একই generic component সব UI requirement-এর জন্য উপযুক্ত নয়; অতিরিক্ত conditional prop জমলে নির্দিষ্ট component তৈরি করা ভালো।
- Pagination, sorting এবং server-side search বড় dataset-এর ক্ষেত্রে backend-এ করা বেশি কার্যকর।
- `useFetch`-এর dependency এবং request cancellation সঠিকভাবে পরিচালনা করতে হবে। দ্রুত URL পরিবর্তন হলে পুরোনো request cancel করা গুরুত্বপূর্ণ।
- Next.js App Router-এ hook-ভিত্তিক component Client Component হবে; সম্ভব হলে server থেকে data fetch করে client-এ প্রয়োজনীয় data পাঠানোর কথাও বিবেচনা করবে।

## 14. Practice checklist

Lesson 4 — Practice

## 0/7

একই GenericList দিয়ে Product এবং User দেখাও।

ApiResponse\<T> দিয়ে Product ও User response type তৈরি করো।

useFetch\<T>-এ একটি User API যুক্ত করো।

DataTable-এ নতুন Category column যোগ করো।

Search-এর সঙ্গে stock filter যোগ করো।

একটি loading এবং error UI তৈরি করো।

TypeScript error ছাড়া project build করো।

## 15. Quiz

1\. \`DataTable\<T>\`-এর প্রধান সুবিধা কী?

শুধু Product দেখায়

বিভিন্ন data type-এর জন্য একই table logic ব্যবহার করে

API নিজে তৈরি করে

2\. \`unknown\` API data নিয়ে সঠিক পদ্ধতি কোনটি?

সরাসরি Product ধরে নেওয়া

ব্যবহারের আগে runtime validation করা

সব field-এ any ব্যবহার করা

3\. \`Column\<Product>\`-এর render function কী পায়?

Product item

User item

শুধু string

4\. \`ApiResponse\<T>\`-এ T কী?

শুধু string

একটি generic type parameter

React event

Check Answers

## এরপর Lesson 5

Lesson 5 — React + TypeScript Practical Project: Complete Product Management Dashboard

শেষ lesson-এ আমরা সবকিছু একত্রে ব্যবহার করব:

- Product CRUD UI
- Generic DataTable
- Typed API integration
- Form validation
- Search, filter ও pagination
- Reusable hooks
- Component ও service architecture

এর মাধ্যমে তুমি শুধু TypeScript syntax নয়, বাস্তব React application-এ TypeScript কীভাবে design করতে হয়, সেটিও অনুশীলন করবে।

----
# Lesson 5 — React + TypeScript Practical Project

## Complete Product Management Dashboard

এই lesson-এ আমরা আগের চারটি lesson-এর TypeScript ও React knowledge ব্যবহার করে একটি বাস্তবধর্মী Product Management Dashboard তৈরি করব।

তুমি যেহেতু React এবং Next.js-এর জন্য TypeScript শিখছ, তাই শুধু syntax শেখার পরিবর্তে আমরা component, type, hook, validation এবং service layer আলাদা করে একটি maintainable application তৈরি করব।

## ১. Project-এ কী কী থাকবে?

Product CRUD

Product তৈরি, দেখা, Edit এবং Delete

Generic DataTable

একটি reusable table দিয়ে বিভিন্ন ধরনের data দেখানো

Search, Filter ও Pagination

নাম দিয়ে খোঁজা, category filter এবং page পরিবর্তন

Type-safe Form Validation

সঠিক type, required field, price ও stock validation

API ও Service Architecture

API response, error handling এবং backend সংযোগের প্রস্তুতি

প্রথমে আমরা local state ব্যবহার করে সম্পূর্ণ CRUD application চালাব। এরপর একই architecture-এ Django REST Framework API সংযোগ করার পদ্ধতি দেখব। Local version-এর data refresh দিলে reset হতে পারে—বাস্তব database-এ save করার জন্য API প্রয়োজন।

## ২. Project setup

টার্মিনালে চালাও:

```
npm create vite@latest product-dashboard -- --template react-ts
cd product-dashboard
npm install
npm run dev
```

এবার `src` folder-এ নিচের structure তৈরি করো।

```
src/
├── components/
│   ├── DataTable.tsx
│   ├── ProductForm.tsx
│   ├── ProductManagement.tsx
│   └── Pagination.tsx
├── hooks/
│   └── useProducts.ts
├── services/
│   └── productService.ts
├── types/
│   └── product.ts
├── utils/
│   └── validateProduct.ts
├── App.tsx
├── main.tsx
└── index.css
```

এখানে প্রতিটি folder-এর দায়িত্ব আলাদা:

| Folder        | দায়িত্ব                                 |
| ------------- | --------------------------------------- |
| `types/`      | TypeScript type ও interface             |
| `components/` | UI component                            |
| `hooks/`      | Reusable state ও business logic         |
| `services/`   | Data access ও API communication         |
| `utils/`      | Validation-এর মতো pure utility function |

## ৩. Product-এর Type তৈরি করো

`src/types/product.ts`

```
export interface Product {
  id: number;
  name: string;
  price: number;
  stock: number;
  category: string;
}

export type ProductFormValues = Omit<Product, "id">;

export interface ProductFormErrors {
  name?: string;
  price?: string;
  stock?: string;
  category?: string;
}
```

### এখানে কী শিখলে?

- `Product` হলো একটি product object-এর structure।
- `Omit<Product, "id">` মানে `Product` থেকে `id` বাদ দিয়ে বাকি property নেওয়া।
- নতুন product তৈরি করার সময় frontend-এ `id` দিতে হবে না—আমাদের local demo-তে hook নিজে ID তৈরি করবে।
- `ProductFormErrors`-এর প্রতিটি property optional, কারণ সব field-এ error থাকবে না।

উদাহরণ:

```
const product: Product = {
  id: 1,
  name: "Keyboard",
  price: 1200,
  stock: 10,
  category: "Electronics",
};

const newProduct: ProductFormValues = {
  name: "Mouse",
  price: 600,
  stock: 15,
  category: "Electronics",
};
```

## ৪. Form validation তৈরি করো

`src/utils/validateProduct.ts`

```
import type {
  ProductFormValues,
  ProductFormErrors,
} from "../types/product";

export function validateProduct(
  values: ProductFormValues,
): ProductFormErrors {
  const errors: ProductFormErrors = {};

  if (!values.name.trim()) {
    errors.name = "Product name is required";
  } else if (values.name.trim().length < 2) {
    errors.name = "Name must be at least 2 characters";
  }

  if (!Number.isFinite(values.price) || values.price <= 0) {
    errors.price = "Price must be greater than 0";
  }

  if (
    !Number.isInteger(values.stock) ||
    values.stock < 0
  ) {
    errors.stock = "Stock must be a non-negative integer";
  }

  if (!values.category.trim()) {
    errors.category = "Please select a category";
  }

  return errors;
}
```

গুরুত্বপূর্ণ: `ProductFormErrors` ব্যবহার করার কারণে TypeScript আমাদের ভুল property ব্যবহার করতে বাধা দেয়। তবে type checking একা user input validate করে না; সে জন্য `validateProduct()` চালাতে হচ্ছে।

## ৫. Service layer তৈরি করো

`src/services/productService.ts`

```
import type { Product } from "../types/product";

export const initialProducts: Product[] = [
  {
    id: 1,
    name: "Mechanical Keyboard",
    price: 2500,
    stock: 12,
    category: "Electronics",
  },
  {
    id: 2,
    name: "Wireless Mouse",
    price: 950,
    stock: 25,
    category: "Electronics",
  },
  {
    id: 3,
    name: "Office Chair",
    price: 6500,
    stock: 5,
    category: "Furniture",
  },
  {
    id: 4,
    name: "Notebook",
    price: 120,
    stock: 50,
    category: "Stationery",
  },
  {
    id: 5,
    name: "USB-C Hub",
    price: 1800,
    stock: 8,
    category: "Electronics",
  },
  {
    id: 6,
    name: "Study Desk",
    price: 4200,
    stock: 7,
    category: "Furniture",
  },
  {
    id: 7,
    name: "Pen Set",
    price: 200,
    stock: 30,
    category: "Stationery",
  },
];
```

এই পর্যায়ে service file-টি demo data সরবরাহ করছে। পরের API section-এ আমরা একই layer-এ HTTP request যোগ করব, যাতে component-কে সরাসরি `fetch()` নিয়ে কাজ করতে না হয়।

## ৬. Reusable `useProducts` hook

`src/hooks/useProducts.ts`

```
import { useState } from "react";
import type {
  Product,
  ProductFormValues,
} from "../types/product";
import { initialProducts } from "../services/productService";

export function useProducts() {
  const [products, setProducts] =
    useState<Product[]>(initialProducts);

  function addProduct(values: ProductFormValues): void {
    const newProduct: Product = {
      id: Date.now(),
      ...values,
    };

    setProducts((current) => [
      newProduct,
      ...current,
    ]);
  }

  function updateProduct(
    id: number,
    values: ProductFormValues,
  ): void {
    setProducts((current) =>
      current.map((product) =>
        product.id === id
          ? { ...product, ...values }
          : product,
      ),
    );
  }

  function deleteProduct(id: number): void {
    setProducts((current) =>
      current.filter((product) => product.id !== id),
    );
  }

  return {
    products,
    addProduct,
    updateProduct,
    deleteProduct,
  };
}
```

### এই hook-এর logic বুঝে নাও

Create

নতুন product-কে array-এর শুরুতে যোগ করে।

Update

যে product-এর ID মেলে, শুধু সেটির তথ্য বদলায়।

Delete

নির্দিষ্ট ID-র product বাদ দিয়ে নতুন array তৈরি করে।

এখানে `setProducts((current) => ...)` ব্যবহার করেছি, কারণ state-এর আগের মানের ওপর নির্ভর করে নতুন state তৈরি হচ্ছে।

`Date.now()` শুধু demo ID। Production application-এ ID backend/database থেকে আসা উচিত।

## ৭. Generic DataTable তৈরি করো

`src/components/DataTable.tsx`

```
import type { ReactNode } from "react";

export interface Column<T> {
  key: string;
  header: string;
  render: (item: T) => ReactNode;
}

interface DataTableProps<T> {
  data: T[];
  columns: Column<T>[];
  getRowKey: (item: T) => string | number;
  emptyMessage?: string;
}

export default function DataTable<T>({
  data,
  columns,
  getRowKey,
  emptyMessage = "No records found.",
}: DataTableProps<T>) {
  return (
    <div className="table-wrapper">
      <table className="data-table">
        <thead>
          <tr>
            {columns.map((column) => (
              <th key={column.key}>{column.header}</th>
            ))}
          </tr>
        </thead>

        <tbody>
          {data.length === 0 ? (
            <tr>
              <td colSpan={columns.length} className="empty">
                {emptyMessage}
              </td>
            </tr>
          ) : (
            data.map((item) => (
              <tr key={getRowKey(item)}>
                {columns.map((column) => (
                  <td key={column.key}>
                    {column.render(item)}
                  </td>
                ))}
              </tr>
            ))
          )}
        </tbody>
      </table>
    </div>
  );
}
```

### `T` কেন ব্যবহার করছি?

`T` হলো generic type parameter। অর্থাৎ table-টি আগে থেকে শুধু `Product`-এর জন্য তৈরি নয়।

```
const productColumns: Column<Product>[] = [
  {
    key: "name",
    header: "Product",
    render: (product) => product.name,
  },
];
```

পরে `Column<User>[]` ব্যবহার করেও একই `DataTable` চালানো যাবে। TypeScript `render` callback-এ স্বয়ংক্রিয়ভাবে সঠিক item type বুঝবে।

## ৮. Product form তৈরি করো

`src/components/ProductForm.tsx`

```
import { useState } from "react";
import type {
  ChangeEvent,
  FormEvent,
} from "react";

import type {
  Product,
  ProductFormValues,
  ProductFormErrors,
} from "../types/product";

import { validateProduct } from "../utils/validateProduct";

interface ProductFormProps {
  initialProduct?: Product;
  onSubmit: (values: ProductFormValues) => void;
  onCancel: () => void;
}

const emptyValues: ProductFormValues = {
  name: "",
  price: 0,
  stock: 0,
  category: "",
};

export default function ProductForm({
  initialProduct,
  onSubmit,
  onCancel,
}: ProductFormProps) {
  const [values, setValues] = useState<ProductFormValues>(
    () =>
      initialProduct
        ? {
            name: initialProduct.name,
            price: initialProduct.price,
            stock: initialProduct.stock,
            category: initialProduct.category,
          }
        : { ...emptyValues },
  );

  const [errors, setErrors] = useState<ProductFormErrors>({});

  function handleChange(
    event: ChangeEvent<HTMLInputElement | HTMLSelectElement>,
  ) {
    const { name, value } = event.target;

    setValues((current) => {
      if (name === "price" || name === "stock") {
        return {
          ...current,
          [name]: value === "" ? 0 : Number(value),
        };
      }

      if (name === "name" || name === "category") {
        return {
          ...current,
          [name]: value,
        };
      }

      return current;
    });
  }

  function handleSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();

    const nextErrors = validateProduct(values);
    setErrors(nextErrors);

    if (Object.keys(nextErrors).length > 0) {
      return;
    }

    onSubmit({
      ...values,
      name: values.name.trim(),
      category: values.category.trim(),
    });
  }

  return (
    <form className="product-form" onSubmit={handleSubmit}>
      <h2>{initialProduct ? "Edit Product" : "Add Product"}</h2>

      <label htmlFor="name">Product name</label>
      <input
        id="name"
        name="name"
        value={values.name}
        onChange={handleChange}
        placeholder="e.g. Wireless Mouse"
      />
      {errors.name && <p className="field-error">{errors.name}</p>}

      <label htmlFor="price">Price (৳)</label>
      <input
        id="price"
        name="price"
        type="number"
        min="0"
        step="0.01"
        value={values.price}
        onChange={handleChange}
      />
      {errors.price && <p className="field-error">{errors.price}</p>}

      <label htmlFor="stock">Stock</label>
      <input
        id="stock"
        name="stock"
        type="number"
        min="0"
        step="1"
        value={values.stock}
        onChange={handleChange}
      />
      {errors.stock && <p className="field-error">{errors.stock}</p>}

      <label htmlFor="category">Category</label>
      <select
        id="category"
        name="category"
        value={values.category}
        onChange={handleChange}
      >
        <option value="">Select category</option>
        <option value="Electronics">Electronics</option>
        <option value="Furniture">Furniture</option>
        <option value="Stationery">Stationery</option>
      </select>
      {errors.category && (
        <p className="field-error">{errors.category}</p>
      )}

      <div className="form-actions">
        <button type="submit" className="primary-button">
          {initialProduct ? "Save Changes" : "Create Product"}
        </button>

        <button type="button" onClick={onCancel} className="secondary-button">
          Cancel
        </button>
      </div>
    </form>
  );
}
```

এখানে TypeScript-এর গুরুত্বপূর্ণ বিষয়: HTML input-এর `value` সাধারণত string হয়। তাই `price` ও `stock`-কে state-এ রাখার সময় `Number(value)` দিয়ে number-এ রূপান্তর করছি। খালি input-কে এই demo-তে `0` হিসেবে রাখা হচ্ছে, ফলে validation submit-এর সময় সেটি reject করবে।

আরেকটি বিষয়: `useState`-এর initializer কেবল component mount হওয়ার সময় চলে। তাই Edit-এর জন্য form component-কে আলাদা `key` দিয়ে mount করব, যেন এক product থেকে অন্য product edit করলে আগের form value থেকে না যায়।

## ৯. Pagination component তৈরি করো

`src/components/Pagination.tsx`

```
interface PaginationProps {
  currentPage: number;
  totalPages: number;
  onPageChange: (page: number) => void;
}

export default function Pagination({
  currentPage,
  totalPages,
  onPageChange,
}: PaginationProps) {
  if (totalPages <= 1) return null;

  return (
    <div className="pagination">
      <button
        type="button"
        disabled={currentPage === 1}
        onClick={() => onPageChange(currentPage - 1)}
      >
        Previous
      </button>

      <span>
        Page {currentPage} of {totalPages}
      </span>

      <button
        type="button"
        disabled={currentPage === totalPages}
        onClick={() => onPageChange(currentPage + 1)}
      >
        Next
      </button>
    </div>
  );
}
```

এখানে `currentPage` এবং `totalPages` হলো `number`, আর `onPageChange` হলো একটি callback যা `number` গ্রহণ করে।

## ১০. Dashboard-এর মূল component

`src/components/ProductManagement.tsx`

```
import { useState } from "react";
import type { Column } from "./DataTable";

import DataTable from "./DataTable";
import ProductForm from "./ProductForm";
import Pagination from "./Pagination";
import { useProducts } from "../hooks/useProducts";

import type {
  Product,
  ProductFormValues,
} from "../types/product";

const PAGE_SIZE = 5;

export default function ProductManagement() {
  const {
    products,
    addProduct,
    updateProduct,
    deleteProduct,
  } = useProducts();

  const [search, setSearch] = useState("");
  const [category, setCategory] = useState("All");
  const [currentPage, setCurrentPage] = useState(1);
  const [showForm, setShowForm] = useState(false);
  const [editingProduct, setEditingProduct] =
    useState<Product | null>(null);

  // Search এবং category filter
  const filteredProducts = products.filter((product) => {
    const matchesSearch = product.name
      .toLowerCase()
      .includes(search.trim().toLowerCase());

    const matchesCategory =
      category === "All" || product.category === category;

    return matchesSearch && matchesCategory;
  });

  // Pagination
  const totalPages = Math.ceil(
    filteredProducts.length / PAGE_SIZE,
  );

  const safePage =
    totalPages === 0
      ? 1
      : Math.min(currentPage, totalPages);

  const startIndex = (safePage - 1) * PAGE_SIZE;

  const visibleProducts = filteredProducts.slice(
    startIndex,
    startIndex + PAGE_SIZE,
  );

  function openCreateForm() {
    setEditingProduct(null);
    setShowForm(true);
  }

  function openEditForm(product: Product) {
    setEditingProduct(product);
    setShowForm(true);
  }

  function closeForm() {
    setShowForm(false);
    setEditingProduct(null);
  }

  function handleSubmit(values: ProductFormValues) {
    if (editingProduct) {
      updateProduct(editingProduct.id, values);
    } else {
      addProduct(values);
    }

    closeForm();
    setCurrentPage(1);
  }

  function handleDelete(product: Product) {
    const confirmed = window.confirm(
      `Delete "${product.name}"?`,
    );

    if (confirmed) {
      deleteProduct(product.id);
    }
  }

  const columns: Column<Product>[] = [
    {
      key: "name",
      header: "Product",
      render: (product) => (
        <strong>{product.name}</strong>
      ),
    },
    {
      key: "category",
      header: "Category",
      render: (product) => product.category,
    },
    {
      key: "price",
      header: "Price",
      render: (product) => `৳${product.price.toLocaleString()}`,
    },
    {
      key: "stock",
      header: "Stock",
      render: (product) => (
        <span className={product.stock <= 5 ? "low-stock" : ""}>
          {product.stock}
        </span>
      ),
    },
    {
      key: "actions",
      header: "Actions",
      render: (product) => (
        <div className="table-actions">
          <button
            type="button"
            className="edit-button"
            onClick={() => openEditForm(product)}
          >
            Edit
          </button>

          <button
            type="button"
            className="delete-button"
            onClick={() => handleDelete(product)}
          >
            Delete
          </button>
        </div>
      ),
    },
  ];

  const totalValue = products.reduce(
    (total, product) =>
      total + product.price * product.stock,
    0,
  );

  return (
    <main className="dashboard">
      <header className="dashboard-header">
        <div>
          <p className="eyebrow">INVENTORY MANAGEMENT</p>
          <h1>Product Dashboard</h1>
          <p className="muted">
            Manage your products, prices and inventory.
          </p>
        </div>

        <button
          type="button"
          className="primary-button"
          onClick={openCreateForm}
        >
          + Add Product
        </button>
      </header>

      <section className="stats-grid">
        <article className="stat-card">
          <span>Total Products</span>
          <strong>{products.length}</strong>
        </article>

        <article className="stat-card">
          <span>Total Units in Stock</span>
          <strong>
            {products.reduce(
              (total, product) => total + product.stock,
              0,
            )}
          </strong>
        </article>

        <article className="stat-card">
          <span>Inventory Value</span>
          <strong>৳{totalValue.toLocaleString()}</strong>
        </article>
      </section>

      {showForm && (
        <section className="form-panel">
          <ProductForm
            key={editingProduct?.id ?? "new-product"}
            initialProduct={editingProduct ?? undefined}
            onSubmit={handleSubmit}
            onCancel={closeForm}
          />
        </section>
      )}

      <section className="products-panel">
        <div className="panel-heading">
          <div>
            <h2>Products</h2>
            <p className="muted">
              {filteredProducts.length} matching products
            </p>
          </div>
        </div>

        <div className="filters">
          <input
            aria-label="Search products"
            placeholder="Search product name..."
            value={search}
            onChange={(event) => {
              setSearch(event.target.value);
              setCurrentPage(1);
            }}
          />

          <select
            aria-label="Filter by category"
            value={category}
            onChange={(event) => {
              setCategory(event.target.value);
              setCurrentPage(1);
            }}
          >
            <option value="All">All categories</option>
            <option value="Electronics">Electronics</option>
            <option value="Furniture">Furniture</option>
            <option value="Stationery">Stationery</option>
          </select>
        </div>

        <DataTable<Product>
          data={visibleProducts}
          columns={columns}
          getRowKey={(product) => product.id}
          emptyMessage="No products match your search."
        />

        <Pagination
          currentPage={safePage}
          totalPages={totalPages}
          onPageChange={setCurrentPage}
        />
      </section>
    </main>
  );
}
```

### এই component-এ কোন logic কোথায়?

| Logic              | কী কাজ করে                             |
| ------------------ | -------------------------------------- |
| `useProducts()`    | CRUD state পরিচালনা করে                |
| `filteredProducts` | Search ও category filter করে           |
| `visibleProducts`  | বর্তমান page-এর product বেছে নেয়       |
| `columns`          | Generic table-এর column definition     |
| `handleSubmit()`   | Create এবং Edit-এর মধ্যে সিদ্ধান্ত নেয় |
| `handleDelete()`   | Delete করার আগে confirmation নেয়       |
| `totalValue`       | সব product-এর price × stock যোগ করে    |

এখানে একটি গুরুত্বপূর্ণ React principle ব্যবহার করেছি: derived data-এর জন্য আলাদা state বা `useEffect` প্রয়োজন নেই। `filteredProducts`, `visibleProducts` ও `totalValue` মূল state থেকে সরাসরি হিসাব করা হচ্ছে।

## ১১. App component

`src/App.tsx`

```
import ProductManagement from "./components/ProductManagement";

export default function App() {
  return <ProductManagement />;
}
```

## ১২. Dashboard-এর CSS

`src/index.css` ফাইলের আগের content সরিয়ে এটি বসাও।

```
:root {
  font-family: Inter, system-ui, -apple-system, sans-serif;
  color: #172033;
  background: #f4f6fa;
  font-synthesis: none;
  text-rendering: optimizeLegibility;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-width: 320px;
}

button,
input,
select {
  font: inherit;
}

button {
  cursor: pointer;
}

button:disabled {
  cursor: not-allowed;
  opacity: 0.45;
}

.dashboard {
  max-width: 1200px;
  margin: 0 auto;
  padding: 36px 24px;
}

.dashboard-header,
.panel-heading {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
}

.dashboard-header {
  margin-bottom: 28px;
}

h1,
h2,
p {
  margin-top: 0;
}

h1 {
  margin-bottom: 8px;
  font-size: clamp(28px, 4vw, 38px);
}

h2 {
  margin-bottom: 8px;
}

.eyebrow {
  margin-bottom: 8px;
  color: #5268ce;
  font-size: 12px;
  font-weight: 800;
  letter-spacing: 1.4px;
}

.muted {
  color: #6c7588;
  margin-bottom: 0;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 16px;
  margin-bottom: 24px;
}

.stat-card,
.products-panel,
.form-panel {
  background: white;
  border: 1px solid #e5e9f1;
  border-radius: 14px;
  padding: 22px;
  box-shadow: 0 4px 18px rgb(25 40 70 / 4%);
}

.stat-card {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.stat-card span {
  color: #687287;
  font-size: 14px;
}

.stat-card strong {
  font-size: 28px;
}

.primary-button,
.secondary-button,
.edit-button,
.delete-button,
.pagination button {
  border: 0;
  border-radius: 8px;
  padding: 10px 14px;
}

.primary-button {
  color: white;
  background: #4058ca;
  font-weight: 700;
}

.primary-button:hover {
  background: #3045ac;
}

.secondary-button,
.pagination button {
  color: #26324a;
  background: #edf0f6;
}

.form-panel {
  margin-bottom: 24px;
}

.product-form {
  display: grid;
  gap: 10px;
  max-width: 600px;
}

.product-form h2 {
  margin-bottom: 8px;
}

.product-form label {
  font-size: 14px;
  font-weight: 700;
}

.product-form input,
.product-form select,
.filters input,
.filters select {
  width: 100%;
  min-width: 0;
  border: 1px solid #dce1eb;
  border-radius: 8px;
  padding: 11px 12px;
  background: white;
  color: inherit;
}

.product-form input:focus,
.product-form select:focus,
.filters input:focus,
.filters select:focus {
  outline: 2px solid #a8b5ff;
  outline-offset: 1px;
}

.field-error {
  margin: -4px 0 4px;
  color: #c62828;
  font-size: 13px;
}

.form-actions,
.table-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 10px;
}

.products-panel {
  min-width: 0;
}

.filters {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 220px;
  gap: 12px;
  margin: 20px 0;
}

.table-wrapper {
  overflow-x: auto;
  width: 100%;
}

.data-table {
  width: 100%;
  border-collapse: collapse;
  text-align: left;
}

.data-table th,
.data-table td {
  padding: 14px 12px;
  border-bottom: 1px solid #edf0f5;
  white-space: nowrap;
}

.data-table th {
  color: #6c7588;
  font-size: 12px;
  text-transform: uppercase;
  letter-spacing: 0.6px;
}

.data-table tbody tr:hover {
  background: #fafbfe;
}

.empty {
  padding: 30px !important;
  color: #6c7588;
  text-align: center;
}

.edit-button {
  background: #edf0ff;
  color: #3048b5;
}

.delete-button {
  background: #fff0f0;
  color: #b42323;
}

.low-stock {
  color: #b42323;
  font-weight: 800;
}

.pagination {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  flex-wrap: wrap;
  gap: 16px;
  margin-top: 20px;
}

.pagination span {
  font-size: 14px;
  color: #586277;
}

@media (max-width: 700px) {
  .dashboard {
    padding: 20px 12px;
  }

  .dashboard-header {
    align-items: flex-start;
    flex-direction: column;
  }

  .stats-grid {
    grid-template-columns: 1fr;
  }

  .filters {
    grid-template-columns: 1fr;
  }

  .stat-card,
  .products-panel,
  .form-panel {
    padding: 16px;
  }
}
```

Vite-এর `src/main.tsx`-এ `index.css` import করা আছে কি না দেখো:

```
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App";
import "./index.css";

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

এবার চালাও:

```
npm run dev
```

## ১৩. Typed API integration — Django REST Framework-এর সঙ্গে

এখন পর্যন্ত CRUD local React state-এ চলছে। বাস্তব application-এ product database-এ save করতে হলে frontend-কে Django REST Framework API call করতে হবে।

আমরা API logic আলাদা `services/` folder-এ রাখব।

### ১৩.১ API response type

`src/types/api.ts`

```
export interface ApiError {
  detail?: string;
  message?: string;
}

export interface ApiResponse<T> {
  data: T;
  message?: string;
}
```

`ApiResponse<T>` একটি generic interface। `T` যদি `Product[]` হয়, তাহলে `data` হবে product array; আর `Product` হলে একটি product।

### ১৩.২ API service

`src/services/productApi.ts`

```
import type { Product, ProductFormValues } from "../types/product";

const API_URL = "http://127.0.0.1:8000/api/products/";

async function request<T>(
  url: string,
  options?: RequestInit,
): Promise<T> {
  const response = await fetch(url, {
    ...options,
    headers: {
      "Content-Type": "application/json",
      ...options?.headers,
    },
  });

  if (!response.ok) {
    const message = await response.text();
    throw new Error(
      message || `Request failed: ${response.status}`,
    );
  }

  // HTTP 204 হলে response body নেই
  if (response.status === 204) {
    return undefined as T;
  }

  // JSON-এর shape runtime-এ যাচাই না করে সরাসরি T দাবি করা নিরাপদ নয়।
  return (await response.json()) as T;
}

export function getProducts(): Promise<Product[]> {
  return request<Product[]>(API_URL);
}

export function createProduct(
  values: ProductFormValues,
): Promise<Product> {
  return request<Product>(API_URL, {
    method: "POST",
    body: JSON.stringify(values),
  });
}

export function updateProduct(
  id: number,
  values: ProductFormValues,
): Promise<Product> {
  return request<Product>(`${API_URL}${id}/`, {
    method: "PATCH",
    body: JSON.stringify(values),
  });
}

export function deleteProduct(id: number): Promise<void> {
  return request<void>(`${API_URL}${id}/`, {
    method: "DELETE",
  });
}
```

এই service ধরে নিচ্ছে তোমার DRF API এমন endpoint ব্যবহার করে:

```
GET     /api/products/
POST    /api/products/
PATCH   /api/products/1/
DELETE  /api/products/1/
```

তোমার backend-এর URL বা response format ভিন্ন হলে service-টি সেই অনুযায়ী পরিবর্তন করতে হবে। DRF pagination চালু থাকলে `GET` response সরাসরি array না হয়ে `{ "results": [...] }`-এর মতোও হতে পারে।

একটি গুরুত্বপূর্ণ TypeScript সীমাবদ্ধতা: `request<Product[]>()` লিখলে TypeScript JSON-এর প্রকৃত structure যাচাই করে না। `as T` শুধু compile-time-এ type দাবি করে। Production-এ `unknown` data runtime validation করে নেওয়া উচিত। একইভাবে, authentication, CSRF/CORS এবং server-side validation backend-এ সঠিকভাবে configure করতে হবে।

### ১৩.৩ Local state থেকে API-তে যাওয়ার সময় কী বদলাবে?

বর্তমান `useProducts()` hook-এ:

```
setProducts((current) => [
  { id: Date.now(), ...values },
  ...current,
]);
```

এটি শুধু browser-এর React state বদলায়। API version-এ server-এ request পাঠিয়ে সফল response পাওয়ার পরে state update করতে হবে:

```
import { createProduct } from "../services/productApi";
import type { ProductFormValues } from "../types/product";

async function handleCreate(values: ProductFormValues) {
  try {
    const savedProduct = await createProduct(values);

    setProducts((current) => [
      savedProduct,
      ...current,
    ]);
  } catch (error: unknown) {
    const message =
      error instanceof Error
        ? error.message
        : "Unable to create product";

    console.error(message);
  }
}
```

এই snippet-টি API-ভিত্তিক version-এর উদাহরণ; এটি বর্তমান `ProductManagement` component-এর সরাসরি drop-in replacement নয়। API-তে সম্পূর্ণভাবে পরিবর্তন করতে হলে `GET` দিয়ে initial data load, `PATCH`/`DELETE`-এর response handling, loading/error state এবং তোমার backend-এর authentication ব্যবস্থা একসঙ্গে যুক্ত করতে হবে।

## ১৪. Project test checklist

### Completion checklist

0/11

Dashboard চালু হয় এবং sample product দেখা যায়

নতুন product তৈরি করা যায়

Product edit করলে শুধু সেই product-এর তথ্য বদলায়

Delete করার আগে confirmation আসে

Search করলে নাম অনুযায়ী result পরিবর্তন হয়

Category filter সঠিকভাবে কাজ করে

Next/Previous দিয়ে pagination কাজ করে

খালি name বা invalid price দিলে validation error আসে

Stock negative বা fractional হলে validation error আসে

ছোট screen-এ table horizontal scroll করা যায়

npm run build সফল হয়

শেষে build পরীক্ষা করো:

```
npm run build
```

এতে TypeScript ও production build-এর অনেক compile-time সমস্যা ধরা পড়বে। তবে build সফল হলেই runtime behavior বা API response সঠিক—এমন নিশ্চয়তা পাওয়া যায় না।

## ১৫. Lesson 5-এর পর তোমার শেখার ফলাফল

এই project শেষ করলে তুমি অনুশীলন করবে:

- `interface`, `type`, `Omit`, generic function ও generic component।
- `useState`, typed event handler এবং callback props।
- reusable custom hook দিয়ে CRUD state পরিচালনা।
- derived data দিয়ে search, filter ও pagination।
- typed form validation এবং service layer।
- `Promise<T>`, `async/await`, `unknown` error handling ও API integration-এর ভিত্তি।

পরবর্তী practical upgrade: local state-কে তোমার Django REST Framework backend-এর সঙ্গে সম্পূর্ণভাবে যুক্ত করা—loading spinner, API error display, server-side pagination, এবং create/update/delete request সফল হওয়ার পর data refresh-সহ। এটাই তোমার frontend-কে একটি বাস্তব full-stack application-এর দিকে নিয়ে যাবে।


---
# Practical Upgrade — React + TypeScript + Django REST Framework

এবার আমরা আগের Product Management Dashboard-কে একটি real full-stack application-এ রূপান্তর করব। React frontend শুধু local state-এ data রাখবে না; Django API থেকে product load করবে এবং Create, Update, Delete request database-এ পাঠাবে।

আমরা আগের project-এর structure বজায় রেখে API integration করব।

## ১. নতুন architecture

React + TypeScript

Dashboard, Form, Search, Pagination, Loading/Error UI

Django REST Framework API

Serializer, Validation, Authentication, Pagination

Database

Product records স্থায়ীভাবে সংরক্ষণ

এই upgrade-এ থাকবে:

- API থেকে initial product loading
- Loading spinner ও error message
- Search এবং category filter backend-এ
- Server-side pagination
- Create, Update ও Delete API
- সফল mutation-এর পর server থেকে data পুনরায় load
- Type-safe API response ও error handling

আমি ধরে নিচ্ছি তোমার Django backend-এ `Product` model এবং `/api/products/` endpoint থাকবে। তোমার actual endpoint বা serializer format ভিন্ন হলে সেটি অনুযায়ী পরিবর্তন করতে হবে।

## ২. Django backend প্রস্তুত করো

### ২.১ Product model

তোমার project-এ Product model আগে থেকেই থাকলে সেটি আবার তৈরি কোরো না। শুধু field-গুলোর সঙ্গে frontend-এর মিল নিশ্চিত করো।

```
# products/models.pyfrom django.db import modelsclass Product(models.Model):    name = models.CharField(max_length=200)    price = models.DecimalField(        max_digits=10,        decimal_places=2,    )    stock = models.PositiveIntegerField(default=0)    category = models.CharField(max_length=100)    def __str__(self):        return self.name
```

Migration চালাও:

```
python manage.py makemigrations
python manage.py migrate
```

`PositiveIntegerField` stock-এর জন্য non-negative integer উপযুক্ত করে। API serializer-এও validation থাকা উচিত।

### ২.২ Serializer

`products/serializers.py`

```
from rest_framework import serializersfrom .models import Productclass ProductSerializer(serializers.ModelSerializer):    class Meta:        model = Product        fields = [            "id",            "name",            "price",            "stock",            "category",        ]    def validate_name(self, value):        value = value.strip()        if len(value) < 2:            raise serializers.ValidationError(                "Name must contain at least 2 characters."            )        return value    def validate_price(self, value):        if value <= 0:            raise serializers.ValidationError(                "Price must be greater than zero."            )        return value
```

Frontend validation user experience উন্নত করে, কিন্তু database-এর নিরাপত্তা নিশ্চিত করার জন্য backend validation-ই authoritative।

### ২.৩ Server-side pagination ও filtering

`products/views.py`

```
from rest_framework import viewsets, filtersfrom rest_framework.pagination import PageNumberPaginationfrom .models import Productfrom .serializers import ProductSerializerclass ProductPagination(PageNumberPagination):    page_size = 5    page_size_query_param = "page_size"    max_page_size = 100class ProductViewSet(viewsets.ModelViewSet):    queryset = Product.objects.all().order_by("-id")    serializer_class = ProductSerializer    pagination_class = ProductPagination    filter_backends = [filters.SearchFilter]    search_fields = ["name"]    def get_queryset(self):        queryset = super().get_queryset()        category = self.request.query_params.get("category")        if category and category != "All":            queryset = queryset.filter(category=category)        return queryset
```

### ২.৪ URL configuration

`products/urls.py`

```
from rest_framework.routers import DefaultRouterfrom .views import ProductViewSetrouter = DefaultRouter()router.register("products", ProductViewSet, basename="product")urlpatterns = router.urls
```

Project-এর প্রধান `urls.py`:

```
from django.contrib import adminfrom django.urls import include, pathurlpatterns = [    path("admin/", admin.site.urls),    path("api/", include("products.urls")),]
```

প্রয়োজনীয় DRF settings:

```
# settings.pyINSTALLED_APPS = [    # Existing Django apps...    "rest_framework",    "products",]REST_FRAMEWORK = {    "DEFAULT_PAGINATION_CLASS":        "products.views.ProductPagination",    "PAGE_SIZE": 5,}
```

এখানে viewset-এ `pagination_class` ইতিমধ্যে নির্দিষ্ট করা আছে; তাই চাইলে global pagination setting বাদও দিতে পারো।

Server চালাও:

```
python manage.py runserver
```

এখন `http://127.0.0.1:8000/api/products/` খুলে JSON response পরীক্ষা করো। Pagination চালু থাকলে response সাধারণত এমন হবে:

```
{
  "count": 12,
  "next": "http://127.0.0.1:8000/api/products/?page=2",
  "previous": null,
  "results": [
    {
      "id": 1,
      "name": "Wireless Mouse",
      "price": "950.00",
      "stock": 25,
      "category": "Electronics"
    }
  ]
}
```

`results`-এর ভেতরের item-এর সংখ্যা `page_size` অনুযায়ী হবে। DRF-এর `DecimalField` default-ভাবে price-কে string হিসেবে ফেরত দিতে পারে—এটি TypeScript-এ ঠিকভাবে handle করতে হবে।

## ৩. CORS configure করো

Vite frontend সাধারণত `http://localhost:5173` এবং Django `http://127.0.0.1:8000`-এ চলে। আলাদা origin হওয়ায় browser request block করতে পারে।

Django backend environment-এ:

```
pip install django-cors-headers
```

`settings.py`:

```
INSTALLED_APPS = [    # Existing apps...    "corsheaders",    "rest_framework",    "products",]MIDDLEWARE = [    "corsheaders.middleware.CorsMiddleware",    # Existing middleware...]CORS_ALLOWED_ORIGINS = [    "http://localhost:5173",]
```

Development-এর সময় যে origin ব্যবহার করছ, সেটি সঠিকভাবে allow করো। Production-এ নিজের frontend domain ব্যবহার করবে; `CORS_ALLOW_ALL_ORIGINS = True` করে production-এ সব origin খুলে রেখো না।

এখন React frontend থেকে Django API call করার প্রস্তুতি সম্পন্ন।

## ৪. Frontend types update করো

`src/types/product.ts`

```
export interface Product {
  id: number;
  name: string;
  price: number;
  stock: number;
  category: string;
}

export type ProductFormValues = Omit<Product, "id">;

export interface ProductFormErrors {
  name?: string;
  price?: string;
  stock?: string;
  category?: string;
}

export interface ProductPage {
  count: number;
  next: string | null;
  previous: string | null;
  results: Product[];
}
```

Django থেকে আসা price string হতে পারে, তাই raw API response-এর জন্য আলাদা type ব্যবহার করব।

`src/types/api.ts`

```
export interface ApiProduct {
  id: number;
  name: string;
  price: string | number;
  stock: number;
  category: string;
}

export interface ApiProductPage {
  count: number;
  next: string | null;
  previous: string | null;
  results: ApiProduct[];
}

export interface ProductPage {
  count: number;
  next: string | null;
  previous: string | null;
  results: import("./product").Product[];
}
```

এখানে `ApiProduct` হলো server-এর raw format; `Product` হলো UI-তে ব্যবহার করা normalized format। API response-এর shape নিশ্চিত না হয়ে `as Product[]` ব্যবহার করা এড়িয়ে চলব।

## ৫. API service তৈরি করো

`src/services/productApi.ts`

```
import type {
  ApiProduct,
  ApiProductPage,
} from "../types/api";

import type {
  Product,
  ProductFormValues,
} from "../types/product";

const API_URL = "http://127.0.0.1:8000/api/products/";

export interface ProductQuery {
  page: number;
  search: string;
  category: string;
}

export interface ProductPageResult {
  count: number;
  next: string | null;
  previous: string | null;
  results: Product[];
}

function normalizeProduct(raw: ApiProduct): Product {
  const price = Number(raw.price);

  if (
    !Number.isFinite(raw.id) ||
    typeof raw.name !== "string" ||
    !Number.isFinite(price) ||
    !Number.isInteger(raw.stock) ||
    typeof raw.category !== "string"
  ) {
    throw new Error("The server returned an invalid product.");
  }

  return {
    id: raw.id,
    name: raw.name,
    price,
    stock: raw.stock,
    category: raw.category,
  };
}

async function readError(response: Response): Promise<string> {
  const text = await response.text();

  if (!text) {
    return `Request failed (${response.status})`;
  }

  try {
    const data: unknown = JSON.parse(text);

    if (typeof data === "object" && data !== null) {
      const record = data as Record<string, unknown>;

      if (typeof record.detail === "string") {
        return record.detail;
      }

      if (typeof record.message === "string") {
        return record.message;
      }

      return Object.entries(record)
        .map(([key, value]) => {
          const message = Array.isArray(value)
            ? value.join(", ")
            : String(value);

          return `${key}: ${message}`;
        })
        .join(" | ");
    }
  } catch {
    // Response JSON নয়; নিচে plain text দেখানো হবে।
  }

  return text;
}

async function request<T>(
  url: string,
  options: RequestInit = {},
): Promise<T> {
  const response = await fetch(url, {
    ...options,
    headers: {
      "Content-Type": "application/json",
      ...options.headers,
    },
  });

  if (!response.ok) {
    throw new Error(await readError(response));
  }

  if (response.status === 204) {
    return undefined as T;
  }

  return response.json() as Promise<T>;
}

export async function getProducts(
  query: ProductQuery,
  signal?: AbortSignal,
): Promise<ProductPageResult> {
  const params = new URLSearchParams({
    page: String(query.page),
    page_size: "5",
  });

  if (query.search.trim()) {
    params.set("search", query.search.trim());
  }

  if (query.category !== "All") {
    params.set("category", query.category);
  }

  const raw = await request<ApiProductPage>(
    `${API_URL}?${params.toString()}`,
    { signal },
  );

  if (
    !Array.isArray(raw.results) ||
    !Number.isFinite(raw.count)
  ) {
    throw new Error("Invalid paginated response from server.");
  }

  return {
    count: raw.count,
    next: raw.next,
    previous: raw.previous,
    results: raw.results.map(normalizeProduct),
  };
}

export async function createProduct(
  values: ProductFormValues,
): Promise<Product> {
  const raw = await request<ApiProduct>(API_URL, {
    method: "POST",
    body: JSON.stringify(values),
  });

  return normalizeProduct(raw);
}

export async function updateProduct(
  id: number,
  values: ProductFormValues,
): Promise<Product> {
  const raw = await request<ApiProduct>(`${API_URL}${id}/`, {
    method: "PATCH",
    body: JSON.stringify(values),
  });

  return normalizeProduct(raw);
}

export async function deleteProduct(id: number): Promise<void> {
  await request<void>(`${API_URL}${id}/`, {
    method: "DELETE",
  });
}
```

### Service layer কীভাবে কাজ করছে?

1. `getProducts()` page, search ও category query parameters পাঠায়।
2. `normalizeProduct()` server-এর price string-কে number-এ রূপান্তর করে এবং কয়েকটি field পরীক্ষা করে।
3. `request<T>()` HTTP error হলে message তৈরি করে।
4. `createProduct()`, `updateProduct()` ও `deleteProduct()` backend-এর mutation endpoint-এ request পাঠায়।

Production note: এটি একটি basic runtime check, সম্পূর্ণ schema validation নয়। আরও শক্তিশালী validation চাইলে Zod-এর মতো runtime schema library ব্যবহার করা যায়। API-তে login/token বা CSRF authentication দরকার হলে সেই ব্যবস্থাও যুক্ত করতে হবে।

## ৬. Reusable API hook: loading, error ও refresh

এখন local-state hook-এর বদলে API-ভিত্তিক hook তৈরি করব।

`src/hooks/useProducts.ts`

```
import { useCallback, useEffect, useState } from "react";

import type {
  Product,
  ProductFormValues,
} from "../types/product";

import {
  createProduct as createProductRequest,
  deleteProduct as deleteProductRequest,
  getProducts,
  updateProduct as updateProductRequest,
} from "../services/productApi";

import type { ProductPageResult } from "../services/productApi";

interface ProductQuery {
  page: number;
  search: string;
  category: string;
}

interface ProductState {
  data: ProductPageResult;
  loading: boolean;
  error: string | null;
}

const EMPTY_PAGE: ProductPageResult = {
  count: 0,
  next: null,
  previous: null,
  results: [],
};

export function useProducts(query: ProductQuery) {
  const [state, setState] = useState<ProductState>({
    data: EMPTY_PAGE,
    loading: true,
    error: null,
  });

  const [refreshKey, setRefreshKey] = useState(0);
  const [mutationLoading, setMutationLoading] = useState(false);
  const [mutationError, setMutationError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();

    async function loadProducts() {
      setState((current) => ({
        ...current,
        loading: true,
        error: null,
      }));

      try {
        const data = await getProducts(query, controller.signal);

        setState({
          data,
          loading: false,
          error: null,
        });
      } catch (error: unknown) {
        if (controller.signal.aborted) return;

        setState((current) => ({
          ...current,
          loading: false,
          error:
            error instanceof Error
              ? error.message
              : "Failed to load products.",
        }));
      }
    }

    void loadProducts();

    return () => controller.abort();
  }, [query.page, query.search, query.category, refreshKey]);

  const refresh = useCallback(() => {
    setRefreshKey((key) => key + 1);
  }, []);

  async function runMutation(
    operation: () => Promise<unknown>,
  ): Promise<void> {
    setMutationLoading(true);
    setMutationError(null);

    try {
      await operation();

      // Mutation সফল হলে server থেকে fresh data load হবে।
      setRefreshKey((key) => key + 1);
    } catch (error: unknown) {
      const message =
        error instanceof Error
          ? error.message
          : "The operation failed.";

      setMutationError(message);
      throw error;
    } finally {
      setMutationLoading(false);
    }
  }

  async function addProduct(
    values: ProductFormValues,
  ): Promise<void> {
    await runMutation(() => createProductRequest(values));
  }

  async function editProduct(
    id: number,
    values: ProductFormValues,
  ): Promise<void> {
    await runMutation(() => updateProductRequest(id, values));
  }

  async function removeProduct(id: number): Promise<void> {
    await runMutation(() => deleteProductRequest(id));
  }

  return {
    products: state.data.results,
    count: state.data.count,
    hasNext: state.data.next !== null,
    hasPrevious: state.data.previous !== null,
    loading: state.loading,
    error: state.error,
    mutationLoading,
    mutationError,
    refresh,
    addProduct,
    editProduct,
    removeProduct,
  };
}
```

### Hook-এর flow

Page / Search / Category পরিবর্তন

`getProducts()` → API request

Success

Products ও count update

Error

Error message দেখানো

Create / Update / Delete সফল হলে refreshKey বদলায় এবং data আবার load হয়।

`AbortController` search বা page দ্রুত পরিবর্তন হলে আগের request বাতিল করতে সাহায্য করে। এতে unmount হয়ে যাওয়া component বা পুরোনো query-এর response নিয়ে সমস্যা কমে।

## ৭. Dashboard-কে API hook-এর সঙ্গে যুক্ত করো

`src/components/ProductManagement.tsx`-এ আগের local-state implementation-এর পরিবর্তে নিচের version ব্যবহার করো। এটি `ProductForm`, `DataTable` ও `Pagination` components পুনরায় ব্যবহার করবে।

```
import { useState } from "react";
import type { Column } from "./DataTable";

import DataTable from "./DataTable";
import ProductForm from "./ProductForm";
import Pagination from "./Pagination";
import { useProducts } from "../hooks/useProducts";

import type {
  Product,
  ProductFormValues,
} from "../types/product";

const PAGE_SIZE = 5;

export default function ProductManagement() {
  const [search, setSearch] = useState("");
  const [category, setCategory] = useState("All");
  const [currentPage, setCurrentPage] = useState(1);
  const [showForm, setShowForm] = useState(false);
  const [editingProduct, setEditingProduct] =
    useState<Product | null>(null);

  const {
    products,
    count,
    hasNext,
    hasPrevious,
    loading,
    error,
    mutationLoading,
    mutationError,
    addProduct,
    editProduct,
    removeProduct,
  } = useProducts({
    page: currentPage,
    search,
    category,
  });

  const totalPages = Math.ceil(count / PAGE_SIZE);

  function openCreateForm() {
    setEditingProduct(null);
    setShowForm(true);
  }

  function openEditForm(product: Product) {
    setEditingProduct(product);
    setShowForm(true);
  }

  function closeForm() {
    setShowForm(false);
    setEditingProduct(null);
  }

  async function handleSubmit(values: ProductFormValues) {
    try {
      if (editingProduct) {
        await editProduct(editingProduct.id, values);
      } else {
        await addProduct(values);
        setCurrentPage(1);
      }

      closeForm();
    } catch {
      // Hook-এর mutationError UI-তে দেখানো হবে।
    }
  }

  async function handleDelete(product: Product) {
    const confirmed = window.confirm(
      `Delete "${product.name}"?`,
    );

    if (!confirmed) return;

    try {
      await removeProduct(product.id);
    } catch {
      // Error hook-এর mutationError-এ থাকবে।
    }
  }

  const columns: Column<Product>[] = [
    {
      key: "name",
      header: "Product",
      render: (product) => <strong>{product.name}</strong>,
    },
    {
      key: "category",
      header: "Category",
      render: (product) => product.category,
    },
    {
      key: "price",
      header: "Price",
      render: (product) => `৳${product.price.toLocaleString()}`,
    },
    {
      key: "stock",
      header: "Stock",
      render: (product) => (
        <span className={product.stock <= 5 ? "low-stock" : ""}>
          {product.stock}
        </span>
      ),
    },
    {
      key: "actions",
      header: "Actions",
      render: (product) => (
        <div className="table-actions">
          <button
            type="button"
            className="edit-button"
            disabled={mutationLoading}
            onClick={() => openEditForm(product)}
          >
            Edit
          </button>

          <button
            type="button"
            className="delete-button"
            disabled={mutationLoading}
            onClick={() => void handleDelete(product)}
          >
            Delete
          </button>
        </div>
      ),
    },
  ];

  return (
    <main className="dashboard">
      <header className="dashboard-header">
        <div>
          <p className="eyebrow">INVENTORY MANAGEMENT</p>
          <h1>Product Dashboard</h1>
          <p className="muted">
            Manage products stored in your Django database.
          </p>
        </div>

        <button
          type="button"
          className="primary-button"
          disabled={mutationLoading}
          onClick={openCreateForm}
        >
          + Add Product
        </button>
      </header>

      <section className="products-panel">
        <div className="panel-heading">
          <div>
            <h2>Products</h2>
            <p className="muted">{count} products found</p>
          </div>
        </div>

        <div className="filters">
          <input
            aria-label="Search products"
            placeholder="Search product name..."
            value={search}
            onChange={(event) => {
              setSearch(event.target.value);
              setCurrentPage(1);
            }}
          />

          <select
            aria-label="Filter by category"
            value={category}
            onChange={(event) => {
              setCategory(event.target.value);
              setCurrentPage(1);
            }}
          >
            <option value="All">All categories</option>
            <option value="Electronics">Electronics</option>
            <option value="Furniture">Furniture</option>
            <option value="Stationery">Stationery</option>
          </select>
        </div>

        {mutationError && (
          <div className="error-message" role="alert">
            {mutationError}
          </div>
        )}

        {showForm && (
          <div className="form-panel">
            <ProductForm
              key={editingProduct?.id ?? "new-product"}
              initialProduct={editingProduct ?? undefined}
              onSubmit={handleSubmit}
              onCancel={closeForm}
            />
          </div>
        )}

        {loading ? (
          <div className="loading-state" role="status">
            <span className="spinner" />
            <span>Loading products...</span>
          </div>
        ) : error ? (
          <div className="error-message" role="alert">
            <p>Could not load products.</p>
            <p>{error}</p>
            <button
              type="button"
              className="secondary-button"
              onClick={() => window.location.reload()}
            >
              Retry
            </button>
          </div>
        ) : (
          <>
            <DataTable<Product>
              data={products}
              columns={columns}
              getRowKey={(product) => product.id}
              emptyMessage="No products found."
            />

            <div className="pagination">
              <button
                type="button"
                disabled={!hasPrevious || loading}
                onClick={() => setCurrentPage((page) => page - 1)}
              >
                Previous
              </button>

              <span>
                Page {currentPage} of {Math.max(totalPages, 1)}
              </span>

              <button
                type="button"
                disabled={!hasNext || loading}
                onClick={() => setCurrentPage((page) => page + 1)}
              >
                Next
              </button>
            </div>
          </>
        )}

        {mutationLoading && (
          <p className="muted" role="status">
            Saving changes...
          </p>
        )}
      </section>
    </main>
  );
}
```

### Loading spinner-এর CSS

আগের `src/index.css`-এর শেষে যোগ করো:

```
.loading-state {
  min-height: 180px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  color: #586277;
}

.spinner {
  width: 24px;
  height: 24px;
  border: 3px solid #dce1eb;
  border-top-color: #4058ca;
  border-radius: 50%;
  animation: spin 0.7s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

.error-message {
  padding: 14px;
  margin: 14px 0;
  border: 1px solid #f1b6b6;
  border-radius: 8px;
  background: #fff1f1;
  color: #9f2020;
}
```

## ৮. দুটি গুরুত্বপূর্ণ edge case ঠিক করো

### A. Delete করলে শেষ page খালি হয়ে যেতে পারে

ধরো page 3-এ একটি product আছে। সেটি Delete করার পর page 3 আর থাকবে না। তাই `ProductManagement.tsx`-এ `useEffect` import করো এবং component-এর ভেতরে এই logic যোগ করো:

```
import { useEffect, useState } from "react";

// Component-এর ভেতরে, totalPages হিসাবের পরে:
useEffect(() => {
  if (totalPages > 0 && currentPage > totalPages) {
    setCurrentPage(totalPages);
  }
}, [currentPage, totalPages]);
```

এতে delete-এর পরে page count কমে গেলে UI বৈধ page-এ ফিরে যাবে।

### B. Error হলে page reload না করে retry

Hook থেকে `refresh`-ও return করো:

```
return {
  products: state.data.results,
  count: state.data.count,
  hasNext: state.data.next !== null,
  hasPrevious: state.data.previous !== null,
  loading: state.loading,
  error: state.error,
  mutationLoading,
  mutationError,
  refresh,
  addProduct,
  editProduct,
  removeProduct,
};
```

তারপর component-এ:

```
const {
  // অন্যান্য properties...
  refresh,
} = useProducts({
  page: currentPage,
  search,
  category,
});
```

Error UI-তে `window.location.reload()`-এর পরিবর্তে:

```
<button
  type="button"
  className="secondary-button"
  onClick={refresh}
>
  Retry
</button>
```

এতে পুরো browser page reload হবে না; শুধু product data পুনরায় fetch হবে।

## ৯. সম্পূর্ণ flow পরীক্ষা করো

### API integration test plan

GET

Dashboard খুললে Django database থেকে product আসে।

Search

Search করলে API URL-এ ?search=keyboard যোগ হয়।

Filter

Category বদলালে নতুন API request হয়।

Pagination

Next চাপলে ?page=2 request হয়।

POST

Create Product সফল হলে server থেকে data refresh হয়।

PATCH

Edit করলে নির্দিষ্ট product update হয়।

DELETE

Delete করলে database থেকে record মুছে যায়।

Error handling

Server বন্ধ থাকলে বা validation fail করলে error দেখা যায়।

Frontend ও backend আলাদা terminal-এ চালাবে:

```
# Terminal 1: Django backend
python manage.py runserver
```

```
# Terminal 2: React frontend
npm run dev
```

Frontend build check:

```
npm run build
```

## ১০. Production-এ যাওয়ার আগে মনে রাখবে

- Authentication: API public করে রেখো না। Login/session/token অনুযায়ী DRF permissions configure করো।
- Validation: Frontend ও backend উভয় জায়গায় validation থাকবে; backend-ই চূড়ান্তভাবে data গ্রহণ বা reject করবে।
- Search: এই উদাহরণে প্রতিটি character পরিবর্তনে request যায়। বড় application-এ debounce ব্যবহার করো।
- Pagination: এখানে server-side pagination হচ্ছে; frontend শুধু বর্তমান page-এর data পায়।
- Security: Django-তে `CORS` আর `CSRF` আলাদা বিষয়। Cookie/session authentication ব্যবহার করলে CSRF protection ঠিকভাবে configure করতে হবে।
- API shape: `ProductSerializer`, pagination response এবং frontend type-গুলো পরস্পরের সঙ্গে মিলিয়ে রাখবে।

একটি গুরুত্বপূর্ণ সীমাবদ্ধতা: এখানে দেখানো code হলো integration-এর ভিত্তি; তোমার নির্দিষ্ট Django project-এ সরাসরি চালানোর আগে app name, URL, authentication, serializer এবং installed packages মিলিয়ে নিতে হবে।

পরবর্তী ধাপে সবচেয়ে কার্যকর কাজ হবে তোমার actual Django `Product` model, serializer, viewset ও URL configuration-এর সঙ্গে এই frontend-টি মিলিয়ে নেওয়া—তাহলে অনুমান না করে তোমার project অনুযায়ী working integration তৈরি করা যাবে।

---
