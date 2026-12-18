# Notice

This is a community port. It is not made, reviewed, or endorsed by Lauren Tan, Cursor, or the Orca team.

`tree/` is generated from [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan, MIT license. `tree/VERSION` names the pstack version and the `cursor/plugins` commit it came from. The only changes to the sources' text are the ones `scripts/build-tree.mjs` makes, plus the changes the installer makes in stubs, described below. The generator's are: one line added under the title of each skill that uses Cursor names, links to files the tree leaves out pointed at GitHub, `docs/harness/orca.md` added, and the guide images and the `statechart` test corpus left out to keep the plugin small.

The installer copies each skill's frontmatter into the stub it writes. For `poteto-mode`, `interrogate` and `poteto-help` in every agent's stubs, it drops `disable-model-invocation: true` (and omits Codex's `agents/openai.yaml` policy), so every agent can load `poteto-mode` and `interrogate` from the user's words and use `poteto-help` to route any remaining manual skill by name. In `poteto-help`'s stub it also appends the list of remaining manual skill names to `description` and adds a direct-routing line pointing to `<pstack>/skills/<name>/SKILL.md`. `tree/` keeps pstack's original frontmatter unchanged.

The `poteto-mode` stub asks the agent to load the installed model sheet before delegation. Claude Code’s stub injects the current sheet at invocation and grants the two specific Bash commands that check and read it. This follows the approach in [posaune0423/pstack-orca#48](https://github.com/posaune0423/pstack-orca/pull/48).

`scripts/build-tree.mjs` is adapted from `scripts/generate-pstack-harness-trees.mjs` in the same repository, MIT license.

[`poteto/how`](https://github.com/poteto/how) by Lauren Tan replaces pstack’s `how` at the same path. The generator adds the adapter line and `disable-model-invocation: true` to keep the command manual. It copies the four reference files unchanged. The Orca adapter maps the `composer-2` critic to Gemini Neon at high effort through Antigravity. `tree/VERSION` pins the commit and `tree/LICENSE.poteto-how` contains the MIT license.

Five skills in `tree/skills/` (`grilling`, `diagnosing-bugs`, `writing-for-agents`, `research`, `wizard`) are copied unchanged from [mattpocock/skills](https://github.com/mattpocock/skills) by Matt Pocock, MIT license, at the commit `tree/VERSION` names. His license text is `tree/LICENSE.mattpocock-skills`. This is not made, reviewed, or endorsed by Matt Pocock.

`tree/skills/deslop` is copied unchanged from [cursor-team-kit](https://github.com/cursor/plugins/tree/main/cursor-team-kit) by Cursor, MIT license, at the same commit as pstack. Its license text is `tree/LICENSE.cursor-team-kit`.

The hybrid routing in `adapter/orca.md` (a subagent runs on the agent's own subagent tool unless it needs another model, its own worktree that the tool cannot make, or a longer-lived session; a panel decides seat by seat; a model that cannot be launched makes the seat unavailable instead of falling back to the parent model; a first token `opus`, `sonnet`, `haiku` or `fable` is a Claude alias) follows the split in [micaelsgarcez/pstack-orca](https://github.com/micaelsgarcez/pstack-orca) (`skills/poteto-mode/SKILL.md`) and [monarchjuno/orca-pstack](https://github.com/monarchjuno/orca-pstack) (`skills/orca-pstack/SKILL.md`), both MIT license. The wording here is this port's own.

Report a problem with the port here, not to pstack or to mattpocock/skills.
