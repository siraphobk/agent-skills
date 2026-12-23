# write-plan templates

This file defines the plan sections, item types, phase fields, progress markers, and
omission rules. SKILL.md defines the workflow. FACTS.md defines evidence and size.

## Item types

Each type tells the executor to behave differently. Number each type from 1 in each file.

| ID | Meaning | Executor action |
|---|---|---|
| `AC-n` | Acceptance criterion: a checkable statement of done | Prove it in Verification |
| `K-n` | Known: a fact with evidence | Rely on it. Stop if the code contradicts it |
| `D-n` | Decision: a settled choice | Follow it. Do not reopen it |
| `U-n` | Unverified: a fact that cannot be checked yet | Run its check, then take the named action |

Cite an item by ID instead of repeating it. `F-NN` stays reserved for analyze-issue findings.

## Omission rules

- Implementation plans always need the header, Executor rules, Goal, Acceptance criteria,
  Known, Decisions, Unverified, Phased rollout, and Verification.
- When Unverified is empty, write "None." An absent section looks like a forgotten one.
- Omit Non-goals only when no nearby work could enter the plan.
- A pure findings writeup has only the title, `Status`, `Base`, Goal, Known, and Approach.
  Record a point that nobody could determine as a limit of the evidence.

## Required template (single plan, and each sub-plan)

````md
# <Plan Title>

Status: draft
Base: <branch> @ <short sha> (clean | uncommitted changes in <paths>)
Cwd: <directory for every command, relative to the repo root>
Needs: <services, environment variables, and tools that the gates need, or "nothing">

## Executor rules

1. Start only when Status is `approved`.
2. Rely on `K` items and follow `D` items. If the code contradicts one, stop and report it.
3. Run each `U` check at the step that names it. Then take the action for that result.
4. Open the definition of any symbol that this plan does not describe before you call it.
5. Run phases in order. Change only the files that the phase lists.
6. Change `[ ]` to `[x]` only after you run the gate and its output matches.
7. If a step needs a choice that this plan does not settle, stop and ask the user.

## Goal

One paragraph. State the problem and what "done" looks like. When the plan comes
from an analyze-issue report, name the finding IDs it addresses and link the exact
report path.

## Non-goals

Two to four bullets. Each one names nearby work that this plan leaves alone, with
a one-line reason.

## Acceptance criteria

Each one is a fact someone can verify, not a task. Write "a redelivered event
writes no ledger row", not "add dedupe".

- **AC-1** — <checkable statement>
- **AC-2** — <checkable statement>

## Approach

One short paragraph. State the overall change, and define terms that the repo does
not define. Put facts in Known and choices in Decisions.

## Known

One fact per item, with exact names and an evidence tag from FACTS.md.

- **K-1** — `<exact signature>` in `<path>` <what it does>. [read <path>:<line>]
- **K-2** — No <helper> exists. Use <alternative>. [searched "<pattern>" in <path>]
- **K-3** — `<command>` passes at Base. [ran]

## Decisions

- **D-1** — <choice>, because <reason>. Rejected: <option>, because <reason>.

## Unverified

- **U-1** — <fact>. Not checked because <reason>.
  Check: `<command>` in Phase <n>, step <n>.
  If true: <action>. If false: <action>.

## Phased rollout

1. **[ ] Phase 1 — <name>** (AC-1, fixes F-01)
   **Files:** `path/a.go` (`symbolName`, ~88), `path/a_test.go` (new)
   **Does:**
   1. <one action: file, symbol, and result>
   2. <one action>
   **Don't touch:** <nearby code that stays as it is, and why>
   **Watch:** <correct action, the failure it prevents, and the K item>
   **Stop if:** <an observation that shows the plan is wrong>
   **Gate:** `<command>` → <output that proves the check ran and passed>

2. **[ ] Phase 2 — <name>** (AC-2)
   ...

## Verification

End-to-end checks after all phases. execute-plan runs this section verbatim.

- `<command>` → <expected output> (AC-1)
- (manual) <action and required observation> (AC-2)
````

## Phase rules

Each phase delivers one coherent behavior with a checkable stopping point. Make each phase
independently revertible where possible. Split unrelated concerns, not changes that must work
together. Keep the heading and `[ ]` marker format shown above. execute-plan changes the marker.

- **Files:** every path the phase touches, with the symbol and an approximate line. Mark new
  files `(new)`. Name each caller. Do not write "and related callers".
- **Does:** numbered steps with one action each, in execution order. Name the existing helpers to
  call. When a later phase or sub-plan calls a new symbol, give its exact signature here.
- **Don't touch**, **Watch**, **Stop if:** omit a field when it has no specific content.
  `Stop if` names an observation, not an undecided point.
- **Gate:** a copy-pasteable command and output that a skipped check cannot produce. "PASS" alone
  is weak, because `go test -run <name>` also passes when no test matches. Name the failures
  that exist at Base. Use `(manual)` only when no command fits.

For a bug, keep the regression test and the fix in one phase. A step before the fix runs the
test and states the exact failure to expect. That failure is not the phase gate.

## Epic layout

`00-epic.md` holds `Status`, `Base`, the Executor rules, and everything that sub-plans share.
Each sub-plan uses the required template with these differences:

- Its first line is `> Part of the [<epic title>](00-epic.md) epic. Read that file first.`
- It omits `Status`, `Base`, and Executor rules. It keeps `Cwd` and `Needs`.
- It cites a shared item as `epic K-1` or `epic D-1`. Its phases cite only its own ACs.

````md
# <Epic Title>

Status: draft
Base: <branch> @ <short sha> (clean | uncommitted changes in <paths>)

## Executor rules

<The same rules as in the required template.>

## Goal

One paragraph. State the outcome across every sub-plan.

## Non-goals

Work next to the epic that no sub-plan covers, with a one-line reason.

## Acceptance criteria

A few integration-scale statements that are true after every sub-plan lands.

- **AC-1** — <checkable statement spanning sub-plans>

## Known

Facts that two or more sub-plans use. Keep other facts in their sub-plan.

## Decisions

Decisions that two or more sub-plans follow. Include each contract between
sub-plans, with its exact signature or schema.

## Sub-plans

1. `01-<slug>.md` — <one-line goal>  [ ]
2. `02-<slug>.md` — <one-line goal>  [ ]

## Sequencing & dependencies

State which sub-plans block which, and which can run in parallel. Write
"all independent" when there are no ordering constraints.

## Global verification

End-to-end checks after every sub-plan is complete.

- `<command>` → <expected output> (AC-1)
````

Keep the bare `[ ]` at the end of each Sub-plans entry. execute-plan changes it to `[x]`.

## Worked example (single plan)

This example shows the level of detail. The Executor rules are shortened here only.

````md
# Dedupe webhook deliveries by event ID

Status: draft
Base: main @ 4f2c1aa (clean)
Cwd: repo root
Needs: Postgres from `docker compose up -d db`, and `TEST_DATABASE_URL`

## Executor rules

<the seven rules from the required template>

## Goal

Stripe retries webhooks, so the handler can write a second ledger row and charge a
wallet twice. Done means a redelivered event changes nothing. Fixes F-02 from
`.agents/scratch/analysis/2026-06-20-0915-webhook-dupes.md`.

## Non-goals

- Removal of old idempotency keys. It does not affect correctness here.
- The payments path in `billing/charge.go`. It already dedupes.

## Acceptance criteria

- **AC-1** — a second delivery of the same event ID writes no ledger row.
- **AC-2** — that second delivery returns HTTP 200.
- **AC-3** — a first delivery still writes one ledger row and returns HTTP 200.

## Approach

Insert the event ID into the existing `idempotency_keys` table in the same
transaction as the ledger write. A replay then fails on the unique constraint.

## Known

- **K-1** — `handleEvent` writes the ledger row with no dedupe check.
  [read billing/webhook.go:88]
- **K-2** — `handleEvent` has one caller, `ServeWebhook`.
  [searched "handleEvent" in **/*.go]
- **K-3** — `idempotency_keys.key` has a unique constraint.
  [read db/migrations/0012_idempotency.sql:4]
- **K-4** — `IsUniqueViolation(err error) bool` in `db/pg.go` matches every unique
  constraint, not only the key constraint. [read db/pg.go:41]
- **K-5** — No transaction helper exists. `billing/charge.go` calls `BeginTx`
  directly. [searched "BeginTx|WithTx|RunInTx" in **/*.go]
- **K-6** — After an error, Postgres rejects each statement in that transaction
  until rollback. [docs PostgreSQL 16]
- **K-7** — `Truncate(t *testing.T, tables ...string)` in `db/dbtest/dbtest.go`
  empties tables. [read db/dbtest/dbtest.go:30]
- **K-8** — `go test ./billing/...` passes at Base. [ran]

## Decisions

- **D-1** — Rely on the unique constraint. Rejected: select before insert, because
  two deliveries can both pass the select.
- **D-2** — Return 200 for a replay. Rejected: 409, because Stripe retries every
  response outside 2xx.

## Unverified

- **U-1** — The new test leaves no rows for the next run. Not checked because the
  test does not exist yet.
  Check: `go test ./billing/ -run TestWebhookDedupe -count=5 -v` in Phase 1, step 5.
  If true: continue to the gate. If false: call `Truncate(t, "ledger",
  "idempotency_keys")` (K-7) at the start of the test, then repeat the check.

## Phased rollout

1. **[ ] Phase 1 — dedupe webhook deliveries** (AC-1, AC-2, AC-3, fixes F-02)
   **Files:** `billing/webhook.go` (`handleEvent`, ~88), `billing/webhook_test.go` (new)
   **Does:**
   1. Add `TestWebhookDedupe`. Send one event through `ServeWebhook` twice. After
      each call, assert one ledger row and HTTP 200.
   2. Run `go test ./billing/ -run TestWebhookDedupe -v`. Confirm that it fails with
      "want 1 row, got 2".
   3. In `handleEvent`, open a transaction with `BeginTx` (K-5). Insert the event ID
      into `idempotency_keys` first. Then write the ledger row and commit.
   4. If the key insert fails and `IsUniqueViolation` matches, roll back and return
      200 (D-2). Return every other error as the function does now.
   5. Run the U-1 check and take its action.
   **Don't touch:** `billing/charge.go`. It already dedupes.
   **Watch:** Test only the key insert error with `IsUniqueViolation`. The helper also
   matches a ledger conflict, which is a real failure (K-4). Roll back before any
   other query (K-6).
   **Stop if:** step 2 passes, or fails with a different message.
   **Gate:** `go test ./billing/ -run TestWebhookDedupe -count=1 -v` → prints
   `--- PASS: TestWebhookDedupe`.

## Verification

- `go test ./billing/ -run TestWebhookDedupe -count=1 -v` → prints
  `--- PASS: TestWebhookDedupe` (AC-1, AC-2, AC-3)
- `go test ./billing/... -count=1` → `ok` for each package, no `FAIL` (AC-3)
````
