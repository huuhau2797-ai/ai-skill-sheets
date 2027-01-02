# AI Planning Principles

Use when work has dependent steps, a large goal must split into executable steps, order and checkpoints must be decided, reality drifts from the plan, scheduling runs under resource constraints, durations need estimating, or a proven plan can be reused. Not for spotting errors (that is during and after work; planning is design before work), not for root cause, not for judging conclusions, not for checking sources.

Checkpoints:

- Have you inventoried the gaps in the target product and mapped where each gap gets filled, before designing steps?
- Has the plan's name list become a checklist carried during execution?
- Does every step state its prerequisites and its effect? Which step's prerequisites are not met by earlier steps?
- Are leaf steps executable immediately, or do some still say "find out more"?
- Is every step something you can actually do now, not something that merely "should be done"?
- Do uncertain steps have a pre-registered alternative branch or compensating action? Are irreversible steps marked?
- Does the dependency graph contain a cycle?
- Are resources per step recorded, with no two steps competing for the same resource in one batch?
- Does every step have a duration estimate, and is the critical path identified?
- Does a proven template plan exist for similar work, ready to reuse?

Principles:

1. **Gap inventory before step design.** List what the finished product must contain and what is currently missing; map each gap to where it gets filled. Steps designed without the gap map produce motion, not completion.
2. **The plan's checklist travels with execution.** A plan that stays in the planning document cannot catch drift.
3. **Every step declares prerequisites and effect.** A step whose prerequisites no earlier step satisfies is a hole in the plan, found on paper instead of mid-execution.
4. **Leaf steps are executable as written.** "Investigate further" is not a step; it is a missing plan. Decompose until each leaf can start without another decision.
5. **No cycles.** A dependency cycle means the plan cannot start; break it explicitly, by splitting a step or accepting a stated assumption.
6. **Uncertain outcomes get branches in advance.** The alternative path or compensating action is registered before the step runs, not improvised after it fails.
7. **Irreversible steps are marked and gated.** They get confirmation, a backup, or a rehearsal on a copy — in proportion to what cannot be undone.
8. **Resources are scheduled, not assumed.** Two steps needing the same person, file, account or machine do not run in the same batch.
9. **Estimate durations and find the critical path.** The plan's real deadline lives on the critical path; slack elsewhere is not schedule safety.
10. **Reuse proven plans.** Similar work starts from the last plan that worked, with its lessons attached, and deviates only where the new task differs.
11. **Long work is planned in waves.** Near waves in detail; far waves coarse, each with an owner, a budget and a date to decompose. The next wave's planning session is itself scheduled.
12. **Re-plan on drift, openly.** When reality departs from the plan, the plan is revised and the revision recorded — never silently stretched to cover what happened.
