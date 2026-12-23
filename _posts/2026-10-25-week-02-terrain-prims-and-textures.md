---
layout: post
title: "From Empty Void to Terrain, Real Prims, and Streaming Textures"
week: 2
date: 2026-10-25
date_range: "October 19 – October 25, 2026"
summary: "Second Life appears inside Unreal Engine for the first time with procedural terrain, water, real prim shapes, SL meshes, JPEG2000 texture decoding, and live-grid stall fixes."
---

Week 2 was the moment Second Life actually appeared inside Unreal Engine. We went from a blank C++ spike to streaming live region terrain, water, real prim shapes, Second Life meshes, and decoded JPEG2000 textures — and then spent the end of the week hardening the pipeline against the real-world network stalls that only show up on a live grid.

## First World on Screen (Milestone 1b)

On October 19, we wired up our first scene-streaming pipeline. On the bridge side, region terrain heightmaps and prim updates are batched and capped into 100 ms flushes as `scene.*` events, complete with a `scene.snapshot` handshake for clean state sync.

On the Unreal side, we built:

- **Procedural terrain and water:** Incoming region heightmaps generate a procedural terrain mesh paired with a water plane at sea level.
- **Coordinate conversion:** A dedicated `SlCore` library handles Second Life-to-Unreal coordinate and unit conversions, verified with offline tests.
- **Playable controls and UI polish:** The camera snaps to the avatar on arrival, borderless full-screen is the default with `Esc` and a Quit button, UI text scales cleanly for high-DPI displays, and we added an emoji fallback font (`Segoe UI Emoji`) so chat emoji stop drawing as boxes. We also added `/im First Last message` with name-cache and grid-search resolution, plus opt-in password saving in Windows Credential Manager.

## Real Shapes, Meshes, and Textures (Milestone 2)

Placeholder boxes didn't last long. Later that same day we landed the first slice of Milestone 2:

- **HTTP Asset Server:** The bridge now serves token-protected `/asset/texture` and `/asset/geom` endpoints backed by a capped LRU disk cache. Textures are decoded from Second Life's JPEG2000 (J2C) format into RGBA at whole discard levels, while geometry serves real `PrimMesher` shapes and Second Life mesh LODs.
- **Runtime Static Meshes & Materials:** Unreal builds shared runtime static meshes (one material slot per Second Life face), transient `UTexture2D` assets with mipmaps, and a code-built texture-times-tint material supporting Second Life repeats, offsets, rotation, alpha masking, and two-sided faces.
- **Distance-aware streaming:** Texture resolution and mesh LOD scale by distance from the camera, with proper garbage-collection rooting (`FGCObject`) so live assets stay alive reliably.

## Surviving First Contact with the Live Grid

Live testing on October 23 exposed every subtle edge case that offline fixtures hide, and the resulting fixes hardened the whole asset pipeline. We fixed face-material shader compilation snags, switched uniform prims to single-section meshes, and moved tint math into linear space.

When texture and mesh downloads hung on live regions, fetch slots were getting starved. We moved downloads onto the bridge with hard timeouts, `503` try-later responses with backoff, nearest-first prioritization around the current camera, and a viewer-side watchdog. Finally, we hardened `DecodeJ2c` with our own box-filter downscaler and strict channel checks so malformed textures never crash the bridge.

## What's Next

With real geometry and textures flowing from live regions, Week 3 is a massive leap forward: giving the viewer its official name, bringing in neighbour regions, PBR materials, sculpted prims, our first real water and EEP day-cycle lighting, and tackling streaming hitches head-on.
