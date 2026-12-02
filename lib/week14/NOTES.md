# Practice 14 — Ship It

## Level 1: Identity and version

**applicationId:** `kz.ayaulym.users` (namespace is the same). It is the app's identity
for Android and the store: change it and the store sees a different app that cannot
update the old one, so it is set once, in reverse-domain form, before the first release.
`minSdk`, `targetSdk`, `versionCode` and `versionName` are not typed in Gradle: they
are read from `flutter.*`, which takes them from `pubspec.yaml`.

**`version: 1.0.1+2` — what each half is for:**

| Part | Meaning | Who reads it | Must change on every upload? |
| --- | --- | --- | --- |
| `1.0.1` | version name (Android `versionName`, iOS `CFBundleShortVersionString`) | people: shown in the store and in the About screen, support asks for it | No, only when users should notice a change (MAJOR.minor.patch) |
| `+2` | build number (Android `versionCode`, iOS `CFBundleVersion`) | the store | **Yes, always**, even for a test build: the store rejects an upload whose number is not greater than the last one |

**Experiment: breaking it on purpose.** I hard-coded `versionCode = 1` in
`android/app/build.gradle.kts` and set `version: 1.0.1+3` in `pubspec.yaml`. On my phone
the About screen showed `1.0.1 (1)`: the version name came from pubspec, but the build
number came from Gradle. That is the third-upload rejection from the lecture: the store
would see build number 1 again and refuse it. I put `versionCode = flutter.versionCode`
back, and with `1.0.1+2` About shows `1.0.1 (2)`: one file changed.

Note: in Chrome the About screen showed `(3)` because the web build does not use Gradle,
so this experiment only works on Android.

**Other fix needed:** `compileSdk = 37` in `build.gradle.kts`, because the
`permission_handler_android` plugin requires compiling against Android SDK 37.