# ClipFinder Website

ClipFinder is a standard responsive website, not an installable mobile app.

## Current features
- Upload a video file from your device.
- Load a direct MP4/WebM video URL when the host permits browser playback.
- Choose a start and end time (up to 2 minutes).
- Preview and export the selected segment as WebM in supported browsers.
- Submit a TikTok, YouTube, Instagram or Facebook video link to the ClipFinder request API.

## Backend
- Supabase project: ClipFinder (separate from other projects).
- `clip_requests` stores incoming link requests and their status.
- `clip_outputs` stores metadata for clips created by a future processing worker.
- Edge Function `clip-request` validates HTTPS links and stores requests. It applies a limit of five submissions per IP-derived daily identifier.
- Database tables have Row Level Security enabled and direct public table access revoked.

## Important limitations
- A submitted link is saved with status `awaiting_processor`.
- Automatic AI highlight detection, authorised source retrieval, video rendering, clip downloads, user accounts and direct social publishing are **not yet implemented**.
- A separate video-processing worker and platform-authorised access are required. Social platform page links cannot simply be downloaded by the static website.
- Use only videos you own or have permission to edit.

## Hosting
The site is published as a static website using GitHub Pages. The Pages workflow deploys the repository root when changes are pushed to `main`. Heavy video processing must run on a separate worker; Supabase Edge Functions are used here only for short request orchestration.
