# UI Module (`:omnia-ui`)

`:omnia-ui` provides the shared Compose Multiplatform Material 3 theme, navigation chrome, animated status indicators,
and reusable form/display components.

## Theme (`OmniaAppTheme`)

Wrap your root composable in `OmniaAppTheme` to apply the Omnia colour schemes (Light/Dark + `ContrastLevel.Normal`,
`Medium`, or `High`), Kelson Sans + Lato typography, and extended `MaterialTheme.statusColorScheme` (`success` and
`warning` roles):

```kotlin
OmniaAppTheme(
    darkTheme = isSystemInDarkTheme(),
    contrastLevel = ContrastLevel.Normal,
) {
    // App content
}
```

## Navigation (`OmniaNavigationRail`, `AccountRailItem`, `StepProgressIndicator`)

Implement the `Destination` interface (works directly on `enum class`es) and pass your entries to
`OmniaNavigationRail`:

```kotlin
OmniaNavigationRail(
    destinations = AppDestination.entries,
    selectedDestination = currentDestination,
    onDestinationSelected = { currentDestination = it },
    isVisible = { it.hasPermission },
    isEnabled = { it.isAvailable },
    footer = {
        AccountRailItem(
            userName = userName,
            avatarUrl = avatarUrl,
            subtitle = userRole,
            onLogin = { /* launch OAuth */ },
            onLogout = { /* clear session */ },
            onManageAccount = { /* open account page */ },
        )
    },
)
```

`AccountRailItem` automatically opens its bubble popup to the right or left of the rail depending on which side of the
screen the rail is placed on, and falls back to user initials if no avatar URL is set or while loading.

For multistep onboarding or wizard flows, pass a list of `Destination`s to `StepProgressIndicator`.

## Status Indicators (`StatusIcons` & `StatusRows`)

Implement the `Status` interface to drive **both** compact bento badges and detailed diagnostic rows from the same
status objects:

* **`StatusIcons`**: Animated 2-row bento grid (`1×1`, `1×2`, `2×1`, `2×2` cells), sorted left-to-right by `priority`
  → `width` → `height` descending. Newly introduced badges appear at `1×1`, morph to their target span, glide into
  their sorted slot, and auto-dismiss per item via `hideAfter`.
* **`StatusRows` / `StatusRow`**: Full-width status cards showing `label`, optional leading `icon`, trailing `value`,
  and an aligned trailing chevron for clickable rows. Pass `backgroundColor` to override the card surface while keeping
  `Status.containerColor` for the trailing `value` text.

> [!TIP]
> Statuses displayed in `StatusRow` / `StatusRows` should provide a non-null `Status.value` so each row displays a
> clear state alongside its `label`.

## General Components

* **`DropdownSelector`**: Material 3 exposed dropdown with a smooth top-to-bottom vertical reveal.
* **`TextToggle` & `BooleanTextToggle`**: Segmented single-select text toggles with animated selection tints.
* **`QRCodeImage`**: Renders any string payload as a square QR code using `qrcode-kotlin` and Coil.
* **`getPlatformContext()`**: Returns the current Android `Activity`/`Context` (or `null` on iOS and `wasmJs`) inside Compose.

<!-- api-ref
omnia-ui:org.esncy.omnia.library.ui.theme.OmniaAppTheme() | Root Material 3 theme with ContrastLevel and StatusColorScheme
omnia-ui:org.esncy.omnia.library.ui.navigation.OmniaNavigationRail() | Rounded Material 3 navigation rail with Top/Bottom groups and footer slot
omnia-ui:org.esncy.omnia.library.ui.navigation.AccountRailItem() | Circular avatar rail trigger with auto-positioned account bubble popup
omnia-ui:org.esncy.omnia.library.ui.status.Status | Interface describing status badges and rows
omnia-ui:org.esncy.omnia.library.ui.status.StatusIcons() | Animated 2-row bento grid of status badges
omnia-ui:org.esncy.omnia.library.ui.status.StatusRows() | Vertical stack of full-width status rows
omnia-ui:org.esncy.omnia.library.ui.components.DropdownSelector() | Exposed dropdown menu with top-to-bottom reveal
omnia-ui:org.esncy.omnia.library.ui.components.TextToggle() | Segmented single-select toggle control
omnia-ui:org.esncy.omnia.library.ui.components.QRCodeImage() | Square QR code image composable
-->
