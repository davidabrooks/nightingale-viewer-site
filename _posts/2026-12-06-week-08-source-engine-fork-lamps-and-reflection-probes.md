---
layout: post
title: "Source-Built Unreal Engine, Exact Lamp Curves, and Building a Visual Test Bench"
week: 8
date: 2026-12-06
date_range: "November 30 – December 6, 2026"
summary: "Moving onto a source-built Unreal Engine 5.8.4 fork for exact legacy shine and prim-light falloff, plus building an offline look scene and local OpenSimulator test region for objective visual comparison."
---

Week 8 (73 merged pull requests) was all about precision engineering. Rather than fighting stock engine approximations from the outside, we transitioned Nightingale Viewer onto a source-built Unreal Engine 5.8.4 fork — unlocking exact legacy shading and local-light distance falloff — and built a repeatable visual test bench so we can measure our Firestorm look objectively against reference captures.

## Moving to a Source-Built Unreal Engine 5.8.4 Fork

Two classic Second Life visual features are notoriously hard to approximate inside a stock PBR game engine: legacy prim shininess and Second Life's non-inverse-square local-light falloff curve. With our own source-built Unreal Engine 5.8.4 fork in place:

- **Legacy shininess:** The bridge sends legacy shiny flags, both visual modes honour Firestorm's shininess precedence, and the Firestorm look now uses a custom legacy shading model directly in the engine fork. Classic-sky shine also retains clean environment reflections at LOD 0.
- **Exact prim-light falloff:** Local prim lights now use Firestorm's exact legacy distance attenuation curve on the engine fork, calibrated in display units so warm midnight lamp pools stand in the same proportion to moonlight as they do in Firestorm.

## A Repeatable Visual Test Bench

Eyeballing screenshots on live regions only gets you so far when sun angles, clouds, and crowds shift every minute. This week we built two complementary test benches:

- **Offline look test scene:** A built-in test scene containing calibrated shine rows (grey cubes and textured spheres from no shine to high shine), a materials row, a grazing wall, night lamps, water, and terrain — able to shoot standardized camera views automatically.
- **Local OpenSimulator test region:** A private, deterministic OpenSimulator region generated from code with matching geometry and a scripted view chair, letting us run Firestorm and Nightingale Viewer side by side under identical conditions and compare per-channel brightness numerically.

## Dialing In Sky Lights, Reflection Probes, and Terrain

Armed with objective measurements, we spent the second half of the week systematically closing gaps in our sky light and reflection probe pipeline:

- **Night and day sky lights:** Night sky-light level and tint now match Firestorm's classic ambient without double-counting blue, and midday sky lights use Firestorm's desaturated irradiance hue while excluding clouds from the Firestorm-look sky-light capture.
- **Probe capture tuning:** Diagnostic cubemap read-backs led us to tighten the probe capture near plane to 5 cm by default and ensure sky-light probes recapture at least every two seconds, matching Firestorm's cadence.
- **Full-resolution terrain & UI polish:** Terrain now repaints cleanly as its four detail textures upgrade instead of sticking on low-res previews, the bridge logs each region's terrain type ahead of PBR terrain support, and the borderless full-screen top bar gained a handy Minimize button.

## A Process Note: Evidence Before Opinion

Building the test bench was also a quiet step forward for how we work. Once every visual change could be checked against controlled, repeatable scenes and measured against Firestorm reference captures, "does this look right?" stopped being a matter of impression and became a question of evidence. That habit — back every claim with a capture, a measurement, or the code itself — is what later made it practical for more than one AI agent to work on the viewer and check each other's results.

## What's Next

Week 9 is our biggest week of the project so far — over 110 merged PRs bringing full PBR terrain, reflection-probe shine parity, a completely redesigned tabbed Settings window, click-to-sit, and scripted camera support.
