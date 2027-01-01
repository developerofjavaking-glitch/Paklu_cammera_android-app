# Camera Pro

[Build \& Release Camera Pro APK](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fdeveloperofjavaking-glitch%2FPaklu_cammera_android-app%2Factions%2Fworkflows%2Fmain.yml)

**Camera Pro** (`com.procam.bdcreator.aijavadevs`) is a lightweight Android camera app built completely by GitHub Actions (`.github/workflows/main.yml`) from a minimal asset repository.

## Features

- **CameraX 1.4.1 Preview & Capture** using `ResolutionSelector` + `AspectRatioStrategy` (`4:3` / `16:9`)
- **LMC8.4-style Top Filter Dot** with **7 built-in offline XML filters**
- **Custom `.xml` Import** from phone storage (validated on a background thread with 2 MB size limit and filename sanitization)
- **Filter Intensity Slider (0%–100%)** and optional **Watermark (`WM`)** toggle
- **EXIF Metadata Preservation** (Date, SubSec time, Make/Model/Software, Exposure, Exposure Bias, Aperture, Shutter Speed, ISO, Focal Length, Flash, White Balance, and GPS tags)
- **Pro Controls**: Flash (Auto/On/Off), Torch (with failure rollback), Timer (3s/5s/10s), Grid (`3x3`/`4x4`), EV slider, Pinch & Pill Zoom, and Volume Button Shutter (repeat-guarded)
- **OOM-Safe Photo Processing**: in-place watermark drawing, progressive downsampling retry (`4096 → 2560 → 1920 → 1280`), and graceful fallback to original image on low memory
- **Edge-to-Edge UI**: dynamic status bar, display cutout, and navigation bar inset handling with DPI-scaled focus ring
- **Automated Signed APK + RAR Build & GitHub Release Publishing** with Gradle `lint` report artifacts

## Repository Structure

```text
.
├── .github/workflows/main.yml   # Generates the full Android project, builds APK/RAR, runs lint & publishes release
├── logo/                        # App launcher icons (logo.png, logo_round.png)
├── sounds/                      # Optional shutter_sound.wav & focus_beep.wav (guarded if missing)
├── xml_configs/                 # Built-in LMC8.4 XML filter configs
├── package.json                 # App name, applicationId, version, SDK levels, photoSaveSubfolder & asset paths
└── README.md
```

## Versioning

`main.yml` reads `version` (`MAJOR.MINOR.PATCH`) from `package.json` and builds unique release tags as:

```text
v${MAJOR}.${MINOR}.${GITHUB_RUN_NUMBER}
```

## Persistent Release Signing (Recommended)

To allow seamless in-place APK updates across builds, add these **GitHub Repository Secrets**:

- `KEYSTORE_BASE64` — Base64-encoded `.jks` keystore file
- `KEYSTORE_PASSWORD` — Keystore password
- `KEY_ALIAS` — Signing key alias
- `KEY_PASSWORD` — Signing key password

If secrets are not configured, the workflow generates a temporary keystore with a random masked password and emits a warning.
