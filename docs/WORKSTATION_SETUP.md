# Workstation Setup — Interchangeable Apple Silicon Development

This guide establishes a reproducible, offline-safe development environment for `JimLucke-Website` (`DWM-05`) across the **M4 Mac mini** and **Apple Silicon MacBook Pro**.

---

## 1. Canonical Directory Standard

- **Required Path:** `~/Development/JimLucke-Website`
- **Storage Rule:** `~/Development` must reside on local FileVault-encrypted APFS storage—**never** inside iCloud Drive, `~/Documents`, or `~/Desktop`. Storing Git repositories or `node_modules` inside iCloud-synced directories causes macOS `SF_DATALESS` file eviction (`git fsck` `mmap` failures) and duplicate conflict symlinks (`* 2`).

Verify FileVault is enabled on the workstation before cloning:

```bash
fdesetup status
# Expected: FileVault is On.
```

---

## 2. Node.js 22 LTS & `fnm` Standardization

Both root `@sanity/client@8.6.2` and `studio/` (`sanity@6.15.0`) require **Node.js `>=22.12.0`** (declared in root `package.json`, `studio/package.json`, `.nvmrc`, and `.node-version`).

### `fnm` Setup & Activation Workflow (M4 Mac mini & MacBook Pro)

1. Verify or install `fnm` via Homebrew (if not already installed):
   ```bash
   which fnm || brew install fnm
   ```
2. Ensure `fnm` shell integration is present in `~/.zshrc`:
   ```bash
   eval "$(fnm env --use-on-cd --shell zsh)"
   ```
3. Inside `~/Development/JimLucke-Website`, install and activate Node.js 22 LTS from `.node-version` / `.nvmrc`:
   ```bash
   cd ~/Development/JimLucke-Website
   fnm install 22
   fnm use 22
   node -v   # Must report v22.12.0 or newer (e.g., v22.23.x)
   npm -v    # Must report npm 10.x+
   ```

*(Note: If Node.js `v22.12.0+` is already active directly via Homebrew `/opt/homebrew/bin/node`, `node -v` is immediately compatible, and `fnm use 22` provides per-project version pinning across sibling workspaces.)*

---

## 3. Independent GitHub Authentication & Clone

Authenticate independently on each workstation (never copy SSH keys, OAuth tokens, or cloud sessions between machines unless using your dedicated password manager / hardware key):

```bash
gh auth status
# If not authenticated:
# gh auth login
```

Clone into the canonical path:

```bash
mkdir -p ~/Development
git clone https://github.com/SmartReflectionsKC/jimlucke-webpage.git ~/Development/JimLucke-Website
cd ~/Development/JimLucke-Website
git fsck --full
```

---

## 4. Reproducible Dependency Installation

Install locked dependencies in **both** the root website and the embedded `studio/` workspace using `npm ci` (never copy `node_modules` between machines and do not run `npm update` during setup):

```bash
cd ~/Development/JimLucke-Website
npm ci
(cd studio && npm ci)
```

Verify zero lockfile modifications occurred:

```bash
git status --porcelain
# Expected: empty output
```

---

## 5. Environment Configuration & Offline-Safe Local Mode

No `.env` or `.env.migration` file is required for routine development, testing, or local builds:

- **Default Local Mode (`VITE_CONTENT_SOURCE=local`):** When no `.env` file is present, `src/sanity/config.ts` defaults strictly to `local` mode, loading `content/field-notes/*.md` and `content/photography/*.json` with **zero** network calls to Sanity Content Lake.
- **Testing Hybrid Read Mode Locally (Optional, Read-Only):** If you explicitly need to test anonymous Sanity CDN reads locally, create an untracked `.env.local` containing only public read variables:
  ```dotenv
  VITE_CONTENT_SOURCE=hybrid
  VITE_SANITY_PROJECT_ID=wml93cow
  VITE_SANITY_DATASET=production
  VITE_SANITY_API_VERSION=2026-09-01
  ```
- **Sanity Write Credentials (`.env.migration`):** Never store `.env.migration` or `SANITY_AUTH_TOKEN` permanently in the workspace. Only populate `.env.migration` temporarily during an owner-authorized Sanity migration ceremony, and remove it afterward.
- **Historical Sanity Recovery Vault:** Original pre-migration dataset snapshots (`migration-backups/`) and execution manifests (`migration-manifests/`) are archived on the M4 Mac mini at `~/secure/jimlucke-website-archive/dwm-05b/` (`0700` directory / `0600` files). They are not needed in the active workspace for development, testing, or building.

---

## 6. Workstation Acceptance Verification Checklist

Run the full verification suite after setup:

```bash
cd ~/Development/JimLucke-Website

# 1. Content & image manifest validation
npm run validate

# 2. Root TypeScript check
npm run lint

# 3. Production static build + post-build secret scanner
npm run build

# 4. Complete automated test suite (107 tests; must run AFTER build)
npm test

# 5. Sanity Studio TypeScript check + static build
(cd studio && npm run typecheck && npm run build)

# 6. Localhost-isolated dev preview (optional manual check)
npx vite --host 127.0.0.1 --port 3000
```
