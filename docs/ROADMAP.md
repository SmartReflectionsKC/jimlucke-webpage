# Engineering Roadmap — `JimLucke-Website` (`jimlucke.com`)

This roadmap organizes prioritized follow-up tasks identified during the `DWM-05A`/`DWM-05B` discovery, security, and migration assessment.

---

## Phase 1 (P0) — Security & Deployment Governance

### 1.1 Priority Dependency Security Assessment (29 Hostinger-Reported Vulnerabilities)
- **Context:** Hostinger hPanel reports **29** vulnerabilities; read-only `npm audit` on 2026-12-09 independently showed root 5 + `studio/` 27 = 32 (not yet reconciled). Dependencies were intentionally frozen during `DWM-05B`; `npm audit fix` was not run.
- **Actions:**
  - Run `npm audit` in both root (`.`) and Sanity Studio (`studio/`) on an isolated `chore/dependency-security-remediation-*` branch.
  - Prune unused Google AI Studio starter dependencies from root `package.json` (`express`, `@types/express`, `@google/genai`) and update `"name"` from `"react-example"` to `"jimlucke-website"`.
  - Apply targeted, non-breaking security updates across root and `studio/`, re-verify all 107 automated tests + Studio build, and prepare a controlled PR once deployment branch safety is confirmed.

### 1.2 Hostinger Branch-Exclusivity Verification & GitHub `main` Protection
- **Context:** Hostinger automatic deployment is enabled from `main`, while hPanel does not explicitly display branch-exclusivity settings and GitHub branch protection on `main` is disabled.
- **Actions:**
  - Confirm via Hostinger hPanel support/documentation or controlled verification whether GitHub App auto-deployments ignore non-`main` branches.
  - Push `docs/dwm-05-workstation-standardization` once cleared and complete Apple Silicon MacBook Pro parity acceptance.
  - Enable GitHub branch protection rules on `main` (require pull request before merging; block force-pushes).

---

## Phase 2 (P1) — SEO, Social Unfurls & Local Dev Hardening

### 2.1 Open Graph Image & Search Indexing Baseline
- Create and optimize `public/og-image.jpg` (`1200x630`, `< 250 KB`) so `og:image` in `index.html` resolves cleanly on iMessage, LinkedIn, and social shares.
- Add matching `<meta name="twitter:image" content="https://jimlucke.com/og-image.jpg" />` and `<link rel="canonical" href="https://jimlucke.com/" />` in `index.html`.
- Add `public/robots.txt` and `public/sitemap.xml`.

### 2.2 Local Dev Server Binding Hardening
- Update `"dev"` in `package.json` from `vite --port=3000 --host=0.0.0.0` to `vite --port=3000 --host=127.0.0.1` so routine `npm run dev` sessions never bind LAN interfaces by default.

---

## Phase 3 (P2) — Media Performance & Editorial Enhancements

### 3.1 Portfolio Image WebP / Compression Pass
- Losslessly optimize or convert large JPEGs in `public/images/` (`707 KB – 1.44 MB`) toward the `150–350 KB` target documented in [CONTENT_GUIDE.md](../CONTENT_GUIDE.md) while keeping local and Sanity Content Lake assets synchronized.

### 3.2 Article-Specific Social Preview Prerendering
- Implement lightweight build-time static route/meta prerendering (as noted in `CONTENT_GUIDE.md`) so shareable links (`/?note=<slug>` and `/?gallery=<id>` or clean path routes) emit article-specific Open Graph titles, summaries, and cover images.

### 3.3 LinkedIn Profile & Sanity Studio Workflow Refinement
- Populate `siteData.contact.linkedin` in `src/data/siteContent.ts` once the owner desires the conditional LinkedIn card displayed in `#connect`.
- Document whether future Field Notes and Galleries will continue dual-maintenance (Markdown/JSON + Sanity Content Lake `hybrid` mode) or transition exclusively to hosted Sanity Studio (`jimlucke.sanity.studio`) with periodic local snapshot exports.
