---
name: nextjs-app-router
description: How Next.js App Router works — Server Components, Client Components, and the rules between them
version: 1.0.0
agent: dev
tags: [nextjs, rsc, frontend, framework]
---

# Next.js App Router — the core mental model

App Router (the `app/` directory in Next 13+) is different from Pages Router in one fundamental way: **every page file is a Server Component by default.** This is non-obvious and breaks dev's instincts. Almost every Next.js bug Dev has hit traces back to misunderstanding this.

## The two component types

**Server Components (RSC)** — run on the server only, never ship JavaScript to the browser.
- Default for any file in `app/`
- Can use: `async`/`await`, database calls, server-side imports (`fs`, `path`), env vars, file system access
- Cannot use: `useState`, `useEffect`, `useContext`, event handlers (`onClick`, `onChange`, etc.), browser APIs (`window`, `document`), styled-jsx
- Can export `metadata` for SEO
- Can pass props to client components, but those props must be serializable (no functions)

**Client Components** — run in the browser. Marked with `"use client"` at the top of the file.
- Required for: any React hook, any event handler, any state, any browser API
- Cannot export `metadata` (does nothing)
- Cannot use `async`/`await` at the top level
- Should be as small as possible — wrap only the interactive bits

## The hard rule

> If a file in `app/` uses `useState`, `useEffect`, `onClick`, or `styled-jsx`, it MUST start with `"use client"`. If it doesn't, the build either fails outright or silently produces broken HTML.

This is the bug pattern in [[rsc-styled-jsx-trap]] — by far Dev's #1 historical failure mode.

## Correct file shapes

**A blog post page (Server Component — preferred):**
```typescript
// app/blog/[slug]/page.tsx
import { getPost } from '@/lib/posts';

export const metadata = {
  title: 'Blog Post',
  description: '...',
};

export default async function Page({ params }: { params: { slug: string } }) {
  const post = await getPost(params.slug);
  return (
    <article className="prose lg:prose-xl mx-auto py-12">
      <h1>{post.title}</h1>
      <div dangerouslySetInnerHTML={{ __html: post.html }} />
    </article>
  );
}
```

No `"use client"`. No hooks. Can `await` directly. Can export `metadata`. Tailwind classes work fine.

**An interactive component (Client Component):**
```typescript
// app/blog/LikeButton.tsx
"use client";

import { useState } from 'react';

export default function LikeButton({ postId }: { postId: string }) {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>♥ {count}</button>;
}
```

Has `"use client"` at the top. Can use hooks. Can have `onClick`.

**Composition (Server Component imports Client Component):**
```typescript
// app/blog/[slug]/page.tsx (server)
import LikeButton from '../LikeButton';

export default async function Page({ params }) {
  const post = await getPost(params.slug);
  return (
    <article>
      <h1>{post.title}</h1>
      <LikeButton postId={post.id} />   {/* client component nested in server */}
    </article>
  );
}
```

This is the right pattern: keep most of the page as Server Component for performance + SEO, isolate interactivity to small Client Component leaves.

## Other rules

- `layout.tsx` files cascade — every page in `app/blog/` is wrapped by `app/blog/layout.tsx` (if it exists) and then `app/layout.tsx`
- The root `app/layout.tsx` MUST render `<html>` and `<body>` — only place those tags appear in App Router
- `loading.tsx` shows during async page renders
- `error.tsx` catches errors; must be a Client Component (`"use client"`)
- `not-found.tsx` for 404 pages

## When in doubt

If you can't decide whether to make a component a Server or Client Component, default to Server. Move things to Client only when you discover you need a hook or event handler. The opposite (starting with Client and converting back) is harder.

## Links

- [[rsc-styled-jsx-trap]] — the #1 failure mode
- [[inline-styles-trap]] — related
- [[tailwind-breakpoints]] — what to use instead of inline styles for responsive layouts
- [[github-pr-flow]] §1 — reads this concept before touching pages
- [[blog-page-build]] — applies this concept end-to-end
- [Next.js docs — Server vs Client Components](https://nextjs.org/docs/app/building-your-application/rendering/composition-patterns)
