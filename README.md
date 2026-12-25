# Claude Career Skills

Claude skills (agent skills in the `SKILL.md` format) for job hunting: résumé checks, cover letters, LinkedIn headlines, salary negotiation, letters of intent, resignation letters and reference letters. They work in Claude Code as a plugin, and in Claude and ChatGPT through the Callstand connector.

Six of these are **connector skills**: each `SKILL.md` tells your AI what to ask you and which Callstand call to make, and the expert work runs on [Callstand](https://callstand.com/?utm_source=github&utm_campaign=claude-career-skills), paid per use. `linkedin-headline-examples` is **free**: its `SKILL.md` holds the whole method. The skill files here are MIT-licensed.

## Skills

| Skill | What it does | Runs on | Page |
|---|---|---|---|
| [cover-letter-examples](skills/cover-letter-examples/) | Writes a short, specific cover letter from the job description and your real background, or reviews the one you have. | Callstand ($0.50 per run) | [Cover Letter Writer](https://callstand.com/skills/cover-letter-examples?utm_source=github&utm_campaign=claude-career-skills) |
| [resume-checker](skills/resume-checker/) | Checks your résumé against a real job description, ranks the top fixes and rewrites your weakest bullets from your own facts, or tailors it to the posting. | Callstand ($0.50 per run) | [Resume Checker](https://callstand.com/skills/resume-checker?utm_source=github&utm_campaign=claude-career-skills) |
| [salary-negotiation](skills/salary-negotiation/) | Plans your numbers and writes the counter offer email, the call script and replies to pushback, or reviews a raise request you wrote. | Callstand ($0.50 per run) | [Salary Negotiation](https://callstand.com/skills/salary-negotiation?utm_source=github&utm_campaign=claude-career-skills) |
| [resignation-letter](skills/resignation-letter/) | Writes a short, clean resignation letter plus what to say to your manager first, or fixes the draft you have. | Callstand ($0.50 per run) | [Resignation Letter Writer](https://callstand.com/skills/resignation-letter?utm_source=github&utm_campaign=claude-career-skills) |
| [reference-letter](skills/reference-letter/) | Writes a reference letter, recommendation letter or character letter from your real examples, or checks the one you've drafted. | Callstand ($0.50 per run) | [Reference Letter Writer](https://callstand.com/skills/reference-letter?utm_source=github&utm_campaign=claude-career-skills) |
| [letter-of-intent](skills/letter-of-intent/) | Works out which letter of intent you need (job, school, residency or a business deal), then writes or checks it from your real facts and terms. | Callstand ($0.50 per run) | [Letter of Intent](https://callstand.com/skills/letter-of-intent?utm_source=github&utm_campaign=claude-career-skills) |
| [linkedin-headline-examples](skills/linkedin-headline-examples/) | Writes LinkedIn headlines recruiters find: target role first, 2 to 4 searched skills and one real result, with character counts. | **Free** (the full method is in the `SKILL.md`; optional $0.50 expert review) | [LinkedIn Headline Examples](https://callstand.com/skills/linkedin-headline-examples?utm_source=github&utm_campaign=claude-career-skills) |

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

Each Callstand run costs $0.50 from prepaid credits; new accounts get free credits on sign-up. The LinkedIn headline skill is free (its optional expert review is a $0.50 run). If you run out, the error includes a link to add credits.

## More skills

- [Claude Growth Skills](https://github.com/callstand/claude-growth-skills): B2B marketing plans, sales and follow-up emails, brand voice guides, newsletters, press releases, Instagram captions, case studies and llms.txt files.
- [Claude YouTube Skills](https://github.com/callstand/claude-youtube-skills): video ideas, titles and thumbnails, scripts, faceless video edit plans and free short-video hooks.
- [Best Claude Skills (Curated)](https://github.com/callstand/best-claude-skills): a curated list of open-source and Callstand skills for marketing, career, YouTube, business, design, writing and more.

## License

The files in this repo are MIT-licensed (see [LICENSE](LICENSE)). The Callstand skills they call are proprietary and run on Callstand.
