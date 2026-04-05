# Frontend Interview Questions & Expected Answers

---

## 1. Is `useState` synchronous or asynchronous?

### Question

Is `useState` synchronous or asynchronous?

### Expected Answer

`useState` updates are **asynchronous** — or more precisely, **batched and deferred**.

When you call a state setter (e.g., `setCount(1)`), React does **not** immediately update the state variable. Instead, it schedules a re-render. The new state value is only available **after** the component re-renders.

```jsx
const [count, setCount] = useState(0);

const handleClick = () => {
  setCount(1);
  console.log(count); // logs 0 or 1
};
```

**Why?**  
React batches multiple state updates together (especially in React 18+ with automatic batching) to avoid unnecessary re-renders. The state is updated before the next render, but not synchronously in the same execution tick.

**Key takeaway:** Never rely on reading state immediately after setting it. If you need to compute new state based on previous state, use the **functional updater form**:

```jsx
setCount((prev) => prev + 1); // ✅ Always uses latest state
```

---

## 2. Compare Two `setInterval` Implementations with `useState`

### Question

Given the following component, compare and explain the difference between **Solution 1** and **Solution 2**:

```tsx
const [count, setCount] = useState(0);
const intervalRef = useRef<NodeJS.Timeout | null>(null);

const startHold = () => {
  if (intervalRef.current) return;

  intervalRef.current = setInterval(() => {
    // setCount((prev) => prev + 1); // Solution 1
    // setCount(count + 1);          // Solution 2
  }, 100);
};

const stopHold = () => {
  if (intervalRef.current) {
    clearInterval(intervalRef.current);
    intervalRef.current = null;
  }
};
```

### Expected Answer

#### Solution 2 — `setCount(count + 1)` ❌ (Stale Closure Bug)

This approach captures the value of `count` **at the time `startHold` is called** — typically `0`. Because `setInterval`'s callback closes over that captured value and never updates, every tick calls `setCount(0 + 1)`, resulting in `count` being stuck at `1` no matter how long the button is held.

This is the classic **stale closure** problem: the callback holds a reference to the old `count` from its creation scope, not the current one.

#### Solution 1 — `setCount((prev) => prev + 1)` ✅ (Correct)

This uses the **functional updater form**. Instead of reading `count` directly, React passes the **latest state value** as `prev` into the callback on each call. This bypasses the closure issue entirely — the updater always receives the most up-to-date state regardless of when the interval was created.

#### Summary Table

|                                | Solution 1 (functional updater) | Solution 2 (direct value) |
| ------------------------------ | ------------------------------- | ------------------------- |
| Reads latest state             | ✅ Yes                          | ❌ No (stale closure)     |
| Works correctly in interval    | ✅ Yes                          | ❌ No                     |
| Safe for async/batched updates | ✅ Yes                          | ❌ No                     |

**Rule of thumb:** When the new state depends on the previous state, always use `setState(prev => ...)`.

---

## 3. Compare `useEffect` and `useLayoutEffect`

### Question

Compare `useEffect` and `useLayoutEffect`. What would happen if we used a `for` loop counting to infinity inside each?

### Expected Answer

#### Core Difference

|                       | `useEffect`                           | `useLayoutEffect`                           |
| --------------------- | ------------------------------------- | ------------------------------------------- |
| Timing                | Fires **after** paint (asynchronous)  | Fires **before** paint (synchronous)        |
| Blocks browser paint? | ❌ No                                 | ✅ Yes                                      |
| Use case              | Data fetching, subscriptions, logging | DOM measurements, preventing visual flicker |
| SSR safe?             | ✅ Yes                                | ⚠️ Causes warning on SSR                    |

**`useEffect`** runs after the browser has painted the screen. The user sees the render first, then side effects execute — making it non-blocking and safe for most use cases.

**`useLayoutEffect`** fires synchronously after all DOM mutations but **before** the browser paints. It's used when you need to read/write the DOM and prevent a visual flash (e.g., measuring element sizes, repositioning tooltips).

#### What Happens with an Infinite `for` Loop?

```js
// ❌ Dangerous in either hook
useEffect(() => {
  for (let i = 0; i < Infinity; i++) {
    /* ... */
  }
}, []);

useLayoutEffect(() => {
  for (let i = 0; i < Infinity; i++) {
    /* ... */
  }
}, []);
```

- **`useEffect` with infinite loop:** The browser **paints the UI first**, then freezes as the JavaScript thread gets stuck in the infinite loop. The page appears rendered but becomes completely unresponsive.

- **`useLayoutEffect` with infinite loop:** The browser **never paints at all**. Since `useLayoutEffect` runs synchronously before paint, the infinite loop blocks the entire rendering pipeline — resulting in a blank/white screen that never displays.

**In both cases the tab/page hangs**, but `useLayoutEffect` is more immediately visible because nothing renders at all.

---

## 4. Compare Zustand and Context API for State Management

### Question

Compare the state management architecture of Zustand and Context API. Why is Zustand more optimal?

### Expected Answer

#### Context API

React's built-in Context + `useReducer` is a common pattern for sharing state. However, it has a critical performance limitation:

**Every component that consumes a context re-renders whenever any part of that context value changes**, even if it only uses a small slice of the data.

```jsx
// If UserContext contains { name, theme, cart }
// A component reading only `theme` will still re-render when `cart` changes
const { theme } = useContext(UserContext); // ❌ Re-renders on all context changes
```

To mitigate this, you must split contexts manually, which becomes complex at scale.

#### Zustand

Zustand is a lightweight external store that uses **subscription-based selective re-rendering**:

```js
// Component only re-renders when `count` changes — not the whole store
const count = useStore((state) => state.count);
```

#### Comparison Table

| Feature                | Context API                  | Zustand                      |
| ---------------------- | ---------------------------- | ---------------------------- |
| Built-in               | ✅ Yes                       | ❌ Requires install          |
| Re-render scope        | All consumers of the context | Only subscribed components   |
| Selective subscription | ❌ Manual splitting required | ✅ Native via selector       |
| Boilerplate            | Medium (Provider, reducer)   | Low (define store directly)  |
| Async actions          | Requires middleware          | ✅ Native support            |
| DevTools               | ❌ No                        | ✅ Redux DevTools compatible |
| Works outside React    | ❌ No                        | ✅ Yes                       |

#### Why Zustand is More Optimal

1. **Granular re-renders:** Selectors prevent unnecessary re-renders — only components that subscribe to a changed slice of state will update.
2. **No Provider wrapping:** Zustand stores are module-level singletons, eliminating Provider nesting.
3. **Less boilerplate:** No need for `createContext`, `useReducer`, or wrapping every feature in a Provider.
4. **Scales better:** Large apps with many state slices don't require splitting contexts to maintain performance.

---

## 5. When Does a React Component Re-render, and How to Optimize?

### Question

In what cases will a React component re-render, and how do you optimize it?

### Expected Answer

#### When Does Re-render Occur?

A React component re-renders in the following cases:

1. **State changes** — `useState` or `useReducer` setter is called.
2. **Props change** — A parent passes a new/different prop value.
3. **Parent re-renders** — By default, when a parent re-renders, all its children re-render too (even if their props haven't changed).
4. **Context changes** — A consumed context value updates.
5. **`forceUpdate`** — Class component method (rarely used).

#### Optimization Strategies

| Technique         | Purpose                                                |
| ----------------- | ------------------------------------------------------ |
| `React.memo`      | Skips re-render if props are shallowly equal           |
| `useMemo`         | Memoizes expensive computed values                     |
| `useCallback`     | Memoizes function references to prevent prop changes   |
| State colocation  | Move state down to the component that needs it         |
| Context splitting | Separate frequently-changing and stable context values |
| Zustand selectors | Subscribe only to relevant state slices                |
| Virtualization    | Render only visible list items (e.g., `react-window`)  |

```jsx
// ❌ Without memo: re-renders every time parent renders
const Child = ({ value }) => <div>{value}</div>;

// ✅ With memo: only re-renders if `value` changes
const Child = React.memo(({ value }) => <div>{value}</div>);

// ✅ Stable callback reference
const handleClick = useCallback(() => doSomething(id), [id]);

// ✅ Memoized computation
const sorted = useMemo(() => items.sort(...), [items]);
```

**Important caveat:** Memoization has its own overhead. Only apply it when you've identified a real performance problem — premature optimization adds complexity without benefit.

---

## 6. The Role of `key` Props in React

### Question

Explain the role of `key` props in React and how React re-renders a list of items with and without `key`.

### Expected Answer

#### What is `key`?

The `key` prop is a **unique identifier** that helps React's **reconciliation algorithm** determine which items in a list have changed, been added, or been removed — avoiding unnecessary DOM mutations.

#### Without `key` (or with index as key)

```jsx
// ❌ No key / using index
items.map((item, index) => <Item key={index} data={item} />);
```

React matches elements **by position**. If you insert or remove an item, React incorrectly maps old component instances to new data positions. This causes:

- Stale component state (e.g., a controlled input retains old text)
- Unnecessary re-renders of unchanged items
- Visual bugs when components have internal state

**Example:** If you have a list `[A, B, C]` and prepend `D` → `[D, A, B, C]`:

- Without key: React thinks position 0 changed from A to D, rerenders all 4 items
- With stable key: React knows A, B, C are unchanged; only inserts D

#### With Stable `key`

```jsx
// ✅ Stable, unique key
items.map((item) => <Item key={item.id} data={item} />);
```

React can **match elements by identity** across renders. It only creates, destroys, or updates components that actually changed. This preserves component state and maximizes performance.

#### Key as Reset Mechanism

A change in `key` **forces React to unmount and remount** the component entirely — destroying old state. This can be intentionally used to reset a component:

```jsx
<ProfileForm key={userId} /> // Remounts fresh whenever userId changes
```

---

## 7. Tailwind CSS Compared to Other Style Systems, and the Dynamic Class Limitation

### Question

Compare Tailwind CSS with other styling approaches. Why can't Tailwind CSS generate dynamic classnames via string concatenation in Next.js (e.g., `ml-${index}`)?

### Expected Answer

#### Comparison

| Approach                        | Pros                                                                                   | Cons                                                  |
| ------------------------------- | -------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| **Tailwind CSS**                | Utility-first, no context switching, consistent design tokens, small production bundle | No true dynamic classes, verbose HTML, learning curve |
| **CSS Modules**                 | Scoped styles, works with any CSS syntax, true dynamic values                          | More files, no shared design tokens by default        |
| **Styled Components / Emotion** | Dynamic styles via props, co-located with component, full CSS support                  | Runtime overhead, larger bundle, slower SSR           |
| **Vanilla CSS**                 | Full control, zero overhead                                                            | No scoping, harder to maintain at scale               |
| **Inline styles**               | Truly dynamic values                                                                   | No pseudo-classes, no media queries, poor performance |

#### Why Dynamic Tailwind Classes Break

Tailwind works by **statically scanning source files at build time** to generate only the CSS classes that appear in your code. It uses regex/pattern matching — it does **not** execute your JavaScript.

```jsx
// ❌ This WILL NOT work — Tailwind never sees the full class name
<div className={`ml-${index}`} />

// At build time, Tailwind only sees the string template literal `ml-${index}`
// and cannot determine which values of `index` will be used.
// Result: no `ml-*` classes are generated → no styles applied.
```

#### The Fix: Use Complete Class Names

```jsx
// ✅ Safelist the classes explicitly or use a lookup map
const marginMap = ['ml-0', 'ml-1', 'ml-2', 'ml-4', 'ml-8'];
<div className={marginMap[index]} />

// ✅ Or use inline styles for truly dynamic values
<div style={{ marginLeft: `${index * 4}px` }} />
```

**Rule:** The complete Tailwind class name must appear as a literal string somewhere in your code. Never construct class names by concatenating partial strings.

---

## 8. How CSS Works in the Browser, and Why `backgroundImage` Degrades Performance

### Question

How does CSS work in the browser? Why does `backgroundImage` degrade web performance?

### Expected Answer

#### How CSS Works in the Browser (Rendering Pipeline)

1. **Parse HTML** → Build the **DOM** (Document Object Model)
2. **Parse CSS** → Build the **CSSOM** (CSS Object Model)
3. **Combine DOM + CSSOM** → Build the **Render Tree** (only visible nodes)
4. **Layout (Reflow)** → Calculate each element's position and size
5. **Paint** → Draw pixels for each element (colors, text, shadows, images)
6. **Composite** → Layer individual painted layers together on the GPU

Some CSS properties trigger different stages:

- **Layout change** (e.g., `width`, `margin`): Most expensive — triggers layout → paint → composite
- **Paint change** (e.g., `color`, `background-color`): Skips layout → paint → composite
- **Composite only** (e.g., `transform`, `opacity`): Cheapest — handled entirely on the GPU

#### Why `backgroundImage` Degrades Performance

`background-image` causes performance issues for several reasons:

1. **Triggers paint:** Every time the element is affected by a change, the browser must repaint the background image, which is a CPU-intensive operation.

2. **No GPU compositing:** Unlike `<img>` elements or elements using `transform`, `background-image` is not automatically promoted to its own compositor layer, so it cannot be handled by the GPU independently.

3. **Blocks rendering (if not preloaded):** The browser discovers `background-image` URLs only after parsing CSS — later than `<img>` tags which are discovered in HTML. This delays image loading and can cause layout shifts.

4. **No lazy loading:** Unlike `<img loading="lazy">`, CSS `background-image` has no native lazy loading — all background images begin loading regardless of whether they're in the viewport.

5. **Large images on mobile:** Without responsive handling (which is simpler with `<img srcset>`), a single large background image loads on all screen sizes.

#### Better Alternatives

```jsx
// ❌ backgroundImage — not GPU composited, no lazy load
<div style={{ backgroundImage: 'url(/hero.jpg)' }} />

// ✅ Use <img> with object-fit for performance + lazy loading
<img src="/hero.jpg" loading="lazy" style={{ objectFit: 'cover' }} />

// ✅ For animations — prefer transform/opacity (GPU composited)
// Instead of animating `left` or `background-position`, use:
transform: translateX(...)   // ✅ Compositor layer
opacity: 0 → 1              // ✅ Compositor layer
```

**Summary:** Prefer `<img>` with `object-fit: cover` over `background-image` wherever possible for better performance, lazy loading support, and accessibility.

---

## 9. JWT Role Management: Detecting Role Changes While the User is Active

### Question

If you manage authentication via JWT and store the user's role inside the token — what happens if an admin changes that role while the user is actively using the app? How can the system detect and prevent unauthorized actions?

### Expected Answer

#### The Core Problem

JWTs are **stateless and self-contained**. Once issued, the token is valid until it expires — the server does not track it. If a user's role is changed in the database, their existing token still carries the **old role** and the server has no way to know it's outdated — unless you build a mechanism for it.

```
User logs in  →  JWT issued with role: "editor"
Admin changes role to "viewer" in DB
User makes request  →  JWT still says "editor"  →  Server trusts it  ❌
```

---

#### Strategy 1: Short-Lived Access Tokens + Refresh Token Rotation (Recommended)

Keep the **access token TTL very short** (e.g., 5–15 minutes). Pair it with a longer-lived **refresh token** stored server-side (in a DB or Redis).

```
Access Token TTL:   5–15 minutes   (stateless JWT)
Refresh Token TTL:  7–30 days      (stored in server DB)
```

**Flow when role changes:**

1. Admin changes role in DB.
2. Server **invalidates or updates** the user's refresh token record.
3. When the current access token expires (within minutes), the client silently calls `/auth/refresh`.
4. Server checks the refresh token — sees the role has changed, issues a **new access token with the updated role**.
5. User's next request uses the correct role.

**Trade-off:** There's a window (up to the access token TTL) where the old role is still trusted. For most apps, 5–15 minutes is an acceptable delay.

---

#### Strategy 2: Token Blacklist / Revocation List

Maintain a server-side blacklist (e.g., in Redis) of invalidated `jti` (JWT ID) values.

```
When admin changes role:
  → Add user's current token jti to Redis blacklist
  → Set TTL = remaining token lifetime (auto-expires from cache)

On every API request:
  → Check if jti is in the blacklist
  → If yes → 401 Unauthorized → force re-login
```

```js
// Middleware pseudo-code
const jti = decodedToken.jti;
const isRevoked = await redis.get(`blacklist:${jti}`);
if (isRevoked) return res.status(401).json({ message: "Token revoked" });
```

**Trade-off:** Requires a Redis/cache lookup on every request — reintroduces some statefulness, but is fast (sub-millisecond with Redis).

---

#### Strategy 3: Re-validate Role on Sensitive Actions (Backend Guard)

For critical operations (e.g., deleting data, accessing admin panels), **do not rely solely on the JWT role claim**. Re-query the database to confirm the user's current role.

```js
// Instead of trusting JWT role directly:
const { userId } = decodedToken;
const user = await db.users.findById(userId); // Always fetch fresh role
if (user.role !== "admin")
  return res.status(403).json({ message: "Forbidden" });
```

**Trade-off:** Adds a DB query per sensitive request. Acceptable for high-privilege operations, but not scalable for every endpoint.

---

#### Strategy 4: Frontend Polling or WebSocket Push

Proactively inform the frontend that the user's session is invalidated.

- **Polling:** Frontend calls `/auth/me` or `/auth/validate` every N minutes. If the server returns a new role or a `401`, the app updates state or forces re-login.
- **WebSocket / SSE:** Server pushes a `role_changed` or `session_invalidated` event to the client in real time. The frontend clears the token and redirects to login.

```js
// Server-sent event example
eventSource.onmessage = (event) => {
  if (event.data === "session_invalidated") {
    clearTokens();
    redirectToLogin();
  }
};
```

---

#### Recommended Architecture (Defense in Depth)

In practice, combine multiple strategies:

| Layer             | Strategy                                       | Coverage                             |
| ----------------- | ---------------------------------------------- | ------------------------------------ |
| **Token TTL**     | Short-lived access tokens (5–15 min)           | Limits stale role window             |
| **Refresh flow**  | Re-issue token with updated role on refresh    | Picks up role change at next refresh |
| **Blacklist**     | Revoke token immediately for high-risk changes | Instant invalidation when needed     |
| **Backend guard** | Re-query DB for sensitive/privileged endpoints | Last line of defense                 |
| **Frontend push** | WebSocket/SSE for immediate UX feedback        | Smooth user experience               |

#### Key Insight for the Interview

> **"JWTs trade real-time accuracy for scalability."** The stateless nature is what makes JWTs fast and horizontally scalable — but you pay for it by losing instant revocation. The solution is not to abandon JWTs, but to design your token lifetime and refresh strategy so the staleness window is acceptable for your security requirements.

---

## 10. `type` vs `interface` in TypeScript — Which Should You Use for React Props?

### Question

What is the difference between `type` and `interface` in TypeScript, and which should you use when defining React component props?

### Expected Answer

Both `type` and `interface` can describe the shape of an object and are largely interchangeable for props. The practical differences come down to extension behavior, composability, and edge cases.

#### Key Differences

| Feature                    | `interface`                                         | `type`                      |
| -------------------------- | --------------------------------------------------- | --------------------------- |
| Extension                  | `extends` keyword, natural for OOP-like hierarchies | Intersection `&` operator   |
| Declaration merging        | ✅ Can be reopened and merged                       | ❌ Cannot be redeclared     |
| Union types                | ❌ Cannot describe a union directly                 | ✅ `type A = B \| C`        |
| Mapped / conditional types | ❌ Not supported                                    | ✅ Fully supported          |
| Error messages             | Often cleaner in IDE tooltips                       | Sometimes expands verbosely |

#### Declaration Merging — `interface`'s Unique Power

```ts
interface ButtonProps {
  label: string;
}
// Somewhere else in the codebase:
interface ButtonProps {
  disabled?: boolean; // ✅ Merges — no error
}
```

This is useful for extending third-party library types but can become confusing in application code.

#### When `type` Is Required

```ts
// Union — only possible with type
type Status = "idle" | "loading" | "success" | "error";

// Discriminated union for component variants
type ButtonProps =
  | { variant: "link"; href: string }
  | { variant: "submit"; onClick: () => void };
```

#### Practical Recommendation for React Props

- Use **`type`** for component props as the default. Unions and discriminated unions are very common in React, and `type` handles them naturally.
- Use **`interface`** when you intentionally want to allow extension from outside the component, or when patching library types via declaration merging.
- Pick one and stay consistent within the codebase — the choice matters far less than consistency.

```tsx
// ✅ Typical React component with type alias
type CardProps = {
  title: string;
  description?: string;
  onClick: () => void;
};

const Card = ({ title, description, onClick }: CardProps) => (
  <div onClick={onClick}>
    <h2>{title}</h2>
    {description && <p>{description}</p>}
  </div>
);
```

---

## 11. `unknown` vs `any` in TypeScript — Why Does It Matter?

### Question

What is the difference between `unknown` and `any` in TypeScript, and when should you use each?

### Expected Answer

Both `any` and `unknown` represent "a value whose type I don't know at this point," but they differ fundamentally in how TypeScript treats them afterward.

#### `any` — Disables Type Checking

```ts
let value: any = fetchSomething();

value.foo.bar.baz(); // ✅ TypeScript allows this — no error
value * 2; // ✅ No error
value.toUpperCase(); // ✅ No error, even if value is a number at runtime
```

`any` is a full escape hatch. TypeScript trusts you completely and will **not** catch mistakes. This makes it dangerous: bugs that would normally be caught at compile time silently reach production.

#### `unknown` — Forces You to Narrow First

```ts
let value: unknown = fetchSomething();

value.foo(); // ❌ Error: Object is of type 'unknown'
value * 2; // ❌ Error

// You must narrow the type before using it:
if (typeof value === "string") {
  console.log(value.toUpperCase()); // ✅ Safe — TypeScript knows it's a string here
}

if (value instanceof Error) {
  console.log(value.message); // ✅ Safe
}
```

`unknown` is type-safe. TypeScript forces you to prove what the value is before you can use it.

#### When To Use Each

| Situation                           | Recommendation                                             |
| ----------------------------------- | ---------------------------------------------------------- |
| API response or `JSON.parse` output | `unknown` — validate before trusting                       |
| Catch clause error (`catch (e)`)    | `unknown` (TypeScript 4+ default)                          |
| Migrating JS to TS in a hurry       | `any` as a temporary escape hatch, tracked with `// TODO`  |
| Third-party library with no types   | `any` or `unknown` depending on how much you trust the lib |
| Any new application code            | Never use `any` — use `unknown` or a proper type           |

```ts
// ❌ Unsafe — any hides the real bug
async function getUser(): Promise<any> {
  return fetch("/api/user").then((r) => r.json());
}

// ✅ Safe — forces callers to validate the shape
async function getUser(): Promise<unknown> {
  return fetch("/api/user").then((r) => r.json());
}

// ✅ Even better — parse and validate at the boundary
import { z } from "zod";
const UserSchema = z.object({ id: z.string(), name: z.string() });

async function getUser() {
  const raw = await fetch("/api/user").then((r) => r.json());
  return UserSchema.parse(raw); // throws if shape is wrong
}
```

**Key insight:** Treat `any` like a `// @ts-ignore` on the whole value. Reach for `unknown` whenever you don't control the data source — it keeps you honest and makes bugs surface at the boundary where you have the most context to handle them.

---

## 12. How Do You Type React Hooks Correctly in TypeScript?

### Question

What are common TypeScript typing mistakes when using `useState`, `useRef`, and `useReducer`? How do you type them correctly?

### Expected Answer

#### `useState` — Provide the Generic When Initial Value Is Misleading

```ts
// ❌ Infers never[] — unusable array
const [items, setItems] = useState([]);

// ✅ Explicit generic
const [items, setItems] = useState<string[]>([]);

// ❌ Infers null — can't assign a User later
const [user, setUser] = useState(null);

// ✅ Union to allow null before data loads
const [user, setUser] = useState<User | null>(null);
```

TypeScript cannot infer the right type from an empty or null initial value. Provide the generic explicitly any time the initial value under-specifies the intended type.

#### `useRef` — DOM Ref vs Mutable Value Container

`useRef` has two overloads in the React types with very different behavior:

```ts
// Overload 1: DOM node ref — initial value must be null
// ref.current is read-only (managed by React)
const inputRef = useRef<HTMLInputElement>(null);
// Usage: <input ref={inputRef} />

// Overload 2: Mutable container — initial value must NOT be null
// ref.current is writable
const timerRef = useRef<number>(0);
timerRef.current = window.setTimeout(...);
```

A common mistake is passing `null` when you need a mutable container, ending up with `RefObject<T>` instead of `MutableRefObject<T>`, and then getting type errors when trying to write `ref.current`.

#### `useReducer` — Type Actions as a Discriminated Union

```ts
// ❌ Loose typing — doesn't prevent invalid action/payload combinations
type Action = { type: string; payload: any };

// ✅ Discriminated union — TypeScript narrows payload per action type
type Action =
  | { type: "increment" }
  | { type: "decrement" }
  | { type: "reset"; payload: number };

type State = { count: number };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case "increment":
      return { count: state.count + 1 };
    case "decrement":
      return { count: state.count - 1 };
    case "reset":
      return { count: action.payload }; // payload is number here ✅
  }
}

const [state, dispatch] = useReducer(reducer, { count: 0 });
dispatch({ type: "reset", payload: 10 }); // ✅
dispatch({ type: "reset" }); // ❌ TypeScript error — payload required
```

#### Custom Hooks — Explicit Return Types Prevent Surprises

```ts
// ❌ Return type inferred as (boolean | (() => void))[] — unusable
function useToggle(initial: boolean) {
  const [on, setOn] = useState(initial);
  return [on, () => setOn((o) => !o)];
}

// ✅ Use a tuple or explicit return type
function useToggle(initial: boolean): [boolean, () => void] {
  const [on, setOn] = useState(initial);
  return [on, () => setOn((o) => !o)];
}
// Or: return [on, toggle] as const;
```

---

## 13. Runtime Validation with Zod in a React + TypeScript Application

### Question

Why isn't TypeScript alone enough to validate API data at runtime, and how does a library like Zod address this?

### Expected Answer

#### Why TypeScript Isn't Enough

TypeScript is a **compile-time** tool. It is erased entirely at runtime. Any type assertion, cast, or inferred type makes a promise the compiler cannot actually verify at runtime.

```ts
type User = { id: string; name: string; age: number };

// TypeScript trusts this cast — but at runtime the API could return anything
const user = (await res.json()) as User;

console.log(user.age.toFixed(2)); // 💥 Runtime crash if age is actually a string or missing
```

The server can return:

- Extra or missing fields
- Wrong types (`"42"` instead of `42`)
- Nulls where you don't expect them
- Completely different shape after a backend deploy

#### Zod — Parse and Validate at the Boundary

Zod lets you define a schema that is both the **runtime validator** and the **TypeScript type source**, eliminating duplication.

```ts
import { z } from "zod";

const UserSchema = z.object({
  id: z.string(),
  name: z.string(),
  age: z.number(),
});

// TypeScript type is inferred from the schema — single source of truth
type User = z.infer<typeof UserSchema>;

async function fetchUser(id: string): Promise<User> {
  const raw = await fetch(`/api/users/${id}`).then((r) => r.json());
  return UserSchema.parse(raw); // ✅ Throws ZodError if shape is wrong
  // or: UserSchema.safeParse(raw) — returns { success, data, error } without throwing
}
```

#### `parse` vs `safeParse`

```ts
// parse — throws on failure, use when failure is unexpected
const user = UserSchema.parse(raw);

// safeParse — returns a result object, use for user input or uncertain sources
const result = UserSchema.safeParse(formData);
if (!result.success) {
  console.error(result.error.flatten());
} else {
  const user = result.data; // typed as User ✅
}
```

#### Where to Validate in a React App

| Location                          | What to validate                                  |
| --------------------------------- | ------------------------------------------------- |
| API service layer                 | All external API responses                        |
| Form submission                   | User input (Zod integrates with React Hook Form)  |
| URL / query params                | Data read from the URL that feeds component state |
| `localStorage` / `sessionStorage` | Persisted values that could be stale or corrupt   |

**Key takeaway:** TypeScript types describe the shapes you _intend_ — Zod enforces the shapes you _receive_. Use them together: Zod schemas at every external boundary, with TypeScript types inferred from those schemas.

---

## 14. Vite vs Webpack — When and Why Would You Choose Each?

### Question

What is the difference between Vite and Webpack, and how do you choose between them for a React project?

### Expected Answer

#### The Fundamental Architectural Difference

**Webpack** bundles the entire dependency graph before serving anything. Even in development, it processes all modules upfront and produces a single (or few) bundle files.

**Vite** separates two concerns:

1. **Dependencies** (node_modules) — pre-bundled once with `esbuild` at startup (extremely fast)
2. **Application code** — served as native ES modules directly to the browser; the browser requests individual files on demand, and Vite transforms only what is requested

```
Webpack dev start:  Builds full bundle → browser loads bundle       (slow for large apps)
Vite dev start:     Pre-bundles deps once → browser requests files  (fast regardless of app size)
```

#### Hot Module Replacement (HMR)

- **Webpack HMR:** Reprocesses the changed module and its dependents, then pushes the new bundle chunk.
- **Vite HMR:** Invalidates only the changed module in the browser's native module graph. HMR stays fast even as the app grows because the scope of work never expands with bundle size.

#### Comparison Table

| Dimension                 | Vite                             | Webpack                  |
| ------------------------- | -------------------------------- | ------------------------ |
| Dev server startup        | Near-instant                     | Slow for large apps      |
| HMR speed                 | Consistently fast                | Degrades with app size   |
| Configuration             | Minimal by default               | Extremely configurable   |
| Plugin ecosystem          | Growing (Rollup-compatible)      | Mature and extensive     |
| Production build          | Rollup under the hood            | Webpack runtime          |
| SSR support               | Basic via plugins                | Mature (used in Next.js) |
| Legacy browser support    | Requires `@vitejs/plugin-legacy` | First-class              |
| Monorepo / complex setups | Improving                        | Battle-tested            |

#### When to Choose Vite

- New React projects with modern browser targets
- Teams where developer experience and fast feedback loops matter
- Projects using straightforward bundling needs (SPA, component libraries)

#### When to Choose Webpack (or a Webpack-based Framework)

- Large enterprise projects requiring deep custom build pipeline control
- Apps that need extensive code splitting, federation, or custom loader chains
- You're adopting an existing framework (Create React App, Next.js with pages router) already built on Webpack
- You need to support older browsers at the build level

#### Practical Note on Next.js

Next.js 13+ uses **Turbopack** (Rust-based, developed by Vercel) as an optional replacement for Webpack in its dev server, converging toward Vite-like startup speeds within the Next.js ecosystem. For full-stack React with SSR/SSG, Next.js abstracts the bundler choice away from you.

---

## 15. React Testing Library — What It Tests and Why That Approach Matters

### Question

What is React Testing Library, how does it differ from older testing approaches like Enzyme, and what is its core philosophy?

### Expected Answer

#### The Philosophy

React Testing Library (RTL) is built around one guiding principle:

> **"The more your tests resemble the way your software is used, the more confidence they can give you."** — Kent C. Dodds

This means tests should interact with components the same way a user would — through rendered text, roles, labels, and visible UI — not through React internals like component state, lifecycle methods, or instance methods.

#### Enzyme vs RTL

| Dimension           | Enzyme                                          | React Testing Library               |
| ------------------- | ----------------------------------------------- | ----------------------------------- |
| Primary API         | Shallow/mount render, access component instance | `render`, query by role/text/label  |
| What it tests       | Component implementation                        | User-visible behavior               |
| Shallow rendering   | ✅ Common pattern                               | ❌ Deliberately not supported       |
| Access to state     | ✅ `.state()`, `.instance()`                    | ❌ Not exposed                      |
| React compatibility | Requires adapters, lagged React 17/18 support   | Ships with React, always up to date |
| Maintenance status  | Largely deprecated                              | Actively maintained                 |

#### Core Query Priorities

RTL provides queries in priority order — prefer the ones closer to the top because they reflect real accessibility:

```ts
// ✅ Best: queries any user (including screen reader users) can use
getByRole("button", { name: /submit/i });
getByLabelText("Email address");
getByPlaceholderText("Search...");
getByText("Sign in");

// ⚠️ Acceptable: visible to the user but less semantic
getByAltText("Company logo");
getByTitle("Close modal");

// ❌ Last resort: data-testid — use only when no semantic query is possible
getByTestId("submit-btn");
```

#### Practical Example

```tsx
// Component under test
function LoginForm({ onSubmit }: { onSubmit: (email: string) => void }) {
  const [email, setEmail] = useState("");
  return (
    <form onSubmit={() => onSubmit(email)}>
      <label htmlFor="email">Email</label>
      <input
        id="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
      />
      <button type="submit">Sign in</button>
    </form>
  );
}

// Test — interacts exactly as a user would
import { render, screen, fireEvent } from "@testing-library/react";

test("calls onSubmit with the entered email", () => {
  const handleSubmit = jest.fn();
  render(<LoginForm onSubmit={handleSubmit} />);

  fireEvent.change(screen.getByLabelText("Email"), {
    target: { value: "user@example.com" },
  });
  fireEvent.click(screen.getByRole("button", { name: /sign in/i }));

  expect(handleSubmit).toHaveBeenCalledWith("user@example.com");
});
```

#### What RTL Encourages You NOT to Do

- Do not test that `setState` was called with a certain value.
- Do not assert on component internal state or refs.
- Do not mock React hooks to avoid rendering — render the real component.
- Do not write tests that break when you refactor internals without changing behavior.

**Bottom line:** If you could rewrite the component's internals without changing what the user sees, all your tests should still pass. That is the measure of a good RTL test.

---

## 16. TanStack Query (React Query) — Server State vs Client State

### Question

What problem does TanStack Query solve, and how does it differ from managing server data with `useEffect` + `useState`?

### Expected Answer

#### The Root Problem: Server State Is Different

Client state (UI toggles, form values, selected items) is owned and controlled by the frontend. **Server state** (data fetched from an API) is:

- Asynchronously loaded
- Owned and mutated by the server
- Potentially stale the moment it arrives
- Shared across multiple components that all need the same data

Managing this with bare `useEffect` + `useState` leads to a predictable set of problems.

#### What `useEffect` + `useState` Forces You to Build Manually

```tsx
// Repeating this pattern everywhere:
const [data, setData] = useState(null);
const [loading, setLoading] = useState(false);
const [error, setError] = useState(null);

useEffect(() => {
  setLoading(true);
  fetch("/api/products")
    .then((r) => r.json())
    .then((data) => {
      setData(data);
      setLoading(false);
    })
    .catch((err) => {
      setError(err);
      setLoading(false);
    });
}, []);
```

This pattern has no caching, no deduplication, no background refresh, and no retry logic. You write it on every page and every data source.

#### What TanStack Query Provides

```tsx
// The same data fetching — with caching, deduplication, and background refresh
const { data, isLoading, error } = useQuery({
  queryKey: ["products"],
  queryFn: () => fetch("/api/products").then((r) => r.json()),
});
```

| Feature                                  | `useEffect` + `useState`         | TanStack Query                             |
| ---------------------------------------- | -------------------------------- | ------------------------------------------ |
| Request deduplication                    | ❌ Manual                        | ✅ Built-in                                |
| Caching and stale detection              | ❌ Manual                        | ✅ Configurable via `staleTime` / `gcTime` |
| Background refetch (on focus, reconnect) | ❌ Manual                        | ✅ Built-in                                |
| Retry on failure                         | ❌ Manual                        | ✅ Built-in, configurable                  |
| Pagination and infinite scroll           | ❌ Complex to build              | ✅ `useInfiniteQuery`                      |
| Optimistic updates                       | ❌ Very manual                   | ✅ `useMutation` + `onMutate`              |
| Cache invalidation across components     | ❌ Prop drilling or global state | ✅ `queryClient.invalidateQueries()`       |
| Devtools                                 | ❌ None                          | ✅ First-class devtools                    |

#### Key Concepts

```ts
// staleTime — how long data is considered fresh (no refetch during this window)
useQuery({ queryKey: ["user"], queryFn: getUser, staleTime: 60_000 }); // 1 min

// Mutations — POST/PUT/DELETE with cache invalidation
const mutation = useMutation({
  mutationFn: (newItem) => api.createItem(newItem),
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ["items"] }); // refetch the list
  },
});
```

#### When NOT to Reach for TanStack Query

- Simple pages with one non-shared data fetch that never needs to be refreshed
- Data that is purely static and loaded once (pre-fetched at build time in Next.js)
- Very small applications where the abstraction exceeds the problem size

**Key insight:** TanStack Query is not a general state manager — do not put local UI state into it. Its job is specifically to synchronize your app's view of server data.

---

## 17. React Hook Form vs Formik — Choosing a Form Library

### Question

Compare React Hook Form and Formik. When would you choose one over the other?

### Expected Answer

#### The Core Technical Difference: Controlled vs Uncontrolled Inputs

**Formik** uses React controlled inputs — every keystroke updates component state, triggering a re-render.

**React Hook Form** uses uncontrolled inputs and refs by default — the DOM owns the input value, and React only re-renders on relevant events (validation, submit). This makes large forms dramatically faster.

```tsx
// Formik — controlled, re-renders on every keystroke
<Field name="email" />

// React Hook Form — uncontrolled, no re-render while typing
<input {...register('email', { required: true })} />
```

#### Comparison Table

| Dimension                    | Formik                     | React Hook Form                       |
| ---------------------------- | -------------------------- | ------------------------------------- |
| Input model                  | Controlled                 | Uncontrolled (refs)                   |
| Re-renders while typing      | ✅ On every keystroke      | ❌ Minimal                            |
| Bundle size                  | ~13 kB gzipped             | ~9 kB gzipped                         |
| Zod / Yup schema integration | ✅ `validationSchema` prop | ✅ via `@hookform/resolvers`          |
| Watched field subscriptions  | `<FastField>` to minimize  | `watch()` with granular subscriptions |
| Dynamic fields / arrays      | `<FieldArray>`             | `useFieldArray`                       |
| TypeScript support           | Good                       | Excellent — full inference            |
| Learning curve               | Moderate                   | Low to moderate                       |
| Active maintenance           | Slowing                    | Actively maintained                   |

#### When to Prefer React Hook Form

- Forms with many fields where re-render performance is noticeable
- TypeScript-heavy projects that need end-to-end type inference from schema to field names
- Teams that value minimal bundle size and library footprint
- Projects pairing with Zod for shared client/server validation

#### When Formik Still Works Well

- Teams already using it in an existing codebase (no migration cost)
- Simpler forms where re-render performance is irrelevant
- Developers more familiar with controlled-input mental models

#### Practical Zod Integration with React Hook Form

```tsx
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";

const schema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
});

type FormData = z.infer<typeof schema>;

function LoginForm() {
  const {
    register,
    handleSubmit,
    formState: { errors },
  } = useForm<FormData>({
    resolver: zodResolver(schema),
  });

  return (
    <form onSubmit={handleSubmit((data) => console.log(data))}>
      <input {...register("email")} />
      {errors.email && <span>{errors.email.message}</span>}
      <input type="password" {...register("password")} />
      <button type="submit">Login</button>
    </form>
  );
}
```

**Key takeaway:** For any new React project, React Hook Form is the default recommendation. Better TypeScript inference, smaller footprint, and faster performance in complex forms. The Zod resolver bridges schema validation cleanly across client and server.

---

## 18. ESLint, Prettier, and TypeScript — Roles, Overlaps, and How They Work Together

### Question

What problems do ESLint, Prettier, and TypeScript each solve? Where do they overlap, and how should they work together in a React project?

### Expected Answer

#### What Each Tool Does

| Tool           | Role                  | Catches                                                          |
| -------------- | --------------------- | ---------------------------------------------------------------- |
| **TypeScript** | Static type checker   | Type mismatches, missing properties, impossible operations       |
| **ESLint**     | Code quality linter   | Bug-prone patterns, style rules, accessibility, import order     |
| **Prettier**   | Opinionated formatter | Spacing, semicolons, quote style, line length — nothing semantic |

They solve **different problems** and should not be configured to fight each other.

#### TypeScript

TypeScript runs the compiler (`tsc`) over your code. It does not format or fix code style — it catches **type-level errors**:

```ts
const user: User = { id: 1 }; // ❌ Error: missing 'name' property
user.naem; // ❌ Error: property 'naem' does not exist
```

Run `tsc --noEmit` in CI to block merges with type errors.

#### ESLint

ESLint operates on the AST of your code and enforces rules that TypeScript does not cover — naming conventions, React hook rules, accessibility, import grouping, dead code:

```ts
// eslint-plugin-react-hooks catches this:
useEffect(() => {
  console.log(userId); // ⚠️ ESLint: 'userId' missing from dependency array
}, []);

// eslint-plugin-jsx-a11y catches this:
<img src="logo.png" /> // ⚠️ ESLint: img element must have an alt attribute
```

Key plugins for React projects:

- `eslint-plugin-react` and `eslint-plugin-react-hooks`
- `eslint-plugin-jsx-a11y` for accessibility
- `eslint-plugin-import` for consistent module ordering
- `typescript-eslint` to lint TypeScript-aware rules

#### Prettier

Prettier does one thing: reformat code to a consistent style. It operates below ESLint's level — it never looks at semantics or types.

```
// Before Prettier:
const obj = {a:1,  b:2,   c:   3}

// After Prettier:
const obj = { a: 1, b: 2, c: 3 };
```

**Important:** disable ESLint formatting rules when Prettier is in use, otherwise they conflict. Use `eslint-config-prettier` to turn those off.

#### Working Together in a React Project

```
tsc --noEmit       → Type errors         (CI gate, run in pre-merge check)
eslint .           → Code quality bugs   (CI gate + editor warnings)
prettier --check . → Formatting          (CI check — never block a merge over formatting alone)
```

```jsonc
// Recommended tsconfig + eslint separation
// tsconfig.json — type checking
// .eslintrc — code quality, React rules, a11y
// .prettierrc — formatting preferences
// .eslintrc extends eslint-config-prettier to remove conflicting rules
```

#### Common Mistake: Using ESLint to Enforce Formatting When Prettier is Installed

This creates conflicting auto-fix behavior where ESLint and Prettier disagree and fight each other on save. Always use `eslint-config-prettier` as the last entry in your ESLint `extends` array to ensure Prettier wins all formatting decisions.

**Bottom line:** These three tools are complementary, not redundant. TypeScript catches logical type bugs. ESLint catches bad patterns and enforces project conventions. Prettier removes all opinion from code review about style. Together they make a React codebase consistently safe and readable.
