# Fixture manifest

One-line index of every fixture in this repo. Auto-tended by `fixtures:capture`; PRs that add a fixture must keep this in sync.

| Slug | What it exercises |
| --- | --- |
| _(none yet — first batch lands in KOR-86)_ | _Bootstrap PR (KOR-83) is layout-only._ |

## Coverage targets (KOR-86)

The first batch of fixtures aims to anchor coverage for the cases we keep rediscovering in production. Tracked separately so this manifest stays a status check, not a roadmap.

- [ ] `single-commit-session` — baseline: one session, one commit, all-agent attribution
- [ ] `multi-commit-session` — exercises hunk-apportioning via `turn_attribution.agent_lines_per_turn`
- [ ] `mixed-attribution-commit` — agent + human lines interleaved; exercises the `mixed` attribution path
- [ ] `squash-merge-sha-drift` — feature-branch SHAs differ from post-squash main SHA; exercises session_id stability
- [ ] `tool-heavy-bash-turn` — many `tool_use` blocks per turn; exercises `turn_tool_calls` ingest (priority — unblocks KOR-57/25)
- [ ] `subagent-delegation` — parent session with sidechain `subagent_id`; exercises `turns.subagent_id` promotion
- [ ] `abandoned-session` — trailing turns with `outcome = abandoned` (priority — unblocks KOR-25)
- [ ] `orphan-commits` — commits in the work repo with no session link; exercises the `session_id = null` branch

When a fixture lands, move its row out of "Coverage targets" and into the table above with its actual "what this exercises" hook copied verbatim from `fixture.md`.
