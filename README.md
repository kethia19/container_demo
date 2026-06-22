# Container Widget Demo

A tiny Flutter app that uses the **`Container`** widget — a box that wraps a child and lets you control its size, spacing, color, and decoration — to build a simple profile card.

## Screenshot

![Profile card built with a Container](screenshot.png)

## Run Instructions

```bash
flutter pub get
flutter run
```

Pick a device (Chrome, Windows, an emulator, or a connected phone) when prompted. The app opens straight to the profile-card screen.

## The Three `Container` Attributes

The demo card lives in [`lib/main.dart`](lib/main.dart). It shows off three `Container` properties:

| Attribute | Value in demo | What it changes on-screen |
|-----------|---------------|---------------------------|
| `width`   | `300`         | Fixes the card's horizontal size to 300 logical pixels instead of letting it shrink to its child. |
| `padding` | `EdgeInsets.all(25)` | Adds 25px of empty space *inside* the box on all sides, pushing the avatar and name away from the green edges. |
| `color`   | `Colors.green` | Paints the card's background green, making the card stand out from the white screen behind it. |

## Source

Built from the standard Flutter starter (`flutter create`) and the official
[`Container` documentation](https://api.flutter.dev/flutter/widgets/Container-class.html).
