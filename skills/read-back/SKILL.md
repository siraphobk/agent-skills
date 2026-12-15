---
name: read-back
allowed-tools: Read Grep Glob
description: >
  Read back the agent's understanding of a task or discussion before it plans or acts. Restates the
  goal, requirements, settled decisions, assumptions, and the numbered steps the agent will take,
  checks coverage against a fixed list of aspects, asks the questions that close each gap, suggests
  improvements, and waits for approval. Use when the user says "read back", "repeat back what you
  understand", "summarize what we discussed", "what's your understanding", "confirm before you
  start", or asks for a check of understanding after an interview or discussion and before a plan
  or execution. NOT for pressure-testing a design (use grill-me), NOT for saving a plan file (use
  write-plan), and NOT for running a plan (use execute-plan).
---

# Read Back

A read-back repeats the agent's understanding to the user, the way a pilot reads back a clearance.
The user confirms or corrects it. No plan, edit, or execution starts until the user approves it.

## Workflow

1. **Collect the sources.** Use the discussion in this conversation. Read every file, issue, or
   report that it names. When the repo can confirm a fact, read the repo instead of asking. A fact
   is settled only when the user or a source states it.

2. **Draft the read-back.** Use the shape in [TEMPLATE.md](TEMPLATE.md). Read it before you draft.
   Write each section in your own words. A copy of the user's words proves no understanding.
   - Mark each item you inferred as an assumption. An assumption that looks like a fact is the
     failure this skill exists to prevent.
   - Write each step as a concrete action: the file, the command, the check, or the approval
     point. A reader must be able to see a wrong step.
   - When the requested work is already complete, write "None. All requested work is complete."
     under Steps I will take. Put the open follow-ups in Gaps. Every step must be real pending
     work.

3. **Check coverage.** Test the draft against each aspect below. An aspect with no answer becomes
   a question in Gaps. Skip an aspect that does not apply to the task.

   | Aspect | Covered when the read-back states |
   |---|---|
   | Goal | what changes, and why, in one sentence |
   | Scope | what is in scope and what is out of scope |
   | Inputs | the sources, data, and existing code the work depends on |
   | Outputs | the files, artifacts, or messages the work produces |
   | Done | an observable condition that ends the work |
   | Constraints | the rules, limits, and conventions the work must keep |
   | Edge cases | unusual input, error paths, and ordering |
   | Verification | the command or check that proves the result |
   | Risks | what can break, and who sees it |
   | Approval points | where the agent stops for the user |

4. **Find improvements.** Look for a simpler approach, a missed risk, a conflict with existing
   code, or a cheaper check. Write each one as a suggestion with a reason.

5. **Present and wait.** Show the read-back, then Gaps, then Improvements, in one message. Number
   every gap question. Give your recommended answer and a one-line reason for each. End with a
   request for approval. Then stop.

6. **Revise until approval.** When the user answers or corrects, update the read-back. Present
   the full read-back again and mark each changed item. Approval is an explicit "approved", "go",
   "yes", or "looks good". An answer to a gap question is not approval.

7. **Continue after approval.** If the user asked for a task before the read-back, do that task
   now, inside the approved read-back. If there was no task, recommend `write-plan` to save the
   result, or `execute-plan` when a plan file already exists. Recommend only. Do not invoke.
   If the work was already complete, approval ends the skill.

## Constraints

- **Read only until approval.** Reads and searches that confirm facts are allowed. Edits, plan
  files, and commands that change state wait for approval.
- **Chat only.** The read-back lives in the conversation, not in a file.
- **Every gap question ships a recommendation.** A bare question gives the thinking back to the
  user.
- **Assumptions stay marked.** Remove the mark only when the user confirms the item.
- **Ask only real gaps.** A gap is a question that the conversation and the repo cannot answer.
- **The approved read-back is the limit.** When the work needs something outside it, stop. Read
  back the change and get approval before you continue.
- **Apply an improvement only after the user accepts it.**
