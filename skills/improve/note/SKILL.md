---
name: note
description: "Log a problem with the my kit, without changing anything; with `signals`, propose notes from the signals the work collected and save each on your yes"
argument-hint: "<what happened> | signals [file]"
disable-model-invocation: true
when: "\"/my:note <what happened>\", \"annota\"; \"/my:note signals [file]\" to turn the signals the work collected into proposed notes"
reads: [rules/core.md, rules/learning.md, rules/verifying.md, rules/kit-data.md, rules/asking.md]
---

# Note

Read first: `${CLAUDE_PLUGIN_ROOT}/rules/core.md`, `${CLAUDE_PLUGIN_ROOT}/rules/learning.md`, `${CLAUDE_PLUGIN_ROOT}/rules/verifying.md`, `${CLAUDE_PLUGIN_ROOT}/rules/kit-data.md` and `${CLAUDE_PLUGIN_ROOT}/rules/asking.md`.

How the kit changes: `${CLAUDE_PLUGIN_ROOT}/rules/learning.md` § The kit's improvement loop.

Goal: under a minute. It writes only the log and, with `signals`, the marks in the signals files.

Take the branch that fits:

- **Empty text:** ask what happened, in one question, and end the turn; the answer is the text, and it goes on at step 1.
- **The user asked for the note** (`/my:note <text>`, `/my:improve note <text>` or `/my:improve <text>`, or a request in words such as "annota" or "note this problem with the kit"): the text is the user's yes; go on at step 1.
- **A plain correction that reached this skill or `/my:improve` through `go`:** reply with the proposal of `rules/core.md` § When the user questions or corrects the kit, and end the turn; on the user's yes, run steps 1–5 with it.
- **A reply that only broke the user's output style:** not a kit problem (`rules/core.md` § Language). Say so in one line, name the style's plugin as the place to fix it, and log nothing. When a kit text asked for that form, log it against that text.
- **`signals` as the first word:** follow § Signals.

1. **Identify the skill and mode,** written `skill:mode` (`plan:scope`, `plan:run`, `pr:review`, `improve:run`): from the text, or else from the most recent `/my:` command used in this session, or else `general`. Use `rules`, `scripts`, `mod` or `profile:<repo>` when the problem is there, and for a template the skill that owns it.
2. **Collect context without asking:** the date and time, the kit version (the template's `Kit:` line), the repository (its remote slug), the branch and the PR number, if any, and the session id, if known.
3. **Fill the entry** from `${CLAUDE_PLUGIN_ROOT}/skills/improve/note/note-template.md`, each field as its placeholder says, from what this session already shows; a field it does not show is `unknown`, or left out when its placeholder says so. Write the reasoning fields (what happened, why it was a problem, missing question, expected) in the language and style the user chose (`rules/core.md` § Language), with a short quote of the user's words when the exact meaning matters. Leave the heading's `<id>` as it is: step 4 numbers it.
4. **Append** the entry, written to a scratch file, with `${CLAUDE_PLUGIN_ROOT}/scripts/append-entry.sh log <log> <file>`, which numbers it under a lock and prints its id; if it fails, try once more, then say so.
5. **Confirm in exactly one line,** and nothing else: `Logged <id> · <skill> · <n> open`, `<n>` being the open entries of `<skill>` after the append.

## Signals

`/my:note signals [file]` turns the signals the work collected (`rules/learning.md`: closing step) into proposed notes, each saved only on the user's yes in the conversation. A signal is pending until it carries a mark at its end: `→ <entry id>`, `→ declined: <date>` or `→ dropped: <why>`.

1. **Read the pending signals** in the given file; without a file, in every file under `<data root>/signals/`, so leftovers from sessions that ended early are picked up. With none, reply `No pending signals` and stop.
2. **Drop what a later signal contradicts or withdraws.** Mark both the withdrawn and the withdrawing signal `→ dropped: <why>`, keeping each line.
3. **Group by upstream cause:** the missing question or directive behind the signals, not the surface event. A session usually yields one to three groups.
4. **Propose each group,** after re-reading the log: as `Evidence:` lines on the open entry with the same cause (name its id), or as a new entry (its skill and what happened, in one line). Reply with the proposals and ask which to save, then end the turn.
5. **On the yes, for each group the user approved:**
   - for an open entry with the same cause, append one `- Evidence: <date> · <skill> · <what happened> · <source> · kit <version>` line per signal at its end, the version copied from the signal (none when it has none), leaving its other lines as they are;
   - otherwise write a new entry as in the main steps 3–4 (Fill the entry, Append), its `When` being now and its signals its Evidence lines. Its "Where" comes from the signals file's heading, its `Kit:` from the newest version its signals carry (else this skill's own).
   - Mark each of its signals `→ <entry id>`, and each signal of a group the user declines `→ declined: <date>`.
6. **Confirm in one line:** `Saved <k> signals → <ids>`.

Reply: the line of step 5; with `signals`, the proposals and their question, then the line of step 6.
