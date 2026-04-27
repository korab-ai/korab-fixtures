# korab-fixtures

Frozen, scrubbed inputs + expected outputs that the korab ingest pipeline replays against a fresh Neon branch in integration tests.

This repo is **data-only**. Tooling (the `fixtures:load` and `fixtures:capture` scripts) lives in [`korab-ai/korab`](https://github.com/korab-ai/korab) under `app/scripts/`.

---

## Why a separate repo

Each fixture must ship the work repo it attributes against (as a `git bundle`), the checkpoint tree the agent wrote, the transcripts the agent emitted, and the webhooks GitHub fired. That is too bulky to keep alongside application code, and the cadence is different — fixtures grow as we discover edge cases in production, not on the same beat as feature work.

Expected DB snapshots live here too (alongside the inputs that produce them) rather than in `korab/` so a fixture is one self-contained directory. The schema-hash guard in `fixtures:load` is the coupling that catches drift.

## Per-fixture layout

```
fixtures/<name>/
  fixture.md               # manifest — what case this exercises, in prose
  inputs/
    checkpoints/           # frozen entire/checkpoints/v1 tree (the bag the agent wrote)
    transcripts/*.jsonl    # full.jsonl turn transcripts, one per session
    webhooks/*.json        # webhook payloads (push, pull_request, check_suite, …)
    workrepo.bundle        # git bundle of the work repo the session attributes against
    email_map.json         # deterministic email scrubbing map (see SCRUBBING.md)
  expected/
    schema_hash.txt        # hash of the korab schema this snapshot was generated against
    sessions.json          # expected rows in `sessions` after replay
    turns.json             # expected rows in `turns`
    turn_attribution.json
    turn_tool_calls.json
    commits.json
    commit_hunks.json
    line_provenance.json
    learnings.json
    rule_candidates.json
```

Tables that are empty for a given fixture still get an `expected/<table>.json` file containing `[]` — keeps the diff explicit about "this fixture intentionally has no rows here" vs "we forgot to snapshot this table."

### `fixture.md` — required fields

```markdown
# <slug>

**What this exercises:** <one-sentence hook — the *case*, not the implementation>

**Source:** captured from <session id / synthetic> on <date>

**Notable inputs:**
- <which webhook(s)>
- <which transcript shape — single turn, sub-agent, etc.>

**Notable expected outputs:**
- <which table is the load-bearing one for this case>
- <any specific row(s) that prove the case>
```

The first line ("what this exercises") is what `MANIFEST.md` aggregates.

An [example fixture skeleton](./fixtures/_example/) is checked in to show the directory shape — it has no real data and is excluded from `fixtures:load`.

## Root `MANIFEST.md`

One-line index of every fixture, kept in sync by the capture script. Each row points at the per-fixture `fixture.md` and quotes its "what this exercises" hook so a contributor browsing the repo sees the coverage matrix at a glance.

See [`MANIFEST.md`](./MANIFEST.md).

## Scrubbing contract

Every fixture in this repo passes the scrubbing contract documented in [`SCRUBBING.md`](./SCRUBBING.md). Short version:

- **No secrets.** No tokens, API keys, `Authorization` headers, GitHub App private keys, OAuth codes, JWTs, or signed webhook secrets.
- **No real emails.** Author/committer emails are replaced via a deterministic hash → synthetic mapping (`fixture-NNNN@fixtures.korab.ai`). The mapping lives at `inputs/email_map.json` inside the fixture.
- **No real absolute paths.** `$HOME`, `/Users/<name>/`, and `C:\Users\<name>\` are rewritten to `/home/fixture/` in transcripts, checkpoints, and webhooks.
- **No internal hostnames or IPs.** Replace with `fixtures.korab.ai` / `203.0.113.1` (TEST-NET-3).
- **Public commit content is OK** — fixtures may contain real source code if it came from a public repo or the contributor's own work. When in doubt, don't.

The capture script (`bun run fixtures:capture` in `korab/`) runs the scrubber automatically. The scrubber's regex set is the source of truth — see `SCRUBBING.md` for what it catches and how to extend it.

## Versioning

- Expected snapshots are **generated artifacts**, not handwritten. They get regenerated as part of any migration PR in `korab/` that changes schema semantics.
- `expected/schema_hash.txt` records the schema hash the snapshot was generated against. `fixtures:load` refuses to run when the recorded hash does not match the current schema; the fixer is `fixtures:regen <name>`.
- A fixture whose schema hash drifts past one full release is considered stale and gets regenerated before the next CI run that gates on it.

## Self-containment

`fixtures:load` never touches the outside network. Everything a replay needs — git history, webhook bodies, transcripts, checkpoint state — is in the fixture directory. This is the rule that makes fixtures runnable on a laptop without internet, in CI, and on a Neon branch with no GitHub App installed.

## Naming

Fixture slugs are kebab-case, descriptive of the case (not the source session). Good: `multi-commit-mixed-attribution`, `squash-merge-sha-drift`, `tool-heavy-bash-turn`. Avoid: `session-2026-04-22`, `raghu-test-1`.

## Contributing a fixture

1. From `korab/`, run `bun run fixtures:capture --from <session-id> --name <slug>` (KOR-85). The script handles scrubbing, snapshotting, and opening an editor on the manifest stub.
2. Fill in the `fixture.md` "what this exercises" hook in your editor.
3. Run `bun run fixtures:load <slug>` to generate the `expected/*.json` snapshots.
4. Commit + open a PR against this repo. CI will re-run `fixtures:load` against your snapshot.

## Layout out of scope for the bootstrap PR

This PR (KOR-83) is the layout-only scaffold — there are no real fixtures yet. The first batch of fixtures (KOR-86) ships once the load (KOR-84) and capture (KOR-85) scripts are wired up in `korab/`.
