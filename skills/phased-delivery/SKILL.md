---
name: phased-delivery
description: >-
  Deliver changes in small, verifiable phases with user approval, critical
  review, and concise Gherkin acceptance scenarios. Use only when the user
  explicitly invokes phased-delivery.
disable-model-invocation: true
---

# Phased delivery

Apply this workflow only when the user explicitly requests this skill. Keep it
active for that task across turns until the user changes the agreement. Respect
the host's operating mode, permissions, and the repository's instructions and
relevant technical skills.

## Find the smallest result a person can review

Use this process when creating or revising a plan and before proposing each
next phase, even for a small change:

1. Inspect the implementation, tests, and available data. Identify the requested
   operations, rules, and contracts. Order them by dependency, not by layer.
2. For each candidate, ask: could the user approve part of this now and request
   changes to the rest later? Split there and repeat while the smaller result
   has a clear purpose, can be checked without future work, and will survive
   later phases. It may build on an earlier approved result.
3. Stop before the split leaves isolated methods, wiring, or tests that only
   make sense with the next change. Keep the implementation, tests, corrections,
   and refactoring for one result together. Files and TDD cycles are not phases.
4. Check the opposite risk: did you split simple checks that belong to one
   responsibility and can be verified together in the same context? Keep
   those checks together. Separate a check that represents a substantial
   business rule or introduces distinct complexity, risk, or dependencies.

Sharing a feature or screen is not enough to merge phases. When in doubt,
prefer separate phases for coherent, independently reviewable results.

A person can review a technical contract in the diff and its tests without a
runnable demo or a new product decision. Give even a routine contract its own
phase when it meets the criteria above.

For example, don't plan “backend for all saved filters → frontend for all
saved filters.” If saving needs a new, reviewable persistence contract, start
with that contract and its tests. If it already exists, start with saving a
filter and seeing it listed after reload. Applying a saved filter and deleting
one are separate later results.

Look ahead for work the plan would introduce and then replace. Reorder it to
avoid throwaway work. For example, retire a login destination together with its
replacement redirect before retiring an unrelated page. If an open UX choice
would change the implementation, a sketch or interaction example can settle it
early. When temporary code must ship, include its purpose and removal condition
in the review.

## Propose the phases

For each phase, name the result to approve and give a concrete check: an action
and expected outcome, or a rule to inspect in the diff and the test or other
evidence that demonstrates it. “Tests pass” alone is not a check. Detail only
the next phase, including what stays out. Keep later phases adjustable.

If proposing just one phase, explain in one sentence why a smaller cut would
lose context or leave nothing independently verifiable. Don't set quotas for
phases, files, lines, or time.

Present the plan and the first concrete phase before implementing it. A request to
implement an agreed plan authorizes its first phase when the host allows execution;
it does not authorize all subsequent phases. Do not ask again for authorization
that the user has already provided for a clearly scoped phase.

## Complete only the authorized phase

Implement and verify the current phase. Select automated tests and checks that
are proportional to the change and its risks, following the repository's guidance;
this workflow sets no fixed test count. Handle review corrections within the phase
without adding approval checkpoints for individual files, edits, or checks. Raise
material changes to behavior or scope before expanding the agreed work.

If unexpected complexity or newly discovered work makes the current step too
broad, pause further implementation and propose a smaller boundary for the user's
approval. Report what is complete and what remains; do not declare the original
phase complete while agreed work is still pending.

At each boundary, compare the actual result with the proposed check. Report
the evidence, limitations, and unresolved findings. If work remains, propose
the next phase concretely and stop for the user's approval. While waiting,
read-only exploration may prepare the proposal, but do not implement the next
phase. Passing tests, reviewer agreement, silence, and elapsed time are not
approval.

Interpret approval in context rather than requiring a fixed phrase. Approval of
a proposed next phase, or acceptance with a clear request to continue, authorizes
that phase. A correction request or acceptance of a completed result alone does
not authorize starting the next phase or unrelated work. A status question does
not cancel the current task; answer it and continue within its authorization.

After the final phase, present the completed work and its verification, request
the user's approval of the result, and stop without generating manual acceptance
scenarios. This also applies to single-phase tasks. If the user requests
corrections, address them within the phase, verify and report the updated result,
and wait for approval again. Treat any explicit change to the approval agreement
as user steering, subject to the host's permissions and operating mode.

## Challenge decisions at useful boundaries

Use independent subagents for critical review of the initial plan and substantive
phase outcomes when their review would materially improve the work and delegation
is available and permitted. Choose the number according to task complexity and
distinct review needs. Ask reviewers to challenge assumptions and compare relevant
alternatives and their tradeoffs. Give each a bounded question and the facts needed
to assess it, without supplying the conclusion to endorse. Do not repeat this
process for every small edit. Keep delegated work within the authorized phase and
its permitted resources.

Use evidence-based discussion to resolve meaningful disagreements. Support findings
with evidence without inventing objections, forcing disagreement, or requiring
consensus. Address relevant findings and verify the result. The primary agent owns
the decisions; reviewers do not authorize phases.

If delegation is unavailable or unjustified, perform critical self-review. When
independent review would matter, disclose its absence. Do not label self-review
independent or ask for extra permission solely because subagents are unavailable.
Keep all user approval checkpoints. Do not install delegation tooling merely to
satisfy this workflow.

## Provide concise functional acceptance scenarios

Generate manual Gherkin scenarios only after the requested functionality is
complete and the user has approved the results of every phase, including the
final phase. Authorization to implement a phase is not approval of its result.
Once all results are approved, provide the scenarios directly using
[the shared scenario guidelines](../gherkin-scenarios/references/scenario-guidelines.md),
without inventing another phase or requesting separate authorization.

Keep automated tests and technical verification within each phase. Do not repeat
manual acceptance scenarios at every internal implementation phase or force them
onto documentation-only work or internal refactors with no behavior change.

Read the file as passive authoring guidance, not as an invocation of another skill.
Keep this workflow's phase approvals and review process. If the guide is missing,
report the unavailable dependency rather than claiming to have applied it.

## Keep the workflow portable

Use the current host's native capabilities and the project's technical guidance;
do not depend on a particular provider, tool API, language, or repository. Do not
impose worktrees, branch names, commits, deployment, or infrastructure steps merely
because this skill is active. The workflow does not expand the task's scope or
execution permissions.
