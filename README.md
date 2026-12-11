# Maison Scholar — Premium Study & Programming Platform

A Next.js App Router starter with the black / champagne / burgundy brand palette and the supplied visual assets.

## Included in this starter

- Responsive luxury-style homepage and navigation.
- About, Study Library, Courses, Programming, PDF Notes redirect, Previous Papers, Books and Contact pages.
- Supabase email/password sign-in and registration.
- Student dashboard with favorite/download counts.
- Admin-only dashboard guard and PDF upload endpoint.
- Private Supabase Storage bucket setup and starter RLS policies.
- Supplied generated visual assets copied into `public/images/maison-scholar/`.
- SEO metadata and responsive CSS.

## Important scope note

This is a working project foundation, not a claim that every feature in the long brief is complete. Before public production use, finish and test:
- Favorite add/remove and download history event actions.
- Admin CRUD screens for categories, courses, subjects, users and content.
- Favorite add/remove and download history event actions.
- Full-text global search and advanced filters.
- Course/lesson authoring UI and code syntax highlighting.
- Password reset, profile editing, rate limiting/CAPTCHA, malware scanning and audit logging.
- Production security review of RLS/storage policies.

The admin upload route validates extension, MIME type and a 25 MB size limit. MIME checks alone are not malware scanning or file-signature verification.

## Requirements

- Node.js 20.9 or newer
- npm
- A Supabase project

## Local setup

1. Extract this ZIP.
2. Open the extracted `maison-scholar-premium` folder in VS Code.
3. Open a terminal in that folder and run:

   ```bash
   npm install
   ```

4. Copy `.env.example` to `.env.local`.
5. Add your Supabase Project URL and anon/publishable key to `.env.local`.
6. Add the service-role key only to `.env.local` on the server. Never commit it or prefix it with `NEXT_PUBLIC_`.
7. In Supabase SQL Editor, run `supabase/schema.sql`, then `supabase/storage.sql`.
8. Run:

   ```bash
   npm run dev
   ```

9. Open http://localhost:3000.

## Create the first admin

1. Register an account at `/login`.
2. In Supabase Dashboard → Authentication → Users, copy your user UUID.
3. In SQL Editor run:

   ```sql
   update public.profiles
   set role = 'admin'
   where id = 'YOUR_AUTH_USER_UUID';
   ```

4. Sign out and sign in again, then open `/admin`.

Never let public registration choose an admin role.

## Deployment

Deploy to Vercel and configure the same environment variables in Project Settings → Environment Variables. Run both SQL files in the production Supabase project before enabling PDF uploads.

## Supplied images

All assets are in `public/images/maison-scholar/`. The website uses the student hero, burgundy/gold wave, library interior, graduation books, digital learning, book thumbnails, hexagon and fabric textures. The PNG crops and user-provided WEBP files are included.

## Security

- Keep `SUPABASE_SERVICE_ROLE_KEY` server-only.
- Keep Storage private.
- Review every RLS and Storage policy against the actual access model.
- Add rate limiting/CAPTCHA to auth and contact routes.
- Add PDF signature inspection and malware scanning before public uploads.
- Back up your Supabase database and storage.
