# Contributing to Bangla Recipe App

Contributions (including new recipes in `data/recipes.json` and UI improvements) are welcome!

## Local Setup

```bash
git clone https://github.com/nurunnobejisan/bangla-recipe-app.git
cd bangla-recipe-app
flutter pub get
dart format --output=none --set-exit-if-changed .
flutter analyze
```

## PR Guidelines

1. Keep commits focused using Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`).
2. Never commit real Firebase API keys, `google-services.json`, or `GoogleService-Info.plist`.
