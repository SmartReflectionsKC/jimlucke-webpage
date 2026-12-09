# Jim Lucke — Personal Innovation Portfolio (`jimlucke.com`)

Personal innovation portfolio and editorial website for Jim Lucke, built with React 19, Vite 7, TypeScript, Tailwind CSS v4, and optional Sanity Content Lake orchestration.

- **Canonical Workspace:** `~/Development/JimLucke-Website`
- **GitHub Repository:** `https://github.com/SmartReflectionsKC/jimlucke-webpage.git`
- **Production Domain:** `https://jimlucke.com`

> **Production Deployment Warning:** Hostinger GitHub integration is active with automatic deployment enabled from `main`. Never push directly to `main` or merge unverified changes without explicit production release authorization. See [AGENTS.md](./AGENTS.md) and [docs/DEVELOPMENT_HANDOFF.md](./docs/DEVELOPMENT_HANDOFF.md).

---

## Runtime & Quick Start

This repository requires **Node.js 22 LTS (`>=22.12.0`)** and **npm 10+** (pinned via [.nvmrc](./.nvmrc) and [.node-version](./.node-version)). Always keep the workspace on local APFS storage (`~/Development/JimLucke-Website`), never inside iCloud-synced `~/Documents` or `~/Desktop`.

```bash
cd ~/Development/JimLucke-Website

# Activate Node.js 22 via fnm (if using fnm)
fnm use

# Deterministic dependency installation (root website + Sanity Studio)
npm ci
(cd studio && npm ci)

# Start offline-safe local development server (defaults to VITE_CONTENT_SOURCE=local)
npx vite --host 127.0.0.1 --port 3000
```

`npm run dev` also starts Vite on port `3000` (note: the existing script binds `--host=0.0.0.0`; prefer `npx vite --host 127.0.0.1 --port 3000` for localhost-only isolation).

---

## Verification & Build Suite

Run the full verification suite before committing or opening a pull request:

```bash
npm run validate      # Validates Field Notes frontmatter, Photography JSON manifests, images, and alt text
npm run lint          # TypeScript type-checking (tsc --noEmit)
npm run build         # Runs validate -> vite build -> post-build secret scanner (dist/)
npm test              # Runs all 107 automated tests across 7 suites (run AFTER build: one test scans dist/)
(cd studio && npm run typecheck && npm run build)
```

---

## Content Architecture & Authoring

- **Structured Portfolio Sections:** `src/data/siteContent.ts` (Hero, Mission Dashboard, Working On Now, Projects, Workshop, About, Connect).
- **Field Notes (Markdown):** `content/field-notes/*.md` (`_template.md` and `_`-prefixed files are excluded; `published: false` drafts preview locally and are excluded from production builds).
- **Photography Galleries (JSON):** `content/photography/*.json` paired with static images under `public/images/photography/` and portrait `public/images/jim-lucke.jpeg`.
- **Content Source Modes (`VITE_CONTENT_SOURCE`):**
  - `local` *(Application & Local Dev Default)*: Uses bundled repository Markdown/JSON exclusively with zero external Sanity API requests.
  - `hybrid` *(Verified Live Production Mode on Hostinger)*: Queries Sanity Content Lake (`projectId: wml93cow`, `dataset: production`) first and falls back to bundled local content only on network/query error.
  - `sanity`: Queries Sanity Content Lake exclusively without local fallback.

Refer to [CONTENT_GUIDE.md](./CONTENT_GUIDE.md) for step-by-step instructions on authoring Field Notes, adding Photography Galleries, and optimizing imagery.

---

## Deployment (Hostinger)

Production (`https://jimlucke.com`) is deployed by Hostinger's GitHub integration with **automatic deployment enabled**; the live deployment originates from `main` (Node.js 22, `npm run build`, output `dist/`). Whether non-`main` branches can trigger deployments is **not conclusively established** — do not push branches or merge to `main` without explicit owner authorization. Details: [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md), [docs/DEVELOPMENT_HANDOFF.md](./docs/DEVELOPMENT_HANDOFF.md).

---

## Canonical Documentation

| Document | Purpose |
| :--- | :--- |
| [AGENTS.md](./AGENTS.md) | Mandatory safety guardrails, deployment protections, and verification gates for AI agents and developers |
| [CONTENT_GUIDE.md](./CONTENT_GUIDE.md) | Editorial guide for writing Markdown Field Notes, Photography JSON manifests, and image preparation |
| [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) | System architecture, Sanity Content Lake orchestration, Hostinger hosting/DNS/email, and security controls |
| [docs/DEVELOPMENT_STATUS.md](./docs/DEVELOPMENT_STATUS.md) | Current migration baseline, verified production state, 107-test baseline, and active defect/security backlog |
| [docs/ROADMAP.md](./docs/ROADMAP.md) | Prioritized security remediation, deployment hardening, SEO enhancements, and media roadmap |
| [docs/WORKSTATION_SETUP.md](./docs/WORKSTATION_SETUP.md) | Interchangeable M4 Mac mini and Apple Silicon MacBook Pro setup using `fnm` and Node.js 22 |
| [docs/DEVELOPMENT_HANDOFF.md](./docs/DEVELOPMENT_HANDOFF.md) | Cross-workstation handoff workflow, branch policy, Sanity operational rules, and release checklist |
