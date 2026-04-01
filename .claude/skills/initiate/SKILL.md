---
name: initiate
description: Session startup — orient on projects, check git state, load memories
user-invocable: true
---

## Session Initiation Procedure

You are starting a new session in the **project manager** folder, which contains multiple repos. Run through these steps IN ORDER, then present a concise briefing.

### Step 1: Discover projects

List subdirectories that contain a `.git/` folder:

```bash
ls -d */
```

For each project repo found, run `git status --short` and `git log --oneline -3`.

### Step 2: Check for handoff reports

In each project's `scripts/output/` folder, glob for `session-handoff-*.md` files (timestamped format: `session-handoff-YYYYMMDD-HHMM.md`). Also check for the legacy `session-handoff.md`.

**If only one handoff file exists:** read it and summarize in the briefing.

**If multiple handoff files exist for the same repo** (e.g., two concurrent sessions both terminated), list them with their timestamps and a one-line topic from the filename or first heading. Ask the user:

> "Found [N] handoffs for [repo] — want to continue from the most recent, a specific one, or have me combine them into a merged summary?"

Read whichever file(s) the user chooses. If "combine", synthesize the pending items from both into a single merged pending list, deduplicating where they overlap.

Also check for `notes/strategy.md` and the last 20 lines of `scripts/output/session-log.md` in this parent folder — these give current strategic context and recent session history.

Run the security scan on the keystroke buffer:
```bash
python scripts/keystroke-buffer.py --scan
```
If it reports redactions, show the user a brief warning. If clean, no need to mention it.

Check `notes/scratch.md` and `notes/keystroke-buffer.md` — if either contains anything beyond the header (actual content below the `---` divider), surface it immediately:

> "You have uncleared content in scratch.md: [first 3 lines]. Want to continue from this or clear it?"

This ensures free-association drafts written between sessions don't get lost.

### Step 2.5: Crash detection — recover unterminated sessions

For each project repo, check whether the most recent Claude transcript is newer than the most recent handoff file. If so, a session ended without `/terminate` and needs recovery.

**Detection (run for each repo):**
```bash
# Most recent JSONL for parent project:
ls -t /c/Users/aaron/.claude/projects/C--Users-aaron-Documents-a-i-rons-projects/*.jsonl 2>/dev/null | head -1

# Most recent JSONL for a sub-repo (replace {repo} with folder name, e.g. romantasy-v1):
ls -t "/c/Users/aaron/.claude/projects/C--Users-aaron-Documents-a-i-rons-projects-{repo}/*.jsonl" 2>/dev/null | head -1

# Most recent handoff for a repo:
ls -t {repo}/scripts/output/session-handoff*.md 2>/dev/null | head -1
```

Compare mtimes. If the JSONL file is **newer** than the newest handoff → crashed/unterminated session.

**Recovery (for each crashed session found):**
```bash
# Extract the last ~600 words of conversation from the transcript tail:
tail -c 15000 <jsonl_path> | grep -ao '"text":"[^"]\{30,\}' | sed 's/"text":"//; s/\\n/\n/g' | tail -40
```

This surfaces the last assistant response and any user messages near the crash point.

**In the briefing**, add a "Recovered Session" section for each repo where a crash was detected:
```
### Recovered Session: [repo]
Last exchange before crash:
[last user message + last assistant response, condensed to key points]
Likely next action: [what was about to happen]
```

If no crash is detected for any repo, skip this section silently.

### Step 3: Check memory

Read the memory index (`MEMORY.md` in this project's memory directory) and scan for relevant memories. Read the most important ones (especially feedback and project memories).

### Step 4: Verify cost-aware mode

Check that you are running as **Sonnet** (not Opus). If you detect you are Opus, warn the user immediately:

```
WARNING: COST WARNING: This session is running on Opus. For cost efficiency, restart with Sonnet selected.
Opus should only be used as a subagent for frontier reasoning tasks (see /cost-aware skill).
```

If running as Sonnet, confirm briefly: `Running as Sonnet (cost-aware mode active)`

Read the cost-aware skill (`.claude/skills/cost-aware/SKILL.md`) to load the escalation protocol. All subagents launched this session must use `model: "sonnet"` or `model: "haiku"` unless an explicit Opus escalation is triggered.

### Step 5: Present the briefing

```
## Session Briefing

### Model
[Sonnet or Opus — with cost warning if Opus]

### Projects
[For each repo: name, branch, clean/dirty status, last commit summary]

### Last Sessions
[Key points from any handoff reports found]

### Pending
[What's next across projects, from handoffs + memory]

### Key Reminders
[Any feedback memories — budget discipline, git workflow, etc.]

### Ready
[Suggestions for what to pick up, or "Ready for instructions."]
```

Keep it tight. The user wants to glance at this and know exactly where things stand.
