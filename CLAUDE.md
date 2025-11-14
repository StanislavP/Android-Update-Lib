# CLAUDE.md - AI Assistant Guide for Android-Update-Lib

## Project Overview

**Android-Update-Lib** is an Android library that provides automatic update functionality for Android applications that cannot be distributed via Google Play or use alternative distribution methods. This library works in conjunction with the [Android-Update-Server](https://github.com/P1-Ro/Android-Update-Server).

### Key Characteristics
- **Type**: Android Library (AAR)
- **Language**: Java
- **Package**: `sk.p1ro.updater`
- **Distribution**: JitPack
- **Min SDK**: 19 (Android 4.4 KitKat)
- **Target SDK**: 29 (Android 10)

## Repository Structure

```
Android-Update-Lib/
├── app/                                    # Main library module
│   ├── build.gradle                        # Library build configuration
│   └── src/main/
│       ├── AndroidManifest.xml            # Library manifest with permissions & services
│       ├── java/sk/p1ro/updater/
│       │   ├── Updater.java               # Main entry point for library initialization
│       │   ├── service/
│       │   │   ├── UpdateNotificationService.java  # FCM message handler
│       │   │   └── UpdateService.java              # Update installation service
│       │   ├── util/
│       │   │   ├── UpdateUtil.java        # Core update logic (check, download, install)
│       │   │   ├── NotificationUtil.java  # Notification management
│       │   │   ├── NetUtils.java          # Network utility functions
│       │   │   ├── ErrorLogger.java       # Error logging
│       │   │   ├── Listener.java          # Callback interface
│       │   │   └── UpdateException.java   # Custom exception class
│       │   └── worker/
│       │       └── UpdateWorker.java      # Background update download worker
│       └── res/
│           ├── values/strings.xml         # Localizable strings
│           └── xml/paths.xml              # FileProvider paths
├── build.gradle                           # Root build configuration
├── settings.gradle                        # Project modules configuration
├── gradle.properties                      # Gradle properties
└── README.md                              # User-facing documentation
```

## Architecture & Components

### 1. Initialization Layer
- **File**: `Updater.java`
- **Purpose**: Library initialization and configuration validation
- **Key Method**: `Updater.init(Context)` - Must be called in Application's onCreate()
- **Validates**: Presence of `update_url` and `update_api_key` in strings.xml

### 2. Update Flow Components

#### A. UpdateUtil.java (Core Logic)
The main utility class containing all update operations:

- **`checkUpdate(Context, Listener<Boolean>)`**:
  - Makes HTTP GET request to `/latest/{packageName}`
  - Compares server version code with local version
  - Runs on background thread with ProgressDialog
  - Returns boolean indicating if update is available

- **`downloadUpdate(Context, Listener<Boolean>)`**:
  - Downloads APK from `/download/{packageName}`
  - Saves to app's private files directory
  - Filename: `{packageName}.apk`
  - Runs on background thread

- **`installUpdate(Context)`**:
  - Uses FileProvider for API 24+
  - Launches system APK installer with ACTION_VIEW intent
  - Authority: `{applicationId}.apks`

- **`checkAndInstallUpdate(Context)`**:
  - Convenience method combining all three steps
  - Shows toast if already on latest version

#### B. Firebase Cloud Messaging (Push Updates)
- **UpdateNotificationService.java**: Extends `FirebaseMessagingService`
  - Receives FCM messages containing version info
  - Triggers UpdateWorker for background download

#### C. Background Download Worker
- **UpdateWorker.java**: Extends AndroidX `Worker`
  - Only runs on WiFi (unmetered network)
  - Downloads update in background
  - Shows notification when complete
  - Uses WorkManager constraints for efficient scheduling

### 3. Network Architecture
- **Protocol**: HTTP/HTTPS
- **Authentication**: API key via header (`apiKey`)
- **Endpoints**:
  - `GET {server_url}/latest/{packageName}` - Check for updates
  - `GET {server_url}/download/{packageName}` - Download APK
- **Response Format**: JSON (example: `{"versionCode": 123}`)

## Development Workflows

### Setting Up Development Environment

1. **Prerequisites**:
   - Android Studio 4.0+
   - JDK 8 (Java 1.8)
   - Android SDK 29
   - Gradle 6.1.1+

2. **Building the Library**:
   ```bash
   ./gradlew build
   ```

3. **Publishing Locally** (for testing):
   ```bash
   ./gradlew publishToMavenLocal
   ```

### Code Conventions

#### Java Style
- **Source/Target**: Java 8 (lambda expressions supported)
- **Naming**:
  - Classes: PascalCase
  - Methods: camelCase
  - Constants: UPPER_SNAKE_CASE
- **Package Structure**: Feature-based (`service/`, `util/`, `worker/`)

#### Threading
- **UI Operations**: Must run on main thread (dialogs, toasts)
- **Network Operations**: Always use background threads (manual `new Thread()`)
- **Background Work**: Use WorkManager for deferrable tasks

#### Error Handling
- Throw `UpdateException` for update-related errors
- Log errors using `ErrorLogger.log(Exception)`
- Never swallow exceptions silently

### Gradle Configuration

#### Dependencies
```gradle
// Core Dependencies
com.google.firebase:firebase-messaging:20.2.3  // Push notifications
androidx.work:work-runtime:2.4.0                // Background tasks
com.android.tools:desugar_jdk_libs:1.0.9       // Java 8 API support

// Gradle Plugins
com.android.tools.build:gradle:4.0.0
io.sentry:sentry-android-gradle-plugin:1.7.26
```

#### Build Features
- **MultiDex**: Enabled (for API < 21)
- **AndroidX**: Enabled with Jetifier
- **Core Library Desugaring**: Enabled for Java 8 APIs on older devices
- **ProGuard**: Disabled in release builds (consider enabling for production)

## Key Concepts for AI Assistants

### 1. FileProvider Configuration
- **Authority Pattern**: `${applicationId}.apks`
- **Purpose**: Grants URI permissions for APK installation on Android 7.0+
- **Configuration**: Defined in AndroidManifest.xml with `paths.xml`
- **Critical**: Don't change authority pattern without updating `UpdateUtil.installUpdate()`

### 2. Permissions Required
The library requests these permissions (merged into host app):
- `INTERNET` - Network access for downloads
- `ACCESS_NETWORK_STATE` - Check WiFi status
- `REQUEST_INSTALL_PACKAGES` - Install APKs (required for API 26+)

### 3. Configuration Strings
Apps using this library MUST define in their `strings.xml`:
```xml
<string name="update_url" translatable="false">https://your-server.com/</string>
<string name="update_api_key" translatable="false">your_api_key</string>
```

### 4. Customizable Strings
Apps can override these for localization:
- `update_check` - "Checking updates"
- `update_wait_please` - "This can take a while…"
- `update_version` - "New version %1$s is available" (formatted string)
- `update_title` - "Update available"
- `update_latest_version` - "You have latest version"

### 5. Module Naming Discrepancy
**Important**: `settings.gradle` references `:updaterLib` but the actual module is `:app`. This is a known inconsistency that works because only `:app` is actively used.

## Common Modifications & Patterns

### Adding New Update Checks
When adding custom update checks:
1. Use `UpdateUtil.getCurrentAppInfo(Context)` to get current version
2. Always run network operations on background threads
3. Use callbacks (`Listener<T>`) for async results
4. Show ProgressDialog or similar UI feedback

### Customizing Notifications
- Modify `UpdateWorker.showUpdateNotification()`
- Update `NotificationUtil.createNotification()` for appearance
- Channel ID: `"Update"` (hardcoded)

### Adding Server Endpoints
1. Add new method in `UpdateUtil.java`
2. Include API key in header: `c.setRequestProperty("apiKey", getApiKey(context))`
3. Use try-catch with `UpdateException`
4. Run on background thread

### Extending Worker Constraints
Current: WiFi only (`NetworkType.UNMETERED`)
To modify: Update `UpdateNotificationService.buildUpdateWorker()`

## Testing Considerations

### Manual Testing
1. **Server Setup**: Requires running Android-Update-Server instance
2. **APK Signing**: Test with properly signed APKs for installation
3. **Network Conditions**: Test on WiFi, mobile data, offline
4. **Android Versions**: Test on API 19, 24+ (FileProvider), 26+ (install permission)

### Integration Points
- Host app must call `Updater.init()` in Application class
- Firebase must be configured in host app
- Test with actual FCM messages from server

## Potential Issues & Solutions

### Issue: App Not Receiving Updates
- Check Firebase configuration in host app
- Verify FCM token registration
- Check server-side notification sending
- Verify API key is correct

### Issue: Installation Fails
- Check `REQUEST_INSTALL_PACKAGES` permission (API 26+)
- Verify FileProvider configuration
- Check APK signature matches
- Ensure sufficient storage space

### Issue: Download Fails
- Verify network connectivity
- Check server URL configuration
- Verify API key in headers
- Check server logs for errors

### Issue: Build Failures
- Ensure JDK 8 is used
- Check AndroidX migration (jetifier)
- Verify all dependencies are resolved (use `google()`, `jcenter()`, `jitpack.io`)

## Git Workflow

### Branch Strategy
- Default branch: `main` (or `master`)
- Development: Create feature branches with `claude/` prefix
- **Important**: All AI-assisted work should use branches matching pattern: `claude/*-{session_id}`

### Commit Guidelines
- Use clear, descriptive commit messages
- Reference issue numbers if applicable
- Test builds before committing

### Release Process
1. Update version in `app/build.gradle` (`versionCode`, `versionName`)
2. Tag release: `git tag v{version}`
3. Push to GitHub: `git push origin main --tags`
4. JitPack automatically builds from tags

## References

### Related Projects
- **Server**: [Android-Update-Server](https://github.com/P1-Ro/Android-Update-Server)
- **Distribution**: [JitPack](https://jitpack.io/#P1-Ro/Android-Update-Lib)

### Documentation
- Firebase Cloud Messaging: https://firebase.google.com/docs/cloud-messaging
- WorkManager: https://developer.android.com/topic/libraries/architecture/workmanager
- FileProvider: https://developer.android.com/reference/androidx/core/content/FileProvider

## Version Information
- **Current Library Version**: 1.1.0 (as per README)
- **Last Updated**: Check git log for most recent changes
- **Gradle Plugin**: 4.0.0
- **Compile SDK**: 29

---

**Note for AI Assistants**: When making changes to this library, always consider backward compatibility with apps already using it. Breaking changes to public APIs (`Updater.init()`, `UpdateUtil` methods) should be avoided or carefully documented. Test changes with both the minimum SDK (19) and target SDK (29).
