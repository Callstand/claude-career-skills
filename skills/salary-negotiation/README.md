# How to negotiate salary with Claude

This skill gets Claude (or Claude Code, or ChatGPT) to plan a salary negotiation from your real numbers and write what to say or send: the counter offer email, the call script, answers to "what are you making now?" and replies to pushback. It also reviews an email you've already written. It never invents a competing offer, market data or achievements.

It's a connector skill: the `SKILL.md` tells your AI what to ask you and then calls the [Callstand Salary Negotiation](https://callstand.com/skills/salary-negotiation?utm_source=github&utm_campaign=claude-career-skills) through the Callstand connector. The work happens on Callstand.

## Before and after

A raise request (from [example 2](examples/02-review-a-raise-request.md), fictional people and companies):

> I've been working really hard this year and I feel like I deserve more. Rent in the city has gone up a lot and inflation has made things tough. I've also heard that other people on the team make more than me. I think $165k would be fair. Let me know if that's possible, otherwise I might have to start looking at other options.

After one review through the skill:

> This year I led the rate-quote service rewrite, bringing p95 latency from 2.1s to 380ms; mentored two junior engineers, both of whom were promoted; and covered on-call through the Black Friday peak with zero outages. Given that scope and the market for senior backend engineers ([market range, source]), I'd like to propose a base salary of $[opening ask].

Full outputs: [a counter offer plan and email for a written offer](examples/01-counter-a-written-offer.md) and [a review of a raise request](examples/02-review-a-raise-request.md).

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
npx skills add callstand/claude-career-skills --skill salary-negotiation -a claude-code
```

In Claude or ChatGPT you can skip step 2: once Callstand is connected, ask "Use the Callstand Salary Negotiation skill to help me counter this offer".

## What to have ready

- The situation: before an offer, offer in hand, or a raise at your current job
- The offer details (base, bonus, equity, start date, deadline)
- Your target and walk-away numbers, and any market data with its source
- Any real competing offer or interview process
- What else matters to you: start date, remote days, title, learning budget
- For a raise: your real results this year

## Price

Each plan or review costs $0.50 from prepaid Callstand credits; new accounts get free credits on sign-up.

## Learn more

[Salary Negotiation on Callstand](https://callstand.com/skills/salary-negotiation?utm_source=github&utm_campaign=claude-career-skills) · [All career skills](../../README.md) · [Best Claude Skills (Curated)](https://github.com/callstand/best-claude-skills)
