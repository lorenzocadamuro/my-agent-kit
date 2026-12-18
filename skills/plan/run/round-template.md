# Round <N>: <one-line goal>

Plan: `.plans/plan.md` · Trigger: <plan part | comments file | review findings | user list>
Start: branch <name>, HEAD <sha> (= origin? yes/no), clean tree required.
Comments read until: <time of the newest PR comment read at the start of this round, or "none">
Triage check: <run | skipped (ready steps) | skipped (size S)>
Bar: see plan § Bar for done. Act only on items below; anything else is reported, not fixed.

## Rules for every item

The executor's rules hold (`${CLAUDE_PLUGIN_ROOT}/skills/plan/run/executor-agent.md` § How and § Stop and report). Guides to read before starting: <from project profile, for the touched areas>.

## Items

### <k>. <claim, one line>

- Verified at: `<file>:<line>` (<sha>) — <what the code shows>
- Callers covered (paths): <list>; for each field, state, key or rule added or changed: writers · readers (saved data too) · transitions · routes opened
- Owning code point: <file · function>
- Files: <in a plan with lanes only: every path the item changes>
- Lanes: <in a plan with lanes only: the lane of the step it implements or reworks, else a>
- Role: <the role of the step it implements or reworks, else left out>
- Change: <what to do, or `none, check only`>
- Test: <filled as the plan step's label (`skills/plan/scope/plan-template.md` § Parts); a changed existing test also names the input that still fails it>
- Environment: <filled as the plan step's label>
- Pins: <filled as the plan step's label>
- Stop if: <condition>

### <k>. <a ready step, its bullet line as the plan writes it>

- Ready from plan: yes (Searches rerun at HEAD: <counts>)
- <its six labels, and its `Lanes:`, `Depends on:`, `Role:` and `Change:` when it has them, copied from the plan as written>
- Stop if: <condition>

## Not this round

| Item | Reason | Ticket text |
| ---- | ------ | ----------- |

## End of round

Return the summary in the shape of `skills/plan/run/round-summary-template.md`, one row per item, including skipped ones.
