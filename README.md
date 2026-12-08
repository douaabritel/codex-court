# Codex Court

I wanted a way to ask Codex, “What would make this a bad idea?” and give the other side a chance to answer. In Court, two agents argue the case, a jury votes, and a judge explains what evidence could change the result.

## See a trial

Should DocuBot spend its next 10 days building employee search? The defense argued that a small pilot could tell us whether people would use it. The prosecution asked whether the team had enough real examples of people struggling to find an expert in the first place.

All six jurors voted **REVISE**. The judge suggested asking the team for recent examples and checking whether volunteers could cover those topics before committing the milestone.

[Read the full trial, including both arguments and all six ballots](examples/docubot-trial.md). Codex ran the trial using a fictional scenario.

## Try it

Run this from the root of the project where you want to use Court:

```sh
git clone https://github.com/douaabritel/codex-court.git
mkdir -p .agents/skills
cp -R codex-court/skills/court .agents/skills/
```

For a user-wide install, copy the same folder into `~/.agents/skills/`.

Then give Codex a decision, the options you’re weighing, and any constraints you already know:

> Use $court for a quick trial. I have 10 workdays for DocuBot. Should I build employee search or improve document retrieval and citations first?

Court uses six jurors by default. Ask for a quick trial to use three, or request a panel of up to twelve. Each juror gets the same arguments and votes without seeing the other ballots. The judge explains where the arguments held up and what could change the vote. If your Codex session has no subagents, Court can offer a single-model review and label it accordingly.

## Credit

Codex Court is a Codex adaptation of [Alex Chen’s Court skill for Claude Code](https://github.com/alexyc9381/court-skill). Both projects use the [MIT License](LICENSE).
