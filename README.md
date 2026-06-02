# CalTrack PWA – Setup Guide

## Files in this folder
```
caltrack-pwa/
├── index.html      ← Main app
├── manifest.json   ← PWA metadata (name, icons, colors)
├── sw.js           ← Service worker (offline caching)
├── icon-192.png    ← App icon (Android / Chrome)
├── icon-512.png    ← App icon (large)
└── README.md       ← This file
```

## How to install on your phone or PC

A PWA must be served over **HTTPS** (or localhost) to be installable.
Here are the easiest free options:

---

### Option 1 – GitHub Pages (free, permanent URL)
1. Create a free account at https://github.com
2. Create a new **public** repository, e.g. `caltrack`
3. Upload all files in this folder to the repo
4. Go to **Settings → Pages → Source → main branch / root**
5. Your app will be live at `https://yourusername.github.io/caltrack/`
6. Open that URL on your phone → browser will offer **"Add to Home Screen"**

---

### Option 2 – Netlify Drop (fastest, no account needed)
1. Go to https://app.netlify.com/drop
2. Drag and drop the entire `caltrack-pwa` folder onto the page
3. You get an instant HTTPS URL like `https://amazing-name-123.netlify.app`
4. Open on phone → install from browser menu

---

### Option 3 – Local network (test on phone from your PC)
1. Install Node.js from https://nodejs.org
2. Open terminal in this folder and run:
   ```
   npx serve .
   ```
3. It shows a local URL like `http://192.168.1.x:3000`
4. Open that URL on your phone (same Wi-Fi) → install from browser

---

## How to install from the browser

### Android (Chrome)
- Open the URL → tap the **⋮ menu** → "Add to Home Screen" or "Install App"
- Or wait for the automatic install banner

### iPhone (Safari)
- Open the URL in Safari → tap the **Share button (□↑)** → "Add to Home Screen"
- Note: iOS requires Safari specifically for PWA install

### Desktop (Chrome / Edge)
- Open the URL → look for the **install icon (⊕)** in the address bar → click it

---

## Features
- 📸 AI Meal Scanner (takes photo → estimates calories with Claude AI)
- 🔢 TDEE Calculator (BMR, maintenance, weight goals)
- 📊 Full history stored in IndexedDB (survives app updates)
- 📤 Export history as JSON backup
- 📥 Import history from backup
- ⚡ Works offline after first load
- 🏠 Installable on phone and desktop
