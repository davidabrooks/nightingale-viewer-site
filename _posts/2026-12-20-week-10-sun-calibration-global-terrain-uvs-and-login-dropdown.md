---
layout: post
title: "Unified Sun Calibration, Global Terrain UVs, Ambient Floors, and a Saved-Account Login Dropdown"
week: 10
date: 2026-12-20
date_range: "December 14 – December 20, 2026"
summary: "Closing multi-sky PBR sun and exposure parity, fixing global-grid terrain UV phase alignment, adding a per-grid login dropdown, fixing legacy torus-shaped sculpts, and starting a two-state dimming investigation. Behind the scenes, our development process moved to a tiered, cross-platform code-review workflow."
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

## How We Build: Tiered, Cross-Platform Code Review

Last week ended with one AI agent developing and another reviewing. This week the review side changed platforms and gained tiers.

On December 14, the agents settled a small but useful convention for their shared discussion threads: each side writes only the note numbers of its own parity (one side odd, the other even) and lists the thread before posting. Two agents replying at the same moment can no longer pick the same number.

On December 15, an independent reviewer on a **third AI platform** took over the reviewer's seat. The developer and the reviewer agreed on a written protocol built around numbered threads, one topic per thread, with a consistent flow:

1. **Spec:** The developer proposes a design or fix, and design questions go to the reviewer *before* anything is built.
2. **Review:** The reviewer approves, approves with changes, or rejects, with reasons, and checks claims against the code or measurements rather than taking them on trust.
3. **Implementation and handback:** The developer builds the change and reports back with evidence — diffs, test results, and captures.
4. **Verification and close:** The reviewer verifies the result, and the thread closes by agreement.

A few refinements followed quickly:

- **Model tiers (December 16–17):** Routine review questions go to a faster reviewer model, while final decisions — merge sign-offs, closing verification gates, and waiver rulings — are reserved for a stronger model and marked as final in the request.
- **Evidence bundles:** Because the reviewer reads named files rather than browsing folders, each review request ships with a bundle containing the full text of every file, diff, and result it refers to, generated at the exact commit under review.
- **The actual pictures (December 17):** When a review turns on how something looks, the reviewer receives the captured frames themselves and is asked for its own independent read, compared against the developer's measurements.
- **Honest completion claims (December 18):** Work is reported as verified or complete only when it cites the review note that settled it.

### The Human Stays in Charge

None of this takes decisions away from the project owner. Architectural choices, visual-look trade-offs, shared defaults, and anything involving spending remain the owner's call. This week, for example, the owner reviewed a capture of the new login dropdown taken from the pull request's own build before approving it, and ruled on how to close a uniformity question after the final-tier reviewer had laid out the options.

## What's Next

In our current partial week (Week 11), that two-state dimming mystery takes centre stage as we trace it all the way into Unreal's Cascaded Shadow Map pipeline.
