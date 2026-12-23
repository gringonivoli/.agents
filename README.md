# Global agent skills

This repository keeps the skills I use across projects in `~/.agents/skills`. Git gives me a history of changes to my workflows and a way to restore the setup on another machine.

## Start here

Browse the [prompt examples](examples.md) by situation. Each example has a prompt you can copy into Codex or pi and adapt to your project. Both agents load the skills from `~/.agents/skills`; the examples use the `$skill` syntax.

In pi, `$skill` does not load a skill. Write `/skill:name` at the start of the message instead, for example `/skill:full-cycle Remove “Inicio” from the menu.` This matters most for manual-only skills (`disable-model-invocation: true`), which pi hides from the model. In Claude Code, which loads the skills through symlinks in `~/.claude/skills`, use `/name`.

- Work out open product decisions before implementation. [`$grill-me`](skills/grill-me/SKILL.md) is the manual entry point (the agent never invokes it on its own) and starts [`$grilling`](skills/grilling/SKILL.md), which runs the question rounds.
- Build agreed behavior one failing test at a time. [`$tdd`](skills/tdd/SKILL.md)
- Review and approve an intermediate result before moving to the next phase. Combine this with `$tdd` when a phase changes behavior. [`$phased-delivery`](skills/phased-delivery/SKILL.md)
- Run a change from first request to acceptance scenarios with phased delivery, TDD, code review, and approval of any implemented review corrections before Gherkin. [`$full-cycle`](skills/full-cycle/SKILL.md)
- Review a non-critical change later: commit each verified phase locally, then commit applicable review fixes together. Start on a clean branch. [`$auto-full-cycle`](skills/auto-full-cycle/SKILL.md)
- Make an intermittent bug repeatable or measure a slowdown before fixing it. [`$diagnosing-bugs`](skills/diagnosing-bugs/SKILL.md)
- Check a committed branch against both the repo’s standards and the originating spec. [`$code-review`](skills/code-review/SKILL.md)

## Repository layout

- `skills/<name>/SKILL.md` defines each skill. Some directories also contain reference material, scripts, or agent metadata.
- The skill lockfile records installation and source metadata for managed skills. [`.skill-lock.json`](.skill-lock.json)
- Local skills are not in the lockfile and are edited only here: `auto-full-cycle`, `full-cycle`, `gherkin-scenarios`, `pair`, `phased-delivery`, `ponytail-local`, `research-and-learn`, `rex` and `security-review`.

## Maintaining the collection

When changing a skill, review its supporting files and any examples that refer to the changed workflow. Separate commits for upstream updates and local edits make the history easier to follow. When updating an installed skill, review the lockfile change alongside the skill files.

To restore this layout on another machine, place the checkout at `~/.agents` so the skill definitions land in `~/.agents/skills`.
