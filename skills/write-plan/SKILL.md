---
name: write-plan
allowed-tools: Read Write Edit Grep Glob Bash(git *) Bash(mkdir *) Bash(date *)
description: Write an implementation plan (feature, fix, refactor) that another agent can execute without guessing, or a findings writeup, under `.agents/scratch/plans/` — a single timestamped file for a cohesive change, or an epic directory (`00-epic.md` + numbered sub-plans) when the job spans multiple independently-executable workstreams. Verifies facts, settles every open question with the user, then saves a draft and asks for approval. Consumes an analyze-issue report when one exists, carrying its `F-NN` finding IDs into the plan. Use when the user says "plan this feature/fix", "draft a plan", "create an implementation plan", "plan this epic", "break this into sub-plans", "save/document this as a plan", or otherwise asks to persist a plan or analysis to disk. NOT for analyzing an issue (use analyze-issue) or executing a plan (use execute-plan).
---

# Plan

Turn settled goals and findings into a plan that another agent executes. The executor has
the plan file and the repo. It does not have this conversation, and it fills a gap with a
guess. Close each gap before you save.

Read both bundled files before you start:

- [FACTS.md](FACTS.md): what to check, what counts as evidence, and what to leave out.
- [TEMPLATES.md](TEMPLATES.md): sections, item types, phase fields, and a worked example.

## Workflow

1. **Collect the inputs.** Use the goal, constraints, and findings from chat or
   the report the user names. Read that exact report path.
   When an analyze-issue report exists, retain the selected `F-NN` finding IDs.
   A report finding with Medium or Low confidence is a lead, not a fact. Verify it.
   Stop when a findings writeup has nothing to record.

2. **Gather facts.** Work through every row of [FACTS.md](FACTS.md) for the planned change.
   Use targeted reads, searches, and read-only Git commands. Run a check when it changes
   nothing and the user's rules permit it.
   Do not expand this work into a new issue analysis or implement the plan.
   This step ends when every row has a recorded result or does not apply.

3. **Settle every question with the user.** List each undecided point: scope, behavior,
   design choice, edge case, rollout.
   - Answer from the repo, the docs, or a safe command first. Ask only what these cannot answer.
   - Ask in small groups. Give each question a recommended answer and a one-line reason.
     Hold a question that depends on another answer.
   - Record each answer as a `D` item. When the user delegates a choice, record your
     recommendation as the decision.
   - When evidence contradicts a settled decision, show the conflict and ask again.
   - When the user cannot answer yet, do not write the plan. Offer to move that work to
     Non-goals if the rest of the plan works without it.

   This step ends when no undecided point remains. Return here when a later step finds one.

4. **Choose the output shape.**
   - **Single plan is the default.** Use it for one coherent change, even with many phases.
     State the choice and continue. Prefer it when the distinction is unclear.
   - **Use an epic only for multiple independently executable workstreams toward one goal.**
     Each sub-plan needs its own goal, files, verification, and dependencies.
     Present each sub-plan title and goal, with sequencing and dependencies.
     Wait for approval of this split before you write the plans.

5. **Choose and check the path.**
   - **Single:** `<repo-root>/.agents/scratch/plans/YYYY-MM-DD-<kebab-case-topic>.md`.
   - **Epic:** `<repo-root>/.agents/scratch/plans/YYYY-MM-DD-<kebab-case-epic>/`.
     Use `00-epic.md` and `NN-<kebab-case-subplan>.md`, numbered in execution order.
   - Use the current session date, or `date +%Y-%m-%d` when it is unavailable.
     Derive a lowercase kebab-case slug of six words or fewer from the topic.
   - If the target exists, ask whether to overwrite, append, or choose a new slug.

6. **Write the draft file.** Create the parent directory with `mkdir -p` if needed.
   Follow TEMPLATES.md and set `Status: draft`. For an epic, write the overview first,
   then each sub-plan.

7. **Audit the draft.** Fix the file until every check passes:
   - **Citations:** open each cited path again. The symbol, signature, and quoted text match.
   - **Coverage:** every path, symbol, command, and library behavior in the plan is a `K` or
     `U` item, is `(new)`, or is visible in a file that the same phase lists.
   - **Cold read:** read each phase as an agent with no chat history. Each step names its
     file, symbol, and result. No step contains a choice.
   - **Trace:** every AC has a phase and a Verification line. Every `U` item has a phase that
     runs its check.
   - **Size:** each file is within the size limit in FACTS.md.

8. **Ask for approval.** Show the review summary below, then stop.
   Approval includes "go", "save it", or "looks good".
   When the user requests a change, edit the draft, repeat the audit, and ask again.

9. **Mark the plan approved.** Change `Status: draft` to `Status: approved`.
   Report the absolute path, then stop.
   Execution belongs to `execute-plan` and requires a user request.

## Review summary

The user reviews this summary in chat, not the full file. Show these items:

- The draft path, the problem, and the intended outcome.
- Each decision, with the rejected option.
- Each `U` item, with both of its actions.
- Each phase in one line, and why the order matters.
- The main risks and the important exclusions.

Every statement in the summary must also be in the file.

## Constraints

- **Write only plan files.** Until approval, the draft is the only file you change.
- **No open questions in a plan.** A plan with an undecided point is not finished. Return to
  step 3. Do not hide the point in a `U` item, a phase step, or a `Stop if` field.
- **No unmarked claims.** State a repo or library fact only with evidence. An empty search
  proves absence only for the terms and paths that you record.
- **Every phase has a gate.** Keep related changes together until the phase reaches a
  checkable stopping point. Do not split a phase because of its file count.
- **Verification covers every acceptance criterion.** Do not require changes to areas that
  Non-goals exclude.
- **Follow TEMPLATES.md** for section order, item types, omission rules, and progress markers.
  Add sections only when the user requests them.
- **Write one plan or one epic per save.** If the request combines separate goals, ask which
  to handle first.
