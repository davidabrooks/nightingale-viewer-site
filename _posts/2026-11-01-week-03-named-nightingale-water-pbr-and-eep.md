---
layout: post
title: "Meet Nightingale Viewer: Neighbour Regions, PBR Materials, Water, and EEP Skies"
week: 3
date: 2026-11-01
date_range: "October 26 – November 1, 2026"
summary: "A whirlwind 64-PR week: the project gets its official name, Nightingale Viewer, and lands PBR/glTF materials, sculpted prims, horizon water, EEP day cycles, prim lights, and background asset loading."
---

Week 3 was our first huge sprint — 64 merged pull requests that transformed a rough prototype into something that genuinely feels like a Second Life viewer. We named the app **Nightingale Viewer**, added neighbour regions and draw-distance settings, implemented PBR/glTF materials and sculpted prims, brought in EEP shared environments and prim lights, and moved heavy texture and mesh work off the game thread.

## Official Name, Settings, and Seamless Worlds

On October 30, the viewer officially became **Nightingale Viewer**, complete with its own splash and login backdrop. Alongside the new identity, we expanded the world beyond a single region:

- **Neighbour regions & horizon water:** Neighbouring regions stream in seamlessly, terrain seams were fixed, and static nested water tiles extend cleanly to the horizon with draw-distance fog (while keeping the sky itself unfogged).
- **Graphics & Settings popup:** We introduced a Settings popup with draw distance, adaptive bandwidth, PBR toggles, and lighter-mesh options, plus smooth dithered fade-in for objects entering view.
- **Instancing & culling:** Identical prims are now instanced to reduce draw-thread overhead, and instances cull cleanly at the draw distance by their own radius.

## PBR Materials, Sculpted Prims, and Planar Mapping

A huge portion of modern Second Life content relies on glTF PBR materials, sculpted prims, and planar texture mapping — and several "white untextured tree" mysteries pushed us to get all three right:

- **Full glTF PBR support:** The bridge reads glTF material IDs from ExtraParams (`0x80`), and the client now renders base colour, metallic/roughness textures, normal maps, emissive channels, and double-sided PBR materials. We also fixed a sneaky bug where neighbour region builds overwrote live parent materials, causing nearby trees to turn white.
- **Sculpts and planar UVs:** Sculpted prims now build from their sculpt maps, planar-mapped faces bake proper per-prim UVs, and mesh UVs are shifted near the origin before building to preserve 16-bit UV precision.

## Water, EEP Shared Environments, and Prim Lights

We took our first serious pass at atmosphere and lighting this week:

- **Region shared environments (EEP):** The bridge now streams `env.settings` so the viewer follows a region's day cycle. At night, light comes from the moon rather than from under the ground, with moonlight and ambient floors ensuring night scenes are never pitch-black.
- **Water v2:** After hunting down a stubborn white/blue flicker on camera turns (traced to translucent sort order and dynamic horizon tiles), water now uses static nested tiles, deeper tones, and grazing sky reflections.
- **Prim lights:** The bridge sends local light and projector parameters, and the viewer renders point and spot lights up to Firestorm's default cap of 1,024.

## Smoother Streaming Off the Game Thread

To keep camera movement smooth while regions stream in, we enabled PSO disk caching and precaching, moved texture decoding and mesh buffer preparation onto worker threads, lifted the HTTP connection cap to the bridge from 16 to 48 with connection reuse, and capped procedural mesh creation per frame.

## What's Next

Now that Nightingale renders full regions with PBR, EEP, and water, Week 4 dives deep into visual parity — bringing Firestorm-accurate water waves, refraction, real cloud layers, and environment presets into the viewer.
