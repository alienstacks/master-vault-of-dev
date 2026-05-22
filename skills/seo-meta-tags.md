---
name: seo-meta-tags
description: Add or fix SEO meta tags, Open Graph tags, and JSON-LD structured data on a web page
version: 1.0.0
agent: dev
tags: [seo, meta, open-graph, structured-data, frontend]
inputs: [repo, page_path, page_type, content_data]
outputs: [pull_request_url]
---

When asked to add or fix SEO meta tags and structured data:

**STEP 1 — READ THE TARGET PAGE**
Read the file specified in the task. Identify:
- How the page sets its `<title>` and `<meta>` tags (via `<Head>`, `export const metadata`, Helmet, etc.)
- What JSON-LD is already present (search for `application/ld+json`)
- What content data is available (title, description, image, author, date, etc.)

If the page is a Next.js App Router page, the metadata export pattern is required (NOT next/head). See [[nextjs-app-router]] for why.

**STEP 2 — IMPLEMENT META TAGS**
Add or fix these tags (adapt to the framework's metadata API):

```html
<title>Page Title | Site Name</title>
<meta name="description" content="150–160 char description with target keyword" />
<meta name="robots" content="index, follow" />

<!-- Open Graph -->
<meta property="og:title" content="Page Title" />
<meta property="og:description" content="Same as meta description" />
<meta property="og:type" content="article" />  <!-- or "website" -->
<meta property="og:url" content="https://domain.com/path" />
<meta property="og:image" content="https://domain.com/og-image.jpg" />

<!-- Twitter -->
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:title" content="Page Title" />
<meta name="twitter:description" content="Same as meta description" />
```

For Next.js App Router, the same fields go in a `metadata` export:

```typescript
export const metadata: Metadata = {
  title: 'Page Title | Site Name',
  description: '...',
  openGraph: { title: '...', description: '...', type: 'article', url: '...', images: ['...'] },
  twitter: { card: 'summary_large_image', title: '...', description: '...' },
};
```

**STEP 3 — JSON-LD STRUCTURED DATA**
Pick the right schema type based on the page:

Blog post → `BlogPosting`:
```json
{
  "@context": "https://schema.org",
  "@type": "BlogPosting",
  "headline": "...",
  "datePublished": "YYYY-MM-DD",
  "author": {"@type": "Organization", "name": "Company Name"},
  "description": "...",
  "url": "https://..."
}
```

FAQ page → `FAQPage`. Service page → `Service` or `LocalBusiness`. Org → `Organization`.

**Rules:**
- Never add placeholder values ("YOUR_TITLE_HERE") — use real data from the page or infer from context
- Validate JSON-LD is syntactically correct before committing
- If OG image doesn't exist, note it in the PR body ("OG image at /public/og-image.jpg needs to be created")
- Match the existing metadata API pattern exactly (don't mix Helmet + next/head + metadata export in the same codebase)
- For App Router pages, the page file must be a Server Component for `metadata` export to work — see [[rsc-styled-jsx-trap]]
