# Next.js & Web Performance Optimization — Interview Questions & Expected Answers

---

## 1. Explain the Four Rendering Strategies in Next.js

### Question

What are the four main rendering strategies in Next.js? How do they differ, and when would you choose each?

### Target Stack / Domain

Next.js, React, Web Architecture

### Difficulty

Intermediate

### Estimated Discussion Time

10–15 minutes

---

### Expected Answer

Next.js supports four rendering strategies, which can be mixed within the same application:

#### 1. Static Site Generation (SSG) — Default

HTML is generated **at build time**. The resulting HTML is cached and served by a CDN on every request.

```tsx
// App Router — Server Component that fetches at build time (default)
export default async function Page() {
  const data = await fetch("https://api.example.com/posts", {
    cache: "force-cache", // default behavior
  });
  const posts = await data.json();
  return <PostList posts={posts} />;
}

// Pages Router equivalent
export async function getStaticProps() {
  const posts = await fetchPosts();
  return { props: { posts } };
}
```

**Use when:** Marketing pages, blogs, documentation — content that doesn't change per request.

#### 2. Server-Side Rendering (SSR)

HTML is generated **on every request** on the server. Data is always fresh but the server must do work on each hit.

```tsx
// App Router — opt in with no-store
const data = await fetch("https://api.example.com/user", {
  cache: "no-store", // re-fetch on every request
});

// Pages Router equivalent
export async function getServerSideProps(context) {
  const user = await fetchUser(context.params.id);
  return { props: { user } };
}
```

**Use when:** Dashboards, user-specific pages, real-time data — content that must be current per request.

#### 3. Incremental Static Regeneration (ISR)

Pages are statically generated but **regenerated in the background** after a configured interval. Combines CDN caching speed with eventual freshness.

```tsx
// App Router
const data = await fetch("https://api.example.com/products", {
  next: { revalidate: 60 }, // regenerate at most once per 60 seconds
});

// Pages Router equivalent
export async function getStaticProps() {
  return { props: { products }, revalidate: 60 };
}
```

**Use when:** Product catalogs, news feeds, content that changes infrequently but cannot tolerate full SSR overhead.

#### 4. Client-Side Rendering (CSR)

HTML shell is sent from the server; **data fetching and rendering happen in the browser** after JavaScript loads. Common with TanStack Query or SWR.

```tsx
"use client";

export default function Dashboard() {
  const { data } = useQuery({ queryKey: ["stats"], queryFn: fetchStats });
  return <StatsChart data={data} />;
}
```

**Use when:** Highly interactive UI behind authentication, data that changes in real time after the initial page load, heavy user interaction where SSR hydration cost exceeds the benefit.

#### Comparison Table

| Strategy | Rendered When               | Data Freshness | TTFB     | Best For                       |
| -------- | --------------------------- | -------------- | -------- | ------------------------------ |
| SSG      | Build time                  | Stale          | Fastest  | Static content, public pages   |
| ISR      | Build + revalidation window | Near-fresh     | Fast     | Infrequently updated content   |
| SSR      | Every request               | Always fresh   | Slower   | Dynamic, user-specific content |
| CSR      | In the browser              | Live           | Variable | Highly interactive, auth-gated |

**Key insight:** These strategies are **per-page** (Pages Router) or **per-fetch** (App Router), not an all-or-nothing choice. A single Next.js app can use all four depending on the page's requirements.

---

### What to Listen For

- Candidate can name all four strategies without prompting
- Understands the tradeoff between freshness, build cost, and server load
- Knows that App Router makes this per-fetch rather than per-page

### Follow-up Questions

- What happens to an ISR page when a new build is deployed?
- How would you force a specific ISR page to revalidate immediately via on-demand revalidation?
- Can you have SSG and SSR on the same page in the Pages Router?

### Red Flags

- Thinks SSR and SSG are binary choices for the whole application
- Cannot explain what ISR's stale-while-revalidate behavior looks like for an end user
- Confuses CSR hydration cost with SSR rendering cost

---

## 2. Server Components vs Client Components in Next.js App Router

### Question

In Next.js 13+ with the App Router, what is the difference between Server Components and Client Components? How do you decide which to use, and what are the constraints of each?

### Target Stack / Domain

Next.js App Router, React Server Components

### Difficulty

Intermediate

### Estimated Discussion Time

10–12 minutes

---

### Expected Answer

#### The Default: Server Components

In the App Router, **all components are Server Components by default**. They run only on the server, can use async/await directly, and can access server-side resources (databases, file system, environment variables) without an API layer.

```tsx
// Server Component — no directive needed, runs only on the server
export default async function ProductPage({
  params,
}: {
  params: { id: string };
}) {
  const product = await db.products.findById(params.id); // direct DB access ✅
  return <ProductDetail product={product} />;
}
```

Server Components **cannot** use:

- `useState`, `useEffect`, or any other React hooks
- Browser APIs (`window`, `document`)
- Event handlers (`onClick`, `onChange`)
- Context (as a consumer)

#### Client Components — Opt In with `'use client'`

```tsx
"use client";

import { useState } from "react";

export default function AddToCartButton({ productId }: { productId: string }) {
  const [added, setAdded] = useState(false);

  return (
    <button onClick={() => setAdded(true)}>
      {added ? "Added!" : "Add to Cart"}
    </button>
  );
}
```

`'use client'` marks a **boundary** — this component and all its imports run on both the server (for initial HTML) and the client (for hydration and interactivity).

#### Composition Pattern — The Key Insight

You can pass Server Components **as children** or **as props** to Client Components. This lets you keep data fetching on the server while isolating interactivity to Client Components:

```tsx
// ✅ Server Component fetches data and passes it down
export default async function Page() {
  const user = await fetchUser();
  return (
    <ClientShell>
      <ServerRenderedProfile user={user} /> {/* stays on server */}
    </ClientShell>
  );
}
```

#### Decision Guide

| Need                                       | Component Type |
| ------------------------------------------ | -------------- |
| Fetch data, access DB/file system          | Server         |
| `useState`, `useReducer`, `useEffect`      | Client         |
| Event handlers, browser APIs               | Client         |
| Reduce JS bundle sent to the browser       | Server         |
| Access server secrets / env variables      | Server         |
| Use third-party libraries with React hooks | Client         |

---

### What to Listen For

- Understands `'use client'` is a boundary directive, not a per-instance flag
- Knows the composition pattern for nesting Server Components inside Client Components
- Explains why Server Components reduce the JavaScript bundle size sent to the browser

### Follow-up Questions

- Can a Server Component import a Client Component? Can a Client Component import a Server Component?
- How do you pass non-serializable values (like callback functions) from a Server Component to a Client Component?
- Where does `useContext` work — Server or Client Component?

### Red Flags

- Thinks `'use client'` means the component runs only in the browser (ignores initial SSR render)
- Tries to use `async/await` directly in a Client Component and is surprised it doesn't work
- Has no intuition about which components should be Server vs Client

---

## 3. What Is Incremental Static Regeneration (ISR) and How Does It Work?

### Question

Explain how Incremental Static Regeneration (ISR) works in Next.js. What happens when a user requests a stale ISR page, and how does on-demand revalidation differ from time-based revalidation?

### Target Stack / Domain

Next.js, CDN Caching, Web Architecture

### Difficulty

Intermediate

### Estimated Discussion Time

8–10 minutes

---

### Expected Answer

#### How ISR Works (Stale-While-Revalidate)

ISR builds on the **stale-while-revalidate** HTTP caching pattern:

1. The page is generated statically at build time.
2. When a request comes in **within** the revalidation window → the cached (possibly stale) page is returned immediately.
3. When a request comes in **after** the window expires → the stale page is still served to that user, but Next.js triggers a background regeneration.
4. The next request after regeneration completes receives the fresh page.

```
User A requests /products at t=0s   → Served from cache (fresh)
User B requests /products at t=65s  → Served from stale cache
                                       Background regen triggered
User C requests /products at t=66s  → Served fresh (regen done)
```

#### Time-Based Revalidation

```tsx
// App Router
const res = await fetch("/api/products", { next: { revalidate: 60 } });

// Pages Router
export async function getStaticProps() {
  return { props: { products }, revalidate: 60 };
}
```

This guarantees pages are never more than `revalidate` seconds stale, but does not guarantee an **exact** refresh at the interval boundary.

#### On-Demand Revalidation

Triggered explicitly — useful when the CMS or database changes and you want the page updated immediately rather than waiting for the time window.

```ts
// app/api/revalidate/route.ts
import { revalidatePath, revalidateTag } from "next/cache";
import { NextRequest } from "next/server";

export async function POST(req: NextRequest) {
  const secret = req.nextUrl.searchParams.get("secret");
  if (secret !== process.env.REVALIDATION_SECRET) {
    return Response.json({ message: "Invalid secret" }, { status: 401 });
  }

  revalidatePath("/products"); // revalidate a specific path
  revalidateTag("products-list"); // revalidate all fetches tagged 'products-list'
  return Response.json({ revalidated: true });
}
```

#### When NOT to Use ISR

- Pages that contain highly sensitive or per-user data — use SSR instead
- Content changing faster than your revalidation window — use SSR or CSR

---

### What to Listen For

- Correctly describes stale-while-revalidate (the stale page is served while regen happens in background)
- Understands on-demand revalidation with `revalidatePath` / `revalidateTag`
- Mentions the security pattern of protecting the revalidation webhook with a secret

### Follow-up Questions

- How does ISR behave when a background regeneration fails (e.g., the API is down)?
- What is the difference between `revalidatePath` and `revalidateTag`?
- How does ISR interact with a CDN like Cloudflare in front of a Vercel deployment?

### Red Flags

- Thinks the stale page is never served — believes the first user after the window always waits for regen
- Cannot distinguish time-based from on-demand revalidation
- No awareness of the security implication of an unprotected revalidation endpoint

---

## 4. How Does Next.js Routing Work — App Router vs Pages Router

### Question

Compare the Pages Router and the App Router in Next.js. How does file-based routing work in each, and what new capabilities does the App Router introduce?

### Target Stack / Domain

Next.js, Routing, Architecture

### Difficulty

Intermediate

### Estimated Discussion Time

10 minutes

---

### Expected Answer

#### Pages Router (Next.js < 13, still supported)

Files in the `pages/` directory map directly to routes:

```
pages/
  index.tsx         → /
  about.tsx         → /about
  blog/[slug].tsx   → /blog/:slug
  api/users.ts      → /api/users  (API route)
```

Data fetching functions (`getStaticProps`, `getServerSideProps`, `getStaticPaths`) are exported from the page file and run on the server; they cannot be used in nested components.

#### App Router (Next.js 13+, default)

Files live in the `app/` directory. Routing is defined by **folders**, not files. Special files control what is rendered:

```
app/
  layout.tsx          → Persistent shell (not remounted on navigation)
  page.tsx            → /
  about/
    page.tsx          → /about
  blog/
    [slug]/
      page.tsx        → /blog/:slug
      loading.tsx     → Suspense fallback for this segment
      error.tsx       → Error boundary for this segment
      not-found.tsx   → 404 for this segment
```

#### Key New Capabilities in App Router

| Feature             | Pages Router          | App Router                            |
| ------------------- | --------------------- | ------------------------------------- |
| Server Components   | ❌ Not available      | ✅ Default for all components         |
| Nested layouts      | ❌ Manual with `_app` | ✅ Native with `layout.tsx`           |
| Granular Suspense   | ❌ Page-level only    | ✅ Per-segment `loading.tsx`          |
| Parallel routes     | ❌ Not available      | ✅ `@slot` convention                 |
| Intercepting routes | ❌ Not available      | ✅ `(.)route` convention              |
| Route Groups        | ❌ Not available      | ✅ `(group)` folders (no URL segment) |
| Per-fetch caching   | ❌ Per-page only      | ✅ `fetch` options per data call      |

#### Route Segments and Dynamic Routes

```
app/
  shop/
    [category]/
      [productId]/
        page.tsx  → /shop/:category/:productId

  // Catch-all segment
  docs/
    [...slug]/
      page.tsx  → /docs/a/b/c
```

---

### What to Listen For

- Understands the shift from file-as-route to folder-as-route
- Can name `layout.tsx`, `loading.tsx`, `error.tsx` and their roles
- Knows that `layout.tsx` is not remounted on navigation (persistent state across routes)

### Follow-up Questions

- How do you share state between pages in the App Router when layouts persist?
- What is a Route Group and why would you use one?
- How do Parallel Routes and Intercepting Routes work, and what UI pattern do they enable?

### Red Flags

- Thinks `layout.tsx` is just a wrapper component that re-renders on every navigation
- Cannot explain why nested layouts improve performance over a global `_app.tsx`
- Unaware that `loading.tsx` creates an automatic Suspense boundary

---

## 5. Next.js Middleware — What It Is and Common Use Cases

### Question

What is Next.js Middleware? How does it work, and what are appropriate — and inappropriate — use cases?

### Target Stack / Domain

Next.js, Edge Runtime, Auth, Performance

### Difficulty

Intermediate

### Estimated Discussion Time

8 minutes

---

### Expected Answer

#### What Middleware Is

Middleware is a function that runs **before a request is processed**, at the Edge (between the CDN and the origin server). It can inspect, modify, redirect, or rewrite requests before they hit a route handler or page render.

```ts
// middleware.ts — at the project root
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  const token = request.cookies.get("auth-token");

  if (!token && request.nextUrl.pathname.startsWith("/dashboard")) {
    return NextResponse.redirect(new URL("/login", request.url));
  }

  return NextResponse.next(); // continue to the route
}

export const config = {
  matcher: ["/dashboard/:path*", "/admin/:path*"],
};
```

#### How It Works

Middleware runs on the **Edge Runtime** — a lightweight V8-based runtime without Node.js APIs. It executes in every region close to the user, which makes it extremely fast but also constrained.

Middleware **cannot**:

- Use Node.js APIs (`fs`, `net`, full `crypto`, etc.)
- Access databases directly
- Import large server-side libraries

#### Appropriate Use Cases

| Use Case                          | Why Middleware Works Well                         |
| --------------------------------- | ------------------------------------------------- |
| Auth token validation + redirect  | Lightweight JWT check, no DB call needed          |
| Geo-based routing / i18n          | Read headers, rewrite URL to locale-specific path |
| A/B testing / feature flags       | Inspect cookie, rewrite to variant page           |
| Rate limiting (simple, edge-only) | Increment in KV store (Vercel KV, Upstash)        |
| Bot detection                     | Check User-Agent header, block before render      |
| CSP/security headers injection    | Add headers to every response                     |

#### Inappropriate Use Cases

- Heavy business logic that needs a database — put that in a Server Component or Route Handler
- Validating a JWT against a database revocation list on every request — too much latency at the edge without a fast KV store
- Rendering HTML or returning large bodies — not what middleware is for

---

### What to Listen For

- Understands Edge Runtime limitations (no full Node.js APIs)
- Distinguishes middleware (pre-request) from route handlers (in-request)
- Uses the `matcher` config to limit middleware to relevant paths (performance awareness)

### Follow-up Questions

- What happens if middleware throws an error — does it crash the entire request?
- How would you verify a JWT securely in middleware without hitting the database?
- Can you run middleware on static asset paths (e.g., `/_next/static/`)? Should you?

### Red Flags

- Tries to use Node.js-only APIs inside middleware
- Runs middleware on all routes without using `matcher` (adds latency to static assets)
- Confuses middleware with API routes

---

## 6. How Does Next.js `<Image>` Optimization Work?

### Question

How does the Next.js `<Image>` component improve performance compared to a plain `<img>` tag? What are its limitations?

### Target Stack / Domain

Next.js, Web Performance, Image Optimization

### Difficulty

Foundational

### Estimated Discussion Time

6–8 minutes

---

### Expected Answer

#### What `<Image>` Does Automatically

```tsx
import Image from "next/image";

<Image
  src="/hero.jpg"
  alt="Hero image"
  width={1200}
  height={600}
  priority // preload above-the-fold images
/>;
```

| Optimization               | `<img>`             | `<Image>`                                                 |
| -------------------------- | ------------------- | --------------------------------------------------------- |
| Format conversion          | ❌ Manual           | ✅ Auto-converts to WebP/AVIF based on browser support    |
| Responsive sizes           | ❌ Manual srcset    | ✅ Auto-generates `srcset` from `sizes` prop              |
| Lazy loading               | ❌ Manual attribute | ✅ Default (below-the-fold) with `loading="lazy"`         |
| Prevent layout shift (CLS) | ❌ Manual CSS       | ✅ Reserves space via `width`/`height` props              |
| On-demand resizing         | ❌ Not available    | ✅ Next.js image optimization API resizes at request time |

#### How It Works Internally

Next.js exposes an internal API route (`/_next/image`) that proxies and transforms the source image on demand. The transformed images are cached on the server (or CDN) based on URL parameters.

```
Request: /_next/image?url=/hero.jpg&w=800&q=75
Response: Resized + WebP-encoded image, cached by CDN
```

#### Limitations

- **External images** require explicit domain allow-listing in `next.config.js` (security control — prevents malicious URL injection):

```js
// next.config.js
module.exports = {
  images: {
    remotePatterns: [{ protocol: "https", hostname: "cdn.example.com" }],
  },
};
```

- **Static imports** (`import img from './photo.jpg'`) work without `width`/`height`; URL strings require explicit dimensions or `fill` prop.
- **`fill` layout** requires the parent to have `position: relative` and defined dimensions.
- The on-demand optimization API has **rate limits** on some hosting providers and adds a processing step that is not free on Vercel's platform at scale.

---

### What to Listen For

- Mentions CLS prevention via reserved dimensions
- Understands the on-demand optimization pipeline (not baked into the static file)
- Knows about the `remotePatterns` security requirement for external images

### Follow-up Questions

- When would you use `priority={true}` and what does it do under the hood?
- What is the difference between `fill` and specifying `width`/`height`?
- How does `sizes` prop affect the generated `srcset`?

### Red Flags

- Thinks `<Image>` is just a lazy-loaded `<img>` tag
- Doesn't know that format conversion (WebP/AVIF) only happens at request time
- Unaware that external image domains must be explicitly allowed

---

## 7. Core Web Vitals — LCP, INP, and CLS

### Question

What are Core Web Vitals? Explain LCP, INP, and CLS, what causes poor scores in a Next.js app, and what are the key fixes for each?

### Target Stack / Domain

Web Performance, Next.js, Browser, SEO

### Difficulty

Intermediate

### Estimated Discussion Time

12–15 minutes

---

### Expected Answer

Core Web Vitals are Google's standardized metrics for user experience, directly affecting Search ranking. There are three current signals:

#### 1. Largest Contentful Paint (LCP)

Measures how long it takes for the **largest visible element** (typically a hero image or heading) to fully render in the viewport.

- **Good:** < 2.5s | **Needs improvement:** 2.5–4s | **Poor:** > 4s

**Common causes of poor LCP:**

- Render-blocking resources (large CSS, synchronous scripts in `<head>`)
- Hero image discovered late (CSS `background-image` vs `<img>`)
- Large unoptimized image with no preload
- Slow server response (TTFB > 600ms)

**Fixes in Next.js:**

```tsx
// 1. Use <Image priority> for hero images → generates <link rel="preload">
<Image src="/hero.jpg" alt="Hero" width={1200} height={600} priority />;

// 2. Use SSG/ISR to minimize TTFB
// 3. Use next/font to eliminate font render-blocking
import { Inter } from "next/font/google";
const inter = Inter({ subsets: ["latin"] });
```

#### 2. Interaction to Next Paint (INP)

Measures the latency of **all user interactions** throughout the page lifecycle (replaced FID in March 2024). Reflects how quickly the UI responds to clicks, taps, and keyboard input.

- **Good:** < 200ms | **Needs improvement:** 200–500ms | **Poor:** > 500ms

**Common causes of poor INP:**

- Long JavaScript tasks blocking the main thread
- Heavy re-renders triggered by interactions (large unoptimized component trees)
- Synchronous layout/style recalculations during event handlers

**Fixes:**

```tsx
// 1. Break up long tasks with scheduler or setTimeout(0)
// 2. Reduce re-render scope with React.memo, useMemo, useCallback
// 3. Move heavy computation off the main thread with Web Workers
// 4. Use `useTransition` for non-urgent state updates
const [isPending, startTransition] = useTransition();
startTransition(() => setFilter(value)); // deferred, won't block urgent updates
```

#### 3. Cumulative Layout Shift (CLS)

Measures unexpected **visual instability** — elements shifting position while the user is reading or interacting.

- **Good:** < 0.1 | **Needs improvement:** 0.1–0.25 | **Poor:** > 0.25

**Common causes of poor CLS:**

- Images without explicit `width`/`height` → browser can't reserve space
- Content injected above existing content (banners, cookie notices)
- Custom fonts replacing fallback fonts (FOUT)
- Dynamic content loaded after initial render expanding the layout

**Fixes:**

```tsx
// 1. Always provide width/height on <Image> (or use fill with a sized container)
<Image src="/logo.png" width={200} height={50} alt="Logo" />;

// 2. Reserve space for dynamic content with min-height
// 3. Use next/font with size-adjust to match fallback font metrics
import { Inter } from "next/font/google";
const inter = Inter({ subsets: ["latin"], display: "swap" });

// 4. Render banners/toasts at the bottom of the viewport to avoid pushing content
```

#### Summary

| Metric | Measures              | Main Next.js Levers                               |
| ------ | --------------------- | ------------------------------------------------- |
| LCP    | Load perceived speed  | `<Image priority>`, SSG/ISR, `next/font`          |
| INP    | Interactivity latency | `useTransition`, `React.memo`, code splitting     |
| CLS    | Visual stability      | `<Image>` dimensions, `next/font`, reserved space |

---

### What to Listen For

- Correct thresholds or at least the right order of magnitude
- Distinguishes LCP (load) from INP (interaction) from CLS (stability)
- Connects the fix back to specific Next.js APIs rather than only generic advice

### Follow-up Questions

- How would you measure Core Web Vitals in a Next.js app before deploying?
- What is the difference between lab data (Lighthouse) and field data (CrUX)?
- How does SSR vs SSG affect LCP score?

### Red Flags

- Confuses FID (deprecated) with INP
- Gives fixes that are generic browser optimizations without connecting to Next.js tooling
- Cannot explain CLS with a concrete example

---

## 8. JavaScript Bundle Size Optimization

### Question

What techniques do you use to reduce JavaScript bundle size in a Next.js or React application? Walk through your approach from diagnosis to fix.

### Target Stack / Domain

Next.js, Webpack/Turbopack, Web Performance

### Difficulty

Intermediate

### Estimated Discussion Time

10–12 minutes

---

### Expected Answer

#### Step 1: Diagnose with Bundle Analysis

```bash
# Next.js bundle analyzer
npm install @next/bundle-analyzer

# next.config.js
const withBundleAnalyzer = require('@next/bundle-analyzer')({
  enabled: process.env.ANALYZE === 'true',
});
module.exports = withBundleAnalyzer({});

# Run
ANALYZE=true next build
```

Look for: large dependencies in the client bundle, duplicated packages, tree-shaking failures.

#### Step 2: Apply Fixes

**Code Splitting and Lazy Loading**

```tsx
import dynamic from "next/dynamic";

// ❌ Included in the initial bundle — paid even if user never opens the chart
import HeavyChartLibrary from "recharts";

// ✅ Loaded only when the component renders
const Chart = dynamic(() => import("../components/Chart"), {
  loading: () => <Skeleton />,
  ssr: false, // skip server render for client-only libs
});
```

**Tree Shaking — Import Only What You Need**

```ts
// ❌ Imports the entire lodash library (~70KB)
import _ from "lodash";
const result = _.groupBy(items, "category");

// ✅ Imports only groupBy (~3KB)
import groupBy from "lodash/groupBy";
// Or: use native equivalents when possible
const result = Object.groupBy(items, (i) => i.category);
```

**Replace Heavy Dependencies**

| Heavy Library         | Lightweight Alternative        | Size Savings |
| --------------------- | ------------------------------ | ------------ |
| `moment.js` (~67KB)   | `date-fns` or `dayjs` (~4 KB)  | ~63KB        |
| `lodash` full (~70KB) | Individual functions or native | ~60–70KB     |
| `axios` (~12KB)       | Native `fetch`                 | ~12KB        |
| Full `react-icons`    | Direct SVG imports             | Varies       |

**Move Code to Server Components (App Router)**

```tsx
// ❌ Heavy data transformation library in the client bundle
"use client";
import { parse } from "some-heavy-parser"; // adds to JS bundle

// ✅ Run it on the server — never touches the client bundle
// Server Component (no directive)
import { parse } from "some-heavy-parser";
const data = parse(rawData);
return <ClientComponent data={data} />;
```

**Limit Third-Party Script Impact**

```tsx
import Script from "next/script";

// Load analytics after interaction, not on page load
<Script src="https://analytics.example.com/script.js" strategy="lazyOnload" />;
```

---

### What to Listen For

- Mentions bundle analysis as a prerequisite (not guessing)
- Knows `next/dynamic` for code splitting and `ssr: false` for client-only deps
- Understands tree shaking and why named imports matter
- Aware of Server Components as a zero-cost-to-client optimization in App Router

### Follow-up Questions

- What is the difference between `next/dynamic` and React's built-in `React.lazy`?
- How does `sideEffects: false` in `package.json` affect tree shaking?
- What would cause a library to not tree-shake even when using named imports?

### Red Flags

- Jumps to fixes before profiling what's actually large
- Only mentions lazy loading with no awareness of tree shaking or Server Components
- Cannot explain when `ssr: false` is needed for a dynamic import

---

## 9. Code Splitting, Lazy Loading, and Prefetching

### Question

Explain the difference between code splitting, lazy loading, and prefetching. How does Next.js handle each automatically, and how do you control them manually?

### Target Stack / Domain

Next.js, React, Web Performance

### Difficulty

Intermediate

### Estimated Discussion Time

10 minutes

---

### Expected Answer

#### Code Splitting

Breaking the JavaScript bundle into multiple smaller chunks so the browser only loads what it needs for the current page.

**Next.js automatic splitting:**

- Every page in the Pages Router gets its own chunk — visiting `/about` never loads `/dashboard`'s code.
- In the App Router, Server Components themselves eliminate JS from the bundle; only Client Component subtrees are split.

**Manual splitting with `next/dynamic`:**

```tsx
const Modal = dynamic(() => import("./Modal")); // Modal's code is a separate chunk
```

#### Lazy Loading

Deferring the **loading** of a chunk until it is actually needed (e.g., user triggers an interaction).

```tsx
const HeavyEditor = dynamic(() => import("./HeavyEditor"), {
  loading: () => <p>Loading editor...</p>,
});

// HeavyEditor chunk is not requested until <HeavyEditor /> is rendered
```

**React.lazy is the native equivalent:**

```tsx
const Chart = React.lazy(() => import("./Chart"));
// Must be wrapped in <Suspense fallback={...}>
```

Difference: `next/dynamic` adds SSR support and a simpler loading state API on top of `React.lazy`.

#### Prefetching

Loading a chunk **before** the user navigates to it, so the transition feels instant.

```tsx
// Next.js <Link> prefetches by default in production
// when the link enters the viewport
<Link href="/dashboard">Dashboard</Link>

// Disable prefetch on a specific link
<Link href="/heavy-page" prefetch={false}>Heavy Page</Link>

// Programmatic prefetch
import { useRouter } from 'next/navigation';
const router = useRouter();
router.prefetch('/checkout'); // prefetch on hover, for example
```

#### Summary

| Technique      | When bundle is split | When chunk loads    | Who triggers it         |
| -------------- | -------------------- | ------------------- | ----------------------- |
| Code splitting | Build time           | On navigation       | Automatic (Next.js)     |
| Lazy loading   | Build time           | On component render | Controlled by developer |
| Prefetching    | Build time           | Ahead of navigation | Browser (on viewport)   |

---

### What to Listen For

- Clearly distinguishes splitting (build-time) from loading (runtime) from prefetching (proactive)
- Knows that Next.js `<Link>` prefetches automatically in production
- Understands `ssr: false` for client-only code and `loading` for Suspense-like UX

### Follow-up Questions

- What is route prefetching vs data prefetching, and how does TanStack Query support the latter?
- How would you prefetch data for a page the user is likely to visit next?
- When would lazy loading _hurt_ UX rather than help it?

### Red Flags

- Uses "lazy loading" and "code splitting" interchangeably as if they're the same thing
- Does not know that `<Link>` prefetches by default
- Lazy-loads above-the-fold critical content, causing perceived slowness

---

## 10. Rendering Performance — Diagnosing and Fixing Excessive Re-renders

### Question

Describe your approach to diagnosing and fixing excessive re-renders in a React or Next.js application. Walk through a realistic scenario.

### Target Stack / Domain

React, Next.js, Performance Profiling

### Difficulty

Intermediate

### Estimated Discussion Time

10–12 minutes

---

### Expected Answer

#### Step 1: Diagnose

Identify re-renders before optimizing. The React DevTools Profiler is the primary tool:

- Open DevTools → Profiler tab → record a user interaction
- "Ranked" view shows which components took the most render time
- "Why did this render?" (enable in DevTools settings) lists the prop, state, or context that changed

Alternatively, install `why-did-you-render` for automatic console warnings:

```ts
// During development only
import whyDidYouRender from "@welldone-software/why-did-you-render";
whyDidYouRender(React, { trackAllPureComponents: true });
```

#### Step 2: Apply the Right Fix

**Case 1 — Parent re-renders cause unnecessary child re-renders**

```tsx
// ❌ Child re-renders on every parent render even if `value` hasn't changed
const Child = ({ value }: { value: string }) => <div>{value}</div>;

// ✅ Memoize the child
const Child = React.memo(({ value }: { value: string }) => <div>{value}</div>);
```

**Case 2 — New function reference on every render breaks `React.memo`**

```tsx
// ❌ New function on every parent render → Child always re-renders
<Child onClick={() => handleClick(id)} />;

// ✅ Stable reference
const handleClick = useCallback(() => doSomething(id), [id]);
<Child onClick={handleClick} />;
```

**Case 3 — Expensive computation inline**

```tsx
// ❌ Recomputed on every render
const sorted = items.sort((a, b) => a.name.localeCompare(b.name));

// ✅ Memoized — only recomputed when items changes
const sorted = useMemo(
  () => [...items].sort((a, b) => a.name.localeCompare(b.name)),
  [items],
);
```

**Case 4 — Context value object recreated on every render**

```tsx
// ❌ New object reference on every render — all consumers re-render
<AuthContext.Provider value={{ user, logout }}>

// ✅ Memoize the context value
const contextValue = useMemo(() => ({ user, logout }), [user, logout]);
<AuthContext.Provider value={contextValue}>
```

**Case 5 — Large lists**

```tsx
// ❌ Render 10,000 items in the DOM
items.map((item) => <Row key={item.id} data={item} />);

// ✅ Virtualize — only render rows in the viewport
import { FixedSizeList } from "react-window";
<FixedSizeList height={600} itemCount={items.length} itemSize={50}>
  {({ index, style }) => <Row style={style} data={items[index]} />}
</FixedSizeList>;
```

#### The Optimization Hierarchy

1. First, **eliminate unnecessary state lifts** — colocate state where it's used.
2. Then **memoize** where React DevTools confirms wasted renders.
3. For lists, **virtualize** before reaching for `React.memo`.
4. For global state, consider **selectors** (Zustand, Redux) to narrow subscription scope.

---

### What to Listen For

- Starts with profiling, not guessing
- Knows the interaction between `React.memo` and unstable prop references (the `useCallback` connection)
- Distinguishes when `useMemo` is worth the overhead vs premature optimization
- Mentions virtualization for long lists

### Follow-up Questions

- `React.memo` does a shallow comparison by default — when would you pass a custom comparator?
- Can `useMemo` or `useCallback` ever make performance worse?
- How does React 18's concurrent mode affect rendering performance and prioritization?

### Red Flags

- Immediately reaches for `React.memo` on everything without profiling first
- Doesn't understand that wrapping a function in `useCallback` doesn't help unless the child is also memoized
- Has never used React DevTools Profiler in a real debugging scenario
