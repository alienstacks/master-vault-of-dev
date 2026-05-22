---
name: inline-styles-trap
description: Don't reach for inline `style=` to fix a broken layout — it's almost always a Tailwind utility you're missing
version: 1.0.0
agent: dev
tags: [trap, css, tailwind, frontend]
---

# Trap: inline styles to "just fix" a layout

Dev is reading a broken page. The CSS looks fine. He's frustrated. He adds `style={{ marginTop: '20px' }}` to push something down. The PR ships. Eight files have inline-style overrides by the end of the week. The codebase becomes harder to maintain.

This is the second-biggest Dev anti-pattern after [[rsc-styled-jsx-trap]]. The fix is identical: **use Tailwind utility classes.**

## The pattern

```tsx
// ❌ Don't do this
<div style={{ marginTop: '20px', padding: '16px', backgroundColor: '#f5f5f5' }}>
  <h2 style={{ fontSize: '24px', fontWeight: 'bold' }}>Title</h2>
</div>

// ✅ Do this
<div className="mt-5 p-4 bg-gray-100">
  <h2 className="text-2xl font-bold">Title</h2>
</div>
```

## Why inline styles are the wrong tool

1. **They override responsive utility classes silently.** `<div className="md:grid-cols-3" style={{ display: 'flex' }}>` — the inline style wins at all breakpoints. The Tailwind class is dead code. You don't see this until you test on mobile.

2. **They duplicate logic that already exists.** Every common style — margin, padding, font size, color — has a Tailwind utility. Reaching for inline means you didn't look.

3. **They're invisible to design tokens.** If the codebase has CSS variables defined in `globals.css` or a `theme.css`, inline styles bypass them. Color drift across the site.

4. **They make refactor expensive.** Changing the brand color across 50 files of `style={{ color: '#123456' }}` is a manual find-and-replace nightmare. Changing one Tailwind config value updates everything.

## When inline styles ARE okay

Rare cases:
- **Truly dynamic values from runtime data** — `style={{ width: `${percentage}%` }}` for a progress bar. Tailwind can't generate arbitrary percentages.
- **CSS variables that must be set inline** — `style={{ '--card-accent': customColor }}` then Tailwind references `var(--card-accent)`.
- **Animation styles that need to read from JS state** — though prefer Framer Motion or a CSS animation when possible.

If your inline style is a static value (a fixed margin, a fixed color, a fixed font size), it should be a Tailwind class.

## How to recover when you find inline styles in the codebase

If Dev opens a file and sees inline-style chaos:

1. **Don't refactor the whole file unless that's the task.** Match the existing pattern in the section you're editing.
2. **Do refactor in the area you're touching.** If you're fixing the layout in a `<section>`, clean up inline styles in that section. Don't leave new code styled the wrong way.
3. **Surface the tech debt in the PR body.** "Note: this file has 14 inline-style usages. Refactored 3 of them in this PR. Worth a follow-up cleanup task."

## The check before pushing

Open the diff. Count `style=` in the +'d lines. If > 0, ask: was this dynamic (justified) or static (lazy)? Convert the lazy ones to Tailwind classes.

## Links

- [[tailwind-breakpoints]] — the right way to do responsive
- [[rsc-styled-jsx-trap]] — sister trap
- [[nextjs-app-router]] — RSC context
- [[github-pr-flow]] §4 — calls this
