# VIOLYNK

![A traveller before a glowing padlock ringed with blue light](hero.jpg)

**[Download for Windows](https://github.com/Violinet-tech/violynk/releases/latest)** · [violynk.violinettech.ai](https://violynk.violinettech.ai) · [Slides](docs/slides.html) · [User guide](docs/USER-GUIDE.md)

One desk for your computers and your phone. Send files, share the clipboard, show or watch a screen, and use one mouse and keyboard across your machines.
VIOLYNK is an early release for Windows 10 and 11 (64-bit).

## What you can do

- **Send files** between your computers.
- **Share the clipboard**, text and pictures.
- **See notifications** from your other computer.
- **Open shared folders** you choose, read-only or writable.
- **View or show a screen**, and take control when the other side allows it.
- **One mouse and keyboard** across your screens.
- **Wake a computer** over your network, and use your phone's browser as a remote.
- **Terminal and agents:** open a command line on your other computer, or ask its assistant.
- **ComfyUI:** choose which of your computers runs a job. ComfyUI itself is installed separately.
- **GPU sharing** is a paid feature; it needs a licence that includes it.

## Your privacy

- No account and no cloud are needed. An optional VIOLINET Tech sign-in only adds your device list.
- Computers pair by comparing a six-digit code on both screens. The link is encrypted and signed.
- A new pairing starts with the available features on. Switch any of them off, separately in each direction, or pick a smaller mode such as Minimal (send files only).
- Features that can act on your computer ask before they do.

## How computers connect

VIOLYNK uses a direct network cable first, then your home network, and Tailscale if you have it.

## Install

1. Download `VIOLYNK-Setup-0.6.5.exe` from the latest release.
2. Run it. The installer is not code-signed yet, so Windows SmartScreen may warn: choose **More info**, then **Run anyway**.
3. Windows asks once for permission to set up firewall rules.
4. Install VIOLYNK on the second computer, open both, and pair them.

To remove VIOLYNK, use **Installed apps** in Windows. Your paired devices and settings are kept for a later install.

## Not included yet

Android app, iPhone app, phone calls and messages, phone photos and files, camera and sound. Extending your desktop onto another computer is not included: it needs a virtual display driver.

## Help

Open **Ask VIOLYNK** inside the app, or report a problem on the Issues tab.

---

© VIOLINET Tech. All rights reserved. The installer includes Node.js and Electron under their own licences.
