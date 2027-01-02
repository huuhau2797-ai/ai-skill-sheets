# AI Routing Principles

Use when deciding which skill, tool or agent a task belongs to; splitting a task into parts; doing it yourself versus delegating; handing work between agents or sessions; escalating from a cheap destination to an expensive one after failure; re-routing when the old destination changes or loops; recording and reviewing routing decisions; handling work outside the destination's scope; temporarily excluding a destination that just failed.

Not for designing execution steps (Planning), checking sources (Verification), judging conclusions (Reasoning), keeping records (Memory & State — that sheet governs the records traveling with the handover; this one governs where the handover goes), spotting errors, root cause, measuring quality, searching, or presenting. This sheet governs choosing the destination, splitting, delegating, supervising, recording the decision and re-routing.

1. **Classify the task and check the destination's capability scope before routing.** Routing by name resemblance instead of scope is how work lands somewhere that cannot do it.
2. **Keep an "other" category.** Work that fits no category must not be forced into the nearest one. A growing "other" pile is the signal that the taxonomy, not the task, is wrong.
3. **Identify destinations by identifier, not by description.** Names drift; identifiers do not.
4. **Splitting has a stated ceiling.** Decide in advance how far a task may be split. Parallel parts write to different artifacts, never shared state, and conflicts are checked before merging.
5. **A handover package is complete on its own**: the original request, decisions already made and who made them, limits, and links to the files needed. The receiver cannot see your conversation; anything not in the package does not exist for them.
6. **Check a subtask's real state before the next step.** Accepted is not done, running is not finished, and a completion report is a claim to verify, not a fact to relay.
7. **Escalate on failure, in order.** Cheap destination first where failure is cheap; after a genuine failure, move up a level with the failure evidence attached — never resend the same package unchanged and hope.
8. **Re-route when the destination changes or loops.** Repeated rounds without progress are a routing signal, not a reason to push harder in the same place.
9. **Record routing decisions and review them.** Where work went, why, and what came back. Patterns in failed routings are how the taxonomy improves.
10. **Out-of-scope work is returned, not absorbed.** A destination that silently does work outside its scope destroys the boundary information the system routes by.
11. **A destination that just failed is temporarily excluded** for that kind of work, with the exclusion and its expiry recorded — not permanently banned on one failure, and not retried immediately either.
12. **One owner per outcome.** Delegation splits work, never accountability. Whoever routed it still answers for whether the result matches the request.
