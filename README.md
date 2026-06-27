# ISF Shaders for VJ

Computer-vision-inspired ISF fragment shaders for VJ performance, live video processing, and EboSuite-style ISF hosts.

## Shaders

- `Motion Data Mosh.fs` / `Motion Data Mosh.vs` - optical-flow-style persistent frame mosh with keyframe, RGB slip, block jitter, and debug views.
- `CV Flow Smear.fs` - smears moving pixels along estimated local motion.
- `CV Vector Block Mosh.fs` - block-based motion-vector mosh with packet-drop jitter.
- `CV Motion RGB Tear.fs` - motion-gated RGB channel tearing.
- `CV Edge Flow Pixel Sort.fs` - edge and motion driven pixel sorting.
- `CV Flow Divergence Crack.fs` - cracks and splits areas where flow converges or diverges.
- `CV Motion Freeze Shards.fs` - frozen triangular shard updates triggered by motion.
- `CV Optical Feedback Tunnel.fs` - motion-reactive feedback tunnel.
- `CV Temporal Variance Glitch.fs` - glitches areas with high running temporal variance.
- `CV Saliency Warp.fs` - warps salient regions based on edge, saturation, and motion.
- `CV Motion Heat Datamosh.fs` - motion heat controls frame delay, block offsets, and quantization.

## Install

Copy the files from `shaders/` into your ISF user shader folder. For EboSuite on macOS, use the shared EboSuite `ISF/My Shaders` folder.

Then reload or rescan shaders in the host.

## Notes

These are real-time shader approximations of computer-vision glitch techniques. They do not decode codec motion vectors from video files; instead they estimate motion inside ISF using temporal differences, local gradients, persistent buffers, and feedback passes.

The shaders target ISF 2 hosts with support for persistent render passes.

## Provenance

The shader code in this repository was authored for this project with Codex assistance. It uses no bundled third-party assets or datasets. The implementation follows common ISF conventions and EboSuite-compatible pass patterns.
