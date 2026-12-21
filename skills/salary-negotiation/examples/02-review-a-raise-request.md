# Example 2: Reviewing a raise request email

A real `critique` call made through the Callstand connector on 2026-12-21. The person and companies are fictional.

## What the user gave

- **business:** Raj Patel, senior backend engineer at Fennick Logistics (shipping software) for 3 years.
- **goal:** Get a raise at my annual review next week.
- **artifact:**

```text
SITUATION: asking for a raise at my current job; review meeting with my manager Alicia next Thursday. Current base $148,000. I'd like $165,000.

WHAT I DID THIS YEAR: led the rewrite of the rate-quote service (p95 latency from 2.1s to 380ms); mentored 2 junior engineers who both got promoted; was on call for the Black Friday peak with zero outages.

MY DRAFT EMAIL:
Subject: Salary

Hi Alicia,

I wanted to bring up my salary before our review. I've been working really hard this year and I feel like I deserve more. Rent in the city has gone up a lot and inflation has made things tough. I've also heard that other people on the team make more than me. I think $165k would be fair. Let me know if that's possible, otherwise I might have to start looking at other options.

Thanks,
Raj
```

## What came back

## Verdict

**As written, this email would hurt more than help.** The results that make your case (a 5x latency cut, two promotions you mentored, a clean Black Friday) aren't in it. Instead it rests on personal costs, office hearsay and a vague threat. Alicia would probably forward it to HR as a flight risk with weak reasons rather than as a strong case she can champion. The fix is to keep the same $165k goal and build the email around what you delivered.

## Fixes ranked by impact

**1. Remove the threat.**
> "Let me know if that's possible, otherwise I might have to start looking at other options."

This is an ultimatum, and since you don't mention a real competing process, it's a bluff. It puts Alicia on the defensive and can damage trust even if you get the raise. If you later have a real offer, you can raise it factually. For now, close collaboratively:
> "I'd love to talk it through on Thursday and hear what's possible."

**2. Replace personal reasons with results.**
> "I've been working really hard this year and I feel like I deserve more. Rent in the city has gone up a lot and inflation has made things tough."

Effort and living costs are real, but they aren't reasons the company pays more. Alicia needs arguments she can repeat to whoever approves the budget. You already have strong ones:
> "This year I led the rate-quote service rewrite, which took p95 latency from 2.1s to 380ms; mentored two junior engineers who were both promoted; and covered on-call through the Black Friday peak with zero outages."

If you know the business impact of the latency work (conversion, customer complaints, infra cost), add it. Don't estimate it if you don't know it.

**3. Drop the hearsay about colleagues' pay.**
> "I've also heard that other people on the team make more than me."

This puts Alicia in an awkward spot, can't be verified, and implicates teammates. If pay equity is a real concern, base it on external data:
> "Based on [market range for senior backend engineers in your city, source], $[opening ask] is in line with the market for this level and scope."

Good sources include pay ranges in job postings for similar roles (many states now require them), salary sites with verified data, and peers at other companies.

**4. Make the number a confident ask, not a yes/no question.**
> "I think $165k would be fair. Let me know if that's possible"

"Let me know if that's possible" makes it easy to say no. State one specific figure tied to your criteria. Also consider opening slightly above $165,000 if your market research supports it, so there's room to land on your target. $165k is about an 11.5% increase on $148,000. That's a meaningful jump, so the case needs to be solid. Decide your walk-away privately and never put it in writing.

**5. Fix the subject line and framing.**
> "Subject: Salary" / "I wanted to bring up my salary before our review."

Sending this before Thursday is a good idea, because it gives Alicia time to check budget and bands instead of reacting on the spot. Frame it as preparation for the review, not a complaint.

**6. Add a fallback in case base is capped.**
Raises often hit band or budget limits. Name the alternatives up front: a promotion or title path (e.g., toward staff engineer, if that exists at Fennick), equity or a bonus, or a guaranteed compensation review in six months. That way, "we can't do $165k base" leads to a discussion of other options rather than ending the conversation.

## Revised version

**Subject:** Compensation discussion for Thursday's review

Hi Alicia,

Ahead of our review on Thursday, I wanted to share what I'd like to discuss so you have time to prepare.

I've really enjoyed this year and I'm excited about what's next on the team. Some highlights:
- Led the rate-quote service rewrite, bringing p95 latency from 2.1s to 380ms
- Mentored two junior engineers, both of whom were promoted
- Covered on-call through the Black Friday peak with zero outages

Given that scope and the market for senior backend engineers ([market range, source]), I'd like to propose a base salary of $[opening ask]. If there are constraints on base this cycle, I'm open to discussing other options, such as [title/level progression, equity, bonus, or a compensation check-in in six months].

Looking forward to talking it through on Thursday.

Thanks,
Raj

**Before you send:** fill in the market range and its source; choose your opening number (at or a little above $165,000, as your data supports); pick which fallback levers you actually want; and set your private walk-away. In the meeting, say the number out loud, and afterwards send a short recap email of whatever you agreed.
