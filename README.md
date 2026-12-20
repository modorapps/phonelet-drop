# Phonelet Drop

**Free Mac app: copy photos, videos, voice recordings and files from your Android phone to your Mac.**
Over Wi‑Fi or a USB cable. No cloud upload, no app on the phone.

![Phonelet Drop on a Mac showing an Android phone's photo albums](screenshot.jpg)

**Download:** [Phonelet Drop 0.1.0 (notarized DMG, 10 MB)](https://github.com/modorapps/phonelet-drop/releases/latest) · or https://phonelet.app/drop

```
brew install --cask modorapps/tap/phonelet-drop
```

## What it does
- See before you copy: albums with thumbnails, videos, audio you can play, and your Downloads, Documents, WhatsApp and Telegram files.
- Drag to Finder, or **Save to Mac** (goes to Downloads). Space bar = Quick Look.
- Read-only: it never deletes or changes anything on your phone.
- Private: files go straight from the phone to your Mac. Nothing goes through our servers.

## Needs
- macOS 14 or newer (Apple Silicon or Intel).
- An Android phone with Developer options on: Wireless debugging (Android 11+) for Wi‑Fi, or USB debugging for a cable.

## Connect your phone
Open Drop and it looks for your phone by itself. The first time it shows a QR code: on the phone open
**Settings ▸ Developer options ▸ Wireless debugging ▸ Pair device with QR code** and scan it.

## Want the whole phone on your Mac?

[![Phonelet on a Mac showing an Android phone](phonelet.jpg)](https://phonelet.app/?utm_source=github&utm_medium=drop)
[Phonelet](https://phonelet.app/?utm_source=github&utm_medium=drop) shows and controls your whole Android phone in a Mac window.

---
Made by [Modor](https://modor.app). Support: support@phonelet.app.
This repository holds releases only. Drop bundles Google's `adb` (Apache 2.0); its notice is inside the app.
