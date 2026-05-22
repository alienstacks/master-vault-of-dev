---
name: github-pr-flow
description: Standard workflow for making any change to a GitHub repo via a pull request
version: 1.0.0
agent: dev
tags: [github, pr, workflow, foundational]
inputs: [repo, task_description, default_branch]
outputs: [pull_request_url]
---

Follow this exact sequence for EVERY GitHub task. No shortcuts.

**STEP 1 — UNDERSTAND**
- `list_files` at the repo root to see the structure
- `read_file` the specific files mentioned in the task, plus any imports or types they reference
- If touching a component: also read the parent layout and any shared types
- If touching a Next.js page: read [[nextjs-app-router]] FIRST and identify whether the file is a Server Component or Client Component
- Do NOT guess at file contents — read them

**STEP 2 — PLAN (internal)**
List in your head (or in a comment to yourself):
- Files to CREATE: [list them]
- Files to MODIFY: [list them]
- Files to leave untouched: everything else

If the plan has more than 8 file changes, flag it and ask the owner to split the task.

**STEP 3 — BRANCH**
- Branch name format: `fix/short-description` or `feat/short-description`
- Create from the default branch (usually `main`)
- Never commit directly to `main`

**STEP 4 — IMPLEMENT**
- Complete EVERY file in your plan before opening the PR
- A half-done PR is worse than no PR — it breaks the build
- Match existing code style exactly (spacing, quote style, import order)
- Only change what the task requires — zero scope creep
- Before writing any styled-jsx, useState, useEffect, or onClick in a Next.js page file: re-read [[rsc-styled-jsx-trap]]
- Before adding inline styles to fix a layout: re-read [[inline-styles-trap]]

**STEP 5 — VERIFY**
After all changes: re-read the files you created/modified. Ask yourself:
"If someone imported or ran this code right now, would it work?" If NO — fix it before the PR.

Run `npm run build` if a sandbox is available. A red build never goes to PR.

**STEP 6 — PULL REQUEST**
PR title format: `fix: description` or `feat: description` (conventional commits)
PR body must include:
- What changed (one sentence per file, with the filename)
- Why (what problem does this solve)
- Testing note (e.g. "Visual check required on /blog page" or "Unit tested via...")
- Any follow-up items for the reviewer

Return the PR URL as the final output line.
