# Sending and receiving files

Apart from [tap to share](Tap-to-Share), sending works as in LocalSend: devices find each other on the local network and transfer over HTTPS. Duck Share works with LocalSend on Windows, macOS, Linux, iOS and Android.

## Sending

1. Open the **Send** tab.
2. Pick what to send:

   | Button | What it adds |
   |--------|--------------|
   | File | One or more files |
   | Folder | A folder |
   | Media | Photos and videos |
   | Text | A text message |
   | App | An installed app (APK) |
   | Paste | The clipboard contents |

   On mobile you can also use the system **Share** feature to select files.
3. Under **Nearby devices**, tap the receiver. The receiver must be on the same Wi-Fi network.

Next to **Nearby devices** you can search again, send manually to an IP address, open your favorites, and choose the send mode. Long-press a device to trust or block it (see [Trusted and blocked devices](Trusted-and-Blocked-Devices)).

### Send modes

| Mode | Behavior |
|------|----------|
| Single recipient | Sends to one recipient. The selection is cleared after the transfer. |
| Multiple recipients | Sends to several recipients. The selection is kept after the transfer. |
| Share via link | Recipients without Duck Share can download the selected files by opening a link in their browser. |

### Manual sending

If a device does not show up, send to its IP address directly (shown on the receiver's **Receive** tab). If that works, add the device to favorites so it is probed directly.

## Receiving

The **Receive** tab shows "Ready to receive", your device name, IP and port, and how many files you have received. The duck logo animates while waiting.

When a request arrives, the receive page shows who is sending and what. You can accept or decline. If the sender is unknown, the page also asks **Trust this device?** (see [Trusted and blocked devices](Trusted-and-Blocked-Devices)).

### Quick Save

Quick Save on the Receive tab controls when requests are accepted without asking:

| Option | Effect |
|--------|--------|
| Off | Every request asks first |
| Favorites | Requests from favorite (trusted) devices are accepted |
| On | Requests from everyone are accepted |

Trusted devices are always accepted without a prompt, whatever this option says.

### Receive via link

**Receive via link** on the Receive tab serves a web page that devices without Duck Share can use to upload files from a browser. The page supports drag and drop.

### Where files go

Received files are saved to the folder set in Settings → Receive → **Save to folder** (default: Downloads), or to the gallery if **Save media to gallery** is on. With **Save to history** on, received files are listed in the history, with thumbnails for photos and videos. Tap an entry to open the file.

On Android, a "Received..." notification appears when a transfer ends; tapping it opens the file.

## Android: background transfers

On Android the server keeps running when you close the app, and transfers continue in the background with a notification. Sharing from another app via **Share → Duck Share** opens a sheet instead of the full app; see [Tap to share](Tap-to-Share#sending).
