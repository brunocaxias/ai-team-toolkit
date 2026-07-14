# Superpowers Import

Source: https://github.com/obra/superpowers
Imported from commit: f268f7c953744036f0fa7e9d4b73535c04e57cb8
Observed release: v6.1.0
Observed commit date: 2026-06-30T11:29:15-07:00
License: see upstream `LICENSE`
Local license copy: `SUPERPOWERS_LICENSE`
Imported path: `skills/*`
Skipped paths: plugin manifests, harness hooks, tests, marketplace/runtime files, repository docs

## Vetting Summary

Skill: Superpowers skills library
Source: https://github.com/obra/superpowers/tree/main/skills
Supports: QA/testing, debugging, planning, implementation workflow, code review, release workflow, skill authoring, and agent coordination.
Verdict: import
Reasoning: The repository contains readable, modular `SKILL.md` packages with clear workflow coverage and recent maintenance. The most useful skills for this toolkit are `systematic-debugging`, `test-driven-development`, `verification-before-completion`, `writing-plans`, `receiving-code-review`, `requesting-code-review`, `dispatching-parallel-agents`, and `using-git-worktrees`.
Risks: Several skills are intentionally prescriptive and use broad trigger language, especially `using-superpowers` and `brainstorming`. Some packages include executable scripts: `brainstorming/scripts/*`, `subagent-driven-development/scripts/*`, `systematic-debugging/find-polluter.sh`, and `writing-skills/render-graphs.js`. These were imported as source assets only; no hooks were installed and no scripts were executed during vetting.
Next action: Keep these as toolkit skills/source material. Review and adapt broad workflow-controller skills before enabling them globally in an agent runtime.

## Imported Skills

- `brainstorming`
- `dispatching-parallel-agents`
- `executing-plans`
- `finishing-a-development-branch`
- `receiving-code-review`
- `requesting-code-review`
- `subagent-driven-development`
- `systematic-debugging`
- `test-driven-development`
- `using-git-worktrees`
- `using-superpowers`
- `verification-before-completion`
- `writing-plans`
- `writing-skills`
