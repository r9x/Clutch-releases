<p align="center">
  <img src="assets/clutch-logo.png" width="140" alt="Clutch logo">
</p>

<h1 align="center">Clutch</h1>

<p align="center">
  <b>It just happened? Press F10 and it's saved.</b><br>
  Clutch keeps the last seconds of your screen in memory, and saves them with a key or with your voice.<br>
  Then cut the clip, and silence any app in it. Light, fast and written in Rust.
</p>

<p align="center">
  <a href="https://github.com/r9x/Clutch-releases/releases/latest/download/Clutch.exe"><img src="https://img.shields.io/github/v/release/r9x/Clutch-releases?label=download&style=for-the-badge&color=FF4B6A" alt="Download"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f2329?style=for-the-badge&logo=windows" alt="Windows 10 and 11">
  <img src="https://img.shields.io/github/downloads/r9x/Clutch-releases/total?style=for-the-badge&color=1f2329" alt="Downloads">
</p>

---

<p align="center">
  <img src="assets/editor.png" width="100%" alt="Clutch's editor: automatic captions on the picture, and every app has its own sound line">
</p>

## Download

1. Download **[Clutch.exe](https://github.com/r9x/Clutch-releases/releases/latest/download/Clutch.exe)** (25 MB) and run it. It copies itself into its own folder and adds shortcuts to your Desktop and Start menu. You can delete the download afterwards.
2. Play. When something good happens, press **F10**. **F9** takes a picture.
3. Your clips are in the Gallery, and in the **Clutch** folder of your Videos.

Windows may show "Windows protected your PC" the first time, because the app is new and not signed. Click **More info**, then **Run anyway**.

**Clutch updates itself.** New versions download and install on their own, and start the next time Clutch opens. Your settings are kept.

## Features

### Recording
- Saves the last **5 seconds to 10 minutes**, or up to **20 minutes** when they are kept on the disk instead of memory, up to 1440p or the full size of your screen, at up to **240 fps**.
- **Every screen has its own settings**: length, size, frames and quality. Record one screen or all of them.
- **Normal recording** too: start it, and it records until you stop it.
- Uses the video encoder of your graphics card, so your game keeps its frames. H.264, or HEVC and AV1 when your card has them.
- HDR when your screen shows it, and your camera in a corner of the clip.
- **Takes out noise**: keyboard, mouse and fans disappear from your voice.
- Tells you how big a clip will be with your settings.

### Keys and voice
- A key for each screen or for all of them, for clips and for pictures. Side buttons of the mouse work too.
- **Voice words**: teach Clutch your own words in any language, and it saves a clip, takes a picture or opens the Gallery when you say them.
- One sound tells you a clip is saved, another one a picture.

### In-game menu
- **Alt + Z** opens a menu over your game: save a clip, start recording, take a picture, open your newest clips, or switch your microphone, noise removal and camera.
- Switch it on in **Settings > In-game menu**. While it is on, the key opens Clutch instead of the NVIDIA overlay. You can choose another key.

<p align="center">
  <img src="assets/menu.png" width="100%" alt="Clutch's menu over a game">
</p>

### Editor
- **Every app has its own sound line.** Silence Discord, your music or your mic for exactly the seconds you choose, or change its volume.
- Cut the start and the end, take out a piece in the middle, and crop.
- **Automatic captions**, in Arabic too, with a colour for everybody who talks. They are written on your PC. The first time, Clutch downloads what it needs for them (about 600 MB, and 2.4 GB more for the better Arabic).
- **49 filters** with a preview of your own clip: cinema, night vision, comic, sketch, old TV, snow and more.
- **Text, stickers, transitions**, and a zoom that follows your mouse.
- **Tall 9:16** for TikTok, Shorts and Reels, with a blurred background.
- **Save as GIF**.
- **Slow motion or faster**, from 0.25x to 4x, for the whole clip or one part of it. Voices keep their pitch.
- **Pictures**: draw, write, blur and crop, or copy the text out of any part of a picture.
- Save as a new file or over the old one.

<p align="center">
  <img src="assets/filters.png" width="100%" alt="Choosing a filter for a clip">
</p>

<p align="center">
  <img src="assets/picture.png" width="100%" alt="Drawing and writing on a picture">
</p>

### Gallery
- All your clips and pictures in one place, with search, favourites and rename.
- Drag a clip straight into Discord.

### Look
- **20 themes**, dark and light, with your choice of corners, cards and background.
- English and Arabic.

<p align="center">
  <img src="assets/gallery.png" width="100%" alt="Clutch's Gallery">
</p>
<p align="center">
  <img src="assets/themes.png" width="100%" alt="Clutch's themes">
</p>
<p align="center">
  <img src="assets/arabic.png" width="100%" alt="Clutch in Arabic with a light theme">
</p>
<p align="center">
  <img src="assets/recording.png" width="100%" alt="Every screen has its own recording settings">
</p>
<p align="center">
  <img src="assets/hotkeys.png" width="100%" alt="Clutch's hotkeys">
</p>

## System requirements

- Windows 11, or Windows 10 (version 2004 or newer), 64-bit
- A graphics card with an H.264 encoder (NVIDIA, AMD or Intel). Automatic captions need a driver with Vulkan

## Privacy

Your screen, your sound and your voice words stay on your PC and are never uploaded. Clutch goes online to check for updates here, and to download the captions files (from here and from Hugging Face) if you ask for them. An update is installed only when its SHA-256 fingerprint matches the one published with the release.

## Credits

The open-source libraries inside Clutch and their licences are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md), and in the app under **Settings > Open-source licences**.
