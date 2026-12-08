# Codex Court

Put an idea on trial before you commit to it. Separate Codex agents argue both sides, answer each other's strongest points, and cast independent ballots. A judge explains what drove the result and what could change it.

## Install

Copy `skills/court` into `.agents/skills/` in your Codex project. For a user-wide install, copy it into `~/.agents/skills/`.

```sh
mkdir -p .agents/skills
cp -R /path/to/codex-court/skills/court .agents/skills/
```

## Run a trial

> Use $court to put my startup outreach strategy on trial. Should I focus on 15 carefully selected companies next week?

Court defaults to six jurors. Ask for a quick trial with three jurors or specify up to twelve. Independent voting requires Codex subagents in the active environment. When they are unavailable, Court can offer a single-model review labeled as such.

The verdict includes a tally, the reason behind each ballot, and up to three changes or tests that could shift the result. See the [illustrative verdict](examples/VERDICT.md).

## Credit

Adapted from [Alex Chen's court-skill](https://github.com/alexyc9381/court-skill). Released under the [MIT License](LICENSE).
