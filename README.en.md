<p align="center">
  <img src="docs/figs/hero-banner.svg" width="100%" alt="completion-learn" />
</p>

[中文](README.md) · English · [Design notes](docs/three-axis-evolution.en.md) · [SKILL.md](SKILL.md)

The assistant fixed the bug. If I saw the same error tomorrow, would I know where to look first?

I use `completion-learn` to revisit a piece of work **when it's done and I ask for a debrief**. It looks through the conversation for a decision worth remembering, then suggests one way to try it again with less help.

## After a debugging session

Imagine you asked the assistant to change the date format three times before discovering why the export was missing a day. The two systems used different time zones. In the same conversation, ask for a debrief.

> Use completion-learn to review how we debugged this. Give suggestions only. Leave the files alone.

A short debrief might read like this.

| In order | What to carry forward |
| --- | --- |
| Self | The difference became visible when you found a record near midnight. Look for a case that separates two explanations early. |
| Collaboration | Ask the assistant what a parsing error and a time zone mismatch would each predict before choosing where to edit. |
| Tool | Add a date-boundary case to the export tests. A new debugging skill can wait. |

**One rule to keep** — When two causes both fit the evidence, find an example where they predict different results.

**Try it next time** — A Sunday record appears under Monday in a weekly report. Write down which two timestamps you'd compare before asking the assistant to check your reasoning.

If the assistant supplied every clue, the next exercise might only ask you to find one revealing record. If you diagnosed the cause yourself, try the same reasoning on a different problem. A passing test tells you the fix worked. A fresh case tells you more about what you can do on your own.

## Install and use

Keep the [references/](references/) directory alongside `SKILL.md`. This example assumes a fresh [Codex install](https://learn.chatgpt.com/docs/build-skills). Check for an existing copy before replacing local files.

```bash
git clone https://github.com/cnfjlhj/completion-learn.git
# Codex
mkdir -p ~/.agents/skills/completion-learn
cp -R completion-learn/SKILL.md completion-learn/references ~/.agents/skills/completion-learn/
```

For [Claude Code](https://code.claude.com/docs/en/skills), use the following location instead. Copy the [command file](commands/learn-complete.md) separately if you want `/learn-complete`.

```bash
mkdir -p ~/.claude/skills/completion-learn ~/.claude/commands
cp -R completion-learn/SKILL.md completion-learn/references ~/.claude/skills/completion-learn/
cp completion-learn/commands/learn-complete.md ~/.claude/commands/
```

Ask for the skill by name or use a command with an optional focus.

```text
/learn-complete
/learn-complete debugging
/learn-complete collaboration
```

If you're still debugging or just need a progress check, continue the current task. The debrief waits for an explicit request after the work is finished.

## Make it your own

Read a [full sample](references/sample-output.md), try a different [question](references/question-bank.md), or see how the skill decides [when to change an existing tool, add a new one, or stop at a suggestion](references/tool-evolution-routing.md).

Originally part of [ai-collab-playbook](https://github.com/cnfjlhj/ai-collab-playbook). Released under the [MIT license](LICENSE).
