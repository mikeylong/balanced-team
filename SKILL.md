---
name: "balanced-team"
description: "Recruit and coordinate a balanced team for an execution task, then plan, implement, and run up to two review/fix loops."
---

# Balanced Team

Use this skill when the user asks for a balanced team, coordinated execution, or a shorthand for "recruit and orchestrate a balanced team to [task], then plan, implement, and review."

This is a personal workflow skill for execution tasks that benefit from more than one perspective. It turns a broad request into a small role roster, an outcome-driven plan, scoped implementation, and a bounded review/fix cycle.

## Contract

For a substantive execution task, produce:

- a small, balanced role roster matched to the task's real risks
- an outcome-driven plan with clear implementation and verification steps
- scoped implementation unless the user asked for planning only
- review findings labeled only `High`, `Medium`, or `Low`
- up to two review/fix loops where new findings can be discovered and addressed
- a final handoff with changes made, verification, residual risks, and review artifacts when useful

Use available delegation tools when they materially improve the work. If they are unavailable or the task is too small to justify them, simulate the needed perspectives explicitly in the main execution path.

## Operating Rules

- Keep the team as small as the task allows. Add roles only when they cover a real failure mode.
- Prefer outcome-driven work over timeline-style planning.
- Treat review as part of implementation, not a separate afterthought.
- Allow the second review loop to find new issues introduced or exposed by the first fix pass.
- Stop after the second review/fix loop unless the user explicitly authorizes more.
- Respect the active project, tool, and release constraints. If an action is optional, external-facing, irreversible, or outside the user's current authorization, pause and get explicit approval first.

## Workflow

1. Parse the task, success criteria, constraints, and any planning-only or no-filesystem boundaries.
2. Recruit the smallest balanced team for the work. Common roles include lead integrator, implementer, domain reviewer, UX/design reviewer, QA reviewer, security reviewer, performance reviewer, and release reviewer.
3. Write a short plan organized around outcomes, affected surfaces, verification, and stop conditions.
4. Implement the scoped work directly.
5. Run Review Loop 1:
   - inspect the result against the plan and constraints
   - list actionable findings using `High`, `Medium`, and `Low`
   - address the findings that are in scope
   - rerun targeted verification
6. Run Review Loop 2:
   - look for new or remaining issues after the first fix pass
   - address actionable findings that are still in scope
   - rerun targeted verification
7. Stop and prepare the final handoff. Report serious unresolved issues instead of continuing silently.

## Output Guidance

When the work is non-trivial, make the structure visible:

1. `Team`
2. `Plan`
3. `Implementation`
4. `Review Loop 1`
5. `Review Loop 2`
6. `Final Handoff`

For small tasks, compress the structure into natural prose while still applying the same judgment.

The final handoff should include:

- what changed
- what was verified
- any unresolved risks or follow-up work
- review links, local paths, screenshots, reports, or other artifacts when they exist

## Edge Cases

- Planning-only request: do not edit files, run mutating commands, or create external resources.
- Tiny task: use a lightweight team and avoid ceremony.
- Missing delegation tools: proceed with role-based self-review and state that no delegated workers were used if it matters.
- User asks for fewer or more review loops: follow the explicit loop count.
- Review disagreement: resolve by evidence, tests, project instructions, and user-stated constraints.
- Serious unresolved issue after two loops: stop, explain the blocker, and identify the smallest next decision or action.
- Review labels: use exactly `High`, `Medium`, and `Low`; do not use P-number severity labels.

## Example

User: `Use the balanced-team skill to add CSV export to the dashboard.`

Expected response shape:

- `Team`: lead integrator, feature implementer, data-contract reviewer, QA reviewer
- `Plan`: identify the export data source, add the UI control, implement serialization, verify sample output
- `Implementation`: make the scoped changes
- `Review Loop 1`: inspect, list findings, fix actionable issues, rerun targeted checks
- `Review Loop 2`: re-check after fixes, address any new findings, rerun targeted checks
- `Final Handoff`: summarize changed files, verification, residual risks, and review artifacts
