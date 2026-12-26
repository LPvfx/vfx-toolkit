# Radar

A weekly digest of generative AI, computer vision and ML that matters for VFX,
CG, realtime and projection work. It favours things with open code or weights
you can actually try.

- **[watchlist.md](watchlist.md):** the short list of things worth trying, plus weekend projects.
- **Editions:** one file per week, newest first. The baseline is a full sweep; the weekly files only cover what's new.
- DCC MCP servers are tracked in the llm-dev repo (`mcp/README.md`).

A scheduled Claude task runs every Saturday morning. It researches the past
week, writes the new edition here, updates the watchlist, commits, and posts a
short summary as a Claude chat.

## Editions

- [2026-12-26](2026-12-26.md): splats on the Mac. Apple FLiTo turns a photo into a splat in ~3 s on Apple Silicon (research licence). metal-gauss 0.3.0 and metalsplat 0.4.0 make Metal splat training much faster (MIT). LichtFeld 0.5.5 goes raw video → splat with SLAM and trains 4D (NVIDIA). TRELLIS.2-Turbo is ~4× faster (MIT). Angelo, a Blender fork with splat tools. ComfyUI 0.50
- [2026-12-19](2026-12-19.md): quiet pre-Christmas week. RenderMan 28 renders USD splats natively (XPU only, so not on the Mac). Comfy Tatami turns a photo into PBR maps (Apache-2.0). GaussFX relights splats in UE Lumen (MIT). MoBack-Turbo does mask-free background swap and relight (Apache-2.0). Spirula SLAM for 360. ComfyUI 0.49 adds seamless tiling
- [2026-12-12](2026-12-12.md): UE 5.9 ships with experimental splats and Unreal MCP. Postshot runs on Apple Silicon. Higx Optics 3D does real-lens DOF on splats in Nuke. SAM 3 cuts splats into objects in Blender (MIT). Vidu S3 open weights (real-time avatar and edit models; multi-GPU, licence unclear). ComfyUI 0.48
- [2026-12-05](2026-12-05.md): trackers train splats. TrackLab beta (Nuke 17 on Apple Silicon) and PFTrack 26.11.27 go track → splat on the Mac, plus SynthEyes 2027 COLMAP export; Paint a Plate 1.12 (open LTX paint-out app); ComfyUI 0.47 MPS fixes and Metal kernels; mlx3D 0.4.0 tagged; SplatPort brings splat sequences to Blender
- [2026-11-28](2026-11-28.md): quiet week. EA's PERF-GS (BSD-3 trainer with no CUDA), Depth Anything 3 on MLX in mlx3D capture, PixelMatte (Apache-2.0 diffusion matting), splats in Resolume with dome output, Octane 2027.1 faster splats on macOS
- [2026-11-21](2026-11-21.md): Nuke track → splat node (DBS_SplatTrain), 3ds Max 2027.3 4DGS + MCP, PAN 2 and Video Deflicker native in ComfyUI 0.46, LongCat-Video-Avatar 1.6 (MIT); catch-up on Depth Pro 2 and Idol (image → splat, MLX)
- [Six months in review](2026-11-14-six-months.md) (mid-May to mid-Nov 2026): splats go native everywhere, feed-forward recon replaces COLMAP, open video narrows to LTX for UK use, MCP lands inside DCCs, the Mac becomes an inference box; three mini projects
- [2026-11-14](2026-11-14.md): Unreal 5.9 Preview goes agentic (MCP client, Claude Code, Canvas), Blender 5.3 ships splats, RelayVSR upscaler, PVDepth 360 depth, Atlas/Echo-3 splat services open; three mini projects
- [2026-11-07](2026-11-07.md): Blender 5.3 native splats + add-ons, StarLightGS (UE relit splats), Holo4D, official TouchDesigner MCP; MiniMax H3 family flagged (licence excludes the UK)
- [2026-11-01](2026-11-01.md): baseline sweep (video gen, splats, roto/depth, faces, world models, MCPs, synthetic data)
