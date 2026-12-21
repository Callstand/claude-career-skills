# How to write a reference letter with Claude

This skill gets Claude (or Claude Code, or ChatGPT) to write a reference letter, letter of recommendation or character reference (for a job, grad school, a scholarship, a landlord or a judge) from your real relationship with the person and your own examples, or to review a letter you've drafted. It never invents stories, numbers or superlatives: anything it can't back up comes back as a bracketed slot for you to fill or delete.

It's a connector skill: the `SKILL.md` tells your AI what to ask you and then calls the [Callstand Reference Letter Writer](https://callstand.com/skills/reference-letter?utm_source=github&utm_campaign=claude-career-skills) through the Callstand connector. The work happens on Callstand.

## Before and after

A professor's grad school recommendation (from [example 2](examples/02-review-a-grad-school-recommendation.md), fictional people and schools):

> Mei is one of the most brilliant, hardworking and passionate students I have ever had the privilege of teaching. She is a natural leader, a team player and has excellent communication skills.

After one review through the skill:

> Her most important contribution to my lab has been her work with our data. Our study relies on three years of county tick-survey records, and Mei wrote the R script that cleaned them. While working through those records, she noticed a data-entry error that would have doubled our 2023 counts.

Full outputs: [a manager's job reference for a customer success role](examples/01-job-reference-from-a-manager.md) and [a review of a grad school recommendation](examples/02-review-a-grad-school-recommendation.md).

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
npx skills add callstand/claude-career-skills --skill reference-letter -a claude-code
```

In Claude or ChatGPT you can skip step 2: once Callstand is connected, ask "Use the Callstand Reference Letter Writer to write a reference letter for my former employee".

## What to have ready

- Who the letter is for and who will read it (employer, admissions committee, judge, landlord)
- How you know the person: your role, how long, in what setting
- 2 to 4 real examples of their work or character, with numbers if you have them
- What they're applying for (the job posting or program, if there is one)
- Any honest limit you want to mention
- Your draft, if you want a review instead

## Price

Each letter or review costs $0.50 from prepaid Callstand credits; new accounts get free credits on sign-up.

## Learn more

[Reference Letter Writer on Callstand](https://callstand.com/skills/reference-letter?utm_source=github&utm_campaign=claude-career-skills) · [All career skills](../../README.md) · [Best Claude Skills (Curated)](https://github.com/callstand/best-claude-skills)
