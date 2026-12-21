# Bar Boss

A Flutter app that helps bar owners manage venues, events, entertainment and promotions, even with limited connectivity.

## Overview

Bar Boss brings a venue’s event calendar and day-to-day planning into one mobile app. Owners can sign in, register a venue and manage its schedule from iOS or Android.

## Features

- Sign in with Clerk or a social account.
- Register venues with validation for Brazilian business tax IDs (CNPJ) and postal codes (CEP).
- Manage events, performers and promotions.
- Work offline with local storage in Drift and sync data with Firebase.

## Tech stack

- Flutter and Dart
- Cloud Firestore, Firebase Analytics and Crashlytics
- Clerk, Provider and GoRouter
- Drift

## Getting started

Configure Firebase and Clerk for iOS and Android before running the app. Never commit credentials.

Run these commands from the repository root.

```bash
cd bar_boss_mobile
flutter pub get
flutter run
```

Run the tests from the same `bar_boss_mobile/` directory.

```bash
flutter test
flutter test --coverage
```

## Project structure

```text
bar_boss_mobile/
└── lib/
    └── app/
        ├── core/       # Constants, utilities and shared widgets
        └── modules/    # Authentication, registration, events and home
```

## Supported platforms

- iOS 12+
- Android API 21+

## Design notes

Bar Boss uses the Model–View–ViewModel (MVVM) pattern to separate the interface from application logic. Local storage lets owners keep working when the network is unreliable.
