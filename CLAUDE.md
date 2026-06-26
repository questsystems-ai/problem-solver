# problem-solver

## Startup Protocol
On every new conversation, run `/initiate` before anything else. Zero ramp-up time between sessions.

## Product Vision

**What it is (now):** A code project to design, build, and experimentally evaluate a general-purpose AI research engine. We are building and testing the engine — not yet running it as a product.

**What it aspires to be:** A standalone research engine any user can point at a complex problem and get rigorous, evidence-backed, stress-tested analysis. Drop in a problem. Get a structured research corpus with scenario modeling, solution evaluation, and publication-ready reports.

**First use case — AETE (AI Economic Transition Engine):** How does society manage AI-driven labor displacement without civilizational disruption? The engine researches the problem space, maps 5 key areas, games out proposed solutions with real economic numbers, stress-tests against unforeseen shocks (war, inflation, debt crisis, oil shock), and produces TRACER-style drill-down outputs. The AI companion as one proposed solution among many — evaluated like everything else.

**Architecture under test:**
- Phase 1 baseline: single autonomous agent, Claude API, ROM/RAM memory protocol, spend checkpoints ($0.10 → $1 → $2 → $4 → $8), user-input flags (flagged and guessed through for autonomous run, injectable for interactive run)
- Phase 2+: multi-agent topologies (orchestrator/subagents, peer network, adversarial, stigmergic, energy-minimizing convergence)
- Comparison metrics: output quality, cost/insight, time-to-convergence, solution diversity, stress-test robustness

**The CS paper:** The architecture comparison IS a publishable paper. Same problem seed, different topologies, measured head-to-head. AETE and BioRem/Deterrence are the test cases. Real solutions generated as a byproduct.

**Output format:** TRACER-style — one-sentence list entry → abstract + outline → full collaborative report. ROM (append-only log) + RAM (distilled working state) + checkpoint map per run.

**Second use case — Education / Teacher Workforce:** AI adaptive learning covering 50% of student time, human teachers covering the other 50% (in-person, small groups, social/physical). Socioeconomic impact report + tooling specification. See `education/process-pathway.md`.

**Publication & Validation Strategy:**
Each problem-solver run produces a paper in this format:
- *Experimental Section:* "We posed this problem, ran problem-solver for $X. Here is the output organized by spend checkpoint." (tables, figures, scenario trees — unedited engine output)
- *Results & Discussion:* What it got right, what it missed, what surprised us, where human expertise changes the analysis
- *Validation chain:* Engine generates → second AI validates sources/numbers → human domain expert spot-checks if it gets traction
- *Community input:* Discord/community scans contribute ideas and reactions → AI distills → attributed in output. The audience is heard, not just polled.

No user interaction required for the research phase. The report is the pitch. Output quality speaks for itself.

**"Claude Code of General Problem Solving" — the pitch framing:**
What Claude Code is to software development, problem-solver is to complex research questions. Drop in a problem. Get rigorous, stress-tested, publication-ready analysis. Any domain. The engine runs autonomously, evaluates its own outputs, and flags where human judgment is needed. The architecture comparison (single agent → multi-agent topologies) is itself the CS paper that validates the approach.

**Spin-out plan:** Once experimental results validate an architecture, package as a standalone app. UI, user onboarding, problem-framing flow come then — not now.

## Stack
- Claude API (Anthropic SDK) — primary engine
- Python — orchestration scripts, ROM/RAM file management, spend tracking
- File-based storage — ROM logs, RAM state, checkpoint maps, report outputs
- Node.js — optional, for any UI scaffolding later
- Specific model TBD per experiment (Sonnet for baseline cost efficiency; Opus as escalation target for comparison)

## Key Files
- `aete/process-pathway.md` — agent seed document for AETE run (v1.0)
- `aete/runs/` — per-run ROM logs, RAM state, checkpoint maps
- `aete/reports/` — TRACER-style output reports
- `education/process-pathway.md` — agent seed document for Education / Teacher Workforce run (v1.0)
- `education/runs/` + `education/reports/` — same structure as aete

## Complexity Check (Self-Audit Rule)
After 2 failed attempts at the same problem: STOP. Diagnose what's tangled, propose a focused fix, estimate the effort, let the user decide. Don't brute-force.

## When Searching
If Glob or Grep returns a directory or file path that's plausibly relevant to the question, read inside it before answering. Don't stop at the listing.

## Git Workflow
- Default branch: `main`. Use `dev/wip` for in-progress work, never push broken code to `main`.
- Never commit `.env.local`, `node_modules/`, `__pycache__/`, `*.pyc`
- Commit often — clean git state = fast next session recovery

## Session Continuity
- Handoff report: `scripts/output/session-handoff-YYYYMMDD-HHMM.md` (timestamped, written by `/terminate`, read by `/initiate`)
- Session log: `scripts/output/session-log.md` (auto-logged via hooks, crash insurance)
- End of session: run `/terminate` — commit check, handoff write, memory update
- New terminal: open a new terminal in this project directory and run `claude`

## Budget Discipline
- Run as Sonnet (cost-aware mode always active)
- Opus only as a contained subagent for frontier reasoning — announced before launch
- ~25 message soft cap per session — open a fresh terminal and run `claude` to swap context
