---
name: full-cycle
description: >-
  Run a change from first request to acceptance scenarios: phased delivery with
  TDD and the smallest complete implementation, optional grilling on open
  decisions, a code review against the agreed requirements, and approval of any
  implemented review corrections before Gherkin scenarios. Wider than
  phased-delivery, which covers only the build phase. Use only when the user
  explicitly invokes full-cycle.
disable-model-invocation: true
---

# Full cycle

The user's message after the invocation is the task. Keep this flow active for that task across turns until step 5 is delivered.

This skill composes other skills. Read each one's SKILL.md from the linked path when its step starts; some are manual-only and do not appear in the host's skill list. Invoking full-cycle counts as explicit invocation of every skill linked here. If a linked file is missing, report it instead of claiming to have applied it.

Precedence: the user's instructions, then this skill, then the composed skills.

## Open product decisions throughout the cycle

At any point in the flow, use [`grilling`](../grilling/SKILL.md) when an open
product decision affects expected behavior or acceptance criteria. This includes
planning, work within or between phases, iteration after user feedback, code
review, and drafting or revising Gherkin scenarios. Invoking `full-cycle` already
authorizes `grilling` whenever this condition arises.

Check the agreed requirements and investigate facts you can verify yourself.
If the user's feedback already settles the decision, apply it within the current
approval. If a choice remains open, pause the affected work and use `grilling`
before committing to an outcome.

Once the user confirms the decision, record it in the agreed requirements.

## Revisiting completed steps

When an agreed change affects a completed step, return to the earliest step
that needs revision. Carry forward work and approvals that still apply. Repeat
the affected verification, review, and approvals before advancing again.

## 0. Start

- Record `git rev-parse HEAD` and the current branch, and tell the user. This is the review base for step 3. If this is not a git repo, ask for a base.
- Run `git status --porcelain`. If the tree is dirty, list the pre-existing modified and untracked paths and ask whether to proceed as is or commit/stash first. If proceeding, keep the list as "pre-existing".
- Run the checks relevant to the task and note any that already fail, so they are not mistaken for new failures.

## 1. Implement

Apply together:

- [`phased-delivery`](../phased-delivery/SKILL.md): use its rules for phase boundaries, including the justification for a single phase, approval checkpoints, and proportional critical review.
- [`tdd`](../tdd/SKILL.md): test-first. Put the proposed seams in each phase proposal; approving the phase confirms them. Pure deletions need no red test; verify with existing checks.
- [`ponytail-local`](../ponytail-local/SKILL.md): the smallest complete implementation.

Apply TDD and the smallest complete implementation within the authorized
phase. Neither determines where the phase ends.

Once the phase's tests pass, complete any behavior-preserving refactoring needed
for its agreed outcome. Rerun the relevant tests before presenting the phase
for approval.

Keep a short list of agreed requirements (task text, grilling outcomes, phase decisions, user corrections). Update it whenever the user changes something. Show it with the review base from step 0 in each approval request, so the user can correct it and both survive a long session.

## 2. Approve the final phase

Wait for the user to approve the final phase. This flow postpones `phased-delivery`'s Gherkin step until step 5.

## 3. Review

Use [`code-review`](../code-review/SKILL.md):

- Base: the commit from step 0. First check `git merge-base --is-ancestor <SHA> HEAD` and that `git log <SHA>..HEAD` contains only this task's commits (no merge or pull from another branch). If not (rebase, amend, merge, branch switch), ask the user for a new base.
- Spec: the requirements list plus the verbatim task text, passed explicitly. It replaces code-review's spec discovery, so no issue tracker is needed.
- Give the reviewers the pre-existing paths from step 0: they must ignore pre-existing changes and mark findings in files changed both before and during the task as uncertain attribution.
- If sub-agents are unavailable, do both axes yourself and say so.

If there are no findings, go to step 5. Otherwise, wait for the user to choose
which corrections to make. If the user chooses to keep the implementation as it
is, go to step 5. Apply the selected corrections test-first for behavior
changes, and run existing tests for behavior-preserving refactors. Then go to
step 4.

## 4. Approve the implemented review corrections

Verify the corrections and report what changed, the verification results, and
any unresolved review findings. Update the agreed requirements if behavior or
scope changed.

Ask the user to approve the implemented result, including behavior-preserving
corrections. Wait for explicit approval of that result before drafting Gherkin
scenarios. If the user requests adjustments within the selected corrections,
apply the same implementation and verification rules, report the updated
result, and request approval again.

## 5. Gherkin

Generate the scenarios as `phased-delivery` describes, using
[the scenario guidelines](../gherkin-scenarios/references/scenario-guidelines.md).
Handle scenario-only feedback in this step. If feedback requires changing the
approved implementation, return to step 1 and draft or revise the scenarios
after the updated implementation goes through review and approval.
