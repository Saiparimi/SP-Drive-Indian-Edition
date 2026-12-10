# SP Drive — Indian Edition

An Android driving-simulator project by **Saiparimi**.

> This repository is under development. Features, device compatibility, and performance may change as the project evolves.

## Project

SP Drive — Indian Edition is the Android project for an Indian-themed driving simulator. The source code and assets in this repository are the authoritative description of the current implementation.

## Getting started

### Requirements

- Android Studio
- JDK 17 (if required by the project's Gradle configuration)
- Android SDK versions required by the project
- Internet access for the first Gradle dependency download

### Open the project

1. Download or clone this repository.
2. Open the repository's root folder in Android Studio — the folder containing `settings.gradle` or `settings.gradle.kts`.
3. Allow Gradle sync to finish.
4. Connect an Android device with USB debugging enabled, or start an Android emulator.
5. Select **Run** in Android Studio.

## Build an APK

From the repository root, run:

```bash
./gradlew assembleDebug
```

On Windows:

```bat
gradlew.bat assembleDebug
```

If the build succeeds, the debug APK is normally created at:

```text
app/build/outputs/apk/debug/app-debug.apk
```

A debug APK is intended for testing. It is not a Play Store release build.

## Download an APK from GitHub Actions

If the repository contains the workflow at `.github/workflows/build.yml`:

1. Open the **Actions** tab in this repository.
2. Select the latest **Build Android APK** run.
3. Wait for the workflow to complete successfully.
4. Open the run's **Artifacts** section.
5. Download the APK artifact and extract the APK from the downloaded ZIP.

If no successful run or APK artifact appears, open the failed workflow run and inspect its build log. A workflow cannot build the app until the Android project files (including the Gradle wrapper and `app/` module) are committed at the repository root.

## Repository layout

A typical Android Gradle project has a structure similar to:

```text
.
├── .github/
│   └── workflows/
│       └── build.yml
├── app/
├── gradle/
├── gradlew
├── gradlew.bat
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
```

Your actual project may contain additional folders and files.

## Contributing and bug reports

When reporting a problem, include:

- Android device model
- Android version
- Steps to reproduce the issue
- A screenshot or screen recording
- Relevant crash output, if available

## License

No license is specified here yet. Unless a license is added to this repository, do not assume that the code or assets may be redistributed or reused by others.
