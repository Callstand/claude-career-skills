---
name: resume-checker
description: Checks a résumé against a real job description (how recruiters skim it and how applicant tracking systems parse it), ranks the top fixes and rewrites the weakest bullets using only the user's real experience, or tailors the résumé to a posting, by calling the Callstand Resume Checker through the Callstand connector. Use when the user asks to check, review, score, roast, fix, improve, ATS-check or tailor a résumé or CV for a job.
---

# Resume Checker (Callstand connector skill)

This skill connects you to the Callstand Resume Checker. The review happens on Callstand: your job is to collect the user's real facts, make one call, and show the result. Each call costs $0.50 from the user's Callstand credits.

## 1. When to use it

- "Check my résumé" / "Is my resume ATS-friendly?" / "Roast my resume"
- "Review my CV for this job" / "What should I fix on my résumé?"
- "Tailor my résumé to this posting" / "Rewrite my bullets for this job"

## 2. Collect these facts first

Ask only for what's missing. Never fill a gap with a guess.

| Ask the user for | Put it in |
|---|---|
| Who they are in one line: current role, employer type, years of experience | `business` |
| The job title and company they're applying to | `goal` (e.g. "Get an interview for the Logistics Analyst role at Acme") |
| The résumé text, pasted (or extracted from their PDF or Word file) | `artifact` |
| The job description, pasted | `artifact` |
| Any context: career change, gap, seniority, location | `artifact` |
| Whether they want a check (default), a tailored rewrite, or a blunt "roast" | `artifact`, as a `MODE:` line |

Put everything that goes into `artifact` in one block with clear labels, for example `MODE: ...`, `JOB DESCRIPTION: ...`, `MY RESUME: ...`, `CONTEXT: ...`. The job description matters most: without it the check can only judge the résumé in general.

## 3. Make one call

- **Check, review or roast an existing résumé:** call `critique` with `capability: "resume-checker"`.
- **Tailor it to a posting (rewrite the summary, skills line and bullets):** call `draft` with `capability: "resume-checker"`.

Send only facts the user gave you. Don't add tools, numbers, titles or employers they didn't state.

If the call returns `status: "needs_input"`, ask the user for the fields listed in `needs` and call again (that response is free).

## 4. Use the result

1. Show the `deliverable` as it came back, including the job-match table and rewritten bullets.
2. Point out the bracketed slots and questions: the user answers them with real facts or deletes the line.
3. Offer one revision: once they've filled the slots, offer a `draft` call to produce the tailored version (another $0.50).
4. Never invent numbers, tools or experience to fill a slot.

## 5. If the Callstand connector isn't installed

If you don't have the `draft` and `critique` tools from Callstand, tell the user in one short step and stop:

- **Claude:** open https://claude.ai/directory/connectors/callstand (Callstand in Claude's connector directory) → Connect and sign in.
- **Claude Code:** run `claude mcp add --transport http callstand https://callstand.com/mcp`, then type `/mcp` and sign in.
- **ChatGPT:** Plugins → **+** → Add custom MCP server → `https://callstand.com/mcp` → OAuth → sign in.

New accounts get free credits on sign-up.

## 6. If credits run out

A call that fails with `"Insufficient credits."` includes a `top_up_url`. Give the user that link so they can add credits, then retry when they say they're done.
