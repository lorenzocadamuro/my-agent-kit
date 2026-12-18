# my-agent-kit

A personal suite of skills for working on code with agents. It turns a task into a scoped plan, runs the work in autonomous rounds that stop only at agreed gates, reviews changes the way a senior colleague would, and gets better every time something goes wrong.

It ships as a Claude Code plugin named **`my`**, so every skill is one keystroke away: type `/my` and the menu lists them all.

## Why it exists

Long pull requests fail in predictable ways:

- the bar for "done" is set late, so reviews never converge;
- the boundary of the change is discovered halfway through;
- scope grows without a limit;
- claims go unverified;
- the developer ends up as a courier, carrying messages between agent sessions.

This kit encodes the fixes as reusable skills. It also keeps a log, so each new failure mode becomes a new fix.

## The workflow

Each command is one skill, kept in an area folder: `plan/` for a change and its plan, `pr/` for a pull request and its review, `improve/` for the kit itself, `writing/` for tools on text. `/my:go` is the one door: ask in your own words and it opens the skill that fits.

```mermaid
flowchart LR
    A["/my:scope<br/>plan with boundary,<br/>invariants, bar"] --> R["/my:run<br/>rounds until a gate"]
    R --> R
    Y["/my:sync<br/>catch up with main"] --> R
    R --> V["/my:review<br/>senior-style review"]
    N["/my:learn<br/>understand a PR first"] --> V
    V --> H(("human<br/>review"))
    H --> C["/my:comments<br/>what each comment means"]
    C --> R
    H --> S["/my:learn 456 comments<br/>learn how reviewers think"]
    I["/my:improve<br/>signals, notes, fixes"] -.-> A & R & V & C & S
```

You step in only at **gates**, which the plan agrees in advance:

1. approving the plan, which also starts the run unless you approve it without running;
2. a decision outside the agreed bar or boundary;
3. marking the change ready for human review;
4. anything that gets published (PR text, review comments, replies, messages); the first draft PR of a run is your standing yes.

Between gates, agents work in the background: `/my:run` starts the next round on its own as long as each one succeeds, a verified round pushes to the draft branch (the first one also opens the draft PR on its own, its title and text pasted in chat), and one desktop notification tells you when you are needed. Each agent runs on the model `rules/models.md` names for its role: agents that only search run on Sonnet (unless the session runs on a cheaper model), every other agent on the session's model, so the model you choose for the session sets the cost. Small work takes a light lane: for a plan with `Size: S`, `/my:scope` starts no agent, and each round skips the triage check, even for items the plan did not specify, and is carried out by the session itself; a fresh agent still reviews every round, even a fix of a few lines the session writes itself or that you ask for directly, before it is pushed.

**Decisions you hand over.** Each decision you take at a gate of `plan:*` or `pr:sync` belongs to a kind: a generic judgement ("for X, choose Y") kept in `method.md` in the data root, with no repository, project, code or person names. The plan's Decisions table records the option the kit recommended and the one you chose; an assumption the kit makes without you counts for nothing. After 5 matches in a row, the next gate proposes handing that kind over, and only your yes does it. A decision close to a kind counts as a match for it when you choose what the kit recommended, and widens its wording; a decision that joins only loosely is marked as a weak fit. From then on the kit decides that kind alone, by its judgement, when a decision clearly fits it and research does not point elsewhere, and lists each one as "decided alone (handed over: K<n>)". A mismatch resets the count and takes the hand-over back; so does telling the kit in chat. Architecture, design, speaking for you, plan approval, crossing the boundary or a repository rule, anything published, ready for review, a release, someone else's code and moving the local stack are never handed over. `/my:method` lists the kinds.

## A change, end to end

```text
/my:scope ABC-123     worktree + branch from origin/main, ticket In Progress → questions only at real forks → plan in its .plans/
/my:run               rounds one after another: triage (checked only off-plan) → execute → verify → review → push,
                      until a gate, new PR comments, conflicts with main, the bar, or 5 rounds
/my:sync              when a round reports that main moved with conflicts
/my:comments          bots and reviewers answered → fixes feed the next /my:run
/my:learn 456 comments  ten minutes on how the reviewer thinks (only new comments)
/my:learn 456         understand a colleague's PR first…
/my:review 456        …then review it (reuses the reading)
/my:improve           whenever you want to see what the kit has learned, or fix it
```

## Skills

One line per skill, generated from each skill's frontmatter by `scripts/index.sh`:

<!-- skills:start: generated by scripts/index.sh from each skill's frontmatter -->
- `/my:go`: Route a request to the kit skill that fits it, and open that skill: planning or running a code change ("plan ENG-123", "run the plan"), building a repository's project profile, understanding, reviewing or answering a pull request ("review this PR", "explain these comments"), merging main into a branch, what a change could break, cutting the AI tells from a text, re-pitching a message that did not land ("wait, what?"), or noting and improving the kit itself.

**plan**

- `/my:profile`: Build the project profile of a repository, from its agent instructions, guides, CI workflows and skills, and ask the user to confirm it.
- `/my:scope`: Build the plan for a code change with the user, before any code, in the change's own worktree.
- `/my:run`: Run the plan round after round, on its own, until something needs the user. One notification and one summary at the end.

**pr**

- `/my:learn`: Understand a PR before reviewing it, or study the review comments it received: private pages anchored to the code, a glossary and reviewer profiles; a re-run covers only what is new.
- `/my:review`: Review a PR as a senior colleague would, a colleague's or yours before human review: the code review, a feature test when the PR needs one, the analysis and the drafts on their own, then one question: which outcome to post. Nothing reaches GitHub before your yes.
- `/my:comments`: Triage PR comments from bots or colleagues against the code: for each, a class, a weight, a proportional action and a reply draft (short for a bot, one explaining reply for a colleague's review); posts only after your yes.
- `/my:sync`: Bring the branch up to date with main by a merge: conflicts resolved by class, design conflicts left to your decision, post-merge checks run, then a push.
- `/my:blast-radius`: Find what a change could break somewhere else before it ships, beyond the diff, and prove the one fact it's safe because of by running real code instead of writing it up. Use for 'blast radius of X', 'what could this break', or reviewing a small diff you don't trust.

**improve**

- `/my:note`: Log a problem with the my kit, without changing anything; with `signals`, propose notes from the signals the work collected and save each on your yes
- `/my:improve`: Grow the `my` kit from real use: no argument lists open notes; `run [skill|ids]` turns the upstream lesson behind open notes into approved changes and ships them after your yes; `audit [folder]` checks each skill's text against the rule on writing for agents and proposes notes.
- `/my:add-skill`: Add a skill to the kit from a pasted text or a link: look for an existing skill with the same job and for conflicts with the constitution, then adapt it to the kit's template with its source and its smoke case, if any, and ship it after your yes.
- `/my:log`: Show the history of kit notes and the versions that fixed them
- `/my:method`: Show the decision kinds the kit has learned, and which ones are handed over

**writing**

- `/my:unslop`: Cut AI tells from any writing.
- `/my:wait-what`: Stop. That last message did not land: re-pitch it.
<!-- skills:end -->

## Commands

| Command            | Stage       | What it does |
| ------------------ | ----------- | ------------ |
| `/my:go`      | Always      | The router: it reads the skill index (`skills/go/index.md`, built by `scripts/index.sh`) and opens the skill that fits your request. A request about the running plan's own work goes to the plan as a round; two independent requests that each work in their own worktree start in parallel, as separate sessions; when two skills fit and lead to different work, it asks which. |
| `/my:profile` | Before code | Builds the repository's project profile from its agent instructions, guides, CI workflows and skills, and asks you to confirm it. `/my:scope` runs it when a repository has no profile. The profile records each file it was built from with its git hash; at the start of `/my:scope`, `/my:run`, `/my:review` and `/my:sync`, `scripts/profile-fresh.sh` compares them with the default branch, and a fact a changed file states is refreshed with a one-line report. A fact you answered yourself, and every fact of a profile written before 8.2.0, changes only after your yes. |
| `/my:scope`   | Before code | When you ask to understand a problem first, or the ticket asks for no code, it researches and explains, and opens nothing until you say to go on: first the mechanism the ticket tests, with one concrete case, then whether the work is worth doing against the outcomes of related tickets (closed and cancelled ones of the same label or project included), then the data. When the ticket bundles several deliverables, it first asks, alone, which go in this change; when you ask to explore or prototype, it shows the alternatives in chat and waits for your reply before any question. Otherwise it opens the change's worktree from `origin/main` as soon as the ticket is read, with the files the repository's `.worktreeinclude` lists, and, when the profile says the session follows the worktree, moves it there so the app's Changes and Terminal show it; the plan is made where it will run. Asks multiple-choice questions only at real forks (architecture, design, product behaviour, your priorities, anything published), and only what the plan and its first part need; zero questions is a valid interview, and every other topic is decided from the request or the research and recorded. It writes the plan: goal, boundary, invariants with tests, bar for done, reviewers, gates, and, for M and L, steps ready to execute, each with its files, searches, test, environment, pins and estimate, its lane (or one line saying why no two steps can run at the same time) and, when a skill or instruction the work falls under defines roles, its role. Its research follows what the plan adds, changes or hooks into: both directions of the code it relies on or renames (its callers, and what it imports or calls, each with its other users), every writer across the code base and every reader of each field, state, key or rule, saved data included, the values each shared state really takes and who writes each, the settings that code turns off on purpose (each one the plan changes becomes a question), what the unchanged path shares with the changed code, the rule each caller of shared code applies, what any code the plan runs writes or needs outside (tried once read-only), the CI jobs of the files the plan adds, and a count on main that each scenario the bar measures holds what the change touches; its review checks each step once, as a round's triage check would, traces each step's main scenario with the review lenses, checks that each part is a vertical slice and each rule of the plan against every step, and that every bar command ran on main and was tried on a wrong input, and every new interface compiled once against a real caller; a production volume or frequency a recommendation depends on is measured first, or the recommendation says it is unverified. When the change adds work to a hot path (per operation, per item, per frame, per request), it times that path on a large case and proposes a cost check for the bar. An item left out of scope gets a ticket, or, when you accept it as it is, its reason in the plan and no ticket. Adapts its depth to the kind and size of the task. The approval summary names the goal, the boundary, the bar, the gates, the parts with their lanes and roles, and the decided topics; approving starts `/my:run` at once, in this session or in a new one opened in the worktree, unless you approve without running. Never assumes your approval: without the question tool it stops at "Plan approval". |
| `/my:run`     | During      | Runs the plan round after round while each succeeds. The triage check, for the items the plan did not specify (a ready step unchanged since approval goes in as written, with its searches rerun), also applies the review lenses to each planned change, so what the round review would block is fixed before the code; it executes the work in the background (on the S path, the session itself; with parallel lanes when the plan's steps name them and touch disjoint files, as many at once as half the computer's cores, each lane with its own executor and worktree, and each executor following its steps' role when they have one, merged by `scripts/lane-merge.sh`, which stops at the first conflict or failed merge), checks the result against git, and has a fresh agent review it for conformance with its items and the plan, in about 400 words (the round that completes a part also gets the whole part reviewed with the lenses that fit). A request or a finding during a plan becomes an item of the open round (step 4) or of the next one, and block findings carry to the next round; plan parts are ticked as they finish. It stops at a gate unless its kind is handed over and clearly fits, failed verification, conflicts with main or between lanes, new PR comments, red CI, anything to publish, the bar, or 5 rounds; one line per round, with the production lines changed, and one summary at the end, with the decisions it took alone and the notes you approved. When your answer at a gate changes a rule the plan states in several places (boundary, invariants, tables), every place is updated together. |
| `/my:sync`      | During      | Brings the branch up to date with main, in the branch's own clean worktree or, when none has it clean, in a new prepared one: previews conflicts, leaves every design conflict to you (other PRs' text only builds the options), regenerates generated files, re-checks migrations and the dev database. Context you type yourself that says how to resolve, general or per file ("keep their approach, adapt ours"), is your decision for every design conflict it clearly covers, and it says in one line per file how it applies it; any other design conflict stays a question. Each option follows the kit's question format. When you ask for Auto-fix on a PR this session did not open, it says at the start that you turn it on. |
| `/my:review`    | Review      | Reviews a pull request, yours or a colleague's, through the lenses senior reviewers use, starting from the promise: its main scenario followed end to end through every piece, then coherence between pieces, state ownership, durability, every caller, rollback, the roadmap of others. First a private analysis in chat: a few lines on what the PR does and why when no `/my:learn` reading exists, then ready to merge or not and why, findings weighed by who can trigger them and what they cost, and "nothing worth adding" when that is the answer. On a PR already reviewed, right after the verdict it says what the head fixed since the last review, and points to threads others already opened instead of repeating them; each thread's resolved state comes from a GitHub GraphQL query tried on a real PR. When others already reviewed the PR, the verdict names the findings no one raised first. Rules are loaded by what the change does (a rollout, text agents read), not only by its paths. Before the analysis it asks whether the PR needs a functional test (strongly recommended, since most do) and runs the skills the session lists that sign in, create a preview and test in a browser, when their descriptions fit the repository; it says why when it does not test. The questions to ask and the comment drafts follow at once, leaving the decisions to the author, and the only question is the publishing gate: the four outcomes (Approve, Approve with a NIT comment, Comment, Request changes) with the recommended one first, or pending if you prefer. The PR head is read again before the drafts and right before posting. On a colleague's PR, a submitted comment or request for changes starts the watch by itself: on a reply, a new commit or a new comment it runs a follow-up review from the saved analysis, resolves the threads the head fixes, and submits Approve on its own once every block is fixed. New findings come back to you, and replies in threads stay yours to post. Your own PR is reviewed by fresh agents that did not write it. |
| `/my:comments`  | Review      | For each bot or colleague comment: two lines of explanation, whether it is real (a claimed bug only once reproduced through the code that calls it in production, otherwise "not verified" with the command that would decide it), its weight, a proportional action and a reply draft: short for a bot; for a colleague's review, one reply for the whole review, fixed points included, that explains where the behaviour comes from and what the alternative would cost, without taking a stance. |
| `/my:blast-radius` | Review   | Finds what a change could break outside its diff, and proves the one fact it is safe because of by running real code; it hands back what the change does, that fact (proven or marked unproven), the risks, what it cleared, and the cheapest check before you merge. From pstack (MIT). |
| `/my:learn`     | Learning    | Understand a PR before reviewing it: what and why, before → after, reading order, its promise, questions to keep in mind, and last a few lines on the review comments it has (who said what, what is still open). With a focus on review comments (a comment id or URL, a reviewer, or `comments`), it studies the comments you received instead: a three-layer study page, only comments not studied yet, with a glossary and reviewer profiles. Private. |
| `/my:improve`, `/my:note`, `/my:log`, `/my:method` | Always      | `/my:note` logs a problem with the kit from any session, through a script that numbers it under a lock, so two sessions writing at the same moment never share an id; `/my:note signals` turns the signals every skill collects while you work into a few proposed notes and saves each only on your yes; `/my:improve run` explains each group of open notes in chat by a concrete case of what went wrong and what will change for you, finds the upstream lesson behind them and turns it into approved changes, a version bump and an updated README, in its own worktree. A change gets a smoke case only when a small fixture reaches the problem and the case fails on the kit without the change (its mutant); the case's graders must fail the note's own wrong answer and pass kept correct runs, and are tried again by the fresh review on samples of its own; without a case, the fresh review checks the wording. It runs the smoke set once before it ships (after merging `main` when it moved during the run), and ships only after showing you the smoke line and the diff and getting your yes, then updates the plugins you installed; `/my:improve audit [folder]` starts one read-only agent per skill of the kit (the plugin's own, or the one in the folder you give), each applying `rules/writing-for-agents.md` to that skill's text, and proposes the findings as notes, saved only on your yes; `/my:log` shows the history, each note with its state and its problem in one line (an open note from an older kit version marked `from <version>`), closed ones after the open ones; `/my:method` lists the decision kinds and which ones are handed over. A note's target is a skill and mode (a template's problem goes to the skill that owns it), or `rules`, `scripts`, `mod` or `profile:<repo>`; a reply that only broke your output style is not logged, since the kit sets no reply form beyond the `unslop` rules. |
| `/my:add-skill` | Always | Brings a skill into the kit from a text you paste or a link. It first checks it against the constitution and stops, naming the clause, when the skill would break one; then `scripts/skill-overlap.sh` ranks the kit's skills by shared trigger words, and when one already does the same job it asks whether to integrate, improve or add. Otherwise it writes a smoke case first, kept only when a small fixture reaches its main promise and the case fails on the kit without the skill, then adapts the skill to the kit's template, with its source and adaptations recorded in `THIRD_PARTY_NOTICES.md`; it makes `scripts/check.sh` pass, and ships it as `/my:improve run` does: in its own worktree, after the smoke set runs and you see the diff and say yes. |
| `/my:unslop`, `/my:wait-what` | Always | `/my:unslop` cuts AI tells from a text you give it; the kit also applies its rules to its own replies and to text for other people, on top of your output style, and your style wins where they disagree. `/my:wait-what` explains the last message again, with a little context and the terms of your `/my:learn` glossary. From pstack and mattpocock/skills (MIT). |

Each command is its own skill, in an area folder: `plan/` (profile, scope, run), `pr/` (learn, review, comments, sync, blast-radius), `improve/` (note, improve, add-skill, log, method) and `writing/` (unslop, wait-what); only `/my:go` is one Claude can start by itself. You rarely need the names: ask in plain words ("explain PR 456", "run the plan") and `/my:go` opens the skill from its index. Notes, signals and activity files keep naming a skill by area and mode (`plan:scope`, `pr:review`), as before.

## The status line (optional)

`my-status` is a mod that shows, in a band above the prompt and in the status line, where the work stands, from the first step of `/my:scope` to the end of a run. On the desktop app the band is drawn as pictures, in their own colours for the system's light or dark scheme; on the terminal it says the same in characters. The kit works the same without it.

**What the band shows:**

- **The header:** the state (Planning, Ready, Running, Needs you, Stopped, Done); a second line with where the work is (Running: the part, the step under way and "step k of n"; Needs you and Stopped: the reason, two or three words, and the step; Ready: "Plan approved" or "Round N done", and the next step; Done: "Bar met · all steps verified"; Planning: its step, among Research, Interview, Write, Review and Approval); and up to three figures with their captions: the share of the plan's steps done (`82%`, "9 of 11 steps"), the time left (an estimate from the finished rounds, "estimating…" until one has finished, "on hold" when stopped) and the time since the work started ("total time" once done). Planning shows the elapsed time alone; the percentage needs steps, and the time left needs parts.
- **The parts:** one capsule per part, one segment per step, filled as steps are done; the step under way and a failed step stand out, and in Ready the next step is outlined. Under them a label row: each part's letter and short title, or the letter alone when the title does not fit. The chevron beside the capsules opens the steps under each part, every step with its label, done parts included, and closes them; the label row stays as it is.
- **The actions,** in the bottom-right corner, Open plan last, in the corner itself: Ready and Stopped offer Run plan, which fills the prompt with its command, and you press Enter. Needs you says "Answer in the chat below ↓", or, once the question has scrolled out of view, offers Show question, which scrolls the chat back to the newest assistant message. For a plan, Open plan shows it in a pane: outside Planning always, in Planning once the plan file exists.
- **Signals:** new PR comments by other people and conflicts with main are never a state of their own: they show in the action row, beside the state's actions, as "Review comments (n)", and as "Conflicts with main" with "Merge main".
- **Background agents** of the session, below the plan, only while there is kit work (a plan's state file, or a `pr:*` or `improve run` activity): up to four rows (the task as its spawner described it, in whole words up to 60 characters, the model and its effort, the tool in use, the time), then "+ n more"; one waiting reads "Waiting for your answer" in Needs you, and a finished one leaves after 10 seconds. Their head folds and opens them.
- **The pulse:** in Running, and only then, the state mark, the step under way and the running agents pulse; under reduced motion they stay still.
- **An activity:** `pr:*` modes and `improve run` show only the header, Running or Needs you with their mode and the time since the mod first saw them, then their background agents; no parts and no actions.

On the desktop, text is fitted to its room by whole words and whole pieces: the second line drops whole pieces when it meets the figures, a short title shows whole or not at all, step labels wrap (in the rows view their chips flow onto new lines), an agent's task shows the words that fit, and its running tool shows whole, then without the argument's folders, then its name alone. An agent's task is first limited to its whole words within 60 characters (a first word longer than 60, to its first 60), and a running tool's argument to its first 60 characters, on the terminal too; a single word wider than its room is drawn whole past it. When the band is taller than the room the app gives it, the agents fold to their head (unless you opened them), then, with the steps open, each part not started (every step still to do) shows as one "n to do" chip, a part half done keeping its steps; past that the app scrolls the band. On the terminal, the agents fold when the rows run out; the second line, the label row, the step rows and the agent rows (before their time) are cut at their end when too long for the width, and the other rows are not cut: the header needs up to about 80 columns with three figures, and a part's capsule a cell per step in its column, so on a narrower terminal they do not fit.

The band's own text never names the work, the plan's title or the PR: only states and modes, part letters and short titles, step labels, reasons, figures and actions. Two places show other text as it is written: an agent's task, as its spawner described it, and the Open plan pane, titled with the plan's title. The status line reads `my: <state>[ · extras] · <n> kit notes`, the extras being Planning's step, Running's percentage and time left, an activity's mode, then, beside a plan's state, new comments and conflicts (`my: Ready · 3 comments · 2 kit notes`). `/my-status` refreshes the band and opens the plan; `/my-status measure` reports the desktop calibration (px per row and per column) and what the band last measured.

**What it reads.** The state file `/my:scope` and `/my:run` write: `/my:scope` records when the work started and each part's short title (two or three words, at most 16 characters, so it fits under its part) and steps, two or three words each; `/my:run` records each round's start and end; and every write goes through `scripts/state.sh`, which derives each step's status from the plan's boxes and the open round with `scripts/state-steps.sh`, never by hand (done, running, to do, or failed when verification blames its item). A state file written by kit 5.6.0, without steps or short titles, still draws: numbered segments, labelled from the steps it lists as left, the short title from the heading after "Part X:", and the time left "estimating…". The mod also reads the progress sidecar, only for its `updatedAt`, which keeps a running file fresh (its item counts are no longer shown); in a round with parallel lanes, the open round's lane sidecars, which show "lanes <done>/<total> done" after the step label while it runs (the first piece to drop when the band is narrow) and keep it fresh too; the activity sidecar of `pr:*` modes and `improve run`; whether the plan file exists, and its text for the pane; the open kit notes; the session's agents; and `git` and `gh`. It never changes your files. A chat shows only its own planning and activity, even when several chats work in the same folder (without a session id, the folder's file); planning inside the change's worktree is the worktree's file, shown to every chat there. A planning, running or activity state untouched for 6 hours is ignored; one without an `updatedAt` never is. New comments count only other people's, and a failed network call shows nothing rather than zero.

## Principles

[CONSTITUTION.md](CONSTITUTION.md) comes first: what the kit is for, and what it must not become. It changes only by hand or at your explicit request, and it wins over every other rule. `/my:improve run` checks each proposal against it, refuses what it forbids, and for the cause behind such a note proposes only what it allows. When you want an amendment, the kit asks it as its own question, with today's text and the new text.

All skills share one set of rules, kept in the files of [rules/](rules/), which serve the constitution:

- proportional rather than strict;
- the plan as contract;
- humans decide at gates;
- questions are asked only at real forks, and come after an introduction in chat (the situation, what the kit prescribes, what the choice changes) that first shows anything they name you have not seen, and stay short; before a batch is sent, it is read as you will read it, from the chat alone: each question answerable in under a minute without opening a file, decisions with the same recommendation joined into one question, and a long exact text pasted once; what you already said about a choice is one of its options, and an option that takes away a control you have today says so in its Cons; a change to the constitution is always its own question; every option carries its own labelled Pros and Cons, and a question in your answer gets an answer before any new question;
- decisions are learned as kinds, and a kind is decided alone only after you hand it over;
- verify before deciding, including the agent's own claims, your own proposals and the premise of each recommendation (a recommendation never rests on an invented number, nor only on keeping today's behaviour or a guarantee of the kit), each claim names the run that showed it, a proposed fix says whether it ran against its area's tests,, and check what you say you see against the session record instead of contradicting you from memory; the writer is never the reviewer; a check or a stop condition is never relaxed without your yes;
- what the kit relies on, or hands you, runs once for real first, and checks enter the bar only after their baseline is measured and they were seen failing on the change's likeliest wrong inputs, alone and together; a condition that happens only after the merge becomes a separate verification ticket;
- repository rules are loaded explicitly, by the files a change touches and by what it does;
- a text addressed to a colleague states the problem, its evidence and the options, and leaves the decision to them;
- work happens in a worktree, unless the project profile says how you work there instead; the session enters it with EnterWorktree and the app's change-directory tool, never a `cd`, and counts as moved only when the app says so; from there, data-root files are written with the Write tool or one plain command, never a compound shell command;
- a fresh session is named after the work, not the command;
- a file you must read opens in the app's pane, and a text you must approve is pasted in chat; nothing published cites your study pages, reviewer profiles or other personal material;
- in the kit's own repository, work branches may be pushed, but `main` and tags move only at the release gate, after the full diff and your yes;
- the kit sets no language for what it writes for you, and no form beyond the `unslop` rules, which it applies to its replies and to text for other people on top of your output style (your style wins where they disagree): your output style and your own instructions do the rest; an agent's report reaches you summarised, never forwarded as it is, and repository vocabulary is never translated;
- the kit learns while it is used: every skill collects signals and lists them in its end report, and a note is saved only on your yes;
- an approved plan runs only through `/my:run`, so the status line is always true; leaving the kit is your call.

## Install

**On the development machine**, link the repository into the personal skills folder. From the next session, Claude Code loads it automatically, straight from disk, as `my@skills-dir`:

```bash
ln -s "<path to your clone>" ~/.claude/skills/my
```

**On any other machine**, install it from the private GitHub repository. This uses your existing `gh` or git credentials:

```bash
claude plugin marketplace add lorenzocadamuro/my-agent-kit
claude plugin install my@my-agent-kit
```

The repository is private, so nobody else can install it.

**The status line mod** is installed on its own, from your clone used as a local marketplace. The marketplace also lists `my`: do not install that one where `~/.claude/skills/my` already loads the kit, or it loads twice.

```bash
claude plugin marketplace add "<path to your clone>"
claude plugin install my-status@my-agent-kit
```

The installed copies are kept by version, so a change to `mods/my-status` reaches it only with a version bump: once that version is in your clone, run `claude plugin marketplace update my-agent-kit`, then `claude plugin update my-status@my-agent-kit`, then restart.

## Improving the kit

The kit grows with use, but it never changes itself without approval: kit changes come only through an approved plan, `/my:improve run` or `/my:add-skill`, which ships the same way.

1. **Signals.** While you work, every skill records signals without interrupting you: a free "Other" answer, a dismissed question, a reversed decision, a reviewer comment the plan should have caught, rework. At the end, the report lists them; no note is saved without your yes. When you question or correct the kit in the conversation, it proposes a note there and saves it in the suite log (`suite-log.md` in the data root) only if you agree; when you answer one of its questions with "I don't understand", it first explains and asks nothing; once you say it is clear, it asks its question again and, in the same batch, a second question that proposes the note. `/my:note signals` groups the listed signals into a few proposed notes (repeats merge, withdrawn ones drop, and a cause already open gains an evidence line instead of a new note) and saves each on your yes. You can also add a note by hand with `/my:note <what happened>`: the text is your yes. Each note, signal and evidence line records the kit version the session was following, since a chat keeps the version it started with while the kit moves on.
2. **Run.** Whenever you like, from any session, `/my:improve run` looks for the upstream lesson behind the open notes (the question that should have been asked, and the existing rule that should have covered it) and proposes refining that rule rather than adding a patch. A note from an older version is first checked against what changed since: if a later release already fixed it, or rewrote that part, the run proposes closing it instead of a change. It edits nothing, the project profile included, before you approve a proposal; its preflight only fetches `origin/main`, so the live kit does not move before your yes; then it works in its own worktree, never in the main checkout.
3. **Prove.** When a small fixture can reach the problem, the fix gets a smoke case first, and keeps it only if the case fails on the kit without the fix (its mutant). Otherwise a script test covers it, or the fresh review checks the wording. Before each release, the smoke set passes: the cases listed in [evals/README.md](evals/README.md), each proven to fail without its rule.
4. **Record and ship.** Every run updates this README, `CHANGELOG.md` and the version in `.claude-plugin/plugin.json`, commits in its worktree, and has a fresh agent review the diff. Then it shows you the full diff; only on your yes does it fast-forward `main`, tag and push. Every plugin of the repository whose files changed gets its own version bump, and after the push it updates the installed copies (`claude plugin marketplace update`, then `claude plugin update`), checks they hold the new code, and tells you to restart.

Changes take effect from the next session.

### Versioning

The kit follows [semantic versioning](https://semver.org):

- **patch** for wording and fixes;
- **minor** for a new skill or new behaviour;
- **major** when a command or its arguments change incompatibly, or when behaviour you rely on changes incompatibly.

## Repository layout

```
.claude-plugin/
  plugin.json        plugin manifest (name "my", version, the "skills" array of skill folders)
  marketplace.json   lets the private repo act as its own marketplace
skills/go/           the router (/my:go) and its index.md, generated by scripts/index.sh
skills/<area>/<skill>/  one skill per folder (/my:<skill>): a SKILL.md with its frontmatter
                     (name, description, disable-model-invocation, when, reads), and the
                     templates and agent briefs that skill owns
evals/<skill>/<case>/  the smoke set's cases, listed in evals/README.md and run at each release
mods/my-status/      the optional status line mod (hooks module, its state contract, tests)
CONSTITUTION.md      what the kit is for; wins over every other rule; changed only by the user
rules/               the shared rules (core, plan-contract, learning, verifying, worker, repository),
                     asking (when and how to ask), reviewing (review lenses and depth), models (which
                     model each agent runs on), kit-data (the data root, its layout, where files go),
                     parallel (parallel lanes, roles and parallel requests) and writing-for-agents; each skill
                     reads only the rules it uses
scripts/check.sh     validation, privacy check and the layout checks, run by the pre-commit hook
scripts/check.test.sh  tests the privacy check and each layout check on a broken fixture
scripts/index.sh     builds skills/go/index.md and the README skill list from each skill's frontmatter
scripts/index.test.sh  tests the index and the README list
scripts/verify-round.sh  checks a round summary against git
scripts/verify-round.test.sh  tests it on a temp repository, a round of two merged lanes included
scripts/lanes.py     splits a round's items into parallel lanes; refuses shared files and dependencies on unfinished steps of other lanes
scripts/lane-merge.sh  merges the lane branches into the work branch, stopping at the first conflict or failed merge
scripts/drift.sh     size (production code; tests reported apart), distance from main, conflict preview
scripts/drift.test.sh  tests that production code and tests are reported apart
scripts/state.sh     writes the state file: fields, rounds, and the steps through state-steps.sh
scripts/state-steps.sh  derives the state file's step and part statuses from plan.md's boxes
scripts/state-steps.test.sh  tests the derivation
scripts/stop-policy.py  decides whether a run stops after a round, from the round's facts
scripts/append-entry.sh  appends a log note or a method kind, numbered under a lock; lists duplicate ids
scripts/append-entry.test.sh  tests that ten writers at once get ten ids
scripts/no-form-rules.test.sh  tests that no kit text sets the language for the user, or a form beyond unslop
scripts/no-form-rules.allow  the lines that test lets pass (what the user types)
scripts/skill-overlap.sh  ranks the kit's skills by trigger words shared with a candidate skill (add-skill)
scripts/profile-fresh.sh  tells which sources of a project profile changed on the default branch
scripts/budget.sh    reports the words of each kit file and of each skill with its reads
scripts/single-source.sh  reports sentences that two kit files repeat
scripts/*.test.sh    each script's test, run by check.sh
.githooks/pre-commit runs scripts/check.sh
.githooks/commit-msg blocks a commit touching CONSTITUTION.md without "Amend constitution"
.claude/CLAUDE.md    instructions for agents editing this repository
CHANGELOG.md         what changed in each version
THIRD_PARTY_NOTICES.md  the MIT notices of the texts copied from pstack and mattpocock/skills
```

## What never goes in this repository

This repository holds only generic, reusable material. Anything tied to an employer or to people stays local, in the data root: a folder you name, else `$MY_AGENT_KIT_HOME`, else `~/.my-agent-kit/`:

- the suite log, the method registry and retrospectives;
- reviewer profiles, study pages and saved trials;
- internal paths, project names, ticket or pull request numbers, and colleagues' names.

`scripts/check.sh` blocks a commit that contains any word listed in `deny-words.txt`, read from `$MY_AGENT_KIT_HOME` (default `~/.my-agent-kit/`; `$MY_AGENT_KIT_DENY` names another file). That file is local and never committed. Without it the check fails, unless you set `MY_AGENT_KIT_ALLOW_NO_DENY=1` on a machine that has none.

## Development

```bash
git config core.hooksPath .githooks   # once per clone
scripts/check.sh                      # validate the plugin, run the privacy check and the layout checks
scripts/index.sh --write              # rebuild skills/go/index.md and the README skill list after a frontmatter change
bash scripts/check.test.sh            # test the privacy check and each layout check on a broken fixture
bash scripts/index.test.sh            # test the index and the README skill list
bash scripts/drift.test.sh            # test that production code and tests are reported apart
bash scripts/state-steps.test.sh      # test that step statuses come from the plan's boxes
bash scripts/state.test.sh            # test the state file writes
bash scripts/stop-policy.test.sh      # test the stop list, one row per rule
bash scripts/lanes.test.sh            # test the lane split and its refusals
bash scripts/lane-merge.test.sh       # test the lane merge on a temp repository: disjoint, conflicting, resumed, failed
bash scripts/verify-round.test.sh     # test the round check on a temp repository, two merged lanes included
bash scripts/append-entry.test.sh     # test that notes and kinds written at once never share an id
bash scripts/no-form-rules.test.sh    # test that no kit text sets the language for the user, or a form beyond unslop
scripts/budget.sh                     # report words per file and per skill (only reports)
scripts/single-source.sh              # report sentences two kit files repeat (only reports)
```

`git config core.hooksPath .githooks` enables both hooks: `pre-commit` runs `scripts/check.sh`, and `commit-msg` blocks a commit that touches `CONSTITUTION.md` unless its message contains "Amend constitution" (merges pass).

The smoke set runs once at each release, locally, never published; [evals/README.md](evals/README.md) § Running has the rerun rule:

```bash
claude plugin eval . --no-publish --runs 1 --trust-plugin --ablation none \
  --allow-tools Bash Write Edit --scaffold -j 4 --json --keep-temp
```

The status line mod has its own checks:

```bash
claude plugin validate mods/my-status
claude plugin test mods/my-status
```

`scripts/check.sh` runs the scripts' tests under `scripts/` and `mods/*/scripts/` too.
