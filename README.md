# Claude Career Skills

Claude skills (agent skills in the `SKILL.md` format) for job hunting: cover letters now, with résumé checks, salary negotiation and more on the way. They work in Claude Code as a plugin, and in Claude and ChatGPT through the Callstand connector.

These are **connector skills**. Each `SKILL.md` tells your AI what to ask you and which Callstand call to make. The expert work runs on [Callstand](https://callstand.com/?utm_source=github&utm_campaign=claude-career-skills), paid per use, and the skill files here are MIT-licensed.

## Skills

| Skill | What it does | Runs on | Page |
|---|---|---|---|
| [cover-letter-examples](skills/cover-letter-examples/) | Writes a short, specific cover letter from the job description and your real background, or reviews the one you have. | Callstand ($0.50 per run) | [Cover Letter Writer](https://callstand.com/skills/cover-letter-examples?utm_source=github&utm_campaign=claude-career-skills) |

Each folder has a `SKILL.md`, a README with a before/after example, and `examples/` with real outputs (fictional people and companies).

## Install

**1. Connect Callstand** (once):

- **Claude:** open [Callstand in Claude's connector directory](https://claude.ai/directory/connectors/callstand) → Connect, then sign in or create your free Callstand account. (Or add it by hand: Settings → Connectors → Add custom connector → paste `https://callstand.com/mcp`.)
- **Claude Code:** run this, then type `/mcp` inside Claude Code and sign in:

  ```bash
  claude mcp add --transport http callstand https://callstand.com/mcp
  ```

- **ChatGPT:** Plugins → **+** → Add custom MCP server → `https://callstand.com/mcp` → choose OAuth → Create, then sign in. In a chat, type `@` and pick Callstand.

**2. Add the skills to Claude Code.** Add the marketplace, then install the plugin:

```bash
claude plugin marketplace add callstand/claude-career-skills
```

```bash
claude plugin install callstand-career@callstand-career-skills
```

Or use the skills CLI instead (Node.js 22.20 or later):

```bash
npx skills add callstand/claude-career-skills -a claude-code
```

In Claude or ChatGPT you can skip step 2: once Callstand is connected, ask for the skill by name, for example "Use the Callstand Cover Letter Writer to write a cover letter for this job".

## Price

Each run costs $0.50 from prepaid Callstand credits; new accounts get free credits on sign-up. If you run out, the error includes a link to add credits.

## More skills

[Best Claude Skills (Curated)](https://github.com/callstand/best-claude-skills): a curated list of open-source and Callstand skills for marketing, career, YouTube, business, design, writing and more.

## License

The files in this repo are MIT-licensed (see [LICENSE](LICENSE)). The Callstand skills they call are proprietary and run on Callstand.
