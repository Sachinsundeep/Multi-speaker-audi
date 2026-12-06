# Multi Speaker Audio (Kotlin + Shizuku)

An Android 12+ (API 31+) Kotlin + Jetpack Compose app that probes your phone's Bluetooth/Audio HAL capabilities and uses Shizuku (`MODIFY_AUDIO_ROUTING`) to request Android's combined media routing across multiple selected audio outputs simultaneously.

## Target Devices
- **Samsung Galaxy A21 / A21s (Android 12, One UI Core 4.1, Bluetooth 5.0)**
- **Motorola Edge 60 Pro (Android 15+, Bluetooth 5.4)**

## Important Hardware Reality
- Android's `AudioManager.setPreferredDevicesForStrategy()` duplicates media audio across multiple outputs **only if the phone's Bluetooth stack and Audio HAL allow those devices to remain active at the same time**.
- On phones whose Bluetooth firmware caps classic A2DP at 1 active speaker, you can still combine **1 Bluetooth speaker + 1 wired/USB-C speaker** via Shizuku, or use the built-in **Diagnostics** panel to see your exact hardware limit.

## Setup Instructions
1. Open the `MultiSpeakerAudio` folder in **Android Studio** (Ladybug / Meerkat or newer) and let Gradle sync.
2. Build & install the app on your phone (`Run > Run 'app'`).
3. Install **Shizuku** on your phone (from Google Play or GitHub).
4. Enable **Developer Options** and **Wireless Debugging**, then start Shizuku via Wireless Debugging.
5. Open **Multi Speaker Audio**, grant **Nearby Devices / Bluetooth** and **Shizuku** permissions.
6. Connect your speakers (e.g., *Stone 193 Pro*, *pTron BT Speaker*), tap **Run Probe**, select your outputs, and tap **Start Routing**.
