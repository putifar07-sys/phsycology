# Sahil Adeem Mastery Roadmap

A complete intellectual curriculum website — 9 pillars, 1 hour a day — deployable to Vercel and installable as an app on your phone.

## Deploy to Vercel (5 minutes)

### Option A — GitHub + Vercel (recommended)
1. Create a free account at [github.com](https://github.com) if you don't have one
2. Create a new repository called `mastery-roadmap`
3. Upload all files from this folder to that repo
4. Go to [vercel.com](https://vercel.com) and sign in with GitHub
5. Click **"Add New Project"** → import your repo
6. Click **Deploy** — done. You'll get a URL like `mastery-roadmap.vercel.app`

### Option B — Vercel CLI
```bash
npm i -g vercel
cd sahil-adeem-roadmap
vercel
```
Follow the prompts. Your site will be live in under a minute.

## Install as an App on Your Phone

### Android (Chrome)
1. Open your Vercel URL in Chrome
2. Tap the three-dot menu (⋮) → **"Add to Home screen"**
3. Tap **Add** — the app icon appears on your home screen
4. Open it — it runs like a native app, full screen, works offline

### iPhone (Safari)
1. Open your Vercel URL in Safari (must be Safari, not Chrome)
2. Tap the Share button (box with arrow pointing up)
3. Scroll down → tap **"Add to Home Screen"**
4. Tap **Add** — the icon appears on your home screen

## Files
- `index.html` — the entire app (self-contained, no build step needed)
- `manifest.json` — PWA configuration for phone installation
- `sw.js` — service worker for offline use
- `vercel.json` — Vercel deployment configuration

## No build step required
This is a pure HTML/CSS/JS app. No npm install, no webpack, no React build. Just upload and deploy.
