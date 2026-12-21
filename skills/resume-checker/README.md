# How to check your résumé with Claude

This skill gets Claude (or Claude Code, or ChatGPT) to check your résumé against a real job description: what a recruiter sees in the first seven seconds, how it parses in an applicant tracking system, which posting requirements are shown, buried or missing, and rewrites of your weakest bullets. It never gives a made-up "ATS score" and never adds experience you don't have: anything it can't back up comes back as a bracketed question for you to answer.

It's a connector skill: the `SKILL.md` tells your AI what to ask you and then calls the [Callstand Resume Checker](https://callstand.com/skills/resume-checker?utm_source=github&utm_campaign=claude-career-skills) through the Callstand connector. The work happens on Callstand.

## Before and after

An operations coordinator's summary (from [example 1](examples/01-coordinator-to-logistics-analyst.md), fictional people and companies):

> Hardworking and detail-oriented team player with a passion for logistics. Looking for an opportunity to grow my career in a fast-paced environment.

After one check through the skill, aimed at a Logistics Analyst posting:

> Logistics operations coordinator with [3–4] years in regional freight, using carrier and load data in Excel and McLeod TMS to cut costs. Saved about $41,000 in detention charges in 2025 by renegotiating dock appointment windows with 6 shippers.

Full outputs: [a résumé check for a coordinator moving into logistics analysis](examples/01-coordinator-to-logistics-analyst.md) and [a résumé tailored to a senior accountant posting](examples/02-tailor-for-senior-accountant.md).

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
npx skills add callstand/claude-career-skills --skill resume-checker -a claude-code
```

In Claude or ChatGPT you can skip step 2: once Callstand is connected, ask "Use the Callstand Resume Checker to check my résumé against this job".

## What to have ready

- Your résumé as text (or the PDF or Word file to copy it from)
- The job description you're applying to (this matters most)
- Any context: a career change, a gap, the seniority you're aiming for
- Whether you want a check, a tailored rewrite, or a blunt roast

## Price

Each check or tailored rewrite costs $0.50 from prepaid Callstand credits; new accounts get free credits on sign-up.

## Learn more

[Resume Checker on Callstand](https://callstand.com/skills/resume-checker?utm_source=github&utm_campaign=claude-career-skills) · [All career skills](../../README.md) · [Best Claude Skills (Curated)](https://github.com/callstand/best-claude-skills)
