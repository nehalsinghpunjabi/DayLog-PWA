# DayLog 2.0

An iPhone-first Progressive Web App that recreates the original DayLog Android
app while adding cloud sync, multi-user accounts, infinite history, and global
full-text search. Built with vanilla HTML/CSS/JavaScript on a Supabase backend.

> A privacy-conscious daily log that works like a native iPhone app, with cloud sync when you need it and offline resilience when you do not.

[**Open the live demo**](https://day-log-pwa.vercel.app) · [Architecture](docs/ARCHITECTURE.md) · [Setup guide](docs/SETUP.md)

<p align="center">
  <img src="docs/images/sign-in.png" alt="DayLog's sign-in screen on an iPhone-sized display" width="300">
</p>

- **Frontend:** static HTML + CSS + ES-module JavaScript (no build step)
- **Backend:** Supabase — Auth, Postgres, Storage, Edge Functions
- **Source of truth:** Supabase. IndexedDB is a cache only.
- **Data flow:** every write goes App → Supabase → local cache.

---

## Features

| Area | What it does |
|---|---|
| **Auth** | Email/password via Supabase Auth. Apple & Google sign-in are pre-wired for later. |
| **Multi-user** | Complete data isolation enforced by Row Level Security on every table and storage object. |
| **Log** | Date, daily notes (required), future plans, photo attachments, meeting detection, business-card scan. |
| **History** | Chronological, **infinite** — no expiration, archive, or retention limits. Delete only on request. |
| **Global search** | Supabase Full Text Search + trigram partial matching. Case-insensitive, search-as-you-type, fast on large datasets. Indexes notes, plans, meetings, and OCR contact fields. |
| **My Card** | Front/back virtual business card with 3D flip, fullscreen viewer, pan, replace, delete. |
| **Photos** | Originals stay in Apple Photos; Supabase Storage holds an optional backup copy. DayLog is never the sole owner. |
| **Meetings** | Offline detection of explicit/relative dates, weekdays, and times → calendar events. |
| **Calendar** | Generates `.ics` files for Apple Calendar (replaces Android AlarmManager). |
| **Business cards** | Pluggable OCR (`OCRProvider`) → editable review → duplicate check → `.vcf` export for iOS Contacts. |
| **PWA** | Manifest, service worker, offline app shell, standalone mode, safe-area/notch support, light/dark themes, install prompt. |

---

## Project structure

```
DayLog-PWA/
├── index.html                 App shell + iOS/PWA metadata
├── styles.css                 iPhone-first design system (light/dark)
├── manifest.json              PWA manifest
├── service-worker.js          Offline app-shell + runtime caching
├── js/
│   ├── config.example.js      Config template (copy to config.js)
│   ├── supabase.js            Supabase client singleton
│   ├── auth.js                Auth flows (email now; Apple/Google ready)
│   ├── app.js                 UI controller (screens, events, render)
│   ├── meetings.js            Offline meeting detection
│   ├── exporters.js           .ics + .vcf builders
│   ├── api/
│   │   ├── cache.js           IndexedDB cache layer (cache only)
│   │   ├── db.js              Supabase data access (source of truth)
│   │   └── storage.js         Photo cache + backup upload
│   └── ocr/
│       ├── provider.js        OCRProvider abstraction (Tesseract / Edge)
│       └── parse-card.js      Card field extraction + duplicate check
├── icons/                     App icons (SVG + generated PNGs)
├── supabase/
│   ├── migrations/            0001 schema · 0002 RLS · 0003 search · 0004 storage
│   ├── functions/business-card-process/  OCR.Space + Groq (keys server-side only)
│   ├── schema.sql             Consolidated schema (psql \i)
│   ├── policies.sql           All RLS + storage policies (standalone)
│   └── config.toml            Supabase CLI config
├── docs/
│   ├── SETUP.md               Full Supabase + deployment setup
│   ├── ARCHITECTURE.md        Data model, flow, and design decisions
│   └── OCR.md                 Adding OCR providers
└── .github/workflows/deploy.yml   GitHub Pages deploy (injects config)
```

---

## Quick start

### 1. Create a Supabase project
At [supabase.com](https://supabase.com) create a project and note the
**Project URL** and **anon public key** (Settings → API).

### 2. Apply the database
In the Supabase **SQL Editor**, run the migration files in order:

```
supabase/migrations/0001_init_schema.sql
supabase/migrations/0002_rls_policies.sql
supabase/migrations/0003_search.sql
supabase/migrations/0004_storage.sql
```

or with the Supabase CLI:

```bash
supabase link --project-ref YOUR_REF
supabase db push
```

### 3. Configure the app

```bash
cp js/config.example.js js/config.js
```

Edit `js/config.js` and set `SUPABASE_URL` and `SUPABASE_ANON_KEY`.
`js/config.js` is git-ignored, so no keys are committed.

### 4. Run locally
A service worker needs an HTTP origin — do not open with `file://`.

```bash
python -m http.server 8080
```

Open `http://localhost:8080`.

### 5. Deploy
Deploy to **Vercel** (below) or GitHub Pages (included Actions workflow). See
[docs/SETUP.md](docs/SETUP.md) for the full walkthrough.

---

## Deploy to Vercel

DayLog is a static site with **no server-side rendering**. The browser reads its
config from `js/config.js`, which is git-ignored and generated at build time from
your Vercel environment variables — so no keys are ever committed.

1. **Import the repo** into Vercel (New Project → import your Git repository).
2. Leave the framework preset as **Other**. `vercel.json` already sets:
   - Build Command: `bash build.sh`
   - Output Directory: `.` (the repo root is served as static files)
3. **Add environment variables** (Settings → Environment Variables), for the
   Production (and Preview) environments:
   - `SUPABASE_URL` = your project URL
   - `SUPABASE_ANON_KEY` = your anon public key
4. **Deploy.** During the build, `build.sh` writes `js/config.js` from those
   variables; if either is missing the build fails with a clear message.

Environment variables alone are **sufficient** — you do not create `js/config.js`
by hand for Vercel. `build.sh` produces exactly:

```js
window.DAYLOG_CONFIG = {
  SUPABASE_URL: "…",
  SUPABASE_ANON_KEY: "…"
};
```

After deploying, add your Vercel URL to Supabase → Authentication → URL
Configuration (Site URL + Redirect URLs) so auth redirects work.

### Vercel CLI (optional)

```bash
npm i -g vercel
vercel env add SUPABASE_URL production
vercel env add SUPABASE_ANON_KEY production
vercel --prod
```

---

## Add to iPhone Home Screen

1. Host over HTTPS (GitHub Pages works).
2. Open the URL in **Safari** on iPhone.
3. **Share → Add to Home Screen → Add**.
4. Launch DayLog from the Home Screen for standalone mode.

Safari does not fire the Chromium `beforeinstallprompt` event; Add to Home
Screen is the expected iOS install path.

---

## Environment variables

| Variable | Where | Purpose |
|---|---|---|
| `SUPABASE_URL` | `js/config.js` locally · Vercel env var · GitHub Actions variable | Project URL |
| `SUPABASE_ANON_KEY` | `js/config.js` locally · Vercel env var · GitHub Actions variable | Public anon key (safe in the browser; RLS protects data) |

On Vercel, `build.sh` generates `js/config.js` from the env vars at build time.
Locally, copy `js/config.example.js` to `js/config.js` and edit it by hand.

The `service_role` key must **never** be placed in client config — it bypasses
RLS.

### Server-side secrets (Supabase only — never in the frontend)

Set on the Supabase project for business-card scanning:

| Secret | Required | Purpose |
|---|---|---|
| `OCR_SPACE_API_KEY` | for scanning | OCR.Space image OCR |
| `GROQ_API_KEY` | optional | Groq (groq.com) contact structuring (low-confidence cases) |
| `GROQ_MODEL` | optional | Override the Groq model (default `llama-3.3-70b-versatile`) |

```bash
supabase secrets set OCR_SPACE_API_KEY=... GROQ_API_KEY=...
# optional: pin a specific Groq model
supabase secrets set GROQ_MODEL=llama-3.3-70b-versatile
supabase functions deploy business-card-process
```

These live only in Supabase secrets and are used inside the
`business-card-process` Edge Function. The browser never sees them — it calls the
function, which calls OCR.Space and Groq (groq.com) on the server.

---

## Security model

- Every table has RLS restricting rows to `user_id = auth.uid()`.
- Storage objects are namespaced by user id; policies block cross-user access.
- The `global_search` RPC runs as invoker, so search respects RLS.
- No secrets are committed; the anon key is a public client credential by design.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for details.
