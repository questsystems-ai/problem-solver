# Session Handoff — 2026-04-01

## The Product
problem-solver — A code project to design, build, and experimentally evaluate a general-purpose AI research engine. First use case: AETE (AI Economic Transition Engine).

## Stack
Claude API (Anthropic SDK), Python orchestration, file-based ROM/RAM storage.

## Current State
Brand new project. Infrastructure bootstrapped. No engine code yet.

## Done This Session (parent folder)
- Designed experimental architecture: single-agent baseline → multi-agent topology comparison
- Designed ROM/RAM memory protocol (append-only log + distilled working state + checkpoint map)
- Designed spend checkpoint behavior ($0.10 → $1 → $2 → $4 → $8) with time estimates
- Designed user-input flag protocol (flag + guess + continue for autonomous run; injectable for interactive run)
- Designed TRACER-style output format (1 sentence → abstract + outline → full report)
- Wrote `aete/process-pathway.md` — the agent seed document (v1.0)
- Bootstrapped this project

## Pending
1. **Get AETE problem framing from Aaron** — his specific framing of the problem in his voice; seeds the process-pathway with the "why" behind the research
2. **Write the engine runner** — Python script that loads process-pathway + problem framing, calls Claude API, manages ROM/RAM files, tracks spend, writes checkpoints
3. **Run baseline** — fully autonomous at each spend checkpoint; record results
4. **Run interactive** — same seed, inject at user-input flags; compare to autonomous
5. **Design multi-agent experiment** — define topologies, write coordination layer

## Key Files
- `aete/process-pathway.md` — agent seed document, ready to use
- `CLAUDE.md` — full project context and vision

## Quick Verify
```bash
git log --oneline -3
ls aete/
```
