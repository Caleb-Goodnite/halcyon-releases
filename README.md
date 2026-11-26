# Halcyon OS

A calm, lightweight desktop operating system for everyday computers, old laptops
included. Frosted menu bar, a translucent dock, traffic-light window buttons, and a set
of built-in apps that feel like they belong together.

![Halcyon OS desktop](screenshot.png)

**[Download the latest version](../../releases/latest)** (one `.iso` file, about 1.1 GB).

## What you get

- **Horizon**, the web browser: tabs, bookmarks with a favorites bar, private windows,
  and video that plays (YouTube and nearly any other site), with hardware decoding to
  save battery.
- **Apps** page, **Search** (Super+Space, nothing leaves your computer), **Overview** of
  every open window, and a dock with running-app dots and a Trash.
- **Control Center** for Wi-Fi, Bluetooth, Dark Mode, Low Power Mode, Do Not Disturb,
  brightness and volume.
- **Settings**, **DMS** (check, erase and partition disks), **System Information**,
  **Script Editor** (automate your computer in Python or shell), **Audio Devices**,
  **Printers**, **Music**, **Calculator**, **Text Editor**, **Document Viewer**, Mail,
  Calendar, Contacts and Photos.
- **Privacy**: an orange dot when an app uses the microphone, green for the camera, with
  the app's name. The firewall is on from the start.
- **Battery**: power saving tuned for laptops, and Low Power Mode, which turns itself on
  at 20%.
- **Recovery**: hold **Control-H** while the computer starts to repair the system, reset a
  password, fix a disk, or get help online.

## What you need

- A 64-bit PC (Intel or AMD) from about 2010 or later, BIOS or UEFI. Secure Boot works.
- 2 GB of memory (4 GB is comfortable) and 20 GB of disk space.
- A USB drive of 4 GB or more for the installer. Everything on it is erased.

## Install

1. **Download** `halcyon-<version>-amd64.iso` from the
   [latest release](../../releases/latest).
2. **Make a USB installer** with [balenaEtcher](https://etcher.balena.io/) (Windows, Mac,
   Linux): choose the `.iso`, choose the USB drive, click Flash. On Linux or a Mac you can
   also use `dd`.
3. **Start the computer from the USB drive.** Turn it on and press the boot-menu key
   right away (often F12, F9, F11 or Esc; it varies by maker), then pick the USB drive.
4. **Try it**, then open **Install Halcyon OS** on the desktop and follow the steps.
   Installing erases the disk you choose, so back up first.

## Recovery

Hold **Control-H** (or just Control) while the computer starts. Halcyon opens Recovery
instead of the desktop, where you can:

- **Repair Halcyon**: finish interrupted updates and replace damaged system files.
- **Reset Password** for an account.
- **DMS** to check or repair a disk, **Get Help Online**, and a **Terminal**.

You can also open **Recovery** from the Apps page to restart into it.

## Terms

Halcyon OS is free to download, install and use, on as many computers as you like.

Halcyon is built on [Debian](https://www.debian.org/) and the Linux kernel. Those parts
are free and open-source software under their own licenses (GPL, LGPL, MIT, BSD and
others). Their source code is available from Debian at
[sources.debian.org](https://sources.debian.org/) and, for the exact versions in each
release, [snapshot.debian.org](https://snapshot.debian.org/). On an installed system,
`/usr/share/doc/<package>/copyright` lists each package's license.

Halcyon OS is an independent project, not affiliated with or endorsed by Apple Inc.
