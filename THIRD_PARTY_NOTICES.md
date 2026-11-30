# Third-party notices

The kit copies texts from two projects under the MIT License. The copied files carry no source line, since an agent loads them: each one's source, commit, license, original frontmatter and adaptations are recorded here.

## pstack

Source: [cursor/plugins](https://github.com/cursor/plugins/tree/41e4009/pstack), folder `pstack/`, at `41e4009`, MIT (`pstack/LICENSE`). Copied:

- `pstack/skills/unslop/SKILL.md` as `skills/writing/unslop/SKILL.md`, verbatim below its frontmatter, which read `name: unslop`, `description: Cut AI tells from any writing.`, `disable-model-invocation: true`. The kit added the `when` and `reads` fields.
- `pstack/skills/blast-radius/SKILL.md` as `skills/pr/blast-radius/SKILL.md`, below its frontmatter, which read `name: blast-radius`, the description the kit keeps and `disable-model-invocation: true`. Adapted: `arena` is up to 3 fresh agents, `unslop` is the kit's `writing/unslop`, the sentence that starts its agents points to `rules/models.md`, the sentence that justified `arena` ("Different models catch different real bugs") and the companion line about `how` and `why` are gone. The kit added the `when` and `reads` fields, the "Read first:" line, step 7 (the closing step of `rules/learning.md`) and the pending signals in the Reply line.

```
MIT License

Copyright (c) 2026 Lauren Tan

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## mattpocock/skills

Source: [mattpocock/skills](https://github.com/mattpocock/skills/tree/6f7f783) at `6f7f783`, MIT. Copied:

- `skills/productivity/wait-what/SKILL.md` as `skills/writing/wait-what/SKILL.md`, below its frontmatter, which read `name: wait-what`, the description the kit keeps and `disable-model-invocation: true`. The kit added the `when` and `reads` fields and two lines: the "Read first:" line and the line on the glossary `/my:learn` keeps. Removed: the clause "talk in ASD-STE100 Simplified Technical English" of the re-pitch line, because the constitution (clause 7) leaves the language and the form of text written to the user to the user.
- `skills/productivity/writing-for-agents/SKILL.md` and its `SKILL-MECHANICS.md` as `rules/writing-for-agents.md`, verbatim one after the other; the first one's frontmatter read `name: writing-for-agents` and `description: Writing documents for agents. Use when creating or editing skills, or modifying AGENTS.md or CLAUDE.md.`; the links between the two files point inside this file.

```
MIT License

Copyright (c) 2026 Matt Pocock

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
