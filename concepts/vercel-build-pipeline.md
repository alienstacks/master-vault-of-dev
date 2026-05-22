---
name: vercel-build-pipeline
description: How Vercel builds and deploys a Next.js app — why a green local build can still fail in CI
version: 1.0.0
agent: dev
tags: [vercel, deployment, ci, nextjs]
---

# Vercel build pipeline

Vercel auto-deploys every push to a connected GitHub repo. PRs get a preview deploy at `<branch>-<repo>.vercel.app`. Main gets the production URL. Dev needs to understand the pipeline because a "green local build" doesn't guarantee a green Vercel build.

## What Vercel actually runs

For a Next.js project:

```
1. git clone <repo> at the PR's head commit
2. npm install   (or pnpm install / yarn install, auto-detected)
3. npm run build (which runs `next build` for Next.js)
4. If exit code = 0: deploy. Otherwise: PR status = ❌, no deploy.
```

Two things can pass locally but fail here:

1. **Different Node version.** Vercel defaults to Node 20 (as of 2026). Local might be on 18 or 22. Some packages require >=20 or <22 specifically.
2. **Different dependency resolution.** Vercel does a fresh `npm install` from `package-lock.json`. If the lockfile was generated on a different OS or with different optional deps, results may differ.

## How to catch failures before pushing

Before opening any PR that touches code:

```bash
# Match Vercel's environment as closely as possible
rm -rf .next node_modules
npm ci   # uses lockfile, like Vercel does
npm run build
```

If that succeeds locally with the same Node version as Vercel, the Vercel build should also succeed. If it fails locally, the PR is not ready.

## Common Vercel build failures

| Error message | Cause | Fix |
|---|---|---|
| `Module not found: Can't resolve 'X'` | Package added to imports but not `package.json` | Run `npm install <pkg>`, commit the lockfile change |
| `Type error: ... is missing the following properties` | TS strict mode catches what tsserver missed | Read the error, fix the type |
| `Unhandled Runtime Error: useState is not a function` | Server Component using a hook — see [[rsc-styled-jsx-trap]] | Add `"use client"` at top |
| `styled-jsx: ...` | styled-jsx in a Server Component — see [[rsc-styled-jsx-trap]] | Remove styled-jsx, use Tailwind |
| `Cannot find module 'fs'` | Server-only import in a Client Component | Move to Server Component or use a Vercel API route |
| Build hangs at `Creating an optimized production build` | Often an infinite loop in `generateStaticParams` or a circular import | Read the file that's stalling, find the loop |
| `Error: Cannot read properties of undefined (reading 'X')` during build | Page accessing data at module top-level instead of inside the component | Move the data access inside the component function |

## PR previews are the real test

Vercel auto-deploys every PR to a preview URL. After opening a PR, wait for the green "Visit Preview" comment and click through to the preview URL. Manually verify:
- The page renders (not a Next.js error overlay)
- The change you made is actually visible
- Responsive layout works at mobile width (see [[tailwind-breakpoints]])

A merged PR that wasn't checked on the preview is a production-bug-shaped object.

## Build-time vs runtime

Some Next.js errors only happen at runtime (browser), not during `npm run build`. These pass the Vercel build pipeline and break on the preview URL:
- Client-side hook order changes between renders
- Hydration mismatches (Server-rendered HTML differs from Client-rendered)
- API route errors when the page fetches at runtime

Always click the preview URL. Always.

## Links

- [[nextjs-app-router]] — Server vs Client Component rules
- [[rsc-styled-jsx-trap]] — most common build failure
- [[github-pr-flow]] §5 — verify step
