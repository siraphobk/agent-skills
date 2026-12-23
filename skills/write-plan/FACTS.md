# Fact gathering

The executor trusts the plan. A wrong fact in the plan does more damage than a missing one.
This file defines what to check, what counts as evidence, and what stays out of the plan.

## Checklist

Work through every row for the planned change. Record only results that pass the inclusion
test below. Do not write "not applicable" rows into the plan.

| Area | Find out |
|---|---|
| Base | Commit, branch, and uncommitted changes in the files to edit |
| Current behavior | What the code to change does now, including its error paths |
| Callers | Every caller of each changed symbol, and what it expects |
| Reuse | Existing helpers for the job, with exact signatures |
| Absence | Helpers or features an agent would expect here that do not exist |
| Tests | Tests that cover this code, their fixtures, and how to run one of them |
| Commands | Exact build, test, and lint commands, their working directory, and services they need |
| Baseline | Result of each gate command before the change, including failures that exist now |
| Configuration | Flags, environment variables, and defaults that change the behavior |
| Data | Schema, constraints, migrations, and existing rows that the change affects |
| Generated code | Files that a tool writes, and the command that writes them |
| Concurrency | Transactions, locks, retries, ordering, and repeated delivery |
| Libraries | Installed version, and the behavior of that version |
| Contracts | API shapes, events, and error strings that other systems depend on |
| Conventions | Repo rules that a general-purpose agent would break |
| History | Earlier attempts or reverts, from `git log` or `git blame` |
| Rollout | Deploy order, compatibility with the old version, and how to revert |

## Evidence

End each `K` item with one tag. The tag says how you verified the fact.

| Tag | Use it when |
|---|---|
| `[read path:line]` | You opened the file and saw it |
| `[ran]` | You ran the command in the item and saw the result |
| `[searched "pattern" in path]` | You searched, and the result supports the item |
| `[docs name version]` | Documentation or source for the installed version states it |
| `[user]` | The user stated it |

- Memory of a library is not evidence. Check the installed version in the lockfile, then
  read its docs or source.
- A symbol name is not evidence of behavior. Read the body before you state what it does.
- An empty search proves little. For an `Absence` item, search two or more likely names.
- When you did not run a command, cite the script or configuration that defines it.
- Anchor to the symbol name. A line number is a hint, because each phase moves the lines.
- Copy exact text for signatures, constraint names, configuration keys, and error strings.
- Refer to a secret by its variable name. Never copy its value.

## Unverified items

A `U` item is allowed only when its check cannot run during planning. There are two cases:
the check needs the output of a phase, or it needs an environment that you cannot use.
If you can check it now, check it now. If only the user can decide it, it is a question.

Both results need a decided action. An action can be "stop and report" when the plan cannot
work without the fact.

## Cautions

A caution names a trap at the point where the executor meets it. Put it in the `Watch` field
of that phase. State the correct action first, then the failure it prevents, then the `K` item
that proves it. A general warning such as "be careful with errors" changes nothing. Leave it out.

Common sources:

- A helper that matches more cases than its name suggests.
- A test command that passes when no test matches the filter.
- A generated file that looks editable.
- Two similar symbols, where one is wrong for this job.
- A command that changes shared or production state. Mark it `(destructive)`, and add a step
  that gets user approval first.

## Inclusion test

Keep a line only if the executor would guess or make an error without it.

- **Include** signatures for code outside the files that the phase edits.
- **Include** reasons, traps, absent helpers, and results that were expensive to find.
- **Leave out** code that the executor sees when it opens a file listed in the phase.
- **Leave out** full implementations. Give the contract and the order of operations.
- **Leave out** rules that the repo's agent instructions already state.
- Write each fact once. Cite its ID everywhere else.

**Size limit:** 200 lines per file. Above the limit, remove repeated text first. Then remove
facts that no phase uses. Then consider an epic. If the plan still needs more lines, keep the
facts and tell the user why in the review summary.
