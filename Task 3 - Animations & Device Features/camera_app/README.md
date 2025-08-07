# Camera App

A simple, modern Flutter app demonstrating camera functionality using the camera package.

## Features
- Clean Material 3 UI
- Open the camera, take a picture, and display the result
- Loading and error states

## Getting Started

1. Ensure you have Flutter installed: https://docs.flutter.dev/get-started/install
2. Add camera permissions:
   - **Android:** Add the following to `android/app/src/main/AndroidManifest.xml`:
     ```xml
     <uses-permission android:name="android.permission.CAMERA" />
     <uses-permission android:name="android.permission.RECORD_AUDIO" />
     ```
   - **iOS:** Add the following to `ios/Runner/Info.plist`:
     ```xml
     <key>NSCameraUsageDescription</key>
     <string>We need camera access to take pictures.</string>
     <key>NSMicrophoneUsageDescription</key>
     <string>We need microphone access for video recording.</string>
     ```
3. Navigate to this project folder:
   ```sh
   cd "Flutter_Assignment/Task 3 - Animations & Device Features/camera_app"
   ```
4. Run the app:
   ```sh
   flutter run
   ```

## Screenshot

> ![Camera App Screenshot](screenshot.png) *(Add your screenshot here)*

---

This app is part of the Flutter Assignment - Task 3: Animations & Device Features.
