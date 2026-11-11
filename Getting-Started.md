# Getting started

## Requirements

- Both devices on the same local network (Wi-Fi or LAN). No internet connection or account is needed.
- For tap to share: two Android phones with NFC (host card emulation) on the same Wi-Fi.
- The other device can run Duck Share or LocalSend.

## The app

On phones, Duck Share has two tabs, **Send** and **Receive**, in a floating pill at the bottom. Settings open from the gear in the top right.

<img src="https://raw.githubusercontent.com/n1th1n-19/duck-share/main/fastlane/metadata/android/en-US/images/phoneScreenshots/1.png" alt="Send tab" width="300" />

## Send something to a phone (tap to share)

1. In any app (Gallery, Files, ...) tap **Share → Duck Share**, or pick files on the **Send** tab.
2. Hold the phones back to back, camera ends lined up.
3. Pull them apart when both vibrate. The file goes over Wi-Fi.

Details: [Tap to share with NFC](Tap-to-Share).

## Send something to any device (LAN)

1. Open the **Send** tab and pick **File**, **Folder**, **Media**, **Text**, **App** or **Paste**.
2. Choose the receiver under **Nearby devices**.
3. The receiver accepts the request (unless it trusts you or has Quick Save on).

Details: [Sending and receiving files](Sending-and-Receiving).

## Receive

Keep Duck Share's **Receive** tab open on desktop, or on Android just keep the screen on and unlocked for taps. The Receive tab shows your device name, IP and port.

## If devices cannot see each other

Allow TCP and UDP port 53317 through your firewall and disable AP isolation on the router. See [Troubleshooting](Troubleshooting).
