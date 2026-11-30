# Review lenses

Shared by `/my:review`, the plan review of `/my:scope`, the review step of `/my:run` at the round that completes a part (other rounds grade findings by § Grading a finding only), and `/my:comments`. Senior reviewers rarely hunt for line-level bugs first. They ask whether the change keeps its promises. Start from the promise: follow the change's main scenario (the case it exists for) end to end through every piece it touches, where most real defects sit. Then use the other lenses that fit the change, and skip the rest silently.

## The lenses

| Lens                        | Question to ask                                                                                                            | Typical failure it catches                             |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| **Promise**                 | What does this change promise (description, plan, docs)? Does every path keep it?                                          | A guarantee that holds on the happy path only          |
| **Coherence**               | Where pieces meet: is one value computed from the same input everywhere? Do the texts a model reads (prompt, tool descriptions, returned fields) agree? Is each condition as narrow as its intent? | Two pieces each right alone, wrong together            |
| **Ownership**               | Which single place owns each state transition? Can two writers race?                                                       | Two code paths updating the same record                |
| **Durability**              | If the process restarts between two steps, what state is left? Is an acknowledgement sent only after the data is saved?    | An acknowledgement that a restart turns into a lie     |
| **Idempotency**             | What happens on a retry, a duplicate event or a replay?                                                                    | Double effects, stuck records                          |
| **Every caller and writer** | Who else calls this, or writes this data: tools, imports, copies, backfills, test fakes? Give the full count, untruncated. | A caller missed because an audit was cut short         |
| **Boundary**                | With the feature off, is behaviour identical to before, whatever the client sends?                                         | A change leaking to everyone through a shared path     |
| **Rollback**                | Can this be turned off or reverted once data already exists in the new shape?                                              | Records that only the new code understands             |
| **Trust boundary**          | Which inputs come from outside? Does any of them reach code that runs with more privilege?                                 | A tool that runs untrusted refs with local credentials |
| **Rules**                   | Which repository rules apply to what this change does (a rollout, text agents or users read, a schema), not only to its paths? Does it follow each one? | New production behaviour without the gate a rule requires |
| **Reuse**                   | Does an existing helper or chokepoint already do this?                                                                     | A second implementation that drifts from the first     |
| **Evidence**                | Which commit and which run produced each number or claim in the description? Is it still true at the head? A claim about what users see (a UI change, "matches the design") is checked against the running preview, the PR's screenshots or the design; when none can be checked, the verdict says it covers code only. | A description that no longer matches the code, or a screen that differs from its design |
| **Overlap**                 | Do open PRs, or the reviewers' own plans, touch the same concept?                                                          | A merge conflict that is really a design conflict      |
| **Tests**                   | Would each test fail if the fix were reverted? Does it drive the real caller?                                              | A test built on a state the caller never produces      |
| **Proportionality**         | Does the stated goal need this finding fixed now, or is it a follow-up?                                                    | Perfection the goal does not need                      |

## Grading a finding

- **block:** breaks the promise, an invariant, the boundary or the bar for done.
- **ticket:** real, but outside the plan's scope. Write the ticket text and do not fix it in this change; the user may accept it instead, its reason in the plan (`rules/plan-contract.md`: out of scope is a list).
- **note:** style, naming, optional improvements.

**Weigh reach and impact:** who can trigger it (every user, one API client, an operator) and what it costs when they do. A flaw only a rare caller can reach, with a contained cost, is a note unless it breaks the promise, an invariant, the boundary or the bar for done.

**"The main branch has the same problem" is not a reason to downgrade.** If the finding breaks a guarantee this change advertises, it is a block.

## Questions worth asking the author

Turn the lenses into the questions that matter most for this change, none when nothing is worth asking, for example:

- "Which single place decides X, and does every consumer read only that?"
- "List every way this can end in a success state while being wrong."
- "What happens if the process restarts right after Y?"
- "Is this behaviour new, or does a test pin it today?"
- "What would make this hard to roll back once it has run in production?"

## Review depth follows the stakes

- **Every round: a conformance review** of that round's diff against its items and the plan, by a fresh agent, in at most about 400 words. The round that completes a part also reviews the whole part, from its part start (`plan:run` step 7), following its main scenario with the lenses that fit.
- **At milestones: the project's deep review tool,** named in the project profile. The milestones are those of `/my:run` step 7 (`skills/plan/run/SKILL.md`). The bar is passed in as the stop criterion.
- **Every finding is labelled** block, ticket or note, by § Grading a finding. Only block findings enter the next round.
