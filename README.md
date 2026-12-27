# Farm Manager

A cross-platform farm management app built with Flutter. Farm Manager brings crop records, stock tracking, and farm finances together in one place, with Firebase-backed accounts and data.

## Features

- **Farm dashboard** for a quick overview of farm activity and stock alerts.
- **Crop management** to add and manage crops, record planting details, track growing progress, and mark harvests.
- **Inventory management** to track supplies, record restocks and usage, and identify low-stock items.
- **Farm finances** to record income and expenses, review transactions, and monitor net profit in Ghanaian cedis (GHS).
- **PDF reports** for financial activity, crops, and inventory.
- **Account and profile tools**, including registration, sign-in, password recovery, and profile photo selection.
- **Firebase integration** for authentication and cloud data storage.

## Technology

- Flutter and Dart
- Firebase Authentication
- Cloud Firestore
- Firebase Storage
- Provider for state management

## Requirements

- Flutter SDK with Dart 3.0 or later
- A configured Firebase project
- Android Studio, Xcode, or another toolchain for the platform you want to run

Install Flutter by following the [official installation guide](https://docs.flutter.dev/get-started/install). Check your local setup with:

```bash
flutter doctor
```

## Getting started

1. Clone the repository:

   ```bash
   git clone https://github.com/<YOUR-USERNAME>/<YOUR-REPOSITORY>.git
   cd <YOUR-REPOSITORY>
   ```

2. Install project dependencies:

   ```bash
   flutter pub get
   ```

3. Configure Firebase for your own Firebase project:

   - Create a Firebase project in the [Firebase Console](https://console.firebase.google.com/).
   - Enable **Email/Password** in Firebase Authentication.
   - Create a Cloud Firestore database and enable Firebase Storage if you use profile photo uploads.
   - Install and sign in to the [Firebase CLI](https://firebase.google.com/docs/cli), then install the FlutterFire CLI:

     ```bash
     dart pub global activate flutterfire_cli
     ```

   - From the project directory, configure the Firebase apps you plan to run:

     ```bash
     flutterfire configure
     ```

     This generates `lib/firebase_options.dart` and the platform-specific Firebase configuration. Follow the FlutterFire prompts to register each platform.

   - Apply Firebase Security Rules that restrict each user's data to their own account. Do not use open/test rules in a deployed app, and never commit Firebase service-account credentials.

4. Run the app:

   ```bash
   flutter run
   ```

   To choose a device or emulator, list available targets with `flutter devices`.

## Build

Use the command for the platform you have configured:

```bash
flutter build apk       # Android
flutter build appbundle  # Android Play Store
flutter build ios       # iOS (requires macOS and Xcode)
flutter build web       # Web
flutter build windows   # Windows
flutter build macos     # macOS (requires macOS and Xcode)
flutter build linux     # Linux
```

## Project structure

```text
lib/
  core/        App theme and shared constants
  models/      Farm data models
  providers/   App state management
  services/    Firebase, Firestore, and report services
  views/       Authentication and app screens
  widgets/     Reusable UI components
```

## Tests

Run the Flutter tests with:

```bash
flutter test
```

## Team
Farm Manager
