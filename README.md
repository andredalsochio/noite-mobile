# Bar Boss

A Flutter app for bar owners to register a venue and manage its event calendar. Each event brings together a date, performers, promotional details and VIP access settings.

**Flutter · Dart · Provider · GoRouter · Cloud Firestore · Clerk**

[Venue registration](bar_boss_mobile/lib/app/modules/register_bar) · [Events](bar_boss_mobile/lib/app/modules/events) · [Navigation](bar_boss_mobile/lib/app/app_widget.dart)

## What is in this version?

This guide covers the `main` branch. The separate [develop branch](https://github.com/andredalsochio/bar-boss-mobile/tree/develop) uses the name **Agenda de Boteco** and a different authentication flow.

- **Venue registration** collects contact details and a Brazilian business tax ID (CNPJ), then looks up an address using the postal code (CEP).
- **Event planning** groups performers, promotions and VIP availability by date.
- **Schedule** provides access to event details, editing and VIP requests.

## Architecture

```mermaid
flowchart LR
  V[Flutter views] --> VM[Provider view models]
  VM --> R[Repositories]
  R --> F[(Cloud Firestore)]
```

The [events view model](bar_boss_mobile/lib/app/modules/events/viewmodels/events_viewmodel.dart) manages form state, validation and loading. The [repositories](bar_boss_mobile/lib/app/modules/events/repositories) handle event and VIP data. Drift is listed as a dependency, but this branch does not implement a Drift synchronization layer.

## Getting started

Use a Flutter SDK with a compatible Dart 3.x version (at least 3.7.2). The Flutter project is inside the repository.

```bash
cd bar_boss_mobile
flutter pub get
mkdir -p assets/images
```

The asset directory is declared in `pubspec.yaml` and may be missing from a fresh checkout.

1. Set up a development Firebase project for your target platform. Configure Firestore, Remote Config and Crashlytics.
2. With the FlutterFire CLI installed, run `flutterfire configure` from the Flutter project directory. The [entry point](bar_boss_mobile/lib/main.dart) imports `lib/firebase_options.dart`, which is absent from a fresh checkout.
3. Configure your Clerk development instance and supply its publishable key in the [ClerkAuthConfig](bar_boss_mobile/lib/app/app_widget.dart). Keep server credentials out of the client.

```bash
flutter run
```

**Known limitation:** The [authentication service](bar_boss_mobile/lib/app/modules/auth/services/auth_service.dart) still has placeholders for email registration and password reset. Use an existing test account for authenticated flows.

## Verification

Run these commands from `bar_boss_mobile/`.

```bash
flutter analyze
flutter test
flutter test --coverage
```

The [widget smoke test](bar_boss_mobile/test/widget_test.dart) mounts the root widget. It currently fails because the test does not supply the required AuthViewModel provider. It does not exercise sign-in or event creation.

## Next steps

- Complete registration and password reset for the chosen authentication provider.
- Add tests for venue validation, event editing and VIP availability.
- Document connectivity behavior with a reproducible offline test.
