# 🚀 Entwicklungsumgebung

Komplette Anleitung zum Setup der Entwicklungsumgebung für die LGKA+ Flutter App.

---

## 📋 Voraussetzungen

### System-Anforderungen
- **💻 Betriebssystem**: Windows 10+, macOS 10.14+, oder Linux (Ubuntu 18.04+)
- **💾 Speicherplatz**: Mindestens 3 GB freier Speicher für Flutter SDK + Tools
- **🔧 RAM**: Empfohlen: 8 GB+ (mindestens 4 GB für Emulator)
- **🌐 Internet**: Stabile Verbindung für Downloads und Packages

### Erforderliche Software
- **Git**: Für Versionskontrolle und Repository-Kloning
- **Code Editor**: VS Code (empfohlen) oder Android Studio
- **Terminal**: Command Line Interface deiner Wahl

---

## 🛠️ Flutter SDK Installation

### Automatische Installation (empfohlen)

#### Windows
```bash
# Mit Chocolatey
choco install flutter

# Mit Scoop  
scoop install flutter
```

#### macOS
```bash
# Mit Homebrew
brew install --cask flutter

# Flutter PATH hinzufügen
echo 'export PATH="$PATH:/opt/homebrew/Caskroom/flutter/bin"' >> ~/.zshrc
source ~/.zshrc
```

#### Linux
```bash
# Snap Package
sudo snap install flutter --classic

# Oder manueller Download
wget https://storage.googleapis.com/flutter_infra_release/releases/stable/linux/flutter_linux_3.8.0-stable.tar.xz
tar xf flutter_linux_3.8.0-stable.tar.xz
export PATH="$PATH:`pwd`/flutter/bin"
```

### Manuelle Installation
1. **Download**: [Flutter SDK](https://docs.flutter.dev/get-started/install) für dein OS
2. **Extrahieren**: In einen gewünschten Ordner (z.B. `C:\flutter`, `/opt/flutter`)
3. **PATH**: Flutter `bin` Verzeichnis zur PATH-Variable hinzufügen
4. **Verifizierung**: `flutter --version` im Terminal ausführen

---

## 🔧 Development Tools Setup

### VS Code (Empfohlen)

#### Installation
```bash
# Download von https://code.visualstudio.com/
# Oder via Package Manager:

# Windows (Chocolatey)
choco install vscode

# macOS (Homebrew)
brew install --cask visual-studio-code

# Linux (Snap)
sudo snap install code --classic
```

#### Erforderliche Extensions
```bash
# Flutter & Dart Extensions
code --install-extension Dart-Code.flutter
code --install-extension Dart-Code.dart-code

# Zusätzliche hilfreiche Extensions
code --install-extension GitHub.vscode-pull-request-github
code --install-extension ms-vscode.vscode-json
code --install-extension streetsidesoftware.code-spell-checker
```

#### VS Code Settings
```json
// .vscode/settings.json
{
  "dart.flutterSdkPath": "/opt/flutter",
  "dart.checkForSdkUpdates": false,
  "dart.debugExternalPackageLibraries": true,
  "dart.debugSdkLibraries": false,
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll": true
  }
}
```

### Android Studio (Alternative)

#### Installation
1. **Download**: [Android Studio](https://developer.android.com/studio)
2. **Installation**: Standard-Installation mit Android SDK
3. **Flutter Plugin**: `File` → `Settings` → `Plugins` → "Flutter" installieren
4. **Dart Plugin**: Wird automatisch mit Flutter installiert

---

## 📱 Platform-spezifisches Setup

### Android Development

#### Android SDK Installation
```bash
# Prüfe installierte SDKs
flutter doctor

# Falls Android SDK fehlt:
# 1. Android Studio öffnen
# 2. SDK Manager öffnen (Tools → SDK Manager)  
# 3. Android SDK Command-line Tools installieren
# 4. Android SDK Build-Tools (neueste Version)
# 5. Android SDK Platform (API 34+)
```

#### Android Emulator Setup
```bash
# Emulator über Android Studio erstellen
# 1. AVD Manager öffnen (Tools → AVD Manager)
# 2. "Create Virtual Device"
# 3. Pixel 7 oder ähnliches moderne Gerät wählen
# 4. API Level 34 (Android 14) oder höher
# 5. Emulator starten

# Emulator-Status prüfen
flutter devices
```

#### USB Debugging (für physische Geräte)
1. **Entwickleroptionen aktivieren**: `Einstellungen` → `Über das Telefon` → 7x auf "Build-Nummer" tippen
2. **USB-Debugging**: `Einstellungen` → `Entwickleroptionen` → "USB-Debugging" aktivieren
3. **Gerät verbinden**: USB-Kabel anschließen und "Debugging erlauben"

### iOS Development (nur macOS)

#### Xcode Installation
```bash
# Xcode über App Store installieren
# Oder via Command Line Tools:
xcode-select --install

# Xcode-Lizenz akzeptieren
sudo xcodebuild -license accept
```

#### iOS Simulator
```bash
# Simulator öffnen
open -a Simulator

# Verfügbare Simulatoren anzeigen
xcrun simctl list devices

# Spezifischen Simulator starten
xcrun simctl boot "iPhone 15 Pro"
```

#### CocoaPods Installation
```bash
# CocoaPods installieren (für iOS Dependencies)
sudo gem install cocoapods

# Pods Setup
cd ios && pod install
```

---

## 📂 Projekt-Setup

### Repository klonen
```bash
# LGKA+ Repository klonen
git clone https://github.com/luka-loehr/LGKA.git
cd LGKA

# Oder via SSH (wenn SSH-Key konfiguriert)
git clone git@github.com:luka-loehr/LGKA.git
```

### Dependencies installieren
```bash
# Flutter Dependencies
flutter pub get

# iOS Dependencies (nur macOS)
cd ios && pod install && cd ..

# Verify Installation
flutter doctor -v
```

### Environment Setup
```bash
# .env Datei erstellen (falls erforderlich)
cp .env.example .env

# App Icons generieren
dart run flutter_launcher_icons

# Generated Files erstellen
flutter packages pub run build_runner build
```

---

## ⚙️ IDE-Konfiguration

### VS Code Launch Configuration
```json
// .vscode/launch.json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug Android",
      "request": "launch",
      "type": "dart",
      "deviceId": "android",
      "args": ["--flavor", "dev"]
    },
    {
      "name": "Debug iOS",
      "request": "launch", 
      "type": "dart",
      "deviceId": "ios",
      "args": ["--flavor", "dev"]
    },
    {
      "name": "Profile Mode",
      "request": "launch",
      "type": "dart",
      "flutterMode": "profile"
    }
  ]
}
```

### Code-Formatierung
```yaml
# analysis_options.yaml (bereits konfiguriert)
include: package:flutter_lints/flutter.yaml

analyzer:
  exclude:
    - "**/*.g.dart"
    - "**/*.freezed.dart"

linter:
  rules:
    prefer_const_constructors: true
    avoid_unnecessary_containers: true
    prefer_const_literals_to_create_immutables: true
```

---

## 🧪 Testing Setup

### Test Dependencies
```yaml
# pubspec.yaml - dev_dependencies bereits konfiguriert
dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^6.0.0
  integration_test:
    sdk: flutter
```

### Test Ausführung
```bash
# Unit Tests
flutter test

# Widget Tests  
flutter test test/widget/

# Integration Tests
flutter test integration_test/

# Test Coverage
flutter test --coverage
```

### Test Configuration
```bash
# Test-spezifische Dart-Dateien erstellen
mkdir -p test/{unit,widget,integration}

# Mock-Data Setup
mkdir test/fixtures
```

---

## 🔧 Build-Tools Konfiguration

### Gradle Optimierung (Android)
```properties
# android/gradle.properties
org.gradle.jvmargs=-Xmx4g -XX:MaxPermSize=512m -XX:+UseG1GC
org.gradle.parallel=true
org.gradle.caching=true
org.gradle.daemon=true
android.useAndroidX=true
android.enableJetifier=true
```

### Xcode Optimierung (iOS)
```bash
# Build-Zeit reduzieren
export COCOAPODS_DISABLE_STATS=true

# Derived Data löschen (bei Problemen)
rm -rf ~/Library/Developer/Xcode/DerivedData/*
```

---

## 🚀 Development Workflow

### [Hot Reload Entwicklung][[memory:8383271153115612221]]
```bash
# App im Debug-Modus starten
flutter run

# Hot Reload: r drücken
# Hot Restart: R drücken  
# Quit: q drücken

# Spezifisches Gerät wählen
flutter run -d <device-id>
```

### Build Commands
```bash
# Debug Build (Development)
flutter build apk --debug

# Release Build (Production)
flutter build apk --release --target-platform=android-arm64

# App Bundle (Google Play Store)
flutter build appbundle --release
```

### [Standard Development Workflow][[memory:7447094467976032147]]
```bash
# 1. Code-Änderungen vornehmen
# 2. Änderungen committen
git add .
git commit -m "Feature: Add new PDF cache mechanism"

# 3. Push zu GitHub
git push origin main

# 4. ARM64 APK bauen (schneller für moderne Geräte)
flutter build apk --release --target-platform=android-arm64

# 5. APK installieren/aktualisieren
adb install -r build/app/outputs/flutter-apk/app-arm64-v8a-release.apk
```

---

## 🔍 Debugging Tools

### Flutter Inspector
```bash
# Flutter Inspector in VS Code
# 1. App in Debug-Modus starten
# 2. Command Palette: "Flutter: Open DevTools"
# 3. Widget Inspector, Performance, Memory Tabs

# Command Line DevTools
flutter pub global activate devtools
flutter pub global run devtools
```

### Performance Profiling
```bash
# Performance Overlay aktivieren
flutter run --profile

# Memory-Probleme debuggen
flutter run --enable-checking
```

### Logging & Debugging
```dart
// Debug-Logging in der App
import 'dart:developer' as developer;

developer.log('PDF download started', name: 'PDF_SERVICE');

// Conditional Debugging
import 'package:flutter/foundation.dart';

if (kDebugMode) {
  print('Debug info: Cache status = $status');
}
```

---

## 🔧 Troubleshooting

### Häufige Probleme

#### Flutter Doctor Issues
```bash
# Flutter Doctor ausführen
flutter doctor -v

# Häufige Fixes:
flutter clean && flutter pub get
flutter doctor --android-licenses  # Android-Lizenzen akzeptieren
```

#### Android Build Errors
```bash
# Gradle Wrapper aktualisieren
cd android && ./gradlew wrapper --gradle-version=8.0

# Cache leeren
flutter clean
cd android && ./gradlew clean

# Rebuild
flutter build apk
```

#### iOS Build Errors (macOS)
```bash
# CocoaPods neu installieren
cd ios
rm -rf Pods Podfile.lock
pod install --repo-update

# Xcode Cache leeren
rm -rf ~/Library/Developer/Xcode/DerivedData/*
```

#### Emulator/Simulator Issues
```bash
# Android Emulator neustarten
adb devices
adb kill-server
adb start-server

# iOS Simulator reset
xcrun simctl erase all
```

### Performance-Optimierung

#### Build Performance
```bash
# Gradle Daemon nutzen
export GRADLE_OPTS="-Dorg.gradle.daemon=true"

# Parallele Builds aktivieren
export GRADLE_OPTS="$GRADLE_OPTS -Dorg.gradle.parallel=true"
```

#### Development Speed
```bash
# Incremental Builds nutzen
flutter run --hot

# Nur Debug-Builds für Entwicklung
flutter run --debug

# Background-Builds vermeiden
flutter run --no-hot-reload (wenn nötig)
```

---

## 📚 Weiterführende Ressourcen

### Offizielle Dokumentation
- **[Flutter Docs](https://docs.flutter.dev/)** – Offizielle Flutter-Dokumentation
- **[Dart Language Tour](https://dart.dev/guides/language/language-tour)** – Dart-Sprach-Features
- **[Riverpod Docs](https://riverpod.dev/)** – State Management Dokumentation

### Development Tools
- **[Flutter DevTools](https://docs.flutter.dev/development/tools/devtools/overview)** – Performance & Debug Tools
- **[VS Code Flutter](https://docs.flutter.dev/development/tools/vs-code)** – VS Code Integration
- **[Android Studio Flutter](https://docs.flutter.dev/development/tools/android-studio)** – Android Studio Setup

### Community Resources
- **[Flutter Community](https://github.com/fluttercommunity)** – Community Packages
- **[Pub.dev](https://pub.dev/)** – Dart Package Repository
- **[Flutter Samples](https://github.com/flutter/samples)** – Offizielle Code-Beispiele

---

## 📧 Entwickler-Support

Bei Problemen mit der Entwicklungsumgebung:

- **[🐛 Issue erstellen](https://github.com/luka-loehr/LGKA/issues/new)** – Technische Probleme melden
- **[💬 Discussion](https://github.com/luka-loehr/LGKA/discussions)** – Entwicklungs-Fragen stellen
- **[📧 E-Mail](mailto:luka.loehr@lgka.de)** – Direkter Entwickler-Kontakt

---

**Bereit zum Entwickeln?** Nach dem Setup lies die [Architektur](Architektur)-Seite um die Codebase zu verstehen!