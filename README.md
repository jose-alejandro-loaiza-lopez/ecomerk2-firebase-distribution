# EcoMerk2 Firebase Distribution

[**English**](README.md) | [Español](README.es.md)

> Ship EcoMerk2 test builds to QA testers with Firebase App Distribution.

[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)](https://flutter.dev/)
[![Firebase](https://img.shields.io/badge/Firebase-App%20Distribution-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com/docs/app-distribution)
[![Android](https://img.shields.io/badge/Android-APK-3DDC84?logo=android&logoColor=white)](https://developer.android.com/)

## Overview

A distribution workflow for **EcoMerk2** test builds. It covers the full path from generating a release APK with Flutter to uploading it to Firebase App Distribution, managing tester groups and notifying the team about new versions.

## Features

- Production APK generation with Flutter.
- Upload to Firebase App Distribution.
- Tester and group management.
- New-version notifications for QA.
- Semantic version increments in `pubspec.yaml`.
- Documented release process for the team.
- QA log with validation notes.

## Tech Stack

- Flutter
- Firebase App Distribution
- Android
- Firebase CLI
- CI/CD concepts

## Getting Started

### Requirements

- Flutter 3.x
- A Firebase project with App Distribution enabled
- Firebase CLI authenticated (`firebase login`)

### Build the APK

```bash
flutter pub get
flutter build apk --release
```

### Distribute the build

```bash
firebase appdistribution:distribute build/app/outputs/flutter-apk/app-release.apk \
  --app <FIREBASE_APP_ID> \
  --groups testers \
  --release-notes "EcoMerk2 test build"
```

The detailed workflow and versioning notes are documented in [`README.es.md`](README.es.md).

## Author

**José Alejandro Loaiza López**

- GitHub: [@jose-alejandro-loaiza-lopez](https://github.com/jose-alejandro-loaiza-lopez)
- University: Universidad Central del Valle del Cauca (UCEVA)

## License

This project is shared for academic and portfolio purposes. No license file is currently included.
