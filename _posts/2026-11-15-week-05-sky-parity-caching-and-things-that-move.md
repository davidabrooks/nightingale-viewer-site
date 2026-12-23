---
layout: post
title: "Firestorm Sky Parity, Smart Asset Caching, and Things That Move"
week: 5
date: 2026-11-15
date_range: "November 9 – November 15, 2026"
summary: "Exact sky-dome calibration, a 20 GB multi-tier asset and object cache, hitch elimination, SLURL teleports, plus spinning prims, GPU-instanced particles, flexible prims, and Lumen look modes."
---

Week 5 was a landmark week spanning three huge fronts: calibrating our sky and water to match Firestorm's Midday look, building a real disk cache and spreading frame work so regions load smoothly, and bringing Second Life worlds to life with motion, particles, flexible prims, glow, and teleports.

## Matching Firestorm's Sky and Shallows

We upgraded our environment pipeline so the bridge fetches Second Life's real library sky assets (parsing notation, binary, and XML LLSD envelopes) and drives the sky dome with Firestorm's exact daytime sky and cloud math. We also eliminated the white horizon band by fading distance fog into the horizon sky, turned off engine vignette (which had been greying out cloud tops near screen edges), and matched Firestorm's water shallows — including custom-depth fogging so underwater see-through prims are each fogged at their own real depth.

By Sunday (November 15), we also introduced our **look-mode setting**, laying the groundwork for our Firestorm-parity lighting path using Lumen GI and reflections alongside our native Unreal look.

## Caching and Eliminating Stutter

Returning to a familiar region should feel fast and fluid. This week we built out a multi-layer caching system and hunted down every periodic hitch:

- **Configurable disk caches:** A Settings slider lets users allocate 2–20 GB (shared across raw assets and decoded texture thumbnails, while always keeping 10 GB of disk space free).
- **Per-region object cache:** Answering `ObjectUpdateCached` from a local per-region object cache dramatically cuts repeat network chatter on revisit.
- **Spreading work across frames:** We moved bridge message parsing off the game thread, shared base face and terrain materials across all regions so neighbour arrivals don't trigger material rebuilds, and sliced the untextured-face audit, want pass, and diagnostic logs into small per-frame budgets. We also added a crisp circular loading ring at startup so the viewer never feels frozen while initializing.

## Things That Move (Milestone 2b) and SLURL Teleports

Static scenes came alive this week with our first full wave of dynamic Second Life features:

- **Spinning and moving objects:** `llTargetOmega` rotation and smooth velocity/acceleration motion between server updates.
- **GPU-instanced particles:** `llParticleSystem` rendered as GPU-instanced billboards with distance-tiered pooling, Firestorm-matched brightness and density, and bridge support for reading particle systems out of compressed and cached object updates.
- **Flexible prims & region wind:** Budgeted multi-section flexible prim simulation driven by a world-position-offset material, reacting to live `scene.wind` updates from the simulator alongside wind-driven particles.
- **Full bright, glow, and teleports:** Added legacy full-bright and emissive-mask alpha support (with a live Settings checkbox), glow on faces and particles, and quick teleporting by pasting a Second Life map link (SLURL) directly into chat.

## What's Next

With dynamic world elements humming and our look-mode switch in place, Week 6 dives into DirectX 12 SM6 hardware ray tracing, classic Blinn-Phong material maps, dynamic exposure, and putting VR headset support on the long-term roadmap.
