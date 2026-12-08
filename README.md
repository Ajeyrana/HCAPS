<div align="center">

# 🎬 hcaps

### *PC-Level Video Clipping & Hinglish Auto-Captioning — 100% Offline on Android*

**Trim horizontal 16:9 footage into vertical 9:16 layouts, generate Hinglish captions on-device, and export up to 4K 60fps — zero cloud uploads, zero subscriptions, zero internet needed.**

[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#installation)
[![Processing](https://img.shields.io/badge/Engine-100%25%20Offline%20On--Device-0A0A0A?style=for-the-badge)](#key-features)
[![Export](https://img.shields.io/badge/Export-Up%20to%204K%2060fps-FF3B30?style=for-the-badge)](#pro-export--subtitles)
[![Version](https://img.shields.io/badge/Release-v0.0.1-6366F1?style=for-the-badge)](#release-notes-v001)

</div>

---

## ⚡ Why hcaps?

Most mobile clipping tools lock basic framing or subtitle exports behind subscriptions or push your raw footage to remote servers. **hcaps** keeps everything local on your phone while giving you structured controls for short-form vertical editing:

* 🔒 **Private by Design:** All speech recognition, reframing, and rendering run locally on-device.
* 🗣️ **Built for Hinglish:** Handles natural code-switched speech, spoken numbers, and custom vocabulary.
* 🎛️ **Desktop-Style Controls:** Multi-track timeline toggles, dedicated speaker crop boxes, and kinetic caption presets on Android.

---

## ✨ Key Features

### 🎙️ 100% Offline Speech-to-Text & Hinglish Captions
* **Hinglish · Fast Model:** Runs on-device transcription tailored for natural Hinglish speech without a network connection.
* **High Accuracy Mode:** Optional **5-beam search** mode for higher transcription precision on trickier audio.
* **Smart Number Formatting:** Converts spoken numbers directly into digits (e.g., *"pandrah sau"* → `1500`).
* **Custom Spelling Help:** Register brand names, technical terms, or creator names (e.g., `GTA`, `Orange Advisors`) to boost recognition accuracy.

### 📐 PC-Level Reframing & Multi-Layout Engine
* **16:9 to 9:16 Split View:** Dedicated **Top Speaker** and **Bottom Speaker** crop boxes paired with a side-by-side live preview across **`Framing`**, **`Editor`**, and **`Split View`** tabs.
* **5 Ready-to-Use Layouts:** Switch seamlessly between **`Split`**, **`Solo`**, **`Trio`**, **`Centered`**, and **`16:9 Clip`**.
* **Precision In/Out Trimming:** Define exact start and end timestamps before running caption generation.

### 🎨 Dynamic Caption Styling & Customization
* **9 Built-in Kinetic Presets:** `Kinetic Slam`, `Kinetic Wave`, `Kinetic Whip`, `Kinetic Pulse`, `Kinetic Box`, `Hormozi Yellow`, `Roast Box`, `Desi Kesari`, and `Negative Headline`.
* **Granular Position & Layout Controls:** Tune caption **Size**, **Up/Down** and **Left/Right** placement (or drag directly on the live preview), and **Words per line**.
* **Visual Toggles:** Customize highlight colors, `ALL CAPS`, `Pop animation`, and automatic `Emojis`.

### 🎞️ Multi-Track Timeline & Audio Mixing
* **4-Track Editor:** Manage independent **`CC`** (Captions), **`V1`** (Video), **`A1`** (Original Audio), and **`A2`** (Background Music) tracks with per-track visibility and mute toggles.
* **Background Music (`A2`):** Import local audio files and balance mix levels with a dedicated volume slider.

### 📤 Pro Export & Subtitles
* **Resolution & Frame Rate:** Render at **HD (720p)**, **Full HD (1080p)**, or **4K (2160p)** in **24 fps**, **30 fps**, or **60 fps**.
* **Codec Options:** Choose **`MP4 · H.264`** for broad device compatibility or **`MP4 · HEVC`** for smaller file sizes.
* **Subtitle & Text Sidecars:** Export standalone **SRT**, **WebVTT**, and plain-text **Transcript** files alongside your video.
* **Quick Share Integration:** Share videos straight from your Android Gallery into **hcaps** to jump straight into editing.

---

## 🗺️ Feature Quick Reference

| Area | Highlights |
| :--- | :--- |
| **Speech & Captions** | Offline Hinglish Fast Model · 5-beam High Accuracy Mode · Smart numbers (`"pandrah sau"` → `1500`) · Custom spelling |
| **Framing & Layouts** | 16:9 → 9:16 crop · Top/Bottom speaker boxes · `Framing`, `Editor`, `Split View` tabs · 5 layouts · In/Out trim |
| **Caption Styling** | 9 kinetic presets · Size, X/Y offset or live drag, words/line · Highlight color, `ALL CAPS`, pop animation, emojis |
| **Timeline & Audio** | 4 tracks (`CC`, `V1`, `A1`, `A2`) with mute/visibility toggles · Local BGM import & volume slider |
| **Export & Formats** | 720p / 1080p / 4K at 24 / 30 / 60 fps · H.264 or HEVC · SRT, WebVTT, Transcript · Android Gallery share intent |

---

## 📲 Installation

1. Download the `.apk` file listed under **Assets** on the release page.
2. Open the APK on your Android device and allow app installation from your browser or file manager if prompted.
3. Launch **hcaps**, import a video (or share one directly from your gallery), and start editing offline.

---

## ⚠️ Release Notes (`v0.0.1`)

* **Initial Public Build:** This is the first public Android release (`v0.0.1`).
* **Local Execution:** Video processing, layout framing, and speech recognition run **100% locally on your device** with no account or internet connection required.
* **Feedback & Bugs:** Found a bug or have a feature idea? Share feedback on the Telegram channel or open an issue in this repository.