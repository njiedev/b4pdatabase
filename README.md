# B4P Medical Supplies Database

Inventory management app for tracking donated medical supplies at Blueprints for Pangaea, replacing spreadsheets with a searchable database covering expiration dates, warehouse locations, and donation status.

**Live:** https://b4pdatabase.vercel.app

## Overview

Operators can search, filter, edit, archive, and mark medical supplies as donated, with fields for lot numbers, expiration dates, pallet locations, packaging hierarchy (units → unit boxes → cardboard boxes → pallets), per-unit cost, weight, dimensions, and supplier links. Admins manage user access from `/admin`.

### Features

- **Inventory CRUD:** Add, edit, archive, and mark items as donated with typed forms (`react-hook-form` + Zod).
- **Lifecycle views:** Separate tabs for active, archived, and donated items, filtered server-side.
- **Expiration tracking:** Flags expired items and filters by expired / not expired / all.
- **Search and filtering:** Free-text search and supply-type filters.
- **Auth and roles:** Supabase Auth (email/password) with Row-Level Security (RLS) policies in Postgres and an admin console for user management.
- **UI:** Built with shadcn/ui, Radix primitives, Tailwind CSS, Sonner toasts, and light/dark mode.

## Tech stack

- **Frontend:** React 18, Vite 6, TypeScript (strict), Tailwind CSS v4, shadcn/ui + Radix UI, React Router v7, react-hook-form + Zod, Sonner
- **Backend:** Supabase (PostgreSQL, Auth, Row-Level Security)
- **Hosting:** Vercel

## Project layout

```text
src/
├── pages/              # Route views (Auth, MedicalSupplies, AdminUsers, 404)
├── components/
│   ├── layout/         # App shell, navigation, theme toggle
│   ├── ui/             # shadcn/ui components
│   └── login-form.tsx
├── context/
│   └── SessionContext.tsx   # Single auth subscription shared across the app
├── router/
│   ├── index.tsx              # Route definitions
│   └── AuthProtectedRoute.tsx # Redirects unauthenticated users to login
├── supabase/index.ts   # Typed Supabase client
├── hooks/              # Theme and viewport hooks
├── lib/                # Utility helpers and formatters
├── config.ts           # Validates required env vars on startup
└── Providers.tsx       # Top-level providers (theme, session, toaster)
```

Authorization is enforced by Supabase RLS policies on the database; `AuthProtectedRoute` only handles client-side redirects. `config.ts` validates the Supabase env vars at module load so missing configuration fails immediately on boot.

## Local setup

Requires Node.js 18+ and a [Supabase](https://supabase.com) project.

```bash
git clone https://github.com/njiedev/b4pdatabase.git
cd b4pdatabase
npm install
```

Create a `.env` file in the project root (both variables are required):

```env
VITE_SUPABASE_URL=https://<your-project>.supabase.co
VITE_SUPABASE_ANON_KEY=<your-anon-key>
```

### Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start Vite dev server |
| `npm run build` | Run `tsc` and build production bundle |
| `npm run preview` | Serve production build locally |
| `npm run lint` | Run ESLint |

### Supabase schema

Expects a `medical_supplies` table and a `profiles` table (storing admin role flags). Configure RLS policies to restrict reads and writes to authenticated users, with admin-only access on `profiles` for user management. See `src/pages/MedicalSuppliesPage.tsx` for the column schema.

## Deployment

Deployed on Vercel (`vercel.json` handles SPA fallback routing on refresh). Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in Vercel project settings.

## Planned work

- [ ] Image uploads per SKU (Supabase Storage)
- [ ] Excel / CSV import and export
- [ ] Custom domain
- [ ] Barcode scanning for pallet check-in
- [ ] Invite-only registration

See `to do.md` for the working list.

## License

MIT. See [LICENSE.MD](./LICENSE.MD).
