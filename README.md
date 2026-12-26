# UE5 Multithread R&D Manifesto

**Engine-level research on CPU thread scaling, frame-time stability and rendering efficiency in Unreal Engine 5.8 source, aimed at high-player-count multiplayer games.**

> **Please read this manifesto through to the end.** It explains what this research is, why it matters, how it is being carried out, and where it is going. No engine source, patches or implementation details are published here. This page stays at the level of vision, problems and engineering goals.

## What it is

This is a solo research and development effort on the source code of Unreal Engine 5.8. It is kept separate from my game projects. Its purpose is to understand, at engine level, where frame time is spent and how much more of a modern multi-core CPU the engine can use, so that large multiplayer worlds with many players and many simulated objects stay smooth.

The research looks at three connected areas:

1. **CPU thread scaling.** How simulation work is distributed between the main game thread and worker threads, and where contention and synchronization limit parallel work.
2. **Frame-time stability.** Not just average frame rate, but the spikes: garbage collection pauses, hitches when new areas stream in, and stutter when shaders are prepared for the first time.
3. **Rendering efficiency.** How rendering choices affect GPU and CPU cost, and which trade-offs can deliver strong visuals at a lower cost for large open worlds.

## Why it is being built

High-player-count multiplayer games are often limited by the CPU long before the GPU. Hundreds of players, thousands of built structures, resources, creatures and projectiles all add work that tends to pile up on a small number of threads. A single hitch at the wrong moment ruins a firefight.

My own multiplayer survival game targets up to 350 concurrent players, and that target is a direct motivation. The research is also relevant beyond one game: many indie and mid-size teams ship on Unreal and run into the same ceilings without the resources to investigate the engine internals.

## The problem, at a high level

The initial audit of the engine source identified, conceptually, these pressure points:

- A large share of gameplay simulation still depends on the main game thread, even when some work can run in parallel.
- Creating, tracking and collecting large numbers of engine objects carries shared costs that grow with population.
- Reducing average frame time can hide spikes caused by streaming, object activation and shader preparation.
- Rendering features that look great can be expensive, and some shipped games reach excellent performance by choosing a different balance between visual features and cost.

## Engineering goals

- Keep the engine's core rules intact, including a single clear authority over the game world, while letting suitable simulation work scale across available CPU cores.
- Reduce the amount of per-object overhead the engine has to manage for large populations of simulated entities.
- Judge success by frame-time consistency, including the worst frames, not only by averages.
- Evaluate rendering profiles that trade selected expensive features for performance, measuring GPU cost, CPU submission cost and visual quality together.
- Reduce traversal hitches by preparing work ahead of time and spreading heavy setup across frames.
- Measure before and after every change, with fixed test conditions, and accept only repeatable improvements that do not break gameplay behavior.

All expected gains are treated as hypotheses until they are measured on real builds and real hardware.

## How it is being built

I lead the research as a solo developer. A dedicated AI agent reads the engine source and orchestrates a coding command-line tool running a strong reasoning model, which performs the analysis. The first stage was a read-only static audit of the Unreal Engine 5.8 source, which produced detailed reports on parallel runtime behavior, object lifetime and garbage collection, rendering and streaming, and CPU scheduling. Grok coordinates the overall workflow across my projects.

The next stages are measurement baselines, small and reversible experiments, and careful comparison of serial and parallel behavior.

## Current direction

The research is at the audit and planning stage. The reports define priorities, risks and a measurement plan. No performance claims are made yet. The direction is to establish baselines, prototype the parallel simulation approach on a limited and reversible slice of work, and evaluate rendering trade-offs in controlled scenes before applying anything to a production game.

---

If you are reviewing this for the **Grok for Builders** selection or would like deeper technical details, private repository walkthroughs, or live demos, please reach out via the email on my application (or DM `@KMassaharo` on X).
