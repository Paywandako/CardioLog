# CardioLog

CardioLog is a local-only Android application for single-patient longitudinal cardiovascular tracking. It records blood pressure, heart rate, rhythm observations, symptoms, discomfort, medication doses, laboratory panels, and Apple Watch ECG PDFs without an account or network permission.

## Clinical scope

The application is an observation organizer, not a diagnostic system. Rhythm episodes are reconstructed from discrete readings as minimum/maximum duration ranges. It deliberately does not calculate AF burden, interpret ECG waveforms, score medication efficacy, or recommend treatment changes.

## Build

Requirements: Android SDK 35 and JDK 17+.

```bash
./gradlew test assembleDebug
```

The debug APK is produced at `app/build/outputs/apk/debug/app-debug.apk`.

## Privacy

- No `android.permission.INTERNET`
- Android cloud backup and device-transfer extraction are disabled
- Room database and imported ECG PDFs remain in private app storage
- Reports, CSV packages, and backups are created only after an explicit user action
- Optional password-protected backups use PBKDF2-HMAC-SHA256 with AES-256-GCM

## Architecture

The app uses Compose + MVVM + repository/domain boundaries + Room/SQLite. Statistical and rhythm episode engines are pure Kotlin and covered by unit tests.
