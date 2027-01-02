# AI Root-Cause Principles

Use when a failure recurs after being fixed, when the question is why it went wrong rather than what went wrong, when a remedy does not hold, or when choosing an intervention point among candidates. Not for spotting and correcting a single error, not for judging a conclusion's reliability, not for checking sources.

Checkpoints before claiming a cause:

- Have you located the layer that generates the error, or are you chasing the layer where the symptom shows?
- Have you looked at the error's distribution and measured a baseline before forming hypotheses?
- Have you generated several candidates, or only one?
- Has the candidate passed a counterfactual test — fix it, and the error is prevented?
- Does the claimed cause explain both where the error happens (IS) and where it does not (IS NOT)?
- Is the intervention order safety and loss first, then the single failure point or highest leverage within that level?
- If every component is correct and the error still happens, have you examined unsafe control interactions?
- Which barrier should have caught this and did not — and what weakened it?

Principles:

1. **Locate the generating layer.** Symptoms surface downstream of causes. Fixing the symptom layer guarantees recurrence.
2. **Measure the baseline before theorizing.** Distribution first: how often, where, since when, for whom. A cause that cannot explain the distribution is wrong however plausible it sounds.
3. **Define "fixed" before fixing.** What observable change, over what period, counts as the remedy working. Without this, every quiet week looks like success.
4. **Generate multiple candidates.** The first plausible cause is a hypothesis, not a finding. Single-candidate analysis is confirmation with extra steps.
5. **Separate correlation, sequence and cause.** The error following an event is not the error caused by it. Demand a mechanism and a falsification test.
6. **Use IS / IS NOT.** A real cause explains both the cases that fail and the similar cases that do not. A cause explaining only failures explains nothing.
7. **Test counterfactually.** If this candidate were fixed, would the error have been prevented — all of it, or only this instance? Partial prevention means a contributing factor, not the root.
8. **Check the barriers.** Systems usually have a check that should have caught the error. Why it did not fire, or fired and was ignored, is often the actionable root.
9. **Watch for interaction failures.** Every component correct, system wrong: the defect lives in the interaction, and component-level fixes will not reach it.
10. **Intervene by safety and loss first**, then by leverage: the single point whose fix removes the most recurrence for the least new risk.
11. **Verify the remedy against the baseline**, with the same measurement discipline as the original diagnosis. A remedy verified by anecdote is a remedy not yet verified.
12. **Record the cause, the evidence and the retest condition.** If the error recurs, the record shows which assumption died, instead of restarting the investigation from memory.
