# Maska releases

Maska (called Lychyna in 0.7.0) puts masks, 3D avatars and new backgrounds on your webcam picture and changes your
voice, for streams and calls. It offers two virtual devices that OBS, Discord, Zoom or a browser use like ordinary ones:

- **Maska Camera** — the webcam picture with the mask, avatar or background;
- **Maska Microphone** — your voice with the chosen effects.

This repository only holds the release files (the app's interface is in Ukrainian; the names of buttons are given here in English). It runs on Windows 10 and 11
and on Linux (tested on Ubuntu 26.04 with PipeWire).

## Download

Get the newest files from **[Releases](https://github.com/nevidomyi/maska-releases/releases)**.

### Windows 10 and 11

Run `Maska-Setup-<version>.exe`; it needs no administrator. The installer is not signed, so Windows may warn about an
unknown publisher ("More info" → "Run anyway"). The app updates itself: "Updates" → "Update" (Оновлення → Оновити).

- **Camera**: "Camera" → "Enable" (Камера → Увімкнути) (asks for an administrator once), restart Discord or OBS, choose "Maska Camera".
- **Voice**: install [VB-CABLE](https://vb-audio.com/Cable/) (donationware by VB-Audio), restart the computer, choose the
  microphone "CABLE Output" in Discord or OBS.

### .deb (Ubuntu, Debian) — recommended

```sh
sudo apt install ./maska-desktop_<version>_amd64.deb
```

Then start **Маска** (Maska) from the applications menu. The app updates itself: "Updates" → "Update" (Оновлення → Оновити) (it asks for your
password to install the new package).

### AppImage (any distribution)

```sh
chmod +x Maska-<version>-x86_64.AppImage
./Maska-<version>-x86_64.AppImage
```

The AppImage replaces itself when you choose "Update".

## The virtual camera on Linux

The camera needs the v4l2loopback kernel module:

```sh
sudo apt install v4l2loopback-dkms
sudo modprobe v4l2loopback video_nr=42 card_label="Maska Camera" exclusive_caps=1
```

The microphone needs nothing extra: Maska creates it with PipeWire/PulseAudio while it runs.

## First start

The 3D avatars are downloaded from their original sources the first time the app starts (about 400 MB in total,
in the background); an avatar you pick is downloaded first.
