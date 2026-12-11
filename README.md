# Ops Command Center (Android)

Offline Android version of the **Restaurant Operations Command Center** – Training | SOPs | Public Health | Leadership – for Utopia of the Seas.

## Build the APK (GitHub Actions)
1. Create a **private** repository on GitHub (e.g. `ops-command-center`).
2. Upload everything in this folder (keep the folder structure, including `.github/workflows/build-apk.yml`).
3. Open the **Actions** tab → *Build APK* runs automatically (or press *Run workflow*). It takes about 4–6 minutes.
4. Open the finished run → **Artifacts** → download `OpsCommandCenter-apk` → unzip → `app-debug.apk`.
5. Copy it to the phone and install (allow "Install unknown apps" for your file manager or browser).

## Updating content
New SOP batches: replace the files in `app/src/main/assets/www/` (index.html, app.js, kb.json, content.json), raise `versionCode` in `app/build.gradle`, and push – a new APK builds. Installing the new APK over the old one keeps each user's progress.

## What works offline
Search across all 48 documents, SOP viewer, Public Health Center, Leadership Academy, Training Academy, 9 curated quizzes, checklists, Guest Experience, Training Dashboard, Document Management.
The SOP Assistant shows matching SOP passages and pages; written AI answers, AI quizzes/study guides and the shared team table work only in the online portal on claude.ai.
The F&B Inventory button opens the private inventory page in the browser (claude.ai sign-in needed).
