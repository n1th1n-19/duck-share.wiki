# Differences from LocalSend

Duck Share is based on LocalSend 1.18.2 and stays protocol-compatible with it. Changes on top of LocalSend:

## Android

- Tap to share: hold two phones together to send, over NFC. See [Tap to share](Tap-to-Share).
- Receive with the app closed; the tap wakes the app in the background.
- Send from the share sheet without opening the app. The sheet shows send progress; hiding it keeps sending, "Open Duck Share" shows the transfer.
- Vibration and notifications when phones touch and when a transfer ends; the notification opens the received file.
- Quick Settings tile to turn tap to share on or off.
- Closing the app no longer stops the server.
- First-start onboarding with permissions and a Quick Settings shortcut.
- Shows where the NFC antenna sits on your phone (exact on Android 14+).
- The app no longer forces the highest screen refresh rate.

## All platforms

- Trusted devices (favorites) are auto-accepted, skip the PIN and get shared text copied to the clipboard.
- Block devices: their requests are declined and they are hidden from the nearby list.
- History shows photo and video previews and opens received files, also from the gallery.
- New design: Pond blue theme, Nunito font, Send/Receive pill navigation, settings behind the gear.
- New duck logo, animated while waiting to receive.
- About page describes Duck Share and credits LocalSend. The donation entry is removed from settings.
- Website with a privacy policy, linked from the app.

## Name and identifiers

| | LocalSend | Duck Share |
|-|-----------|------------|
| App name | LocalSend | Duck Share |
| Android package | LocalSend's | `com.duck.daystack` |
| Protocol, port, multicast group | LocalSend protocol, 53317, 224.0.0.167 | Same |

Internal identifiers are kept on purpose to make merging upstream changes easier: Dart package `localsend_app`, Kotlin package `org.localsend.localsend_app`, method channel names, settings keys (`ls_*`) and Rust crate names, including the `localsend-cli` binary.

## Releases

Duck Share releases are versioned after the LocalSend base, for example `v1.18.2-duck.5`, and publish Android APKs only.
