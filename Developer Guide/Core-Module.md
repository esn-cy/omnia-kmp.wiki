# Core Module (`:omnia-core`)

`:omnia-core` is the Compose-free foundation shared across all Omnia KMP modules. It provides a cross-platform
`PreferencesStore`, base Ktor networking, standard API error models, and multiplatform app update checking.

## Preferences Store (`PreferencesStore`)

Create a platform-backed `PreferencesStore` by passing your app's preferences file name / storage namespace:

```kotlin
val preferencesStore = createPreferencesStore("app_settings.preferences_pb")

val KEY_DOMAIN = stringPreferenceKey("localSectionDomain")
val KEY_ONBOARDING = booleanPreferenceKey("onboardingCompleted")

// Observe reactively:
val domainFlow = preferencesStore.data.map { prefs -> prefs[KEY_DOMAIN] }

// Edit atomically:
preferencesStore.edit { prefs ->
    prefs[KEY_DOMAIN] = "example.esncy.org"
    prefs[KEY_ONBOARDING] = true
}
```

Available typed key helpers: `stringPreferenceKey`, `intPreferenceKey`, `booleanPreferenceKey`, and
`stringSetPreferenceKey`.

> [!IMPORTANT]
> On Android, call `ContextProvider.init(this)` in your `Application.onCreate()` before calling
> `createPreferencesStore(...)`.

* **Android & iOS:** Backed by AndroidX DataStore (stored inside `filesDir` on Android and `NSDocumentDirectory` on iOS).
* **Web (`wasmJs`):** Backed by `localStorage` with keys prefixed by `"$name:"`.

## Base Networking & Error Envelopes

`:omnia-core` provides a platform Ktor engine (`httpEngine` — `Android` on Android, `Darwin` on iOS, `Js` on `wasmJs`),
a lenient shared `omniaJson` serializer, and `createPublicHttpClient()` for unauthenticated requests:

```kotlin
val publicClient = createPublicHttpClient()

val response = publicClient().get("https://example.org/api/status")
```

For `4xx` / `5xx` responses following Omnia's standard JSON error envelope, deserialize directly into
`OmniaErrorEnvelope`:

```kotlin
val envelope = response.body<OmniaErrorEnvelope>()
val code = envelope.error.code       // Machine-readable error code
val message = envelope.error.message // Human-readable message
```

## In-App Updates (`UpdateViewModel`)

`UpdateViewModel` wraps Google Play In-App Updates on Android, the iTunes App Store lookup API on iOS, and a no-op on
`wasmJs` (where `isUpdateAvailable` is always `false`):

```kotlin
val updateState by updateViewModel.state.collectAsState()
val platformContext = getPlatformContext() // from :omnia-ui

LaunchedEffect(Unit) {
    updateViewModel.checkForUpdate(platformContext)
}

// When UpdateUIState.Success(result) has result.isUpdateAvailable == true:
updateViewModel.startUpdateFlow(platformContext)
```

<!-- api-ref
omnia-core:org.esncy.omnia.library.core.platform.PreferencesStore | Cross-platform reactive key-value preferences store
omnia-core:org.esncy.omnia.library.core.platform.createPreferencesStore() | Creates a platform-backed PreferencesStore
omnia-core:org.esncy.omnia.library.core.network.PublicHttpClient | Unauthenticated Ktor HTTP client wrapper
omnia-core:org.esncy.omnia.library.core.network.OmniaErrorEnvelope | Standard API error envelope model
omnia-core:org.esncy.omnia.library.core.exceptions.ConfigurationException | Exception for missing required app settings
omnia-core:org.esncy.omnia.library.core.updates.UpdateViewModel | Multiplatform app update check ViewModel
-->
