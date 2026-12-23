<div align="center">
  <img src="https://xero-evh.pages.dev/icon-192.png" width="76" alt="Xero app icon" />
  <h1>XERO</h1>
  <p><strong>Your daily practice, in one place.</strong></p>
  <p>Habits · Coding · Focus · Consistency</p>
  <p>
    <a href="https://xero-evh.pages.dev"><img alt="Open Xero" src="https://img.shields.io/badge/Open_Xero-168458?style=for-the-badge&logo=cloudflare&logoColor=white" /></a>
    <a href="https://github.com/sachin07-a/xero/releases/latest/download/Xero-Windows.exe"><img alt="Windows" src="https://img.shields.io/badge/Windows-202124?style=for-the-badge&logo=windows&logoColor=white" /></a>
    <a href="https://github.com/sachin07-a/xero/releases/latest/download/Xero-Android.apk"><img alt="Android" src="https://img.shields.io/badge/Android-202124?style=for-the-badge&logo=android&logoColor=white" /></a>
  </p>
  <p>
    <img alt="React" src="https://img.shields.io/badge/React-19-202124?logo=react&logoColor=61DAFB" />
    <img alt="Supabase" src="https://img.shields.io/badge/Supabase-PostgreSQL-168458?logo=supabase&logoColor=white" />
    <img alt="Tests" src="https://img.shields.io/badge/Tests-15%20passed-168458" />
  </p>
  <p><a href="#features">Features</a> · <a href="#downloads">Downloads</a> · <a href="#architecture">Architecture</a> · <a href="#development">Development</a></p>
</div>

---

## Overview

Xero is a private, cross-platform habit and coding tracker built around a compact dashboard. Record your progress, see what you completed, and build consistency without maintaining separate records on your phone and PC.

## Features

| Everyday habits | Coding & focus |
| :--- | :--- |
| Daily habit checklist and custom schedules | Coding session and problem-solving log |
| Completion percentage and progress ring | Coding time, problems and commits |
| Current and longest streaks | Monthly coding targets |
| Monthly and annual activity heatmaps | Pomodoro focus timer and session history |
| Notes, customized dashboard and dark theme | Weekly progress and consistency analytics |

## Downloads

| Platform | Application | Requirements |
| :--- | :--- | :--- |
| **Web** | [Launch Xero](https://xero-evh.pages.dev) | Modern browser |
| **Windows** | [Xero-Windows.exe](https://github.com/sachin07-a/xero/releases/latest/download/Xero-Windows.exe) | Windows 10/11 x64 and WebView2 |
| **Android** | [Xero-Android.apk](https://github.com/sachin07-a/xero/releases/latest/download/Xero-Android.apk) | Android 8.0+ |
| **Source** | [Xero-Source.zip](https://github.com/sachin07-a/xero/releases/latest/download/Xero-Source.zip) | Node.js 22+ for development |

Click the application link above to download the latest release asset directly. If the GitHub mobile app does not handle the download, open the link in a browser signed into your GitHub account. [Browse release assets](https://github.com/sachin07-a/xero/releases/latest). The Windows build is a portable, unsigned executable; the Android build is locally signed for testing. Neither is a browser extension. Both use the hosted React interface in a standalone OS WebView.

## Architecture


```mermaid
flowchart LR
    W[Windows App] --> UI[React Dashboard]
    A[Android App] --> UI
    B[Web Browser] --> UI
    UI --> H[Cloudflare Pages]
    UI <-->|Auth + sync| S[Supabase]
    S --> DB[(PostgreSQL + RLS)]
```

| Layer | Technology |
| :--- | :--- |
| Interface | React 19 · Vite · CSS · Lucide |
| Hosting | Cloudflare Pages |
| Authentication | Supabase Auth · two authorized accounts |
| Database | PostgreSQL · row-level security |
| Desktop | Go · Microsoft WebView2 |
| Mobile | Java · Android WebView |

### Cross-device sync

- Sign in with the same approved Xero user ID on Windows, Android and web.
- Habit records, completion history, coding logs, notes and saved focus sessions share the same backend.
- Local edits synchronize automatically while the app is open; remote changes are checked periodically.
- An active focus timer stays on the current device. Completed sessions synchronize.
- Public sign-up is disabled, and each account's data is isolated by database policies.

Initial sign-in requires an internet connection. Offline caching behavior depends on the browser or native WebView.

## Development

Download and extract [Xero-Source.zip](https://github.com/sachin07-a/xero/releases/latest/download/Xero-Source.zip), then run from the extracted project root:

```bash
npm ci
npm test
npm run dev
```

Build the web application:

```bash
npm run build
```

Cloudflare Pages automatically deploys from the `main` branch. Its build extracts `Xero-Source.zip`, installs dependencies, runs the tests, and publishes the generated `xero-build/dist/` folder. To ship application changes, update the source archive and commit it to `main`. The source archive includes the web app, Supabase schema, tests, native shell source and build configurations for a future bundled release. See `native/README.md` inside the archive for native build instructions.

## Project status

- [x] Responsive habit and coding dashboard
- [x] Two-account authentication and Supabase policies
- [x] Cloudflare Pages production deployment
- [x] Windows executable and signed Android test APK
- [x] 15 automated model and sync tests passed
- [ ] Real-device installation and end-to-end sync testing
- [x] Automated GitHub-to-Cloudflare deployment (verified)
- [ ] Signed production Windows installer and Android release signing

> This is a private project. Keep account passwords, signing keys and Supabase service-role credentials out of source control.

---

<div align="center">
  <strong>XERO</strong> · Built for everyday consistency.
</div>
