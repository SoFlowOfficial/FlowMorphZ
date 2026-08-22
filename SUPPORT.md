# FlowMorphZ support

## Before reporting a conversion problem

1. Confirm the DAW is running the 64-bit VST3 named **FlowMorphZ** by **Flow Studio**.
2. Confirm the selected file is an RVC v1/v2 inference `.pth`, not a training checkpoint.
3. Test without an `.index`, then add only the matching index for the model.
4. Wait for the first-use model compilation to finish. Later conversions should be substantially faster.
5. Keep the DAW transport playing while FlowMorphZ is armed.
6. Try a short, clean, dry vocal region without a beat routed into the same effect.
7. Update the GPU driver and restart the DAW.

## Include in a bug report

- FlowMorphZ version
- DAW and DAW version
- Windows version
- CPU and GPU
- Exact status/error text
- Whether the problem happens without an `.index`
- Whether the model works in another RVC-compatible application
- Reproduction steps

Do not upload copyrighted songs, private voice models, or recordings you do not have permission to share.

For community help, join the [YGS Discord](https://discord.gg/FUMfmM7y9).

