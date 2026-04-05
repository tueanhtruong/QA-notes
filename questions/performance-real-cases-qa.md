# Web Application Performance — Real-World Scenarios & Solutions

Interview questions focused on practical performance problems and how candidates diagnose, reason about, and fix them in production Next.js / React applications.

---

## 1. A Page Loads Slowly After Deployment — Where Do You Start?

### Question

A Next.js marketing page that used to load in ~1.2s now takes ~4.5s after a recent deploy. Users are reporting it feels sluggish. Walk me through your diagnosis process — what do you check first and why?

### Target Stack / Domain

Next.js, Web Performance, Debugging

### Difficulty

Intermediate

### Estimated Discussion Time

10–12 minutes

---

### Expected Answer

#### Step 1: Reproduce and Measure

Start with data, not guesses. Use real measurement tools before touching any code.

```bash
# Lighthouse in Chrome DevTools — lab data, reproducible
# Focus on: LCP, TBT (Total Blocking Time), TTFB

# Or run via CLI for CI integration
npx lighthouse https://example.com --output json --chrome-flags="--headless"
```

Also check:

- **Chrome DevTools Network tab** — waterfall view, identify slow requests, render-blocking resources
- **Performance tab** — long tasks, layout thrash, scripting time breakdown
- **Core Web Vitals in Google Search Console** — field data over real users

#### Step 2: Separate TTFB from Client-Side Work

TTFB > 600ms points to a **server problem** (slow SSR, slow DB query, no CDN caching).
Good TTFB but slow LCP points to a **client-side or asset problem** (large images, blocking JS).

```
TTFB slow  → SSR/API latency → check rendering strategy, DB queries, cold starts
TTFB fast  → Asset/render problem → check image sizes, JS bundle, render-blocking CSS
```

#### Step 3: Check What Changed in the Deploy

```bash
git diff HEAD~1..HEAD -- package.json  # new heavy dependency?
git log --oneline -10                  # what changed?
ANALYZE=true next build                # bundle size regression?
```

Common culprits after a deploy:

- A new npm package was imported globally (added to the main bundle)
- A Server Component was accidentally changed to Client Component
- A static page was switched to SSR unintentionally
- An image was added without using `<Image>` optimization
- A font was added without `next/font` (render-blocking)

#### Step 4: Fix Based on Finding

| Root Cause              | Fix                                                |
| ----------------------- | -------------------------------------------------- |
| Large JS bundle         | `next/dynamic` lazy load, move to Server Component |
| Slow TTFB (SSR)         | Convert to ISR/SSG if content allows               |
| Unoptimized images      | Use `<Image>` with `priority` for LCP element      |
| Render-blocking font    | Switch to `next/font`                              |
| Cold start (serverless) | Warm-up routes or switch to edge runtime           |
| No CDN                  | Configure caching headers or use Vercel/CDN        |

---

### What to Listen For

- Starts with measurement before guessing a cause
- Separates server-side (TTFB) from client-side problems
- Uses the git diff / bundle analyzer to check what changed in the specific deploy

### Follow-up Questions

- How would you set up performance regression detection in CI so this doesn't happen silently again?
- What is the difference between lab data (Lighthouse) and field data (CrUX), and why does it matter here?
- How would you investigate if it's a CDN cache miss causing the TTFB spike?

### Red Flags

- Immediately starts changing code without measuring first
- Cannot distinguish TTFB from client-side rendering time
- Doesn't know about bundle analysis or how to check what changed

---

## 2. A Dashboard Page Freezes When Filtering Large Data

### Question

Users report that clicking a filter dropdown on a dashboard freezes the page for 2–3 seconds whenever the dataset is large (5,000+ rows). The filter triggers a re-render of a React table component. How do you fix this?

### Target Stack / Domain

React, Performance, Virtualization, Concurrency

### Difficulty

Intermediate

### Estimated Discussion Time

10–12 minutes

---

### Expected Answer

#### Diagnose First

```tsx
// Check: is the freeze from re-rendering too many DOM nodes,
// or from the filter computation itself?

// Chrome DevTools → Performance tab → record while clicking the filter
// Look for: long scripting tasks, many component renders in the flame chart
```

#### Root Cause 1: Rendering All 5,000 Rows in the DOM

Rendering thousands of DOM nodes is the most common cause. The fix is **virtualization** — only render rows currently visible in the viewport.

```tsx
import { FixedSizeList } from "react-window";

// ❌ Renders all 5000 rows — DOM is massive
{
  filteredRows.map((row) => <TableRow key={row.id} data={row} />);
}

// ✅ Only renders ~15–20 visible rows at a time
<FixedSizeList
  height={600}
  itemCount={filteredRows.length}
  itemSize={50}
  width="100%"
>
  {({ index, style }) => <TableRow style={style} data={filteredRows[index]} />}
</FixedSizeList>;
```

For tables specifically, consider `TanStack Virtual` (framework-agnostic virtualization with full table support).

#### Root Cause 2: Expensive Filter Computation on Every Render

```tsx
// ❌ Recomputed on every keystroke or parent re-render
const filteredRows = rows.filter((r) =>
  r.name.toLowerCase().includes(query.toLowerCase()),
);

// ✅ Only recomputed when rows or query changes
const filteredRows = useMemo(
  () => rows.filter((r) => r.name.toLowerCase().includes(query.toLowerCase())),
  [rows, query],
);
```

#### Root Cause 3: Filter Blocks the UI Thread (Blocking Interaction)

For very large datasets, even `useMemo` runs synchronously and blocks the main thread during the computation. Use `useTransition` to mark the update as non-urgent so React can keep the UI responsive.

```tsx
const [isPending, startTransition] = useTransition();
const [query, setQuery] = useState("");
const [deferredQuery, setDeferredQuery] = useState("");

const handleChange = (value: string) => {
  setQuery(value); // Update input immediately (urgent)
  startTransition(() => {
    setDeferredQuery(value); // Defer the heavy filter update
  });
};

const filteredRows = useMemo(
  () => rows.filter((r) => r.name.includes(deferredQuery)),
  [rows, deferredQuery],
);

// Show spinner while transition is pending
{
  isPending && <Spinner />;
}
```

Alternatively, `useDeferredValue` achieves the same deferral pattern:

```tsx
const deferredQuery = useDeferredValue(query);
```

#### Root Cause 4: Filter Runs on the Client — Move It to the Server

If the dataset is fetched from an API, pass the filter as a query param and let the server filter instead of sending 5,000 rows to the browser.

```tsx
// Instead of: fetch all rows → filter in client
// Do: fetch only the matching rows
const { data } = useQuery({
  queryKey: ["rows", query],
  queryFn: () => fetch(`/api/rows?search=${query}`).then((r) => r.json()),
});
```

---

### What to Listen For

- Identifies virtualization as the primary fix for large lists
- Knows `useTransition` / `useDeferredValue` for non-blocking UI updates
- Considers server-side filtering as an architectural alternative
- Does not immediately reach for `React.memo` without understanding the real bottleneck

### Follow-up Questions

- When would server-side filtering be preferable over client-side filtering?
- What is the difference between `useTransition` and `useDeferredValue`?
- How does `react-window` know which items to render without measuring every row?

### Red Flags

- Says "add `React.memo`" without understanding the DOM size is the root issue
- Does not know about virtualization libraries at all
- Proposes debouncing alone — debouncing delays the freeze; it doesn't eliminate it

---

## 3. Your App's Time to Interactive Is High — Too Much JavaScript

### Question

Your Next.js app has a Time to Interactive (TTI) of 8 seconds on a mid-range mobile device. Lighthouse flags "Reduce JavaScript execution time" as the top opportunity. What is your optimization strategy?

### Target Stack / Domain

Next.js, Bundle Optimization, Mobile Performance

### Difficulty

Intermediate

### Estimated Discussion Time

10–12 minutes

---

### Expected Answer

High TTI on mobile usually means too much JavaScript is being parsed, compiled, and executed before the page becomes interactive. Mobile CPUs are roughly 4–6x slower than desktop at JS execution.

#### Step 1: Identify What's Large

```bash
ANALYZE=true next build
# Look in the bundle analyzer for:
# - Large node_modules in the client bundle
# - Duplicated packages (e.g., two versions of lodash)
# - Libraries that could be Server Components (no browser API usage)
```

#### Step 2: Move Code to the Server (Zero Client Cost)

In the App Router, any component without `'use client'` runs only on the server. Heavy data transformation, markdown parsing, date formatting — none of it needs to ship to the browser.

```tsx
// ❌ Heavy parser in the client bundle
"use client";
import { marked } from "marked"; // ~40KB in client bundle
export default function Post({ markdown }: { markdown: string }) {
  return <div dangerouslySetInnerHTML={{ __html: marked(markdown) }} />;
}

// ✅ Runs on server — zero bytes added to client JS
// No directive — Server Component
import { marked } from "marked";
export default function Post({ markdown }: { markdown: string }) {
  const html = marked(markdown);
  return <div dangerouslySetInnerHTML={{ __html: html }} />;
}
```

#### Step 3: Code Split with `next/dynamic`

Defer non-critical UI until after the page is interactive:

```tsx
// ❌ Rich text editor loaded on every page — huge bundle
import RichEditor from "react-quill";

// ✅ Only loaded when the edit mode is triggered
const RichEditor = dynamic(() => import("react-quill"), {
  ssr: false,
  loading: () => <Textarea />, // lightweight placeholder
});
```

#### Step 4: Replace Heavy Dependencies

| Replaced With               | Instead Of    | Savings |
| --------------------------- | ------------- | ------- |
| `date-fns` (tree-shakeable) | `moment.js`   | ~60KB   |
| `dayjs`                     | `moment.js`   | ~65KB   |
| Native `fetch`              | `axios`       | ~12KB   |
| `nanoid`                    | `uuid`        | ~3KB    |
| Individual lodash imports   | Full `lodash` | ~65KB   |

#### Step 5: Load Third-Party Scripts Lazily

```tsx
import Script from "next/script";

// ❌ Blocking — delays TTI
<script src="https://analytics.example.com/script.js" />

// ✅ Loads after page is interactive
<Script src="https://analytics.example.com/script.js" strategy="lazyOnload" />

// ✅ Or load after first user interaction
<Script src="https://maps.googleapis.com/..." strategy="afterInteractive" />
```

#### Step 6: Tree-Shake Correctly

```ts
// ❌ Prevents tree-shaking of entire library
import * as _ from "lodash";

// ✅ Imports only the used function (~3KB vs ~70KB)
import groupBy from "lodash/groupBy";
```

---

### What to Listen For

- Distinguishes JS parse/compile cost from network transfer size
- Leads with Server Components as the highest-leverage fix in App Router
- Knows about `strategy` prop on `next/script`
- Considers both code splitting and dependency replacement

### Follow-up Questions

- How does JavaScript bundle size affect mobile users differently from desktop users?
- What does `sideEffects: false` in `package.json` enable for tree shaking?
- How would you enforce bundle size limits in CI to catch regressions?

### Red Flags

- Only suggests lazy loading without addressing heavy dependencies
- Doesn't know what the App Router Server Component model means for bundle size
- Cannot explain why parsing and execution cost matters beyond just download size

---

## 4. A Product Listing Page Has a High CLS Score

### Question

Your product listing page has a CLS (Cumulative Layout Shift) score of 0.35 — well above the 0.1 threshold. Users see content jumping around as the page loads. How do you identify and fix the causes?

### Target Stack / Domain

Next.js, Core Web Vitals, CSS, Images

### Difficulty

Foundational

### Estimated Discussion Time

8–10 minutes

---

### Expected Answer

CLS measures unexpected visual movement. A score of 0.35 means significant content shifting is happening after the initial render.

#### Diagnosing the Source

```bash
# Chrome DevTools → Performance → record page load
# Look for "Layout Shift" events with high score in the timeline
# Click a shift event to see which elements moved and why

# Or use WebPageTest / Lighthouse → "Avoid large layout shifts" audit
# Shows the specific elements responsible for the highest shift scores
```

#### Common Causes and Fixes

**1. Images Without Reserved Dimensions**

The most common cause. The browser has no idea how tall the image is until it loads, so surrounding content shifts when it appears.

```tsx
// ❌ Image loads, content jumps down
<img src="/product.jpg" alt="Product" />

// ✅ Browser reserves the exact space before the image loads
import Image from "next/image";
<Image src="/product.jpg" alt="Product" width={400} height={300} />

// ✅ For fill layout: parent must have explicit dimensions
<div style={{ position: "relative", height: 300 }}>
  <Image src="/product.jpg" alt="Product" fill style={{ objectFit: "cover" }} />
</div>
```

**2. Custom Fonts Causing FOUT (Flash of Unstyled Text)**

Fallback font renders, then the custom font loads and reflowing layout causes CLS.

```tsx
// ❌ External @font-face or <link> for fonts — uncontrolled FOUT
<link href="https://fonts.googleapis.com/css2?family=Inter" rel="stylesheet" />;

// ✅ next/font controls fallback metrics to prevent layout shift
import { Inter } from "next/font/google";
const inter = Inter({
  subsets: ["latin"],
  display: "swap", // still shows text during load
  adjustFontFallback: true, // adjusts fallback font metrics to match Inter
});
```

**3. Dynamically Injected Content Above Existing Content**

Cookie banners, sale banners, and alert notifications that push content down.

```tsx
// ❌ Banner renders after page load, pushes product grid down
{showCookieBanner && <CookieBanner />}

// ✅ Reserve the space in advance
<div style={{ minHeight: showCookieBanner ? "auto" : 56 }}>
  {showCookieBanner && <CookieBanner />}
</div>

// ✅ Or position it fixed/sticky so it overlays rather than shifts content
<div style={{ position: "fixed", bottom: 0, width: "100%" }}>
  {showCookieBanner && <CookieBanner />}
</div>
```

**4. Skeleton Screens That Don't Match Real Content Size**

If skeleton placeholders have different dimensions from the real content, a shift occurs when data loads in.

```tsx
// ❌ Skeleton is 40px tall but real content is 80px — shift on load
{
  isLoading ? <div className="skeleton h-10" /> : <ProductCard data={data} />;
}

// ✅ Skeleton should match final content dimensions exactly
{
  isLoading ? <ProductCardSkeleton /> : <ProductCard data={data} />;
}
// ProductCardSkeleton has identical dimensions as ProductCard
```

---

### What to Listen For

- Immediately mentions image dimensions as the most common CLS source
- Knows `next/font` with `adjustFontFallback` prevents font-related CLS
- Understands that injecting content above existing content causes shifts
- Mentions measuring with DevTools before fixing

### Follow-up Questions

- What is the CLS calculation formula, and why does an early shift score higher than a late one?
- How does `display: swap` on a font cause CLS, and how does `next/font` mitigate it?
- Can a shift that happens after user interaction still count toward CLS?

### Red Flags

- Cannot name more than one cause of layout shift
- Does not know about `adjustFontFallback` in `next/font`
- Thinks adding `lazy` to images always fixes CLS (lazy loading can actually worsen LCP)

---

## 5. API Calls Are Waterfall — Multiple Sequential Fetches on Page Load

### Question

A user profile page makes four sequential API calls on load: fetch user → fetch user's followers → fetch user's posts → fetch post count. Each takes 200ms. Total load time: ~800ms of pure network waterfall. How do you fix this?

### Target Stack / Domain

Next.js, Data Fetching, React, TanStack Query

### Difficulty

Intermediate

### Estimated Discussion Time

10 minutes

---

### Expected Answer

Sequential fetches (waterfall) are one of the most impactful and fixable performance problems. The goal is **parallelization**.

#### Solution 1: Parallel Fetch on the Server (App Router)

In Server Components, fire all requests in parallel with `Promise.all`:

```tsx
// ❌ Waterfall — each awaits the previous (800ms total)
export default async function ProfilePage({
  params,
}: {
  params: { id: string };
}) {
  const user = await fetchUser(params.id); // 200ms
  const followers = await fetchFollowers(params.id); // 200ms
  const posts = await fetchPosts(params.id); // 200ms
  const count = await fetchPostCount(params.id); // 200ms
  // Total: ~800ms
}

// ✅ Parallel — all fire at once (~200ms total)
export default async function ProfilePage({
  params,
}: {
  params: { id: string };
}) {
  const [user, followers, posts, count] = await Promise.all([
    fetchUser(params.id),
    fetchFollowers(params.id),
    fetchPosts(params.id),
    fetchPostCount(params.id),
  ]);
  // Total: ~200ms
}
```

#### Solution 2: Split into Components with Parallel Suspense (App Router)

If sections of the page are genuinely independent, render them in parallel suspense boundaries so each section loads as soon as its own data is ready:

```tsx
// Each async Server Component fetches its own data independently
export default function ProfilePage({ params }: { params: { id: string } }) {
  return (
    <div>
      <Suspense fallback={<UserSkeleton />}>
        <UserHeader userId={params.id} /> {/* fetches user */}
      </Suspense>
      <Suspense fallback={<PostsSkeleton />}>
        <PostsList userId={params.id} /> {/* fetches posts */}
      </Suspense>
      <Suspense fallback={<FollowersSkeleton />}>
        <FollowerCount userId={params.id} /> {/* fetches followers */}
      </Suspense>
    </div>
  );
}
```

Each section starts fetching in parallel on the server. The page streams HTML to the browser — users see content sections appear progressively as they resolve.

#### Solution 3: TanStack Query with Parallel Queries (Client-Side)

```tsx
// useQueries fires all queries simultaneously
const results = useQueries({
  queries: [
    { queryKey: ["user", id], queryFn: () => fetchUser(id) },
    { queryKey: ["followers", id], queryFn: () => fetchFollowers(id) },
    { queryKey: ["posts", id], queryFn: () => fetchPosts(id) },
    { queryKey: ["postCount", id], queryFn: () => fetchPostCount(id) },
  ],
});
const [userResult, followersResult, postsResult, countResult] = results;
```

#### Solution 4: Backend for Frontend (BFF) — Solve at the API Layer

If the four calls always go together, create an aggregated endpoint that combines them server-side — one network round trip instead of four.

```ts
// GET /api/profile/:id → returns { user, followers, posts, postCount }
// Executed on a fast internal network, not over the public internet
export async function GET(
  req: Request,
  { params }: { params: { id: string } },
) {
  const [user, followers, posts, count] = await Promise.all([
    db.users.findById(params.id),
    db.followers.countFor(params.id),
    db.posts.findByUser(params.id),
    db.posts.countByUser(params.id),
  ]);
  return Response.json({ user, followers, posts, count });
}
```

---

### What to Listen For

- Immediately identifies waterfall as the problem and parallelism as the fix
- Knows `Promise.all` for parallel async in Server Components
- Understands Suspense boundaries as a streaming parallelism tool
- Mentions BFF/aggregated endpoints as an architectural option

### Follow-up Questions

- What happens if one of the parallel fetches fails — how do `Promise.all` and `Promise.allSettled` differ?
- How does Next.js HTTP request memoization (`cache`) help when the same fetch is called in multiple Server Components?
- How would you handle a case where fetch B genuinely depends on data from fetch A?

### Red Flags

- Does not identify the waterfall pattern at all
- Suggests only client-side solutions without mentioning Server Components
- Does not know `Promise.all` exists or conflates it with `Promise.race`

---

## 6. Infinite Scroll List Re-renders Every Item on New Page Load

### Question

You have an infinite scroll feed. Every time a new page of items loads, the entire list re-renders — including all previously loaded items. Users on slow devices notice the jank. How do you fix it?

### Target Stack / Domain

React, TanStack Query, Virtualization, Memoization

### Difficulty

Intermediate

### Estimated Discussion Time

8–10 minutes

---

### Expected Answer

#### Root Cause Diagnosis

When new items are appended to a list and the parent state changes, all child components re-render by default. For an infinite scroll with hundreds of accumulated items, this is a significant performance problem.

#### Fix 1: Memoize List Items with `React.memo`

```tsx
// ❌ Every render of the parent re-renders all FeedItem instances
const FeedItem = ({ item }: { item: Post }) => <div>{item.title}</div>;

// ✅ Only re-renders if this specific item's props change
const FeedItem = React.memo(({ item }: { item: Post }) => (
  <div>{item.title}</div>
));
```

**Important:** `React.memo` uses shallow comparison. If `item` is a new object reference on every render even though the data hasn't changed, the memo is ineffective. Ensure stable references from TanStack Query's cache.

#### Fix 2: Virtualize the List

Even with memoization, mounting hundreds of DOM nodes degrades scroll performance. Virtualization ensures only visible items exist in the DOM:

```tsx
import { useVirtualizer } from "@tanstack/react-virtual";

const parentRef = useRef<HTMLDivElement>(null);

const virtualizer = useVirtualizer({
  count: allItems.length,
  getScrollElement: () => parentRef.current,
  estimateSize: () => 80, // estimated row height in px
});

return (
  <div ref={parentRef} style={{ overflow: "auto", height: 600 }}>
    <div style={{ height: virtualizer.getTotalSize() }}>
      {virtualizer.getVirtualItems().map((virtualRow) => (
        <FeedItem
          key={allItems[virtualRow.index].id}
          style={{ transform: `translateY(${virtualRow.start}px)` }}
          item={allItems[virtualRow.index]}
        />
      ))}
    </div>
  </div>
);
```

#### Fix 3: Stable Data Source from TanStack Query

`useInfiniteQuery` accumulates pages in its cache. The `data.pages` array is stable — already-fetched pages do not get new references when new pages load:

```tsx
const { data, fetchNextPage } = useInfiniteQuery({
  queryKey: ["feed"],
  queryFn: ({ pageParam = 0 }) => fetchFeed({ page: pageParam }),
  getNextPageParam: (lastPage) => lastPage.nextCursor,
});

// Flatten pages — TanStack Query keeps already-fetched pages stable
const allItems = useMemo(
  () => data?.pages.flatMap((page) => page.items) ?? [],
  [data?.pages],
);
```

#### Fix 4: Windowing + Triggered Fetch at the Bottom

```tsx
// Trigger next page load when the user nears the bottom
const { ref: bottomRef, inView } = useInView();

useEffect(() => {
  if (inView && hasNextPage && !isFetchingNextPage) {
    fetchNextPage();
  }
}, [inView, hasNextPage, isFetchingNextPage, fetchNextPage]);

// Attach to a sentinel element at the end of the list
<div ref={bottomRef} />;
```

---

### What to Listen For

- Identifies that virtualization is the scalable long-term fix
- Knows `React.memo` alone is not enough without stable references
- Familiar with `useInfiniteQuery` pattern and TanStack Virtual
- Understands the difference between "don't re-render" and "don't mount"

### Follow-up Questions

- `React.memo` does a shallow comparison — what problem arises if post objects include a nested comments array that is recreated on each fetch?
- How does `useInView` from `react-intersection-observer` work under the hood?
- What is the difference between fixed-size and variable-size virtualization, and when do you need the latter?

### Red Flags

- Suggests only `React.memo` without mentioning virtualization
- Does not know about `useInfiniteQuery`
- Thinks loading more items will always cause jank with no knowledge of virtualization

---

## 7. Server Response Is Slow — N+1 Query Problem

### Question

A `/api/posts` route returns a list of 50 blog posts. Each post includes the author's name. In production, this endpoint takes 3–4 seconds. In development, with 10 posts, it was fine. What is likely happening, and how do you fix it?

### Target Stack / Domain

Node.js, API Design, Database, Performance

### Difficulty

Intermediate

### Estimated Discussion Time

8–10 minutes

---

### Expected Answer

#### The N+1 Problem

This is a classic **N+1 query problem**. The code fetches 50 posts (1 query) and then for each post fetches the author separately (50 more queries) — 51 total database round trips instead of 1 or 2.

```ts
// ❌ N+1 — 1 query for posts + 50 queries for authors = 51 queries
export async function GET() {
  const posts = await db.posts.findMany(); // 1 query

  const postsWithAuthors = await Promise.all(
    posts.map(async (post) => {
      const author = await db.users.findById(post.authorId); // 1 query per post ❌
      return { ...post, author };
    }),
  );

  return Response.json(postsWithAuthors);
}
```

Each DB round trip adds latency. At 50 posts with 5ms per query: 250ms+ just in DB calls, plus connection overhead in a serverless environment.

#### Fix 1: JOIN / Include at the Database Level (Best)

Let the database engine do the join in a single query:

```ts
// ✅ Prisma — single query with JOIN
const posts = await prisma.post.findMany({
  include: { author: true }, // SQL JOIN — 1 query total
});

// ✅ Raw SQL equivalent
SELECT posts.*, users.name AS author_name
FROM posts
JOIN users ON posts.author_id = users.id;
```

#### Fix 2: Batch the Author Lookups (DataLoader Pattern)

When a JOIN is not possible (e.g., author data comes from a different service), batch all IDs into a single request:

```ts
// ✅ 2 queries instead of 51: one for posts, one for all needed authors
const posts = await db.posts.findMany();
const authorIds = [...new Set(posts.map((p) => p.authorId))];
const authors = await db.users.findManyByIds(authorIds); // 1 query for all authors

const authorMap = new Map(authors.map((a) => [a.id, a]));
const result = posts.map((p) => ({ ...p, author: authorMap.get(p.authorId) }));
```

The **DataLoader** library (from Facebook/GraphQL) was built specifically for this pattern and adds batching + per-request caching automatically.

#### Fix 3: Add Query Logging to Catch N+1 Early

```ts
// Prisma — log all queries in development
const prisma = new PrismaClient({
  log: ["query", "warn", "error"],
});
// Or use prisma.$on("query", ...) to detect when similar queries repeat in a loop
```

---

### What to Listen For

- Correctly identifies the N+1 pattern without being told
- Leads with JOIN/include as the primary fix
- Knows the DataLoader batching pattern for cross-service scenarios
- Mentions adding logging/monitoring to catch this early

### Follow-up Questions

- How does the DataLoader library prevent N+1 in a GraphQL resolver context?
- What is the risk of using `SELECT *` in an ORM `include` for a table with many columns?
- How would you use Prisma's `select` to return only the fields needed and reduce payload size?

### Red Flags

- Does not recognize the N+1 pattern — thinks the fix is caching or scaling horizontally
- Suggests adding Redis cache as the first fix without fixing the root cause
- Does not know what a database JOIN is or how ORM eager loading works

---

## 8. A Client-Side Navigation Causes a Full Page-Level Re-fetch

### Question

In your Next.js App Router application, navigating between two pages that share the same layout causes the layout to re-fetch its data and visually flicker every time. How do you fix this?

### Target Stack / Domain

Next.js App Router, Layouts, Caching, Data Fetching

### Difficulty

Intermediate

### Estimated Discussion Time

8 minutes

---

### Expected Answer

#### The Root Cause

In the App Router, shared layouts (`layout.tsx`) are **not remounted on navigation between routes within the same layout segment**. However, if the layout fetches data on every render — for example due to `cache: 'no-store'` or no caching — it will re-fetch on every navigation even though the component itself persists.

```tsx
// ❌ Layout re-fetches on every navigation because no caching
export default async function DashboardLayout({ children }) {
  const user = await fetch("/api/me", { cache: "no-store" }).then((r) =>
    r.json(),
  );
  return (
    <div>
      <Sidebar user={user} />
      {children}
    </div>
  );
}
```

#### Fix 1: Cache the Layout's Data Fetch

```tsx
// ✅ Cached for up to 60 seconds — no re-fetch on client navigation
export default async function DashboardLayout({ children }) {
  const user = await fetch("/api/me", { next: { revalidate: 60 } }).then((r) =>
    r.json(),
  );
  return (
    <div>
      <Sidebar user={user} />
      {children}
    </div>
  );
}
```

#### Fix 2: Use React's `cache()` for Request Memoization Within a Render

When the same fetch is needed in both the layout and its child pages, wrap it in `cache()` to deduplicate:

```tsx
// lib/data.ts
import { cache } from "react";

export const getUser = cache(async () => {
  return fetch("/api/me").then((r) => r.json());
});

// Used in both layout and child pages — only fetched once per request
// layout.tsx
const user = await getUser();
// page.tsx
const user = await getUser(); // reuses the same promise, no second HTTP call
```

#### Fix 3: Understand the Router Cache (Client-Side)

Next.js App Router maintains a **client-side Router Cache** that stores rendered Server Component payloads. By default, navigating back to a previously visited page re-uses this cache without refetching.

- **Static segments**: cached for 5 minutes by default
- **Dynamic segments**: cached for 30 seconds by default
- Use `router.refresh()` to manually invalidate the client cache for the current page

```tsx
"use client";
import { useRouter } from "next/navigation";

const router = useRouter();
// After a mutation, invalidate the cache to see fresh data
router.refresh();
```

---

### What to Listen For

- Understands layout persistence vs data refetch as separate concepts
- Knows the `cache()` function for request deduplication within a single render pass
- Aware of Next.js client-side Router Cache behavior
- Knows `router.refresh()` for programmatic cache invalidation

### Follow-up Questions

- What is the difference between the Next.js Data Cache (server), the Request Memoization cache, and the Router Cache (client)?
- When would you call `revalidatePath()` vs `router.refresh()`?
- If a layout and a child page both call `getUser()` via `cache()`, how many HTTP requests go to `/api/me`?

### Red Flags

- Thinks layouts re-mount on every navigation (misunderstands the App Router model)
- Has never heard of React's `cache()` function for deduplication
- Cannot distinguish server-side caching from client-side Router Cache

---

## 9. Third-Party Scripts Are Blocking Page Interactivity

### Question

Your analytics, A/B testing, and support chat scripts are slowing down your Next.js pages significantly. Lighthouse flags these as render-blocking or main-thread-heavy. What is your strategy for managing third-party scripts?

### Target Stack / Domain

Next.js, Web Performance, Third-Party Scripts

### Difficulty

Foundational

### Estimated Discussion Time

6–8 minutes

---

### Expected Answer

Third-party scripts are among the hardest performance problems because you don't control their size or execution behavior. The goal is to load them at the right time with the right priority.

#### Use `next/script` with Appropriate Strategy

```tsx
import Script from "next/script";

// ❌ Naive — blocks HTML parsing
<script src="https://analytics.example.com/script.js" />

// ✅ afterInteractive — loads after page becomes interactive (default for analytics)
<Script src="https://analytics.example.com/script.js" strategy="afterInteractive" />

// ✅ lazyOnload — loads during idle time (good for low-priority scripts like chat widgets)
<Script src="https://support-chat.example.com/widget.js" strategy="lazyOnload" />

// ✅ beforeInteractive — only for critical scripts that MUST run before hydration
// (rare — fonts, polyfills; avoid for analytics)
<Script src="/critical-polyfill.js" strategy="beforeInteractive" />

// ✅ worker — experimental: runs script in a Web Worker (off main thread)
<Script src="https://heavy-lib.example.com/lib.js" strategy="worker" />
```

#### Load Chat Widgets on Demand

```tsx
// ❌ Chat widget script loaded for all users, even those who never open it
<Script src="https://chat.example.com/widget.js" strategy="lazyOnload" />;

// ✅ Load the script only after the user explicitly requests support
const [chatLoaded, setChatLoaded] = useState(false);

const openChat = () => {
  setChatLoaded(true); // triggers script load
};

{
  chatLoaded && (
    <Script
      src="https://chat.example.com/widget.js"
      onLoad={() => window.ChatWidget?.open()}
    />
  );
}
<button onClick={openChat}>Contact Support</button>;
```

#### Use a Tag Manager with Performance Awareness

If you must load many third-party scripts, route them through a tag manager (GTM) configured to load asynchronously and fire on specific triggers (e.g., scroll, click) rather than on page load.

---

### What to Listen For

- Knows the four `next/script` strategies and their loading timing
- Separates high-priority scripts (`afterInteractive`) from low-priority (`lazyOnload`)
- Mentions load-on-demand pattern for non-critical widgets
- Understands that Web Worker strategy offloads execution from the main thread

### Follow-up Questions

- How would you measure the actual impact of a specific third-party script on your TTI?
- What is Partytown (used by the `worker` strategy) and how does it work?
- How do you balance the business requirement to always have analytics running vs the performance cost?

### Red Flags

- Doesn't know `next/script` exists and suggests raw `<script>` tags
- Treats all scripts the same regardless of business importance
- Cannot explain what "render-blocking" means at the browser level

---

## 10. Memory Leak — Component Holds References After Unmount

### Question

Users on your SPA report that the app becomes slow and unresponsive after browsing for 10–15 minutes, especially after visiting a data-heavy dashboard. DevTools memory snapshots show the heap growing steadily. What do you look for and how do you fix it?

### Target Stack / Domain

React, Browser Memory, useEffect, Subscriptions

### Difficulty

Intermediate

### Estimated Discussion Time

10 minutes

---

### Expected Answer

A growing heap that doesn't stabilize after navigation indicates a **memory leak** — references are being retained that prevent garbage collection.

#### How to Diagnose

```
Chrome DevTools → Memory tab:
1. Take a heap snapshot before navigating to the dashboard
2. Navigate to the dashboard, interact with it, navigate away
3. Force garbage collection (trash icon in Memory tab)
4. Take a second snapshot
5. Compare snapshots — look for objects that should be gone but are still retained

Focus on: detached DOM trees, event listener references, retained closures
```

#### Most Common Causes in React

**1. Uncleared Subscriptions / Intervals in `useEffect`**

```tsx
// ❌ WebSocket subscription never cleaned up — stays active forever
useEffect(() => {
  const ws = new WebSocket("wss://api.example.com/live");
  ws.onmessage = (event) => setData(JSON.parse(event.data));
  // No cleanup — ws stays open even after component unmounts ❌
}, []);

// ✅ Return a cleanup function
useEffect(() => {
  const ws = new WebSocket("wss://api.example.com/live");
  ws.onmessage = (event) => setData(JSON.parse(event.data));
  return () => ws.close(); // ✅ Closed when component unmounts
}, []);

// ❌ Interval keeps ticking and calling setData after unmount
useEffect(() => {
  const id = setInterval(() => fetchData().then(setData), 5000);
  // No cleanup ❌
}, []);

// ✅
useEffect(() => {
  const id = setInterval(() => fetchData().then(setData), 5000);
  return () => clearInterval(id); // ✅
}, []);
```

**2. State Update on Unmounted Component**

```tsx
// ❌ Async fetch completes after unmount — setState on dead component
useEffect(() => {
  fetchDashboardData().then((data) => setData(data)); // might run after unmount
}, []);

// ✅ Use AbortController to cancel in-flight requests on unmount
useEffect(() => {
  const controller = new AbortController();

  fetch("/api/dashboard", { signal: controller.signal })
    .then((r) => r.json())
    .then((data) => setData(data))
    .catch((err) => {
      if (err.name !== "AbortError") throw err; // Ignore expected abort
    });

  return () => controller.abort(); // ✅ Cancel request on unmount
}, []);
```

**3. Event Listeners Added to `window` or `document`**

```tsx
// ❌ Listener accumulates on every render / mount
useEffect(() => {
  window.addEventListener("resize", handleResize);
  // No cleanup ❌
});

// ✅ Add once, remove on cleanup
useEffect(() => {
  window.addEventListener("resize", handleResize);
  return () => window.removeEventListener("resize", handleResize); // ✅
}, [handleResize]);
```

**4. Global Store Holding Component-Level Data**

If a Zustand or Redux store accumulates per-session data (e.g., adding items on each visit without ever clearing them), the store grows indefinitely.

```ts
// Reset slice when leaving a context
useEffect(() => {
  return () => {
    useDashboardStore.getState().reset(); // Clear store on unmount
  };
}, []);
```

---

### What to Listen For

- Knows how to use Chrome Memory DevTools (heap snapshots, GC, compare snapshots)
- Identifies cleanup functions in `useEffect` as the primary fix pattern
- Knows `AbortController` for cancelling async operations on unmount
- Considers global store accumulation as a non-obvious memory leak source

### Follow-up Questions

- React 18's Strict Mode calls `useEffect` cleanup and setup twice in development — how does this help catch memory leaks early?
- How does TanStack Query's `gcTime` (garbage collect time) help prevent memory growth from cached query data?
- What is a "detached DOM tree" in the memory profiler, and what typically causes it in React?

### Red Flags

- Has never used the Memory tab in DevTools
- Does not know that `useEffect` requires a cleanup function for subscriptions
- Suggests only restarting the browser or reducing component complexity without identifying the leak

---
