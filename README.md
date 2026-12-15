# Bangla Recipe App

[![CI](https://github.com/nurunnobejisan/bangla-recipe-app/actions/workflows/ci.yml/badge.svg)](https://github.com/nurunnobejisan/bangla-recipe-app/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-22c55e)](LICENSE)
[![Flutter](https://img.shields.io/badge/Flutter-Dart%202.16%2B-02569B?logo=flutter&logoColor=white)](https://flutter.dev)

A Bangla-language recipe browsing mobile app built with Flutter and backed by a structured JSON dataset (`data/recipes.json`). Helps home cooks browse traditional and modern dishes by category, view ingredients and cooking steps, and run scheduled countdown timers.

## Screenshot

![Home screen](screenshots/home.png)

## Key Features

- **Structured Recipe Dataset (`data/recipes.json`):** Categorized Bangla dishes with ingredients, step-by-step instructions, and local/cached imagery.
- **Category Filtering & Detail Views (`lib/providers/`, `lib/screens/`):** Responsive card grids and detail pages powered by `provider` and `cached_network_image`.
- **Cooking Timers & Reminders (`lib/time/`):** Phase-based countdown timers, local notifications (`flutter_local_notifications`), and background scheduling (`flutter_background_service`).
- **Optional Firebase Sync:** Supports Cloud Firestore integration via `flutterfire configure` (`lib/time/firebase_options.dart` ships with placeholder values).

## Quickstart

Requires Flutter SDK (3.x recommended; Dart `>=2.16.0 <3.0.0`). For optional Firestore sync, run `flutterfire configure` locally (never commit `google-services.json` or live keys).

```bash
git clone https://github.com/nurunnobejisan/bangla-recipe-app.git
cd bangla-recipe-app
flutter pub get
flutter run
```

Run formatting and static analysis checks:

```bash
dart format --output=none --set-exit-if-changed .
flutter analyze
```

## Project Structure

```text
bangla-recipe-app/
├── data/
│   └── recipes.json               # Structured JSON recipe dataset
├── lib/
│   ├── main.dart                  # Application entrypoint
│   ├── providers/                 # Category filter state provider
│   ├── screens/                   # Home & recipe detail screens
│   ├── widgets/                   # Recipe cards, category pills & showcase widgets
│   ├── time/                      # Cooking timers, phases, notifications & Firestore helpers
│   ├── GamePage1/                 # Interactive mini-games
│   └── popmore/                   # About, privacy policy & terms screens
├── assets/ & images/ & fonts/     # Dish photography, audio cues & Hellix/PressStart fonts
├── screenshots/                   # App preview screenshots (home.png)
├── test/                          # Flutter widget tests
├── pubspec.yaml                   # Package metadata & dependencies
└── .github/workflows/ci.yml       # Automated format & analyze workflow
```

## Ecosystem

Part of the [`nurunnobejisan`](https://github.com/nurunnobejisan/nurunnobejisan) Flutter portfolio:

- [`bangla-habit-tracker`](https://github.com/nurunnobejisan/bangla-habit-tracker) — Bangla habit tracking app backed by local SQLite
- [`flutter-math-toolkit`](https://github.com/nurunnobejisan/flutter-math-toolkit) — Quizzes, games, BMI & age calculators, and unit/currency converters

## Contributing & License

Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) or open an [issue](https://github.com/nurunnobejisan/bangla-recipe-app/issues).

Licensed under the [MIT License](LICENSE) — Copyright (c) 2026 Nurunnobe Jisan.
