Next.js-এ image দেখানোর জন্য **`next/image`** component ব্যবহার করা হয়। এটি HTML `<img>` tag-এর থেকে অনেক বেশি optimized।

## কেন `next/image` ব্যবহার করবেন?

- ✅ Automatic Image Optimization
- ✅ Lazy Loading (default)
- ✅ Responsive Images
- ✅ Faster Loading
- ✅ Better SEO & Core Web Vitals

---

# 1. Local Image Add

### Project Structure

```text
app/
 ├── page.tsx
public/
 ├── images/
 │    ├── profile.jpg
```

`public` folder-এর ভিতরের image সরাসরি access করা যায়।

### page.tsx

```tsx
import Image from "next/image";

export default function Home() {
  return (
    <div>
      <Image
        src="/images/profile.jpg"
        alt="Profile"
        width={300}
        height={300}
      />
    </div>
  );
}
```

Output:

```
+----------------------+
|                      |
|     profile.jpg      |
|                      |
+----------------------+
```

---

# 2. Import করে Image ব্যবহার

```text
app/
 ├── page.tsx

public/
```

```
src/
 ├── assets/
 │     profile.jpg
```

```tsx
import Image from "next/image";
import profile from "@/assets/profile.jpg";

export default function Home() {
  return (
    <Image
      src={profile}
      alt="Profile"
    />
  );
}
```

এখানে width ও height সাধারণত image metadata থেকে automatically পাওয়া যায়।

---

# 3. Remote Image

```tsx
import Image from "next/image";

export default function Home() {
  return (
    <Image
      src="https://images.unsplash.com/photo-1503023345310-bd7c1de61c7d"
      alt="Nature"
      width={600}
      height={400}
    />
  );
}
```

কিন্তু এর আগে `next.config.ts`-এ domain allow করতে হবে।

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  images: {
    remotePatterns: [
      {
        protocol: "https",
        hostname: "images.unsplash.com",
      },
    ],
  },
};

export default nextConfig;
```

---

# 4. Responsive Image

```tsx
<Image
  src="/images/profile.jpg"
  alt="Profile"
  width={800}
  height={500}
  style={{
    width: "100%",
    height: "auto",
  }}
/>
```

Image screen অনুযায়ী resize হবে।

---

# 5. Fill Property

Parent element-এর পুরো area fill করবে।

```tsx
<div
  style={{
    position: "relative",
    width: "500px",
    height: "300px",
  }}
>
  <Image
    src="/images/profile.jpg"
    alt="Profile"
    fill
    style={{
      objectFit: "cover",
    }}
  />
</div>
```

Parent-এ অবশ্যই `position: relative` থাকতে হবে।

---

# 6. objectFit

```tsx
<Image
  src="/images/profile.jpg"
  alt="Profile"
  fill
  style={{
    objectFit: "cover",
  }}
/>
```

`objectFit` এর মান হতে পারে:

```text
cover
contain
fill
none
scale-down
```

---

# 7. Priority Image

Above-the-fold (যেটা page load হওয়ার সাথে সাথেই দেখা যায়) image-এর জন্য।

```tsx
<Image
  src="/images/banner.jpg"
  alt="Banner"
  width={1200}
  height={500}
  priority
/>
```

এটি lazy loading বন্ধ করে দ্রুত image load করে।

---

# 8. Placeholder Blur

```tsx
import profile from "@/assets/profile.jpg";

<Image
  src={profile}
  alt="Profile"
  placeholder="blur"
/>
```

Loading-এর সময় blur preview দেখাবে।

---

# 9. Image Sizes

Responsive image-এর জন্য।

```tsx
<Image
  src="/images/profile.jpg"
  alt="Profile"
  fill
  sizes="(max-width:768px) 100vw,
         (max-width:1200px) 50vw,
         33vw"
/>
```

---

# 10. Tailwind CSS Example

```tsx
<Image
  src="/images/profile.jpg"
  alt="Profile"
  width={400}
  height={400}
  className="rounded-xl shadow-lg"
/>
```

---

# 11. Gallery Example

```tsx
import Image from "next/image";

export default function Gallery() {
  return (
    <div className="grid grid-cols-3 gap-4">
      <Image
        src="/images/1.jpg"
        alt="One"
        width={300}
        height={300}
      />

      <Image
        src="/images/2.jpg"
        alt="Two"
        width={300}
        height={300}
      />

      <Image
        src="/images/3.jpg"
        alt="Three"
        width={300}
        height={300}
      />
    </div>
  );
}
```

---

# 12. Dynamic Image

API থেকে image URL এলে:

```tsx
const product = {
  name: "Laptop",
  image: "/images/laptop.jpg",
};

<Image
  src={product.image}
  alt={product.name}
  width={400}
  height={300}
/>
```

---

# 13. DRF Backend Image Example

ধরুন আপনার Django REST Framework API response:

```json
{
  "id": 1,
  "title": "Laptop",
  "image": "http://127.0.0.1:8000/media/products/laptop.jpg"
}
```

Next.js:

```tsx
<Image
  src={product.image}
  alt={product.title}
  width={500}
  height={300}
/>
```

`next.config.ts`:

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  images: {
    remotePatterns: [
      {
        protocol: "http",
        hostname: "127.0.0.1",
        port: "8000",
        pathname: "/media/**",
      },
    ],
  },
};

export default nextConfig;
```

---

# Complete Example

```tsx
import Image from "next/image";

export default function Home() {
  return (
    <main className="flex justify-center p-10">
      <div className="w-[400px] rounded-lg border p-4 shadow">
        <Image
          src="/images/profile.jpg"
          alt="Profile Image"
          width={400}
          height={300}
          className="rounded-lg"
          priority
        />

        <h2 className="mt-4 text-2xl font-bold">
          Atiar Rahman
        </h2>

        <p>Next.js Developer</p>
      </div>
    </main>
  );
}
```

## `next/image`-এর গুরুত্বপূর্ণ Props

| Prop                 | কাজ                                                          |
| -------------------- | ------------------------------------------------------------ |
| `src`                | Image-এর path বা URL                                         |
| `alt`                | Accessibility-এর জন্য বিকল্প লেখা                            |
| `width`              | Image-এর প্রস্থ (fill ব্যবহার না করলে)                       |
| `height`             | Image-এর উচ্চতা (fill ব্যবহার না করলে)                       |
| `fill`               | Parent container সম্পূর্ণ fill করে                           |
| `priority`           | গুরুত্বপূর্ণ image দ্রুত load করে                            |
| `sizes`              | Responsive image-এর size নির্দেশ করে                         |
| `placeholder="blur"` | Blur placeholder দেখায় (static import-এর সাথে সহজে কাজ করে) |
| `quality`            | Image quality (১–১০০, default 75)                            |
| `className`          | Tailwind বা CSS class প্রয়োগ করে                            |
| `style`              | Inline CSS প্রয়োগ করে                                       |

আপনি যেহেতু **DRF + Next.js App Router** দিয়ে production-level project শিখছেন, পরবর্তী ধাপে **Image Upload (Next.js Form → DRF API → Media Storage → Next.js Preview & Display)** কীভাবে করতে হয়, সেটিও শেখা খুবই গুরুত্বপূর্ণ।