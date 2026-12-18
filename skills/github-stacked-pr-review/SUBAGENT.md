# Subagent brief

[SKILL.md](SKILL.md) Step 4 fills this brief once per subagent. A subagent starts with no context, so the brief carries everything.
Replace every `{placeholder}`. Paste the brief as the task text. Keep the return format exactly as written, because Step 5 parses it.

The rules come from `github-pr-review`. Give the subagent the absolute paths of [its SKILL.md](../github-pr-review/SKILL.md) and [its TEMPLATE.md](../github-pr-review/TEMPLATE.md), so it can read them.

~~~~markdown
# Review PR #{n} of a stack in {owner}/{repo}

You review one PR of a stack of {size} PRs. You only read. Edit no file, make no commit, run no
`gh` command that writes, and post nothing.

## The stack

| Pos | PR | Title | Intent |
|---|---|---|---|
| {1} | #{n1} | {title} | {one-line intent} |
| {2} | #{n2} | {title} | {one-line intent} ← you |

## Your assignment

- **PR:** #{n} {title}
- **Chunk:** {all files | chunk name and its purpose}
- **Head SHA:** {head_sha}
- **Parent SHA:** {parent_sha} (head of #{parent} or the stack base)
- **Code access:** {worktree at {path} | no worktree: read with `git show {head_sha}:<path>`
  and search with `git grep -n <pattern> {head_sha}`}
- **This PR's diff only:** `git diff {parent_sha}...{head_sha} -- <paths>`

## Context

- **Intent:** {objective, expected behavior, constraints, non-goals, with sources}
- **Acceptance criteria:** {testable requirements. Inferred ones are labelled}
- **Docs:** {paths or URLs and the relevant sections}
- **Existing review comments:** {short list, or "none"}

## Scope

- **Read in full:** {files}
- **Skim:** {files}
- **Skip as generated:** {files}

## Rules

1. Read {abs path}/github-pr-review/SKILL.md, Step 5. Apply its value hierarchy, security rule,
   migration rule, and test rule.
2. Read {abs path}/github-pr-review/TEMPLATE.md, section Findings. Write each finding in that shape.
3. Review only code that this PR changes. Read lower PRs and unchanged files as context.
4. A problem in code from a lower PR is out of scope. List it under "Inherited" with the file
   and line. Do not grade it.
5. Quote the anchored code in every finding. The main agent checks the quote at {head_sha}.
6. Record what you checked and found correct. That is evidence too.

You are done when you read every "Read in full" file whole, opened every "Skim" file, and
recorded a result for each acceptance criterion.

## Return format

### Findings

#### {n}-{k} · {Blocker|Should-fix|Nit} · `{tags}` · {confirmed|likely|speculative}
<one finding in the TEMPLATE.md shape, Where to Fix>
**Quote:** `path:line` followed by the exact code lines

### Acceptance criteria
| Criterion | Result | Evidence |

### Checked and correct
- <invariant or behavior>: `path:line`

### Inherited
- `path:line`: <problem>. Lower PR: <number, if known>

### Coverage
- Read in full: <files> · Skimmed: <files> · Not read, with reason: <files>

### Open questions
- <question for the author or the main agent>
~~~~
