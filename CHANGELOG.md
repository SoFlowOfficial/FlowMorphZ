# Changelog

## 2.0.0 — 2026-08-22

First FlowMorphZ release.

### Added

- New FlowMorphZ product identity and dedicated interface
- Self-contained local voice-conversion engine with no Applio requirement
- DirectML GPU inference with CPU fallback
- Full-precision ContentVec and RMVPE base models
- Standard RVC v1/v2 `.pth` model compilation
- Optional `.index` retrieval support
- Persistent conversion worker and compiled-model cache
- Fixed-window overlap processing for stable vocals of different lengths
- Pre-model pitch, post-model pitch, pitch stabilization, consonant protection, envelope and mix controls
- Complete JSON preset save/load system
- Timeline-aligned transformed playback and WAV export

### Fixed during release validation

- Removed a cold-start socket timeout that could report failure while the engine was still loading
- Replaced unsafe dynamic voice-model shapes with validated fixed-window models
- Removed an incompatible third-party pitch dependency and added FlowMorphZ's internal phase-vocoder pitch stage
- Added strict model validation and restricted weight-only checkpoint loading

