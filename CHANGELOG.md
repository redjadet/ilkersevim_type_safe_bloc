# Changelog

## 0.1.6

- Migrate example and tests off deprecated `package:flutter/material.dart` to
  `package:material_ui/material_ui.dart` for Flutter 3.50.
- No API changes.

## 0.1.5

- Raise minimum SDK to Dart `>=3.13.0`.
- Raise minimum Flutter SDK to `>=3.47.0`.
- Pin CI to Dart 3.13.2 / Flutter 3.47.2 stable.

## 0.1.4

- Exclude `build/**` from analyzer scope in `analysis_options.yaml`.
- Sync README install caret with current release.

## 0.1.3

- Explain how typed access and widgets reduce repeated `flutter_bloc`
  boilerplate and provider lookup mistakes.
- Rewrite package metadata around those use cases.

## 0.1.2

- Prove GitHub Actions OIDC publish path after Pub.dev Admin enablement.

## 0.1.1

- README: clarify hosted-only install and OIDC publishing notes.

## 0.1.0

- Initial release of type-safe BLoC/Cubit context extensions and widgets.
