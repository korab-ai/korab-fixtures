# Scrubbing contract

Every fixture in this repo is checked in **after** the scrubber has run. The scrubber lives in `korab-ai/korab` (`app/scripts/fixtures-capture.ts`, KOR-85) — this document is the contract the scrubber implements and the rule book a human reviewer uses when authoring or accepting a fixture by hand.

The contract is binding. Failing CI on this repo will land before fixtures gate ingest CI in `korab/`.

---

## What gets scrubbed

### Secrets — strip entirely

The following are stripped from transcripts, checkpoint payloads, webhook bodies, and any captured shell output. The scrubber refuses to write a fixture that still matches any of these patterns.

| Class | Pattern (illustrative) | Replacement |
| --- | --- | --- |
| GitHub tokens (classic) | `gh[pousr]_[A-Za-z0-9]{36,}` | `gh_REDACTED` |
| GitHub fine-grained PATs | `github_pat_[A-Za-z0-9_]{22,}` | `github_pat_REDACTED` |
| GitHub App JWT | `eyJ[A-Za-z0-9_-]+\.[A-Za-z0-9_-]+\.[A-Za-z0-9_-]+` | `JWT_REDACTED` |
| Anthropic keys | `sk-ant-[A-Za-z0-9_-]{20,}` | `sk-ant-REDACTED` |
| OpenAI keys (classic) | `sk-[A-Za-z0-9]{32,}` | `sk-REDACTED` |
| OpenAI project / service-account keys | `sk-(proj\|svcacct)-[A-Za-z0-9_-]{20,}` | `sk-REDACTED` |
| AWS access keys | `AKIA[0-9A-Z]{16}` | `AKIA_REDACTED` |
| AWS secret keys | `aws_secret_access_key\s*[:=]\s*["']?[A-Za-z0-9/+=]{40}["']?` | `aws_secret_access_key=REDACTED` |
| Generic bearer | `Authorization:\s*Bearer\s+\S+` | `Authorization: Bearer REDACTED` |
| Webhook secrets | `X-Hub-Signature-256:\s*sha256=[a-f0-9]+` | header dropped |
| GitHub App private keys | `-----BEGIN (RSA )?PRIVATE KEY-----[\s\S]+?-----END (RSA )?PRIVATE KEY-----` | `PRIVATE_KEY_REDACTED` |
| Database URLs with creds | `postgres://[^@]+@[^/]+/\S+` | `postgres://USER:PASS@host/db` |
| Trigger.dev project tokens | `tr_[a-z]+_[A-Za-z0-9]{20,}` | `tr_REDACTED` |

The scrubber maintains this list as a single regex array; new classes get added to that array, never matched ad-hoc inline.

### Emails — deterministic synthetic mapping

Author and committer emails on real commits are not stripped — `commits.author_email` and `commits.committer_email` are load-bearing for attribution rollups, so an empty value would change ingest behavior. Instead each real email is replaced with a synthetic one via a stable mapping kept inside the fixture:

```
inputs/email_map.json
{
  "real-author@example.com": "fixture-0001@fixtures.korab.ai",
  "another@example.com":     "fixture-0002@fixtures.korab.ai"
}
```

The mapping is **deterministic by hash** (`sha256(email)[:8]` → `fixture-<hash>@fixtures.korab.ai`) so re-capturing the same session produces the same synthetic addresses. The map is committed alongside the fixture so reviewers can see who got mapped to whom.

The `fixtures.korab.ai` domain is reserved — it does not resolve and does not deliver mail. Do not invent your own synthetic domain.

### Absolute paths — rewrite to `/home/fixture/`

Anywhere a transcript or checkpoint embeds a path like `/Users/raghu/code/...` or `C:\Users\Raghu\...`, the scrubber rewrites it to `/home/fixture/code/...`. This includes:

- Tool call args (`Read.file_path`, `Bash.command` with absolute paths, `Edit.file_path`, etc.)
- Tool call results (paths echoed back in stdout)
- Checkpoint metadata
- Webhook `repository.full_name` is **not** rewritten — it's a public identifier. But any local clone path on the customer's machine is.

### Hostnames + IPs — replace with reserved test ranges

| Real | Replacement |
| --- | --- |
| Internal hostnames (anything containing `.korab.dev`, `.internal`, `.local`) | `fixtures.korab.ai` |
| Real IPv4 addresses (anything that isn't already in `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`, or RFC1918) | `203.0.113.1` (TEST-NET-3) |
| Real IPv6 addresses (anything that isn't already in `2001:db8::/32`) | `2001:db8::1` |

### What is **not** scrubbed

- Public commit SHAs, branch names, repo names — these are intrinsic to ingest behavior. Anything that would land in a public commit on GitHub stays.
- Public source code in commits — fixtures may contain real source if it's from a public repo or the contributor's own work. The "no secrets" rule still applies; a fixture that captures `.env` files containing real keys gets the keys stripped, file body left.
- Trigger.dev run IDs — synthetic and short-lived; fine to leave.
- Timestamps — load-bearing for ingest ordering. Left as captured.

---

## How the scrubber proves itself

The capture script does two passes before writing the fixture to disk:

1. **Apply the regex array** described above.
2. **Re-scan the output** with the same regex array. If any pattern still matches, the script aborts with a non-zero exit and the fixture is not written. This is the guard against "the regex was wrong and now we shipped a token."

The scrubber's regex set is exported from `app/scripts/fixtures-capture.ts` and re-imported by a CI job in this repo (`korab-fixtures`) that re-runs the second pass against every committed fixture. A fixture that lands a secret survives until the next push at most.

## Extending the contract

When you find a new secret class in the wild that the scrubber missed:

1. File a Linear issue (`type:ingest`, `area:capture`).
2. Add the regex to the array in `app/scripts/fixtures-capture.ts`.
3. Re-run capture against any fixtures known to contain that class, regenerate `expected/`.
4. Update this document's table.

Do not patch a single fixture in isolation — the regex needs to land or the next capture re-introduces the leak.

## Reviewer checklist

When reviewing a PR that adds a fixture, confirm:

- [ ] No file under `inputs/` matches any pattern in the table above (the CI scrubber-rerun will catch this; eyeballing helps too).
- [ ] `inputs/email_map.json` exists and every email in transcripts/webhooks resolves through it.
- [ ] No `/Users/<name>/` or `C:\Users\<name>\` paths in transcripts.
- [ ] `fixture.md` "what this exercises" hook is filled in (not a `TODO`).
- [ ] `expected/schema_hash.txt` is present and matches the schema hash recorded in the PR description.
