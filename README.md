![Your Drive — Frontend](docs/cover.svg)

# Your Drive — Frontend

The Flutter client for Your Drive, a cross-platform cloud storage application powered by Telegram's MTProto API.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)

## Overview

**Your Drive** is a Drive-style file management app. Files live on Telegram's infrastructure (via the companion FastAPI/Telethon backend); this repository contains the cross-platform Flutter client (`your_drive/`, version 1.0.0+2) that handles authentication, file picking, media playback, local caching and the user interface.

## Key features

- **Authentication** — Supabase auth, Google Sign-In and local biometric lock (`local_auth`)
- **File management** — file picker, gallery/photo access, image compression, sharing and open-with support
- **Media previews** — built-in video player (with Chewie controls and thumbnails), photo viewer and PDF viewer
- **Offline/local state** — Hive, Flutter Secure Storage and shared preferences
- **Background work & notifications** — Workmanager, foreground task service and Firebase Cloud Messaging push notifications
- **Connectivity awareness** — connectivity and battery monitoring

## Related repositories

- Backend: [Your_Drive_backend](https://github.com/shouvikofficial/Your_Drive_backend)
- Frontend (this repo): [Your_Drive_Frontend](https://github.com/shouvikofficial/Your_Drive_Frontend)

## Tech stack

| Layer | Tools |
| --- | --- |
| Framework | Flutter (Dart SDK >=3.0.0 <4.0.0) |
| Auth | Supabase, Google Sign-In, local biometrics |
| Networking | Dio, HTTP |
| Local storage | Hive, Flutter Secure Storage, shared preferences |
| Media & UI | Video Player + Chewie, Photo View, PDF View, Material Design |
| Notifications | Firebase Core + Messaging |

## Project structure

```text
.
└── your_drive/          # Flutter application
    ├── pubspec.yaml     # Dependencies (dio, supabase_flutter, hive, ...)
    └── assets/icon/     # App icon
```

## Getting started

Prerequisites: Flutter SDK (>=3.0.0 <4.0.0) and a running instance of the [Your Drive backend](https://github.com/shouvikofficial/Your_Drive_backend).

```bash
git clone https://github.com/shouvikofficial/Your_Drive_Frontend.git
cd Your_Drive_Frontend/your_drive
flutter pub get
flutter run
```

## Author

**Shouvik Dhali** — CSE graduate, research & development

- GitHub: https://github.com/shouvikofficial
- Portfolio: https://shouvikdhali.vercel.app/
- LinkedIn: https://www.linkedin.com/in/mehshouvik420
