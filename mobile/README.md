# Plantify Mobile

React Native app built with Expo for plant disease detection. Users can take a photo or pick one from their gallery; the app sends it to the API and displays the diagnosis with disease details and treatment recommendations.

## Tech stack

- **Framework:** React Native 0.81 + Expo SDK 54
- **Routing:** Expo Router (file-based)
- **Language:** TypeScript
- **Navigation:** React Navigation — bottom tabs + stack
- **Storage:** AsyncStorage (onboarding state, offline cache)

## Setup

```bash
npm install
npm start
```

Scan the QR code with [Expo Go](https://expo.dev/client) on your device, or press `a` for Android emulator / `i` for iOS simulator.

## Screen structure

```
app/
├── welcome.tsx          # Onboarding screen (shown once)
├── (tabs)/
│   ├── home.tsx         # Home — featured diseases feed
│   ├── log.tsx          # Detection history for this device
│   └── _layout.tsx      # Bottom tab navigator
├── camera.tsx           # Camera / image picker
├── scanning.tsx         # Upload + inference in progress
├── results.tsx          # Prediction result summary
└── detection.tsx        # Full disease detail view
```

## Key features

- Camera capture and gallery image picker (`expo-camera`, `expo-image-picker`)
- Offline detection — no-internet fallback screen via `@react-native-community/netinfo`
- Per-device detection history stored on the API
- Haptic feedback on key interactions
- Animated transitions with Reanimated

## Build

Production builds are managed via [EAS Build](https://docs.expo.dev/build/introduction/). Configuration is in `eas.json`.

```bash
# Android
eas build --platform android

# iOS
eas build --platform ios
```
