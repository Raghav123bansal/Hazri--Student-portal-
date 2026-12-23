# Hazri — Smart Attendance Portal

**Live demo:** https://hazri-student-portal.vercel.app/

Hazri is a smart college attendance portal for students, faculty and admins. Students can track attendance hour by hour, see exactly how many classes they can skip or must attend to stay above 75%, and check internal marks. Faculty get a proxy-resistant QR attendance flow and per-faculty analytics.

<!-- TODO before sharing widely:
  1. Add a one-click demo / demo login on the live site and mention it here.
  2. Add 3-4 screenshots below (dashboard, hour-wise grid, 75% planner, live QR session),
     e.g. docs/screenshots/dashboard.png, and uncomment the Screenshots section.
-->

<!--
## Screenshots

| Dashboard | 75% Planner |
| --- | --- |
| ![Dashboard](docs/screenshots/dashboard.png) | ![75% Planner](docs/screenshots/planner.png) |

| Hour-wise attendance | Live QR session |
| --- | --- |
| ![Hour-wise](docs/screenshots/hour-wise.png) | ![Live QR](docs/screenshots/live-qr.png) |
-->

## Highlights

- **Hour-wise attendance** — week grid (hour × day) with Present / Absent / OD / Cancelled, a semester heatmap, and insights like "you skip the 9 AM hour most"
- **75% planner** — classes you can skip now, classes you must attend to recover, a what-if simulator, and 75 / 80 / 85% target switch
- **Marks & grades** — internal assessment vs class average and topper, subject rank, projected SGPA, and end-sem marks needed for each grade
- **Proxy-resistant QR check-in** — rotating QR codes with geofence, device-binding and token-age checks; forwarded screenshots and out-of-campus scans are rejected
- **Faculty analytics** — per-faculty turnout, cancellations, marks, ratings, students at risk, and attendance-vs-marks correlation (Pearson *r*)
- **Live QR session** — faculty starts a session, the QR rotates every 5/10/15 s, a live check-in feed shows blocked proxy attempts, and a CSV export runs when the session ends
- **Three roles** — separate student, faculty and admin workspaces
- **Android app** — the same portal packaged as an installable APK with Capacitor
- Dark/light themes, responsive layout (phone to desktop), and motion-based page transitions and micro-interactions

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS v4, React Router, Recharts, Motion |
| Backend | Node.js API in `server/` (auth, timetable, QR/TOTP, OCR modules) |
| Persistence | Vercel Blob |
| Auth | Signed sessions, hashed passwords, Google sign-in (when configured) |
| QR / scanning | `qrcode.react`, `jsqr`, `tesseract.js` |
| Mobile | Capacitor (Android) |
| Deployment | Vercel |

## Architecture

```
Browser / Android app (Capacitor)
        │
        ▼
React + TypeScript frontend (src/)
        │  API calls
        ▼
Node.js API (server/) ──► Vercel Blob persistence
```

The frontend reads data through a single data-source module (`src/data/source.ts`), so the data layer can be swapped without touching the pages.

## The 75% math

`a` = classes attended (OD counts), `t` = classes held, `T` = target %, `R` = classes remaining

- **Can skip now:** `⌊(100a − T·t) / T⌋` — the largest *k* with `a / (t + k) ≥ T%`
- **Must attend now:** `⌈(T·t − 100a) / (100 − T)⌉` — the smallest *x* with `(a + x) / (t + x) ≥ T%`
- **Must attend from the remaining classes:** `⌈T·(t + R) / 100⌉ − a`. If this is more than `R`, the target can't be reached this semester.

All the math lives in `src/lib/attendance.ts` and uses integer arithmetic, so results don't drift with floating point.

## Run locally

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # type-check + production build
```

Server configuration (auth, Google sign-in, storage) is done through environment variables on the deployment — never commit real secrets or default passwords to the repo.

## Project structure

```
src/
  data/         subjects, faculty, timetable, semester calendar, data source
  lib/          attendance math, dates, seeded random, theme, toasts
  components/   layout (sidebar/drawer), cards, rings, chart tooltip
  pages/        one file per screen
server/         Node.js API: auth, timetable, QR/TOTP, OCR, tests
android/        Capacitor Android project
scripts/        build/deployment helpers
public/         static assets (favicon, etc.)
downloads/      Android APK (see Releases for the latest build)
```

## Deploy

Deployed on Vercel. `vercel.json` rewrites all routes to `index.html` for client-side routing, and the API in `server/` runs alongside the frontend with Vercel Blob persistence.

## Android app (APK)

`android/` is a Capacitor project that ships the built site inside the app and talks to the live API configured in `.env.android`.

Needs Java 21+ and the Android SDK (platform 37, build-tools 37; `ANDROID_HOME` set, or `android/local.properties` with `sdk.dir=`).

```bash
npm run build:android            # build the site for the app + copy it into android/
cd android && gradlew assembleDebug
# → android/app/build/outputs/apk/debug/app-debug.apk
```

In the app, sign in with roll number / ID and password. QR attendance asks for camera and location permission the first time.

## Author

Built by [Raghav Bansal](https://github.com/Raghav123bansal).
