---
layout: post
title: "Stars, Moonlight, True Glow Halos, and Our Own Prim Mesher"
week: 7
date: 2026-11-29
date_range: "November 23 – November 29, 2026"
summary: "Night skies gain twinkling stars and a clean moon, glow gets its own post-process pass, prim lights and projector shadows match Firestorm, and we ship our own custom prim mesher."
---

Week 7 was a showcase week for night scenes, lighting effects, and geometry accuracy. Across 39 merged pull requests, we brought twinkling stars and authentic moonlight to night skies, built a true Firestorm-style separate glow pass, upgraded prim lights and projector shadows, fixed subtle glTF and sculpt edge cases, and replaced our bridge's prim mesher with our own implementation.

## Night Skies: Twinkling Stars, a Clean Moon, and Accurate Twilight

Night and twilight skies took a giant leap forward this week:

- **Stars and moon:** Night skies now render Firestorm-matched stars (matching sprite size, anchor, twinkle, and pixel-centre coverage) and the moon texture without an unwanted engine sun-disc hotspot in its centre — complete with Stars and Moon toggles in Settings.
- **Better Sunrise, Sunset, and Moonlight:** Routing sun and moon light through each sky's own `max_y` fixed overly red, dim sunrises and sunsets, while moonlight now travels through the atmosphere at the moon's actual height at Firestorm's surface level.
- **Clouds day and night:** Clouds alpha-mix consistently over the sky both day and night using exact sRGB cloud texture reads, and the Environment preset picker became a compact dropdown in Settings that stays cleanly in force.

## A True Post-Process Glow Pass and glTF Precision

Second Life's glow effect is iconic — especially on night builds and glowing foliage — and regular HDR bloom doesn't quite replicate it. We implemented a dedicated Firestorm-style glow pass: a single world-wide glow capture that renders glow sources separately, blurs them, and adds the halo cleanly back over the frame at any screen percentage.

We also fixed several tricky material bugs along the way:

- **glTF alpha modes and transforms:** `OPAQUE` and `MASK` glTF faces now render strictly by their own alpha mode (with glow following the face's `MASK` cut-off rather than raw colour alpha), unusable PBR materials fall back to glTF defaults plus their face override, and per-map `KHR_texture_transform` scales, offsets, rotations, and rotated normal tangents now apply accurately.
- **Prim lights and projectors:** Local prim lights now reach 1.5x their radius and fade smoothly in and out over 0.2 seconds instead of popping, the top two projectors by screen area cast real shadows by default, projector images blur naturally past their focus distance, and translucent faces cast Firestorm's three-tier shadow density (none, half, or full).

## Our Own Prim Mesher, Better Sculpts, and LibreMetaverse 3.5

On the geometry and networking side, we built our own prim mesher in the bridge — properly handling bottom caps, cut faces, Second Life face numbering, and twist in half-turns — and updated sculpt grid sizing to match Second Life's map dimensions (fixing flat cliff slabs). We also upgraded to LibreMetaverse 3.5.0 directly from NuGet, moving our per-region object cache onto the library's official `IObjectCacheProvider` interface and adding a Log Folder setting alongside our local Screenshot Folder default.

## What's Next

Week 8 marks a major architectural milestone: moving onto our own source-built Unreal Engine 5.8.4 fork so we can match Second Life's legacy shading and local-light attenuation curves directly inside the engine, paired with a dedicated local OpenSimulator visual test fixture.
