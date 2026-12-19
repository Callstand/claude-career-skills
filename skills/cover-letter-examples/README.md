# How to write a cover letter with Claude

This skill gets Claude (or Claude Code, or ChatGPT) to write a short, specific cover letter for a real job, or to review the one you already have. It uses the job description and your own results, and it never makes up facts: anything it can't back up comes back as a bracketed placeholder for you to fill or delete.

It's a connector skill: the `SKILL.md` tells your AI what to ask you and then calls the [Callstand Cover Letter Writer](https://callstand.com/skills/cover-letter-examples?utm_source=github&utm_campaign=claude-career-skills) through the Callstand connector. The writing happens on Callstand.

## Before and after

A support lead's first draft (from [example 2](examples/02-review-a-generic-letter.md), fictional people and companies):

> At Brightloop, I have led a team of agents and have been responsible for many improvements to our support processes. I am highly skilled in Zendesk and have a proven track record of improving customer satisfaction. I am a team player who thrives in fast-paced environments.

After one review through the skill:

> I lead a team of 9 agents at Brightloop, a B2B invoicing SaaS company, where I've worked for six years. In 2025 I rebuilt our triage queue and cut first-response time from 11 hours to 3. I also ran our 2022 Zendesk migration. [Add how you track or report SLA and CSAT results, with one number if you have it.]

Full outputs: [a new letter for a teacher moving into instructional design](examples/01-teacher-to-instructional-designer.md) and [a review of a generic letter](examples/02-review-a-generic-letter.md).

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
npx skills add callstand/claude-career-skills --skill cover-letter-examples -a claude-code
```

In Claude or ChatGPT you can skip step 2: once Callstand is connected, ask "Use the Callstand Cover Letter Writer to write a cover letter for this job" and paste the posting.

## What to have ready

- The job description (this matters most; without it you get placeholders)
- Your current role and 2 or 3 real results with numbers
- How you found the job or who referred you
- Your real reason for wanting this company, if you have one
- Your current letter, if you want a review instead

## Price

Each letter or review costs $0.50 from prepaid Callstand credits; new accounts get free credits on sign-up.

## Learn more

[Cover Letter Writer on Callstand](https://callstand.com/skills/cover-letter-examples?utm_source=github&utm_campaign=claude-career-skills) · [All career skills](../../README.md) · [Best Claude Skills (Curated)](https://github.com/callstand/best-claude-skills)
