# Installation

## Android

Duck Share is distributed as APK files on the [Releases](https://github.com/n1th1n-19/duck-share/releases) page. The website's download button points to the [latest release](https://github.com/n1th1n-19/duck-share/releases/latest). Releases are published as pre-releases.

Duck Share runs on Android 7.0 or newer.

Each release contains one APK per CPU architecture, a universal APK and a checksum file:

| File | Use it for |
|------|------------|
| `duck-share-<version>-arm64-v8a.apk` | Most current phones. Pick this one if unsure. |
| `duck-share-<version>-armeabi-v7a.apk` | Older 32-bit ARM phones |
| `duck-share-<version>-x86_64.apk` | x86_64 devices and emulators |
| `duck-share-<version>-universal.apk` | Any of the above (larger file) |
| `SHA256SUMS.txt` | SHA-256 checksums of the APKs |

To check a download:

```shell
sha256sum -c SHA256SUMS.txt --ignore-missing
```

### Play Protect warning

Duck Share is a new independent app, so Android may warn before installing it. Tap **More details → Install anyway**. Every release is signed with the same Duck Share key, and the release workflow checks each APK against that key before publishing.

### Package name

The Android package is `com.duck.daystack` (debug builds: `com.duck.daystack.debug`). Duck Share installs next to LocalSend; it does not replace it.

### First start

On the first start on Android, an onboarding screen walks you through:

1. Where the NFC spot is on your phone.
2. Permissions: notifications ("Know when a file arrives") and NFC ("Turn on to tap phones together").
3. Naming the phone, and adding the **Tap to share** switch to Quick Settings.

You can change all of these later in Settings.

## Other platforms

The repository can build Duck Share for iOS, macOS, Windows and Linux (see [Building from source](Building-from-Source)), but the release workflow only publishes Android APKs. On other platforms you can also use [LocalSend](https://github.com/localsend/localsend) itself: Duck Share speaks the same protocol, so the two work together. Tap to share is Android only.

## App stores

The repository does not link to any app store listing. Fastlane metadata for Android (description and screenshots) is kept in `fastlane/metadata/android`.
