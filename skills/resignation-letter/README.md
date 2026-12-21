# How to write a resignation letter with Claude

This skill gets Claude (or Claude Code, or ChatGPT) to write a short, clean resignation letter or two weeks' notice email, plus the exact words for telling your manager first and a checklist for before you announce. It also fixes a draft you already wrote. It checks your dates against your notice period and never adds promises you didn't make. Not legal advice.

It's a connector skill: the `SKILL.md` tells your AI what to ask you and then calls the [Callstand Resignation Letter Writer](https://callstand.com/skills/resignation-letter?utm_source=github&utm_campaign=claude-career-skills) through the Callstand connector. The work happens on Callstand.

## Before and after

A draft written after a rough few months (from [example 2](examples/02-review-an-angry-draft.md), fictional people and companies):

> Honestly, the way scheduling has been handled the last few months made this decision easy. I've asked for consistency many times and nothing changed. I'm sure you'll find someone who is fine with being treated that way.
>
> I will of course train my replacement and finish the spring inventory before I go.

After one review through the skill:

> Please accept this as my resignation from my position as Assistant Store Manager at Corbel Home. My last working day will be Friday, February 5, 2027.
>
> Before then, I will document my open tasks and help hand over my responsibilities.

Full outputs: [a two weeks' notice letter on good terms](examples/01-two-weeks-notice-good-terms.md) and [a review of a letter written in anger](examples/02-review-an-angry-draft.md).

## Install

**1. Connect Callstand** (once):

- **Claude:** open [Callstand in Claude's connector directory](https://claude.ai/directory/connectors/callstand) → Connect, then sign in or create your free Callstand account. (Or add it by hand: Settings → Connectors → Add custom connector → paste `https://callstand.com/mcp`.)
- **Claude Code:** run this, then type `/mcp` inside Claude Code and sign in:

  ```bash
  claude mcp add --transport http callstand https://callstand.com/mcp
  ```

- **ChatGPT:** Plugins → **+** → Add custom MCP server → `https://callstand.com/mcp` → choose OAuth → Create, then sign in. In a chat, type `@` and pick Callstand.

**2. Add the skill** (Claude Code). Add the marketplace, then install the plugin:

```bash
claude plugin marketplace add callstand/claude-career-skills
```

```bash
claude plugin install callstand-career@callstand-career-skills
```

Or use the skills CLI instead (Node.js 22.20 or later):

```bash
npx skills add callstand/claude-career-skills --skill resignation-letter -a claude-code
```

In Claude or ChatGPT you can skip step 2: once Callstand is connected, ask "Use the Callstand Resignation Letter Writer to write my two weeks' notice".

## What to have ready

- Your role, company and manager's name
- The day you'll tell your manager and your last working day
- Your notice period, if your contract sets one
- What handover help you're willing to offer
- How things stand with your manager: good, neutral or strained
- Your draft, if you want a review instead

## Price

Each letter or review costs $0.50 from prepaid Callstand credits; new accounts get free credits on sign-up.

## Learn more

[Resignation Letter Writer on Callstand](https://callstand.com/skills/resignation-letter?utm_source=github&utm_campaign=claude-career-skills) · [All career skills](../../README.md) · [Best Claude Skills (Curated)](https://github.com/callstand/best-claude-skills)
