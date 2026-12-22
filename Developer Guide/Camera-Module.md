# Camera Module (`:omnia-camera`)

`:omnia-camera` provides cross-platform camera permission handling, live camera preview, torch/flash control, and
continuous MLKit barcode/QR scanning (CameraX on Android, AVFoundation + `MLKitBarcodeScanning` on iOS).

## Basic Usage

Create a `CameraScanViewModel` with your scan callback (and optional `BarcodeFormat` filter), then wrap
`CameraScanner` inside `CameraPermissionHandler`:

```kotlin
val cameraViewModel = remember {
    CameraScanViewModel(
        onBarcodesScanned = { barcodes ->
            // Handle raw barcode/QR strings
        },
        formats = setOf(BarcodeFormat.QR_CODE, BarcodeFormat.CODE_128),
    )
}

val hasFlash by cameraViewModel.hasFlashUnit.collectAsState()
val isFlashOn by cameraViewModel.isFlashOn.collectAsState()

CameraPermissionHandler(
    onPermissionGranted = {
        Box(modifier = Modifier.fillMaxSize()) {
            CameraScanner(
                cameraScanViewModel = cameraViewModel,
                modifier = Modifier.fillMaxSize(),
            )
            if (hasFlash) {
                IconButton(onClick = { cameraViewModel.toggleFlash() }) {
                    // Torch toggle icon
                }
            }
        }
    },
    onPermissionDenied = {
        Text("Camera permission is required to scan codes.")
    },
)
```

## Supported Formats

`BarcodeFormat` supports `CODE_128`, `QR_CODE`, `AZTEC`, `EAN_13`, `EAN_8`, and `PDF417` (defaulting to
`BarcodeFormat.Default`: `CODE_128`, `QR_CODE`, and `AZTEC`).

> [!NOTE]
> On Android, `CameraScanViewModel.onCleared()` automatically closes the MLKit scanner and shuts down its background
> executor. On iOS, `CameraScanner` automatically manages `AVCaptureSession` start/stop via `DisposableEffect`.

<!-- api-ref
omnia-camera:org.esncy.omnia.library.camera.BarcodeFormat | Supported 1D and 2D barcode symbologies
omnia-camera:org.esncy.omnia.library.camera.CameraPermissionHandler() | Cross-platform camera permission request wrapper
omnia-camera:org.esncy.omnia.library.camera.CameraScanViewModel | ViewModel managing camera setup, torch state, and MLKit scanning
omnia-camera:org.esncy.omnia.library.camera.CameraScanner() | Live camera preview composable
-->
