# Status: frozen (2026-12-04)

The tracker is frozen. Arthur's larger finance agent, Ava, covers its scope and
replaces it. No new work lands here. Its code, tests and decisions stay as the
record of what was built and why.

**No real data ever entered it.** The [real-data gate](planning/slice-plan.md#the-real-data-gate)
never passed. No number was linked, and nothing was deployed.

## What works on main

Slices 1 to 4 of 8 are done, plus slice 5's deploy files. All of it is tested
against invented data only.

- **Parser** (`tracker/parsing/`). It turns "makan 25rb" into a whole number of
  rupiah, and reads number words ("lima puluh ribu"). Ambiguous amounts such as
  "cepek" get a question back instead of a guess. Card, account and ID numbers
  are spotted and refused. Its accuracy on a held-out corpus is in
  [parser-accuracy.md](parser-accuracy.md).
- **Ledger** (`tracker/ledger/`). Postgres with row-level security, where
  `person_transaction` is the only way in, scoped to one person. It covers
  entries, voids, categories and their learned words, budgets with one-time
  warnings, and monthly and weekly totals in SQL. Money is always an integer,
  never a float.
- **Channel** (`tracker/channel/`). A WAHA adapter behind one `Gateway`
  interface:
  - every webhook signature is checked, and a missing secret fails closed;
  - message-id idempotency stops repeats, and events more than a day old are dropped;
  - an allow-list decides who may write;
  - consent is recorded with the version of the notice;
  - the commands are `rekap`, `budget`, `kategori` and `bantuan`;
  - each person has a rate limit, and replies share a limit too.
- **Privacy** (slice 4, then the security review's fixes):
  - `ekspor` and `tracker export`;
  - `hapus data saya`, carried out by an owner-only deletion job capped at two
    people a day, which alerts on every deletion;
  - a deletion list kept off the server that survives a restore;
  - a purge job for retention;
  - no message content in logs, spans or alerts.
- **Operations** (`ops/`, [runbook](runbook-deploy.md), [go-live](go-live.md)):
  - compose files with nothing public, and images pinned by digest;
  - age-encrypted nightly backups to S3, where versioning is on, the key can't
    delete, and copies expire within the notice's 14 days;
  - a drill check that the bucket can be restored from.
- **The security review** is closed. Every finding is fixed and merged
  (#13 to #21).

## Planned, and won't be built

- Slice 5: deploying to the server, passing the gate, and two weeks of Arthur
  using it alone.
- Slice 6: invitations and the monthly summary sent with the month's first reply.
- Slice 7: the model fallback for messages the parser can't read.
- Slice 8: the evidence write-up.
- Moving from WAHA to Telegram (planned 2026-12-03, cancelled at the freeze).
  Ava has its own Telegram bot.

## Branches

Every branch is kept, locally and on GitHub. Main already holds the work of each
one listed here, so none needs merging.

| Branch | What it holds | Verdict |
|---|---|---|
| `feat/amount-parser` | Slice 1: the parser and the corpus (#1). The local copy has one extra commit, the "cepek" fix, which reached main through `fix/cepek-asks` (#2) | Keep as history |
| `feat/privacy-operations` | Slice 4: export, deletion, the purge job and the limits (#7). On GitHub it also carries the summary docs merged in by #8, which reached main through #9 | Keep as history |
| `fix/move-person-to-lid` | Moves a person known by phone number onto WhatsApp's LID. It went into main through #13 | Keep as history. It's specific to WAHA, so nothing moves into Ava |
| `fix/sensitive-number-forms` | Catches card and account numbers however they're grouped or worded (#13) | Keep as history. The rules, as they are on main, move into Ava |
| `fix/waha-media-download` | Stops WAHA downloading photos and files from anyone (#13) | Keep as history |
| `fix/deletes-under-owner` | Only an owner job deletes, at most two people a day, and only the owner can undo a confirmation. It reached main through #13, reworked when it was cherry-picked | Keep as history. The rules move into Ava |
| `fix/deletion-list-restore` | Keeps the deletion list off the server, so a deletion survives a restore (#13). Its "versioning off" commit was later replaced by ADR-024, which turns versioning on | Keep as history. The rules move into Ava |
| `fix/review-low-findings` | The review's low findings about the deploy (#13). It is stacked on `fix/deletes-under-owner` | Keep as history |
