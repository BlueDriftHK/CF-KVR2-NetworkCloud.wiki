# ☁️ CF-KVR2-NetworkCloud — Complete Documentation

> One file, one Worker, a cloud that's truly yours.

This manual covers everything from deployment, usage, WebDAV mounting, and API calls to secondary development. A personal cloud drive built on Cloudflare Workers + R2 + KV — a single file of ~3,400 lines, zero build steps, zero servers.

**Live Demo** → [cloud.bjhr.space](https://cloud.bjhr.space) | **Source** → [GitHub](https://github.com/BlueDriftHK/CF-KVR2-NetworkCloud) | **License** AGPL-3.0

---

## Table of Contents

- [1. Overview](#1-overview)
- [2. Quick Deploy](#2-quick-deploy)
- [3. Feature Guide](#3-feature-guide)
- [4. WebDAV Mounting](#4-webdav-mounting)
- [5. API Reference](#5-api-reference)
- [6. FAQ](#6-faq)
- [7. Development Guide](#7-development-guide)
- [8. Changelog](#8-changelog)

---

## 1. Overview

### Why build this

Commercial clouds are either expensive (iCloud 200GB costs $3/mo), slow (some throttle you to KB/s), or untrustworthy (others can see your photos).

Cloudflare's free tier gives you:

| Resource | Free Quota |
|----------|------------|
| Worker requests | 100,000/day |
| R2 storage | 10 GB |
| R2 Class A ops (writes) | 1M/month |
| R2 Class B ops (reads) | 10M/month |
| Egress traffic | **$0** (R2 has no egress fee) |
| KV reads | 100,000/day |

More than enough for personal use. 300+ edge nodes worldwide — millisecond responses from Tokyo to New York. Your data is entirely in your hands: no censorship, no throttling, no one deleting your files.

**Great for:** personal file backup, cross-device sync, sharing photos with family, mounting as a local disk via WebDAV, archiving code projects, temporary file exchange.

### Core features

- 📁 Full file management: upload, download, preview, edit, version control
- 🔗 Flexible sharing: link sharing, upload links, folder encryption, access tokens
- 🎵 Media enhancements: music playback, image slideshow, video snapshots, PDF/Markdown preview
- 🛡️ Client-side encryption: AES-256-GCM, zero-knowledge server
- 🔌 WebDAV protocol: mount as a local disk
- 🎨 Apple-style UI: dark/light theme, bilingual, mobile-responsive
- ⚡ Performance: image compression, upload dedup, parallel reads, DO caching

### Tech stack

| Layer | Technology |
|-------|------------|
| Runtime | Cloudflare Workers (V8 isolates) |
| Storage | R2 (files) + KV (metadata) + Durable Objects (optional cache) |
| Frontend | Vanilla HTML/CSS/JS, inlined in the Worker |
| CDN libs | marked / highlight.js / PDF.js / Chart.js / ExifReader / QRCode.js |

---

## 2. Quick Deploy

Entirely done in the Cloudflare web console, about 5 minutes, no local environment needed.

### Prerequisites

- A [Cloudflare account](https://dash.cloudflare.com/sign-up) (free signup)
- Optional: a domain hosted on Cloudflare DNS (works without one, using the Workers subdomain)

### Step 1 — Create an R2 bucket

R2 stores the actual files.

1. Log into Cloudflare Dashboard
2. Click **R2 Object Storage** in the left menu
3. Click **Create Bucket**
4. Name it `drive`, click create

### Step 2 — Create a KV namespace

KV stores metadata (directory index, sessions, tags, etc.).

1. Click **Workers & Pages** → switch to the **KV** tab
2. Click **Create namespace**
3. Name it `STORE`, click create

### Step 3 — Create a Durable Object (optional)

DO accelerates directory operations and atomic usage counting. **It works fine without it** — the system automatically falls back to pure KV mode.

To configure it, use the `wrangler` CLI:

```toml
# wrangler.toml
[durable_objects]
bindings = [{ name = "DIR", class_name = "DirStore" }]

[[migrations]]
tag = "v1"
new_classes = ["DirStore"]
```

### Step 4 — Create the Worker and paste the code

1. Click **Workers & Pages**
2. Click **Create application** → **Create Worker**
3. Name the Worker `cloud`, click create
4. Click **Edit Code**, delete all default code in the editor
5. Paste the entire content of `_workers.js`
6. Click **Deploy** in the top right

### Step 5 — Configure bindings

Worker detail page → **Settings** → **Bindings** → **Add**:

| Type | Variable name | Bind to |
|------|---------------|---------|
| R2 Bucket | `DRIVE` | the bucket from Step 1 |
| KV Namespace | `STORE` | the namespace from Step 2 |
| Durable Object | `DIR` | the DO from Step 3 (optional) |

> ⚠️ Variable names must match exactly (case-sensitive): `DRIVE`, `STORE`, `DIR`. Click Deploy after adding each binding for it to take effect.

### Step 6 — Set environment variables

**Settings** → **Variables and Secrets** → **Add**:

| Variable | Type | Value | Notes |
|----------|------|-------|-------|
| `DRIVE_PASSWORD` | Secret | your password | **Required**, used for login |
| `DRIVE_TITLE` | Variable | My Drive | Optional, page title |
| `DRIVE_LOGO` | Variable | ☁️ | Optional, top-left icon |

### Step 7 — Bind a custom domain (optional)

By default you get an `xxx.workers.dev` subdomain. To use your own domain:

1. **Settings** → **Domains & Routes** → **Add** → **Custom Domain**
2. Enter `drive.yourdomain.com`, Cloudflare auto-configures DNS and SSL

### Step 8 — Scheduled cleanup (recommended)

**Settings** → **Triggers** → **Cron Schedules** → add `0 3 * * *` (purges expired trash daily at 03:00 UTC).

### ✅ Done — verify it

Open the domain, enter your password to log in, then test:

1. Upload a file → success means R2 + KV bindings work
2. Refresh and the file is still there → directory index works
3. Check the usage bar at bottom-right → shows used space, stats work

### Wrangler CLI deploy (advanced)

```bash
npm install -g wrangler
wrangler login
wrangler r2 bucket create drive
wrangler kv namespace create STORE   # note the returned id
# configure wrangler.toml (add the kv id)
wrangler secret put DRIVE_PASSWORD
npx wrangler deploy
```

```toml
[[kv_namespaces]]
binding = "STORE"
id = "your-kv-id"
```

---

## 3. Feature Guide

The toolbar is grouped into three sets: **Browse**, **Actions**, **Admin**.

### Uploading files

Four ways:

1. **Click upload** — click the "Upload" button and pick files
2. **Drag & drop** — drag files or folders into the dashed zone
3. **Paste upload** — after a screenshot, just `Ctrl+V`, auto-named `paste-timestamp.png`
4. **Large files** — anything over 5MB automatically uses chunked upload, no action needed

On upload it auto-generates thumbnails, compresses oversized images (if compression is on), and skips duplicate files with the same name and size.

### Previewing files

Click a filename to open the preview modal:

| Type | Effect |
|------|--------|
| Image | shown directly, arrow through images in the same folder |
| Video | built-in player, snapshot button at bottom-right |
| Audio | enters playlist mode, auto-advances |
| Text/code | syntax-highlighted |
| Markdown | click "Render" to toggle the formatted view |
| PDF | rendered online (up to 50 pages) |

Preview shortcuts: `←` `→` switch files, `Esc` to close.

### Editing text files

In a text file preview, click "Edit", change it, then "Save". Each save keeps the old version automatically; click "History" to view and roll back (up to 5 versions).

### Directory management

- **New folder** — type a name in the top input, click `＋`
- **Enter folder** — click the folder name, or navigate via breadcrumb / sidebar tree
- **Rename** — click the inline "Rename" button, or select and press `F2`
- **Move** — click "Move" and pick a target, or drag the file onto the sidebar tree
- **Delete** — click "Delete" (goes to trash), or select and press `Delete`

### Batch operations

Select multiple files (or `Ctrl+A` to select all) and a batch toolbar appears: batch delete, batch download, batch rename (`{n}` index, `{d}` date — e.g. `{n}_{d}` → `1_2026-09-11.jpg`).

### Search

Type a keyword in the top search box and press Enter — global search across all folders. `Ctrl+F` focuses the search box.

### Favorites & recent

Click the star icon on a file row to favorite it; the toolbar "Fav" shows your favorites. "Recent" auto-tracks files you've opened lately.

### Tag system

Click the 🏷 button on a file row (or right-click → "Tag") to tag files, with custom colors. Click a tag in the sidebar "Tags" section to filter. The toolbar "Tag" button opens the tag manager.

### ZIP download / extract

- **ZIP** — package the current folder into a ZIP download (parallel reads, up to 200 files / 50MB)
- **Extract** — ZIP files show an "Extract" button; click to unzip into the current folder

### Share links

Click "Share" on a file row: set valid days + max accesses (0 = unlimited) + optional password. After generating, the link is copied automatically and a QR code is shown.

### Upload links

Click the "ULink" toolbar button to generate an upload page link. Others can open it to upload into your current folder **without logging in**. Set validity and max upload count.

### Folder encryption

Enter the folder to protect, click "Lock" and set a password. After that, anyone (including you) must unlock before accessing. Leave empty to remove.

### Client-side encryption

Click the toolbar "Encrypt" button or right-click a file → "Encrypt": enter a password → AES-256-GCM encryption happens in your browser → uploads as `name.enc`. Decrypt the same way.

> ⚠️ If you lose the password, it's unrecoverable — the server can't decrypt either (zero-knowledge by design).

### File notes

Click the 📝 button on a file row to attach a text note, stored in KV.

### Image compression toggle

Click the toolbar "Compress" button to toggle. When on, images larger than 2048px are auto-resized in the browser before upload to save space and bandwidth.

### Admin panel (⚙ expand)

Click the toolbar "⚙ Admin" button to expand a second row: 📊 Stats (usage donut chart), 📋 Log (last 200 operations), 📋 Dups (find duplicates by hash), 🔑 Tokens (create access tokens), 🌐 WebDAV (endpoint info).

### Trash

Click "Trash" — deleted files live here, restorable or permanently deletable. Auto-purged after 30 days by default (requires the cron task).

### View & theme

Top-right: "Grid" toggles layout, 🌗 cycles dark/light/follow-system, EN/中文 switches language. Preferences are saved to localStorage.

### Context menu

Right-click a file: download / share / tag / note / encrypt / history / rename / move / delete.

---

## 4. WebDAV Mounting

Mount the drive as a local disk and access cloud files like a USB drive.

### Step 1 — Create an access token

1. Log in → click "⚙ Admin" → click "🔑 Tokens"
2. Enter a name, choose permission (Read = read-only / Read+Write)
3. Click `＋` to create, **copy the generated Token** (shown only once)

### Step 2 — Configure the client

| Parameter | Value |
|-----------|-------|
| URL | `https://yourdomain.com/dav/` |
| Auth | **Bearer Token** |
| Token | the one from Step 1 |

> ⚠️ The auth method is Bearer Token, not username/password.

**Raidrive (recommended, cross-platform):** Add Connection → WebDAV → URL `https://yourdomain.com/dav/` → add header `Authorization: Bearer yourToken` → mount.

**macOS Finder:** Go → Connect to Server (`⌘K`) → `https://yourdomain.com/dav/` (native doesn't support Bearer; use a third-party client).

**Cyberduck:** Open Connection → WebDAV → server = your domain, path = `/dav/`.

### Supported operations

| Operation | Method | Supported |
|-----------|--------|-----------|
| Browse directory | PROPFIND | ✅ |
| Download file | GET | ✅ |
| Upload file | PUT | ✅ |
| Create folder | MKCOL | ✅ |
| Delete | DELETE | ✅ |
| Rename/move | MOVE | ⬜ not implemented |

### Security notes

A leaked token = others can access your files; revoke anytime in the "🔑 Tokens" panel. Use a different token per device, and Read permission for read-only scenarios. All WebDAV operations are recorded in the activity log.

---

## 5. API Reference

### Authentication

**Method 1: Session Token**

```bash
curl -X POST https://yourdomain.com/api/login -F "password=yourpass"
# returns {"token":"xxxxx","ok":true}
curl "https://yourdomain.com/api/list?path=/&token=xxxxx"
```

**Method 2: Access Token** — created in the Tokens panel, passed the same way via `?token=`.

### Common status codes

| Code | Meaning |
|------|---------|
| 200 | Success |
| 401 | Unauthorized |
| 404 | Not found |
| 409 | Conflict |
| 413 | Size limit exceeded |
| 423 | Folder locked |
| 500 | Internal error |

### Endpoint overview

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/login` | Login (multipart, field password) |
| GET | `/api/list?path=&size=1` | List directory |
| POST | `/api/upload?path=` | Upload (multipart: file/thumb/relPath) |
| GET | `/api/download?path=` | Download |
| GET | `/api/preview?path=` | Preview (inline) |
| GET | `/api/thumb?path=` | Thumbnail |
| POST | `/api/save?path=` | Save text (body plain text) |
| DELETE | `/api/delete?path=` | Delete (to trash) |
| PUT | `/api/rename` | Rename `{path,newName}` |
| PUT | `/api/move` | Move `{path,target}` |
| POST | `/api/batch-delete` | Batch delete `{paths:[]}` |
| POST | `/api/batch-rename` | Batch rename `{paths,pattern}` |
| POST | `/api/mkdir?path=` | Create folder `{name}` |
| GET | `/api/tree` | Directory tree |
| GET | `/api/search?q=&path=` | Search |
| GET | `/api/usage` | Usage |
| POST | `/api/recalc-usage` | Recalculate usage |
| GET | `/api/stats` | Combined stats |
| GET | `/api/duplicates` | Duplicate detection |
| POST | `/api/share` | Create share `{path,days,max,password}` |
| POST | `/api/upload-link-create` | Upload link `{path,days,max}` |
| POST | `/api/folder-pass` | Set/remove password `{path,password}` |
| POST | `/api/unlock` | Unlock `{path,password}` |
| GET | `/api/versions?path=` | Version history |
| POST | `/api/versions/restore` | Restore version `{path,ts}` |
| POST | `/api/tag` | Set tags `{path,tags:[{name,color}]}` |
| GET | `/api/tags[?filter=name]` | Tag list / filter |
| GET/POST | `/api/note` | File notes |
| GET/POST | `/api/recent` | Recent files |
| GET/POST | `/api/favs` `/api/fav` | Favorites |
| GET | `/api/trash` | Trash list |
| POST | `/api/restore?name=` | Restore |
| DELETE | `/api/purge?name=` | Permanent delete (ALL = empty) |
| POST | `/api/chunk-init` | Init chunked `{fileName,totalSize,hash,path}` |
| POST | `/api/chunk-upload/{id}/{idx}` | Upload chunk |
| POST | `/api/chunk-complete` | Complete assembly `{uploadId}` |
| GET/POST/DELETE | `/api/tokens` | Token management |
| GET | `/api/log` | Activity log |

Share access endpoints (no auth): `/s/<token>/`, `/s/<token>/data`, `/s/<token>/dl`, `/s/<token>/pv`.

### Full example: upload and share via curl

```bash
DOMAIN="https://cloud.bjhr.space"
TOKEN=$(curl -s -X POST $DOMAIN/api/login -F "password=mypass" | jq -r .token)
curl -X POST "$DOMAIN/api/upload?path=/&token=$TOKEN" -F "file=@report.pdf"
curl -s -X POST "$DOMAIN/api/share?token=$TOKEN" -H "Content-Type: application/json" \
  -d '{"path":"/report.pdf","days":7,"max":0,"password":""}' | jq -r .url
```

---

## 6. FAQ

### Deployment errors

**Error 1101 / Worker threw exception** — open Dashboard → Workers → Observability → Logs to see the exact exception. Common causes: wrong binding names (must be `DRIVE`/`STORE`/`DIR`), `DRIVE_PASSWORD` not set, R2/KV not bound.

**Stuck spinner / blank page after login** — press `F12` and check the console for red errors. Usually a CDN library failed to load, but the code guards against it so a full crash is unlikely.

**Upload returns 423 Locked** — the target folder has a password; unlock it first or upload to an unlocked folder.

### Storage & quota

**Is the free tier enough?** 10GB + 100k requests/day — plenty for everyday documents and photos.

**Usage looks wrong?** KV index and actual R2 objects can drift; click **↻** on the usage bar to recalculate.

**Does R2 really have no egress fee?** Yes — that's the core reason it's cheaper than S3. You only pay for storage and read/write operations.

### Feature issues

**Forgot the login password?** Change `DRIVE_PASSWORD` in the Dashboard and redeploy; old sessions become invalid.

**Forgot a folder password?** Go to KV → STORE → search `dirpass:` and delete the matching entry.

**Forgot the encryption password?** Unrecoverable — zero-knowledge by design.

**Share link won't open?** Check if it expired or hit the access limit (the count increments on page open, not just download).

**ZIP reports Empty folder?** The folder may contain only filtered files, or the KV index drifted — click ↻ to recalc first.

**Uploaded via WebDAV but not showing in the UI?** Refresh the page; it should appear immediately.

### Data & security

**How do I back up?** Download directly from the R2 console, mount via WebDAV and rsync, or batch-download via the API.

**Where is my data?** R2 region is chosen at bucket creation; storage stays fixed in the bucket's region.

**Can others see my files?** No — all operations require token auth, and encrypted files can't be decrypted even server-side.

### Development

**Multi-user support?** Currently single-password, shared space. Read-only tokens give "shared access" but no per-user isolation.

**Why AGPL?** If you fork and deploy it for others, you must open-source your changes. Pure self-hosting is unrestricted.

---

## 7. Development Guide

### Code structure

Single file `_workers.js` (~3,400 lines), organized in order:

```
├── Constants             SESSION_TTL / THUMB_PREFIX / VERSIONS_PREFIX
├── Helpers               json() html() randToken() normPath() sanitizeName() escHtml()
├── Durable Object        class DirStore — directory cache + atomic usage counter
├── Dir access layer      getDir/putDir/upsert/rename/find/destroy/getUsage/addUsage
│                         (DO-first, 3s timeout, falls back to KV)
├── Auth / Lock           checkAuth makeSession isPathLocked guard
├── API Handlers          handleLogin/List/Upload/Download/Delete/Rename/Move/Share/Zip...
├── Tag / Note / Log      tags, notes, activity log, tokens
├── Chunked Upload        handleChunkInit/Upload/Complete/Status
├── ZIP / Unzip           crc32 buildZip parseZip handleZip handleUnzip
├── WebDAV                handleWebDAV — PROPFIND/GET/PUT/DELETE/MKCOL
├── Frontend              function page(env) — returns the whole HTML template (inline CSS+JS)
└── Router                export default { fetch(), scheduled() }
```

### Key design patterns

**1. Three-layer storage abstraction** — directory reads/writes go through `getDir()`/`putDir()`, which try Durable Object first and fall back to KV on timeout or when unconfigured. DO is an optional acceleration layer.

**2. KV as a JSON database** — all metadata is stored as JSON in KV, with keys distinguished by prefix: `dir:` (directory index), `session:`, `share:`, `tags:`, `note:`, `dirpass:`, `meta:` (global metadata).

**3. Frontend is a template string** — `page(env)` returns a large backtick template containing full HTML+CSS+JS. **Note:** `${}` interpolation inside the template may only use server-side variables (e.g. `brand.title`), never client-side variables (e.g. `lang`), or a ReferenceError crashes the Worker. Client-side dynamic content must always update via `getElementById` inside `<script>`.

**4. Auth via URL token** — client JS can't set a server-readable HttpOnly cookie, so: server generates a token → returns JSON → client stores it in sessionStorage → every request carries `?token=` → server validates via `url.searchParams.get('token')`.

### How to add a feature (example: download counter)

```js
// 1. in backend handleDownload
const cnt = parseInt(await env.STORE.get('dlcount:' + path) || '0') + 1;
await env.STORE.put('dlcount:' + path, String(cnt));

// 2. add a query endpoint
async function handleDownloadCount(env, path) {
  return json({ count: parseInt(await env.STORE.get('dlcount:' + path) || '0') });
}

// 3. register in Router
if (p === '/api/dlcount') return handleDownloadCount(env, url.searchParams.get('path'));

// 4. call from frontend api('/api/dlcount?path='+...) and inject into DOM
```

### Local development

```bash
npx wrangler dev    # local simulated env, visit localhost:8787, hot reload
npx wrangler deploy # deploy after tests pass
```

### Code conventions

- Single-quote strings (JS), double-quote HTML attributes
- Frontend HTML uses string `+` concatenation, not template literals (avoids nested backticks)
- All user input must be escaped with `esc()`/`escHtml()` before being concatenated into innerHTML (prevents XSS)
- Path operations must run `normPath()` first (prevents `..` traversal)
- Filenames must pass `sanitizeName()` (filters illegal characters)
- When adding API endpoints, keep field names consistent on both ends

### Common pitfalls

| Pitfall | Explanation |
|---------|-------------|
| Interpolating client vars in the template | Crashes the Worker; only server-side variables allowed |
| Quotes in inline onclick | Wrapping attribute values in single quotes truncates inner JS single quotes; use addEventListener + event delegation |
| R2 list() result objects | They're R2ObjectSummary with no arrayBuffer(); to read content you must DRIVE.get(key) again |
| Large KV values | Single value capped at 25MB; oversized directory indexes must be sharded or moved to R2 |
| Blocking CDN scripts | Every `<script src>` must have defer, otherwise slow loading causes a white screen |
| Variable scope | When inserting code into an existing function, confirm the variable is in that function's scope |

### Contributing

PRs welcome! After forking and modifying, before submitting: follow the existing code style, test locally with `wrangler dev`, update the changelog, and open an Issue to discuss large changes first.

### Further reading

- [Cloudflare Workers docs](https://developers.cloudflare.com/workers/)
- [R2 docs](https://developers.cloudflare.com/r2/)
- [KV docs](https://developers.cloudflare.com/kv/)
- [Durable Objects docs](https://developers.cloudflare.com/durable-objects/)

---

## 8. Changelog

### v5.1 — 2026-09-11

**Added:** WebDAV protocol, multi-token management, music playlist, image slideshow + EXIF, video frame snapshots, online PDF preview, pre-upload image compression, upload dedup, batch rename UI, activity log panel, storage stats chart, tree drag-and-drop, PWA support.

**Optimized:** grouped toolbar layout, parallel ZIP reads, dedup switched to lightweight list comparison, removed dead code.

**Fixed:** ZIP download crash, delete-log variable error, uploadFiles bracket mismatch, compress button template interpolation, log month display bug.

### v5.0 — 2026-09-11

**Added:** full tag system UI, Markdown rendering, code syntax highlighting, paste upload, keyboard shortcuts, enhanced context menu, client-side AES-256-GCM encryption, file notes, duplicate detection UI.

**Fixed:** missing `fileInput` element.

### v4.4

**Fixed:** share link access count now covers page opens. **Optimized:** refined toolbar layout.

### Core baseline (earlier)

R2+KV+DO three-layer storage, file upload/download/preview/edit, version control, batch operations, search/favorites/recent/tree, usage stats, share links, upload links, folder locks, trash, ZIP packaging/extract, thumbnails, Apple-style UI, dark/light themes, bilingual, mobile-responsive, scheduled cleanup.

### Roadmap

- [ ] Multi-user spaces (isolated folders + quotas)
- [ ] File version diff comparison
- [ ] Global content search (file body)
- [ ] Mobile gesture controls
- [ ] Cross-directory batch ZIP download
- [ ] Trash file preview
- [ ] Custom share page styling
- [ ] More languages (Japanese / Korean)

---

<div align="center">

**Made with ☁️ by BlueDriftHK**

[GitHub](https://github.com/BlueDriftHK/CF-KVR2-NetworkCloud) · [X @BlueDriftHK](https://x.com/BlueDriftHK) · [Telegram @BlueDriftHK](https://t.me/BlueDriftHK)

AGPL-3.0 Licensed

</div>
