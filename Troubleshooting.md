# Troubleshooting

## Tap to share

| Problem | What to check |
|---------|---------------|
| Tap does nothing | NFC on in Android settings on both phones. Receiver's screen on and unlocked. Line up the camera ends and hold still for a second. |
| Tap does nothing on a Pixel | Turn off Google's *Tap to Share* under *Settings → Connected devices → Connection preferences → Quick Share*. It takes over NFC. |
| Not sure where to touch | Settings → Tap to share → *Where is NFC on my phone?* |
| No Tap to share section in Settings | The phone has no NFC with host card emulation. |
| Tap is ignored | Tap to share is switched off. Turn it on in Settings or with the Quick Settings tile. |
| "Could not send" / "Could not reach {name}. Are both phones on the same Wi-Fi?" | Both phones must be on the same Wi-Fi. NFC only exchanges the address; the file goes over Wi-Fi. |
| Receiver gets an accept prompt after a tap | Expected if the receiver was locked when tapped, the request came more than 30 seconds after the tap, or *Auto-accept from tapped phones* is off. |
| Tap with a LocalSend phone | LocalSend does not answer the NFC handshake. Use the nearby device list instead. |

## Devices cannot see each other

| Sending | Receiving | Solution |
|---------|-----------|----------|
| Any | Any | Disable AP isolation on your router (guest networks often enable it). |
| Any | Windows | Set your network to "private". Windows is more restrictive on public networks. |
| macOS, iOS | Any | Toggle the "Local Network" permission under "Privacy" in the OS settings. |
| Any | Any | If a VPN is active, allow local/LAN traffic or disable the VPN. |
| Any | Any | Send manually to the receiver's IP address. If that works, add the device to favorites so it is probed directly. |
| Any | Any | Allow Duck Share through your firewall (below). |
| Any | Any | Check that both devices use the default port `53317` and multicast address `224.0.0.167` (Settings → Network, Advanced). |

### Firewall

| Traffic | Protocol | Port | Action |
|---------|----------|------|--------|
| Incoming | TCP, UDP | 53317 | Allow |
| Outgoing | TCP, UDP | Any | Allow |

Linux with `ufw`:

```shell
sudo ufw allow 53317
```

Linux with `firewalld`:

```shell
sudo firewall-cmd --permanent --add-port=53317/tcp
sudo firewall-cmd --permanent --add-port=53317/udp
sudo firewall-cmd --reload
```

## Slow transfers

Use 5 GHz Wi-Fi. Disabling encryption on both devices (Settings → Network → Encryption, Advanced) can also help, at the cost of security.

## Android permissions

Duck Share asks for notifications and NFC during onboarding. If you skipped them, grant them in Android settings. Notifications are needed to see incoming requests and "Received..." messages when the app is closed. See [Privacy and security](Privacy-and-Security#android-permissions) for what each permission is for.

## Installing the APK

If Play Protect warns before installing, tap **More details → Install anyway**. See [Installation](Installation#play-protect-warning).

## Reporting a bug

Open an issue at <https://github.com/n1th1n-19/duck-share/issues>.
