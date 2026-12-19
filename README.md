# Shop Application · Salla Client

A Flutter shopping-client learning project with onboarding, login, catalog browsing, category views, and favorites.

## What is implemented

- Onboarding screens and local preference storage.
- API-backed login.
- Home/catalog, Categories, Favorite, and Settings navigation.
- Adding/removing favorites through the API.
- Bloc/Cubit state management and JSON model classes.

This repository is a client application. A store backend, checkout, payment processing, and order fulfillment are not implemented here.

## Stack

Flutter · Dart · Bloc/Cubit · Dio · SharedPreferences · Carousel Slider.

The project declares Dart `>=2.17.6 <3.0.0` in [pubspec.yaml](pubspec.yaml). Use a compatible legacy Flutter SDK, or migrate the source/dependencies before using Dart 3.

## Setup and run

```bash
git clone https://github.com/omarsaidkamel/Shop-Appilcation.git
cd Shop-Appilcation
flutter pub get
```

Before launch, review [dio_helper.dart](lib/network/dio_helper.dart) and point its API base URL to a development service that implements the expected response models. The client expects login, home, categories, and favorites endpoints. A backend implementation and seeded demo account are not included.

```bash
flutter devices
flutter run
```

Choose an Android emulator or connected device. Use an account created for your development backend; do not rely on a third-party demo service remaining available.

## Example workflow

1. Complete the onboarding flow.
2. Sign in with a development account.
3. Browse **Home** and **Categories**.
4. Toggle a product's favorite state and inspect **Favorite**.
5. Use **sign out** from the main screen when finished.

Favorite changes are API writes, so exercise them against test data.

## Project map

| Path | Purpose |
| --- | --- |
| `lib/main.dart` | Initialization and initial screen choice |
| `lib/screens/` | Onboarding, login, and shop views |
| `lib/tools/cubit/` | State management and API workflows |
| `lib/network/dio_helper.dart` | HTTP client and base URL |
| `lib/Model/` | Response models |
| `lib/tools/Sharedpreferencesclass.dart` | Local preferences |

## Development notes

Run `flutter analyze` after SDK setup. There is no checked-in test suite or verified application screenshot gallery. The documentation describes the source; API compatibility and end-to-end login/catalog flows have not been verified in this update.

