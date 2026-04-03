# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

Android (Kotlin) app displaying Breaking Bad characters. MVVM architecture with Room, Paging 3, Retrofit, Dagger Hilt. See `Readme.md` for full details.

### Environment requirements

- **JDK 11** is required. Gradle 6.5 / AGP 4.1.1 are not compatible with JDK 17+. Set `JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64` before running any Gradle command.
- **Android SDK** at `/opt/android-sdk` with `platforms;android-30`, `build-tools;30.0.0`, and `platform-tools`.
- `local.properties` must contain `sdk.dir=/opt/android-sdk` (gitignored; created during setup).
- The `gradle/wrapper/` directory is gitignored and must be restored. The wrapper properties point to Gradle 6.5 and the jar can be downloaded from `https://raw.githubusercontent.com/gradle/gradle/v6.5.0/gradle/wrapper/gradle-wrapper.jar`.

### Key commands

All Gradle commands require the environment variables above. Prefix with:
```
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64 ANDROID_SDK_ROOT=/opt/android-sdk ANDROID_HOME=/opt/android-sdk
```

| Task | Command |
|---|---|
| Build debug APK | `./gradlew assembleDebug` |
| Unit tests | `./gradlew testDebugUnitTest` |
| Lint | `./gradlew lintDebug` |
| Clean | `./gradlew clean` |

### Gotchas

- The `gradle/` wrapper directory and `local.properties` are both gitignored, so they must be recreated on each fresh VM. The update script handles this.
- The Android emulator can run without KVM using `-accel off -no-window -gpu swiftshader_indirect`, but it is extremely slow (~4-5 min boot). Use `adb wait-for-device` then poll `sys.boot_completed` and wait for `pm list packages` to succeed before installing APKs.
- The emulator's software-emulated network may fail to reach external APIs. The app will show "No internet connection" in that case — this is expected and not a code issue.
- Build warnings about deprecated `BaseVariant.getApplicationIdTextResource` and XML namespace mappings are expected and harmless.
- The app fetches data from `https://www.breakingbadapi.com/api/` — unit tests use `MockWebServer` instead, so no network access is needed for testing.
