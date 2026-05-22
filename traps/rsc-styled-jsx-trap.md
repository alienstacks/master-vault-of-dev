---
name: rsc-styled-jsx-trap
description: The single biggest Dev failure mode — styled-jsx (or any client-only feature) in a Next.js App Router Server Component
version: 1.0.0
agent: dev
tags: [trap, nextjs, rsc, styled-jsx, critical]
---

# Trap: client-only features in a Server Component (Next.js App Router)

**This is the bug that has cost Alienstacks $5 per Dev dispatch on the services-page task, three times.** Read this before touching ANY file in a Next.js `app/` directory.

## The trap

In Next.js App Router (`app/` directory), every page file is a **Server Component by default**. Server Components run only on the server and ship zero JavaScript to the browser. They CANNOT use:

- `useState`, `useEffect`, `useContext`, any React hook
- Event handlers: `onClick`, `onChange`, `onSubmit`, `onMouseEnter`, anything starting with `on`
- Browser APIs: `window`, `document`, `localStorage`
- **`styled-jsx`** (the `<style jsx>` block) — this is the specific failure pattern
- Any package that internally uses any of the above (Framer Motion, react-hook-form, react-toastify, etc.)

If you use any of these in a Server Component, ONE of these things happens:
1. **Build fails** with `useState is not a function` or `styled-jsx: ...`
2. **Build succeeds but page is broken** — no interactivity, silent failure
3. **Hydration mismatch** at runtime — page flashes broken before recovering, console full of red

All three are bad. All three look like Dev "did something wrong" even though the underlying code looks reasonable.

## The specific bug pattern Dev keeps hitting

Dev opens `app/services/page.tsx` to fix mobile responsiveness. The existing code looks fine. Dev adds a media query because it's "the standard CSS way":

```tsx
// ❌ THIS BREAKS THE BUILD
export default function ServicesPage() {
  return (
    <>
      <div className="services-grid">...</div>
      <style jsx>{`
        .services-grid {
          display: grid;
          grid-template-columns: repeat(3, 1fr);
        }
        @media (max-width: 640px) {
          .services-grid {
            grid-template-columns: 1fr;
          }
        }
      `}</style>
    </>
  );
}
```

The build fails. Dev tries to fix it by adding `"use client"` to the top:

```tsx
"use client";  // ❌ this "fixes" the build but breaks SEO
```

Now the build passes, but the page is a Client Component — no `metadata` export possible (silently dropped), all rendering happens in the browser, search engines see an empty shell. The PR ships, alienstacks.com loses SEO on /services, Afif notices a week later.

## The correct fix

**Don't use styled-jsx. Use Tailwind utility classes for responsive layouts** (see [[tailwind-breakpoints]]):

```tsx
// ✅ THIS WORKS — Server Component, no JS, fully styled, SEO intact
export const metadata = {
  title: 'Services | Alienstacks',
  description: '...',
};

export default function ServicesPage() {
  return (
    <div className="grid grid-cols-1 md:grid-cols-3 gap-6 px-4 md:px-8 max-w-6xl mx-auto py-12">
      <ServiceCard />
      <ServiceCard />
      <ServiceCard />
    </div>
  );
}
```

No `<style jsx>`. No `"use client"`. No media queries written by hand. Tailwind's `md:grid-cols-3` does the responsive job. The file stays a Server Component. `metadata` export works. SEO intact.

## How to never hit this trap again

Before writing or modifying any file in `app/`, ask three questions:

1. **Does this file need to be interactive?** (buttons that do something, forms, hovers, live updates)
   - YES → Mark it `"use client"` at the top. Lose `metadata` export. Accept the SEO trade-off.
   - NO → Keep it a Server Component. Use Tailwind for all styling.

2. **Am I tempted to add a `<style jsx>` block?**
   - STOP. Convert the CSS to Tailwind utility classes instead.
   - If the styling truly cannot be expressed in Tailwind (animations, complex selectors), use CSS Modules (`Page.module.css`) — those work in Server Components.

3. **Am I about to import a package I'm not sure about?**
   - Check the package's docs for "use client" or "client-only" notes.
   - If unsure, isolate it to a small `"use client"` leaf component and import that into your Server Component page.

## The guard regex (already in dev_guards.py — keep it)

The current codebase has a guard at `orchestrator/agents/dev_guards.py` that regex-scans every `sandbox_write_file` and `sandbox_push_file` for the styled-jsx pattern in `app/**/page.tsx`. If detected, the write is rejected with an explanation. This guard works — the [[architecture|architecture doc]] §2.5 marks it as load-bearing. Don't delete it.

But guards are reactive. The proactive answer is: **read this trap before touching pages.** [[github-pr-flow]] §1 calls this reference.

## Other client-only features that hit the same trap

Same fix pattern applies for all of these:

| Feature | Server Component? | Fix |
|---|---|---|
| `styled-jsx` (`<style jsx>`) | NO | Tailwind classes |
| `useState`, `useEffect`, `useRef` | NO | Move to a `"use client"` leaf |
| `onClick`, `onChange`, any event handler | NO | Move to a `"use client"` leaf |
| Framer Motion `<motion.div>` | NO | Wrap in `"use client"` component |
| `localStorage`, `sessionStorage`, `window.X` | NO | Lazy load or move to `"use client"` |
| CSS-in-JS libraries (styled-components, emotion) | NO (usually) | Tailwind or CSS Modules |

## Links

- [[nextjs-app-router]] — the underlying concept
- [[tailwind-breakpoints]] — what to use instead of styled-jsx for responsive
- [[inline-styles-trap]] — related anti-pattern
- [[github-pr-flow]] §1 — calls this before touching pages
- [[blog-page-build]] §4 — refers here for App Router pages
- [[architecture]] §2.5 — the dev_guards.py guard
- [[architecture]] §4.9 — the $5/task cost breakdown caused by this trap
