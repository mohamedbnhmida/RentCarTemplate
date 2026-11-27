<img src="docs/banner.png" alt="Rentify" width="100%">

# Rentify: RentCar Dashboard Template

Responsive Flutter dashboard template for a car rental business. The layout adapts from phone to tablet and desktop,
and every screen is built from reusable widgets.

**Live demo:** [mohamedbenhmida-rentcar.web.app](https://mohamedbenhmida-rentcar.web.app)

<p align="center">
  <img src="docs/screenshots/rentcar_desktop.png" alt="Rentify on desktop" width="70%">
  <img src="docs/screenshots/rentcar_mobile.png" alt="Rentify on mobile" width="24%">
</p>

## Features

- **Dashboard** with the key figures of the business and charts (`fl_chart`).
- **Vehicles**: list, add and edit cars.
- **Messages**: customer conversations.
- **Sign in and registration** screens.
- Responsive layout and light and dark themes.

## Screens

| Dashboard | Vehicles |
|---|---|
| ![Dashboard](preview/dashboard.png) | ![Vehicles](preview/vehicules.png) |
| **Messages** | **Sign in** |
| ![Messages](preview/messages.png) | ![Sign in](preview/login.png) |

## Tech stack

Flutter · GetX · Dio · Google Fonts · `fl_chart` · `flutter_svg`.

## Run

```sh
git clone https://github.com/mohamedbnhmida/RentCarTemplate.git
cd RentCarTemplate
flutter pub get
flutter run -d chrome
```

## Customisation

- Colours and themes: `lib/utils/app_colors.dart` and `lib/utils/app_theme.dart`.
- Breakpoints: `lib/utils/responsive.dart`.
- Routes: `lib/utils/app_routes.dart`.
