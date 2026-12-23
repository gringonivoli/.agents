---
name: auto-full-cycle
description: >-
  Run a non-critical change from first request to acceptance scenarios: phased delivery with
  TDD and the smallest complete implementation, optional grilling on open
  decisions, automatic approval and a local commit per verified phase, a code
  review against the agreed requirements, and one commit for applicable review
  corrections before Gherkin scenarios. Wider than
  phased-delivery, which covers only the build phase. Use only when the user
  explicitly invokes auto-full-cycle.
disable-model-invocation: true
---

# Auto full cycle

The user's message after the invocation is the task. Keep this flow active for that task across turns until step 5 is delivered.

This skill composes other skills. Read each one's SKILL.md from the linked path when its step starts; some are manual-only and do not appear in the host's skill list. Invoking auto-full-cycle counts as explicit invocation of every skill linked here. If a linked file is missing, report it instead of claiming to have applied it.

Precedence: the user's instructions, then this skill, then the composed skills.

Invoking `auto-full-cycle` authorizes all in-scope phases, their proposed test
seams, applicable review corrections, and their local commits. At each approval
checkpoint, report the proposal or verified result and auto-approve it instead
of waiting for the user. This does not override host permissions, operating
mode, repository rules, or the product decisions below.

## Open product decisions throughout the cycle

At any point in the flow, use [`grilling`](../grilling/SKILL.md) when an open
product decision affects expected behavior or acceptance criteria. This includes
planning, work within or between phases, iteration after user feedback, code
review, and drafting or revising Gherkin scenarios. Invoking `auto-full-cycle` already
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

- Record `git rev-parse HEAD` and the current branch, and tell the user. This is the review base for step 3. Stop if there is no Git repository, valid HEAD, or checked-out branch.
- Run `git status --porcelain --untracked-files=all`. If the tree is dirty, list the staged, unstaged, and untracked paths and stop. Do not switch branches, stash, commit, or discard pre-existing work.
- Run the checks relevant to the task and note any that already fail, so they are not mistaken for new failures.

## 1. Implement

Apply together:

- [`phased-delivery`](../phased-delivery/SKILL.md): use its rules for phase boundaries, including the justification for a single phase, approval checkpoints, and proportional critical review.
- [`tdd`](../tdd/SKILL.md): test-first. Put the proposed seams in each phase proposal; approving the phase confirms them. Pure deletions need no red test; verify with existing checks.
- [`ponytail-local`](../ponytail-local/SKILL.md): the smallest complete implementation.

Apply TDD and the smallest complete implementation within the authorized
phase. Neither determines where the phase ends.

Once the phase's tests pass, complete any behavior-preserving refactoring needed
for its agreed outcome. Rerun the relevant tests before auto-approving the phase.
Commit each verified phase, including the final phase, before advancing.

Keep a short list of agreed requirements (task text, grilling outcomes, phase decisions, user corrections). Update it whenever the user changes something. Show it with the review base from step 0 in each phase report, so the user can correct it and both survive a long session.

### Commit each phase and the review corrections

- Check that the branch is unchanged and HEAD is the last recorded commit (initially the review base). Inspect status and diffs, including new files. Stage only the intended changes by explicit path and check `git diff --cached` against the verified result.
- Make one local commit describing the result in the repository's usual style. If the result was already satisfied, report the evidence instead of creating an empty commit. Never bypass hooks, rewrite history, or push. Use new commits when revisiting completed work.
- Confirm the commit has only the expected parent and contains the verified changes. Record its SHA, outcome, and verification evidence. Confirm the branch is unchanged and the tree is clean before advancing.
- Stop on unexpected changes, missing permissions, a failed hook or commit, or a required check that cannot pass after in-scope fixes. Preserve pending work and report the blocker and last verified SHA. Before resuming, recheck the branch, history, and ownership of pending changes. Resolve the blocker and repeat the interrupted checks without duplicating commits.

## 2. Approve the final phase

Confirm the final phase was auto-approved and committed in step 1 if it required changes. This flow postpones `phased-delivery`'s Gherkin step until step 5.

## 3. Review

Use [`code-review`](../code-review/SKILL.md):

- Base: the commit from step 0. First check `git merge-base --is-ancestor <SHA> HEAD` and that `git log <SHA>..HEAD` contains only this task's commits (no merge or pull from another branch). Confirm the branch and clean tree, and match the full commit chain against the recorded SHAs. On divergence, stop and report it instead of changing the base.
- Spec: the requirements list plus the verbatim task text, passed explicitly. It replaces code-review's spec discovery, so no issue tracker is needed.
- If sub-agents are unavailable, do both axes yourself and say so.

If the net diff is empty, report the verified outcome and go to step 5 without
sending an empty diff to reviewers.

If there are no findings, go to step 5. Otherwise, select all valid in-scope
corrections and explain any dismissed or out-of-scope findings. If none apply,
go to step 5. Apply the selected corrections test-first for behavior
changes, and run existing tests for behavior-preserving refactors. Then go to
step 4.

## 4. Approve the implemented review corrections

Verify the corrections and report what changed, the verification results, and
any unresolved review findings. Update the agreed requirements if behavior or
scope changed.

Auto-approve the verified result, including behavior-preserving corrections.
Commit all review corrections together in one local commit using the rules in
step 1 before drafting Gherkin scenarios. If the user requests adjustments
within the selected corrections, apply the same implementation and verification
rules, report the updated result, and auto-approve and commit the adjustments.

## 5. Gherkin

Report the branch, review base, and final status. List the commits in order
with their SHAs, outcomes, and verification evidence. Summarize addressed and
outstanding findings and any limitations.

Generate the scenarios as `phased-delivery` describes, using
[the scenario guidelines](../gherkin-scenarios/references/scenario-guidelines.md).
Handle scenario-only feedback in this step. If feedback requires changing the
approved implementation, return to step 1 and draft or revise the scenarios
after the updated implementation goes through review and approval.
