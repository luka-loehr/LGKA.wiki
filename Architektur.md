# 🏗️ Architektur

Technische Architektur und Design-Patterns der LGKA+ Flutter App.

---

## 🎯 Architektur-Überblick

### Design-Prinzipien
- **🧩 Modulare Architektur**: Klare Trennung von Verantwortlichkeiten
- **📱 Platform-Agnostic**: Geteilter Code zwischen Android und iOS
- **🔄 Reactive Programming**: Zustandsbasierte UI mit Riverpod
- **💾 Offline-First**: Funktionalität auch ohne Internetverbindung
- **⚡ Performance-First**: Optimiert für schnelle Ladezeiten

### Technology Stack
```
┌─────────────────┐
│   UI Layer      │ ← Material Design 3, Custom Themes
├─────────────────┤
│ Presentation    │ ← Riverpod, go_router, Screens
├─────────────────┤
│ Business Logic  │ ← Services, Providers, Use Cases
├─────────────────┤
│ Data Layer      │ ← Repository Pattern, Local Storage
├─────────────────┤
│ Platform        │ ← Android (Kotlin), iOS (Swift)
└─────────────────┘
```

---

## 📁 Projektstruktur

### lib/ Directory
```
lib/
├── 🖥️  screens/              # UI Screens (6 Hauptscreens)
│   ├── welcome_screen.dart    # Willkommen für neue Nutzer
│   ├── auth_screen.dart       # Sichere Authentifizierung
│   ├── home_screen.dart       # Hauptbereich mit PDF-Liste
│   ├── pdf_viewer_screen.dart # Integrierte PDF-Anzeige
│   ├── settings_screen.dart   # App-Konfiguration
│   └── legal_screen.dart      # Datenschutz & Impressum
│
├── 🔧  services/              # Geschäftslogik Services
│   ├── file_opener_service.dart  # PDF externe Apps
│   └── review_service.dart       # In-App-Review Management
│
├── 📊  providers/             # Riverpod State Management
│   ├── app_providers.dart     # Zentrale Provider-Konfiguration
│   └── haptic_service.dart    # Haptisches Feedback
│
├── 🧭  navigation/            # Routing & Navigation
│   └── app_router.dart        # go_router Konfiguration
│
├── 💾  data/                  # Daten & Repository
│   ├── pdf_repository.dart    # PDF-Download & Cache-Management
│   └── preferences_manager.dart # SharedPreferences Wrapper
│
├── 🎨  theme/                 # UI Design System
│   └── app_theme.dart         # Material Design 3 Theme
│
└── main.dart                  # App Entry Point
```

### Platform-spezifische Struktur
```
android/                      # Android-spezifische Konfiguration
├── app/
│   ├── build.gradle.kts      # Build-Konfiguration
│   └── src/main/
│       ├── kotlin/           # Kotlin Platform Code
│       ├── res/              # Android Ressourcen
│       └── AndroidManifest.xml
└── gradle.properties         # Optimierungen (R8, ProGuard)

ios/                          # iOS-spezifische Konfiguration  
├── Runner/
│   ├── app_config.xcconfig   # Zentralisierte iOS-Konfiguration
│   ├── Info.plist           # iOS App-Metadata
│   └── Assets.xcassets/     # iOS Icons & Launch Images
└── README_APP_CONFIG.md      # iOS-Konfigurationsdokumentation
```

---

## 🎨 UI Architecture

### Material Design 3 Implementation
```dart
// theme/app_theme.dart
class AppTheme {
  static ThemeData get darkTheme => ThemeData(
    useMaterial3: true,
    brightness: Brightness.dark,
    colorScheme: _darkColorScheme,
    // Konsistentes Dark Theme für alle Komponenten
  );
}
```

### Screen-basierte Architektur
```dart
// Jeder Screen ist ein StatelessWidget mit Riverpod Consumer
class HomeScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final pdfState = ref.watch(pdfRepositoryProvider);
    // Reactive UI basierend auf Provider State
  }
}
```

### Adaptive UI Components
- **📱 Responsive Design**: Automatische Anpassung an verschiedene Bildschirmgrößen
- **🎭 Adaptive Icons**: Runde/quadratische Icons je nach Android-Version
- **⌨️ Keyboard-aware**: Intelligente Layout-Anpassung bei Keyboard-Anzeige
- **🌙 Dark Theme**: Konsistente dunkle Oberfläche für alle Komponenten

---

## 🔄 State Management

### Riverpod Architecture
```dart
// providers/app_providers.dart
@riverpod
class PdfRepository extends _$PdfRepository {
  @override
  Future<PdfState> build() async {
    // Async State Management für PDF-Downloads
  }
  
  Future<void> downloadPdf(DateTime date) async {
    // Business Logic für PDF-Downloads
  }
}
```

### Provider Hierarchie
```
AppProviders (Root)
├── PdfRepositoryProvider        # PDF-Download & Cache
├── PreferencesManagerProvider   # App-Einstellungen
├── HapticServiceProvider       # Vibration & Feedback
├── FileOpenerServiceProvider   # Externe App-Integration
└── ReviewServiceProvider       # In-App-Review System
```

### State Flow
```
UI Event → Provider Method → Business Logic → API/Storage → State Update → UI Rebuild
```

---

## 💾 Data Architecture

### Repository Pattern
```dart
// data/pdf_repository.dart
class PdfRepository {
  // Zentrale Datenquelle für alle PDF-Operationen
  Future<File?> downloadPdf(DateTime date) async {
    // 1. Check Local Cache
    // 2. Download from Server
    // 3. Store in Cache
    // 4. Return File
  }
  
  Map<String, String> extractMetadata(Uint8List pdfBytes) {
    // PDF-Metadaten-Extraktion (Datum, Uhrzeit)
  }
}
```

### Caching-Strategie
```
Local Cache Structure:
/app_documents/
├── montag.pdf      # Wochentagsbasierte Speicherung
├── dienstag.pdf    # Vermeidet Duplikate
├── mittwoch.pdf    # Intelligentes Cache-Management
├── ...
└── metadata.json   # Cache-Metadaten für Updates
```

### Data Flow
```
Server API ← HTTP Client ← Repository ← Provider ← UI
     ↓              ↓           ↓         ↓       ↓
Local Cache → File System → SharedPrefs → State → Screen
```

---

## 🧭 Navigation Architecture

### go_router Implementation
```dart
// navigation/app_router.dart
final appRouter = GoRouter(
  initialLocation: '/welcome',
  routes: [
    GoRoute(path: '/welcome', builder: (_, __) => WelcomeScreen()),
    GoRoute(path: '/auth', builder: (_, __) => AuthScreen()),
    GoRoute(path: '/home', builder: (_, __) => HomeScreen()),
    // Deklarative Route-Definitionen
  ],
);
```

### Navigation Flow
```
Welcome → Auth → Home ⟷ PDF Viewer
    ↓       ↓      ↓         ↓
   Skip   Login  Settings  External Apps
                    ↓
                 Legal Info
```

### Route Management
- **📱 Deep Linking**: Unterstützung für externe App-Links
- **🔄 Route Guards**: Authentifizierung-basierte Navigation
- **🎨 Transitions**: Flüssige Animationen zwischen Screens
- **📊 State Preservation**: Erhält UI-Zustand bei Navigation

---

## 🔧 Services Architecture

### Service Layer Design
```dart
// services/file_opener_service.dart
class FileOpenerService {
  static Future<void> openPdfExternally(File pdfFile) async {
    // Plattform-spezifische PDF-Öffnung
    await OpenFilex.open(pdfFile.path);
  }
  
  static Future<void> sharePdf(File pdfFile) async {
    // PDF-Sharing über System-Share-Sheet
    await Share.shareXFiles([XFile(pdfFile.path)]);
  }
}
```

### Service Kategorien
1. **📄 File Services**: PDF-Öffnung, Sharing, Cache-Management
2. **📳 Haptic Services**: Vibrations-Feedback und haptische Interaktionen  
3. **⭐ Review Services**: In-App-Review Timing und Management
4. **🔐 Security Services**: Verschlüsselung und sichere Speicherung

---

## 📱 Platform Integration

### Android-spezifisch
```kotlin
// android/app/src/main/kotlin/MainActivity.kt
class MainActivity: FlutterActivity() {
    // Native Android-Integration für:
    // - App Shortcuts
    // - Adaptive Icons
    // - Edge-to-Edge Display
}
```

### iOS-spezifisch
```swift
// ios/Runner/AppDelegate.swift
@UIApplicationMain
class AppDelegate: FlutterAppDelegate {
    // Native iOS-Integration für:
    // - App Icons
    // - Launch Screens
    // - System-Integration
}
```

### Centralized Configuration
```yaml
# app_config/app_config.yaml
app_name: "LGKA+"
package_name: "com.lgka"
version_name: "2.0.1"
version_code: "28"
```

---

## ⚡ Performance Optimierungen

### Build-Zeit Optimierungen
- **R8 Full Mode**: Dead-Code-Eliminierung aktiviert
- **Resource Shrinking**: Entfernt ungenutzte Ressourcen automatisch
- **Icon Tree-Shaking**: Reduziert Schriftarten um 99%+
- **ProGuard**: Minifizierung und Obfuskation

### Runtime Optimierungen
```dart
// Background PDF Processing
await compute(processPdfInBackground, pdfBytes);

// Intelligent Caching mit Wochentagsnamen
final fileName = getWeekdayFileName(date); // "montag.pdf"

// Connection Pooling für HTTP Requests
final client = http.Client(); // Wiederverwendbare Verbindungen
```

### Memory Management
- **💾 Lazy Loading**: PDFs werden nur bei Bedarf geladen
- **🔄 Cache Limits**: Automatische Cache-Größenbegrenzung
- **🗑️ Garbage Collection**: Explizite Ressourcen-Freigabe

---

## 🔒 Security Architecture

### Data Protection
```dart
// Sichere lokale Speicherung
final prefs = await SharedPreferences.getInstance();
await prefs.setString('credentials', encryptedData);

// Keine Cloud-Synchronisation
// Alle Daten bleiben lokal auf dem Gerät
```

### Network Security
- **🛡️ Certificate Pinning**: Schutz vor Man-in-the-Middle-Attacken
- **🔐 HTTPS Only**: Verschlüsselte Verbindungen obligatorisch
- **📡 Request Validation**: Server-Response-Validierung

### Privacy by Design
- **🚫 Zero-Tracking**: Keine Analytics oder Telemetrie
- **💾 Local-Only**: Daten verlassen niemals das Gerät
- **🔐 Encryption**: Sensible Daten werden verschlüsselt gespeichert

---

## 🧪 Testing Architecture

### Test-Struktur
```
test/
├── unit/                 # Unit Tests für Services & Providers
├── widget/              # Widget Tests für UI-Komponenten
├── integration/         # Integration Tests für User Flows
└── golden/              # Visual Regression Tests
```

### Testing-Patterns
```dart
// Widget Testing mit Riverpod
testWidgets('HomeScreen displays PDF list', (tester) async {
  await tester.pumpWidget(
    ProviderScope(
      overrides: [
        pdfRepositoryProvider.overrideWith(MockPdfRepository.new),
      ],
      child: MaterialApp(home: HomeScreen()),
    ),
  );
});
```

---

## 📈 Monitoring & Debug

### Debug-Features
- **📊 Provider Inspector**: Riverpod DevTools Integration
- **🔍 Network Inspector**: HTTP-Request-Logging
- **📱 Performance Overlay**: Flutter Performance Monitoring
- **🐛 Error Tracking**: Lokale Crash-Reports (keine externe Services)

### Development Tools
```dart
// Debug-only Features
if (kDebugMode) {
  print('PDF Cache Status: ${cacheManager.status}');
  showPerformanceOverlay: true;
}
```

---

## 🚀 Deployment Architecture

### Build Variants
```bash
# Development Builds
flutter build apk --debug --target-platform=android-arm64

# Production Builds  
flutter build appbundle --release --obfuscate --split-debug-info=./debug-symbols/
```

### CI/CD Pipeline
```yaml
# GitHub Actions Workflow (Beispiel)
- name: Build APK
  run: flutter build apk --release --target-platform=android-arm64
  
- name: Sign APK
  run: jarsigner -keystore key.keystore app-release.apk lgka
```

### Release Management
- **📦 Automated Builds**: GitHub Actions für konsistente Builds
- **🔐 Code Signing**: [Sichere Signatur mit Production Keystore][[memory:5343019884460989170]]
- **📋 Release Notes**: [Strukturierte deutsche Release Notes][[memory:1374240081171209366]]

---

## 🔧 Configuration Management

### Centralized Config System
```yaml
# app_config/app_config.yaml - Single Source of Truth
app_name: "LGKA+"
package_name: "com.lgka"
version_name: "2.0.1"
version_code: "28"
app_icon_path: "assets/images/app-icons/app-logo.png"
```

### Platform Sync
```bash
# Automatische Synchronisation zwischen Plattformen
./scripts/update_app_config.sh
# ↓
# Updates: pubspec.yaml, AndroidManifest.xml, Info.plist, Icons
```

---

Diese Architektur ermöglicht eine skalierbare, wartbare und performante Flutter-App mit klarer Trennung der Verantwortlichkeiten und optimaler User Experience.