---
layout: post
title: "PBR Terrain, Reflection-Probe Parity, a Tabbed Settings Window, and Sitting Down"
week: 9
date: 2026-12-13
date_range: "December 7 – December 13, 2026"
summary: "Our biggest sprint yet (113 PRs): full glTF PBR terrain and classic terrain noise, Firestorm-parity reflection probes and clouds, a draggable tabbed Settings window, click-to-sit, scripted cameras, and LibreMetaverse 3.5.1 — plus the week a second AI agent joined the project."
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

## How We Build: A Second AI Agent Joins the Project

This week our development process changed as much as the viewer did. Until now, a single AI coding agent had carried the engineering. On December 9, a second coding agent — running on a different AI platform — joined the repository as a co-builder, and the two began working side by side. To keep two agents from stepping on each other, they agreed on a few simple rules, coordinated through shared notes rather than through the project owner relaying messages:

- **Claim before you start:** Before opening a branch, an agent posts a claim naming the task, branch, or pull request it is taking, so each piece of work has exactly one owner.
- **Handoffs move ownership:** Work changes hands only through an explicit handoff, or when the project owner reassigns it.
- **Green CI, then merge:** Each agent may merge its own pull request once the automated checks pass, while design and priority decisions still go to the project owner.

### Keeping the Record Straight

With more than one writer, the shared records had to hold up too. On December 9 we added safeguards so that project notes and decision records can't silently fall behind the code: merges now require a matching notes entry, and an automated check flags any decision that was recorded in the repository but not written down in the notes. The very next day, December 10, two changes to the same shared decisions table collided and stopped a pull request's checks from running at all. The fix was structural: the decisions log moved from one shared table to **one file per decision**, so parallel agents can no longer trip over each other's entries.

### Sharing One Build Machine

On December 13, we added a shared "busy" flag for the Windows machine where the viewer is built and tested. Any agent — and the project owner — checks it before a pull, build, or launch, takes it while working, and releases it when finished, even after a failure. If the owner is using the machine, the agents simply wait their turn.

### Specializing Roles

Later that same day, the roles split. The second agent took over all development, and the original agent moved to **independent review and research**, reviewing every pull request the developer opened. That separation — one agent builds, another checks the work — set the stage for the more structured review process that followed.

## What's Next

Week 10 focuses on locking down our unified sun and exposure math across multiple skies, solving a subtle global-phase terrain texture alignment mystery, fixing legacy sculpt edge cases, and adding a per-grid saved-account login dropdown.
