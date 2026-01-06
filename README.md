# Germana Medical Center - Appointment Management App

A Flutter application for managing medical appointments at Germana Medical Center with support for Arabic and English languages.

## Features

- 🌐 **Multi-language Support**: Arabic and English with RTL support
- 🎨 **Modern UI**: Clean and intuitive design with Material Design 3
- 📱 **Cross-platform**: Supports both Android and iOS
- 🏗️ **Clean Architecture**: Well-structured codebase following clean architecture principles
- 🔄 **State Management**: Provider for efficient state management
- 🌙 **Theme Support**: Light and dark theme modes

## Project Structure

```
lib/
├── main.dart                 # App entry point
├── app/                      # App-level configuration
│   ├── app.dart             # Main app widget
│   └── providers/           # App-level providers
│       ├── locale_provider.dart
│       └── theme_provider.dart
├── features/                # Feature modules
│   ├── auth/               # Authentication
│   ├── home/               # Home screen
│   ├── profile/            # User profile
│   └── booking/            # Appointment booking
├── shared/                 # Shared components
│   ├── widgets/           # Reusable widgets
│   ├── styles/            # Themes and styling
│   └── utils/             # Utility functions
├── l10n/                  # Localization files
│   ├── app_en.arb        # English translations
│   └── app_ar.arb        # Arabic translations
└── generated/             # Generated files (l10n)
```

## Getting Started

### Prerequisites

- Flutter SDK (3.19.0 or higher)
- Dart SDK (3.3.0 or higher)
- Android Studio / VS Code
- Android SDK / Xcode (for iOS)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd germana_medical_app
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Generate localization files**
   ```bash
   flutter gen-l10n
   ```

4. **Run the app**
   ```bash
   flutter run
   ```

### Development Setup

1. **Enable developer options**
   ```bash
   flutter config --enable-web  # If you want web support
   ```

2. **Check Flutter doctor**
   ```bash
   flutter doctor
   ```

3. **Run tests**
   ```bash
   flutter test
   ```

## Dependencies

### Main Dependencies
- `provider: ^6.1.1` - State management
- `flutter_localizations` - Internationalization
- `intl: ^0.18.0` - Internationalization utilities
- `shared_preferences: ^2.2.2` - Local storage

### Dev Dependencies
- `flutter_test` - Testing framework
- `flutter_lints: ^3.0.0` - Linting rules

## Localization

The app supports Arabic and English languages with proper RTL support for Arabic.

### Adding New Translations

1. Add new keys to `lib/l10n/app_en.arb`
2. Add corresponding translations to `lib/l10n/app_ar.arb`
3. Run `flutter gen-l10n` to generate the localization files
4. Use the translations in your code:
   ```dart
   final l10n = AppLocalizations.of(context)!;
   Text(l10n.yourNewKey)
   ```

## Theming

The app supports both light and dark themes with a medical-focused color scheme:

- **Primary Color**: Medical Green (#2E7D32)
- **Secondary Color**: Medical Blue (#1976D2)
- **Accent Color**: Light Green (#4CAF50)

### Customizing Themes

Edit `lib/shared/styles/app_theme.dart` to modify colors, typography, and component themes.

## State Management

The app uses Provider for state management with the following providers:

- **LocaleProvider**: Manages app language and RTL support
- **ThemeProvider**: Manages light/dark theme preferences

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Code Style

- Follow Flutter/Dart conventions
- Use meaningful variable and function names
- Add comments for complex logic
- Keep functions small and focused
- Use proper error handling

## Testing

Run tests using:
```bash
flutter test
```

For widget tests:
```bash
flutter test test/widget_test.dart
```

## Build for Production

### Android
```bash
flutter build apk --release
# or for app bundle
flutter build appbundle --release
```

### iOS
```bash
flutter build ios --release
```

## Troubleshooting

### Common Issues

1. **Localization not working**
   - Run `flutter gen-l10n`
   - Clean and rebuild: `flutter clean && flutter pub get`

2. **Provider not found**
   - Ensure providers are properly registered in `main.dart`
   - Check widget tree structure

3. **Theme not applying**
   - Verify theme provider is wrapped around MaterialApp
   - Check theme data configuration

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Contact

For support or questions, please contact:
- Email: support@germanamedical.com
- Phone: +XXX-XXX-XXXX

---

**Germana Medical Center** - Your Health, Our Priority
