# Maska

**Masks, 3D avatars, new backgrounds and a changed voice for streams and calls, on Windows and Linux.**

[**Download**](https://github.com/nevidomyi/maska-releases/releases) ·
[Windows setup](#windows-10-and-11) · [Linux setup](#linux) · [Problems](#if-something-does-not-work) ·
[Report a bug](https://github.com/nevidomyi/maska-releases/issues/new/choose)

![The Maska window: a 3D avatar in a space station repeats the head and face of the person at the webcam](images/window.png)

Maska takes your webcam and microphone and gives other programs two virtual devices. Discord, OBS, Zoom or a browser use
them like ordinary ones:

- **Maska Camera**: the picture with the mask, avatar or background;
- **Maska Microphone** (on Windows, "CABLE Output" of VB-CABLE): your voice with the chosen effects.

## What it can do

- **3D avatars**: 35 characters that repeat your head, eyes, eyebrows and mouth, and your arms or whole body if you want.
  Your own `.vrm` models work too.
- **Living objects**: 32 of them (a watermelon, a cake, a pizza, a snowman…) that wear your real eyes and mouth. They sway,
  dance and jump on a hotkey.
- **Backgrounds**: blur your room, cut yourself out, or stand in front of a picture, GIF or video.
- **Your own masks** from any picture.
- **Voice**: 61 presets (characters, creatures, scenes) and 25 sliders for pitch, timbre, echo, robot and more, with
  noise suppression.
- **Updates itself** when a new version comes out.

![Twenty of the characters: ten avatars and ten living objects](images/characters.png)

The app's interface is in **Ukrainian**. This page gives the names of buttons in English with the Ukrainian ones next to
them.

## Requirements

| | |
|---|---|
| System | Windows 10 or 11, 64-bit; or 64-bit Linux with PipeWire (made and tested on Ubuntu 26.04) |
| Graphics | a graphics card with a working driver (WebGL 2) |
| Disk | about 1 GB with the avatars |
| Devices | a webcam; a microphone for the voice |

The Windows version is new: it passes automatic tests, but has not been tried with a real webcam yet. Reports are welcome.

## Windows 10 and 11

1. Download `Maska-Setup-<version>.exe` from [Releases](https://github.com/nevidomyi/maska-releases/releases) and run it. It
   needs no administrator. The installer is not signed, so Windows may warn about an unknown publisher: choose
   "More info" → "Run anyway".
2. The installer asks whether to set up the virtual camera and microphone. Press **Yes**; Windows asks for an administrator
   once.
3. Restart Discord or OBS and choose the camera **Maska Camera** and the microphone **CABLE Output**.

If you said No, the same is in the app: "Camera" (Камера) → "Enable" (Увімкнути) and "Voice" (Голос) → "Install"
(Встановити). If the microphone does not appear, restart the computer.

The microphone is **VB-CABLE** by VB-Audio: [www.vb-cable.com](https://www.vb-cable.com). VB-CABLE is a donationware, all
participations are welcome.

To remove Maska, use Windows Settings → Apps. The virtual camera goes with it; VB-CABLE stays, because other programs may
use it, and has its own entry in the same list.

## Linux

**Ubuntu, Debian (recommended):**

```sh
sudo apt install ./maska-desktop_<version>_amd64.deb
```

Then start **Маска** from the applications menu.

**Any distribution (AppImage):**

```sh
chmod +x Maska-<version>-x86_64.AppImage
./Maska-<version>-x86_64.AppImage
```

**The virtual camera** needs the v4l2loopback kernel module:

```sh
sudo apt install v4l2loopback-dkms
sudo modprobe v4l2loopback video_nr=42 card_label="Maska Camera" exclusive_caps=1
```

To load it at every start of the computer:

```sh
echo v4l2loopback | sudo tee /etc/modules-load.d/v4l2loopback.conf
echo 'options v4l2loopback video_nr=42 card_label="Maska Camera" exclusive_caps=1' | sudo tee /etc/modprobe.d/v4l2loopback.conf
```

The microphone needs nothing extra: Maska creates it while it runs.

To remove Maska: `sudo apt remove maska-desktop`, or delete the AppImage.

## First start

The 3D avatars are downloaded from their original sources the first time the app starts, about 400 MB in the background.
The one you pick is downloaded first. The tabs, from left to right:

| Tab | What is there |
|---|---|
| Mask (Маска) | avatars, living objects, your own masks ("+") |
| Background (Тло) | pictures, GIFs and videos |
| Camera (Камера) | what to show (the room, a blurred room, only your head, you cut out), the webcam, mirroring |
| Motion (Рух) | tracking of the face, arms or whole body, how calm and heavy the motion is, hotkeys |
| Voice (Голос) | presets, sliders, hearing yourself |
| Other (Інше) | light or dark theme, updates, logs |

![The Voice tab with an avatar in a cyberpunk city](images/voice.png)

## Updates

Maska checks this page after it starts and every 6 hours. When there is a new version, press "Update" (Оновити). On Windows
and with the AppImage nothing else is needed; the `.deb` asks for your password. The check can be switched off in
"Other" (Інше). What changed is written in each [release](https://github.com/nevidomyi/maska-releases/releases).

## Privacy

The picture and the sound are processed on your computer and are not sent anywhere. The app goes online only to check for
and download updates (GitHub) and to download the avatar models (GitHub, Hugging Face, Arweave, Pinata). There are no
accounts, ads or usage statistics.

## If something does not work

| Problem | What to do |
|---|---|
| Discord or OBS does not list Maska Camera | Restart that program completely. On Windows check that the camera is enabled in "Camera" (Камера); on Linux check that the module is loaded: `lsmod \| grep v4l2loopback` |
| "The camera is busy" (Камеру зайняла інша програма) | Another program uses your real webcam. Choose Maska Camera in it |
| The Windows "Camera" app does not show Maska Camera | It does not support this kind of virtual camera. Discord, OBS, Zoom and browsers do |
| Others hear your ordinary voice | Choose Maska Microphone (Windows: CABLE Output) in the program you talk in |
| Your own sound is gone after installing (Windows) | Windows may have switched to the new device. Settings → System → Sound: choose your speakers as the output |
| The picture is slow | Update the graphics driver; close other programs that use the graphics card |
| The background is not visible | The ordinary mode shows your room. In "Camera" (Камера) choose another mode |

Otherwise [report it](https://github.com/nevidomyi/maska-releases/issues/new/choose). In the app press "Other" (Інше) →
"Copy details" (Скопіювати подробиці) and paste the text there; look through it first, it can contain file paths with
your user name.

## About this repository

It holds the released packages and this page; the source code is not public. The authors of the avatars and the
open-source components are in [CREDITS.md](CREDITS.md).
