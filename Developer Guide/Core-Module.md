# Core Module (`:omnia-core`)

`:omnia-core` is the Compose-free foundation shared across all Omnia KMP modules. It provides platform-backed
Preferences DataStore, base Ktor networking, standard API error models, and multiplatform app update checking.

## Preferences DataStore

Create a platform-backed `DataStore<Preferences>` by passing your app's preferences file name:

```kotlin
val dataStore = createPreferencesDataStore("app_settings.preferences_pb")
```

> [!IMPORTANT]
> On Android, call `ContextProvider.init(this)` in your `Application.onCreate()` before calling
> `createPreferencesDataStore(...)`.

On iOS, the file is automatically stored inside the app's `NSDocumentDirectory`.

## Base Networking & Error Envelopes

`:omnia-core` provides a platform Ktor engine (`httpEngine` — `Android` on Android, `Darwin` on iOS), a lenient shared
`omniaJson` serializer, and `createPublicHttpClient()` for unauthenticated requests:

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

`UpdateViewModel` wraps Google Play In-App Updates on Android and the iTunes App Store lookup API on iOS:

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
omnia-core:org.esncy.omnia.library.core.platform.createPreferencesDataStore() | Creates a platform-backed Preferences DataStore
omnia-core:org.esncy.omnia.library.core.network.PublicHttpClient | Unauthenticated Ktor HTTP client wrapper
omnia-core:org.esncy.omnia.library.core.network.OmniaErrorEnvelope | Standard API error envelope model
omnia-core:org.esncy.omnia.library.core.exceptions.ConfigurationException | Exception for missing required app settings
omnia-core:org.esncy.omnia.library.core.updates.UpdateViewModel | Multiplatform app update check ViewModel
-->
