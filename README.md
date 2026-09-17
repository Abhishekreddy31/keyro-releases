# Keyro — installers

Keyro turns your phone into the key to your computer, and a window onto it. Approve with a
fingerprint; unlock, watch and control from your pocket.

**This repository holds the builds only.** Keyro's source is private. Nothing here is code — just
the installers, so that downloading one does not require a GitHub account.

## Get it

Installers are on the [latest release](https://github.com/Abhishekreddy31/keyro-releases/releases/latest).
These links always point at the newest build:

| Platform | Download |
| --- | --- |
| macOS 12.3+ (Apple silicon and Intel) | [`Keyro-macOS.pkg`](https://github.com/Abhishekreddy31/keyro-releases/releases/latest/download/Keyro-macOS.pkg) |

The Android app is coming to the Play Store.

Windows and Linux are not packaged yet. The capture and unlock pieces exist — the Linux PAM module
is tested against real `libpam` — but neither has an installer, and Windows unlock needs a
credential provider that has not been built.

## Installing on macOS

The package is not signed with an Apple Developer ID yet, so macOS will not open it on a
double-click. Right-click the `.pkg` → **Open** → **Open**, once. After that it installs normally.

It installs the Keyro agent as a background service. There is no terminal step and no window; it
starts with the machine and stays out of the way.

## What it asks for, and why

- **Screen recording**, once, the first time you watch a screen. Without it macOS hands back black
  frames rather than refusing, so Keyro asks up front.
- **Accessibility**, to move the pointer and press keys when you control the machine.

Both are revocable in System Settings, and Keyro degrades honestly if you revoke them.

## Preview

Keyro is a preview. It is used daily on real hardware, but it is not finished: see the release
notes for what each build can and cannot do. Limitations are listed there plainly rather than
left to be discovered.
