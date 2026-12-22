# Auth Module (`:omnia-auth`)

`:omnia-auth` implements **OAuth 2.0 Authorization Code + PKCE (`S256`)** authentication with native platform
cryptography (zero third-party crypto dependencies), persistent token storage via `DataStore`, and a Ktor Bearer
client with automatic token refresh.

## Step 1: Configure `OAuthConfig`

Define your app's OAuth client configuration once:

```kotlin
val oauthConfig = OAuthConfig(
    clientId = "your-oauth-client-id",
    redirectUri = "org.example.app://auth/callback",
    scopes = listOf("your_app_scope"),
)
```

`oauthConfig.callbackScheme` is automatically derived from `redirectUri` (`"org.example.app"`) for iOS
`ASWebAuthenticationSession`.

## Step 2: Create `TokenViewModel` & `AuthenticatedHttpClient`

`TokenViewModel` observes a reactive `domainFlow: StateFlow<String?>` and persists tokens in your app's `DataStore`.
If the configured domain is cleared or switched, `TokenViewModel` automatically logs the user out.

```kotlin
val tokenViewModel = TokenViewModel(
    config = oauthConfig,
    domainFlow = serverDomainFlow,
    dataStore = dataStore,
)

val authClient = createAuthenticatedHttpClient(tokenViewModel)
```

`authClient` automatically attaches `Authorization: Bearer <accessToken>` to outgoing requests, refreshes expired
tokens via `tokenPath`, and logs out if the server rejects a refresh with `400` or `401`.

## Step 3: Launch Browser Login with `AuthLauncher`

```kotlin
val authLauncher = AuthLauncher(
    callbackScheme = oauthConfig.callbackScheme,
    activity = platformContext, // Android Activity/Context (ignored on iOS)
    onCodeReceived = { code -> tokenViewModel.handleCallback(code) },
    onError = { message -> /* show error */ },
)

// Trigger login:
val authorizeUrl = tokenViewModel.startLogin()
authLauncher.launchBrowser(authorizeUrl)
```

> [!TIP]
> On **iOS**, `ASWebAuthenticationSession` delivers the authorisation code directly to `onCodeReceived`. On
> **Android**, Chrome Custom Tabs redirects back to your Activity via deep link — forward the `code` query parameter
> from `intent.data` into `tokenViewModel.handleCallback(code)`.

<!-- api-ref
omnia-auth:org.esncy.omnia.library.auth.OAuthConfig | OAuth 2.0 + PKCE client configuration
omnia-auth:org.esncy.omnia.library.auth.TokenViewModel | ViewModel managing PKCE login and token persistence
omnia-auth:org.esncy.omnia.library.auth.TokenViewModel#startLogin | Generates PKCE verifier/challenge and returns the authorise URL
omnia-auth:org.esncy.omnia.library.auth.AuthenticatedHttpClient | Bearer-authenticated Ktor HTTP client wrapper
omnia-auth:org.esncy.omnia.library.auth.AuthLauncher | Platform-native Custom Tabs / ASWebAuthenticationSession launcher
-->
