# ClipFinder

ClipFinder is a browser-based video clipping prototype.

## Current status
- Static website shell and installable PWA metadata.
- The current prototype works with local video files and compatible direct video-file URLs.
- Highlight suggestions are heuristic, not semantic AI.
- Export is browser WebM, not server-rendered MP4.
- TikTok/YouTube page-link importing and direct social publishing are not implemented.

## Deploy
This repository is intended for static hosting. Set the site root to `/` and publish from the `main` branch. A separate backend is required for server-side video processing, AI scene analysis, accounts, and official platform integrations.

Only upload or process videos you own or have permission to edit.