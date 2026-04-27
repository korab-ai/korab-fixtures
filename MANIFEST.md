# Fixture manifest

One-line index of every fixture in this repo. Auto-tended by `fixtures:capture`; PRs that add a fixture must keep this in sync.

| Slug | What it exercises |
| --- | --- |
| [`tool-heavy-bash-turn`](./fixtures/tool-heavy-bash-turn/) | A single turn that emits many `tool_use` blocks (Read, Edit, Bash, Grep) — proves `turn_tool_calls` ingest captures every call with stable ordering. **Verification gate for KOR-57 / KOR-25.** |
| [`abandoned-session`](./fixtures/abandoned-session/) | A session whose trailing turn carries `outcome = abandoned` — proves the outcome-tag rollups in KOR-25 see and aggregate the abandoned signal. **Verification gate for KOR-25.** |

> Both priority-1/-2 fixtures from KOR-86 ship with empty `expected/*.json` arrays. The dispatcher refactor (KOR-147) is the prerequisite for `fixtures:load` to actually replay webhooks into ingest; once it lands, regenerate via `bun run fixtures:load <slug> --regen` and commit the diffs.

## Coverage targets (KOR-86 — remaining)

- [ ] `single-commit-session` — baseline: one session, one commit, all-agent attribution
- [ ] `multi-commit-session` — exercises hunk-apportioning via `turn_attribution.agent_lines_per_turn`
- [ ] `mixed-attribution-commit` — agent + human lines interleaved; exercises the `mixed` attribution path
- [ ] `squash-merge-sha-drift` — feature-branch SHAs differ from post-squash main SHA; exercises session_id stability
- [x] `tool-heavy-bash-turn` — landed
- [ ] `subagent-delegation` — parent session with sidechain `subagent_id`; exercises `turns.subagent_id` promotion
- [x] `abandoned-session` — landed
- [ ] `orphan-commits` — commits in the work repo with no session link; exercises the `session_id = null` branch

When the next batch lands, move rows out of the checklist into the table above with the "what this exercises" hook copied verbatim from each `fixture.md`.
