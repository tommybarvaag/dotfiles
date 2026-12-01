---
name: council
description: "Council: convene parallel multi-model delegates when the user asks for a council."
---

# Council

Before an audit, address outstanding PR comments, fix known issues, and run relevant checks. Give the council the updated implementation; do not defer known fixes until reviews return. If the user wants to discard the implementation and explore new ideas, skip fixes to code being replaced.

Done preparing when PR comments are answered and repo checks pass (or skipped for replacement/exploration).

Bring in four delegates to help with the user's request, usually for review or feedback. Use the models at high reasoning effort. If the user's instructions name council members, use those. Otherwise pick four seats across configured providers using their latest flagship models.

In T3 Code, use `orchestrator_capabilities` to resolve the models, then `delegate_task` to start one fresh delegate per model in parallel. Elsewhere, use the harness's subagent tools. Follow the harness's continuation instructions. If you cannot reach the providers, or a named member is unavailable, report it instead of substituting.

Give each delegate the request and relevant context. For review or feedback, keep their work read-only. For a code review, ask each delegate for a score out of 10. On round 2+, include previously rejected scope items as settled so delegates focus on new issues.

Done convening when every member is dispatched and tracked, or an unavailable member is reported.

Do not wait idle. When a result arrives, check its findings against the code at once and decide what to fix while the other delegates run. Keep files untouched until every blocking delegate finishes (cancel any still-running non-blocking delegate before editing a shared checkout). If the user's instructions mark a delegate as non-blocking, proceed without it; treat a late result as feedback and mark that round's cell `late` (preserving scores from earlier rounds).

Count each full pass as one round. A fresh review or synthesis pass after changes starts a new round.

Apply the recommendations you accept (running repo checks for code) and request a fresh round. Stop when a round produces no accepted changes, or after 3 rounds unless the user sets another cap (reporting any remaining accepted defects, failed checks, or disagreements).

Do not let repeated reviews result in scope creep. It is your job to fight to keep scope limited.

Done iterating when a full round returns zero accepted changes with checks green, or the round cap ends with all remaining issues recorded for the report.

Collect responses and summarize the useful findings, disagreements, rejected scope items, and recommended next steps.

If the work ends in a pull request, put the results in the PR description.
Add or update this section at the end of the description:

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| <Model A> | 7/10 | 9/10 |
| <Model B> | 8/10 | 10/10 |
| <Model C> | 7/10 | 9/10 |
| <Model D> | 7/10 | 9/10 |
```

If a delegate gives no score, write `no score`. Do not invent one.
If the PR is open, edit the description. Do not post a comment for this.
If there is no PR, put the same results in the final reply only.

Done reporting when the summary and (for code reviews) score table are in their target destination.
