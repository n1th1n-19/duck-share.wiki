# Trusted and blocked devices

## Trust this device?

When an unknown device sends you something, the receive screen asks **Trust {name}?**

| Choice | Effect |
|--------|--------|
| Always allow | The device becomes trusted and is also listed under favorites. You are never asked again. |
| Block | The request is declined. Future requests from that device are declined silently. |

## What trust does

Trusted devices:

- send files without a prompt,
- skip your receive PIN,
- have text they share copied to your clipboard ("Copied text from {name}").

Favorites and trusted devices are the same list.

## What blocking does

Requests from blocked devices are declined, and blocked devices are hidden from the nearby list.

## Changing it later

- Long-press a device on the **Send** tab, or
- open **Settings → Receive → Trusted & blocked devices**. The page lists trusted and blocked devices, with **Remove trust** and **Unblock** actions.

## Why it cannot be faked

Trust is tied to the device's TLS certificate fingerprint, so another device cannot pretend to be a trusted one. Trust is only granted from the certificate the device actually connected with, not from the fingerprint it claims in its request (which could be forged with encryption off). The PIN bypass for trusted devices is checked in the Rust server.
