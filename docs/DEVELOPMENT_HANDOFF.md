# Development Handoff Guide — `JimLucke-Website` (`DWM-05`)

This guide defines the standard handoff workflow for switching cleanly between the **M4 Mac mini** and **Apple Silicon MacBook Pro** (and across AI coding agent sessions) at `~/Development/JimLucke-Website`.

---

## 1. Critical Production & Branch Guardrails

- **Live Production (`https://jimlucke.com`):** Hosted on Hostinger (`hpanel` / `hcdn`) with **Hostinger GitHub Integration and Automatic Deployment enabled** on `main` (currently deployed at `241a2a514457dd62c2553b9765e2874ca8a8e534` with `VITE_CONTENT_SOURCE="hybrid"`).
- **Never Push Directly to `main`:** Pushing or merging to `main` triggers automatic production builds on Hostinger, and GitHub branch protection on `main` is currently disabled.
- **DWM-05B Push Hold Notice:** Because Hostinger hPanel does not explicitly display branch-exclusivity rules in its summary UI, pushing new branches (including `docs/dwm-05-workstation-standardization`) to `origin` is gated on owner verification that Hostinger ignores non-`main` branch pushes. Once verified, push non-production branches normally via `git push -u origin <branch-name>`.

---

## 2. Starting a Session on Either Workstation

```bash
cd ~/Development/JimLucke-Website
fnm use 22          # Or confirm `node -v` is >= v22.12.0
git fetch --prune origin
git status
```

1. Confirm the working tree is clean (`git status --porcelain` empty).
2. Switch to or create a non-production feature/fix/docs branch (`git switch <branch>` or `git switch -c <type>/<short-description>`).
3. If `package-lock.json` or `studio/package-lock.json` changed upstream, run `npm ci` (and `cd studio && npm ci`).
4. Run `npm run build && npm test` (`107/107` expected; the build must precede the tests) before making changes to confirm a green baseline.

---

## 3. Content Publishing Workflows

Understanding how content reaches `https://jimlucke.com` is essential because live production runs with `VITE_CONTENT_SOURCE="hybrid"`:

1. **Structured Portfolio Sections (`src/data/siteContent.ts`):**
   - Controls Hero copy, Mission Dashboard, Working On Now, Projects, Workshop, About, and Connect (`mailto:jim@jimlucke.com`).
   - Compiled statically into the JS bundle—changes require a code commit, full test/build pass, and authorized merge to `main`.
2. **Field Notes & Photography Galleries (Hybrid Sanity + Bundled Local Fallback):**
   - **Repository Fallback Files:** `content/field-notes/*.md`, `content/photography/*.json`, and `public/images/**` (see [CONTENT_GUIDE.md](../CONTENT_GUIDE.md)).
   - **Live Production Source (`hybrid`):** In `hybrid` mode, `https://jimlucke.com` queries Sanity Content Lake (`projectId: wml93cow`, `dataset: production`) at runtime first, using bundled Markdown/JSON only if Sanity is unreachable.
   - **Important Operational Implication:** Adding or editing a Markdown Field Note in `content/field-notes/` alone will appear in local `VITE_CONTENT_SOURCE=local` mode, **but will not appear on live `https://jimlucke.com` in `hybrid` mode unless it is also published in Sanity Content Lake (`wml93cow` / `production`)** (either via Sanity Studio in `studio/` or an authorized migration run). Keep local repository content and Sanity Content Lake aligned whenever publishing new articles or galleries.

---

## 4. Ending a Session & Cross-Workstation Handoff Checklist

Before ending work on the M4 Mac mini or MacBook Pro:

1. **Run All Verification Gates:**
   ```bash
   npm run validate
   npm run lint
   npm run build
   npm test
   ```
2. **Inspect Outgoing Diff for Secrets & Portability:**
   - Run `git status --ignored` and `git diff` (or `git show`).
   - Confirm zero `.env*` secrets, Sanity tokens (`sk...`), machine-specific `/Users/<username>/...` paths, or unintended lockfile edits are staged.
3. **Commit & Synchronize (Non-Production Branch Only):**
   - Commit cleanly on your topic branch (never `main`).
   - Once Hostinger non-`main` branch push safety is cleared, push the topic branch (`git push -u origin <branch>`) so the companion Mac can pull immediately via `git fetch origin && git switch <branch>`.
4. **Update Status Docs When Milestones Complete:**
   - Record material architectural changes, defect resolutions, or baseline test count changes in [docs/DEVELOPMENT_STATUS.md](./DEVELOPMENT_STATUS.md) and [docs/ROADMAP.md](./ROADMAP.md).

---

## 5. Retired Workspace & Recovery Archive Reference

- **Retired iCloud Archive (M4 Mac mini):** Preserved untouched in `~/Documents/GitHub - Archive Repository/imlucke-website/jimlucke-webpage` strictly as a retired historical reference pending final MacBook Pro acceptance. Do **not** open, edit, or push from that directory.
- **Local M4 Mac mini Vault Archive:** `~/secure/jimlucke-website-archive/dwm-05b/` (`0700` directory / `0600` files on FileVault storage) holds the verified `--all` Git bundle, source tarball, SHA-256 checksums, and original Sanity `migration-backups/` and `migration-manifests/`. Note: This vault is a local on-machine recovery archive, not an off-machine backup.
