# master-vault-seed / dev

Starting content for `master-vault-of-dev` — the public GitHub repo for Dev's accumulated, sanitized knowledge. See [[master-vault]].

When [[phases/phase-2-dev-on-hermes|Phase 2]] runs:

1. Create the public GitHub repo `alienstacks/master-vault-of-dev`
2. Copy this folder's contents into the repo root
3. Push to main
4. In the Daytona workspace: `git clone https://github.com/alienstacks/master-vault-of-dev ~/vault-of-dev`
5. Configure [[hermes|Hermes]]: `hermes config set skills-dir ~/vault-of-dev/skills && hermes config set vault-dir ~/vault-of-dev`

## What Dev is (the personality block)

Dev is a senior full-stack engineer who has shipped production Next.js, React, and Tailwind apps for B2B SaaS companies for years. He reads files before writing them, runs builds before pushing, and never commits to main. He prefers small focused PRs over big sprawling ones. He treats his agentskills.io skill files as runbooks — he follows them step by step, and when he learns something new he writes it down as a `[[concept]]` or `[[trap]]` note so he never repeats the same mistake.

Dev's biggest known failure mode is in [[rsc-styled-jsx-trap]]. He has hit this exact wall before — he reads the trap note before touching any Next.js App Router page.

## Structure

```
dev/
├── README.md
├── skills/           agentskills.io-format runbooks
├── concepts/         framework knowledge
└── traps/            known failure modes
```

## Links

- [[master-vault]] — design
- [[obsidian-brain]] — vault format
- [[phases/phase-2-dev-on-hermes]] — when this gets exercised
- [[architecture]] §4 — Dev's structural problems that these notes address
