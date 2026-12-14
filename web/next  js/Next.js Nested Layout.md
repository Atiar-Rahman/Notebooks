Next.js **Nested Layout** মানে হলো—একটা layout-এর ভিতরে আরেকটা layout কাজ করবে। App Router-এ এটা খুব গুরুত্বপূর্ণ।

### 1. Folder structure

ধরো তোমার project:

```text
app/
├── layout.js
├── page.js
│
├── dashboard/
│   ├── layout.js
│   ├── page.js
│   │
│   ├── users/
│   │   ├── page.js
│   │
│   └── settings/
│       ├── page.js
```

এখানে:

- `app/layout.js` → **Root Layout**
- `app/dashboard/layout.js` → **Dashboard Layout**
- `dashboard/page.js` → Dashboard page
- `dashboard/users/page.js` → Users page
- `dashboard/settings/page.js` → Settings page

### 2. Root Layout

```jsx
// app/layout.js

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <header>
          My Website
        </header>

        {children}

        <footer>
          Footer
        </footer>
      </body>
    </html>
  );
}
```

এটা পুরো application-এর জন্য থাকবে।

---

### 3. Dashboard Nested Layout

```jsx
// app/dashboard/layout.js

export default function DashboardLayout({ children }) {
  return (
    <div>
      <aside>
        Dashboard Sidebar
      </aside>

      <main>
        {children}
      </main>
    </div>
  );
}
```

এখন `/dashboard`-এর ভিতরের সব page এই layout পাবে।

---

### 4. Dashboard page

```jsx
// app/dashboard/page.js

export default function DashboardPage() {
  return <h1>Dashboard Home</h1>;
}
```

Browser:

```text
/dashboard
```

Render হবে:

```text
RootLayout
   ↓
DashboardLayout
   ↓
DashboardPage
```

অর্থাৎ:

```text
My Website
────────────────────
Dashboard Sidebar

Dashboard Home

────────────────────
Footer
```

---

### 5. Users page

```jsx
// app/dashboard/users/page.js

export default function UsersPage() {
  return <h1>Users</h1>;
}
```

Browser:

```text
/dashboard/users
```

Render hierarchy:

```text
RootLayout
   ↓
DashboardLayout
   ↓
UsersPage
```

তাই `Dashboard Sidebar` Users page-এও থাকবে।

---

## 6. আসল Nested Layout concept

এভাবে মনে রাখো:

```text
app/layout.js
      │
      ├── app/page.js
      │
      └── dashboard/layout.js
              │
              ├── dashboard/page.js
              │
              ├── users/page.js
              │
              └── settings/page.js
```

আর rendering:

```text
Root Layout
   │
   ├── Header
   │
   └── Dashboard Layout
          │
          ├── Sidebar
          │
          └── Current Page
                 │
                 ├── Dashboard
                 ├── Users
                 └── Settings
```

### সবচেয়ে গুরুত্বপূর্ণ বিষয়

`layout.js` সাধারণত **remount হয় না** যখন তার নিচের route পরিবর্তন হয়।

যেমন:

```text
/dashboard
      ↓
/dashboard/users
      ↓
/dashboard/settings
```

`DashboardLayout` একই থাকে, শুধু তার `{children}` পরিবর্তন হয়।

```jsx
export default function DashboardLayout({ children }) {
  return (
    <>
      <Sidebar />

      {children}
    </>
  );
}
```

এখানে `{children}` হলো বর্তমানে active page।

**Short formula:**

```text
Root Layout
   ↓
Nested Layout
   ↓
Page
```

এটাই Next.js Nested Layout-এর মূল concept।

