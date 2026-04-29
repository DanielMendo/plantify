# Android Releases

Pre-built APK files for direct installation on Android devices (sideloading), without going through the Play Store.

## Installation

1. Download the APK file to your Android device
2. Go to **Settings → Security** and enable **Install unknown apps** for your browser or file manager
3. Open the APK and tap **Install**

## Available releases

| File | Version | Date |
|---|---|---|
| `plantify-v1.0.0.apk` | 1.0.0 | 2026-04-28 |

## Building a new release

Releases are built via [EAS Build](https://docs.expo.dev/build/introduction/). From the `mobile/` directory:

```bash
eas build --platform android --profile preview
```

Once the build finishes, download the `.apk` from the Expo dashboard and place it here following the naming convention `plantify-vX.Y.Z.apk`.
