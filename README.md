# Munzir – AI-Based Driver Drowsiness Detection System

## 1. Project Overview

**Munzir** is an Android mobile application designed to help improve driver safety by monitoring signs of drowsiness through the device's front camera.

The application analyzes facial landmarks to monitor eye closure and mouth movement. When prolonged eye closure is detected, Munzir activates an audio alarm to alert the driver. The application also provides an event history and emergency-contact features.

## 2. Main Features

- **Real-time face monitoring:** Uses the front camera to capture the driver's face.
- **Eye-closure detection:** Uses facial landmarks and the Eye Aspect Ratio (EAR) to monitor eye closure.
- **Audio warning:** Activates an alarm when the driver's eyes remain closed for the configured detection period (3 continuous seconds).
- **Yawning-related monitoring:** Analyzes mouth movement using a mouth-gap measurement.
- **Alert history:** Stores detected events locally so they can be reviewed in the application.
- **Emergency contacts:** Allows the user to manage contacts for emergency notifications.
- **Emergency SMS:** If the alarm remains active for 15 seconds, the application attempts to send an SMS to a saved emergency contact with the available GPS coordinates.

> **Important:** Face monitoring and detection are performed on the device. Sending an emergency SMS requires the relevant Android permissions, an available cellular connection, and access to location services. SMS delivery depends on the device and mobile network.

## 3. Technologies Used

- **Flutter** – Mobile application framework and user interface.
- **Dart** – Main application programming language.
- **Kotlin** – Native Android integration.
- **MediaPipe Face Landmarker** – Facial landmark detection.
- **Android Camera** – Front-camera access.
- **SharedPreferences** – Local storage for application data such as event history and emergency contacts.
- **Android SmsManager** – Sending emergency SMS messages.
- **Geolocator** – Accessing the device's location.

## 4. Project Structure

The main project files and folders include:

```text
Munzir/
├── android/
│   └── app/
│       └── src/
│           └── main/
│               ├── assets/
│               │   └── face_landmarker.task
│               └── kotlin/
│                   └── com/example/driver_drowsiness_app/
│                       ├── MainActivity.kt
│                       └── FaceLandmarkerHandler.kt
├── assets/
│   ├── audio/
│   │   └── alarm.wav
│   └── munzir_primary_logo.png
├── lib/
│   └── main.dart
├── pubspec.yaml
├── pubspec.lock
└── Munzir_Final.apk
```

The exact folder contents may include additional Android and Flutter configuration files.

## 5. Requirements

To open and run the source project, install:

- Flutter SDK (the project was prepared using Flutter 3.47.7).
- Dart SDK compatible with the Flutter installation (3.13.5).
- Android Studio or another supported Android development environment.
- Android SDK and a connected Android device or configured emulator.

## 6. How to Set Up and Run the Project

1. Extract the project ZIP file.
2. Open the extracted project folder in a terminal or IDE.
3. Make sure Flutter and the Android SDK are installed and configured.
4. Run the following command to download the project dependencies:

   ```bash
   flutter pub get
   ```

5. Connect an Android device with USB debugging enabled, or start an Android emulator.
6. Run the application:

   ```bash
   flutter run
   ```

## 7. Installing the APK

A pre-built APK named `Munzir_Final.apk` is included in the project package.

To install it, transfer the APK to an Android device and open it, allowing installation from the relevant source if Android requests permission. Alternatively, install it using Android Debug Bridge:

```bash
adb install -r Munzir_Final.apk
```

## 8. Permissions and Usage Notes

The application may request permissions required for camera access, location access, and sending SMS messages. Grant only the permissions needed for the features you intend to use.

For emergency SMS functionality:
- Add and verify an emergency contact in the application.
- Enable the required location and SMS permissions.
- Make sure the device has a working SIM/mobile network.
- GPS availability may affect the location included in the message.

## 9. Project Purpose

Munzir is an academic graduation project that demonstrates the use of computer vision and mobile application development to support driver-safety awareness. It is an assistive warning system and does not replace responsible driving, adequate rest, or professional safety systems.
