# EventSparks

Africa's blockchain & tech events hub — a React + Vite + shadcn/ui frontend backed by Supabase (Postgres, Auth, Storage, Edge Functions).

## Getting started

```bash
npm install
cp .env.example .env   # fill in VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY
npm run dev
```

Database setup: run `supabase/supabase.sql` in the Supabase SQL editor (fresh project), or apply `supabase/migrations/` (existing project).

## Security model

- **The frontend only ever holds the public anon key** (`VITE_SUPABASE_ANON_KEY`). It is safe to ship to browsers because all data access is governed by Postgres Row Level Security.
- **There is no admin password in env vars and no privileged API key in the browser.** Admin access means a Supabase Auth session whose user has a row in `public.user_roles` with `role = 'admin'`.
- **RLS is the enforcement point.** Everyone can read `events` and subscribe to the newsletter; only admins (via the `has_role(auth.uid(), 'admin')` check) can create/update/delete events, write to the `event-images` storage bucket, or read the subscriber list.
- **There is no privileged admin-events edge function.** The old function (unauthenticated, service-role CRUD) has been retired — admins write directly through PostgREST and RLS authorizes the request.

### Making someone an admin

1. Create the user in Supabase Auth (Dashboard → Authentication → Users → Add user, or let them sign in once via the app).
2. Promote them in the SQL editor:

   ```sql
   INSERT INTO public.user_roles (user_id, role)
   VALUES ('<user-uuid>', 'admin');
   ```

3. They sign in at `/admin` with their Supabase credentials. Non-admin accounts are rejected at login.

### Required after applying the security fixes to an existing project

1. Apply `supabase/migrations/20261128000000_harden_rls_admin_only_writes.sql`.
2. Delete the retired edge function from the deployed project:
   `supabase functions delete admin-events`
3. **Rotate the service-role key** (Dashboard → Settings → API → Reset) — it was previously bundled into the frontend, so it must be considered compromised.
4. Remove `VITE_SUPABASE_SERVICE_ROLE_KEY` and `VITE_ADMIN_*` from any hosting provider's env settings (Vercel etc.).

## Environment variables

See `.env.example`. Public (`VITE_`) vars ship to the browser and must never be privileged. Server-only vars (`AI_GATEWAY_API_KEY`, `SITE_URL`) are for edge functions / Vercel functions.

## Chatbot

`src/components/AiChat.tsx` talks to the `chat` Supabase edge function, which streams answers from Google Gemini via its free OpenAI-compatible endpoint (set `AI_GATEWAY_API_KEY` in the edge-function secrets — get a key at https://aistudio.google.com/apikey). To answer questions about *real* events, the function fetches upcoming listings from the `events` table (public read via the anon key, cached for 2 minutes) and injects them into the system prompt. Swap providers by setting `AI_GATEWAY_URL` / `AI_CHAT_MODEL` (and a matching API key) instead of editing code — e.g. Groq, Mistral, or any OpenAI-compatible endpoint. Set `AI_CHAT_MODEL_FALLBACKS` to a comma-separated list of models to automatically retry on 404/429/503 (useful when Google's free tier is briefly overloaded). Client-supplied `system` messages are dropped, history is capped, and `verify_jwt = true` in `config.toml` still requires a valid anon key.

## Scripts

- `npm run dev` — start the dev server
- `npm run build` — production build
- `npm run test` — run vitest
- `npm run lint` — run eslint

## Deploy to cPanel (static hosting)

1. Build locally: `npm run build` (env vars: `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` for `ipyhcnyxqxzqrbmybczz`).
2. Upload the **contents** of `dist/` to `public_html/` (File Manager or FTP). `public/.htaccess` ships automatically and handles both SPA routing and social-crawler OG previews (crawlers are redirected to the Supabase `og-meta` edge function).
3. Supabase Dashboard → Authentication → URL Configuration: Site URL `https://www.eventsparks.xyz`, Redirect URLs `https://www.eventsparks.xyz/**`.
4. To power per-event link previews: deploy the `og-meta` edge function (`supabase functions deploy og-meta`) and set its `SITE_URL` secret to `https://www.eventsparks.xyz`.
