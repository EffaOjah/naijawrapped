# Naija Wrapped 2026 — Frontend

Static frontend for **Naija Wrapped 2026** (Spotify Wrapped-style story deck, 6-theme Share Card Studio, 2027 Political Mood, local Afro/Amapiano audio tracks). Designed to deploy on **Vercel** via `vercel.json`.

## Configure Backend URL

Before deploying to Vercel, edit `public/env.js` and set your Render backend URL (no trailing slash):

```js
window.NW_API_BASE = "https://naija-wrapped-api.onrender.com";
```

*(Optional for WhatsApp/X link previews)*: Update `content="/og-image.png"` in `public/index.html` to `content="https://your-app.vercel.app/og-image.png"`.

## Deploy on Vercel

1. Push this repository to GitHub.
2. Import the repository in **Vercel** — `vercel.json` automatically deploys `public/` with security headers and caching.
3. Make sure your Render backend has `FRONTEND_URL` set to your `https://your-app.vercel.app` URL.

## Site stats page

The private dashboard is available at /stats.html. It reads ADMIN_STATS_TOKEN protected analytics from the backend; set that environment variable on the backend service and enter its value on the dashboard.

