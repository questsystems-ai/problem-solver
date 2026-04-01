# Session Handoff — 2026-04-01

## The Product
problem-solver — A code project to design and experimentally evaluate a general-purpose AI research engine. "Claude Code of General Problem Solving." First use cases: AETE (AI economic transition) and Education/Teacher Workforce.

## Stack
Claude API (Anthropic SDK), Python orchestration, file-based ROM/RAM storage.

## Current State
**Branch:** main | **Commits:** 3 | **State:** clean

## Done This Session
- Bootstrapped full project infrastructure (CLAUDE.md, skills, hooks, memory)
- Wrote `aete/process-pathway.md` — agent seed v1.0 with full ROM/RAM protocol, spend checkpoints, user-input flag system, TRACER output format
- Wrote `education/process-pathway.md` — teacher workforce / AI adaptive learning seed v1.0
- Updated CLAUDE.md with publication strategy, validation chain, "Claude Code of GPS" framing
- Built `scripts/output/architecture-viz.html` — interactive infographic: single-agent flow diagram + animated multi-agent network (5 topologies with convergence animation)
- Wrote 3 AETE problem framing options (A/B/C) for first run — Option B recommended for baseline

## Theoretical Foundations Established (for CS paper)
- Energy minimization = divergence from truth; ground state = consensus (Hopfield connection)
- LCAO → architecture mixing: each topology is a basis function, coefficients learned by performance
- SCF iteration → run until architecture weights converge
- Simulated Annealing → temperature schedule = spend checkpoint curve (exploration → exploitation)
- Monte Carlo Tree Search → user input flags are tree nodes; MCTS decides which branches to expand
- VMC → trial architecture + sampling + coefficient optimization

## Pending
1. **Write the engine runner** — Python script: loads process-pathway + framing, calls Claude API, manages ROM/RAM files, tracks spend, writes checkpoints
2. **Run AETE baseline** — Option B framing, fully autonomous, each spend checkpoint
3. **Run AETE interactive** — same seed, inject at flags, compare to autonomous
4. **Multi-agent experiments** — define coordination layer, run topologies, measure

## Key Files
- `aete/process-pathway.md` — AETE seed (ready)
- `education/process-pathway.md` — Education seed (ready)
- `scripts/output/architecture-viz.html` — open in browser
- `CLAUDE.md` — full vision and strategy

## Quick Verify
```bash
git log --oneline -5
start scripts/output/architecture-viz.html
```
