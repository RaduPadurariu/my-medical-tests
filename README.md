# Medical Tests

A full-stack web app built with **Next.js** — browse a catalog of lab tests, build a personal checklist, sync it to the cloud when signed in, and print a clean PDF to take to the laboratory. Available in **English** and **Romanian**.

**Live app:** [medical-tests.vercel.app](https://medical-tests.vercel.app)

---

## What you can do

- **Browse lab tests** — 27 tests with descriptions, filters (sample type, clinical area), search, and pagination
- **Test details** — per-test pages with what it measures, why it matters, reference ranges, and collection notes
- **My List** — add tests from the catalog or custom names; edit, remove, or clear the whole list (requires sign-in)
- **Print header** — set name, age, sex, and city for a printable checklist
- **Print preview** — browser print / save as PDF, with print-friendly layout
- **Auth** — Google sign-in via NextAuth; account deletion
- **i18n** — `/en` and `/ro` routes with a language switcher
- **Contact** — contact form page
- **Legal** — privacy policy and terms of service

---

## Tech stack

| Layer     | Tools                                                |
| --------- | ---------------------------------------------------- |
| Framework | Next.js 16 (App Router), React 19, TypeScript        |
| Styling   | Tailwind CSS 4, Font Awesome                         |
| Database  | MongoDB, Mongoose                                    |
| Auth      | NextAuth.js (Google OAuth)                           |
| Data      | Static lab catalog in TypeScript (`labTestsList.ts`) |
| Deploy    | Vercel                                               |

---

## How the app is organized (simple overview)

Everything lives in a single **Next.js** app under `src/`. Server Components load user data from MongoDB; client components handle forms, toasts, and print actions.

### Routes (`src/app/[lang]/`)

Locale-first URLs (`/en`, `/ro`):

- `/` — home (hero, how it works, CTA)
- `/lab-tests` — catalog with query filters (`category`, `subcategory`, `q`, `page`)
- `/lab-tests/[id]` — single test detail
- `/signin` — Google sign-in
- `/account` — profile and delete account
- `/account/my-list` — saved tests, edit header, print preview
- `/contact` — contact page
- `/privacy-policy`, `/terms-of-service` — legal pages

The root `/` redirects to `/en`.

### API (`src/app/api/`)

- `GET/POST /api/auth/[...nextauth]` — NextAuth session (Google)
- `PATCH/DELETE /api/account` — update print header data, delete account
- `POST/DELETE /api/account/saved-analyses` — add test to list, clear all
- `PATCH/DELETE /api/account/saved-analyses/[id]` — rename or remove one test
- `GET /api/health/db` — MongoDB connection check

Protected routes use `getServerSession(authOptions)`. On first Google sign-in, the user is upserted in MongoDB.

### Data & UI

- **`src/data/labTestsList.ts`** — catalog, categories, and bilingual test copy
- **`src/data/translations.ts`** — UI strings for EN / RO
- **`src/components/`** — layout, home sections, lab tests UI, auth/account, contact, legal
- **`ToastContextProvider`** — global success/error toasts after API actions

---

## Project structure

```
medical-tests/
├── public/
│   └── images/              # flags, lab test thumbnails, OG image
├── src/
│   ├── app/
│   │   ├── [lang]/          # localized pages
│   │   └── api/             # Route Handlers (auth, account, health)
│   ├── components/          # UI (layout, medicalTests, auth, home…)
│   ├── context/             # toast context
│   ├── data/                # lab catalog, translations, nav links
│   ├── hooks/               # breadcrumbs, contact, print header…
│   ├── lib/                 # auth, MongoDB, current user helpers
│   ├── models/              # Mongoose User schema
│   └── types/               # shared TypeScript types
├── next.config.ts
└── package.json
```

---

## Run locally

### Prerequisites

- Node.js 18+
- MongoDB ([MongoDB Atlas](https://www.mongodb.com/cloud/atlas) free tier works)
- [Google OAuth credentials](https://console.cloud.google.com/) (Web application)

### 1. Install & env

```bash
npm install
```

Create `.env.local` in the project root:

```env
MONGO_URI=your_mongodb_connection_string
AUTH_SECRET=your_long_random_secret
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
```

For Google OAuth, add authorized redirect URI:

`http://localhost:3000/api/auth/callback/google`

### 2. Start dev server

```bash
npm run dev
```

App runs at [http://localhost:3000](http://localhost:3000) (defaults to `/en`).

Optional: `npm run dev:turbo` uses Turbopack instead of Webpack.

---

## Useful commands

| Command             | What it does                      |
| ------------------- | --------------------------------- |
| `npm run dev`       | Start dev server (Webpack)        |
| `npm run dev:turbo` | Start dev server (Turbopack)      |
| `npm run build`     | Production build                  |
| `npm run start`     | Run production server after build |
| `npm run lint`      | Run ESLint                        |

---

## What this project demonstrates

- Full-stack Next.js App Router: Server Components, Route Handlers, and client interactivity in one repo
- OAuth with NextAuth and persisted user data in MongoDB
- Bilingual routing and content without a separate i18n library
- CRUD for a nested subdocument (`savedAnalyses`) with duplicate checks and auth guards
- Catalog UX: filtering, search, pagination, and rich static detail pages
- Print-ready UI (`print:` styles) for real-world lab visit workflows

---

## Author

**Radu Padurariu** — 2026

All rights reserved.
