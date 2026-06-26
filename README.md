# job-tracker

A simple job days tracking app — plus **Teleprompter Studio**, an installable web app.

## 🎬 Teleprompter Studio

A home-screen-installable (PWA) teleprompter that overlays your scrolling
script on a live camera preview and records video — from **any camera you
choose** (front, back, or an external webcam).

**Live app:** [`/teleprompter/`](./teleprompter/index.html)

### Features
- 📝 Editable script that scrolls over the live camera feed (saved on-device)
- 🎥 Pick **any** camera — front / back / external webcam — and switch mid-session
- 🎙️ Choose your microphone, or record video only
- ⏺️ One-tap record with a 3-2-1 countdown, timer, and instant save/download
- 🎚️ Adjustable scroll speed, font size, and text color
- 🔁 Mirror the video and/or mirror the text (for beam-splitter teleprompter glass)
- 📏 Optional reading-guide line to keep your place
- ⛶ Fullscreen mode and desktop keyboard shortcuts (Space = scroll, R = record)
- 📲 **Add to Home Screen** to launch it like a native app — works offline
- 🔒 100% on-device: video never leaves your phone/computer

### Add it to your home screen
1. Open the app in your browser (Safari on iOS, Chrome on Android).
2. iOS: Share → **Add to Home Screen**. Android: menu **⋮** → **Install app** /
   **Add to Home Screen** (or tap the in-app **Add to Home Screen** button).
3. Launch it from the icon — it opens full-screen with no browser chrome.

> Camera recording requires **HTTPS** (or `localhost`). GitHub Pages serves
> over HTTPS, so the published URL works out of the box.

### Run locally
```bash
# from the repo root — getUserMedia needs a secure context, localhost counts
python3 -m http.server 8000
# then open http://localhost:8000/teleprompter/index.html
```
