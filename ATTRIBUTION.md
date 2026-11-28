# Attribution

Skills in this repository that were written by someone else, with what this layer changed about
them. Generated from [`vendor/manifest.yaml`](./vendor/manifest.yaml); the "changed here" column is
derived by comparing each pristine copy under `vendor/` with its shipped copy under `skills/`, so
it cannot go stale.

Everything not listed here is my own work, under [LICENSE](./LICENSE).

## From [mattpocock/skills](https://github.com/mattpocock/skills)

Copyright (c) 2026 Matt Pocock, MIT. Their licence is kept verbatim at
[`vendor/mattpocock/LICENSE`](./vendor/mattpocock/LICENSE) and covers the vendored skills below,
both the pristine copies and this layer's modified versions of them.

The first four skills below were vendored at commit
[`5b15a47`](https://github.com/mattpocock/skills/tree/5b15a47f2d7150f545fbcacbfe381787fc0230dc)
on 2026-08-29. `to-spec` was vendored at commit
[`c55ee46`](https://github.com/mattpocock/skills/tree/c55ee46073ed923f86ce59a5eb3b6d895095d1b7)
on 2026-09-24.

| Skill | Changed here |
|---|---|
| [grilling](./skills/grilling) | Yes. Asks each round as `:::question` blocks in gated [Plannotator](https://github.com/backnotprop/plannotator) annotate rounds on one round document instead of in chat, so the user answers a whole round in one pass. Answers move to a Settled section, an annotation on a settled decision reopens it, each answered question is kept verbatim in a scratch record beside the round document, and approving a final round with an empty frontier confirms the shared understanding. Choice labels stay short, and the `Recommended:` line copies the recommended label exactly, since Plannotator shows any other text as an extra choice. Where choices differ in strictness, a question says what the stricter one would reject or stop. For a behaviour of a workflow an agent runs, outside credentials and secrets, authority, irreversible actions and exact computation, it offers "the agent decides this at run time" and settles the aim and one example. |
| [grill-me](./skills/grill-me) | Yes. Made model-invocable with the restraint in the description, then added a spec handoff after the interview instead of implementation. Requires a clear target worktree for the spec, and writes a grilling record (each question, recommendation and verbatim answer) beside it, so a review can check the spec against what the user decided. The record takes each answer verbatim as Plannotator returned it, including annotations on the question. |
| [grill-with-docs](./skills/grill-with-docs) | Yes. Made model-invocable, added a spec handoff after the interview instead of implementation, and directs glossary and ADR changes to the designated worktree during the interview, and writes a grilling record beside the spec. The record takes each answer verbatim as Plannotator returned it, including annotations on the question. |
| [domain-modeling](./skills/domain-modeling) | Yes. Added a section on resolving which repository `CONTEXT.md` and `docs/adr/` belong to, because a session started above or beside a repository would write them into the wrong one. |
| [to-spec](./skills/to-spec) | Yes. Made model-invocable in both client formats, allowed specs requested by the user or a grilling variant, removed issue tracker publishing and setup instructions, and links a grilling record from the spec when one exists. Reviews the spec in gated Plannotator annotate rounds instead of presenting it in chat, asks open decisions (including the seam check) as `:::question` blocks inside the spec, and writes answers back as decisions until the user approves. The template adds `## Left to the agent` (aim and one example per behaviour, for a workflow an agent runs) and `## Fixed by the author without asking` (every number, gate, hold, limit and default the author chose, for the user to strike). |

To see any of these exactly, without trusting this table:

```bash
git diff --no-index vendor/mattpocock/<skill> skills/<skill>
```

## Owed a mention, but not vendored

`handoff` began as a reading of Matt Pocock's
[`handoff`](https://github.com/mattpocock/skills/blob/main/skills/productivity/handoff/SKILL.md)
and kept its shape: a document written for the next agent, referencing artifacts instead of
restating them, redacting secrets, steered by the arguments you pass. Almost none of his text
survived. His is sixteen lines; this one is ninety-one, and the only lines the two share are the
frontmatter fence and `name: handoff`.

It is therefore listed here as an acknowledgement rather than in
[`vendor/manifest.yaml`](./vendor/manifest.yaml), and it carries no pristine copy: a base that
shares no wording with the shipped skill would make every diff and every merge against it
meaningless. `handoff-resume` is wholly my own, with no upstream equivalent.
