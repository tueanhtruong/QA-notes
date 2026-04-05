# Design System Library Interview Questions & Expected Answers

---

## 1. What Component Patterns Should a Design System Library Enforce?

### Question

When building a shared React component library, which component composition patterns matter most, and how do you decide between them?

### Expected Answer

A design system library serves many consumers across many contexts, so its component API surface is a long-term contract. The three patterns that come up most often in real library work are:

#### Compound Components

Let the consumer control internal structure by exposing a family of sub-components that share implicit state through context.

```tsx
// Internal context wires up state
const TabsContext = createContext<TabsCtx | null>(null);

function Tabs({ children, defaultValue }: TabsProps) {
  const [active, setActive] = useState(defaultValue);
  return (
    <TabsContext.Provider value={{ active, setActive }}>
      {children}
    </TabsContext.Provider>
  );
}

Tabs.List = TabsList;
Tabs.Tab = Tab;
Tabs.Panel = TabsPanel;

// Consumer composes layout freely — Tabs never dictates it
<Tabs defaultValue="overview">
  <Tabs.List>
    <Tabs.Tab value="overview">Overview</Tabs.Tab>
    <Tabs.Tab value="settings">Settings</Tabs.Tab>
  </Tabs.List>
  <Tabs.Panel value="overview">...</Tabs.Panel>
  <Tabs.Panel value="settings">...</Tabs.Panel>
</Tabs>;
```

Use when layout flexibility is the priority.

#### Render Props / `asChild` (Radix-style)

Let the consumer control the rendered element without wrapping it in an extra DOM node. Radix UI popularised this as the `asChild` prop:

```tsx
// `asChild` merges props and ref onto the consumer's element instead of rendering a <button>
<Button asChild>
  <a href="/dashboard">Go to dashboard</a>
</Button>
// Renders: <a href="/dashboard" class="btn ...">Go to dashboard</a>
// Not:     <button><a href="/dashboard">...</a></button>  ← invalid HTML
```

Internally implemented with `React.cloneElement` or the `Slot` utility from Radix. Use when the DOM element itself should be flexible (e.g., a `Button` that must sometimes be a router `Link`).

#### Controlled vs Uncontrolled Variants

Every stateful component should support both modes:

```tsx
// Uncontrolled — consumer doesn't care about the value
<Select defaultValue="en" />

// Controlled — consumer owns state (needed for form libraries, reset flows)
<Select value={lang} onChange={setLang} />
```

Implement with the internal state initialised from `defaultValue`, and overridden whenever a `value` prop is explicitly provided. Never force controlled mode on a consumer who just wants a default value.

#### Signals of a Strong Answer

- Mentions tradeoffs between flexibility and complexity
- Notes the accessibility implications of each pattern (compound components make ARIA wiring easier; `asChild` makes it easier to use correct semantic HTML)
- Points out that compound components rely on context, which has performance implications if the context shape is large

#### Red Flags

- "Just use props for everything" without acknowledging layout flexibility loss
- No awareness of the `asChild` / `Slot` pattern
- Treating controlled-only as the only correct model

---

## 2. How Should a Design System Library Use Semantic Versioning?

### Question

Explain how semantic versioning (SemVer) applies to a design system library. What counts as a breaking change? How do you communicate changes to consuming teams?

### Expected Answer

SemVer (`MAJOR.MINOR.PATCH`) maps directly to consumer impact:

| Version bump | When                                                                  |
| ------------ | --------------------------------------------------------------------- |
| **PATCH**    | Bug fix that does not change any public API or visual output          |
| **MINOR**    | New component or prop added; existing behaviour unchanged             |
| **MAJOR**    | Any change that can break a consumer without them changing their code |

#### What Counts as Breaking in a UI Library

This is subtler than in a pure API library because design systems have a **visual contract** in addition to a code contract:

| Change type                                           | Breaking?                  |
| ----------------------------------------------------- | -------------------------- |
| Removing a prop                                       | ✅ Yes                     |
| Renaming a prop                                       | ✅ Yes                     |
| Changing a prop's type (e.g., `string` → `enum`)      | ✅ Yes                     |
| Changing a default value that affects visual output   | ✅ Yes                     |
| Removing a CSS class that consumers target externally | ✅ Yes                     |
| Adding a required prop to an existing component       | ✅ Yes                     |
| Adding an optional prop with a sensible default       | ❌ Minor                   |
| Adding a new component                                | ❌ Minor                   |
| Fixing a layout bug that shifts pixel positions       | ⚠️ Debatable — document it |
| Changing token names in the design token layer        | ✅ Yes                     |

#### Deprecation Workflow Before a Major Bump

Never delete a prop in a minor release. Follow the deprecation ladder:

```tsx
// Step 1 (minor): Mark as deprecated, add the new prop, keep both working
type ButtonProps = {
  /** @deprecated Use `variant="danger"` instead */
  isDestructive?: boolean;
  variant?: "primary" | "secondary" | "danger";
};

// Step 2: Log a console warning in development
if (process.env.NODE_ENV !== "production" && props.isDestructive) {
  console.warn(
    '[DesignSystem] Button: `isDestructive` is deprecated. Use `variant="danger"` instead.',
  );
}

// Step 3 (next major): Remove the deprecated prop
```

#### Communicating Changes

A CHANGELOG alone is insufficient for design system consumers. Use a combination:

- **Automated release notes** via [Changesets](https://github.com/changesets/changesets) — contributors write a change description when opening a PR; the tool aggregates them into a versioned release
- **Migration guides** in docs for every major version — include codemods where the change is mechanical
- **Storybook visual diffs** (Chromatic) — screenshot comparisons let consuming teams see exactly what changed visually before upgrading
- **Slack/Teams release announcements** for major bumps with a link to the migration guide

#### Signals of a Strong Answer

- Identifies visual regressions as a distinct dimension of breakage beyond API shape
- Knows the deprecation-before-removal pattern
- Has used or can describe a tooling solution (Changesets, Conventional Commits, semantic-release)

#### Red Flags

- "Just bump major on everything to be safe" — shows lack of nuance
- No awareness of design token changes as a versioning concern
- No communication process beyond committing a CHANGELOG

---

## 3. What Git Workflow Standards Work Best for a Design System Library?

### Question

What Git workflow and branching strategy would you apply to a design system library maintained by multiple contributors, and why?

### Expected Answer

#### Trunk-Based Development with Short-Lived Feature Branches

For a library with multiple active contributors, trunk-based development (TBD) paired with short-lived feature branches gives the best balance between velocity and stability:

```
main (trunk)
  ├── feat/button-loading-state   (< 2 days, then merged)
  ├── fix/tooltip-z-index
  └── chore/update-storybook-7
```

- `main` is always releasable. Every merge to `main` runs the full CI pipeline.
- No long-lived `develop` branches — they create rebase horror when multiple components evolve simultaneously.
- Feature flags (or conditional exports) gate work-in-progress components from consumers rather than isolating them in branches.

#### Conventional Commits

Enforce commit message format to enable automated versioning:

```
feat(Button): add `loading` prop with spinner variant
fix(Tooltip): correct z-index stacking under modals
chore: upgrade storybook to 8.x
BREAKING CHANGE: rename `isDestructive` to `variant="danger"`
```

Tools:

- **commitlint** + **husky** enforce the format on pre-commit
- **Changesets** or **semantic-release** read commit messages to determine the next SemVer bump and write the CHANGELOG automatically

#### Branch Protection Rules

```
main branch rules:
  ✅ Require PR before merging
  ✅ Require passing CI (type check, lint, tests, visual regression)
  ✅ Require at least 1 approving review
  ✅ Require linear history (rebase or squash merge only)
  ❌ Direct pushes — never
```

Squash-merge keeps `main`'s log clean and makes bisect / revert straightforward.

#### Release Flow

```
PR merged to main
  → CI runs tests + build
  → Changesets bot opens "Version Packages" PR automatically
  → Merging that PR:
      - bumps package.json version
      - generates CHANGELOG
      - publishes to npm registry
      - tags the commit in git
```

#### Signals of a Strong Answer

- Prefers trunk-based over Gitflow for a library (Gitflow's `release/*` branches are overkill and slow down shipping)
- Connects the commit message format directly to automated versioning
- Describes branch protection as a quality gate, not as bureaucracy

#### Red Flags

- Advocates for long-lived `develop` branch with no clear benefit for a library
- No automated versioning or changelog strategy — purely manual CHANGELOG editing is error-prone
- No mention of CI gating on merges

---

## 4. Component Testing Strategy with React Testing Library — Reducing CI Failures

### Question

Describe your testing strategy for components in a design system library. How do you structure tests to reduce flaky CI failures while giving real confidence in component behaviour?

### Expected Answer

#### Test at the Right Level

| Test type             | Tool                       | What it covers                             | When to run                   |
| --------------------- | -------------------------- | ------------------------------------------ | ----------------------------- |
| Unit / behaviour      | RTL + Jest / Vitest        | Props, interactions, accessibility tree    | Every commit (< 5 s per file) |
| Visual regression     | Chromatic or Percy         | Pixel-accurate appearance across variants  | PR; merge to main             |
| Integration           | RTL with real dependencies | Component + context + hook wiring together | Every commit                  |
| Accessibility audit   | jest-axe + RTL             | ARIA roles, labels, focus management       | Every commit                  |
| End-to-end (optional) | Playwright                 | Cross-browser rendering + interaction      | Scheduled / pre-release       |

#### Writing Stable RTL Tests

The biggest source of flaky design system tests is implementation coupling — tests that break when internals change without behaviour changing:

```tsx
// ❌ Brittle — breaks the moment the internal div count changes
const wrapper = container.querySelector(".button-inner div:nth-child(2)");

// ❌ Brittle — depends on a Tailwind class that might be renamed
expect(button).toHaveClass("bg-blue-600");

// ✅ Stable — tests what a user actually observes
render(<Button>Save changes</Button>);
const btn = screen.getByRole("button", { name: /save changes/i });
expect(btn).not.toBeDisabled();

// ✅ Stable — tests interaction outcome
fireEvent.click(btn);
expect(onClickMock).toHaveBeenCalledOnce();
```

#### Accessibility as a First-Class Assertion

Every interactive component should include an axe audit in its test suite:

```tsx
import { axe, toHaveNoViolations } from "jest-axe";
expect.extend(toHaveNoViolations);

test("Button has no accessibility violations", async () => {
  const { container } = render(<Button>Submit</Button>);
  const results = await axe(container);
  expect(results).toHaveNoViolations();
});
```

This runs in milliseconds and catches missing `aria-label`s, incorrect roles, and focus order issues that code review often misses.

#### CI Quality Gates That Reduce Failures

Structure the CI pipeline in fast-to-slow order so failures surface early:

```yaml
# Example GitHub Actions job order
jobs:
  lint: # eslint + prettier check         (~10 s)
  typecheck: # tsc --noEmit                    (~15 s)
  test: # vitest --run                    (~60 s)
  build: # tsup / rollup production build  (~30 s)
  visual: # chromatic --exit-zero-on-changes (~2 min, async)
```

Fail fast: `lint` and `typecheck` gates block `test` from even starting when there are obvious errors. Visual regression runs async so it does not block merge but posts a review link.

#### Avoiding Async Flakiness in Tests

```tsx
// ❌ Arbitrary wait — fragile on slow CI runners
await new Promise((r) => setTimeout(r, 200));

// ✅ Wait for something observable in the DOM
await screen.findByRole("alert", { name: /error/i });

// ✅ For loading states, wait for loading to be gone
await waitForElementToBeRemoved(() => screen.queryByText("Loading..."));
```

Always use RTL's `findBy*` (which internally uses `waitFor`) instead of manual timers.

#### Signals of a Strong Answer

- Distinguishes behaviour tests from visual regression tests and knows which tool is right for each
- Names `jest-axe` or a similar a11y audit tool
- Has a concrete strategy for avoiding flaky async assertions
- Understands that CI order (lint → type → test → build → visual) matters for feedback speed

#### Red Flags

- "We screenshot every state manually" with no automation
- Uses `setTimeout` in tests for async states
- No accessibility testing whatsoever
- Visual regression as a complete substitute for RTL behaviour tests

---

## 5. Style System Architecture — What Should a Design System Library Use?

### Question

What styling approach would you choose for a design system library, and what tradeoffs does each option carry for library consumers?

### Expected Answer

The central constraint is that a library's styling must **not conflict with, or depend on, the consumer's styling setup**. This rules out solutions that require the consumer to adopt a specific runtime.

#### Options and Their Library-Specific Tradeoffs

| Approach                        | Consumer installs runtime? | SSR safe?  | Dynamic styles?  | Isolation | Recommendation                 |
| ------------------------------- | -------------------------- | ---------- | ---------------- | --------- | ------------------------------ |
| **CSS Modules (bundled)**       | ❌ No                      | ✅ Yes     | Partial (vars)   | ✅ Strong | ✅ Safe default                |
| **CSS custom properties**       | ❌ No                      | ✅ Yes     | ✅ Via tokens    | ❌ Global | ✅ For tokens                  |
| **No style / headless**         | ❌ No                      | ✅ Yes     | N/A              | N/A       | ✅ If flexibility > appearance |
| **Tailwind (utility classes)**  | ✅ Consumer needs Tailwind | ✅ Yes     | ❌ (static scan) | ❌ Shared | ⚠️ Coupling                    |
| **styled-components / Emotion** | ✅ Must share version      | ⚠️ Complex | ✅ Full          | ✅ Scoped | ❌ For libraries               |
| **vanilla-extract**             | ❌ No (zero-runtime)       | ✅ Yes     | ✅ Via sprinkles | ✅ Strong | ✅ Modern choice               |

#### The Bundled CSS Module Approach (Safe Default)

Ship pre-compiled CSS. The consumer imports it once:

```tsx
// consumer's app entrypoint
import "@acme/design-system/styles.css";
```

Class names are hashed at build time, preventing global conflicts. Use CSS custom properties within the stylesheet for themes:

```css
/* tokens.css — exported at the library root */
:root {
  --color-primary: #0070f3;
  --radius-md: 6px;
  --space-4: 1rem;
}
```

Consumers can override tokens for theming without touching component internals.

#### The Headless / Unstyled Approach (Maximum Flexibility)

Libraries like Radix UI, Headless UI, and Ark UI ship with zero styles and full accessibility/behaviour wiring. The consumer applies all visual styling:

```tsx
// Radix Dialog — no styles, full ARIA + focus trap built in
import * as Dialog from "@radix-ui/react-dialog";
// Consumer layers their own CSS Modules / Tailwind / Emotion on top
```

Best when: your consumers have highly divergent brand requirements or when you are building a primitives layer below a branded token layer.

#### vanilla-extract — Zero-Runtime with Full Type Safety

For teams that want scoped, type-safe styles without a runtime CSS-in-JS overhead:

```ts
// button.css.ts — runs only at build time
import { style, styleVariants } from "@vanilla-extract/css";

export const base = style({
  padding: "8px 16px",
  borderRadius: "6px",
});

export const variants = styleVariants({
  primary: { background: "blue" },
  secondary: { background: "grey" },
});
```

Outputs static CSS at build time. No runtime dependency for consumers. TypeScript enforces class name references.

#### What to Avoid in a Library

- **Emotion / styled-components:** Multiple versions in the same app (library's version vs consumer's version) cause style tag duplication, hydration errors in SSR, and React context mismatches.
- **Global classnames without hashing:** `.btn`, `.card` — guaranteed to conflict with consumer styles.
- **Inlining all styles as inline `style` props:** Prevents pseudo-classes (`:hover`, `:focus-visible`), media queries, and animations.

#### Signals of a Strong Answer

- Immediately flags the runtime dependency problem for CSS-in-JS solutions
- Mentions CSS custom properties as the right layer for theming independent of the style engine
- Knows the headless pattern and when it is preferable to a pre-styled library

#### Red Flags

- Recommends Emotion or styled-components for a library without addressing the dual-instance problem
- No mention of theming strategy
- Confuses library styling constraints with app styling constraints

---

## 6. Optimising the Build Output of a Component Library

### Question

What techniques do you apply when building a component library for npm distribution to keep bundle size small and tree-shaking effective?

### Expected Answer

#### Use a Library-Optimised Bundler

**tsup** (wraps esbuild) and **Rollup** are the right tools. Webpack is built for application bundling with aggressive chunking strategies that are wrong for library output. Vite's library mode uses Rollup under the hood.

```ts
// tsup.config.ts
import { defineConfig } from "tsup";

export default defineConfig({
  entry: ["src/index.ts"],
  format: ["esm", "cjs"], // Ship both for max compatibility
  dts: true, // Generate .d.ts alongside JS
  splitting: false, // For libraries, simpler to avoid code splitting
  sourcemap: true,
  clean: true,
  treeshake: true,
  external: ["react", "react-dom"], // Never bundle peer deps
});
```

#### Export Each Component Individually (Named Exports, Not Default)

```ts
// ✅ Enables tree-shaking — bundlers can drop unused components
export { Button } from "./Button";
export { Modal } from "./Modal";
export { Tooltip } from "./Tooltip";

// ❌ Default export from a barrel — some bundlers cannot shake this
export default { Button, Modal, Tooltip };
```

#### Configure `package.json` Correctly

This is the most commonly misconfigured part:

```json
{
  "name": "@acme/design-system",
  "version": "1.4.0",
  "main": "./dist/index.cjs",
  "module": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "import": "./dist/index.js",
      "require": "./dist/index.cjs",
      "types": "./dist/index.d.ts"
    },
    "./styles.css": "./dist/styles.css"
  },
  "sideEffects": ["**/*.css"],
  "peerDependencies": {
    "react": ">=17",
    "react-dom": ">=17"
  }
}
```

- **`exports` map:** Modern bundlers (webpack 5+, Rollup, Vite) use this over `main`/`module`. It also lets you expose the CSS file as a named export path.
- **`sideEffects`:** Set to `false` for all JS (enables aggressive tree-shaking). List CSS files as side effects so bundlers do not drop them.
- **`peerDependencies`:** React must never be bundled into your library. Bundling it means the consumer has two copies of React — breaking hooks entirely.

#### Avoid Re-exporting Everything Through One Giant Barrel File

```ts
// ❌ One barrel file — prevents per-component code splitting
// src/index.ts exports 60 components — consumer gets all 60 even if they use 2

// ✅ Subpath exports — consumer imports only what they use
// package.json exports map:
"./button": "./dist/button.js",
"./modal": "./dist/modal.js"

// Usage:
import { Button } from "@acme/design-system/button";
```

#### Measure What You Ship

Add a bundle size check to CI:

```bash
# size-limit — fail the build if a component exceeds its budget
npx size-limit

# bundlephobia-compatible analysis
npx bundlesize
```

```jsonc
// .size-limit.json
[
  { "path": "dist/index.js", "limit": "20 kB" },
  { "path": "dist/button.js", "limit": "3 kB" },
]
```

#### Signals of a Strong Answer

- Knows the difference between ESM and CJS output and why both are needed
- Correctly configures `sideEffects` in `package.json`
- Understands that peer dependencies must never be bundled
- Has used or can describe a bundle size CI check

#### Red Flags

- Ships a single CJS bundle as `main` and calls it done
- Bundles React into the library output
- No `exports` map — leaves the consumer's bundler guessing
- No bundle size awareness

---

## 7. Managing Design Token Synchronisation Between Figma and Code

### Question

How do you keep design tokens (colours, spacing, typography) in sync between the Figma source of truth and the component library codebase without manual copy/paste?

### Expected Answer

Manual synchronisation breaks down immediately at scale — a designer changes a colour in Figma, a developer has to find the right CSS variable and update it, and both sides drift whenever the other isn't watching.

#### Token Pipeline Architecture

```
Figma (Tokens Plugin / Variables)
  → Token Studio / Figma REST API
  → JSON token files (committed to the library repo)
    → Style Dictionary (platform transform)
      → CSS custom properties
      → JS/TS constants
      → Tailwind config
      → iOS/Android tokens (if needed)
```

#### Style Dictionary Transform Example

```js
// style-dictionary.config.js
module.exports = {
  source: ["tokens/**/*.json"],
  platforms: {
    css: {
      transformGroup: "css",
      prefix: "ds",
      buildPath: "dist/tokens/",
      files: [{ destination: "tokens.css", format: "css/variables" }],
    },
    js: {
      transformGroup: "js",
      buildPath: "src/tokens/",
      files: [{ destination: "tokens.ts", format: "javascript/es6" }],
    },
  },
};
```

Output:

```css
/* dist/tokens/tokens.css */
:root {
  --ds-color-primary-500: #0070f3;
  --ds-space-4: 1rem;
  --ds-radius-md: 6px;
}
```

```ts
// src/tokens/tokens.ts
export const ColorPrimary500 = "#0070f3";
export const Space4 = "1rem";
```

#### Automation and CI Integration

1. Designers export token JSON from Figma via a plugin (Token Studio, Tokens Studio for Figma).
2. A GitHub Action runs `style-dictionary build` on every change to the token JSON files.
3. The build output is committed back (or opens a PR) for engineering review.
4. Chromatic runs visual regression on Storybook to surface unintended visual changes.

```yaml
# .github/workflows/tokens.yml
on:
  push:
    paths: ["tokens/**/*.json"]
jobs:
  build-tokens:
    steps:
      - run: npx style-dictionary build
      - run: git diff --exit-code dist/tokens/ # Fail if committed output is stale
```

#### Naming Conventions Matter

Prefix all tokens with the library namespace to prevent conflicts in consumer apps:

```
--ds-color-primary-500    ✅ Scoped
--color-primary           ❌ Will conflict with Bootstrap, Tailwind, consumer styles
```

Use a three-tier naming model: **global** → **alias** → **component**:

```
global:   --ds-color-blue-500: #0070f3
alias:    --ds-color-primary: var(--ds-color-blue-500)
component: --ds-button-bg: var(--ds-color-primary)
```

This lets themers swap `--ds-color-primary` once and have it ripple through all components.

#### Signals of a Strong Answer

- Names Style Dictionary or a similar transform pipeline
- Understands the three-tier token model (global / alias / component)
- Has a CI check that catches "token file changed but build output not regenerated"
- Knows that raw Figma colour hex values should flow through aliases rather than being used directly in components

#### Red Flags

- "We copy the hex codes from Zeplin manually every sprint"
- No namespace prefix on tokens
- Treats tokens as purely a CSS concern with no design-side tooling

---

## 8. Handling Breaking Changes Across Dependent Teams Without Blocking Their Work

### Question

Your design system library has a breaking change ready (e.g., a component API rename). Ten product teams depend on it. How do you ship the change without blocking any single team for weeks?

### Expected Answer

This is a coordination problem as much as a technical one. Forcing a synchronised upgrade of ten teams is impractical and creates resentment toward the design system.

#### Step 1: Ship the Old and New API Together in a Minor Release

Use an adapter pattern to run both APIs simultaneously:

```tsx
// v2.4.0 — minor release, both props accepted
type ButtonProps = {
  /** @deprecated Use `variant="danger"`. Removed in v3.0.0. */
  isDestructive?: boolean;
  variant?: "primary" | "secondary" | "danger";
};

function Button({ isDestructive, variant, ...rest }: ButtonProps) {
  const resolvedVariant = isDestructive ? "danger" : (variant ?? "primary");

  if (process.env.NODE_ENV !== "production" && isDestructive !== undefined) {
    console.warn(
      `[DS] <Button isDestructive> is deprecated. Use <Button variant="danger"> instead. Removing in v3.0.`,
    );
  }

  return <button className={styles[resolvedVariant]} {...rest} />;
}
```

Teams see a console warning; nothing breaks. CI warnings are non-blocking, not errors.

#### Step 2: Publish a Codemod

A mechanical rename should never require a human to search-and-replace across a large codebase:

```ts
// codemod.ts — using jscodeshift
export default function transform(file, api) {
  const j = api.jscodeshift;
  return j(file.source)
    .find(j.JSXAttribute, { name: { name: "isDestructive" } })
    .replaceWith(() =>
      j.jsxAttribute(j.jsxIdentifier("variant"), j.stringLiteral("danger")),
    )
    .toSource();
}
```

Publish the codemod alongside the minor release. Teams run it in 60 seconds, verify with their test suite, and they are done.

```bash
npx @acme/design-system-codemods button-is-destructive-to-variant ./src
```

#### Step 3: Set a Public Removal Date

Put the removal date in the deprecation warning, the CHANGELOG, and the migration guide. "Removed in v3.0.0, targeted for Q3 2026" gives teams a calendar constraint without surprise.

#### Step 4: Ship the Major Release and Hold It Open

When you cut v3.0.0, do not immediately deprecate v2.x. Maintain security patches on the previous major for a defined period (e.g., 3 months) so teams with slow release cadences are not left exposed.

#### Signals of a Strong Answer

- Distinguishes the minor (deprecation) release from the major (removal) release
- Proposes a codemod rather than manually migrating consumers or asking them to do it manually
- Has a concrete migration support window — does not just ship v3 and disappear
- Understands that the console warning must be non-blocking in staging/production

#### Red Flags

- "We just bump major and teams have to update" with no migration tooling
- Deprecation communicated only via Slack — no code-level warning
- No codemod or automated migration path for mechanical changes

---

## 9. Component Variants at Scale — Avoiding a Props Explosion

### Question

You have a `Button` component that has grown to 15+ props controlling appearance. What patterns help you contain this complexity and keep the component API predictable?

### Expected Answer

Prop sprawl is the most common long-term maintainability problem in design system components. A `Button` with `isLarge`, `isSmall`, `isPrimary`, `isDanger`, `isOutlined`, `isGhost`, `isFullWidth`, `hasIcon`, `iconPosition`... becomes impossible to reason about because combination validity is undefined.

#### Pattern 1: Discriminated Union Variants (Replace Boolean Flags)

Boolean props for appearance (`isPrimary`, `isDanger`) should collapse into a single `variant` enum. This makes invalid combinations a type error:

```tsx
// ❌ Boolean props — 2^n combinations, most invalid
type BadButtonProps = {
  isPrimary?: boolean;
  isDanger?: boolean;
  isOutlined?: boolean; // what does isPrimary + isOutlined + isDanger mean?
};

// ✅ Single variant prop — finite valid states
type ButtonProps = {
  variant: "primary" | "secondary" | "danger" | "ghost";
  size?: "sm" | "md" | "lg";
  fullWidth?: boolean;
};
```

#### Pattern 2: Class Variance Authority (CVA)

For libraries using Tailwind or static class strings, CVA generates variant-aware class strings with zero runtime:

```tsx
import { cva, type VariantProps } from "class-variance-authority";

const button = cva("rounded font-medium focus-visible:outline-none", {
  variants: {
    variant: {
      primary: "bg-blue-600 text-white hover:bg-blue-700",
      secondary: "bg-white border border-gray-300 text-gray-900",
      danger: "bg-red-600 text-white hover:bg-red-700",
      ghost: "text-gray-700 hover:bg-gray-100",
    },
    size: {
      sm: "px-3 py-1.5 text-sm",
      md: "px-4 py-2 text-base",
      lg: "px-6 py-3 text-lg",
    },
  },
  defaultVariants: { variant: "primary", size: "md" },
  compoundVariants: [
    // e.g., ghost + sm gets a more compact padding
    { variant: "ghost", size: "sm", class: "px-2 py-1" },
  ],
});

type ButtonProps = VariantProps<typeof button> &
  React.ComponentPropsWithoutRef<"button">;

function Button({ variant, size, className, ...props }: ButtonProps) {
  return <button className={button({ variant, size, className })} {...props} />;
}
```

This replaces a switch statement or class-merging logic that grows without bound.

#### Pattern 3: Slots for Complex Internal Structure

When a component has multiple configurable regions (icon left/right, badge, trailing element), model them as slots rather than props:

```tsx
// ❌ Prop explosion for internal positions
<Button leftIcon={<Icon />} rightIcon={<Badge />} badgeCount={3} />

// ✅ Explicit slots — consumer controls structure
<Button>
  <Button.LeadingIcon><SearchIcon /></Button.LeadingIcon>
  Search
  <Button.TrailingBadge count={3} />
</Button>
```

#### Signals of a Strong Answer

- Identifies boolean prop sprawl as a specific anti-pattern
- Knows CVA or a similar variant abstraction
- Distinguishes size/variant props (fine as enums) from structural props (should be slots)
- Mentions that TypeScript discriminated unions can enforce valid combinations at compile time

#### Red Flags

- "We'll just document which combinations are valid" — undiscoverable and not enforced
- No knowledge of CVA or equivalent pattern
- Treating every new design requirement as a new prop without grouping

---

## 10. Real-World Hard Case: Accessible Modal Focus Management

### Question

A consumer reports that your library's `Modal` component breaks screen reader focus in some configurations. Walk through how you diagnose and fix focus management in a modal component.

### Expected Answer

Focus management in modals involves three distinct requirements from the ARIA authoring practices guide (APG): **focus trap**, **return focus on close**, and **initial focus target**.

#### Diagnosing the Issues

Tools:

1. **Screen reader testing** — VoiceOver (macOS) and NVDA (Windows). Tab through the modal without a mouse. Does focus escape to the page below?
2. **`jest-axe`** in the test suite — catches structural ARIA violations automatically.
3. **Chrome accessibility tree** (DevTools → Accessibility) — verify the `dialog` role and `aria-modal="true"` are applied.

Common bugs:

```tsx
// Bug 1: No focus trap — Tab escapes the modal
// Bug 2: Focus lands on the overlay/backdrop, not the modal content
// Bug 3: Focus is not returned to the trigger element on close
// Bug 4: aria-modal not set — screen readers can still read background content
```

#### Correct Implementation

```tsx
import { useEffect, useRef } from "react";
import FocusTrap from "focus-trap-react"; // or implement manually

function Modal({ open, onClose, initialFocusRef, children }: ModalProps) {
  const triggerRef = useRef<HTMLElement | null>(null);

  useEffect(() => {
    if (open) {
      // Capture the element that triggered the modal so we can return focus to it
      triggerRef.current = document.activeElement as HTMLElement;
    } else {
      // Return focus to trigger on close
      triggerRef.current?.focus();
    }
  }, [open]);

  if (!open) return null;

  return (
    <FocusTrap
      focusTrapOptions={{
        initialFocus: initialFocusRef?.current ?? undefined,
        allowOutsideClick: false,
      }}
    >
      <div role="dialog" aria-modal="true" aria-labelledby="modal-title">
        {children}
        <button onClick={onClose}>Close</button>
      </div>
    </FocusTrap>
  );
}
```

Key requirements:

- `role="dialog"` and `aria-modal="true"` — tells the screen reader the background is inert
- Focus trap — Tab and Shift+Tab cycle only within modal content
- `initialFocus` — optional prop lets the consumer specify which element receives focus on open (sometimes a form field, sometimes the close button)
- Return focus to the trigger element on close — without this, the user loses their place in the page

#### Test Coverage

```tsx
test("traps focus inside the modal", async () => {
  const user = userEvent.setup();
  render(
    <Modal open onClose={jest.fn()}>
      <button>Action 1</button>
      <button>Action 2</button>
    </Modal>,
  );

  // Tab should cycle within the modal, not escape
  await user.tab();
  expect(screen.getByText("Action 1")).toHaveFocus();
  await user.tab();
  expect(screen.getByText("Action 2")).toHaveFocus();
  await user.tab(); // wraps
  expect(screen.queryByText("Action 1")).toHaveFocus();
});

test("returns focus to trigger on close", async () => {
  const user = userEvent.setup();
  const { rerender } = render(
    <>
      <button data-testid="trigger">Open</button>
      <Modal open onClose={jest.fn()}>
        Content
      </Modal>
    </>,
  );

  screen.getByTestId("trigger").focus();
  rerender(
    <>
      <button data-testid="trigger">Open</button>
      <Modal open={false} onClose={jest.fn()}>
        Content
      </Modal>
    </>,
  );

  expect(screen.getByTestId("trigger")).toHaveFocus();
});
```

#### Signals of a Strong Answer

- Distinguishes the three requirements (trap, return, initial) — many engineers know one but not all three
- Knows `aria-modal="true"` is separate from `role="dialog"` and both are needed
- Tests with `userEvent` (which simulates real keyboard events) rather than `fireEvent.keyDown`
- Has used a battle-tested focus trap library rather than reimplementing from scratch

#### Red Flags

- "We'll just set `tabIndex=0` on the modal container" — does not trap focus
- No test for return focus on close
- Unaware of `aria-modal` — relies solely on `role="dialog"`
- No automated accessibility testing in the component suite

---

## 11. Monorepo Setup for a Design System — When and How

### Question

When does a design system benefit from a monorepo structure, and what tooling would you choose?

### Expected Answer

A single npm package that exports every component works fine for small-to-medium libraries. The monorepo structure becomes worth the overhead when:

- You have separable concerns with different release cadences (e.g., `@acme/tokens`, `@acme/icons`, `@acme/components`, `@acme/charts`)
- Some packages are framework-agnostic (tokens, icons) and some are framework-specific (React components)
- The Storybook, docs site, and build tooling are all part of the same team's responsibilities

#### Tooling Options

| Tool                | Sweet spot                                                    | Notes                                    |
| ------------------- | ------------------------------------------------------------- | ---------------------------------------- |
| **Turborepo**       | Task caching, parallel builds, works with any package manager | Most commonly recommended for new setups |
| **Nx**              | Large orgs, full code generation, module boundaries           | More opinionated, more powerful          |
| **pnpm workspaces** | Simple dependency linking across packages                     | Required by Turborepo and Nx anyway      |
| **Lerna**           | Legacy projects                                               | Largely supplanted by the above          |

#### Example Workspace Structure

```
design-system/
  packages/
    tokens/        → @acme/tokens   (zero dependencies, CSS + JS output)
    icons/         → @acme/icons    (SVG → React components)
    components/    → @acme/components (React, depends on tokens + icons)
    charts/        → @acme/charts   (React + d3, separate release cadence)
  apps/
    storybook/     → documentation, depends on all packages
    docs/          → Next.js docs site
  turbo.json
  pnpm-workspace.yaml
```

#### Turborepo Cache Configuration

```json
// turbo.json
{
  "pipeline": {
    "build": {
      "dependsOn": ["^build"], // always build dependencies first
      "outputs": ["dist/**"]
    },
    "test": {
      "dependsOn": ["^build"],
      "outputs": []
    },
    "lint": {
      "outputs": []
    }
  }
}
```

`^build` means "build all packages this depends on first." Turborepo caches build outputs — if a package's source files have not changed since the last run, it replays the cached output instead of rebuilding.

#### Signals of a Strong Answer

- Knows when NOT to use a monorepo (single small library with no internal package boundaries)
- Understands why pnpm workspaces are preferred over npm/yarn workspaces for monorepos (symlink correctness, disk efficiency)
- Explains the cache key concept in Turborepo — what inputs invalidate a cached task output
- Recognises that Storybook and docs site belong in `apps/`, not `packages/` — apps are deployed, packages are published

#### Red Flags

- "We should use a monorepo from day one for everything" — premature complexity
- No awareness of how internal package dependencies affect build order
- Confuses `workspaces` (package manager feature) with Turborepo (task orchestration layer)
