# Installation Guide

Omnia KMP Library is split into four focused Kotlin Multiplatform modules so consuming apps only pull in the
dependencies they actually need:

| Module | Artifact | Description |
| :--- | :--- | :--- |
| **Core** | `org.esncy.omnia.library:omnia-core` | Compose-free platform utilities: `PreferencesStore`, Ktor base, API error models, and in-app updates. (Android, iOS, `wasmJs`) |
| **Auth** | `org.esncy.omnia.library:omnia-auth` | OAuth 2.0 + PKCE (`S256`) flow, `TokenViewModel`, `AuthLauncher`, and Bearer auto-refresh. (Android, iOS, `wasmJs`) |
| **UI** | `org.esncy.omnia.library:omnia-ui` | Material 3 theme, navigation rail, account popup, bento status widgets, and form controls. (Android, iOS, `wasmJs`) |
| **Camera** | `org.esncy.omnia.library:omnia-camera` | Live camera preview, permission handling, torch toggle, and MLKit barcode/QR scanning. (Android, iOS) |
| **Firebase** | `org.esncy.omnia.library:omnia-firebase` | Firebase Analytics, Crashlytics, and Performance Monitoring wrapper. (Android, iOS, `wasmJs`) |

## 📋 Requirements

Before adding Omnia KMP Library, ensure your project meets the following requirements:

* **Kotlin**: `2.5.0` or compatible
* **Android Gradle Plugin**: `9.5+` (`com.android.kotlin.multiplatform.library` / `com.android.application`)
* **JDK**: `11` or higher
* **Android**: `minSdk 26`+, `compileSdk 37`
* **iOS**: `15.5`+ (`iosArm64`)
* **Web**: `wasmJs` (`browser()`, excluding `:omnia-camera`)

## 🛠 Adding Dependencies

### Option 1: Published Artifacts (GitHub Packages)

Add the GitHub Packages repository in `settings.gradle.kts`, then declare only the modules your app uses in
`commonMain`:

```kotlin
// build.gradle.kts
sourceSets {
    commonMain.dependencies {
        implementation("org.esncy.omnia.library:omnia-core:0.2.0")
        implementation("org.esncy.omnia.library:omnia-auth:0.2.0")
        implementation("org.esncy.omnia.library:omnia-ui:0.2.0")
        implementation("org.esncy.omnia.library:omnia-camera:0.2.0")
        implementation("org.esncy.omnia.library:omnia-firebase:0.2.0")
    }
}
```

### Option 2: Local Composite Build (Active Development)

To iterate on the library alongside a consuming app without publishing snapshots on every change, include it in your
app's `settings.gradle.kts`:

```kotlin
includeBuild("../omnia-kmp")
```

Gradle automatically substitutes `org.esncy.omnia.library:omnia-*` dependencies with your local source tree.

## 📱 Platform Initialization

### Android

1. **Initialize `ContextProvider`** once in your `Application.onCreate()` before accessing `PreferencesStore` or
   platform services:

```kotlin
class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        ContextProvider.init(this)
    }
}
```

2. **Permissions (`AndroidManifest.xml`):**
   * Add `<uses-permission android:name="android.permission.INTERNET" />` for networking and Coil remote images.
   * Add `<uses-permission android:name="android.permission.CAMERA" />` if using `:omnia-camera`.
   * Register an `<intent-filter>` for your OAuth custom URI scheme if using `:omnia-auth`.

### iOS

1. **Camera Permission (`Info.plist`):** Add `NSCameraUsageDescription` if using `:omnia-camera`.
2. **OAuth Callback Scheme (`Info.plist`):** Register your custom URL scheme under `CFBundleURLTypes` if using
   `:omnia-auth`.

> [!NOTE]
> `:omnia-camera` declares `MLKitBarcodeScanning` via Kotlin's `swiftPMDependencies`. Consuming apps that do not
> depend on `:omnia-camera` do not pull in any SwiftPM camera dependencies.

### Web (`wasmJs`)

1. **Storage:** `createPreferencesStore(name)` automatically uses browser `localStorage` — no initialization step is
   required.
2. **OAuth Popup Callback:** If using `:omnia-auth`, host a small same-origin callback HTML page at your web
   `redirectUri` that forwards the `code` query parameter back to `window.opener` via `postMessage` (see the
   [Auth Module](Auth-Module) guide).

## 🚀 Next Steps

Head over to the [Core Module](Core-Module) guide to set up `PreferencesStore`, Ktor networking, and in-app update
checks.
