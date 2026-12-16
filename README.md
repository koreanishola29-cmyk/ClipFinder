# ClipFinder Website

ClipFinder is a standard responsive website, not an installable mobile app.

## Current features
- Upload a video file from your device.
- Choose a start and end time (up to 2 minutes).
- Preview and export the selected segment as WebM in supported browsers.

## Current limitations
- Automatic AI highlight detection is not connected.
- TikTok/YouTube page-link importing is not implemented.
- MP4 server rendering, accounts, and direct social publishing are not implemented.
- Use only videos you own or have permission to edit.

## Hosting
The site is published as a static website using GitHub Pages. The Pages workflow deploys the repository root when changes are pushed to `main`. A separate backend is needed for AI processing and server-side video conversion.
