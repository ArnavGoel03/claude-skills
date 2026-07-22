---
name: game-smoke
description: Headless smoke-testing for browser games, physics sims, and animated canvas/WebGL apps. Use when a game loop needs automated verification and DOM-oriented testing tools cannot assert on it. Installs the debug-hook harness pattern, a seedable window hook that snapshots state and forces events, plus seeded determinism rules, state-machine checks, poll-not-sleep discipline, a fast/full suite split, and screenshot verification for visuals.
---

# Game smoke harness

DOM testing tools assert on elements. Games live in a render loop: state is in
closures and typed arrays, outcomes are emergent, and almost nothing
meaningful is in the DOM until the run ends. The fix is a contract between the
game and the harness: the game exposes a tiny debug hook, the harness drives
every state through it, a seedable PRNG makes runs reproducible, and
screenshots are the only honest gate for visuals.

## The debug hook

Expose one namespaced object (for example `window.__game`) from the game
itself:

- `snap`: one plain object per call with the state enum, speed, position,
  score, timers, and entity counts. Primitives only, no live references.
- `setSeed(n)`: reseeds the world PRNG and resets the world.
- `start()`, `setInput(name, bool)`: drive the game exactly as a player
  would, through the same input path.
- `warp(dist)` or equivalent: jump to late-run states without waiting.
- `forceCrash()` / forced-event helpers: trigger rare outcomes on demand.
- `errs`: an array fed by `window.onerror` and `unhandledrejection`.

Rules: the hook only reads and drives, no test logic inside the game. Ship it
in production (it is tiny and harmless) so the harness tests the real build,
not an instrumented fork.

## Determinism

- Every stochastic system draws from ONE seedable PRNG (an LCG is enough).
  `Math.random` is banned in game logic.
- Seed before every scripted run. A fixed seed turns "the ride sometimes
  crashes early and flakes the suite" into a deterministic pass.
- PRNG call ORDER is part of the seed contract. A conditional draw reorders
  every draw after it, which changes the whole world. Treat draw-order changes
  as breaking changes.
- Forced events pin their actors (a forced crash pins the victim to the
  player's lane) so downstream checks are exact, not probabilistic.

## Harness rules

- Poll conditions, never sleep fixed intervals. A fixed sleep is always
  either too slow or a flake.
- Boot one browser and one page, share them across all sections. Re-booting
  per section multiplies wall-clock by section count.
- Add a harness-only sim timescale (10x to 20x) applied at boot so timed runs
  resolve in hundreds of milliseconds. Keep 1x for anything score-sensitive
  or parity-checked against a server.
- One harness instance per port. Two concurrent runs collide and produce
  timing flakes that read as game bugs.
- Assert zero console errors in every section, not just at boot.

## What to check

- Boot: hook exists, world seeded, no errors.
- Motion: after throttle, speed, distance, and scroll all advance.
- Transitions: pause freezes the clock (two snaps, identical timers), resume
  unfreezes, restart resets.
- Forced outcomes: crash produces the crash state, entities land in finite
  positions, the game reaches its end state afterward.
- End cards and UI: assert content (the card cites its data, buttons carry
  payloads), not mere presence.

## Fast/full split

Tag sections. `fast` runs DOM and state checks only, no timed runs, and
finishes in under 15 seconds: that is the gate for UI and copy edits. The
full suite, including timed rides and screenshot capture, gates physics,
renderer, and scoring changes. Running the full suite on a copy edit is how
teams learn to skip verification entirely.

## Screenshots are the only honest visual gate

A green suite cannot see a black screen, an unfilled SVG, or a crushed
exposure. Capture screenshots at fixed states (menu, mid-run, end card) into
a shots directory and eyeball them, or have the agent read them, before
calling visual work done. Do not bother with pixel-diff thresholds for a live
renderer; they flake on antialiasing and teach threshold-tuning instead of
looking.
