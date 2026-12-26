<h1 align="center">
    <img src="https://raw.githubusercontent.com/esn-cy/omnia-kmp/master/assets/images/logo.svg" width="175" alt="Omnia Logo"/><br>
    Welcome to the Omnia KMP Library Wiki!
</h1>

Welcome to the documentation for **Omnia KMP Library**, a modular Kotlin Multiplatform and Compose Multiplatform library
developed for ESN Cyprus.

Omnia KMP Library provides shared Android, iOS, and Web (`wasmJs`) building blocks like platform storage, Ktor
networking, OAuth 2.0 + PKCE authentication, a Material 3 UI design system, in-app update checking, and mobile MLKit
barcode/QR scanning.

## 🚀 Getting Started

If you are integrating Omnia KMP Library into a Kotlin Multiplatform project for the first time:

* [Installation Guide](Installation-Guide): Requirements, module overview, Gradle setup, and platform initialisation.

## 💻 Developer Guide

Explore each module's usage patterns and code examples:

* [Core Module (`:omnia-core`)](Core-Module): Cross-platform `PreferencesStore`, Ktor base client, standard API error envelopes, and in-app updates.
* [Auth Module (`:omnia-auth`)](Auth-Module): OAuth 2.0 Authorization Code + PKCE (`S256`) with native crypto, `TokenViewModel`, `AuthLauncher`, and Bearer auto-refresh.
* [UI Module (`:omnia-ui`)](UI-Module): `OmniaAppTheme`, `OmniaNavigationRail`, `AccountRailItem`, `StepProgressIndicator`, `StatusIcons`, `StatusRows`, and reusable controls.
* [Camera Module (`:omnia-camera`)](Camera-Module): Cross-platform camera permissions, torch control, and live MLKit barcode/QR scanning.
* [Firebase Module (`:omnia-firebase`)](Firebase-Module): Cross-platform Firebase Analytics, Crashlytics, and Performance Monitoring.

## 🆘 Support

If you encounter any issues or have feature requests:

* Open an issue on our [GitHub Issue Tracker](https://github.com/esn-cy/omnia-kmp/issues).

---
Made in Cyprus with ❤️.
