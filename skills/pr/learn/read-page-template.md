# <PR title> — reading

PR: <owner/name#n> · Author: <handle> · Head: <sha> · Read on: <date> · Reading time: <~N min>

<!-- On a re-run, put "What changed since <date>" here, above layer 0. -->

## Layer 0: what this PR is

- **What and why:** <one or two sentences>
- **Size:** <mainline lines> (+ <tests>, <generated>) · **Areas:** <list>
- **The promise:** <what it guarantees, one sentence>

## Layer 1: the ten-minute read

### Before → after

<!-- At most 6 steps; mark the ones that change. -->

1. <step> — <unchanged | changed: how>

### Reading order

<!-- At most 5 files. -->

1. `<path>` — why: <...> · look for: <...>

### Key terms

- **<term>:** <short meaning> (new) | see glossary

### Questions to keep in mind

<!-- 3–6 open questions from the lenses this PR makes relevant, such as "who else writes this record?" or "what happens on a restart between X and Y?". -->

- <open question from a lens, tied to a file or step>

<details><summary>Layer 2: go deeper</summary>

### <Area>

<!-- One section per area, with one snippet. -->

<explanation> · `<path>` · `<function>`

```<lang>
<≤ 10 lines>
```

### What it deliberately does not do

- <...>

### How it is tested

- <...>

</details>

## Review comments so far

<!-- Only when the PR has review comments: one line per reviewer, at most 5. -->

- @<reviewer> (<review state>): <what they asked, in a few words> · <still open: which | all resolved>

To study them: `/my:learn <n> comments`.
