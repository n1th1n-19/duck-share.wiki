# Settings

Settings open from the gear on the Send or Receive tab. Options marked "Advanced" only appear when **Advanced settings** (at the bottom) is on. Options marked with a platform only appear there.

Settings marked "Restart server" take effect after restarting the server (Settings → Network → Server). The app shows "Restart the server to apply the settings!" when needed.

## General

| Setting | Notes |
|---------|-------|
| Theme | System, Light, Dark |
| Color | Color scheme: the Duck palette (default), System, OLED or Custom (color picker) |
| Language | System language by default |
| Always on top | Desktop. Not supported on Wayland. |
| Save window position after quit | Desktop, Advanced. Not on Wayland. |
| Minimize to the System Tray/Menu Bar when closing | Desktop platforms with a tray |
| Autostart after login | Desktop |
| Autostart: Start hidden | Desktop, when autostart is on |
| Show Duck Share in context menu | Windows, Advanced |
| Animations | |

## Tap to share

Only shown on Android devices with NFC host card emulation.

| Setting | Default | Notes |
|---------|---------|-------|
| Tap to share | On | "Hold two phones back to back to send the selected files." Also available as a Quick Settings tile. |
| Auto-accept from tapped phones | On | Accept a request without a prompt if it comes from the phone you just tapped. See [Tap to share](Tap-to-Share#auto-accept-from-tapped-phones). |
| Where is NFC on my phone? | | Shows where to touch. |

## Receive

| Setting | Notes |
|---------|-------|
| Quick Save | Accept files from everyone without asking |
| Trusted & blocked devices | Opens the list of trusted and blocked devices. See [Trusted and blocked devices](Trusted-and-Blocked-Devices). |
| Require PIN | Senders must enter this PIN. Trusted devices skip it. Restarts the server. |
| Save to folder | Platforms with a file system. Default: Downloads. |
| Save media to gallery | Platforms with a gallery |
| Auto Finish | |
| Save to history | |
| Verify checksums when receiving files | Advanced |

## Send

Advanced only.

| Setting |
|---------|
| Automatically accept requests in "Share via link" mode |
| Create checksums when sending files |

## Network

| Setting | Notes |
|---------|-------|
| Server | Start, restart or stop the local server |
| Device name | Name other devices see. Can be generated randomly or taken from the system name. |
| Device type | Advanced |
| Device model | Advanced |
| Port | Advanced. Default `53317`. A custom port may stop other devices from finding you. |
| Network | Advanced. All (default) or Filtered: exclude network interfaces with a whitelist or blacklist. Restart the server to apply. |
| Discovery Timeout | Advanced. Default 500 ms. |
| Encryption | Advanced. HTTPS on or off. |
| Multicast address | Advanced. Default `224.0.0.167`. A custom address may stop other devices from finding you. |

## Other

| Entry | Notes |
|-------|-------|
| About | Describes Duck Share and credits LocalSend |
| Privacy Policy | Opens <https://n1th1n-19.github.io/duck-share/privacy.html> |
| Terms of Use | iOS and macOS only |
| Advanced settings | Shows the options marked Advanced |

## Desktop: portable mode and start options

- **Portable mode:** create an empty `settings.json` next to the executable; settings are stored there instead of the default location.
- **Start hidden:** pass `--hidden` to start in the tray only.
