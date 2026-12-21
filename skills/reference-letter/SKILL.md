---
name: reference-letter
description: Writes a reference letter, letter of recommendation or character reference (for a job, grad school, a scholarship, a landlord, immigration or a judge) from the writer's real relationship and real examples, or reviews a letter they already drafted, by calling the Callstand Reference Letter Writer through the Callstand connector. Use when the user asks to write, draft, improve or check a reference letter, recommendation letter, letter of recommendation or character letter for someone.
---

# Reference Letter Writer (Callstand connector skill)

This skill connects you to the Callstand Reference Letter Writer. The writing happens on Callstand: your job is to collect the writer's real facts, make one call, and show the result. Each call costs $0.50 from the user's Callstand credits.

The user is usually the **writer** (a manager, professor, colleague or friend). If the candidate is asking for a letter about themselves, help them gather facts for the writer, and make clear the writer must sign off on every claim.

## 1. When to use it

- "Write a reference letter for my former employee"
- "I need a letter of recommendation for my student's grad school application"
- "Write a character letter for my friend's court date"
- "Can you check this recommendation letter I wrote?"

## 2. Collect these facts first

Ask only for what's missing. Never fill a gap with a guess, and never invent a story or a number.

| Ask the user for | Put it in |
|---|---|
| The writer (name, role, organization) and the candidate (name, and how they relate) | `business` |
| What the candidate is applying for or facing (job, program, scholarship, court, lease) | `goal` |
| Who will read it (hiring manager, admissions committee, judge, landlord), if known | `audience` |
| The relationship: role, how long, in what setting | `artifact` |
| The writer's own examples and observations, with any real numbers | `artifact` |
| The job posting or program, if there is one | `artifact` |
| Any honest limit the writer wants to mention | `artifact` |
| Their draft (only when they want a review) | `artifact` |

Put everything that goes into `artifact` in one block with clear labels, for example `RELATIONSHIP: ...`, `MY EXAMPLES: ...`, `WHAT THEY'RE APPLYING FOR: ...`, `MY DRAFT: ...`. Real examples matter most: without them the letter comes back with slots to fill.

## 3. Make one call

- **New letter:** call `draft` with `capability: "reference-letter"`.
- **Writer already has a draft:** call `critique` with `capability: "reference-letter"` and their draft in `artifact`.

Send only facts the user gave you. Don't add traits, stories, grades or numbers they didn't state.

If the call returns `status: "needs_input"`, ask the user for the fields listed in `needs` and call again (that response is free).

## 4. Use the result

1. Show the `deliverable` as it came back, including the "check before sending" list.
2. Point out the bracketed slots: the writer fills them with real details or deletes them.
3. Offer one revision: if the writer edits the letter, offer to run `critique` on the new version (another $0.50).
4. Never invent examples, comparisons or credentials to fill a slot.

## 5. If the Callstand connector isn't installed

If you don't have the `draft` and `critique` tools from Callstand, tell the user in one short step and stop:

- **Claude:** open https://claude.ai/directory/connectors/callstand (Callstand in Claude's connector directory) → Connect and sign in.
- **Claude Code:** run `claude mcp add --transport http callstand https://callstand.com/mcp`, then type `/mcp` and sign in.
- **ChatGPT:** Plugins → **+** → Add custom MCP server → `https://callstand.com/mcp` → OAuth → sign in.

New accounts get free credits on sign-up.

## 6. If credits run out

A call that fails with `"Insufficient credits."` includes a `top_up_url`. Give the user that link so they can add credits, then retry when they say they're done.
