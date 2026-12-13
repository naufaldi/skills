# writing-good-issues

An agent skill for writing issues that the next person or agent can pick up without asking what "done" means. It works with any tracker — GitHub Issues, Linear, Jira, GitLab — and with any agent that supports the open [Agent Skills](https://agentskills.io/specification) format, such as Claude Code, Codex, Cursor and OpenCode.

## What it does

When an agent creates or rewrites an issue, the skill makes it:

- **Check before filing** — whether an issue is wanted at all, and whether one already exists.
- **Classify on three separate axes** — type, an S/M/L level by risk and complexity, and priority by urgency. An urgent typo stays S; a low-priority migration stays L.
- **Title the outcome**, not the activity: `Members see only their own invoices`, not `Fix invoice bug`.
- **Size the body to the level** — an S fits in under 80 words; an L spells out scope, invariants and risks.
- **Write an observable Definition of Done**, with proof proportionate to the work: existing checks for docs, one behavior test for a normal fix, a regression test plus a real-flow run for risky changes, before/after screenshots for anything visible, and no test gates on research.
- **Keep progress out of the contract** — status, links and evidence go in comments, and boxes are ticked only on seen proof.

The skill governs the description's content. Your team's tracker conventions still decide labels, states, assignees and templates, and win when they conflict.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills) (Node.js 22.20 or later):

```bash
# into the current project
npx skills add naufaldi/skills --skill writing-good-issues

# for every project on this machine
npx skills add naufaldi/skills --skill writing-good-issues -g

# preview what the repository contains without installing
npx skills add naufaldi/skills --list
```

The CLI asks which agents to install for. Add `-a claude-code` (or another agent name) to skip the prompt. The CLI sends anonymous install telemetry; set `DISABLE_TELEMETRY=1` to turn it off.

To install by hand, copy `skills/writing-good-issues/` into your agent's skills folder, for example `.claude/skills/` or `.agents/skills/`.

## Use

Most agents load the skill on their own when you ask for an issue:

> File an issue for the checkout button being hidden on small phones.

> Rewrite #142 so someone new can pick it up.

You can also name it directly, for example "use writing-good-issues to draft a ticket for…". The [examples](skills/writing-good-issues/SKILL.md#examples) at the end of the skill show an S docs fix, an M UI bug, an L permissions bug and an investigation.

## License

[MIT](LICENSE)
