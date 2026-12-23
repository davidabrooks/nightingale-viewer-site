---
layout: post
title: "Mid-Week Deep Dive: Chasing a Two-State Shadow Mystery Inside Unreal's CSM Pipeline"
week: 11
date: 2026-12-23
date_range: "December 21 – December 23, 2026 (In progress)"
summary: "A mid-week engineering detective story: narrowing a rare two-state scene dimming bug past inputs and rasterized shadow maps right down to receiver-side shadow sampling."
---

We're midway through Week 11, and most of our engineering energy over the past three days has gone into one of the most interesting graphics bugs we've encountered on Nightingale Viewer so far: a subtle, reproducible **two-state dimming** effect where the exact same scene settles into either a slightly brighter (`HIGH`) or slightly darker (`LOW`) state from one session to the next.

## Narrowing Down the Suspects

A bug that flips cleanly between two discrete levels — rather than drifting randomly — is almost always a sign of a specific piece of rendering state initializing into one of two configurations. Rather than guessing, we've been eliminating subsystems systematically:

1. **Shadows off collapses the gap:** Turning sun shadows off made the two states converge immediately, narrowing the hunt directly into the Cascaded Shadow Map (CSM) pipeline.
2. **Shadow inputs are identical:** Instrumenting the directional light's shadow setup confirmed that both the shadow-casting object sets and the shadow camera transforms are identical between `HIGH` and `LOW` sessions.
3. **The rasterized shadow map itself is identical:** This week we built an asynchronous GPU depth readback directly in our Unreal Engine fork — copying the covering cascade regions through an `R16F` intermediate buffer and polling the readback across frames without stalling the renderer. Across six certified test sessions (three `HIGH`, three `LOW`), the depth contents of cascades 1 and 2 hashed **bit-for-bit identically** in both cohorts.

## What That Proves — and Where We're Looking Next

Proving that both the shadow inputs *and* the rasterized depth maps are identical is a huge breakthrough: it rules out geometry, culling, camera matrices, and shadow-pass rasterization in one stroke. The divergence is now pinned squarely to the **receiver side** — how the main rendering pass samples that identical shadow map.

The leading candidates live in the per-view directional-light shadow shader parameters computed on the render thread: the PCF filter kernel radius or offset selection, depth/normal bias values, cascade blend factors, or atlas transforms uploaded for the main view.

## Quiet Repo Maintenance Along the Way

On the repository side, it's been a lighter week for merges while the graphics investigation runs on our engine fork — we tightened our C++ `SlCore` static call-arity checker to properly parse nested template angle brackets (`#460`) and cleaned up internal tooling scripts.

## How We Build: The Review Loop in Practice

The shadow investigation above is also a good picture of how our agent-assisted process works day to day. Each step is proposed with its evidence, checked by the independent reviewer on another AI platform, and only then built and run. The reviewer checks the developer's conclusions against the underlying data — this week, for example, verifying from the summary results that the shadow-map depth contents really are identical between the brighter and darker sessions — and weighs whether the proposed next diagnostic fits the investigation's sequence before approving it. Measurement-only builds stay on separate branches and are marked "do not merge", so diagnostic instrumentation never slips into the viewer by accident.

It's a slower, more deliberate rhythm than simply trying the next idea, but for a bug that hides between sessions it is exactly what keeps the elimination honest: every subsystem ruled out has been ruled out on evidence that a second, independent reviewer has checked.

## What's Next

Next up, we're adding a lightweight sampling-parameter ledger to our engine fork to log the exact per-cascade shadow filter, bias, and transform parameters uploaded for the main view across sessions. Once we catch the parameter that splits `HIGH` from `LOW`, we'll design the clean fix, close out the two-state dimming issue, and resume our visual polish pass — including bringing our **Best Unreal** look up to date with all of December's rendering improvements.
