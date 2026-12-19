# Margin notes: offline app for iPad and Android

A note-taking app for Apple Pencil, S Pen or a keyboard. It imports PDFs, adds pages from preset or imported templates, has shapes (lines, arrows, rectangles, ellipses, triangles, diamonds) and a lasso to move, resize, recolour, duplicate or delete what you've written, and exports to PDF.
Once installed, it runs **fully offline**, and notes are stored **on the device**.

## What's in this folder
| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `sw.js` | Offline cache (service worker) |
| `manifest.webmanifest`, `icons/` | Home-screen name and icon |
| `vendor/` | PDF reader (pdf.js 3.11.174) and PDF exporter (jsPDF 2.5.1), bundled so they work offline |

## 1. Put it online once (free)
An iPad can't run an app from a file in the Files app. It has to load it once from an `https://` address and then keeps an offline copy. Pick one option:

**Option A: Netlify Drop (no account set-up, about 1 minute)**
1. On a computer, go to https://app.netlify.com/drop
2. Drag this whole `ink-notes` folder onto the page.
3. You get an address like `https://something.netlify.app`. Sign up (free) so it doesn't expire.

**Option B: GitHub Pages**
1. Create a GitHub repository and upload everything in this folder.
2. Go to repository **Settings → Pages → Build and deployment**, choose *Deploy from a branch*, pick `main` and `/ (root)`, and save.
3. The app appears at `https://<your-name>.github.io/<repo-name>/` after a minute.

## 2. Install on iPad
1. Open the address in **Safari**.
2. Tap **Share → Add to Home Screen → Add**.
3. Open **Margin** from the home screen once while online, and wait a few seconds so it saves its offline copy.
4. After that it works in airplane mode.

Always use the home-screen icon. On iPad, the home-screen app and a Safari tab keep **separate** notes.

## 3. Install on Android tablet
1. Open the address in **Chrome**.
2. Tap **⋮ → Install app** (or *Add to Home screen*).
3. Open it once while online, and from then on it works offline. S Pen and other active styluses write, and your finger scrolls.

## Keep your notes safe
Notes live only on that device. Use **Back up all notebooks** at the bottom of the notebook list now and then. On iPad, choose *Save to Files* (iCloud Drive) when asked.
**Restore from backup** loads a backup on any device, so you can move notes between the iPad and an Android tablet, or from the Claude-hosted version into this one.

## Updating the app later
Upload the changed files, then change `VERSION` in `sw.js` (for example `margin-v2`). Devices pick up the new version the next time they open the app while online.
