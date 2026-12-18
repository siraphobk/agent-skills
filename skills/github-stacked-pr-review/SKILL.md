---
name: github-stacked-pr-review
allowed-tools: Read Write Grep Glob Task WebFetch Bash(gh *) Bash(git *) Bash(mkdir *)
description: Reviews every pull request in a GitHub PR stack with one subagent per PR, then verifies each finding against the code, removes duplicates across the stack, and writes one post-ready report per PR plus a stack overview in chat. Shows the stack map, review scopes, strategy, and subagent models for approval before any subagent starts. Offers review worktrees that follow the repo's worktree pattern. Use for "review PR stack", "review this stack PR <url>", "review stack <n>", or "review all PRs in this stack". NOT for a single PR (use github-pr-review) or for creating a stack (use github-pr-create).
argument-hint: "[stack URL, stack number, or PR number]"
---

# GitHub Stacked PR Review

Review all PRs of a stack in parallel. Subagents find problems. The main agent verifies, dedupes, and writes the reports.
Subagent output is a set of claims. Only findings that the main agent verified go into a report.

This skill uses the review rules of the sibling `github-pr-review` skill. Read [its SKILL.md](../github-pr-review/SKILL.md) Steps 2, 3, 5, and 6 before Step 1 here.
Those steps own the value hierarchy, the severity rules, the migration rule, the file ranking, and the posting rules.
[Its TEMPLATE.md](../github-pr-review/TEMPLATE.md) owns the finding shape and the per-PR report shape.
Commands for every step are in [MECHANICS.md](MECHANICS.md).

## Workflow

### Step 0: Find the repo and the stack

- The PR `owner/repo` must match the `origin` of the current clone. Stop and tell the user if it does not match.
- Resolve the input to an ordered list of PRs, bottom to top. The input is a stack URL, a stack number, a PR URL, or a PR number.
- Record for each PR: number, title, state, head ref, head SHA, base ref, and size.
- Skip merged and closed PRs. Name them in the stack map.
- If the input is one PR that is not in a stack, stop. Recommend `github-pr-review`.
- Fetch every head SHA into the local object store. This does not change the user's checkout.
- Check that each parent head is an ancestor of its child head. A PR that fails this check needs a rebase. Show that in the stack map.

### Step 1: Collect context once

Run Steps 2 and 3 of `github-pr-review` for the whole stack, not per PR.
Read each PR body, linked issues, existing reviews, and inline comments. Read project docs for all affected directories.
Write one short intent and acceptance criteria for each PR. Label inferred criteria.
Do not read implementation hunks yet. The file list of each PR is enough to plan.

### Step 2: Worktree gate

Ask the user: **worktrees** or **no worktrees**.

- **No worktrees.** Subagents read code at the head SHA with `git show` and `git grep`. Nobody runs tests.
- **Worktrees.** One detached worktree per open PR. Subagents work inside them. The user can read the code there too.

For worktrees, detect the repo's worktree pattern first. If no pattern exists, use `<repo-root>/.worktrees/`.
Show every exact path. Wait for an explicit yes before you create any worktree.
Leave the worktrees in place at the end. Print one `git worktree remove <path>` line for each.

### Step 3: Plan gate

Show one block. Then wait for the user to say go.

| Section | What to show |
|---|---|
| **Stack map** | Position, PR, title, head SHA, files and changed lines, state, rebase warning |
| **Intent** | One or two lines per PR, with acceptance criteria and sources |
| **Scope** | Per PR: files to read in full, files to skim, files to skip as generated |
| **Strategy** | One subagent per PR. A PR above ~10 files or ~800 changed lines gets one subagent per chunk. Show the chunks. Name the seams between PRs that the main agent checks itself |
| **Models** | Per subagent: the model, and the reason for it |
| **Open questions** | Gaps in context, and which gaps block judgment |

Choose models from the models that your host offers. Give the strongest model to domain logic, security, concurrency, and migrations.
A smaller model is acceptable for docs, config, and test-only PRs. The user can change any choice.

### Step 4: Fan out

Spawn all subagents in one batch. Fill one brief from [SUBAGENT.md](SUBAGENT.md) for each subagent.
If the host limits parallel subagents, run them in waves from the bottom of the stack to the top.
While the subagents run, do the seam check yourself. See Step 5.

### Step 5: Verify and dedupe

Treat each subagent finding as a claim. Process every claim. Record each outcome in the ledger from [TEMPLATE.md](TEMPLATE.md).

1. **Verify.** Open the anchor at the PR head SHA. Confirm that the quoted code is there. Trace the claimed code path yourself.
   Mark the claim confirmed, rejected, or unverified. A rejected claim needs a reason. An unverified claim keeps that label in the report.
2. **Attribute.** A finding belongs to the PR whose diff introduced the anchored line. Move a finding that a lower PR introduced.
3. **Check later PRs.** Diff the anchored file from the PR head to the top of the stack.
   If a higher PR fixes the problem, keep the finding and its severity. Add a stack note that names the fixing PR. The lower PR can merge alone.
4. **Dedupe.** Two claims with one root cause become one finding on the introducing PR. The same pattern in separate code stays as one finding per PR, with the same wording and a cross-reference.
5. **Seam check.** For each parent and child pair, find interfaces that the parent changes and the child uses. Check types, contracts, error handling, and migrations order.
6. **Re-grade.** Apply the severity rules of `github-pr-review`. Then number the findings per PR as B1, S1, N1.

The step is complete when every claim in the ledger has an outcome and every seam has a result.

### Step 6: Deliver

- Write one report per open PR. Use the per-PR report shape of `github-pr-review` with the stack additions in [TEMPLATE.md](TEMPLATE.md).
- Write the stack overview from [TEMPLATE.md](TEMPLATE.md). Show it in chat first.
- Review the findings with the user one PR at a time. The user accepts or drops each finding. Update the report after each PR.

### Step 7: Post (optional)

Post only the PRs that the user names, after an explicit go for each PR or for "all".
Use the posting rules of `github-pr-review` Step 6. That is one batched review per PR, with every anchor checked against that PR's own diff.
Post from the bottom of the stack to the top.

## Constraints

- **Leave the user's checkout as it is.** Read code at fetched SHAs or in review worktrees. Use no `git checkout`, no `git stash`, and no `gh stack checkout`.
- **Stop at every gate.** Get an explicit yes before you create worktrees, spawn subagents, or post to GitHub.
- **Subagents only read.** A subagent edits no file, makes no commit, and posts nothing.
- **Verify before you report.** A finding that the main agent did not check never appears as confirmed.
- **Keep every claim in the ledger.** Rejected and merged claims stay there, so a later pass does not rediscover them.
- **Never use `APPROVE`.** That click belongs to the user. `COMMENT` is the default event.
- **Scratch output** goes to `.agents/scratch/reviews/stack-<stack-number>/`. Use the bottom PR number when the stack has no number.
- **Handoff.** For a deep walkthrough of one PR from the stack, recommend `github-pr-review` in guided mode. Do not invoke it.
