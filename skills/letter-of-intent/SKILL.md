---
name: letter-of-intent
description: Works out which letter of intent the user needs, then writes or reviews it from their real facts, by calling the Callstand Letter of Intent skill through the Callstand connector. Covers job letters of intent, grad school and scholarship letters, med school, law school and residency letters of intent or continued interest, and non-binding letters of intent to buy a small business or lease or buy commercial real estate. Use when the user asks to write, draft, check or fix a letter of intent, LOI, letter of continued interest or statement of intent.
---

# Letter of Intent (Callstand connector skill)

This skill connects you to the Callstand Letter of Intent skill. The writing happens on Callstand: your job is to collect the user's real facts, make one call, and show the result. Each call costs $0.50 from the user's Callstand credits.

## 1. When to use it

- "Write a letter of intent for this job" / "...for a company with no opening"
- "I need a letter of intent for my first-choice residency" / "...a letter of continued interest for the waitlist"
- "Write an LOI to buy this business" / "Draft a non-binding LOI for this lease"
- "Check my letter of intent before I send it"

## 2. Collect these facts first

Ask only for what's missing. Never fill a gap with a guess, and never invent a price, a score or a date.

| Ask the user for | Put it in |
|---|---|
| Who they are in one line (and, for a deal, what they're buying or leasing) | `business` |
| What the letter is for and who it goes to | `goal` |
| The recipient's name and title, if known | `audience` |
| The kind of letter: job, school, residency, waitlist, business purchase, lease, real estate | `artifact` |
| Whether they're committing ("you're my first choice, I will attend if admitted") | `artifact` |
| Career and school letters: their real background, specific reasons for this place, and any updates since they applied | `artifact` |
| Deal letters: the terms they want to propose (price, deposit, financing, due diligence, closing, contingencies, lease term and rent, exclusivity) and the country or state | `artifact` |
| Any instructions from the school, employer or program | `artifact` |
| Their draft (only when they want a review) | `artifact` |

Put everything that goes into `artifact` in one block with clear labels, for example `WHAT IT'S FOR: ...`, `WHY THIS PROGRAM: ...`, `UPDATES SINCE I APPLIED: ...`, `TERMS I WANT TO PROPOSE: ...`, `MY DRAFT: ...`.

## 3. Make one call

- **New letter:** call `draft` with `capability: "letter-of-intent"`.
- **User already has a draft:** call `critique` with `capability: "letter-of-intent"` and their draft in `artifact`.

Send only facts the user gave you. Don't add achievements, scores, prices, deposits, dates or legal terms they didn't state.

If the call returns `status: "needs_input"`, ask the user for the fields listed in `needs` and call again (that response is free).

## 4. Use the result

1. Show the `deliverable` as it came back, including the "fill in" and "before you send" lists.
2. Point out every bracketed slot: the user fills it with a real fact or deletes it.
3. For deal letters, repeat the deliverable's note that it's not legal advice and that a lawyer should review it before anyone signs.
4. Offer one revision: if the user edits the letter, offer to run `critique` on the new version (another $0.50).
5. Never invent facts or terms to fill a slot.

## 5. If the Callstand connector isn't installed

If you don't have the `draft` and `critique` tools from Callstand, tell the user in one short step and stop:

- **Claude:** open https://claude.ai/directory/connectors/callstand (Callstand in Claude's connector directory) → Connect and sign in.
- **Claude Code:** run `claude mcp add --transport http callstand https://callstand.com/mcp`, then type `/mcp` and sign in.
- **ChatGPT:** Plugins → **+** → Add custom MCP server → `https://callstand.com/mcp` → OAuth → sign in.

New accounts get free credits on sign-up.

## 6. If credits run out

A call that fails with `"Insufficient credits."` includes a `top_up_url`. Give the user that link so they can add credits, then retry when they say they're done.
