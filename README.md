# Muhit Vision AI 🚀
### Modern Realtime Object Detection by **Muhit Dev**

This project is a modernized and updated version of the original [flutter_realtime_detection](https://github.com/shaqian/flutter_realtime_detection) repository.

The original repository is currently deprecated and lacks support for modern Flutter versions and Android Gradle Plugin (AGP) requirements. This fork aims to provide a stable, "plug-and-play" experience for realtime object detection in Flutter.

## 🌟 Key Updates & Improvements

### 🛠 Modernized Android Configuration
- **Gradle Kotlin DSL**: Completely migrated the Android build system from Groovy (`.gradle`) to Kotlin Script (`.kts`).
- **AGP Namespace Fix**: Resolved the common `Namespace not specified` error by implementing a dynamic namespace injection for older TFLite plugins.
- **SDK Compatibility**: Updated configurations to support the latest Android SDKs while maintaining backward compatibility.

### 📦 Dependency Upgrades
- **flutter_tflite**: Switched to the more stable and maintained `flutter_tflite` package.
- **camera**: Updated to `camera: ^0.12.0+1` for improved hardware interaction and lifecycle management.
- **Flutter 3.x Support**: Optimized for the latest Flutter stable releases.

### 🐛 Critical Bug Fixes
- **Package Refactoring**: Fixed broken internal imports that occurred during project renaming/migration.
- **Build Errors**: Resolved multiple compile-time errors related to obsolete Java/Gradle options.
- **Asset Loading**: Ensured all TFLite models and labels are correctly bundled and accessible.

## 🚀 Getting Started

### Prerequisites
- Flutter SDK (>= 3.0.0)
- Android API Level 21+

### Installation
1. Clone this repository.
2. Run `flutter pub get` to fetch the latest dependencies.
3. Ensure an Android emulator or physical device is connected.
4. Execute `flutter run`.

## 🧠 Supported Models
The app comes pre-configured with the following models:
- **SSD MobileNet**: High-accuracy object detection.
- **YOLOv2 Tiny**: High-speed object detection.
- **MobileNet**: Image classification.
- **PoseNet**: Real-time human pose estimation.

## 🔗 Original Source
Base project: [shaqian/flutter_realtime_detection](https://github.com/shaqian/flutter_realtime_detection)

---
*Maintained and modernized to keep realtime AI accessible in the Flutter ecosystem.*
