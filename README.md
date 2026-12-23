# CLASSWORK
### Where Intelligence Begins

CLASSWORK is an Android app for student learning, communication and collaboration, built by GENESYNTECH.

## What's new in 1.8.0
- Liquid glass thumb dock with instant tab switching, a name pill, new icons and your profile picture
- Cleaner tabs grouped by task, including inside groups
- WhatsApp-style settings page
- App tour with arrows pointing at the real buttons
- New colours and better dark mode

## Navigation

| Tab | Contents |
|---|---|
| Today | Study goal, assignments, notes |
| Learn | Teacher (AI, faculty notes), Subjects, Revise (flashcards, exam plan), Code (Python) |
| Groups | Chat, Work, Resources, People |
| Connect | Chats, Calls |
| Progress | Learning progress |
| Me | Account, privacy, notifications, appearance, app tour, sign out |

Tap a tab to switch. Tap it again, hold it or swipe up on the dock to open its menu.

## Tech stack
Kotlin, Jetpack Compose, Supabase, Firebase Cloud Messaging, WorkManager, WebRTC, Ktor, Kotlin Serialization, ML Kit, PDFBox.
Package `com.genesyntech.classwork`, minimum Android 8.0 (API 26).

## Setup
1. Clone the repository and open it in Android Studio.
2. Copy `local.properties.example` to `local.properties` and fill in your values.
3. Add your `google-services.json` to `app/` for notifications.
4. Run the migrations in `supabase/` in order, and deploy the Edge Functions in `supabase/functions/`.
5. Sync Gradle and run.

## Build (Windows PowerShell)
```powershell
$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"
.\gradlew assembleDebug     # testing
.\gradlew assembleRelease   # release, needs keystore.properties
```

## Releasing an update
1. In `app/build.gradle.kts`, raise `versionCode` (next: 11) and `versionName` (next: 1.8.1).
2. Run `.\gradlew assembleRelease`. Sign every release with the same keystore.
3. Name the APK without spaces, for example `classwork-v1.8.1.apk`.
4. Create a GitHub release with tag `v1.8.1` and attach the APK.
5. In `version.json`, set `versionCode`, `versionName`, `apkUrl`, `sha256` (`Get-FileHash file.apk`), `notes` and `force`.
6. Upload `version.json` to the root of the GitHub Pages repository.
7. Test the update on a phone with the previous release.

## Security
Never commit or share `local.properties`, `keystore.properties`, `.jks` or `.keystore` files, `google-services.json`, service-account keys or `.env` files. Back up the release keystore: without it, existing users cannot update.

## More
See `LAUNCH_GUIDE.md`, `KNOWLEDGE_BASE_GUIDE.md` and `CHANGELOG.md`.
