---
name: server-verified-scores
description: Anti-cheat leaderboards for deterministic browser games. Use when building or hardening a game leaderboard where clients cannot be trusted: the client submits a seed plus input trace, the server re-simulates with byte-exact shared physics and computes the score itself. Covers seeded RNG parity, trace verification, physics-drift protection, daily-seed races, and Sybil/rate-limit hardening.
---

# Server-verified scores

Any leaderboard that accepts `POST {score: 999999}` is fiction. The client is
attacker-controlled; the only thing it can be trusted to send is what the
player DID, not what it was worth. The pattern: make the game deterministic,
submit the inputs, replay them on the server, and store only the score the
server computed.

## The pattern

1. **Deterministic simulation.** One seedable PRNG (an integer LCG; float
   PRNGs invite drift), a fixed timestep or clamped recorded dt, and no
   `Math.random` or wall-clock reads inside game logic. Same seed plus same
   inputs must produce the same run on any machine.

2. **Shared physics, byte-exact.** The simulation core (movement formulas,
   caps, derived difficulty values) exists once and runs on both sides:
   either one imported module, or mirrored blocks that are kept byte-exact.
   Hard rule when mirrored: ANY physics change updates every copy in the same
   commit, and a parity test asserts they match. A one-sided tweak does not
   fail loudly; it silently invalidates every verification and corrupts the
   board.

3. **Submit = seed + trace.** The client sends the run seed, a compactly
   encoded input trace (timestamped input edges, not per-frame state), and
   its claimed outcome. The server replays the trace through the shared
   physics, computes the score, and rejects on mismatch beyond a small
   tolerance. The claimed score is never stored, only the recomputed one.

4. **Daily races.** Derive the seed from the UTC date server-side so everyone
   plays the same world and a submitted seed can be validated, not trusted.
   Validate the day string format and range; reject future days.

5. **Physics versioning.** Include the client build version in the submit.
   After a physics change, reject traces from old versions instead of
   re-simulating them wrong.

## Hardening the endpoint

- Rate limit per IP with the platform's trusted forwarding header, in its
  documented trust order, not whatever header arrives first. Cap the
  limiter's key-store size and sweep it.
- Keep-best upsert keyed on (day, normalized name): one row per player per
  day kills flood-the-board Sybil entries without auth.
- Reject impossible claims server-side: if the replay says the run finished,
  a "crashed" claim is a lie, and vice versa.
- CORS allowlist to the game's origins; the API is not a public service.
- Bound trace size before parsing. A verification endpoint that accepts
  unbounded input is a free CPU-burn primitive.
- Fail soft on the client: if the API is down, show local scores with honest
  offline copy instead of blocking play.

## Pitfalls that break verification silently

- **PRNG call order is the contract.** A conditional draw added on one side
  reorders every subsequent draw. Treat draw-order changes as breaking.
- **Transcendental functions drift.** Stick to add/mul/min/max/clamp in the
  scored path where possible; if you need `sin` or `pow`, keep both sides on
  the identical formula and test parity on real traces.
- **Tolerance creep.** A mismatch tolerance exists for float dust, not
  gameplay. If legitimate runs need a loose tolerance, the sim is not
  deterministic yet; fix that instead of widening the gate.
- **Verify the verifier.** Keep a corpus of recorded legitimate traces as
  fixtures; a physics change that breaks replay on them fails CI before it
  corrupts the live board.
