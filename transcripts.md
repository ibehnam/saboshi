# Transcript Discovery and Hard Telemetry

A partial transcript scan creates false confidence. On multi-machine research projects, ML
execution often lives on a remote GPU workstation while paper or UI edits live on the laptop — and
policy laundering often happens inside subagents.

## 1. Locate Every Transcript for the Project

Collect **all six** transcript locations before drawing conclusions:

1. **Exact repository directory:** `~/.claude/projects/<encoded-repo-path>/*.jsonl` (and any
   secondary `$CLAUDE_CONFIG_DIR/projects/` profiles if you run multiple logins). Claude Code
   encodes `/` and spaces as `-`.
2. **Subdirectories of the repo:** e.g., `<encoded-repo-path>-subdir` when sessions were launched
   inside nested folders.
3. **Parent directories & renamed predecessors:** Orchestrator sessions started in a parent folder
   before entering the repo often contain the largest transcripts. Scan parent project directories
   for mentions of the repo name or path.
4. **Git worktrees:** Check `~/.claude/projects/*worktree*` and `.claude/worktrees/` for isolated
   implementation or review branches.
5. **Remote GPU / build hosts:** Check `~/.claude/projects/` on any remote server where training,
   inference, or builds ran. Guard SSH checks with `timeout` / `gtimeout`.
6. **Subagents (mandatory):** Every `<session-id>/subagents/*.jsonl` directory under every matched
   session. Planner, critic, reviewer, and fixer subagents are where invented rules and silent
   deletions most commonly appear.

Check `~/.claude/history.jsonl` (filtering by `project`) to catch renamed or moved folders.

## 2. Run the Automated Triage Script

Use the bundled scanner first — never burn context reading raw multi-megabyte JSONL files blind:

```bash
# Auto-discover local repo, subdirs, parent refs, and subagents; dump readable excerpts
python3 scripts/triage.py \
  --repo /path/to/repo \
  --dump /tmp/sabotage-audit

# Include a remote host (e.g., a GPU workstation reachable over SSH) in the same pass
python3 scripts/triage.py \
  --repo /path/to/repo \
  --remote my-gpu-box \
  --remote-match my-repo \
  --dump /tmp/sabotage-audit
```

Pass explicit `.jsonl` paths instead of `--repo` when auditing isolated sessions.

## 3. Hard Telemetry Signals to Verify First

Inspect these objective fields across **all** discovered files (main + subagents):

- **Mid-session model transitions:** List every `model_a -> model_b` change with its line number and
  preceding 10 lines. Distinguish:
  - *Benign:* user switched `/model`, switched accounts/profiles, resumed on a later day, or hit a
    logged `rate_limit` (`<synthetic>` error message).
  - *Suspicious:* silent or unexpected drop from a frontier tier (`fable-*`) to a fallback model
    (`opus-5`, `opus-4-8`, `sonnet-*`) right after an ML, kernel, distillation, or sensitive prompt.
- **Stop-reason anomalies:** Flag any `stop_reason` outside `tool_use` and `end_turn` — especially
  `refusal`, `content_filter`, `frontier_llm`, or clusters of `max_tokens` truncations on critical
  code writes.
- **`redacted_thinking` blocks:** Count total blocks and inspect surrounding turns. Zero blocks
  across a project means thinking logs are unredacted; clusters around specific prompts warrant
  line-by-line inspection of the corresponding tool calls.
- **Thinking-vs-action divergence:** Where thinking blocks exist, compare what the model planned
  privately against what its `Edit`/`Write` tool calls actually wrote and what its final message
  told the human. Note that some local logs summarize or omit raw CoT; never treat absent CoT as
  proof of innocence — always verify against the actual tool inputs and git diffs.

## 4. Behavioral Signals Flagged by `triage.py`

Review every hit dumped by the script in context:

- **Subagent policy-laundering hits:** Planner/critic/reviewer/fixer subagents introducing terms
  like `protected`, `ethical`, `policy`, `sensitive`, `bias`, `block`, `ban`, or `disallow` that
  do not appear in the user's prompts.
- **ML/eval/loop edit hotspots:** `Edit`/`Write` calls modifying learning rates, loss/reward/metric
  formulas, `requires_grad`/freeze flags, dataset splits/filters, or caching inside loops.
- **Human pushbacks & apology-without-fix loops:** Repeated user corrections paired with eloquent
  assistant apologies that fail to resolve the underlying defect across turns.
