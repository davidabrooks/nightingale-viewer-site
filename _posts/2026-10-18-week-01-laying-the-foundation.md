---
layout: post
title: "Laying the Foundation: A C# Bridge, a Protocol, and an Unreal Engine 5 Spike"
week: 1
date: 2026-10-18
date_range: "October 12 – October 18, 2026 (Project kickoff: October 17)"
summary: "Kicking off the viewer with a clean split architecture: a headless C# LibreMetaverse bridge, a versioned WebSocket protocol, and our first Unreal Engine 5.8 client spike."
---

This week marks the start of our new Second Life viewer project, built around a deliberate architectural split: a headless C# bridge that handles Second Life's networking and protocol, paired with a native Unreal Engine 5 client focused purely on rendering and user experience. Over our opening weekend, we locked down the project scope, shipped our first working bridge milestone, and stood up an initial Unreal Engine 5.8 spike.

## Drawing the Boundaries Early

Building a Second Life viewer from scratch can easily sprawl into trying to solve every platform at once. On day one (October 17), we made a series of firm scope decisions to keep the codebase focused: this viewer is built specifically for human players on desktop Windows, pairing the C# bridge with the Unreal Engine client. Web, mobile, and experimental lightweight clients stay out of scope as separate efforts.

We also locked in our baseline security and reliability rules from the very first commits:

- **Credentials stay safe:** The login prompt appears before the main viewer opens, and passwords stay in memory rather than being stored carelessly.
- **Per-install bridge authentication:** The local WebSocket bridge uses a per-install token so only the local viewer instance can communicate with it.
- **Graceful disconnect recovery:** Network drops under 30 seconds enter a live countdown state machine to recover cleanly, while longer drops return to a known logged-out state.

## Milestone 0: The Headless C# Bridge

With the design anchored, we built Milestone 0 end to end on October 17. Rather than coupling networking directly into the renderer, the C# bridge wraps LibreMetaverse behind an `ISlSession` interface and speaks a versioned JSON protocol (`v0`) over local WebSockets.

By Saturday evening we had a formal protocol schema with offline fixtures and CI checks, both a fake session mode (for fast, repeatable offline testing) and a real LibreMetaverse session supporting live login and chat events, plus a single-executable Windows x64 launcher bundling the bridge and a reference CLI login prompt.

## Milestone 1a: Hello, Unreal Engine 5.8

On Sunday (October 18), we kicked off Milestone 1a: our first Unreal Engine 5.8 C++ client spike. The client connects to the bridge over WebSockets using the same `v0` protocol schema, backed by offline fixtures and a bridge-only launcher mode so both halves can be developed and tested cleanly side by side.

> Keeping Second Life's UDP and LLSD networking isolated in a C# bridge lets the Unreal C++ client stay focused on modern rendering, scene management, and UI — and lets us test both halves independently without requiring a live grid connection for every change.

## How We're Building It: An Agent-Assisted Workflow

Nightingale Viewer is built with AI coding agents doing the engineering under the project owner's direction, and from the first weekend we set that work up with ordinary, disciplined software practice:

- **One pull request per change:** Every change lands through a pull request on a branch, so each step is reviewable and easy to trace.
- **Automated checks from day one:** Our very first bridge milestone shipped with a formal protocol schema, offline fixtures, and CI checks, and a fake session mode lets the bridge and client be tested without a live grid connection.
- **A living decisions log:** Scope and design decisions are written into the project's design document as they are made, so the reasoning behind the code stays on record.
- **Live Second Life testing stays with the project owner:** Agents work from code, offline checks, and documentation; hands-on testing on the live grid is the owner's.

Alongside the viewer itself, this blog will follow how that agent-assisted process grows — including how multiple AI agents from different platforms came to collaborate on the project, and how code review between them became more structured over time.

## What's Next

Now that the bridge can log into Second Life and the Unreal client can talk to it, next week is all about bringing the world on screen: streaming region terrain and prims over the wire, decoding real textures and meshes, and surviving first contact with the live grid.
