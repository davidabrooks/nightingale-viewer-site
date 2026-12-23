---
layout: post
title: "Unified Sun Calibration, Global Terrain UVs, Ambient Floors, and a Saved-Account Login Dropdown"
week: 10
date: 2026-12-20
date_range: "December 14 – December 20, 2026"
summary: "Closing multi-sky PBR sun and exposure parity, fixing global-grid terrain UV phase alignment, adding a per-grid login dropdown, fixing legacy torus-shaped sculpts, and starting a two-state dimming investigation."
---

Week 10 was a week of deep root-cause engineering — fewer raw PRs than Week 9, but every single merge solved a subtle, high-impact visual or usability problem backed by rigorous verification.

## Multi-Sky Exposure and PBR Sun Calibration

After weeks of chasing lighting differences across different times of day, we closed our unified exposure and PBR sun calibration milestone:

- **True exposure pinning & unified rig:** We fixed a sneaky issue where our "pinned" exposure mode had still been drifting slightly with the histogram, and unified pinned and dynamic exposure so dynamic exposure acts as a pure scalar on top of the calibrated base.
- **Multi-sky sun accuracy:** Our per-channel sun attenuation law was verified against Firestorm across three distinct skies (Midday, Low Warm, and Mid Warm), bringing direct PBR sunlight within tight agreement across elevations while keeping **Best Unreal** and classic skies completely intact.
- **Ambient floor in the Firestorm look:** To prevent dark interiors and unlit faces from crushing darker than Firestorm, we added a scene-referred environment ambient floor term in the Firestorm-look prim material — properly respecting metallic surfaces, ORM occlusion, pixel normals, and per-face sky visibility.

## Two Great Visual Mysteries Solved

Two long-standing visual quirks finally gave up their secrets this week:

- **Terrain UV phase alignment:** Why did our terrain ground patches look slightly shifted compared to Firestorm on home regions? Firestorm tiles terrain detail textures on the *global* grid coordinate phase (`fmod(global_origin, 12) / 12`), whereas we were sampling the home region in local coordinates. Switching to global-grid phase alignment brought terrain detail textures right into lockstep with Firestorm (and improved world-coordinate consistency in Best Unreal too).
- **Legacy sculpts with topology 0:** Sculpted prims with a topology type byte of `0` were being built as torus shapes instead of spheres — causing certain classic builds like sculpted curtains to warp. Treating topology `0` as spherical fixed them cleanly.

## Usability, Region Crossing Diagnostics, and a New Mystery

We also shipped several practical quality-of-life and reliability improvements:

- **Per-grid saved-account dropdown:** The login panel now remembers saved accounts per grid in a clean dropdown with automatic prefill at window open, backed by per-grid credential storage.
- **Region crossing visibility & offline loopback tests:** Added detailed region-crossing logs (sim changes, neighbour handles, and per-sim avatar presence) alongside an offline loopback crossing harness running over real UDP sockets so region-crossing logic can be tested deterministically.
- **Per-connection environment delivery:** Fixed a bug where reconnecting clients could miss initial `env.settings` and preset skies.
- **Opening a new investigation:** Late in the week, repeated multi-session test runs revealed an intriguing two-state dimming phenomenon — identical scenes occasionally settling into two distinct brightness levels between sessions. We added targeted client ingestion logging to start hunting down the cause.

## What's Next

In our current partial week (Week 11), that two-state dimming mystery takes centre stage as we trace it all the way into Unreal's Cascaded Shadow Map pipeline.
