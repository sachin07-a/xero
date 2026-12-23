<div align="center">

<img src="https://xero-evh.pages.dev/icon-192.png" alt="XERO logo" width="80" />

# XERO

**Your daily practice. One workspace.**

A personal habit, coding and focus tracker that turns everyday effort into measurable progress.

[![Live app](https://img.shields.io/badge/Live_app-Open_Xero-232323?style=for-the-badge)](https://xero-evh.pages.dev/)
[![Release](https://img.shields.io/badge/Release-v1.2.2-26846E?style=for-the-badge)](https://github.com/sachin07-a/xero/releases/tag/v1.2.2)

[Windows](https://github.com/sachin07-a/xero/releases/latest/download/Xero-Windows.exe) · [Android](https://github.com/sachin07-a/xero/releases/latest/download/Xero-Android.apk) · [macOS](https://github.com/sachin07-a/xero/releases/latest/download/Xero-macOS.dmg)

![React](https://img.shields.io/badge/React-19-202124?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-6-202124?logo=vite)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-202124?logo=supabase)
![Cloudflare Pages](https://img.shields.io/badge/Cloudflare-Pages-202124?logo=cloudflare)
![Tests](https://img.shields.io/badge/Tests-24_passing-26846E)

[Overview](#overview) · [Screenshots](#screenshots) · [Components](#components) · [Downloads](#downloads) · [Tech stack](#tech-stack) · [Development](#development)

</div>

---

## Overview

XERO brings habit tracking, programming practice, study planning and focus sessions into a compact, responsive dashboard. Use the same account across the web, Android, Windows and macOS, with records synchronized through Supabase. The interface uses charcoal glass-style cards, rounded controls, color-coded habits and a true-black dark theme.

| Use XERO to | How it helps |
| :--- | :--- |
| Build consistent habits | Check off daily routines, review completion percentages and maintain streaks. |
| Improve coding skills | Record DSA problems by difficulty, coding time and Git commits. |
| Plan study time | Schedule study and coding sessions using the weekly planner. |
| Stay focused | Choose Study or Coding, set the timer in minutes and review each activity separately. |
| Reflect on progress | Review weekly charts, monthly goals, annual heatmaps and habit balance. |
| Capture ideas | Save quick notes and access them from the Notes view. |

## Screenshots

### Today — dashboard

The daily view combines the coding tracker, color-coded habit matrix, annual consistency heatmap, streaks, Pomodoro timer, session history, study and coding charts, notes, monthly targets and a two-person leaderboard.

![XERO Today dashboard with habit matrix, coding tracker and focus timer](./dashboard-today.webp)

### Week — planner

Schedule sessions in a seven-day calendar, review completed activity across the week, and track weekly goal progress. Planned sessions do not automatically count as completed work.

![XERO weekly planner with calendar, rhythm and weekly goals](./dashboard-week.webp)

### Year — overview

Explore annual habit and coding heatmaps, category-level habit balance, and streak milestones.

![XERO year overview showing consistency heatmap and habit balance](./dashboard-year.webp)

## Components

| Component | Available functionality |
| :--- | :--- |
| **Mini statistics bar** | Streak, habits completed, problems solved, commits, study time and coding time. |
| **Daily habits** | Custom habits, categories, schedules, checkboxes, progress indicators and per-habit streaks. |
| **Habit matrix** | Color-coded monthly completion grid with category filters and date navigation. |
| **Annual consistency** | GitHub-style heatmap for habits or coding activity. |
| **Coding tracker** | Easy, medium and hard problem counts; coding minutes and manually logged commits. |
| **Streak master** | Current and best streaks, weekly activity and the next milestone. |
| **Study & code hours** | Weekly comparison of study and coding hours. |
| **Pomodoro** | Choose Study or Coding and enter 1–1,440 minutes. Pause, resume or reset the timer. Completed sessions count toward the selected activity. |
| **Recent sessions** | The newest sessions fit inside a compact card. When the card fills up, **More** opens the full history without expanding the dashboard row. |
| **Leaderboard** | Compare completed Study and Coding timer minutes for today, this week or all time. Current habit streak breaks ties. Manual coding entries are excluded. |
| **Quick notes** | Create, edit and organize personal notes. |
| **Monthly targets** | Adjustable coding-time and problem-solving goals. |
| **Weekly planner** | Time-slot scheduling, session editing, weekly rhythm and goal tracking. |
| **Monthly overview** | Calendar-based activity and monthly progress. |
| **Year overview** | Annual heatmap, category balance radar and milestone statistics. |
| **Settings** | Theme, dashboard widgets, backup/import and account synchronization. |

Navigation: **Today · Week · Month · Year · Notes**. The original dashboard remains intact.

## Downloads

Android and Windows are on v1.2.2. The macOS download remains at v1.2.0. The native clients open the hosted XERO interface inside an operating-system WebView, without browser chrome.

| Platform | Download | Requirements |
| :--- | :--- | :--- |
| Web | [Launch XERO](https://xero-evh.pages.dev/) | Modern browser |
| Windows | [Xero-Windows.exe](https://github.com/sachin07-a/xero/releases/latest/download/Xero-Windows.exe) | Windows 10/11 x64, WebView2 Runtime |
| Android | [Xero-Android.apk](https://github.com/sachin07-a/xero/releases/latest/download/Xero-Android.apk) | Android 8.0+ |
| macOS | [Xero-macOS.dmg](https://github.com/sachin07-a/xero/releases/latest/download/Xero-macOS.dmg) | macOS 12+, Intel or Apple Silicon |
| Source | [Current source archive](./Xero-Source.zip) | Node.js 22+ for web development |

**Installation**
- **Windows:** Close the old app and replace the portable EXE.
- **Android:** Install the APK over the previous version. The original test signing certificate is retained.
- **macOS:** Open the DMG and drag Xero into Applications.

The repository is private; sign into GitHub to download release assets. Windows is unsigned, Android is locally test-signed and macOS is ad-hoc signed but not Apple-notarized. Physical-device installation and end-to-end synchronization still need verification.

[Browse all release assets](https://github.com/sachin07-a/xero/releases/latest)

## Tech stack

| Layer | Technologies |
| :--- | :--- |
| Frontend | React 19, JavaScript, HTML, custom CSS |
| Build tooling | Vite 6, npm, Node.js |
| Icons & visualization | Lucide React, CSS progress bars, SVG and HTML heatmaps |
| Database | Supabase PostgreSQL |
| Authentication | Supabase Auth, restricted accounts, row-level security |
| Synchronization | Supabase JavaScript client, local persistence and periodic remote checks |
| Hosting | Cloudflare Pages |
| Windows | Go, Microsoft Edge WebView2 |
| Android | Java, Android SDK, Android WebView |
| macOS | Swift, AppKit, WKWebView, Xcode tools |
| Automation | GitHub Actions for macOS packaging; GitHub-to-Cloudflare deployment |
| Testing | Node.js built-in test runner |

### Architecture

```mermaid
flowchart TD
    W[Windows · WebView2] --> UI[React dashboard]
    A[Android · WebView] --> UI
    M[macOS · WKWebView] --> UI
    B[Web browser] --> UI
    UI -->|Hosted on| CF[Cloudflare Pages]
    UI <-->|Auth and sync| SB[Supabase]
    SB --> DB[(PostgreSQL + RLS)]
    G[GitHub main] -->|Automatic deployment| CF
    G -->|GitHub Actions| D[macOS DMG]
```

### Cross-device synchronization

- Sign in using the same approved XERO account on each platform.
- Habit records, completion history, coding logs, notes, planner entries and completed focus sessions use the existing cloud backend.
- Edits synchronize while the app is open; remote changes are checked periodically.
- Active focus countdowns remain device-local. Completed sessions sync.
- Public sign-up is disabled. The leaderboard shares only usernames, focus totals and current streaks between the two accounts. Notes, individual sessions and habit details stay private.
- An internet connection is needed for initial sign-in. Offline behavior varies by WebView and cache availability.

## Development

Download the [current source archive](./Xero-Source.zip) and extract it.

```bash
npm ci
npm test
npm run dev
```

Create the production build:

```bash
npm run build
```

### Source structure

```text
Xero-Source.zip
├── src/                 React dashboard, period views, state and sync
├── public/              Icons, web manifest, caching assets
├── supabase/            Database schema and security policies
├── tests/               Model and synchronization tests
└── native/
    ├── android/         Java WebView client
    ├── windows/         Go WebView2 launcher
    └── macos/           Swift AppKit/WKWebView launcher
```

The Cloudflare Pages project builds from the main branch: it extracts the source ZIP, installs dependencies, runs tests and publishes the Vite output. Native build instructions are in the archive's `native/README.md` and `native/macos/README.md`.

## Project status

- [x] Habit, coding, focus and streak dashboard
- [x] Week, month, year and notes views
- [x] Responsive layout and light/dark modes
- [x] Supabase authentication and cloud synchronization
- [x] Windows EXE, Android APK and universal macOS DMG
- [x] 24 automated web, timer, leaderboard and sync tests passed
- [x] GitHub-to-Cloudflare deployment configured
- [x] macOS build and release publishing verified
- [ ] Physical-device and full cross-device acceptance testing
- [ ] Production signing/notarization

> XERO is a private project. Never commit account passwords, signing keys or Supabase service-role credentials.

---

<div align="center">

**XERO** · Built for everyday consistency.

</div>
