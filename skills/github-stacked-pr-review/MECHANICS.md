# gh / git mechanics

This file holds the commands that [SKILL.md](SKILL.md) runs. Nothing here decides anything.
The decisions stay in the workflow steps. Get `{owner}/{repo}` from `git remote get-url origin`.

## Resolve the stack (Step 0)

Read the input first:

- A URL with `/pull/<n>`, or "PR <n>", gives a PR number.
- A URL with `/stacks/<n>`, or "stack <n>", gives a stack number.
- A bare number is ambiguous. Try it as a stack number first, then as a PR number. The stack map at the Plan gate shows the result, so the user can correct it.

Find the PR numbers of the stack:

```bash
# From a PR number: the stack that holds it. Empty output means the PR is not in a stack.
gh api "repos/{owner}/{repo}/stacks?pull_request={pr}" --jq '.[0].number // empty'

# From a stack number: its PRs.
gh api "repos/{owner}/{repo}/stacks/{stack}" --jq '.pull_requests[].number'
```

Get the details of each PR. Sort the PRs by `position`. Position 1 is the bottom of the stack.

```bash
gh api "repos/{owner}/{repo}/pulls/{n}" --jq '{number, title, state, draft,
  merged: (.merged_at != null), head: .head.ref, head_sha: .head.sha, base: .base.ref,
  position: .stack.position, stack_base: .stack.base.ref,
  files: .changed_files, additions, deletions}'
```

### Fallback: walk the base chain

The Stacks API returns `404` when the repo has stacked PRs turned off. A stack can also be a plain chain of PRs.
Then walk the chain from the PR that you have. Get the trunk first:

```bash
gh repo view --json defaultBranchRef --jq '.defaultBranchRef.name'
```

- **Down:** while the base ref is not the trunk, find the PR whose head is that base.
  `gh pr list --head {base_ref} --state open --json number,baseRefName`
- **Up:** find the PR whose base is the current head.
  `gh pr list --base {head_ref} --state open --json number,headRefName`

If a head has two or more child PRs, the chain branches. Stop, show the branches, and ask which one to review.
Tell the user in one line that the chain is not a native GitHub stack. Name it `stack-<bottom-pr>` in scratch paths.

## Fetch the code without a checkout (Step 0)

One fetch gets every PR head. This works for a fork PR too. It does not change the working tree.

```bash
git fetch origin {stack_base} pull/{n1}/head pull/{n2}/head pull/{n3}/head
git cat-file -e {head_sha}^{commit}          # each head SHA must exist
git merge-base --is-ancestor {parent_sha} {head_sha} || echo "needs rebase"
```

The parent of the bottom PR is `origin/{stack_base}`. The parent of every other PR is the head SHA of the PR below it.

## Read one PR (Steps 3, 4, 5)

```bash
git diff --name-only {parent_sha}...{head_sha}    # file list of this PR only
git diff --stat {parent_sha}...{head_sha}         # size per file
git diff {parent_sha}...{head_sha} -- {paths}     # diff of this PR only
git show {head_sha}:{path}                        # whole file at the PR head
git grep -n {pattern} {head_sha} -- {paths}       # search at the PR head
```

Compare the file list with `gh pr diff {n} --name-only`. A difference means GitHub shows a stale diff. Report it in the stack map.

## Verify a claim (Step 5)

```bash
# Which commit introduced the anchored line?
git blame -L {line},{line} {head_sha} -- {path}

# Exit 0 means a lower PR or the trunk introduced it. Move the finding down.
git merge-base --is-ancestor {blame_commit} {parent_sha}

# Does a higher PR change the anchored file?
git diff {head_sha} {top_head_sha} -- {path}
```

## Worktrees (Step 2)

Detect the pattern of the repo before you choose a path:

```bash
git worktree list --porcelain | awk '/^worktree /{print $2}'
git grep -il worktree -- '*.md'
```

- Worktrees beyond the main checkout that share one parent directory give the pattern. Copy their directory and their naming style.
- A repo doc that names a worktree location also gives the pattern. A doc beats an observed directory.
- With no pattern, use `<repo-root>/.worktrees/pr-<n>--<short-desc>`. `<short-desc>` is a kebab-case slug of the PR title.

Then create each worktree with the safety checks of `github-pr-review`.
Run steps 1, 3, and 4 of the Worktree section in [its CHECKOUT.md](../github-pr-review/CHECKOUT.md) with your path.
Step 4 applies only to a directory inside the repo. Then add the worktree at the head SHA:

```bash
git worktree add --detach "{worktree_path}" {head_sha}
```

Teardown is manual. Print one line per worktree at the end:

```bash
git worktree remove "{worktree_path}"
```
