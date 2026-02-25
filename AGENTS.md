# AGENTS.md

## Cursor Cloud specific instructions

### Overview

DataDungeon CRM is a React + TypeScript + Vite single-page application for real estate contact/deal management. It uses shadcn/ui components, Tailwind CSS, and Supabase as a cloud backend. Most pages currently use **mock/hardcoded data**; Supabase integration is minimal (only Google Calendar widget on the dashboard).

### Running the app

- **Dev server:** `npm run dev` — starts Vite on `http://localhost:8080`
- **Build:** `npm run build`
- **Lint:** `npm run lint` (ESLint; pre-existing warnings/errors exist in the codebase)

### Environment variables

A `.env` file is required in the project root. See `.env.example` for the template. Key vars:

| Variable | Used by |
|---|---|
| `VITE_SUPABASE_URL` | Supabase client (`src/integrations/supabase/client.ts`) |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Supabase client (note: `.env.example` calls this `VITE_SUPABASE_ANON_KEY` — both should be set) |

### Gotchas

- The Supabase client in `src/integrations/supabase/client.ts` reads `VITE_SUPABASE_PUBLISHABLE_KEY`, but `.env.example` documents `VITE_SUPABASE_ANON_KEY`. Set **both** in `.env` to avoid confusion.
- The app has **no automated test suite** — there are no test scripts in `package.json`. Validation is done via lint, build, and manual testing.
- Both `package-lock.json` (npm) and `bun.lockb` (Bun) lockfiles exist. Use **npm** as the primary package manager (matches README instructions).
- No authentication is implemented. All routes are publicly accessible.
- The Supabase types file (`src/integrations/supabase/types.ts`) has empty table definitions and has not been regenerated from the actual schema.
