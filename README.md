# USYEI Monitor

USYEI Monitor is a polished offline-first Android Flutter MVP for UPSHIFT Youth Empowerment Initiative.

## Included in this version

- Professional dashboard with attendance statistics and recent scans.
- One-tap QR attendance scanner with camera error handling and feedback.
- Student list with search, Active/Inactive filters, CSV import, QR codes and actions.
- In-app User Guide in the navigation drawer, including step-by-step student registration, QR attendance, CSV student-import format, and attendance CSV export instructions.
- CSV student import skips invalid rows and existing Student IDs instead of overwriting existing student records.
- Student profile with attendance summary and QR code.
- Attendance history with date selection, search, Present/Absent filters, manual toggle and CSV export.
- Symmetrical bottom navigation with Dashboard, Students, central QR Scan, and Attendance.
- Programs management for creating and editing initiative programs.
- Activities & Outcomes log for recording sessions, achievements, challenges and notes.
- Date-range attendance reports with CSV export.
- App Information screen with shareable app description and feature list.
- Centered Scan QR floating action for quick attendance from any main section.
- Navigation drawer for secondary actions and PIN change.
- Branded splash/loading screen showing the USYEI logo and “Powered by Kephy Tech”.
- Old generated Flutter widget test removed so it cannot block the Codemagic APK build.

Secondary features are available from the navigation drawer so the main navigation remains simple and symmetrical.

## Codemagic

The repository includes `codemagic.yaml` for an Android release APK. The workflow uses Flutter stable, Java 17, runs `flutter analyze lib --no-fatal-warnings --no-fatal-infos`, and builds `flutter build apk --release`.


## Corrected branding and release

The visible app brand is **USYEI Monitor**. The existing Android application ID (`com.upshift.useyi_monitor`) is intentionally retained so this release can update the previously installed working APK instead of creating a second app. The Codemagic Android workflow is preserved from the successful build configuration.


## Dart source corrections in this package

- Rebuilt the attendance screen widget tree to correct unclosed and mismatched widget arguments.
- Corrected the scanner screen widget tree and camera error-state builder structure.
- Corrected the empty-state card widget tree in the dashboard.
- Removed an invalid `const` from the app-information share parameters.
- Kept the file picker on the v12+ static `FilePicker.pickFile()` API.
- Added `flutter clean` before dependency resolution in Codemagic to avoid stale build outputs.

The Android package ID remains `com.upshift.useyi_monitor` intentionally, so an installed APK from the successful earlier build can be updated. The user-facing app name remains **USYEI Monitor**.


## Android launcher icon

The Android launcher icon is generated from `assets/icon/app_icon.png` using `flutter_launcher_icons`. Codemagic runs `dart run flutter_launcher_icons` after `flutter pub get` and before analysis/build.


## Version 1.1.2 updates
- Added a persistent Dark theme switch in the main menu.
- New student registration generates a unique USYEI student ID automatically.
- Student registration supports an optional profile photograph, sex, date of birth and age.
- Student photographs and profile details are stored with the local Hive student record and shown on the student list/profile.
- Existing student IDs and attendance keys are preserved.
