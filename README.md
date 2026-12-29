# EcoTrack

A Flutter app that turns daily activities into an estimated carbon footprint and suggests ways to reduce it.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)

## Features

- **Emission calculator** for 23 activities across transport, food and energy, each with a plain-language comparison
- **Activity log** with a dashboard, category pie chart and emission bar chart
- **Suggestions** chosen from your highest-emission activities
- **Points, streaks and eight levels**, from Seedling to Planet Saver
- **Accounts and history** stored on the device

## Tech stack

Flutter, Provider for state, `fl_chart` for charts and `shared_preferences` for storage.

## Getting started

Requires Flutter with Dart 3.9 or newer.

```bash
git clone https://github.com/JeetP1711/EcoTrack.git
cd EcoTrack
flutter pub get
flutter run
```

## Project structure

```text
lib/
  core/        Theme and constants
  data/        Emission factors and suggestions
  models/      Activity, user, suggestion
  providers/   Auth, activity, dashboard and gamification state
  screens/     Splash, auth, dashboard, calculator, logger, profile
  services/    Emission maths, storage, suggestions
  widgets/     Charts, cards and navigation
```

## Status and limitations

- Sign-in is a local mock for demonstration. It is not secure, so do not reuse a real password.
- Emission factors are approximate averages bundled with the app, suitable for awareness rather than reporting.

## Related

[ecotrack-assistant](https://github.com/JeetP1711/ecotrack-assistant) is the web version.

---

Built by [Jeet Patel](https://github.com/JeetP1711)
