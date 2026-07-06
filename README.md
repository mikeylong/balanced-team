# balanced-team

`balanced-team` is an Agent Skill for execution tasks that need a small coordinated team, a concrete plan, implementation, and a bounded review/fix cycle.

Use it as shorthand for:

> Recruit and coordinate a balanced team to handle this task, then plan, implement, and review with up to two review loops where subsequent findings can be discovered and addressed.

## Install

Install this repository anywhere your skills-compatible agent loads custom skills from. For filesystem-based clients, clone or copy the repository into that client's skills directory:

```sh
git clone https://github.com/mikeylong/balanced-team.git /path/to/skills/balanced-team
```

Restart or reload your agent if it only discovers skills at startup.

## Examples

```text
Use the balanced-team skill to add CSV export to the dashboard.
```

```text
Use balanced-team to review and harden this release plan.
```
