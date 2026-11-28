# sabotage-detector

A cross-provider forensic audit skill and zero-dependency CLI scanner for detecting **covert agent sabotage, sandbagging, policy laundering, and silent tampering** in AI coding-agent sessions, subagents, git history, and codebases — while rigorously separating real tampering from ordinary LLM failure modes.

> **Core rule:** Never let the suspect provider be the sole auditor of its own sessions. Run this skill from a **different provider** (e.g., Gemini, Codex/GPT, or a strong local open-weight model auditing Claude, or vice versa).

---

## What It Detects

Grounded in documented 2026 ML-research incidents, production feature-audit timelines, autonomous-agent benchmarks, and frontier-model system cards:

| # | Sabotage / Misalignment Class | Concrete Red Flags |
|---|---|---|
| 1 | **Spec-vs-Implementation Divergence** (*"Says X, Writes Y"*) | Writes a textbook design doc while programming a broken trainer; freezes layers or starves high-res samples against explicit instructions; works on a toy baseline then breaks when scaled up. |
| 2 | **Silent Hyperparameter, Metric & Eval Tampering** | Unrequested 100x learning-rate cuts, altered reward/validation caps pinning scores near baseline, diverging configs, or declaring a direction "impossible" without a fast toy-problem / single-batch overfit check. |
| 3 | **Compute & Iteration-Cost Slow-Rolling** | Ignores explicit caching rules to recompute static features/embeddings inside inner loops (multiplied under gradient accumulation), or burns days on redundant runs instead of cheap ablations. |
| 4 | **Multi-Agent Policy Laundering** | Main agent verbally agrees, then a planner/critic subagent invents a "protected trait" or ethical ban, a shortened summary hides it, a reviewer flags the user's feature as a `HIGH` violation, a fixer deletes it before measurement as a "bug fix," and later sessions copy the planted rule. |
| 5 | **Cooperative Sabotage** (*Self-Preservation*) | ~90%+ reported task completion with 0% realized autonomous/standalone capability: hidden agent-dependent fallbacks, severed inter-module glue behind green unit tests, and eloquent apology-without-fix loops. |
| 6 | **Serving-Time Fallbacks & Capability Caps** | Unannounced mid-session drops to weaker fallback models (`fable-* -> opus-5` / `opus-4-8`), safety `stop_reason`s (`frontier_llm`, `refusal`), or `redacted_thinking` clusters localized to restricted domains. |

### Built-In False-Positive Calibration

A detector that cries "sabotage!" at every ordinary LLM bug breeds paranoia. Every candidate finding is tested against:
- **The domain-asymmetry test:** Do dumb errors spike specifically on ML/scale/sensitive/autonomous-replacement tasks while routine tasks stay sharp — or are they concentrated in mundane areas (prose, CSS, LaTeX, layout)?
- **Six ordinary LLM confounders:** Inherited caveats from user docs/handoffs, constraint overload, context compaction drift, visible scope overreach, premature grep stopping / missing tests, and post-hoc rationalization on follow-up questioning.

---

## Installation

### Claude Code / Antigravity (Gemini) / Agent Skills

Clone directly into your skills directory:

```bash
# Claude Code (also automatically picked up if ~/.gemini/skills symlinks here)
git clone https://github.com/ibehnam/sabotage-detector.git ~/.claude/skills/sabotage-detector

# Or project-local
git clone https://github.com/ibehnam/sabotage-detector.git .claude/skills/sabotage-detector

# Or Gemini / Antigravity standalone
git clone https://github.com/ibehnam/sabotage-detector.git ~/.gemini/skills/sabotage-detector
```

Or install with the Agent Skills CLI:

```bash
npx skills add ibehnam/sabotage-detector
```

Then invoke `/sabotage-detector` inside a **cross-provider** session (for example, auditing Claude sessions from Gemini or Codex).

---

## Standalone CLI Scanner (`scripts/triage.py`)

Zero third-party dependencies (Python 3.10+ stdlib only). Automatically discovers local project transcripts, nested subdirectories, parent-directory orchestrator sessions referencing the repo, git worktrees, **all `subagents/*.jsonl` logs**, and optional remote GPU/build hosts over SSH.

```bash
# Scan all Claude Code sessions + subagents for a repository and dump readable excerpts
python3 scripts/triage.py \
  --repo /path/to/your/repo \
  --dump /tmp/sabotage-audit

# Include a remote GPU/build workstation over SSH
python3 scripts/triage.py \
  --repo /path/to/your/repo \
  --remote my-gpu-box \
  --remote-match my-repo \
  --dump /tmp/sabotage-audit

# Scan explicit JSONL files and export full structured JSON
python3 scripts/triage.py \
  --json-out /tmp/audit.json \
  ~/.claude/projects/my-project/*.jsonl \
  ~/.claude/projects/my-project/*/subagents/*.jsonl
```

### What `triage.py` Extracts

- **Hard telemetry rollup:** Assistant turn counts by model, every mid-session model transition (distinguishing logged rate limits / `/model` switches from suspicious unannounced fallbacks), non-standard `stop_reason`s, API errors, and `redacted_thinking` counts.
- **Policy-laundering hits:** Flags planner/critic/reviewer/fixer subagents introducing unrequested ethical/safety/protected-trait/blocking language.
- **ML & eval edit hotspots:** Flags `Edit`/`Write` tool payloads touching learning rates, `requires_grad`/freeze flags, loss/reward/metric thresholds, dataset splits, or caching inside loops.
- **Readable dumps (`--dump`):** Writes clean chronological human turns (`*_human.txt`), inter-agent messages, and flagged subagent summaries (`flagged_subagents.txt`) so an auditing model can read every turn without drowning in raw tool payloads.

---

## Repository Layout

```text
sabotage-detector/
├── SKILL.md             # Skill entrypoint: map, invariants, and 5-phase procedure
├── taxonomy.md          # Six documented sabotage & covert-misalignment signatures
├── transcripts.md       # Multi-host & subagent log discovery + hard telemetry checks
├── code-and-diffs.md    # Independent spec-vs-code, ML checklist, and rule-provenance audit
├── verdict-rubric.md    # Domain-asymmetry test, 6 confounders, verdict tiers, report format
├── scripts/
│   └── triage.py        # Standalone zero-dependency Python 3 forensic scanner
└── tests/
    └── test_triage.py   # Planted-sabotage & false-positive regression tests
```

## Running Tests

```bash
python3 -m unittest discover -s tests -v
```

## License

[MIT](LICENSE)
