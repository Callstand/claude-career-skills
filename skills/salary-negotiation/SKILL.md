---
name: salary-negotiation
description: Plans a salary negotiation and writes what to say or send (the reply to a job offer, a counter offer email, a raise request, answers to "what are your salary expectations?" and replies to pushback) from the user's real numbers, or reviews a negotiation email or script they already wrote, by calling the Callstand Salary Negotiation skill through the Callstand connector. Use when the user asks how to negotiate salary, counter an offer, ask for a raise, answer salary expectations, or check a negotiation email.
---

# Salary Negotiation (Callstand connector skill)

This skill connects you to the Callstand Salary Negotiation skill. The plan and the wording come from Callstand: your job is to collect the user's real numbers, make one call, and show the result. Each call costs $0.50 from the user's Callstand credits.

## 1. When to use it

- "I got an offer. How do I counter?" / "Write my counter offer email"
- "How do I ask for a raise?" / "Help me prepare for my comp review"
- "What do I say when the recruiter asks my salary expectations?"
- "Check my negotiation email before I send it"

## 2. Collect these facts first

Ask only for what's missing. Never fill a gap with a guess, and never suggest a competing offer they don't have.

| Ask the user for | Put it in |
|---|---|
| Who they are: role, years of experience, current employer type, location | `business` |
| What they want out of this (e.g. "Counter the Senior Designer offer from Acme", "Get a raise at my review") | `goal` |
| The situation: before an offer, offer in hand, counter to a counter, raise, retention | `artifact` |
| The offer details: base, bonus, equity, benefits, start date, deadline | `artifact` |
| Their numbers: target, walk-away, current pay (only if they choose to share it) | `artifact` |
| Market data they found, with the source | `artifact` |
| Any real competing offer or interview process | `artifact` |
| What else matters: start date, remote days, title, learning budget, relocation | `artifact` |
| For a raise: their real results this year | `artifact` |
| Their draft email or script (only when they want a review) | `artifact` |

Put everything that goes into `artifact` in one block with clear labels, for example `SITUATION: ...`, `THE OFFER: ...`, `MY NUMBERS: ...`, `OTHER OFFERS: ...`, `MY DRAFT EMAIL: ...`.

## 3. Make one call

- **Plan plus words to use (email, call script, pushback replies):** call `draft` with `capability: "salary-negotiation"`.
- **User already has an email or script:** call `critique` with `capability: "salary-negotiation"` and their draft in `artifact`.

Send only facts the user gave you. Don't add market data, offers, achievements or numbers they didn't state.

If the call returns `status: "needs_input"`, ask the user for the fields listed in `needs` and call again (that response is free).

## 4. Use the result

1. Show the `deliverable` as it came back, including the numbers table, the script and the "before you send" checklist.
2. Remind the user to keep their walk-away number private and to fill any bracketed slots with real facts.
3. Offer one revision: if they edit the email, offer to run `critique` on the new version (another $0.50).
4. Never invent offers, market data or results to strengthen the case.

## 5. If the Callstand connector isn't installed

If you don't have the `draft` and `critique` tools from Callstand, tell the user in one short step and stop:

- **Claude:** open https://claude.ai/directory/connectors/callstand (Callstand in Claude's connector directory) → Connect and sign in.
- **Claude Code:** run `claude mcp add --transport http callstand https://callstand.com/mcp`, then type `/mcp` and sign in.
- **ChatGPT:** Plugins → **+** → Add custom MCP server → `https://callstand.com/mcp` → OAuth → sign in.

New accounts get free credits on sign-up.

## 6. If credits run out

A call that fails with `"Insufficient credits."` includes a `top_up_url`. Give the user that link so they can add credits, then retry when they say they're done.
