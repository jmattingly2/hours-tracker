# Hours Tracker

A mobile-first web app to track daily work hours, view weekly summaries, and export to Excel.

## Features
- ⏱ Clock in / Clock out with live session timer
- 📅 Weekly summary with progress toward 40h target
- 📊 Per-day bar charts and session breakdowns
- 📥 Export weekly hours as an Excel (.xlsx) file
- 💾 All data stored locally on your device

---

## Deploy to GitHub Pages (free hosting)

### Step 1 — Create a GitHub account
Go to [github.com](https://github.com) and sign up if you don't have an account.

### Step 2 — Create a new repository
1. Click the **+** icon → **New repository**
2. Name it: `hours-tracker` (or anything you like)
3. Set it to **Public**
4. Click **Create repository**

### Step 3 — Upload the files
1. On the repository page, click **uploading an existing file**
2. Drag and drop ALL files from this folder:
   - `index.html`
   - `manifest.json`
   - `icon.png`
   - `icon-192.png`
   - `icon-512.png`
3. Click **Commit changes**

### Step 4 — Enable GitHub Pages
1. Go to your repository **Settings** tab
2. Click **Pages** in the left sidebar
3. Under **Branch**, select `main` → `/ (root)`
4. Click **Save**
5. Wait ~60 seconds, then your app is live at:
   `https://YOUR-USERNAME.github.io/hours-tracker/`

---

## Add to iPhone Home Screen

1. Open the app URL in **Safari** on your iPhone
2. Tap the **Share** button (rectangle with arrow)
3. Scroll down and tap **"Add to Home Screen"**
4. Tap **Add**

The app will appear on your home screen like a native app — full screen, no browser chrome!

---

## Notes
- All data is stored in your browser's localStorage — it stays on your device
- Clearing browser data will erase your hours history
- The Excel export downloads a `.xlsx` file to your Downloads folder
