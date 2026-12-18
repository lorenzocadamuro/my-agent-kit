---
name: scope
description: "Build the plan for a code change with the user, before any code, in the change's own worktree."
argument-hint: "<ticket id | url | description> [--adopt <branch|PR>] [--dry-run]"
disable-model-invocation: true
when: "\"/my:scope\", a ticket or a change to plan before any code (\"let's plan this ticket\"), re-scoping a PR that got out of hand (--adopt), or a plan written with nothing created (--dry-run)"
reads: [rules/core.md, rules/plan-contract.md, rules/learning.md, rules/verifying.md, rules/worker.md, rules/repository.md, rules/kit-data.md, rules/asking.md, rules/reviewing.md, rules/models.md, rules/parallel.md, skills/plan/scope/plan-template.md]
---

# /my:scope — the plan is the contract

Read first: `${CLAUDE_PLUGIN_ROOT}/rules/core.md`, `${CLAUDE_PLUGIN_ROOT}/rules/plan-contract.md`, `${CLAUDE_PLUGIN_ROOT}/rules/learning.md`, `${CLAUDE_PLUGIN_ROOT}/rules/verifying.md`, `${CLAUDE_PLUGIN_ROOT}/rules/worker.md`, `${CLAUDE_PLUGIN_ROOT}/rules/repository.md`, `${CLAUDE_PLUGIN_ROOT}/rules/kit-data.md`, `${CLAUDE_PLUGIN_ROOT}/rules/asking.md`, `${CLAUDE_PLUGIN_ROOT}/rules/reviewing.md`, `${CLAUDE_PLUGIN_ROOT}/rules/models.md`, `${CLAUDE_PLUGIN_ROOT}/rules/parallel.md` and `${CLAUDE_PLUGIN_ROOT}/skills/plan/scope/plan-template.md`.

## Arguments

| Argument               | Meaning                                                                                                                                                                                  |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Ticket id or URL       | Read it through the tracker named in the project profile (Linear MCP: `get_issue` with `title`, `description`, `gitBranchName`, `status`, `team`, `project`, `relations`, `attachments`) |
| Free text              | The task description                                                                                                                                                                     |
| `--adopt <branch\|PR>` | Plan for existing work: read its diff and description, and do not create a new branch                                                                                                    |
| `--dry-run`            | Write the plan only: no worktree, no branch, no ticket change, no `plan-approved.md`. Without a repository, plan from the files at hand. Save the plan where the user says, or at `<data root>/plans/<slug>-<date>.md`. The planning state file is this session's. Step 7 shows the summary and asks as usual, and without the question tool goes on instead of stopping; then delete the planning state file and go to the closing step, since step 8 does not run |

**Status:** from step 1 to the approval, keep the planning state file current (which file, and how its `startedAt` is kept: `${CLAUDE_PLUGIN_ROOT}/rules/kit-data.md` § State file) with `state: "planning"`, `startedAt` set at step 1, the plan's title once known, and `step`: `research` (steps 1–3), `interview` (4), `write` (5), `review` (6), `approval` (7). Write it with `${CLAUDE_PLUGIN_ROOT}/scripts/state.sh <state file>` (`--set`, and `--started now`). The status line then shows the plan being made.

## Steps

### 1. Repository and project profile

- **Find the repository:** with a ticket, the one the ticket points to: the profile in `<data root>/projects/` whose `Tracker` line names the ticket's team, narrowed by the paths the ticket names. Without a ticket, or when it points to none, the current directory's git top level and remote slug. Say the choice in one line. Ask which one only when the team and the paths point to different repositories, or when none is found (not in `--dry-run`).
- **Load `<data root>/projects/<owner>-<repo>.md`.** If it is missing, build it following [`skills/plan/profile/SKILL.md`](../profile/SKILL.md), show a summary, and ask the user to confirm or correct it before going on. Then keep it current: `${CLAUDE_PLUGIN_ROOT}/rules/kit-data.md` § Project profile.

### 2. Understand and classify

Read the ticket, its links, and every ticket its relations and description name (its reason, parent, blocker, consumer), whatever their label or project, each with its state; and the closed and cancelled tickets of its label or project, each with why it closed. A reason or a consumer that is closed or canceled, and a request that bundles several deliverables (a foundation and the move of existing callers onto it), each raise a question that can stop or cut the work (`rules/asking.md` § When to ask): ask it now, before the worktree opens. Then classify:

- **Type:** bug fix, feature, refactor, tool or infra.
- **Size:**
  - **S:** one area, about 200 changed production lines or fewer (tests apart), no data or flag changes.
  - **L:** crosses services, adds flags, migrations or backfills, or is over about 1,500 production lines.
  - **M:** everything in between.

State the classification and its reason in one line; the user can override it in the first question batch.

**Understand first, when asked.** When the user asks to understand the problem before deciding to work on it, or the ticket asks for no code change at all (read data, decide, close), say so in one line, skip the worktree and the ticket below, do step 3's research read-only from where the session is (baseline only where it needs no worktree), explain what it found (first the mechanism the ticket tests, with one concrete case; then whether the work is worth doing, weighed against the outcomes of those related tickets; then the data), and stop: set the planning state file to `needs_you` with reason "Go ahead?". The worktree, the ticket move and the interview wait for the user's go; then continue at "Then open the worktree", keep the research, and run only its baseline in the worktree.

**Then open the worktree** (not in `--dry-run`), so the plan is made where it will run (`rules/repository.md` § Always in a worktree). Skip it when the profile says the user works without a worktree.

1. **Branch name:** the ticket's `gitBranchName`, or else the profile's naming rule.
2. **Worktree:** `git fetch origin main`, then `git worktree add <profile worktree root>/<branch> -b <branch> origin/main`. If `.plans/` is not ignored there (`git check-ignore -q .plans/`), add it to `.git/info/exclude`, never to a tracked `.gitignore`. Copy what `.worktreeinclude` lists (`rules/repository.md`: entering a worktree), then start the profile's setup command there, in the background, so the baseline runs on a ready worktree.
   - If the branch already exists locally or remotely, stop and offer `--adopt`; set the planning state file to `needs_you` with that reason (`state.sh`).
   - With `--adopt`, reuse the existing worktree, or add one for the existing branch.
3. **Move the session:** when the profile says the session follows the worktree, move this session into it as `rules/repository.md` § Always in a worktree says (entering a worktree). From then on keep the worktree branch's state file, carrying this session's `startedAt` into it as `rules/kit-data.md` § State file says, and delete this session's. Otherwise keep the session file, and plan from the worktree's files.

**Then the ticket,** when there is one, also without a worktree (not in `--dry-run`): the work has started, so move it to the profile's start status (Linear `save_issue` with `state`), unless it is already there or further on, and say so. Keep its previous status in the state file (`ticketFrom`). This is the only ticket change allowed without asking.

### 3. Research before asking

Research answers every item of [research-agents.md](research-agents.md) § What research collects. For S, do it yourself, and skip overlap and people and merge requirements. For M and L, research in two phases, with Explore agents on the model `${CLAUDE_PLUGIN_ROOT}/rules/models.md` gives each:

1. **Search:** one agent, with the prompt of [research-agents.md](research-agents.md) § Search prompt. Check its answer, and rerun it as `rules/models.md` § Fallback says.
2. **Analysis:** given the search's answers (not its opening words): how the things really work, the consequences, which rule decides each case, failure paths, and the baseline. One agent; two when the plan's code spans two areas that can be read apart (two services or packages), each on its own area.

Keep research notes in the scratchpad. They feed the plan and, for M and L, the independent review. Research is done when every item of § What research collects has `file:line` evidence, a command with its untruncated count, or `unknown: <what could not be read>`.

### 4. Interview

First settle the frame (`rules/asking.md` § When to ask, and § Shape for a new feature): a request to explore or prototype is answered in chat with the alternatives shown, a new feature's flow is played back in chat, and the interview waits for the user's reply. Then go through the topics the plan's sections hold for its size (`skills/plan/scope/plan-template.md`): goal, boundary and bar for done; for M and L, invariants, existing versus new behaviour, out of scope, intentional changes; for L, people, rollout, extra gates and stop conditions.

- **A topic is a question only at a real fork** (`rules/asking.md` § When to ask): the request, the code and the research leave two or more viable options. When research found risks behind a product choice, ask the design options that remove them before or beside it. Ask as `rules/asking.md` says, the recommended option prefilled from the research; a later part's choice becomes a gate or an open question of that part.
- **Every other topic is decided:** record it as `D<n>` with Chosen `from the request` or `decided from research`, and name it in the approval summary. Zero questions is a valid interview.
- **The method first:** read `<data root>/method.md`. Decide alone each question a handed-over kind covers (`rules/learning.md` § The method), and record it as `D<n>` with Chosen `decided alone (handed over: K<n>)`.
- Record each answer as a decision `D<n>` (`rules/asking.md` § After the answer).
- **When the question tool is unavailable** (a non-interactive run), take each interview question's recommended option, record it as an assumption `A<n>` in the Decisions table, with Chosen `assumed` (it counts for no kind; `rules/learning.md`: the method), and continue.

### 5. Write the plan

- Write it to `<worktree>/.plans/plan.md` (`--dry-run`: where § Arguments says), from `skills/plan/scope/plan-template.md`. If the profile names a plan style guide, follow its structure and keep the template's sections inside it.
- Drop the sections that do not apply to the size, all in one line and without their headings: `Dropped for size S: Invariants, Existing vs new behaviour, People, Rollout, Parts; research skipped: overlap, people and merge requirements.` Content they would have held goes in a section the size keeps (an S plan's steps go in Verification).
- For M and L, each step under Parts fills the template's six labels (`Files:`, `Searches:`, `Test:`, `Environment:`, `Pins:`, `Estimate:`) from the research, so a round can execute it as written, then `Lanes:`, `Depends on:` and `Role:` as `${CLAUDE_PLUGIN_ROOT}/rules/parallel.md` says (§ Parallel lanes and § Roles).
- An S plan fits on about one page.

### 6. Independent review

For S, start no agent: confirm that the goal, the boundary, the bar and the gates are present; the user's approval at step 7 is the plan's review. For M and L, start a fresh general-purpose agent (model: `rules/models.md`) with the prompt and the files of [plan-review-agent.md](plan-review-agent.md). Fix what it finds. A finding that needs the user becomes one more question.

### 7. Gate: plan approval

Show the plan's path and a summary of at most 14 lines: goal, boundary, bar, gates (the default ones, plus any extra), size, the parts by name, one line on the lanes and the steps' roles (or why the steps cannot split), one line on how far the plan moved from the ticket's own ask, both sizes in it ("the ticket asks a one-line timeout bump; the plan moves to chunked uploads, ~70 lines"), all decided topics together on one line (by their D numbers or short names), open questions, the follow-ups already consolidated, each named with where it went (folded in when the ticket names it and it is small and in the same code, merged into one ticket, or recorded on an existing one), and the actions the plan will need that require the user's yes (anything published; commits, pushes or moving the local stack when the profile gates them), each with what happens without it, so they are authorised with the plan or replaced. Ask: approve and run / approve without running / change something / cancel; the question says that approving starts the run, so the work goes on without a second command (in `--dry-run`, which never runs: approve / change something / cancel). Propose here each kind due for hand-over (`rules/learning.md`: the method). On approve, and on each later approval of a changed plan, copy `.plans/plan.md` to `.plans/plan-approved.md` (not in `--dry-run`), so a round can tell a step that changed since. On cancel, delete the planning state file, and offer to remove the worktree and its branch when they hold no commit (leaving it first with ExitWorktree if the session moved there), and to move the ticket back to `ticketFrom`. The approval is never assumed: without the question tool, stop here and set the planning state file to `needs_you` with reason "Plan approval" (not in `--dry-run`).

### 8. Finish the workspace

Not in `--dry-run`. The worktree exists since step 2; only this is left:

1. **Setup:** make sure the setup command started in step 2 finished, or run it now if step 2 did not start it.
2. **State:** write the worktree branch's state file, with `${CLAUDE_PLUGIN_ROOT}/scripts/state.sh`, with `state: "ready"`, its `repo`, `branch` and `worktree`, `startedAt` as planning wrote it (`rules/kit-data.md` § State file), the plan's title and path, and its parts, each with `short`, its title after "Part X:" in two or three words and at most 16 characters (so it shows under its part in the band), and `steps`, one `{ label, status }` per step, the label in two or three words (labels and `short` follow `kit-data.md` § State file: words that say what the work does, never a code name), passed as `--short <part>=<short>` and `--labels <part>=<label>,…` with `--plan <plan.md>`, so `state.sh` ends with `${CLAUDE_PLUGIN_ROOT}/scripts/state-steps.sh`, which derives every status from the plan's boxes; then delete this session's planning file if there is one. The bar then shows in any session working in the worktree.
3. **Report:**
   - the worktree path and branch, and, when this session did not move there, that the run starts in a new session opened in the worktree;
   - the plan path.
4. **Start the run,** unless the user approved without running: the plan runs only through `/my:run` (`rules/plan-contract.md` § The kit carries the plan it made). When this session works in the worktree, follow `${CLAUDE_PLUGIN_ROOT}/skills/plan/run/SKILL.md` now, in this session (`rules/core.md` § Starting another kit skill). Otherwise start a new session in the worktree with the app's session tool (`start_session`, its prompt `/my:run`), and say so in one line; without the tool, give the user `/my:run` to type in a session opened there. After an approval without running, the report names `/my:run` as the next step.

### 9. Closing step

Follow the closing step of `rules/learning.md`.

Reply: at the approval gate, the plan's path and its summary of at most 14 lines; after the approval, the worktree and branch and the plan path, then the run's own reply, or where the run started (or, approved without running, the next step, `/my:run`); after a `--dry-run`, the plan's path and its summary.
