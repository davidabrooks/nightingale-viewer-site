---
layout: post
title: "Two-State Mystery Solved, Smoother Dense Regions, and a Brighter Best Unreal"
week: 11
date: 2026-12-27
date_range: "December 21 – December 27, 2026"
summary: "We closed the two-state dimming bug at its real root cause, made dense regions far smoother to move through, started a big Best Unreal lighting upgrade (sun corona, physical water, Lumen GI on classic skies, shadow-casting prim lights), and moved to independent review on every single pull request."
redirect_from:
  - /blog/2026/12/23/week-11-chasing-a-two-state-shadow-mystery/
---

Mid-week we reported on a bug where the same scene loaded into one of two brightness states from session to session. By Sunday it was closed, and the **Best Unreal** look had started its biggest upgrade yet.

## The Two-State Mystery, Solved

Our mid-week post ended with the divergence pinned to the receiver side of the sun's shadow pipeline. Following the evidence from there led away from shadow maps entirely and into Unreal's **distance-field lighting**: the soft, large-scale ambient occlusion the engine builds from a global distance field of the scene.

The culprit turned out to be timing. Before a prim's real mesh arrives, the viewer shows a simple stand-in shape, and water uses a basic plane. Unreal's built-in basic shapes carry distance-field data, so those short-lived placeholders were writing into the global distance field before the real geometry replaced them. Whether a placeholder got recorded depended on arrival order, which is why the scene settled into one of two states instead of drifting. The fix (#462) keeps every placeholder and water plane out of distance-field lighting from the moment it is created. A new automated check scans the viewer source and fails CI if any future mesh component skips that step.

A second ordering bug came out of the same hunt (#456). The Firestorm look's indoor ambient floor reads a per-face "how much sky can this surface see" value, and a prim could lock in its material before that value had been computed. Now a prim waits briefly for its sky values before its first draw, with a hard cap so nothing waits long, and an audit corrects any surface that was drawn early.

## Moving Through Busy Regions

Live tests in crowded regions showed that the sky-visibility pass behind that ambient floor was too expensive at Second Life scale. Over three PRs we fixed it:

- A **spatial index** over occluders, so each sample ray only checks the objects it could actually hit (#479).
- The pass now runs **off the main game thread** on parallel workers, so two dense neighbouring regions no longer cause a hitch together (#480).
- Idle reflection-probe re-captures with a still camera, leftover diagnostic GPU readbacks, and an unbalanced object-delivery budget were all removed or tamed (#481).

The result is a noticeably smoother walk through dense builds.

## Best Unreal Gets Brighter

With the mystery closed, we turned back to Unreal's showcase look. All of these apply to **Best Unreal only**, and the Firestorm look is unchanged:

- **A real sun:** a soft, blazing sun with glare and an atmospheric corona at every elevation, replacing the flat, sharp-edged disc (#474).
- **Physical water:** Unreal's Single Layer Water shading, with light absorption, volume scattering and animated waves that calm toward the horizon (#472).
- **Lumen global illumination on classic skies** like sunrise, sunset and midnight, where both looks previously used flat ambient light (#467).
- **Shadow-casting prim lights.** Turning on point-light shadows first made scenes darker, because each light sits inside its own glowing prim and the bulb was blocking its own light. The fix stops a light's own emitter from casting its shadow (#471).

## Housekeeping That Matters

- **Login and grids:** a saved-login fallback can no longer borrow an account from a different grid (#463), and the client now warns when an outdated bridge doesn't report which grid it's on (#464).
- **Object cache:** one entry per object instead of stale duplicates left behind when a region hands out new local IDs (#465).
- **Scripted cameras:** follow-cam clear and set messages now always apply in the order the simulator sent them, fixing rare lost camera poses (#476).
- **Dependencies:** the bridge moved to LibreMetaverse 3.5.2, along with several package updates (#477).
- Our static call checker learned to handle nested C++ templates (#460).

## How We Build: Handoffs and Review on Every PR

Two process changes stood out this week.

**Handoffs between agents.** The investigation changed hands mid-week, from one AI developer agent to another on a different platform. The outgoing agent wrote a handoff note with the settled findings, the open questions, the state of the test machine and its branches. The incoming agent picked up from there without redoing earlier work.

**Review on every PR, no exceptions.** Until now, independent review by a model on another AI platform focused on designs, investigations and major merges. Starting this week, **every pull request is reviewed before it merges**, including one-line compiler fixes and urgent hotfixes. The review is tiered: intermediate rounds and routine fixes go to a fast model, and the strongest model is kept for real decision points such as design approval and final merge sign-off.

One lesson: CI can't compile our Unreal C++ on its Linux runners, so two compile issues only surfaced on the Windows desktop build (#478, #482). Each got its own small, reviewed fix.

## What's Next

More Best Unreal: volumetric clouds and cloud shadows, light shafts, volumetric fog, and richer local-light shading are already in review. Expect a very atmospheric Week 12.
