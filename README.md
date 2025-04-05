# GoNative Android App

## Overview
GoNative is a WebView-based application framework that allows web applications to be packaged as native Android apps. It provides a JavaScript bridge to access native device features while maintaining the flexibility of web development.

## Features

- **JavaScript Bridge**: Comprehensive API for web-to-native communication
- **File Management**: Download and upload capabilities with permission handling
- **Media Handling**: Image resizing and video processing
- **UI Components**: Custom navigation, swipe gestures, and context menus
- **System Integration**: Status bar customization, screen brightness control
- **Multilingual Support**: Localized strings for different languages

## Project Structure

```
e:\app\android\
├── app/                      # Main application module
│   ├── src/                  # Source code
│   │   ├── main/
│   │   │   ├── assets/       # Web assets and JS bridge
│   │   │   ├── java/         # Java/Kotlin source files
│   │   │   └── res/          # Android resources
│   ├── build.gradle          # App-level build configuration
│   └── proguard-project.txt  # ProGuard rules
├── gradle/                   # Gradle wrapper files
├── plugins.gradle            # Plugin system configuration
└── build.gradle              # Project-level build configuration
```

## Development

### Requirements
- Android Studio
- JDK 8 or higher
- Gradle 8.10.2 or compatible version

### Building the App

```bash
cd e:\app\android
./gradlew assembleDebug
```

For release builds:

```bash
./gradlew assembleRelease
```

## JavaScript Bridge API

The app provides a JavaScript bridge (`GoNativeJSBridgeLibrary.js`) that exposes native functionality to web content:

```javascript
// Navigation
median.window.open(url, mode);
median.webview.reload();

// Device features
median.share.sharePage(params);
median.clipboard.set(params);
median.statusbar.set({ style: "dark", color: "#ffffff" });

// File operations
median.share.downloadFile(params);
median.share.downloadImage(params);
```

## Customization

The app can be customized through:
- App icons in `mipmap-*` directories
- Theme colors in resource files
- String resources with localization support

## Plugin System

The application supports a plugin architecture for extending functionality. Plugins are automatically integrated during the build process.
