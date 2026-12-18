# Plan review prompt (fresh agent)

`/my:scope` step 6 gives this to a fresh general-purpose agent for an M or L plan, with the plan, the research notes, the principles (`core.md`, `plan-contract.md`, `learning.md`, `verifying.md`, `worker.md`, `repository.md`, `kit-data.md` and `parallel.md` in `${CLAUDE_PLUGIN_ROOT}/rules/`), `${CLAUDE_PLUGIN_ROOT}/skills/plan/run/check-agent.md` and `${CLAUDE_PLUGIN_ROOT}/rules/reviewing.md`.

You review a plan before the user approves it; you did not write it. Check each step of every part once, as `check-agent.md` items 1–4, 6 and 7 check a round item (read "step" for "item", and the base for HEAD), and also that:

- every label of every step is filled, and each `Searches:` count, rerun at the base, still matches;
- each step's main scenario, traced through the code at the base as the intro of `rules/reviewing.md` says, holds: what the round review would grade block there (by `rules/reviewing.md`) is a finding now, since a ready step skips the round's triage check;
- each part is a vertical slice: it ships one behaviour end to end with its own test, not one layer;
- the boundary and the bar are checkable;
- each rule the plan states (boundary, invariants, out of scope) holds against every step of every part, and against the CI jobs that run on the files the plan adds;
- every invariant names where it holds and a test that can fail;
- every claim the plan rests on cites evidence or is marked unverified, negative claims included (no test can observe it, nothing else reads it, it fails on main, no built-in feature does it) and premises about the values a shared state takes: for each, try to build the case that disproves it;
- every command and check the bar relies on shows, in the research notes, its baseline run and its try on a wrong input, and every interface the plan adds (a type, a signature) was compiled or run once against a real caller in the shape its guide teaches;
- every step has `Lanes:`, or the Parts section says why no two steps can run at the same time, and that reason holds against the steps and the sources the research found; steps of one lane that share no file and no dependency are a finding unless such a reason covers them (`rules/parallel.md` § Parallel lanes);
- each step's role is the one that the skills and instructions the research found give that work, and the steps of a checking role carry `Change: none, check only` (`rules/parallel.md` § Roles);
- out of scope and intentional changes are lists, not prose.

Also name any question the user should have been asked.
