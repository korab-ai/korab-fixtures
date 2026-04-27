# _example

**What this exercises:** Nothing — this is a layout skeleton that documents the on-disk shape of a fixture. Excluded from `fixtures:load`.

**Source:** synthetic, hand-authored as part of KOR-83 bootstrap.

**Notable inputs:**
- (none — this directory exists to show the layout)

**Notable expected outputs:**
- (none — `expected/` would carry per-table snapshots in a real fixture)

---

A real fixture replaces every section above with the case-specific narrative described in `README.md`. The directory layout (`inputs/checkpoints/`, `inputs/transcripts/`, `inputs/webhooks/`, `inputs/workrepo.bundle`, `expected/<table>.json`) is the contract `fixtures:load` (KOR-84) and `fixtures:capture` (KOR-85) hold to.

`fixtures:load` will skip any fixture whose name starts with an underscore — that's how this skeleton stays in the tree without breaking CI.
