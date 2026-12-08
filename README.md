# Inkwell — private notes (Capstone: authenticated app)

A full-stack app where users sign up / sign in with email + password and only ever see their own notes.

## Requirements met
- **Hashed passwords** — accounts are handled by Supabase Auth (Lovable Cloud), which stores passwords as bcrypt hashes. The app never sees or stores plain passwords.
- **Data scoped to the signed-in user** — the `notes` table has Row Level Security: every select/insert/update/delete policy requires `auth.uid() = user_id` (see `drizzle/migrations/0000_create_notes.sql`). Protected pages live under `src/routes/_authenticated/`.
- **Deployed on a free tier** — published on Lovable's free hosting with a public URL.

## Stack
TanStack Start (React 19, Vite), Tailwind CSS v4, Supabase (Postgres + Auth).

## Run locally
1. Install [Bun](https://bun.sh), then `bun install`.
2. Create a Supabase project (free tier). Run the SQL in `drizzle/migrations/0000_create_notes.sql` in its SQL editor, and enable Email sign-in.
3. Put your values in `.env`:
   ```
   VITE_SUPABASE_URL=https://YOUR-PROJECT.supabase.co
   VITE_SUPABASE_PUBLISHABLE_KEY=your-anon-key
   VITE_SUPABASE_PROJECT_ID=YOUR-PROJECT
   SUPABASE_URL=https://YOUR-PROJECT.supabase.co
   SUPABASE_PUBLISHABLE_KEY=your-anon-key
   ```
4. `bun run dev` and open http://localhost:8080.

## Try it
Create an account, confirm your email, add notes. Sign in as a second user in a private window — you won't see the first user's notes.
