---
name: ponytail-local
description: Apply Ponytail's approach to choosing the smallest complete implementation for the current task or phase. Use when explicitly invoked as $ponytail-local.
---

# Ponytail Local

Use this guidance to choose an implementation for the current task or approved phase. Follow the active workflow for scope, phase approvals, test order, and review.

## Before editing

- Read the affected flow and identify the callers, tests, fixtures, configuration, and exports the change needs to reach. Check for behavior that callers rely on and changes that could expose data or cause data loss.
- For a bug, trace the affected call sites and fix the cause where the behavior is shared. Before deleting code, check both direct references and indirect uses such as route registrations or configuration.

## Choose the smallest complete change

1. Check whether the agreed behavior needs any new code. Remove redundant code when the existing implementation already covers the need.
2. Reuse a component, helper, or pattern from the repo. Otherwise, check the platform or standard library, followed by dependencies already in use.
3. Write only the code needed to close the remaining gap. Keep existing interfaces, data shapes, and conventions where they fit. Add wrappers, conversions, options, configuration, or dependencies only when they solve a requirement of the current task.

Keep the diff readable and cover the relevant edge cases. When moving or merging code, carry over its safeguards, including validation at trust boundaries, error handling that prevents data loss, access controls, and accessibility. Update affected callers, tests, fixtures, and configuration as part of the same change. Use comments to explain decisions the code cannot show on its own.

## Verify the behavior

Use existing tests or checks that exercise the changed behavior. When risky logic introduces a concrete failure that existing checks would miss, add a focused test or self-check for that failure. Examples include a parser accepting malformed input, a write losing data, or a permissions check allowing access incorrectly. With `$tdd`, cover the risk through the agreed public test seam and follow the active test cycle.

Adapted from [Ponytail’s AGENTS.md](https://github.com/DietrichGebert/ponytail/blob/main/AGENTS.md) and [Ponytail’s skill](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail/SKILL.md).
