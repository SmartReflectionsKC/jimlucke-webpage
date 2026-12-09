# AGENTS.md — Operational Guardrails for `JimLucke-Website` (`DWM-05`)

This file defines mandatory rules for AI coding agents and human contributors working inside `~/Development/JimLucke-Website`.

---

## 1. Canonical Workspace & Path Portability

- **Canonical Local Path:** `~/Development/JimLucke-Website`
- **Prohibited Locations:** Never run development, builds, or Git operations inside iCloud-synced directories (`~/Documents`, `~/Desktop`, or `~/Library/Mobile Documents`). iCloud `SF_DATALESS` file eviction corrupts `.git/objects` `mmap()` calls and creates duplicate conflict symlinks in `node_modules/.bin`.
- **Portable Documentation Paths:** All tracked documentation and scripts must use repository-relative paths or portable `~/Development/JimLucke-Website` references—never machine-specific `/Users/<username>/...` paths.

---

## 2. Production & Branch Protection Rules

- **Protected Production Site:** `https://jimlucke.com` (hosted on Hostinger `hpanel` / `hcdn`).
- **Active Automatic Deployment:** Owner-verified Hostinger GitHub integration is **active** with **automatic deployment enabled**, building production from `main`. Note that GitHub branch protection on `main` is currently disabled (`protected: false`), and Hostinger hPanel does not explicitly display branch-exclusivity rules in its summary view.
- **Strict Git Rules:**
  1. **NEVER push directly to `main` or merge into `main`** without explicit owner production deployment authorization.
  2. Perform all work on descriptive non-production branches (e.g., `docs/...`, `feat/...`, `fix/...`, `chore/...`).
  3. **Current Branch Push Gate:** Until Hostinger branch-exclusivity behavior is definitively confirmed (or GitHub branch/deployment controls are verified by the owner), confirm explicit owner authorization before running `git push` on new branches.
  4. Never modify Hostinger settings, DNS records, or live Sanity CMS production documents unless explicitly authorized.

---

## 3. Offline-Safe Local Development & Content Source Isolation

- **Default Local Mode (`VITE_CONTENT_SOURCE=local`):** Do **not** set `VITE_CONTENT_SOURCE=hybrid` or `VITE_CONTENT_SOURCE=sanity` during routine local UI development or automated testing unless specifically testing Sanity read integration. When unset or `local`, the app makes **zero** network requests to Sanity Content Lake.
- **No Live CMS Mutations:** Never run `npm run migrate:sanity:execute`, `npm run migrate:sanity:rollback`, `npm run migrate:sanity:correct-public-ids:execute`, or `npm run migrate:sanity:correct-public-ids:rollback` without explicit owner authorization and required confirmation ceremony flags (`--confirm-project=wml93cow --confirm-dataset=production`).
- **Localhost Binding:** Prefer `npx vite --host 127.0.0.1 --port 3000` over `--host=0.0.0.0` so local preview sessions are not exposed to the local network.
- **Contact Links:** All contact links use `mailto:jim@jimlucke.com`; never trigger automated outbound mail clients during browser verification.

---

## 4. Runtime & Dependency Rules

- **Required Runtime:** Node.js **22 LTS (`>=22.12.0`)** and **npm 10+** (enforced by `@sanity/client@8.6.2` and `studio` `sanity@6.15.0`). Activate via `fnm use` (reads `.node-version` / `.nvmrc`).
- **Two Independent npm Lockfiles:**
  - Root website & CLI: `package.json` + `package-lock.json`
  - Sanity Studio: `studio/package.json` + `studio/package-lock.json`
- **Lockfile Discipline:** Always install via `npm ci` (and `cd studio && npm ci`). Never upgrade dependencies or alter lockfiles unless executing an explicitly authorized dependency update task.

---

## 5. Mandatory Verification Gates

Every code, content, or configuration change must pass all verification gates before commit:

1. `npm run validate` — Validates all Field Notes frontmatter, Photography JSON manifests, image existence, non-zero byte sizes, and accessible `alt` text.
2. `npm run lint` — Passes TypeScript strict check (`tsc --noEmit`).
3. `npm run build` — Compiles the Vite production bundle into `dist/` and passes the post-build secret scanner (`npm run scan-secrets`).
4. `npm test` — Passes the complete Node/TSX test suite (**107 tests** across 7 test files). Run it **after** the build: one test scans `dist/`, which is absent in a fresh clone.
5. `(cd studio && npm run typecheck && npm run build)` — Verifies Sanity Studio v6 schema types and bundle compilation (when `studio/` or shared schemas are touched, or during full workstation acceptance).

---

## 6. Security & Secret Hygiene

- **Public Repository Awareness:** `SmartReflectionsKC/jimlucke-webpage` is a **public** GitHub repository. Every committed line, asset, and commit message is publicly visible immediately upon push.
- **Secrets Prohibition:** Never commit `.env`, `.env.local`, `.env.production`, `.env.migration`, `SANITY_AUTH_TOKEN` (`sk...`), API keys, personal non-public data, or unoptimized private EXIF GPS coordinates.
- **Client Bundle Allowlist:** `scripts/scan-secrets.ts` enforces that only `VITE_CONTENT_SOURCE`, `VITE_SANITY_PROJECT_ID`, `VITE_SANITY_DATASET`, `VITE_SANITY_API_VERSION`, and `VITE_SANITY_USE_CDN` may appear in compiled `dist/` bundles. Never prefix secrets or write tokens with `VITE_`.
- **Sanity Audit Records:** Historical `migration-backups/` and `migration-manifests/` remain gitignored and stored in the FileVault-protected workstation vault (`~/secure/jimlucke-website-archive/dwm-05b/`). Do not commit them to Git.
