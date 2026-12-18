# Stack review templates

[SKILL.md](SKILL.md) Steps 5 and 6 use these shapes. Drop a section that is truly empty. Do not pad it.

## File layout

```
.agents/scratch/reviews/stack-<stack-number>/
├── overview.md     # stack overview and verification ledger
├── pr-<n1>.md      # one report per open PR, bottom of the stack first
└── pr-<n2>.md
```

## Per-PR report

Use the report shape of [github-pr-review TEMPLATE.md](../github-pr-review/TEMPLATE.md). Add two things.

In the Context section, add this line after the PR line:

```markdown
- **Stack:** position <k> of <size> in stack <stack-number> · parent #<a> · child #<b> · head `<short-sha>`
```

In a finding, add a `**Stack note:**` part after `**Fix:**` when one of these is true:

- A higher PR fixes the problem: "Fixed by #<m> in this stack. The finding stands if this PR merges alone."
- The finding moved from another PR: "Reported on #<m>. This PR introduced the code."
- The problem breaks a higher PR: "#<m> depends on this at `path:line`."
- The same pattern appears in another PR: "Same pattern in #<m>, finding <ID>."

The posting split of `github-pr-review` keeps every labelled part, so the stack note reaches GitHub too.

## Stack overview

Show this in chat first. Save it as `overview.md`.

~~~~markdown
# Stack review: stack <stack-number> in <owner>/<repo>

**Stack base:** `<branch>` · **Open PRs:** <n> · **Skipped:** #<x> merged, #<y> closed

| Pos | PR | Title | Size | Verdict | 🔴 | 🟡 | 🔵 | Report |
|---|---|---|---|---|---|---|---|---|
| 1 | #101 | <title> | 6 files, +240 −31 | Request changes | 1 | 2 | 0 | `pr-101.md` |
| 2 | #102 | <title> | 3 files, +88 −4 | Approve with nits | 0 | 0 | 2 | `pr-102.md` |

## Across the stack

- <Seam result or cross-PR finding, one line each, with PR numbers and IDs. "Seams checked: no
  problems" when all seams hold.>

## Merge notes

- <Which PR blocks the PRs above it, and why. A rebase warning from Step 0.>

## Verification

<N> claims from <M> subagents: <c> confirmed, <r> rejected, <d> merged, <v> moved, <u> unverified.
~~~~

## Verification ledger

Append this table to `overview.md`. Show it in chat only when the user asks.
Every subagent claim gets one row, including the rejected ones.

| Claim | From | Claim in one line | Outcome | Reason | Final |
|---|---|---|---|---|---|
| 101-1 | #101 | `Save` drops the tx error | confirmed | traced `repo/order.go:88` at `a1b2c3d` | #101 B1 |
| 102-3 | #102 | missing index on `orders.customer_id` | moved | blame shows the migration in #101 | #101 S2 |
| 103-1 | #103 | nil map write in `cache.Put` | rejected | map is set in `NewCache` at `cache.go:12` | none |
| 103-2 | #103 | same tx error as 101-1 | merged | one root cause | #101 B1 |

Outcomes: `confirmed`, `rejected`, `merged`, `moved`, `regraded`, `unverified`. A `regraded` row names the old and the new severity in Reason.
