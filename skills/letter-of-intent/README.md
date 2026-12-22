# How to write a letter of intent with Claude

This skill gets Claude (or Claude Code, or ChatGPT) to work out which letter of intent you need, then write or review it from your real facts: a job letter, a grad school, med school, law school or residency letter (of intent or continued interest), or a non-binding letter of intent to buy a small business or lease commercial space. It never invents achievements, scores, prices or deal terms, and for deal letters it marks which clauses bind you. Deal letters are not legal advice.

It's a connector skill: the `SKILL.md` tells your AI what to ask you and then calls the [Callstand Letter of Intent skill](https://callstand.com/skills/letter-of-intent?utm_source=github&utm_campaign=claude-career-skills) through the Callstand connector. The work happens on Callstand.

## Before and after

A buyer's draft LOI for a laundromat (from [example 2](examples/02-review-a-business-purchase-loi.md), fictional people and business):

> I am pleased to offer $310,000 for Lantern Street Laundromat. This offer is binding once you sign below. I'll pay $10,000 deposit right away and we will close in 30 days.

After one review through the skill:

> Except for the Binding Provisions in Section 11, this letter is non-binding, and neither of us is obligated to complete the purchase until we sign a final Asset Purchase Agreement.
>
> **4. Earnest money.** $10,000, payable when the Asset Purchase Agreement is signed and held by [escrow agent], to be credited toward the price at closing.
>
> **7. Closing.** Within 30 days after SBA loan approval, subject to the contingencies above.

Full outputs: [a letter of intent to a first-choice residency program](examples/01-residency-letter-of-intent.md) and [a review of a business purchase LOI](examples/02-review-a-business-purchase-loi.md).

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
npx skills add callstand/claude-career-skills --skill letter-of-intent -a claude-code
```

In Claude or ChatGPT you can skip step 2: once Callstand is connected, ask "Use the Callstand Letter of Intent skill to write my letter of intent".

## What to have ready

- What the letter is for and who receives it
- Whether you're committing ("you're my first choice")
- For a job or school letter: your real background, your specific reasons for this place, and any updates since you applied
- For a deal letter: the terms you want to propose (price, deposit, financing, due diligence, closing, contingencies, exclusivity) and your state or country
- Any instructions from the school, employer or program
- Your draft, if you want a review instead

## Price

Each letter or review costs $0.50 from prepaid Callstand credits; new accounts get free credits on sign-up.

## Learn more

[Letter of Intent on Callstand](https://callstand.com/skills/letter-of-intent?utm_source=github&utm_campaign=claude-career-skills) · [All career skills](../../README.md) · [Best Claude Skills (Curated)](https://github.com/callstand/best-claude-skills)
