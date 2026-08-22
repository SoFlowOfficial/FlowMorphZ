<p align="center">
  <img src="assets/flowmorphz-logo.png" width="112" alt="Flow Studio logo">
</p>

<h1 align="center">FlowMorphZ</h1>

<p align="center">
  A fast, private GPU voice-morphing VST3 for Windows.<br>
  Load an RVC voice model, capture a vocal from your DAW, and transform it locally—without installing Applio.
</p>

<p align="center">
  <a href="https://github.com/SoFlowOfficial/FlowMorphZ/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/SoFlowOfficial/FlowMorphZ?style=for-the-badge&color=29a9c2"></a>
  <a href="https://github.com/SoFlowOfficial/FlowMorphZ/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/SoFlowOfficial/FlowMorphZ/total?style=for-the-badge&color=65d0bd"></a>
  <img alt="Windows x64" src="https://img.shields.io/badge/Windows-10%2F11_x64-2c8f9b?style=for-the-badge">
  <img alt="Free closed-source" src="https://img.shields.io/badge/License-Free_Closed--Source-252e36?style=for-the-badge">
</p>

<p align="center">
  <a href="https://github.com/SoFlowOfficial/FlowMorphZ/releases/latest"><strong>Download FlowMorphZ</strong></a>
  &nbsp;•&nbsp;
  <a href="#installation">Installation</a>
  &nbsp;•&nbsp;
  <a href="#how-to-use">How to use</a>
  &nbsp;•&nbsp;
  <a href="https://discord.gg/FUMfmM7y9">Community</a>
</p>

![FlowMorphZ interface](assets/flowmorphz-ui.png)

## What is FlowMorphZ?

FlowMorphZ is a native VST3 effect that captures vocals from the host timeline and transforms them with standard RVC `.pth` voice models. Its conversion engine, pitch analysis, model cache, and audio processing are bundled with the installer, so users do not need Applio, Python, or a separate AI package.

All voice processing runs locally on the computer. FlowMorphZ does not upload vocals or voice models.

## Highlights

- DirectML GPU acceleration with automatic CPU fallback
- Full-precision ContentVec and RMVPE processing
- Standard RVC v1/v2 `.pth` inference models
- Optional matching `.index` support
- One-time safe model compilation and reusable GPU-ready cache
- Persistent engine for fast repeat conversions
- Pre-model and post-model pitch control
- Pitch stabilization, consonant protection, envelope matching, character and mix controls
- Untouched source capture retained for clean reprocessing
- Host-timeline-aligned transformed playback
- Timeline-length 24-bit WAV export
- Complete `.flowmorphz.json` presets
- Compatible with Flow Studio, FL Studio, REAPER, and other Windows VST3 hosts

## Requirements

- Windows 10 or Windows 11, x64
- A DAW with VST3 effect support
- Approximately 1.3 GB of free disk space after installation
- DirectX 12-capable GPU recommended
- A compatible RVC inference `.pth` model

NVIDIA, AMD, and Intel DirectX 12 GPUs can use the DirectML path. A CPU compatibility path is included, but conversion will be slower.

## Installation

1. Open the [latest release](https://github.com/SoFlowOfficial/FlowMorphZ/releases/latest).
2. Download `FlowMorphZ-VST3-Setup-2.0.0.exe`.
3. Optionally verify its SHA-256 value against `SHA256SUMS.txt`.
4. Run the installer.
5. Rescan VST3 plug-ins in your DAW.
6. Look for **FlowMorphZ** under **Flow Studio**.

The installer places the VST3 in the standard system VST3 folder and the private engine under `C:\Program Files\Flow Studio\FlowMorphZ`.

The current installer is not code-signed. Windows SmartScreen may show an unknown-publisher warning; verify the checksum before continuing.

## How to use

1. Record or import a clean vocal in your DAW.
2. Insert **FlowMorphZ** as an effect on that vocal's mixer track.
3. Press **Load .PTH Model** and select an RVC voice model.
4. Optionally press **Load .Index** and select its matching index.
5. Press **Arm Capture**.
6. Play the vocal section in the DAW. FlowMorphZ captures only while the host transport is moving.
7. Stop playback, then press **Render Voice**.
8. Rewind and play the DAW timeline to hear the transformed vocal in place.
9. Adjust the controls and render again whenever needed.

The first render with a new `.pth` compiles that model once into FlowMorphZ's private ONNX cache. Later renders reuse it. On the development RTX 2070 test system, a clean first use including compilation completed in about 33 seconds and the same warm conversion completed in about 2.4 seconds. Results vary with hardware and vocal length.

## Presets

**Save Preset** stores the selected model path, optional index path, and every FlowMorphZ control in a `.flowmorphz.json` file. Captured vocals and converted audio are never embedded in preset files.

Use **Load Preset** to recall the setup. If a friend uses the preset, their model and index files must exist at the saved locations or be selected again.

## Model compatibility

FlowMorphZ supports standard RVC v1/v2 inference checkpoints. Training checkpoints, damaged files, and unrelated PyTorch `.pth` files are rejected. Voice-model creators may place separate terms on their models; only use models and source voices you have permission to use.

## Is the source code in this repository?

No. FlowMorphZ is free to download and use, but it is not open source. This public repository contains the download page, documentation, checksums, screenshots, and issue tracker only. GitHub automatically adds “Source code” archives to every release; those archives contain only these public documentation files, not the plug-in or engine source.

## Support

- Report reproducible bugs through [GitHub Issues](https://github.com/SoFlowOfficial/FlowMorphZ/issues)
- Join the [YGS Discord community](https://discord.gg/FUMfmM7y9)
- Read [SUPPORT.md](SUPPORT.md) before filing a conversion problem

## License

FlowMorphZ is free closed-source software. See [LICENSE.md](LICENSE.md) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

