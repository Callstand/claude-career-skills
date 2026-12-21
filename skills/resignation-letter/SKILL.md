---
name: resignation-letter
description: Writes a short, clean resignation letter or two weeks' notice email plus the script for telling the manager first, or fixes a resignation letter the user already drafted, by calling the Callstand Resignation Letter Writer through the Callstand connector. Use when the user is quitting a job and asks for a resignation letter, a two weeks' notice email, what to say to their manager, or a review of their draft.
---

# Resignation Letter Writer (Callstand connector skill)

This skill connects you to the Callstand Resignation Letter Writer. The writing happens on Callstand: your job is to collect the user's real facts, make one call, and show the result. Each call costs $0.50 from the user's Callstand credits.

## 1. When to use it

- "Write my resignation letter" / "I need a two weeks' notice email"
- "How do I tell my manager I'm quitting?"
- "Check my resignation letter" / "Is this too harsh?"

## 2. Collect these facts first

Ask only for what's missing. Never fill a gap with a guess.

| Ask the user for | Put it in |
|---|---|
| Their name, role and company in one line | `business` |
| What they want (e.g. "Resign on good terms with two weeks' notice") | `goal` |
| Role, company and manager's name | `artifact` |
| The day they'll tell their manager | `artifact` |
| Their last working day, or the notice period their contract requires | `artifact` |
| What transition help they're willing to offer, if any | `artifact` |
| The relationship with the manager: good, neutral or strained | `artifact` |
| The reason they're leaving (context only, it stays out of the letter) | `artifact` |
| Their draft (only when they want a review) | `artifact` |

Put everything that goes into `artifact` in one block with clear labels, for example `ROLE: ...`, `MANAGER: ...`, `TELLING MY MANAGER ON: ...`, `LAST DAY: ...`, `RELATIONSHIP: ...`, `MY DRAFT: ...`. Exact dates matter: the skill checks the notice period against them.

## 3. Make one call

- **New letter:** call `draft` with `capability: "resignation-letter"`.
- **User already has a draft:** call `critique` with `capability: "resignation-letter"` and their draft in `artifact`.

Send only facts the user gave you. Don't add dates, promises or reasons they didn't state.

If the call returns `status: "needs_input"`, ask the user for the fields listed in `needs` and call again (that response is free).

## 4. Use the result

1. Show the `deliverable` as it came back: the "say this first" script, the letter, the checklist and the not-legal-advice line.
2. Point out any bracketed or optional slots for the user to fill or delete.
3. Offer one revision: if the user edits the letter, offer to run `critique` on the new version (another $0.50).
4. Never invent dates, commitments or details.

## 5. If the Callstand connector isn't installed

If you don't have the `draft` and `critique` tools from Callstand, tell the user in one short step and stop:

- **Claude:** open https://claude.ai/directory/connectors/callstand (Callstand in Claude's connector directory) → Connect and sign in.
- **Claude Code:** run `claude mcp add --transport http callstand https://callstand.com/mcp`, then type `/mcp` and sign in.
- **ChatGPT:** Plugins → **+** → Add custom MCP server → `https://callstand.com/mcp` → OAuth → sign in.

New accounts get free credits on sign-up.

## 6. If credits run out

A call that fails with `"Insufficient credits."` includes a `top_up_url`. Give the user that link so they can add credits, then retry when they say they're done.
