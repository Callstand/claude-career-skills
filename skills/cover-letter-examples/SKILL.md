---
name: cover-letter-examples
description: Writes a short, specific cover letter for a real job, or reviews a cover letter the user already has, by calling the Callstand Cover Letter Writer through the Callstand connector. Use when the user asks to write, draft, tailor, improve, check or rewrite a cover letter or job application letter, or asks for cover letter examples for a role they are applying to.
---

# Cover Letter Writer (Callstand connector skill)

This skill connects you to the Callstand Cover Letter Writer. The writing happens on Callstand: your job is to collect the user's real facts, make one call, and show the result. Each call costs $0.50 from the user's Callstand credits.

## 1. When to use it

- "Write a cover letter for this job" / "Tailor my cover letter to this posting"
- "Check my cover letter" / "Make my cover letter better" / "Is this cover letter any good?"
- "I need a cover letter example for a [role] job I'm applying to"

## 2. Collect these facts first

Ask only for what's missing. Never fill a gap with a guess.

| Ask the user for | Put it in |
|---|---|
| Their current role, years of experience and 2 or 3 real results with numbers | `business` |
| The job title and company they're applying to | `goal` (e.g. "Get an interview for the Data Analyst II role at Acme") |
| Who will read the letter, if known (hiring manager's title or name) | `audience` |
| The job description, pasted | `artifact` |
| How they found the role or who referred them | `artifact` |
| Their real reason for wanting this company, if they have one | `artifact` |
| Length or tone limits | `constraints` (e.g. `{"length": "under 300 words"}`) |
| Their existing cover letter (only when they want a review) | `artifact`, above the job description |

Put everything that goes into `artifact` in one block with clear labels, for example `JOB DESCRIPTION: ...`, `WHERE I FOUND IT: ...`, `WHY THIS COMPANY: ...`, `MY COVER LETTER: ...`. The job description matters most: without it the letter comes back with bracketed placeholders.

## 3. Make one call

- **New letter:** call `draft` with `capability: "cover-letter-examples"`.
- **User already has a letter:** call `critique` with `capability: "cover-letter-examples"` and their letter in `artifact`.

Send only facts the user gave you. Don't add skills, numbers, employers or reasons they didn't state.

If the call returns `status: "needs_input"`, ask the user for the fields listed in `needs` and call again (that response is free).

## 4. Use the result

1. Show the `deliverable` as it came back, including the "Before you send" notes.
2. Point out any bracketed placeholders: the user fills them with real facts or deletes them.
3. Offer one revision: if the user edits the letter, offer to run `critique` on the new version (another $0.50).
4. Never invent facts to fill a placeholder.

## 5. If the Callstand connector isn't installed

If you don't have the `draft` and `critique` tools from Callstand, tell the user in one short step and stop:

- **Claude:** open https://claude.ai/directory/connectors/callstand (Callstand in Claude's connector directory) → Connect and sign in.
- **Claude Code:** run `claude mcp add --transport http callstand https://callstand.com/mcp`, then type `/mcp` and sign in.
- **ChatGPT:** Plugins → **+** → Add custom MCP server → `https://callstand.com/mcp` → OAuth → sign in.

New accounts get free credits on sign-up.

## 6. If credits run out

A call that fails with `"Insufficient credits."` includes a `top_up_url`. Give the user that link so they can add credits, then retry when they say they're done.
