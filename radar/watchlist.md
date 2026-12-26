# Watchlist: things worth actually trying

This is a curated, living list. The weekly radar adds to it, and finished or stale items get struck through.
Columns:
- **where:** `mac` runs locally, `gpu` needs a rented card (comfy-cloud).
- **licence:** ok, NC (non-commercial), Tencent (excludes the UK), or H3 (MiniMax H3 licence: excludes the UK, EU, US and Korea, so skip MiniMax H3, Viggle Remake and P-H3-Image).

## Try first (runs on the Mac)

| what | why | where | licence | link |
|---|---|---|---|---|
| Apple SHARP | photo → metric splat in under 1s; feed TouchDesigner / Houdini | mac | check | https://github.com/apple/ml-sharp |
| ltx-2-mlx (LTX-2.5) | local text/image→video with depth/pose control | mac (slow) | LTX community | https://github.com/dgrauet/ltx-2-mlx |
| Depth Anything 3 Small/Base | depth, poses and splats from footage | mac | Apache 2.0 | https://github.com/ByteDance-Seed/depth-anything-3 |
| VGGT-Ω | cameras and points from video without COLMAP | mac (inference) | check | https://github.com/facebookresearch/vggt-omega |
| gsplat-mlx | train splats locally | mac | check | https://github.com/RobotFlow-Labs/gsplat-mlx |
| Pixal3D-mac / pixal3d-mlx | image → PBR asset; the MLX port needs no PyTorch (1024 res needs all 64GB) | mac | MIT + DINOv3 | https://github.com/pawel-mazurkiewicz/Pixal3D-mac · https://github.com/lyonsno/pixal3d-mlx |
| Blender 5.3 splats (released 10 Nov) | native splats (PLY/SPZ/glTF import) in Cycles/EEVEE; SplatPatch turns CG meshes into splats; export via the Splat Studio add-on ($12.99, GPL) | mac | GPL | https://developer.blender.org/docs/release_notes/5.3/ · https://radiancefields.com/splat-studio-brings-splat-editing-to-blender-5-3 |
| Idol (idol-sdk-mlx) | one image → splat object (up to ~1M Gaussians), ~7.2GB peak; the splat counterpart to Pixal3D | mac | Apache 2.0 (secondary) + DINOv3/FLUX.2 gated | https://github.com/ivanfioravanti/idol-sdk-mlx |
| Depth Pro 2 | metric video and live depth plus focal estimation; Core ML and a Mac live demo; test against DA3 | mac | NC (Apple research) | https://github.com/apple-aiml-research/ml-depth-pro-2 |
| Derivative TDMCP | official TouchDesigner MCP: Claude builds and inspects networks | mac (likely) | Shared Use | https://github.com/TouchDesigner/TDMCP |
| SAM 3.1 (MLX) | text-prompted roto seeds locally; pairs with TDMCP for live masks (unverified port) | mac (likely) | SAM (gated) | https://huggingface.co/mlx-community/sam3.1-bf16 |
| MatAnyone 2 (Core ML) | hair-quality mattes | mac | NC | https://github.com/pq-yang/MatAnyone2 |
| mlx3D 0.4.0 capture (DA3 on MLX) | video → DA3 poses → splat, all in MLX, no COLMAP; now a tagged release, with strand splats (Spaghetti Splatting) on Metal; use DA3 Small/Base (Large is NC) | mac | MIT (DA3 S/B Apache 2.0) | https://github.com/amirhossein-razlighi/mlx3D/releases/tag/v0.4.0 |
| TAS Gaussian Splat 1.6 (Resolume) | live splat playback with dome/equirect/VR180 output; €19, demo mode; plugin's Mac support unconfirmed | mac (check) | commercial | https://www.tasvisuals.com/TASGaussianSplat/ |
| TrackLab beta (Nuke 17) | CoTracker3 track → CameraSolve → "Make splat" (~1 min per HD plate) inside Nuke, Apple Silicon only | mac | free beta, commercial OK, no redistribution | https://radiancefields.com/tracklab-beta-trains-gaussian-splats-inside-nuke |
| PFTrack 26.11.27 splat nodes | train splats from a PFTrack solve; USD/Alembic cameras and EXR Z-depth out; 16GB Apple Silicon | mac | commercial | https://www.pftrack.com/release-notes |
| Postshot 1.1.1596 (macOS) | the standard desktop splat trainer, now on Apple Silicon (macOS 15+); `postshot-cli render` for headless turntables | mac | Free = NC + watermark; Indie/Studio commercial | https://www.jawset.com/builds/postshot/changelog.html |
| SAM3 Splat Segmentation 0.6.0 | text/click → cut splats into objects in Blender 5.3 via ComfyUI SAM 3; PLY + OpenUSD export | mac (likely) | MIT (SAM gated) | https://github.com/chrisrogers3d/sam3_3d_blender53_splat |
| Higx Optics 3D (Nuke) | real lens prescriptions on USD/deep/splats, for scene-true defocus | mac | commercial ($149 indie) | https://higx.net/optics/ |
| UE 5.9 splats + Unreal MCP | experimental PLY/SPZ splats in levels; Unreal MCP starts with the editor, Assistant works with Claude Code; scratch project only | mac (check splats) | UE EULA | https://radiancefields.com/unreal-engine-5-9-ships-experimental-gaussian-splats |
| RenderMan 28 (Solaris) | native Apple Silicon RIS + GPU interactive denoiser in H22 Solaris; native USD splats need XPU (Win/Linux NVIDIA only) | mac (splats: no) | commercial; free NC edition | https://www.cgchannel.com/2026/12/pixar-releases-renderman-28/ |
| ComfyUI-AppleSilicon-Optimized | Metal kernels, ~2× on LTX 2.5 (M5 Ultra figures; M5 Pro unbenchmarked); A/B against stock 0.47 | mac | GPL-3.0 (listing, unconfirmed) | https://github.com/luix93/ComfyUI-AppleSilicon-Optimized |
| Apple FLiTo | one photo → splat (`.spz`/`.ply`) or GLB mesh in one step, ~3 s on M5 Max; objects, not people; test against Idol and SHARP | mac | **NC** (Apple research) | https://huggingface.co/apple/FLiTo |
| metal-gauss 0.3.0 / metalsplat 0.4.0 | MPS splat trainers, much faster this week; metalsplat adds MCMC and FastGS densification and 2DGS; A/B against gsplat-mlx | mac | MIT | https://github.com/nandometzger/metal-gauss · https://github.com/tchauffi/metalsplat |
| Angelo 3.3 (Blender 5.3.1 fork) | splat crop, floater prune, relight, mesh ↔ 3DGS, SPZ v2; use as a clean-up pass, not for production scenes | mac | open source (GPL per coverage) | https://angelo.studio/whats-new |

## Rent a GPU for

| what | why | licence | link |
|---|---|---|---|
| LTX-2.5 + IC-LoRAs in ComfyUI | full-speed video gen and the 2.3 Clean Plate LoRA | LTX community | `comfy-cloud up --models ltx25` |
| Netflix VOID | remove objects with their shadows, reflections and physics | Apache 2.0 | https://github.com/netflix/void-model |
| SAM 3.1 | text-prompted roto seeds across video | SAM (gated) | https://github.com/facebookresearch/sam3 |
| Marigold V2 | depth, normals and albedo at 2K | Apache 2.0 | https://github.com/huawei-bayerlab/marigold-v2 |
| ReCamMaster | new camera moves on existing footage | check | https://jianhongbai.github.io/ReCamMaster/ |
| RelayVSR (ComfyUI 0.45) | streaming 4×/2× video upscaler on Wan 2.2 5B; test against SeedVR2 | Apache 2.0 | https://huggingface.co/Comfy-Org/RelayVSR |
| PVDepth | temporally stable depth for equirect/360 video, for domes and immersive work; ~31GB (or ~10GB offloaded) | check (research + DepthCrafter terms) | https://github.com/ChuanxinSong/PVDepth |
| Holo4D | 4D recon (VGGT-Ω) as geometric control for Wan, for reshoots and plate extension; the 14B peaks around 49GB, so rent an 80GB card | Apache code; check weights | https://github.com/NIRVANALAN/Holo4D |
| ComfyUI 0.46 Video Deflicker | RAFT-based deflicker for generated or upscaled plates | ok (core) | https://freedom.tech/posts/2026-11-18-comfyui-0-46-0/ |
| PAN 2 (native in ComfyUI 0.46) | 29B world model, up to 20 s clips, for long previs and environments; int8 26.7GB | check | https://huggingface.co/Comfy-Org/PAN2 |
| LongCat-Video-Avatar 1.6 | MIT audio-driven talking heads for temp dialogue and previs; 13.6B | MIT | https://huggingface.co/meituan-longcat/LongCat-Video-Avatar |
| PixelMatte | trimap → alpha with a pixel-space DiT (7–8B); seed trimaps from SAM 3.1; stills only | Apache 2.0 | https://huggingface.co/WhiteYC/PixelMatte |
| PERF-GS | fast splat trainer with no CUDA or PyTorch (Slang, Vulkan/D3D12); ~23 s Quality preset on a 4090; Windows-tested, Linux unverified | BSD-3 | https://github.com/electronicarts/perf-gs |
| Vidu S3 (Editing Mini first) | real-time 1080p video restyle/edit and stereo avatars; CLI needs 4× 32GB+ GPUs; an MLX port of Editing Mini exists (untested on 64GB) | **check: reported to exclude the US, UK terms unknown** | https://github.com/shengshu-ai/Vidu-S3 · https://github.com/vanch007/vidu-s3-mlx |
| Comfy Tatami (Image-to-Material) | texture photo → basecolor/normal/height/roughness/AO; template has Seamless Tiling built in; outputs 8-bit PNG; test against Marigold V2. Skip Text-to-Material (needs MiniMax H3) | Apache 2.0 (Megascans in training data) | https://huggingface.co/Comfy-Org/Comfy-Tatami |
| MoBack-Turbo | mask-free video background swap + subject relight in 4 steps; 24GB card in low-VRAM mode | Apache 2.0 | https://github.com/ShaoDingBao/ComfyUI-MoBack |
| Paint a Plate 1.12 | open LTX 2.5 paint-out app on ComfyUI, up to UHD plates, SeedVR2 finish; 16GB min, 96GB card above 2K | open source (licence unnamed; gated models) | https://github.com/AInVFX/ainvfx-paintaplate |
| TRELLIS.2-Turbo | TRELLIS.2 image → textured GLB ~4× faster in ComfyUI (Voyager nodes); ~18GB | MIT (+ DINOv3 gated) | https://huggingface.co/voyager-so/TRELLIS.2-Turbo |
| LichtFeld Studio 0.5.5 | raw video → splat with built-in SLAM (no COLMAP), 4DGS, fisheye; Metal backend promised | GPL-3.0 | https://github.com/MrNeRF/LichtFeld-Studio/releases/tag/v0.5.5 |

## Weekend projects

1. **Phone video → Houdini 22 without COLMAP.**
   - Get cameras and dense points from VGGT-Ω or DA3.
   - Train the splat in H22 TOPs, or locally with gsplat-mlx.
   - Write it out as an OpenUSD 26.03 splat prim and comp it with CG in Copernicus.
   - Tests whether feed-forward solves are good enough for layout or matchmove.
2. **Projection-mapped splats in TouchDesigner.**
   - Turn stills into splats with SHARP and load them with GSOPs-TD or gsScene.
   - Have Claude build the network through Derivative's official TDMCP.
   - Drive parallax from tracked viewer or projector positions.
   - Add live DA3-Small depth as a reactive layer.
3. **Agentic Houdini → ComfyUI look-dev.**
   - Claude drives the Houdini MCP (Solaris profile) and the Comfy MCP.
   - Houdini renders depth and pose AOVs, which feed LTX-2.5 IC-LoRAs.
   - The results come back as plates.
4. **Clean-plate and roto shootout.**
   - Seed masks with SAM 3.1 and take alpha from MatAnyone 2.
   - Compare LTX Clean Plate, EffectErase and VOID on real plates with shadows and reflections.
   - Upscale with SeedVR2 or RelayVSR (Apache 2.0, native in ComfyUI 0.45).
5. **Intrinsic relight.**
   - Decompose a plate into albedo and normals with V-RGBX or Marigold V2.
   - Relight it in TouchDesigner or Copernicus.
   - Alternatively, build a small Houdini/PDG synthetic dataset and compare it with Infinigen2.
6. **CG → splat round trip.**
   - Render a Houdini or Blender asset headless from ~150 known cameras with alpha (no COLMAP needed).
   - Train with gsplat-mlx, import into Blender 5.3, and compare against SplatPatch.
   - Tests whether CG elements can live as splats beside captured ones in projection/realtime work.
7. **360 depth for the dome.**
   - PVDepth on an equirect plate (rented 48GB card) vs DA3 per cube face.
   - Drive displacement and parallax in TouchDesigner; look for seam and pole flicker.
8. **Splat interchange test.** One VGGT-Ω/DA3 → gsplat-mlx splat as an OpenUSD 26.03 prim, opened in Houdini 22, Blender 5.3 and Nuke 17.1; record what survives (orientation, SH, scale, colour space).
9. **Generative vs reconstructive reshoot.** ReCamMaster/Holo4D new camera path vs VGGT-Ω splat re-render of the same plate; compare parallax, stability and comp-fixability.
10. **Track → splat shootout on the Mac** (updated 12 Dec: Postshot now runs on the Mac too).
    - Run one real plate through TrackLab's "Make splat" in Nuke 17, PFTrack 26.11.27's Hero Splat and Postshot 1.1.1596.
    - As a baseline, take a CameraTracker or SynthEyes 2027 solve → COLMAP (the DBS_SplatTrain recipe) → Brush or gsplat-mlx.
    - Bring each `.ply` back to the track camera in Nuke and Houdini (PFTrack's USD camera helps here); compare alignment, floaters and time.
    - Add a VGGT-Ω or mlx3D DA3 solve of the same plate to see whether feed-forward is good enough.
    - Tests whether splats can come straight out of the matchmove you already have.
11. **Phone video → dome splat show, Mac only.**
    - Shoot a walkaround and run `mlx3d-capture --poses auto` (DA3 Small/Base on MLX) to get poses and a splat with no COLMAP.
    - Load it in Resolume with TAS Gaussian Splat (demo mode first) and output Dome and Equirect; drive the camera with beat modifiers.
    - Compare it against the same splat in TouchDesigner via GSOPs-TD, for frame rate and sorting artefacts at dome resolution.
    - Tests whether a phone capture can become a projection-ready immersive piece in an afternoon.
12. **Capture → isolated element → real-lens comp, Mac only.**
    - Train a location splat in Postshot on the Mac, then cut a hero object out with SAM3 Splat Segmentation in Blender 5.3 and export it as OpenUSD.
    - Load the USD in Nuke 17 and render it through Higx Optics 3D with the shoot's real lens (or a close prescription), then pull focus from the camera.
    - Drop the same USD into UE 5.9 and have Claude lay it out via Unreal MCP (scratch project, Ask/Read access).
    - Tests whether splat elements can get lens-true defocus and engine placement without a Z-depth comp.
13. **Photo → tileable PBR → look-dev.**
    - Shoot a few surface textures. On a rented card, run the Comfy Tatami Image-to-Material template (Seamless Tiling is built in); re-save height/normal above 8-bit.
    - Compare normals and albedo against Marigold V2, then build a MaterialX in Houdini 22 and render with Karma (and RenderMan 28 RIS on the Mac).
    - Tests whether generated PBR sets hold up under grazing light and in close-ups next to scanned Megascans-style materials.
14. **Single-photo → splat shootout on the Mac.**
    - Run the same object and set-dressing photos through FLiTo (one step), Idol (idol-sdk-mlx) and SHARP.
    - Load the splats in TouchDesigner (GSOPs-TD) and Houdini 22; judge back sides, scale and floaters.
    - Clean the best one in Angelo (crop, prune, relight) and export SPZ.
    - Tests which local model is fit for quick projection props and previs elements. FLiTo is research-only, so this is an evaluation, not a delivery route.
