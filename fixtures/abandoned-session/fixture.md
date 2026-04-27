# abandoned-session

**What this exercises:** A session whose trailing turn carries `outcome = abandoned` — proves the outcome-tag rollups in KOR-25 see and aggregate the abandoned signal correctly. The natural shape: agent attempts a refactor across two turns, second turn is abandoned mid-edit (no Bash/test confirmation, no commit). Verification gate for KOR-25.

**Source:** synthetic, hand-authored as the priority-2 fixture in KOR-86 (alongside `tool-heavy-bash-turn`). Once KOR-147 lands the ingest dispatcher, regenerate `expected/*.json` via `bun run fixtures:load abandoned-session --regen` from `korab-ai/korab` and review the diff before committing.

**Notable inputs:**
- One synthesized push webhook for a single commit (turn 0 produced a commit; turn 1 was abandoned and produced none).
- Two turns: turn 0 closes cleanly with a commit; turn 1's `metadata.json` carries `outcome: "abandoned"` and its `full.jsonl` contains an abandoned `tool_use` (Edit started, no `tool_result`, no follow-up assistant `text`).
- No sub-agent.

**Notable expected outputs:**
- `turns`: two rows. `turns[0].outcome` reflects the captured summary; `turns[1].outcome = 'abandoned'`. **The load-bearing assertion for this fixture.**
- `turn_attribution`: one row for turn 0 (turn 1 wrote nothing).
- `turn_tool_calls`: one row for turn 0 (Edit + Bash); the abandoned turn 1's incomplete `tool_use` may or may not appear depending on KOR-25's exact semantics — the regen will pin this down.
- `commits` + `commit_files`: one commit, attributed to turn 0.

---

## Status

`expected/*.json` files in this fixture are currently empty arrays — the [KOR-147](https://linear.app/korab/issue/KOR-147) follow-up is the dispatcher refactor that lets `fixtures:load` actually replay webhooks into ingest. Once KOR-147 lands, run:

```sh
NEON_API_KEY=<...> bun run fixtures:load abandoned-session --regen \
    --fixtures-repo /path/to/korab-fixtures
```

Review the diff, hand-verify `turns[1].outcome == 'abandoned'`, commit the regenerated snapshots.
