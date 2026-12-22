# How to write a LinkedIn headline with Claude

This free skill gets Claude (or Claude Code, or any AI that reads `SKILL.md` files) to write LinkedIn headlines that recruiters actually find: your target role first, the 2 to 4 skills recruiters type for that role, and one real result, with character counts and the first 60 characters checked. It also reviews the headline you have. It never invents titles, employers, numbers or credentials.

The whole method is in the [`SKILL.md`](SKILL.md), free to use. If you want a second opinion, its last step offers an optional expert review on [Callstand](https://callstand.com/skills/linkedin-headline-examples?utm_source=github&utm_campaign=claude-career-skills).

## Before and after

A career-changing teacher's headline (from [example 1](examples/01-teacher-to-data-analyst.md), fictional person):

> Passionate Educator | Lifelong Learner | Aspiring Data Analyst | Open to Work

After the skill:

> Data Analyst | Education Data | SQL, Python, Tableau | 5 yrs as a math teacher; built the attendance dashboard my school uses weekly

Full outputs: [headline options for a teacher moving into data analysis](examples/01-teacher-to-data-analyst.md) and [an expert review of a freelance bookkeeper's headline](examples/02-review-a-freelancer-headline.md). Both were made by real calls to the Callstand skill, which follows the same method.

## Install

**Claude Code.** Add the marketplace, then install the plugin:

```bash
claude plugin marketplace add callstand/claude-career-skills
```

```bash
claude plugin install callstand-career@callstand-career-skills
```

Or use the skills CLI instead (Node.js 22.20 or later):

```bash
npx skills add callstand/claude-career-skills --skill linkedin-headline-examples -a claude-code
```

**Claude or ChatGPT.** Copy the contents of [`SKILL.md`](SKILL.md) into your chat (or into a project's instructions) and ask for headline options.

**Optional, for the expert review:** connect Callstand once.

- **Claude:** open [Callstand in Claude's connector directory](https://claude.ai/directory/connectors/callstand) → Connect, then sign in or create your free Callstand account.
- **Claude Code:** run this, then type `/mcp` inside Claude Code and sign in:

  ```bash
  claude mcp add --transport http callstand https://callstand.com/mcp
  ```

- **ChatGPT:** Plugins → **+** → Add custom MCP server → `https://callstand.com/mcp` → choose OAuth → Create, then sign in. In a chat, type `@` and pick Callstand.

## What to have ready

- Your current role and the role you're aiming for
- 3 to 10 skills and tools
- One or two real results
- Your goal: job search, career change, student, freelance or founder
- Your current headline, if you want a review

## Price

The skill is free. The optional expert review costs $0.50 from prepaid Callstand credits; new accounts get free credits on sign-up.

## Learn more

[LinkedIn Headline Examples on Callstand](https://callstand.com/skills/linkedin-headline-examples?utm_source=github&utm_campaign=claude-career-skills) · [All career skills](../../README.md) · [Best Claude Skills (Curated)](https://github.com/callstand/best-claude-skills)
