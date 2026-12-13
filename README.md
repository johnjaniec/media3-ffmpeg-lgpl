# media3-ffmpeg-lgpl
LGPLv2.1+ FFmpeg source code archive and build artifacts for AndroidX Media3 1.9.0 audio decoder extension.
# AndroidX Media3 1.9.0 — LGPLv2.1+ FFmpeg Audio Decoder

This repository hosts the exact matching FFmpeg source code archive and automated build configuration used to compile `lib-decoder-ffmpeg-release.aar` under the **GNU Lesser General Public License v2.1 or later (LGPLv2.1+)**.

## Source Code & Prebuilt AAR

The exact FFmpeg source archive (`ffmpeg-media3-1.9.0-lgpl-source.tar.gz`), build metadata (`BUILD_INFO.txt`), and compiled Android Archive (`lib-decoder-ffmpeg-release.aar`) are available on the **[Releases](../../releases)** page.

## Build Configuration

- **AndroidX Media3 Version:** `1.9.0`
- **FFmpeg Branch:** `release/6.0`
- **Android NDK Version:** `27.2.12479018` (16 KB ELF page-size aligned for Android 14 / 15+)
- **Min Android ABI Level:** `21`
- **License:** `LGPLv2.1+` (compiled strictly without `--enable-gpl` or `--enable-nonfree`)
- **Enabled Audio Decoders:** `aac`, `ac3`, `eac3`, `dca`, `mlp`, `truehd`, `mp2`, `mp3`, `flac`, `opus`, `vorbis`, `pcm_mulaw`, `pcm_alaw`

## How It Was Built

The release artifacts are built automatically from source via GitHub Actions using the workflow in `.github/workflows/build-ffmpeg-aar.yml`, which executes AndroidX Media3's official `build_ffmpeg.sh` script followed by `./gradlew :lib-decoder-ffmpeg:assembleRelease`.

## License & Relinking Notice

FFmpeg is licensed under the **GNU Lesser General Public License (LGPL) version 2.1 or later**. In accordance with LGPLv2.1+ requirements:
1. The complete corresponding FFmpeg source code and build scripts are provided in the **[Releases](../../releases)** section of this repository.
2. Users may modify, rebuild, and replace `lib-decoder-ffmpeg-release.aar` with their own compatible LGPL build.
