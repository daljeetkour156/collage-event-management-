# CampusPulse — College Event Management

A full-stack college event management portal built with **Next.js (App Router)**, **React**, **TypeScript**, **Tailwind CSS**, **Lucide React**, and **Supabase** (Auth, Postgres with RLS & RPC, and Storage) — matching the architecture and stack of `campus-lost-and-found`.

## Required Environment Variables

Create a `.env.local` file in the project root (copy `.env.example`):

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
```

> If `.env.local` is not configured, the app runs in **Demo Mode** with sample campus events, venues, announcements, and Student / Organizer / Admin preview sessions.

## Supabase Setup

1. Open your Supabase project's **SQL Editor**.
2. Execute [`supabase/schema.sql`](./supabase/schema.sql) to create all tables (`users`, `venues`, `events`, `registrations`, `announcements`), the `public_events` view, triggers, atomic `register_for_event` / `cancel_event_registration` RPC functions, RLS policies, and the `event-banners` storage bucket.
3. Execute [`supabase/seed.sql`](./supabase/seed.sql) to populate sample campus venues, events, and announcements.
4. Register an account via `/register` (selecting Student or Club Organizer), or promote an admin in the SQL Editor:
   ```sql
   UPDATE public.users SET role = 'admin' WHERE email = 'admin@campus.edu';
   ```

## Local Development

```bash
npm install
npm run dev
```

Build & lint checks:

```bash
npm run lint
npm run build
```
# collage-event-management-
