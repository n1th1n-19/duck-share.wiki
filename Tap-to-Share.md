# Tap to share with NFC

Tap to share sends files by holding two Android phones back to back. NFC is only used for a short handshake; the file itself goes over Wi-Fi with the normal LocalSend protocol.

## Requirements

| Requirement | Details |
|-------------|---------|
| Platform | Android only, on both phones |
| Hardware | NFC with host card emulation (HCE). Duck Share checks for `android.hardware.nfc.hce` and an NFC adapter; without them the Tap to share settings are hidden. |
| NFC | Turned on in Android settings, on both phones |
| Network | Both phones on the same Wi-Fi |
| Receiver | Screen on and unlocked. Duck Share may be closed. |
| Tap to share switch | On (default). Toggle it in Settings or the Quick Settings tile. |

The Android emulator has no NFC, so tap to share cannot be tested there.

## Sending

From another app:

1. Tap **Share → Duck Share**. A sheet slides up: *Hold near another phone*.
2. Hold the phones back to back, camera ends lined up.
3. Pull them apart when both vibrate. The sheet shows the progress, then **Sent**. Tap more phones to send to them too.

On the sheet, **Hide** (or Back) keeps sending in the background, and **Open Duck Share** shows the transfer in the app.

From inside Duck Share: select files on the **Send** tab ("Pick something, then hold your phone near another") and tap another phone. It works the same way.

## Receiving

Nothing to do: keep the screen on and unlocked. Duck Share may be closed.

| Moment | What the receiving phone does |
|--------|-------------------------------|
| Phones touch | Vibrates once its reply has been sent. If no Duck Share UI is visible, it starts the app in the background. |
| Upload request arrives | Accepted without a prompt if it comes from the phone that was just tapped (see below). |
| Transfer done | Vibrates again and shows a "Received..." notification. Tapping it opens the file. |

If a request needs a decision and the app has no UI open, a notification ("{name} wants to send you something. Tap to review.") opens the receive page.

## Auto-accept from tapped phones

The setting **Auto-accept from tapped phones** is on by default. A request skips the prompt only if all of this holds:

- It arrives within 30 seconds of the tap.
- The receiving phone was unlocked when tapped.
- The request's TLS certificate matches the phone that was tapped.
- The tap has not been used yet (each tap allows one auto-accept).

Taps from a locked phone, and requests from a device that was not tapped, show the normal accept prompt. A tap on a locked phone does not wake the app in the background.

## What happens on each side

```
Sender (reader mode)                     Receiver (card emulation)
--------------------                     -------------------------
SELECT AID F04C4F43414C53454E44   --->   answers 9000 if it has an identity
exchange command {v, f}           --->   records the tap (sender fingerprint, locked/unlocked)
                                  <---   identity {v, a, f, p, h, i} + 9000
vibrate                                  vibrate, start app in background if no UI is visible
connect to one of the IPs, pinned
to the received fingerprint       --->   normal LocalSend register + upload session
```

- The receiver emulates an NFC card using Android host card emulation, AID `F04C4F43414C53454E44` (`F0` + "LOCALSEND").
- Its answer is its identity: device name, certificate fingerprint, port, whether it uses HTTPS, and up to three local IPv4 addresses (read at the moment of the tap, Wi-Fi first), at most 240 bytes.
- The sender reads it in NFC reader mode, then connects over HTTPS pinned to that fingerprint and starts a normal transfer. It only dials private, link-local or CGNAT addresses.
- The touch takes well under a second, so the phones can be apart while the file transfers.

Because the fingerprint comes from physical contact, the connection is harder to intercept than one found through LAN discovery.

## Where to touch

Settings → Tap to share → **Where is NFC on my phone?** shows the spot on the back of your phone. On Android 14 and newer the position is read from the phone (`NfcAdapter.getNfcAntennaInfo`). On older versions it is an estimate: NFC is usually in the upper middle of the back, so slide the phones slowly until they buzz.

## Turning it on or off

- Settings → Tap to share → **Tap to share**
- The **Tap to share** tile in Quick Settings (onboarding offers to add it)

Turning it off also disables the card emulation service, so the phone no longer answers taps.

## Pixel phones

Google's own *Tap to Share* (Quick Share) competes for NFC. Turn it off under *Settings → Connected devices → Connection preferences → Quick Share* if taps are unreliable.

## Limits

- Tap to share needs Duck Share on both phones. A LocalSend phone does not answer the NFC handshake; use the normal [LAN flow](Sending-and-Receiving) instead.
- The file still travels over Wi-Fi. If the phones are not on the same network, the sender shows "Could not reach {name}. Are both phones on the same Wi-Fi?".
