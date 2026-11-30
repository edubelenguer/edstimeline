# The Shared Story — Next.js + Supabase

A Next.js App Router implementation with:
- access-code login backed by hashed codes in Supabase
- a post-login overview page
- a horizontal, scrollable approved-experience timeline
- a dedicated contribution form
- multi-file uploads to a private Supabase Storage bucket
- pending/approved/rejected moderation status in the database

## Setup
1. Run `supabase/schema.sql` in the Supabase SQL Editor.
2. In Supabase Storage, create a **private** bucket named `story-attachments` (or change `SUPABASE_UPLOAD_BUCKET`). Add the MIME types and file-size limit you already decided on.
3. Copy `.env.example` to `.env.local` and add your project values. Never expose `SUPABASE_SERVICE_ROLE_KEY` with a `NEXT_PUBLIC_` prefix.
4. Run `npm install`, then `npm run dev`.
5. For Vercel, add the same environment variables under Project Settings → Environment Variables and deploy.

## Moderation
Set `contributions.status` to `approved` in Supabase Table Editor to publish an item. The overview only displays approved rows. Your existing admin workflow can later update the same field.

## File types
`NEXT_PUBLIC_ALLOWED_FILE_TYPES` improves the browser picker. The authoritative validation is your Supabase bucket configuration. Keep both aligned. The API additionally enforces `NEXT_PUBLIC_MAX_UPLOAD_MB` per file.

## Existing data
If your current table or bucket names differ, update `app/api/contributions/route.ts`, `app/api/login/route.ts`, and `app/overview/page.tsx`.
