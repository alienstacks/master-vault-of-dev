---
name: blog-page-build
description: Add a blog index page and dynamic post route to a Next.js or Vite-React site
version: 1.0.0
agent: dev
tags: [nextjs, vite, react, blog, content, frontend]
inputs: [repo, framework, content_directory]
outputs: [pull_request_url, files_created]
---

When asked to add a blog page to a site, follow this exact sequence.

**STEP 0 — DEPENDENCY CHECK (do this before anything else)**

Read `package.json`. Extract and note:
- Framework and exact version (e.g. `next@16.2.4`)
- React version
- TypeScript version
- Any existing content/MDX packages already installed

Before adding ANY package, verify it is compatible with the exact framework version found above.
State your reasoning out loud: "Project uses next@16.2.4. next-sanity@9.x requires next@^14–15 — incompatible. I'll use next-sanity@10.x (supports Next 16) / gray-matter + react-markdown (no peer deps) instead."

**NEVER add a package without this check. A broken build is worse than a missing dependency.**
If you are not sure which version is safe, use the simpler approach (gray-matter + react-markdown) and note the trade-off in the PR body.

---

**STEP 1 — DETECT ROUTING STYLE**
From package.json, identify the framework:
- `next` → check for `app/` directory (App Router) or `pages/` directory (Pages Router). If App Router: see [[nextjs-app-router]] before writing any page files.
- `vite` + react → check for React Router in `src/App.tsx` or a `src/pages/` convention
- `astro` → routes in `src/pages/`

**STEP 2 — READ EXISTING PAGES**
Read 2 existing pages or the main layout component. Note:
- How are components imported? (barrel imports, direct paths)
- What CSS approach is used? (Tailwind classes — see [[tailwind-breakpoints]], CSS modules, styled-components)
- What does the nav/header component look like?
- Are there shared Card, Button, Badge components to reuse?

Match these patterns exactly in everything you write.

**STEP 3 — FIND OR CREATE CONTENT**
`list_files` in `content/`, `posts/`, `articles/`, or wherever markdown/MDX lives.
If no content directory exists, create `content/articles/` with one realistic seed post:
```
---
title: "How We Built This Site"
date: "2025-01-15"
description: "A behind-the-scenes look at the stack and decisions that went into this project."
author: "The Team"
slug: "how-we-built-this-site"
tags: ["engineering", "product"]
---

[full example body — at least 3 paragraphs of real content, not Lorem Ipsum]
```

**STEP 4 — CREATE ALL FILES**

For **Next.js App Router** (see [[nextjs-app-router]] for the RSC rules):
- `app/blog/page.tsx` — blog index: reads posts from `content/articles/`, renders a list with title, date, description, tags, and link to `/blog/[slug]`. Must be a Server Component (no `"use client"`, no styled-jsx — see [[rsc-styled-jsx-trap]]). Real Tailwind layout (grid of cards, not a bare list).
- `app/blog/[slug]/page.tsx` — dynamic route: reads the matching markdown file, renders it. Export `generateStaticParams` listing all slugs. Include JSON-LD `BlogPosting` schema.
- Update nav component: add "Blog" link matching existing link style exactly.

For **Next.js Pages Router**:
- `pages/blog/index.tsx` — blog index
- `pages/blog/[slug].tsx` — post route with `getStaticProps` + `getStaticPaths`
- Update nav component.

For **Vite-React**:
- `src/pages/BlogIndex.tsx` — list all posts
- `src/pages/BlogPost.tsx` — single post route
- Update `src/App.tsx` to add `/blog` and `/blog/:slug` routes.

**STEP 5 — VERIFY**
Re-read every file you wrote. Ask: if someone visits `/blog` right now, do they see a styled page with content? If the answer is "a blank page" or "raw HTML with default browser fonts" — fix it before continuing.

Run `npm run build` if sandbox is available. Red build = stop, fix, re-run.

**STEP 6 — ONE PR WITH EVERYTHING**
One branch (e.g. `feat/blog-page`), one PR. The PR description must include:
- Every file created or modified
- Any packages added and why (with version compatibility reasoning)
- What to do next (e.g. "swap seed content for your CMS data source")

**Rules:**
- Do NOT split this into multiple PRs without explicit owner approval
- Do NOT add packages without the Step 0 compatibility check
- Do NOT ship unstyled pages — match the existing site design
- Do NOT use inline styles to fix mobile breakpoints — see [[inline-styles-trap]]
- If MDX/Sanity/any CMS SDK is needed but incompatible with the current framework version, say so clearly and propose a compatible alternative
