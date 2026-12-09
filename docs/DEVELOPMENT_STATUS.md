# Development Status — `JimLucke-Website` (`DWM-05`)

**Last Updated:** December 9, 2026 (`DWM-05B` Mac mini Migration & Standardization)  
**Canonical Workspace:** `~/Development/JimLucke-Website`  
**Production Baseline (`main`):** `241a2a514457dd62c2553b9765e2874ca8a8e534`  
**Standardization Branch:** `docs/dwm-05-workstation-standardization`

---

## 1. Workstation Migration Status (`DWM-05`)

- **M4 Mac mini Migration (`DWM-05A` & `DWM-05B`):** **Complete (Local Checkpoint Verified).**
  - Historical iCloud-synced repository retired in place (unmodified) pending final MacBook Pro acceptance.
  - Complete FileVault-protected recovery archive (`0700`/`0600`), verified `--all` Git bundle, and original Sanity `migration-backups/` + `migration-manifests/` preserved in `~/secure/jimlucke-website-archive/dwm-05b/`.
  - Clean canonical clone established on local non-iCloud APFS storage at `~/Development/JimLucke-Website`.
  - Node.js 22 LTS (`>=22.12.0`) runtime standardized via `.nvmrc`, `.node-version`, and root `package.json` `engines` declaration (matching `studio/package.json`).
  - Canonical 7-document SmartReflectionsKC documentation suite completed while retaining [CONTENT_GUIDE.md](../CONTENT_GUIDE.md).
- **GitHub Synchronization Status:** **Intentionally Held Locally.**
  - Owner verification of Hostinger hPanel confirmed GitHub integration and automatic deployment are active on `main` (`241a2a51`), with all 10 historical deployments originating from `main`, but hPanel does not explicitly display branch-exclusivity rules. Per `DWM-05B` deployment safety policy, `docs/dwm-05-workstation-standardization` is committed and verified locally while holding `git push` until branch-specific deployment isolation is confirmed.
- **Apple Silicon MacBook Pro Acceptance:** **Deferred** (ready to execute once `docs/dwm-05-workstation-standardization` is cleared to push to GitHub).

---

## 2. Production & Content Baseline

- **Live Website (`https://jimlucke.com`):** Active on Hostinger (`hpanel` / `hcdn`), deployed from `main` at `241a2a514457dd62c2553b9765e2874ca8a8e534` (last built `2026-10-22T18:11:53Z`).
- **Verified Production Content Mode:** `VITE_CONTENT_SOURCE="hybrid"` against Sanity Content Lake (`projectId: wml93cow`, `dataset: production`, `apiVersion: 2026-09-01`) with bundled local fallback.
- **Published Content Inventory (Bundled & Migrated to Sanity):**
  - **6 Published Field Notes:**
    1. `soar-community-impact-launch` (*2026-10-17*)
    2. `empowerresponse-first-responders` (*2026-08-08*)
    3. `how-can-retired-techies-make-impact` (*2026-08-08*)
    4. `soar-life-center-phase-one` (*2026-07-08*)
    5. `why-practical-technology-matters` (*2026-07-02*)
    6. `what-nonprofits-really-need` (*2026-06-18*)
    *(plus excluded starter template `content/field-notes/_template.md`)*
  - **6 Published Photography Galleries (8 Photographs):**
    1. `abandoned-america` (1 photo)
    2. `graffiti-and-walls` (1 photo)
    3. `corvette-culture` (3 photos)
    4. `community-moments` (1 photo)
    5. `travel-through-a-lens` (1 photo)
    6. `light-texture-detail` (1 photo)
  - **Portfolio Sections (`src/data/siteContent.ts`):** 4 Active Initiatives (`CollectorHQ`, `EmpowerResponse`, `CCKC Event Hub`, `SOAR Life Center`), 4 Projects, 4 Workshop areas, Credibility Strip, About, and 4 `mailto:` Connect cards (LinkedIn card conditionally hidden while `contact.linkedin` is blank).

---

## 3. Automated Test & Build Baseline

| Check | Command | Expected & Verified Baseline |
| :--- | :--- | :--- |
Verified on the M4 Mac mini (Node v22.23.2, npm 10.9.8) from a fresh `npm ci`, with outbound IP traffic denied at the OS level, `VITE_CONTENT_SOURCE` unset, and lockfiles unchanged:

| Check | Command | Verified Result |
| :--- | :--- | :--- |
| **Content Validator** | `npm run validate` | Pass |
| **TypeScript Check (Root)** | `npm run lint` | `0` errors (`tsc --noEmit`) |
| **Production Build & Secret Scan** | `npm run build` | Pass; `scan-secrets` `0` violations; bundle does not embed `VITE_CONTENT_SOURCE` (runtime default `local`) |
| **Automated Test Suite** | `npm test` | **107 / 107 passing** (run *after* `npm run build`) |
| **Sanity Studio** | `(cd studio && npm run typecheck && npm run build)` | Pass |

> [!IMPORTANT]
> **Test ordering:** the test `Secret Scanner: verifies dist/ is clean...` inspects `dist/`, which is gitignored and absent in a fresh clone. Running `npm test` before `npm run build` yields 106/107 (this was observed and root-caused during DWM-05B; it is not a regression). Always run `npm run build` first on a fresh checkout.

---

## 4. Known Defects, Security Findings & Technical Debt

1. **Priority Dependency Security Assessment — Hostinger reports 29 vulnerabilities (P0 Follow-Up):**
   - **Hostinger-reported (hPanel, owner-observed):** 29 vulnerabilities.
   - **Independently observed `npm audit` (read-only, 2026-12-09, from lockfiles at `241a2a5`):** root = 5 (1 moderate, 4 high: `body-parser`, `qs`, `undici`, `vite`, `ws`); `studio/` = 27 (16 moderate, 11 high; includes `ws`, `zod`) — 32 total. The counts differ from Hostinger's 29 (different scan scope/advisory timing); neither figure is reconciled yet. `npm audit fix` was **not** run.
   - No dependencies were upgraded during `DWM-05B` (strict lockfile preservation rule). A dedicated priority security remediation task is scheduled next in [docs/ROADMAP.md](./ROADMAP.md) to audit both root `package-lock.json` and `studio/package-lock.json` and remove unused template packages.
2. **Unused Google AI Studio Template Dependencies (`package.json`):**
   - `express`, `@types/express`, and `@google/genai` (plus `"name": "react-example"` and `clean: "rm -rf dist server.js"`) remain in root `package.json` from initial scaffolding despite zero imports in `src/` or `scripts/`. Removing unused server dependencies will shrink the attack and `npm audit` surface (note: `proxy-addr` in PR #3 was a transitive dependency of unused `express`).
3. **Hostinger Branch-Exclusivity & GitHub Branch Protection:**
   - GitHub `main` currently has `protected: false`, and Hostinger hPanel does not explicitly show branch-exclusivity configuration in its deployment summary.
4. **Missing Social Share Image (`/og-image.jpg`) & Static SEO Files:**
   - `index.html` references `<meta property="og:image" content="/og-image.jpg" />`, which is missing from `public/`.
   - `public/robots.txt`, `public/sitemap.xml`, `<link rel="canonical">`, and `twitter:image` are not yet configured.
5. **Image File Size Optimization:**
   - 7 of 9 images in `public/images/` range between `707 KB` and `1.44 MB` (above the `150–350 KB` guideline in `CONTENT_GUIDE.md`), although all 9 images are verified free of embedded EXIF GPS coordinates.
6. **Dev Script Network Binding:**
   - `package.json` `"dev"` currently specifies `vite --port=3000 --host=0.0.0.0`. Developers should run `npx vite --host 127.0.0.1 --port 3000` locally until the script is tightened in a future code PR.
