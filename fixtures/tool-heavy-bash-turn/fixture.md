# tool-heavy-bash-turn

**What this exercises:** A single turn that emits many `tool_use` blocks (Read, Edit, Bash, Grep) — proves `turn_tool_calls` ingest captures every call with stable `(session_id, turn_idx, call_idx)` ordering, that args are persisted as jsonb, and that result previews are trimmed but present. Verification gate for KOR-57 (line drill-down needs the per-tool-call timeline) and KOR-25 (outcome-tag rollups need tool-call counts to be right).

**Source:** synthetic, hand-authored as the priority-1 fixture in KOR-86. Once KOR-147 lands the ingest dispatcher, regenerate `expected/*.json` via `bun run fixtures:load tool-heavy-bash-turn --regen` from `korab-ai/korab` and review the diff before committing.

**Notable inputs:**
- One synthesized push webhook for a single commit with the `Entire-Checkpoint:` trailer linking to this session.
- One turn (`turn_idx = 0`) whose `full.jsonl` contains 5 `tool_use` blocks: Read, Grep, Bash, Edit, Bash. Each has its paired `tool_result`.
- No sub-agent — `subagent_id` stays null. (Sub-agent delegation is its own fixture, separate PR.)

**Notable expected outputs:**
- `turn_tool_calls`: 5 rows for `(session, turn_idx=0, call_idx=0..4)`. Tool names, args jsonb, result preview, `is_sidechain=false` for all. **The load-bearing assertion for this fixture.**
- `turns`: one row with `idx=0`, `outcome` derived from session summary, `files_touched` reflecting the Edit + Bash writes.
- `turn_attribution`: one row attributing all changed lines to the agent.
- `commits` + `commit_files` + `commit_hunks`: one commit with the agent-edited files.
- `sessions`: one row, `agent='claude-code'`, `model='claude-sonnet-4-6'`.

---

## Status

`expected/*.json` files in this fixture are currently empty arrays — the [KOR-147](https://linear.app/korab/issue/KOR-147) follow-up is the dispatcher refactor that lets `fixtures:load` actually replay webhooks into ingest. Once KOR-147 lands, run:

```sh
NEON_API_KEY=<...> bun run fixtures:load tool-heavy-bash-turn --regen \
    --fixtures-repo /path/to/korab-fixtures
```

Review the diff, hand-verify the `turn_tool_calls` rows match the case description above, commit the regenerated snapshots.
