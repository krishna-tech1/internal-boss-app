# Internal Boss App (Flutter)

Cross-platform **Flutter** client (`internal_boss_app`) built with **Riverpod** state management for internal operations, auth flows, and team workflows.

## Tech Stack

- Flutter & Dart
- Flutter Riverpod (`flutter_riverpod`)
- Material Design UI (Android, iOS, Web, macOS)

## Project Structure

- `lib/main.dart` — App entry point wrapped in `ProviderScope`
- `lib/core/` — Theme and shared utilities
- `lib/features/` — Feature modules (`splash`, `auth`, `home`, etc.)

## Getting Started

```bash
git clone https://github.com/krishna-tech1/internal-boss-app.git
cd internal-boss-app && flutter pub get
flutter run
```

## License

Licensed under the [MIT License](./LICENSE).
