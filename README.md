# Camera Pro

[![Build & Release Camera Pro APK](https://github.com/OWNER/REPO/actions/workflows/build-and-release.yml/badge.svg)](../../actions/workflows/build-and-release.yml)
![Android](https://img.shields.io/badge/Android-7.0%2B%20(API%2024%2B)-3DDC84?logo=android&logoColor=white)
![CameraX](https://img.shields.io/badge/CameraX-1.4.1-F5B942)
![Config](https://img.shields.io/badge/LMC8.4%20XML-7%20Presets-38D9FF)

**Camera Pro** is an LMC8.4-inspired Android camera app built automatically via **GitHub Actions**. Only your editable assets (`xml_configs/`, `sounds/`, `logo/`, and `package.json`) live in the repo—everything else is generated, compiled, packaged as **APK + RAR**, and published to **GitHub Releases** automatically.

---

## Clean Repo Structure

```text
your-repo/
├── .github/
│   └── workflows/
│       └── build-and-release.yml   # Bash build + APK/RAR + auto GitHub Release
├── logo/
│   ├── logo.png                    # Square launcher logo (auto-resized to all mipmaps)
│   └── logo_round.png              # Round launcher logo
├── sounds/
│   ├── shutter_sound.wav           # Mechanical shutter sound
│   └── focus_beep.wav              # AF lock beep sound
├── xml_configs/                    # 7 bundled LMC8.4 XML filter configs
│   ├── Canon Warm Film.xml
│   ├── DSLR Natural 8K.xml
│   ├── Emerald Enhance.xml
│   ├── iPhone Crisp Tone.xml
│   ├── Pixel HDR Pro.xml
│   ├── Vivid Coastal.xml
│   └── Zeiss Cinema Pro.xml
├── package.json                    # App name, package ID, version & asset paths
└── README.md
```

---

## Features

- **LMC8.4-Style Big Filter Dot** at the top center — tap to pick any built-in XML filter or `Original (No Filter)`
- **7 Built-in XML Filter Configs** stored offline inside the app (`assets/xml_configs/`)
- **Post-Capture Processing** — applies saturation, contrast, brightness, RGB gains, warmth & optical vignette before saving
- **Full Pro Controls** — Flash (`AUTO`/`ON`/`OFF`), Torch, Timer (`3s`/`5s`/`10s`), Grid (`3x3`/`4x4`), EV slider, Zoom pills (`1.0x`/`2.0x`/`5.0x`), pinch-to-zoom, tap-to-focus & front/rear flip
- **Custom Audio** — Uses your `sounds/shutter_sound.wav` and `sounds/focus_beep.wav` (with mute toggle)
- **Save Location** — Saves photos to `Download/camera/IMG_yyyyMMdd_HHmmss_SSS.jpg`

---

## Included XML Filter Presets

| Filter Name | Original XML | Character |
| :--- | :--- | :--- |
| **Canon Warm Film** | `Pro Canon.xml` | Warm golden skin tones, rich reds, filmic contrast |
| **DSLR Natural 8K** | `dslr 2027.xml` / `8k quality.xml` | Natural DSLR tones with subtle optical vignette |
| **Emerald Enhance** | `AutoEnhanced by lher.xml` | Crisp cool-emerald color boost |
| **iPhone Crisp Tone** | `iphone 18 Pro.xml` | Clean Smart HDR style with soft warm highlights |
| **Pixel HDR Pro** | `GoPix.xml` | Punchy HDR clarity, lifted shadows & balanced blues |
| **Vivid Coastal** | `Naval shoot.xml` | High-saturation vibrant outdoor & portrait tones |
| **Zeiss Cinema Pro** | `x300 pro.xml` | Cinematic deep contrast with cool shadows |

---

## Easy Customization

- **Add/Remove XML Filters:** Drop any `.xml` file into `xml_configs/` and push.
- **Change App Name / Version / Package ID:** Edit `package.json` and push.
- **Change Sounds:** Replace `sounds/shutter_sound.wav` or `sounds/focus_beep.wav`.
- **Change Logo:** Replace `logo/logo.png` and `logo/logo_round.png`.

---

## Automatic GitHub Release

Every push to `main` or `master` (or manual run from the **Actions** tab) automatically:
1. Reads metadata from `package.json`
2. Builds the Android project using `xml_configs/`, `sounds/`, and `logo/`
3. Generates **`CameraPro-v1.0.<run_number>.apk`** and **`CameraPro-v1.0.<run_number>.rar`** (APK + XML configs + README)
4. Publishes a **GitHub Release** with **tag**, **title**, **release notes**, and both files attached

> **Important:** Enable **Read and write permissions** under **Settings → Actions → General → Workflow permissions**.
