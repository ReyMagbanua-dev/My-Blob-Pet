# My 3D Blob Pet — Offline-Ready Mobile PWA
A 3D squishy virtual pet browser game optimized for **iPhone Safari** (Add to Home Screen) and **Android Chrome** (Install App), featuring persistent multi-layer local saving and full offline Service Worker caching.
> **Note on iPhone Files App:** Tapping `index.html` directly inside the iOS Files app opens Apple's QuickLook previewer, which blocks JavaScript & 3D WebGL. Upload the unzipped files to **GitHub Pages** and open your live `https://...github.io` link in **Safari**!
## Included Files
- `index.html` — Complete 3D Three.js + Web Audio virtual pet game
- `three.min.js` — Local bundled Three.js r128 3D engine
- `manifest.json` — PWA Web App Manifest for Android Chrome & Desktop install
- `sw.js` — Offline Service Worker (caches app shell, Three.js, Tailwind & fonts)
- `icon-192.png` & `icon-512.png` — High-resolution PWA app icons
- `apple-touch-icon.png` — 180x180 iPhone Safari Home Screen icon
## How to Deploy on GitHub Pages (60 Seconds)
1. **Unzip** `my-3d-blob-pet-pwa.zip` on your computer or phone.
2. Create a new public repository on **GitHub.com** (for example: `my-3d-blob-pet`).
3. Click **Add file -> Upload files**, drag all extracted files into the root of the repository, and click **Commit changes**.
4. Go to your repository **Settings -> Pages**.
5. Under **Build and deployment -> Branch**, select `main` (root `/`) and click **Save**.
6. Wait ~1 minute and open your live `https://<your-username>.github.io/<repo-name>/` URL on iPhone Safari or Android Chrome to install it to your Home Screen!