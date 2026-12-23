---
layout: post
title: "Hardware Ray Tracing, Classic Blinn-Phong Materials, and Putting VR on the Roadmap"
week: 6
date: 2026-11-22
date_range: "November 16 – November 22, 2026"
summary: "Enabling true D3D12 SM6 hardware ray tracing with cascaded sun shadows, DPI-aware sharp text, legacy Blinn-Phong normal and specular maps, dynamic exposure, and adding Quest 3 VR to the roadmap."
---

Week 6 focused on graphics architecture, classic Second Life material fidelity, and polish. We resolved a subtle DirectX 12 shader-model issue to get hardware ray tracing truly active, added full support for Second Life's legacy Blinn-Phong materials, fixed stretched-prim normals, and formally added VR headset support to our milestone roadmap.

## Getting Hardware Ray Tracing and Shadows Right

Early in the week we discovered why toggling Lumen on and off had looked identical: hardware ray tracing needed DirectX 12 Shader Model 6 (SM6) explicitly enabled. Turning on SM6 immediately uncovered two important details:

- **Stricter DXC shader rules:** SM6's DXC compiler rejects vector conditions in ternary (`?:`) expressions, which had caused face materials to silently fall back to defaults. Replacing those with `lerp`/`step` and extending our CI HLSL check resolved it permanently.
- **Cascaded Shadow Maps over VSM:** Enabling SM6 automatically turned on Virtual Shadow Maps, which introduced striping artifacts across shore water. Switching sun shadows back to Cascaded Shadow Maps eliminated the water stripes and matched Firestorm's shadow behaviour.

We also disabled unused path-tracing pipeline compilation at startup, rebuilt global distance fields cleanly when toggling Lumen off live, and added Firestorm's centre-weighted dynamic exposure meter in the Firestorm look.

## Classic Blinn-Phong Materials and Stretched Normals

While glTF PBR is Second Life's future, enormous swaths of the grid rely on classic legacy materials. This week we wired up full legacy Blinn-Phong rendering:

- **Normal and specular maps:** Legacy normal maps, specular maps, specular tint, glossiness, and environment reflectivity now render cleanly alongside PBR faces.
- **Correct normals on stretched shapes:** Stretched prims and meshes now transform normals using Second Life's inverse-transpose per-axis scale, fixing warped shading on squashed or elongated builds.
- **Firestorm face sun & night horizons:** Sunlit faces receive Firestorm's normalized face sun colour, and night skies keep Firestorm's moonlit horizon fog without pale banding.

## Desktop Polish and Looking Ahead to VR

Several quality-of-life fixes made the desktop experience noticeably sharper:

- **DPI-aware crisp UI:** The window now renders at the display's native resolution rather than letting Windows upscale blurry text.
- **Clean window & logging:** The background bridge launches completely hidden with no stray console or taskbar entry, engine warnings route strictly to the log file rather than cluttering the viewport, and Settings gained a Screenshot Folder picker.
- **LibreMetaverse 3.3.1 & VR milestone (M8):** We upgraded LibreMetaverse to 3.3.1 (dropping workarounds the library now handles upstream and passing over corrupt mesh LODs gracefully) and added Milestone 8 to the design roadmap: a future VR headset mode targeting Quest 3 with tracked controllers and optional speech-to-text.

## What's Next

Week 7 lights up the night sky: twinkling stars, a proper moon, a true Firestorm-style post-process glow pass, projector shadows, and our very own prim mesher.
