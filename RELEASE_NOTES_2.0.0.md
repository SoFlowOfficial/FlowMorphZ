# FlowMorphZ 2.0.0

FlowMorphZ is now available as a separate, self-contained Windows VST3.

This version does **not** require Applio. It includes a private DirectML/CPU voice engine, full-precision ContentVec and RMVPE processing, standard RVC `.pth` support, optional `.index` support, model caching, host capture, timeline-aligned transformed playback, WAV export, and complete JSON presets.

## Installation

Download and run `FlowMorphZ-VST3-Setup-2.0.0.exe`, then rescan VST3 effects in your DAW. The current installer is not code-signed, so Windows may show an unknown-publisher warning. Verify the included SHA-256 checksum first.

## Important first-use note

The first render with each new `.pth` performs a one-time model compilation. Later conversions reuse the compiled cache and are much faster.

## Verified before publishing

- Clean installation into Program Files
- Flow Studio VST3 scanner recognition
- Host capture transparency and timeline alignment
- Real `.pth` compilation and GPU voice conversion
- Warm persistent-engine reuse
- Project state and JSON preset recall
- Standalone transformed WAV export

See the repository README for the complete setup and usage guide.
