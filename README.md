# Video Editor Portfolio — GitHub Pages (Free Hosting)

## What is inside
- `index.html` — the full website (3D background, gallery, filters, player, WhatsApp/Call/Instagram CTA)
- `videos/` — 15 compressed MP4 films (video-01.mp4 … video-15.mp4)
- `thumbs/` — matching poster thumbnails
- `videos.json` — video list data

Total size: about 55 MB. Every video is under 10 MB, so GitHub accepts all files.

## Customize (2 minutes)
Open `index.html`, find `const CONFIG` near the bottom, and change:
- `name` — your name
- `whatsapp` — country code + number, digits only (example: 919876543210)
- `instagram` — your handle without @
- `call` — your phone number

To add a video later: put the MP4 in `videos/`, a JPG in `thumbs/`, and add one line to the `VIDEOS` list in `index.html`.

## Host free on GitHub Pages
1. Go to github.com → New repository → name it `portfolio` → Public → Create.
2. Upload ALL files from this folder (index.html, videos, thumbs, videos.json) into the repo.
   - Tip: GitHub web upload allows 25 MB per file — every file here is below that.
   - If uploading the folders is slow, use GitHub Desktop (free) and drag the folder in.
3. In the repo: Settings → Pages → Source: Deploy from a branch → Branch: `main`, folder `/ (root)` → Save.
4. Wait 1–2 minutes. Your site is live at:
   `https://YOUR-GITHUB-USERNAME.github.io/portfolio/`
5. Put that link in your Instagram bio.

## Compression recipe for new videos
- Reels 9:16 → 720×1280, H.264, CRF 26–28, AAC 96 kbps, faststart on
- Target 3–8 MB per 30-second Reel so the page stays fast
