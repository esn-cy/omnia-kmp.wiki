# Firebase Module (`:omnia-firebase`)

`:omnia-firebase` wraps Firebase **Analytics**, **Crashlytics**, and **Performance Monitoring** behind a single
cross-platform API (`OmniaFirebase`) across Android, iOS (`iosArm64`), and Web (`wasmJs`).

## Initialization

Call `OmniaFirebase.initialize(...)` once at app startup:

```kotlin
// Android & iOS (reads google-services.json / GoogleService-Info.plist):
OmniaFirebase.initialize()

// Web (wasmJs):
OmniaFirebase.initialize(
    webConfig = FirebaseWebConfig(
        apiKey = "...",
        authDomain = "your-app.firebaseapp.com",
        projectId = "your-app",
        appId = "...",
        measurementId = "G-...",
    )
)
```

* **Android:** No-op (Firebase is auto-initialized via `google-services.json`).
* **iOS:** Calls `FIRApp.configure()` if no default `FIRApp` is configured yet.
* **Web (`wasmJs`):** Initializes `firebase/app`, `firebase/analytics`, and `firebase/performance` using `webConfig`.

## Performance Monitoring (`FirebaseTrace`)

Use `OmniaFirebase.measure(...)` to automatically start and stop a trace around a block of code, or create a trace
manually with `OmniaFirebase.newTrace(...)`:

```kotlin
val result = OmniaFirebase.measure("pos_checkout") { trace ->
    trace.putAttribute("channel", "pos")
    val response = submitOrder()
    trace.putMetric("item_count", response.items.size.toLong())
    response
}

// Or manually:
val trace = OmniaFirebase.newTrace("online_test_duration")
trace.start()
try {
    runTest()
    trace.putMetric("was_cancelled", 0)
} finally {
    trace.stop()
}
```

## Analytics

```kotlin
OmniaFirebase.logScreenView(screenName = "POS", screenClass = "PosScreen")

OmniaFirebase.logEvent(
    name = "pos_payment_completed",
    params = mapOf(
        "currency" to "eur",
        "amount_cents" to 2500,
        "simulated" to false,
    ),
)

OmniaFirebase.setUserId(userId)
OmniaFirebase.setUserProperty("section", "esncy")
```

## Crashlytics

```kotlin
OmniaFirebase.log("Starting Tap to Pay collection")
OmniaFirebase.setCustomKey("location_id", 1)
OmniaFirebase.recordException(exception)
```

> [!NOTE]
> Firebase does not offer Crashlytics on Web. On `wasmJs`, `recordException(...)` logs to `console.error` and emits a
> non-fatal `exception` Analytics event (`description`, `fatal = false`); `log(...)` and `setCustomKey(...)` are no-ops.

<!-- api-ref
omnia-firebase:org.esncy.omnia.library.firebase.OmniaFirebase | Cross-platform Firebase Analytics, Crashlytics, and Performance entry point
omnia-firebase:org.esncy.omnia.library.firebase.FirebaseTrace | Custom Firebase Performance Monitoring trace
omnia-firebase:org.esncy.omnia.library.firebase.FirebaseWebConfig | Firebase Web configuration for wasmJs initialization
-->
