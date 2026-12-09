# System Architecture — `JimLucke-Website` (`jimlucke.com`)

## 1. Overview

`JimLucke-Website` (`DWM-05`) is a static Single-Page Application (SPA) personal innovation portfolio for `https://jimlucke.com`, accompanied by an embedded Sanity Studio v6 workspace (`studio/`) and guarded server-side Sanity Content Lake migration utilities (`scripts/migration/`).

- **Frontend Stack:** React 19 (`^19.0.1`), Vite 7 (`^7.3.6`), TypeScript (`~5.8.2`), Tailwind CSS v4 (`@tailwindcss/vite ^4.1.14`), Motion (`motion` / `framer-motion`), Lucide React, `react-markdown`, and `@portabletext/react`.
- **CMS Workspace (`studio/`):** Sanity Studio v6 (`sanity ^6.15.0`, React `^19.2.2`), targeting Sanity Project ID `wml93cow` (`dataset: production`, `studioHost: jimlucke`).
- **Active Backend Server:** **None.** Although root `package.json` and `.env.example` retain unused template dependencies (`express`, `@google/genai`, `GEMINI_API_KEY`, `APP_URL`) from the project's initial Google AI Studio React template scaffold, no server runtime (`server.js`) or Gemini API call is imported or executed anywhere in the application.

---

## 2. Application Structure & Component Topology

```text
~/Development/JimLucke-Website/
├── index.html                  # Document shell, dark-theme defaults, Open Graph tags, Google Fonts
├── src/
│   ├── main.tsx                # React 19 root mount
│   ├── App.tsx                 # Top-level section layout + shareable modal & Sanity content hooks
│   ├── data/siteContent.ts     # Structured copy for Hero, Mission Dashboard, WorkingOnNow, Projects, Workshop, About, Connect
│   ├── components/             # 11 UI components (Header, Hero, CredibilityStrip, WorkingOnNow, Projects, Workshop, Photography, FieldNotes, PortableTextRenderer, About, Connect, Footer)
│   ├── sanity/                 # Content Lake config, client, GROQ queries, adapters, image URL builder, orchestrator, React hooks
│   └── utils/                  # YAML frontmatter parser, local Markdown/JSON loader, query-preserving section navigation, reduced-motion helpers, focus-trapped shareable modal hook
├── content/
│   ├── field-notes/*.md        # Bundled Markdown essays (+ _template.md)
│   └── photography/*.json      # Bundled Photography gallery JSON manifests
├── public/
│   ├── favicon.svg             # Vector site icon
│   └── images/                 # Portrait (jim-lucke.jpeg) and photography/* gallery JPEGs
├── scripts/
│   ├── validate-content.ts     # Build-time content, image, zero-byte, and alt-text validator
│   ├── scan-secrets.ts         # Post-build dist/ secret & VITE_* variable allowlist scanner
│   └── migration/*.ts          # Guarded Sanity Content Lake migration, public-ID correction, verification & rollback CLIs
├── studio/                     # Embedded Sanity Studio v6 application (own package.json & lockfile)
└── test/                       # 7 automated Node/TSX test suites (107 test cases)
```

### Deep-Linkable Modal Navigation

The SPA runs at `/` with anchor scrolling (`#working-on`, `#projects`, `#workshop`, `#photography`, `#field-notes`, `#about`, `#connect`) managed by `src/utils/navigation.ts` (preserving URL query parameters across hash transitions) and deep-linkable dialog modals managed by `src/utils/useShareableModal.ts`:

- Field Note direct link: `https://jimlucke.com/?note=<slug>`
- Photography Gallery direct link: `https://jimlucke.com/?gallery=<gallery-id>`
- Accessibility: Focus trap (`useFocusTrap`), `Escape` dismissal, trigger focus restoration, `popstate` Back/Forward browser synchronization, and `prefers-reduced-motion` support.

---

## 3. Dual Content-Source Architecture (`local` / `hybrid` / `sanity`)

Dynamic editorial sections (**Field Notes** and **Photography Galleries**) are resolved through `src/sanity/orchestrator.ts` and `src/sanity/config.ts` based on the build-time `VITE_CONTENT_SOURCE` variable:

| Configuration Layer | `VITE_CONTENT_SOURCE` Value | Behavior | Verification Evidence |
| :--- | :--- | :--- | :--- |
| **Application Default** | `local` *(when unset, blank, or unrecognized)* | Uses Vite-bundled `content/field-notes/*.md` and `content/photography/*.json`; makes **zero** Sanity network requests. | Verified in `src/sanity/config.ts` and unit tests (`test/sanity.test.ts`). |
| **Local Development Default** | `local` | Offline-safe local preview and automated test execution without external CMS dependencies. | `.env.example` sets `VITE_CONTENT_SOURCE=local`; no `.env` is required locally. |
| **Verified Production (`https://jimlucke.com`)** | **`hybrid`** | Queries Sanity Content Lake CDN (`projectId: wml93cow`, `dataset: production`, `apiVersion: 2026-09-01`) first. Successful responses (including `[]`) are authoritative; falls back to bundled local Markdown/JSON **only** on network, configuration, or query failure. Never merges local and Sanity arrays. | Verified via read-only inspection of live `https://jimlucke.com/assets/index-C-7xwz4k.js` compiled `import.meta.env` object. |
| **Optional Exclusive CMS Mode** | `sanity` | Queries Sanity Content Lake exclusively; errors render recoverable retry UI and never fall back to bundled files. | Implemented and tested in `src/sanity/orchestrator.ts`; not currently active in production. |

### Sanity Content Lake Security Model

- Public GROQ queries in `src/sanity/queries.ts` explicitly exclude `drafts.**` and `versions.**` documents (`!(_id in path("drafts.**")) && !(_id in path("versions.**"))`) and omit full Portable Text article bodies from list queries until an individual Field Note modal is opened (`useFieldNoteDetail` with in-flight request deduplication).
- Published root document IDs follow strict period-free public-safe formatting (`fieldNote-<slug>`, `gallery-<id>`, `photo-<hash>`) enforced by `scripts/migration/idValidator.ts`.
- Sanity Studio schemas (`studio/schemaTypes/`) define `fieldNote`, `gallery`, `photo`, and `blockContent`.

---

## 4. Production Hosting, DNS, Contact & Analytics Topology

- **Production Domain:** `jimlucke.com` and `www.jimlucke.com`
- **DNS Provider:** Hostinger Authoritative DNS (`athena.dns-parking.com`, `apollo.dns-parking.com`)
- **Web Hosting & CDN:** Hostinger (`platform: hostinger`, `panel: hpanel`, `server: hcdn`, `www.jimlucke.com.cdn.hstgr.net`)
- **Production Deployment Pipeline:**
  - Owner-verified **Hostinger GitHub Integration** is active with **automatic deployment enabled**, building production from `main` (verified live deployment originates from `main` at commit `241a2a514457dd62c2553b9765e2874ca8a8e534`).
  - Owner-confirmed in hPanel: Node.js 22, build command `npm run build`, output directory `dist`. Hostinger therefore builds on its servers.
  - The production build-time environment variables (`VITE_CONTENT_SOURCE=hybrid`, `VITE_SANITY_PROJECT_ID=wml93cow`, `VITE_SANITY_DATASET=production`, `VITE_SANITY_API_VERSION=2026-09-01`) are **inferred from the compiled live bundle** (`import.meta.env` object); the hPanel environment-variable settings themselves have not been inspected. These variables must exist in hPanel for `hybrid` to persist across rebuilds.
  - Zero GitHub Actions workflows (`.github/` absent) and zero manual repository webhooks are configured; Hostinger integrates via its GitHub App connection.
  - Because Hostinger hPanel summary views do not explicitly display branch-exclusivity filters and GitHub branch protection on `main` is currently disabled, direct pushes to `main` are prohibited and new branch pushes require explicit owner deployment-safety clearance.
- **Email & Contact Architecture:**
  - Hosted on **Hostinger Mail** (`mx1.hostinger.com`, `mx2.hostinger.com`, SPF `include:_spf.mail.hostinger.com`).
  - All website contact pathways (`src/components/Connect.tsx` and `WorkingOnNow` modal "Discuss" actions) use client-side `mailto:jim@jimlucke.com?subject=...` links. There are **no** backend form processors, contact submission databases, or transactional email APIs.
- **Analytics & Third-Party Requests:**
  - **Zero analytics or tracking scripts** (no Google Analytics, `gtag`, Plausible, or PostHog).
  - External browser requests are limited to Google Fonts (`fonts.googleapis.com`, `fonts.gstatic.com`) and, when running in `hybrid` or `sanity` mode, Sanity CDN (`*.sanity.io`).

---

## 5. Cloud Infrastructure Isolation

- **Shared Google Cloud Project (`gen-lang-client-0325764410`):** **Zero dependency.** Unlike sibling SmartReflectionsKC applications (`CCKC EventHub`, `EmpowerResponse`, `CollectorHQ`, `SOAR SignUp`), `JimLucke-Website` uses **no** Google Cloud projects, Firebase Web Apps, Firebase Hosting, Firebase Auth, Firestore, or Cloud Storage resources.
- **Dedicated CMS Cloud Dependency:** Sanity.io project `wml93cow` (`production` dataset) is isolated exclusively to `JimLucke-Website`.

---

## 6. Build Pipeline & Security Controls

1. **Pre-Build Content Validation (`npm run validate` / `scripts/validate-content.ts`):** Verifies required YAML frontmatter, valid ISO dates, boolean `published` flags, unique slugs/IDs, physical image existence in `public/`, non-zero image file sizes, and accessible `alt` / `coverImageAlt` descriptions (`>= 5` characters).
2. **Vite Static Bundle (`vite build`):** Outputs static HTML, CSS, JS, and public assets to `dist/` (automatically filtering out `published: false` drafts in production builds).
3. **Post-Build Secret Scanner (`npm run scan-secrets` / `scripts/scan-secrets.ts`):** Scans every text/JS/CSS/JSON/HTML/sourcemap file in `dist/` and fails the build if it detects:
   - Forbidden token identifiers (`SANITY_AUTH_TOKEN`, `SANITY_WRITE_TOKEN`, `SANITY_API_TOKEN`, `SANITY_TOKEN`);
   - Sanity write-token patterns (`sk...`);
   - Any secret value configured in local `.env*` or process environment; or
   - Any `VITE_*` variable outside the explicit 5-variable public allowlist.
4. **Sanity Migration Vault Records:** Historical pre-migration dataset snapshots (`migration-backups/`) and execution manifests (`migration-manifests/`) remain gitignored and are preserved offline in the FileVault-protected workstation archive (`~/secure/jimlucke-website-archive/dwm-05b/`).
