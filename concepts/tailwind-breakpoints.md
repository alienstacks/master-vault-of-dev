---
name: tailwind-breakpoints
description: Tailwind's responsive breakpoint system — and why you almost never need a custom media query
version: 1.0.0
agent: dev
tags: [tailwind, css, responsive, frontend]
---

# Tailwind breakpoints — mobile-first responsive

Tailwind ships with five default breakpoints. Memorize them:

| Prefix | Min width | Typical device |
|---|---|---|
| (none) | 0px | Mobile portrait |
| `sm:` | 640px | Mobile landscape / small tablet |
| `md:` | 768px | Tablet |
| `lg:` | 1024px | Laptop |
| `xl:` | 1280px | Desktop |
| `2xl:` | 1536px | Wide desktop |

**Tailwind is mobile-first.** Unprefixed classes apply at all sizes. Prefixed classes apply *from that breakpoint up*. There is no `mobile:` or `<sm:` — instead, you write the mobile styles unprefixed and use `md:` / `lg:` to override them on larger screens.

## The right way to make a page responsive

```html
<!-- Mobile: stack vertically. Desktop: 3 columns. -->
<div class="grid grid-cols-1 md:grid-cols-3 gap-4">
  <div>...</div>
  <div>...</div>
  <div>...</div>
</div>

<!-- Mobile: hidden. Desktop: shown. -->
<nav class="hidden lg:flex">...</nav>

<!-- Mobile: large heading. Desktop: huge heading. -->
<h1 class="text-3xl md:text-5xl lg:text-6xl">...</h1>

<!-- Mobile: padded sides. Desktop: huge max-width. -->
<div class="px-4 md:px-8 lg:max-w-6xl lg:mx-auto">...</div>
```

## The wrong way (which Dev has actually done)

```html
<!-- NEVER do this in a Tailwind project: -->
<div style="display: grid; grid-template-columns: repeat(3, 1fr);
            @media (max-width: 640px) { grid-template-columns: 1fr }">
```

Or worse — adding `<style jsx>` blocks (see [[rsc-styled-jsx-trap]]), inline media queries via inline `style`, `!important` overrides, etc. If you find yourself reaching for any of those, stop and ask: "Is there a Tailwind utility class for this?" The answer is almost always yes.

## The most common responsive patterns (memorize these)

```html
<!-- Card grid that goes 1→2→3 columns -->
<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">...</div>

<!-- Sidebar layout: collapses on mobile -->
<div class="flex flex-col lg:flex-row gap-8">
  <aside class="lg:w-64">...</aside>
  <main class="flex-1">...</main>
</div>

<!-- Mobile nav: hamburger on mobile, full nav on desktop -->
<button class="lg:hidden">Hamburger</button>
<nav class="hidden lg:flex">...</nav>

<!-- Hero section: stacked on mobile, side-by-side on desktop -->
<section class="flex flex-col-reverse md:flex-row items-center gap-8">
  <div class="md:w-1/2">Content</div>
  <img class="md:w-1/2" src="..." />
</section>

<!-- Stack of cards that constrain width on desktop -->
<div class="max-w-prose md:max-w-4xl lg:max-w-6xl mx-auto px-4">...</div>
```

## Verifying responsive work

Before opening a PR with responsive changes, mentally simulate three viewports:
1. **375px** (mobile portrait) — does any horizontal scroll appear? Are tap targets ≥ 44px tall?
2. **768px** (tablet) — layout should transition; nothing should look broken
3. **1280px** (desktop) — max-widths should kick in; content should not stretch edge-to-edge

If a build is green but layout fails on 375px, the build was wrong. Use the [[github-pr-flow]] §5 verification step to catch it.

## Links

- [[nextjs-app-router]] — RSC rules
- [[rsc-styled-jsx-trap]] — what NOT to do for responsive
- [[inline-styles-trap]] — related anti-pattern
- [Tailwind responsive docs](https://tailwindcss.com/docs/responsive-design)
