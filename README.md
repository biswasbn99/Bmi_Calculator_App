<h1 align="center">⚖️ BMI Calculator App</h1>

<p align="center">
  <strong>A modern, responsive, and beautifully animated Body Mass Index (BMI) health assessment application built with Flutter & Dart.</strong>
</p>

<p align="center">
  <a href="https://flutter.dev"><img src="https://img.shields.io/badge/Flutter-3.x-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" /></a>
  <a href="https://dart.dev"><img src="https://img.shields.io/badge/Dart-3.12+-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-success?style=for-the-badge" alt="License" /></a>
  <a href="https://github.com/biswasbn99/Bmi_Calculator_App/releases/tag/v1.0.0"><img src="https://img.shields.io/badge/Version-1.0.0-blue?style=for-the-badge" alt="Version" /></a>
  <a href="https://github.com/biswasbn99/Bmi_Calculator_App/releases/download/v1.0.0/BMICalculator-v1.0.0.apk"><img src="https://img.shields.io/badge/Download-APK-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Download APK" /></a>
  <a href="https://github.com/biswasbn99/Bmi_Calculator_App"><img src="https://img.shields.io/badge/Platform-Android%20%7C%20iOS%20%7C%20Web%20%7C%20Desktop-purple?style=for-the-badge" alt="Platforms" /></a>
</p>

---

## 📖 About This Project

**BMI Calculator App** is a modern health utility built with Flutter and Dart that calculates Body Mass Index (BMI) using metric inputs (`cm` and `kg`). It delivers immediate visual health assessments through an animated radial gauge, color-coded WHO category classifications, and an in-app reference table.

---

## 📑 Table of Contents

- [Executive Project Overview](#-executive-project-overview)
- [The Problem & The Solution](#-the-problem--the-solution)
- [Visual UI Showcase](#-visual-ui-showcase)
- [Features Explained](#-features-explained)
- [Folder & File Architecture](#-folder--file-architecture)
- [Technology Stack, Packages & APIs](#-technology-stack-packages--apis)
- [Download APK](#-download-apk)
- [Installation & Local Setup Guide](#-installation--local-setup-guide)
- [Roadmap & Future Iterations](#️-roadmap--future-iterations)
- [Contributing](#-contributing)
- [License & Authors](#-license--authors)

---

## 🚀 Executive Project Overview

Health awareness begins with accessible, understandable biometric feedback. Body Mass Index (BMI) is widely used by healthcare professionals worldwide as an initial screening metric for body composition and related health risk factors.

The **BMI Calculator App** is engineered around three core principles:
- **Accuracy:** Implements the clinical Quetelet index formula for metric BMI computation.
- **Visual Clarity:** Replaces plain numeric outputs with an animated, multi-segment radial gauge needle that points directly to the user's risk level.
- **Frictionless Usability:** Provides real-time input validation, clear error feedback, one-tap reset, and clean Material 3 card layouts.

### Application Scope & Capabilities

| Capability | Description |
| :--- | :--- |
| **Form Input Validation** | Safeguards calculations by rejecting empty, non-numeric, zero, and negative values. |
| **Metric BMI Processing** | Computes standardized Body Mass Index from height (`cm`) and weight (`kg`). |
| **Animated Radial Visualization** | Smoothly animates an elastic gauge needle across a `10`–`40` BMI scale. |
| **Dynamic Semantic Theming** | Applies color-coded status indicators (`Blue`, `Green`, `Orange`, `Red`) by health risk. |
| **Built-in Reference Guide** | Displays standard WHO BMI category ranges directly on the main screen. |
| **One-Tap State Reset** | Clears input fields and resets the result card and gauge cleanly. |

---

## 💡 The Problem & The Solution

| The Problem | The Solution |
| :--- | :--- |
| ❌ **Numbers without medical context:** Users see a raw value like `27.8` without knowing what it means. | ✅ **Instant contextual feedback:** Displays a color-coded WHO classification badge alongside the score. |
| ❌ **Static, unengaging presentation:** Plain text results fail to show proximity to healthy boundaries. | ✅ **Animated radial gauge:** An elastic needle visually maps the score across four colored risk zones. |
| ❌ **External chart lookups required:** Users have to leave the app to check BMI category ranges. | ✅ **In-app reference matrix:** Embeds a clean WHO category legend directly below the calculator. |
| ❌ **Crash-prone or cryptic inputs:** Missing validation leads to runtime errors or invalid outputs. | ✅ **Defensive form validation:** Enforces numeric keyboards and validates every input before calculation. |

---

## 📱 Visual UI Showcase

<table>
  <tr>
    <th width="33%" align="center">1. Splash Screen</th>
    <th width="33%" align="center">2. BMI Calculator Screen</th>
    <th width="33%" align="center">3. BMI Result Screen</th>
  </tr>
  <tr>
    <td width="33%" align="center">
      <img src="screenshots/splash_screen.jpeg" width="240" height="533" alt="Splash Screen" />
    </td>
    <td width="33%" align="center">
      <img src="screenshots/BMI_Calculator_Screen.jpeg" width="240" height="533" alt="BMI Calculator Screen" />
    </td>
    <td width="33%" align="center">
      <img src="screenshots/BMI_result_screen.jpeg" width="240" height="533" alt="BMI Result Screen" />
    </td>
  </tr>
  <tr>
    <td width="33%" align="center">
      <strong>Launch & Brand Experience</strong><br/>
      Smooth fade & scale transitions with a loading indicator.
    </td>
    <td width="33%" align="center">
      <strong>Data Entry & Reference</strong><br/>
      Structured inputs with units, validation, and reference table.
    </td>
    <td width="33%" align="center">
      <strong>Visual Result & Gauge</strong><br/>
      BMI score, category badge, and animated radial needle gauge.
    </td>
  </tr>
</table>

---

## ✨ Features Explained

### 1. Animated Splash Screen
- **Implementation:** Uses `SingleTickerProviderStateMixin` with an `AnimationController` configured for `1200ms`.
- **Animation:** Combines `FadeTransition` and `ScaleTransition` (`Tween(begin: 0.8, end: 1.0)` with `Curves.easeIn`).
- **Navigation:** Displays the branded icon, title, subtitle (*"Know you body, know your health"*), and a `CircularProgressIndicator` before navigating to `BmiCalculatorScreen` after 3 seconds.

### 2. Form Validation & Input Sanitization
- **Modular Inputs:** Encapsulated inside `InputCard` using reusable `_NumericField` widgets.
- **Numeric Keyboard:** Enforces `TextInputType.number` for fast mobile data entry.
- **Validation Rules:** Rejects empty fields, non-numeric text, zero, and negative values with clear inline error messages.

### 3. Metric BMI Computation Engine
- Converts height from centimeters (`cm`) to meters (`m`):
  $$\text{Height (m)} = \frac{\text{Height (cm)}}{100}$$
- Computes BMI using the Quetelet index formula:
  $$\text{BMI} = \frac{\text{Weight (kg)}}{[\text{Height (m)}]^2}$$
- Formats the final score to one decimal place (`toStringAsFixed(1)`).

### 4. Animated Radial Gauge Indicator
- **Package:** Powered by `gauge_indicator` (`AnimatedRadialGauge`).
- **Physics:** Animates the needle pointer with `Curves.elasticOut` over `800ms`, clamped between `10` and `40`.
- **Color Zones:**
  - `10.0 – 18.5`: **Underweight** (`#42A5F5` Blue)
  - `18.5 – 25.0`: **Normal weight** (`#66BB6A` Green)
  - `25.0 – 30.0`: **Overweight** (`#FFA726` Orange)
  - `30.0 – 40.0`: **Obese** (`#EF5350` Red)

### 5. In-App Reference Matrix
- `BmiReferenceTable` displays all four WHO BMI categories with matching color markers for instant visual correlation.

### 6. One-Tap Reset
- A dedicated **Reset** button clears both `TextEditingController` instances and resets `_bmi`, `_category`, and `_categoryColor` back to their initial state.

---

## 📂 Folder & File Architecture

The project follows a clean separation between core design tokens and the UI presentation layer:

```text
bmi_calculator_app/
├── android/                             # Android native configuration & build files
├── ios/                                 # iOS native configuration & build files
├── web/                                 # Web entry points & icons
├── windows/                             # Windows desktop configuration
├── macos/                               # macOS desktop configuration
├── linux/                               # Linux desktop configuration
├── screenshots/                         # UI showcase captures
│   ├── splash_screen.jpeg               # Animated splash screen
│   ├── BMI_Calculator_Screen.jpeg       # Input form & reference table
│   └── BMI_result_screen.jpeg           # Result card & radial gauge
├── lib/                                 # Application source code
│   ├── core/                            # Core constants & theme tokens
│   │   └── app_colors.dart              # Semantic colors & category palettes
│   ├── presentation/                    # Presentation layer (Screens & Widgets)
│   │   ├── screens/                     # Top-level screen widgets
│   │   │   ├── splash_screen.dart           # Animated splash screen
│   │   │   └── bmi_calculator_screen.dart   # Main calculator screen & state logic
│   │   └── widgets/                     # Reusable UI components
│   │       ├── input_card.dart              # Height & weight inputs + validators
│   │       ├── result_card.dart             # BMI score, badge & radial gauge
│   │       └── bmi_reference_table.dart     # WHO category reference table
│   ├── bmi_calculator_app.dart          # Root MaterialApp & theme setup
│   └── main.dart                        # Application entry point
├── test/                                # Automated tests
│   └── widget_test.dart                 # Widget test suite
├── pubspec.yaml                         # Dependencies & project metadata
├── analysis_options.yaml                # Dart & Flutter lint rules
├── LICENSE                              # MIT License
└── README.md                            # Project documentation
```

---

## ⚙️ Technology Stack, Packages & APIs

### Technologies & Tools Summary

| Category | Technology / Tool | Purpose in Project |
| :--- | :--- | :--- |
| **Core Framework** | [Flutter SDK](https://flutter.dev/) (v3.x / SDK `^3.12.2`) | Cross-platform UI development for Android, iOS, Web & Desktop |
| **Language** | [Dart](https://dart.dev/) | Strongly-typed language utilizing Dart 3 Records & Pattern Matching |
| **UI Components** | [gauge_indicator](https://pub.dev/packages/gauge_indicator) | Animated radial gauge with needle pointer and multi-zone arcs |
| **Iconography** | [cupertino_icons](https://pub.dev/packages/cupertino_icons) & Material Icons | Cross-platform vector icons |
| **Design System** | Material Design 3 | Card elevations, typography, rounded borders, and color seeding |
| **Code Quality** | [flutter_lints](https://pub.dev/packages/flutter_lints) (`^6.0.0`) | Static analysis and Dart/Flutter best-practice enforcement |
| **Version Control** | Git & [GitHub](https://github.com/biswasbn99/Bmi_Calculator_App) | Source control, releases, and repository hosting |
| **IDEs / Editors** | VS Code & Android Studio | Development, debugging, and emulator testing |

### Dart 3 Records Highlight
Category classification returns a strongly-typed `(String, Color)` record:

```dart
(String, Color) _classify(double bmi) {
  if (bmi < 18.5) return ('Underweight', AppColors.underweight);
  if (bmi < 25) return ('Normal weight', AppColors.normal);
  if (bmi < 30) return ('Overweight', AppColors.overweight);
  return ('Obese', AppColors.obese);
}
```

### Packages Used
- **[`gauge_indicator`](https://pub.dev/packages/gauge_indicator):** Renders `AnimatedRadialGauge` with `GaugeAxis`, `GaugePointer.needle`, and `GaugeZone` segments.
- **[`cupertino_icons`](https://pub.dev/packages/cupertino_icons):** Provides iOS-style icon assets.
- **[`flutter_lints`](https://pub.dev/packages/flutter_lints):** Enforces recommended Flutter lint rules.

---

## 📥 Download APK

Try the app directly on your Android device without building from source:

<p>
  <a href="https://github.com/biswasbn99/Bmi_Calculator_App/releases/download/v1.0.0/BMICalculator-v1.0.0.apk">
    <img src="https://img.shields.io/badge/Download_APK-BMICalculator--v1.0.0.apk-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Download BMICalculator-v1.0.0.apk" />
  </a>
</p>

- **Direct APK Download (`BMICalculator-v1.0.0.apk`):** [https://github.com/biswasbn99/Bmi_Calculator_App/releases/download/v1.0.0/BMICalculator-v1.0.0.apk](https://github.com/biswasbn99/Bmi_Calculator_App/releases/download/v1.0.0/BMICalculator-v1.0.0.apk)
- **GitHub Release Page (`v1.0.0`):** [https://github.com/biswasbn99/Bmi_Calculator_App/releases/tag/v1.0.0](https://github.com/biswasbn99/Bmi_Calculator_App/releases/tag/v1.0.0)

| Release | File | Architecture | Size | Release Page |
| :--- | :--- | :--- | :--- | :--- |
| **v1.0.0** | `BMICalculator-v1.0.0.apk` | `arm64` | ~15.7 MB | [View Release v1.0.0](https://github.com/biswasbn99/Bmi_Calculator_App/releases/tag/v1.0.0) |

### Quick Install on Android
1. Download [`BMICalculator-v1.0.0.apk`](https://github.com/biswasbn99/Bmi_Calculator_App/releases/download/v1.0.0/BMICalculator-v1.0.0.apk) on your Android device.
2. Enable **Install from unknown sources** if prompted.
3. Open `BMICalculator-v1.0.0.apk` and tap **Install**.

---

## 🚀 Installation & Local Setup Guide

Follow these steps to clone and run the project locally:

### 1. Prerequisites
Ensure the following tools are installed on your machine:
- [Flutter SDK](https://docs.flutter.dev/get-started/install) (`>= 3.12.2`)
- [Dart SDK](https://dart.dev/get-dart)
- [Git](https://git-scm.com/)
- Android Studio or VS Code with Flutter/Dart extensions
- An active Android emulator, iOS simulator, or physical device

Verify your environment:
```bash
flutter doctor
```

### 2. Clone the Repository
```bash
git clone https://github.com/biswasbn99/Bmi_Calculator_App.git
cd Bmi_Calculator_App
```

### 3. Install Dependencies
```bash
flutter pub get
```

### 4. Check Connected Devices
```bash
flutter devices
```

### 5. Run the Application
```bash
flutter run
```

---

## 🗺️ Roadmap & Future Iterations

- [ ] **Dual Measurement System:** Toggle between Metric (`cm`, `kg`) and Imperial (`ft/in`, `lbs`) units.
- [ ] **Calculation History & Persistence:** Save past BMI entries with timestamps using Hive or SharedPreferences.
- [ ] **Visual Progress Charts:** Track BMI and weight trends over time with interactive line charts.
- [ ] **Advanced Health Metrics:** Add Basal Metabolic Rate (BMR) and Ideal Body Weight (IBW) calculations.
- [ ] **Dark Mode Support:** Full dynamic dark theme aligned with system brightness settings.
- [ ] **PDF & Social Sharing:** Export health assessment summaries as PDFs or shareable cards.

---

## 🤝 Contributing

Contributions are always welcome and appreciated!

1. **Fork the Repository**
2. **Create a Feature Branch:**
   ```bash
   git checkout -b feature/YourFeatureName
   ```
3. **Commit your Changes:**
   ```bash
   git commit -m "feat: Add YourFeatureName"
   ```
4. **Push to the Branch:**
   ```bash
   git push origin feature/YourFeatureName
   ```
5. **Open a Pull Request**

---

## 📄 License & Authors

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for complete details.

### Author & Maintainer
- **Bn Biswas**
  - **GitHub:** [@biswasbn99](https://github.com/biswasbn99)
  - **Repository:** [https://github.com/biswasbn99/Bmi_Calculator_App](https://github.com/biswasbn99/Bmi_Calculator_App)

---

<p align="center">
  Crafted with care by <strong>Bn Biswas</strong>
</p>
