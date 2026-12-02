# StudyHub

StudyHub is a responsive Microbiology study space for the Department of Biological Sciences CCMAS curriculum. It organises the 100–400 Level course catalogue alongside students’ private course resources. The web app is built with Next.js and is intended for deployment on Vercel; Supabase provides authentication and the PostgreSQL database.

## Phase 1

- Supabase Auth account creation, sign-in, email confirmation, password reset, and sign-out
- Private, owner-scoped course folders and resource records protected by row-level security
- Read-only Department of Biological Sciences CCMAS Microbiology curriculum catalog, including compulsory, required and elective course statuses, prerequisites, L-T-P values and credit units
- SIWES eligibility guidance and minimum graduation credit-unit requirements
- Personal course copies and custom courses
- External-link resource creation, editing API, tags, saved state, and basic search
- Responsive dashboard

Private file upload and downloads are integrated into the dashboard through the Phase 2 storage backend. Richer search and filtering remain planned.

## Phase 2 upload backend

The upload API uses a private Supabase Storage bucket and signed upload URLs, so file bytes go directly to storage rather than through the application server. The backend accepts PDF, DOCX, PPTX, and TXT files up to 25 MB.

1. Apply `supabase/migrations/20261202090000_allow_required_curriculum_status.sql` after the Phase 1 migration to support the CCMAS Required (R) course status.
2. For private file uploads, apply `supabase/migrations/20261130101500_phase2_private_storage.sql` after the Phase 1 migration.
3. To start an upload, send an authenticated `POST /api/v1/resources/upload` request with `courseId`, `title`, `fileName`, `contentType`, and `fileSize` (bytes). The response contains the private bucket name, storage path, signed URL, and upload token.
4. Upload the file directly to Supabase Storage using the signed URL/token. After the upload succeeds, call `POST /api/v1/resources/upload/complete` with `storagePath`, `title`, `fileName`, and optional `tags` to persist its resource record.
5. Retrieve a short-lived private download URL with `GET /api/v1/resources/:id/download`. Deleting a file resource removes its stored object as well.

In the dashboard, choose **Add resource**, select **Upload a file**, then pick a course and a PDF, DOCX, PPTX, or TXT file up to 25 MB. The dashboard requests a signed upload URL, sends the file directly to private Supabase Storage, and saves the resource metadata when the upload succeeds.

## Run locally

```sh
npm install
npm run dev
```

Open `http://localhost:3000`.

## Configure Supabase

1. Create a Supabase project.
2. In the Supabase SQL Editor, run `supabase/migrations/20261123155000_phase1_schema.sql`.
3. Run `supabase/migrations/20261202090000_allow_required_curriculum_status.sql` after the Phase 1 migration.
4. For private file uploads, also run `supabase/migrations/20261130101500_phase2_private_storage.sql`.
5. Copy the project URL and publishable key from the Supabase project API settings.
6. Add these values to `.env.local` for local development and to the Vercel project environment for deployment:

   ```env
   NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
   NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your-publishable-key
   ```

These are public client configuration values; never expose or commit a Supabase service-role key. The app uses Supabase's authenticated API and row-level security rather than a privileged database connection.

In Supabase Auth settings, configure the site URL and allowed redirect URLs for both the local development origin and the deployed Vercel domain. Email confirmation and password reset emails return through `/auth/callback`.

When Supabase is not configured, the public curriculum remains viewable, but authentication and private data features are unavailable. Existing SQLite/Turso data is not automatically migrated.
