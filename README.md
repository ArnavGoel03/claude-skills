# arnav-skills

By [Arnav Goel](https://arnavgoel.dev).

Claude Code skills distilled from shipping real software with AI agents:
a production macOS utility app, deployed web games with server-verified
leaderboards, and a nightly AI red-team pipeline that had to learn to close
its own loop.

## Install

```
/plugin marketplace add ArnavGoel03/claude-skills
/plugin install red-team-ledger
/plugin install game-smoke
/plugin install server-verified-scores
```

## Skills

| Skill | What it does |
| --- | --- |
| **red-team-ledger** | Closes the loop on automated code-review findings: a checked-in ledger where every finding is fixed, declined with a reason, or refuted. Born from 20 nightly reports that re-filed the same critical bug 7 times while nobody fixed anything. |
| **game-smoke** | Headless smoke-testing for browser games and canvas/WebGL apps: a seedable debug-hook contract, deterministic forced events, poll-not-sleep discipline, a fast/full suite split, and screenshot verification for visuals. |
| **server-verified-scores** | Anti-cheat leaderboards for deterministic games: the client submits a seed and input trace, the server re-simulates with byte-exact shared physics and stores only the score it computed itself. |

## Why these

Each skill is a workflow that was paid for in real mistakes, not a checklist
written in the abstract. The failure cases cited inside them all happened.
