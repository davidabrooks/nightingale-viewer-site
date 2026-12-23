---
layout: post
title: "PBR Terrain, Reflection-Probe Parity, a Tabbed Settings Window, and Sitting Down"
week: 9
date: 2026-12-13
date_range: "December 7 – December 13, 2026"
summary: "Our biggest sprint yet (113 PRs): full glTF PBR terrain and classic terrain noise, Firestorm-parity reflection probes and clouds, a draggable tabbed Settings window, click-to-sit, scripted cameras, and LibreMetaverse 3.5.1."
---

Week 9 was our largest sprint to date — 113 merged pull requests covering terrain, reflection probes, clouds, PBR lighting calibration, UI usability, and core in-world interactions like sitting and scripted cameras.

## Classic and PBR Terrain Come Together

Ground rendering got a massive upgrade for both classic and modern Second Life regions:

- **Classic terrain parity:** Implemented Firestorm's terrain composition noise and per-pixel ramp blend so grass, sand, and dirt patches appear in the same places and blend with the same natural transitions.
- **Full PBR terrain:** The bridge now announces PBR terrain support (`VETPBR`) so simulators send terrain material IDs, and the Unreal client renders glTF PBR terrain materials with Firestorm's blend rules and triplanar mapping — tested end to end on a dedicated PBR test region in our OpenSimulator fixture.

## Reflection Probes, Clouds, and Dual-Look Discipline

Our side-by-side testing paid off with a cascade of crisp visual fixes in the Firestorm look — while carefully keeping the **Best Unreal** look untouched and free to shine:

- **Probe-driven shine and bounce:** In the Firestorm look, shiny surfaces now sample a runtime reflection capture positioned above the camera (without parallax distortion, via our engine fork) alongside terrain reflection probes, and sky-light captures see the unclipped sky that Firestorm's probes hold.
- **Crisper clouds & full resolution:** Clouds now use Firestorm's dome frame at full texture resolution, stationary skies start at their exact scroll position (fixing overhead and sphere-top cloud mismatches), the exposure meter sees the unclamped sky, and both visual modes run at 100% screen percentage. Brightness bloom is disabled in the Firestorm look to match Firestorm's glow pass, while Best Unreal keeps its subtle native bloom.
- **PBR lighting calibration:** Using dedicated PBR reference cubes in our test fixture to separate direct sunlight from ambient fill, we ran structured calibration rounds to align Firestorm-look PBR sun tint and ambient share cleanly.

## A Real Tabbed Settings Window, Sitting, and Scripted Cameras

Beyond rendering, Week 9 delivered major everyday usability upgrades:

- **Redesigned Settings window:** Replaced the growing Settings popup with a fixed-width, draggable window organized into real tabs with clean dropdowns for named choices, plus a startup shader-compile progress bar so you always know what the viewer is doing on first launch.
- **Sitting and scripted cameras:** Wired up `move.sit` and `move.stand` with left-click sitting on sit-action prims, plus `llSetCameraParams` support so in-world chairs and experiences can steer the viewer camera properly.
- **LibreMetaverse 3.5.1 & testing infrastructure:** Upgraded LibreMetaverse to 3.5.1 (with fast region crossing preserved for testing) and added live session-scripting support (compiled cleanly out of release builds) so visual test runs can automate camera positioning and wait for assets and exposure to settle.

## What's Next

Week 10 focuses on locking down our unified sun and exposure math across multiple skies, solving a subtle global-phase terrain texture alignment mystery, fixing legacy sculpt edge cases, and adding a per-grid saved-account login dropdown.
