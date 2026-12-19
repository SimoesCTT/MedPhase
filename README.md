# MedPhase


<!-- payhip-funnel -->
> **▶ Get MedPhase ready to use:** [Buy on Payhip — instant download](https://payhip.com/b/nwQ4k?utm_source=github&utm_medium=readme&utm_campaign=MedPhase) · Support: amexsimoes@gmail.com
> Prefer building from source? This repo has you covered — see the install/build docs below.
<!-- /payhip-funnel -->

A phase-domain processing tool for DICOM medical imaging data.

## Paper

[MedPhase: An Open-Source Android Application for Phase-Domain Processing of DICOM Medical Images](paper/medphase.tex) ([PDF](paper/medphase.pdf))

## Features

- Load DICOM files (Explicit VR LE and Implicit VR LE)
- 8-bit, 16-bit, 32-bit integer and float pixel data
- Apply window/level or min-max normalization
- Denoise with:
  - Gaussian blur
  - Median 3×3
  - Non-local means
  - Riemann-zero comb filter
- PSNR comparison against the original
- All processing on-device, no network

## Status

Research and educational tool. **Not a medical device.** Does not diagnose,
treat, cure, or prevent any condition. Do not use for clinical decisions.

## Building

Requires JDK 17+, Android SDK 34.

    ./gradlew assembleDebug

APK lands at `app/build/outputs/apk/debug/app-debug.apk`.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).

## Install

### Download an APK

Download the APK attached to a release on the
[Releases page](https://github.com/SimoesCTT/MedPhase/releases), transfer it to
your Android device if needed, and open it to install (you may need to allow
installing from your browser/file manager). The release workflow attaches a debug APK because the release build type needs the maintainer's local signing keystore, which is not stored in this repository or in CI; a signed release build must be produced locally by the maintainer.

### Build from source

Requirements: Android Studio, or JDK 17 plus the Android SDK.

```bash
git clone https://github.com/SimoesCTT/MedPhase.git
cd MedPhase
./gradlew assembleDebug
```

The debug APK is written under `app/build/outputs/apk/debug/`. You can also
open the project in Android Studio and run/build it from there.
