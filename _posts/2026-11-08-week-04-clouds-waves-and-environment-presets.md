---
layout: post
title: "Chasing Sky and Water Parity: Layered Clouds, Three-Wave Water, and Environment Presets"
week: 4
date: 2026-11-08
date_range: "November 2 – November 8, 2026"
summary: "Deep visual calibration week: Firestorm-matched water waves and per-pixel fog, SL cloud layers on an IsSky dome, environment presets, tone-mapping controls, and F12 screenshots."
---

Week 4 was all about making the sky and water actually look like Second Life instead of a generic game engine. Across 45 merged pull requests, we rebuilt our water shader around Second Life's multi-layer wave math, added real cloud layers to the sky dome, shipped environment presets and screenshots, and learned a hard-won lesson about Unreal material custom nodes.

## Rebuilding Water from the Ground Up

Early water tests looked too pale and lavender-tinted compared to Firestorm. Tracing the math uncovered several real root causes:

- **Per-pixel fog, not per-vertex:** Per-vertex fog across large water tiles was washing entire bays into flat lavender. Moving water fog per pixel immediately restored crisp depth transitions.
- **Display gain & depth fog:** Matching Firestorm's depth fog curve (`0.98^(16 d)`), exposure bias gain, sRGB water fog colours, and 2D slope-based refraction brought shallows and deep water back into natural royal blues and teals.
- **Three wave layers:** Water now combines three wave layers with per-layer squared Fresnel reflections, calmer half-speed ripple motion, and sky/cloud reflections computed in the same units as the sky dome.

## Layered Clouds and the "Black Sky" Puzzle

We added Second Life's real cloud noise texture onto an `IsSky` sky dome, complete with a flat cap layer, full-strength detail wisps, and horizon haze — and shared the cloud math with the water shader so clouds reflect cleanly on the surface.

Along the way, we hit a dramatic "black sky" regression where both the sky and water shaders silently failed to compile. The root cause turned out to be a subtle Unreal rule: `UMaterialExpressionCustom` pastes HLSL code *inside* an existing function body, so defining a free helper function inside the node breaks compilation. Fixing that — and adding an automated HLSL scope check in CI so it can never happen again — brought the sky and clouds roaring back.

## Environment Presets, Lighting Controls, and Screenshots

Alongside shader work, we added several everyday viewer features:

- **Environment presets:** Choose between *Use Shared*, *Sunrise*, *Midday*, *Sunset*, and *Midnight* directly in Settings (or via launch flags), with the active preset clearly displayed.
- **Tone mapping & exposure:** Added a live Tone Mapping Mix slider (defaulting to 0 to match crisp, uncrushed cloud whites on OLED displays), neutral white balance options, projector textures as light functions, and lower-hemisphere sky ambient for warmer, more even interiors.
- **Clean screenshots & UI tweaks:** Pressing `F12` or clicking the Screenshot button saves a UI-less PNG with a confirmation toast. The chat bar and top bar auto-hide cleanly, and the chat box stays open after sending until you press `Esc`.

## What's Next

With clouds, water, and presets in place, Week 5 tackles full Firestorm sky parity, a major disk-caching upgrade for fast repeat visits, smoother frame pacing, and our first wave of things that move: spinning prims, GPU particles, and flexible prims.
