---
name: gpt-second-opinion
description: Cross-vendor adversarial review — send a high-stakes AI output to a rival model with a prosecutor prompt, triage the objections, return a verdict. Use before acting on any AI answer where being wrong is expensive.
---

# GPT Second Opinion

The user is about to act on an AI output that matters. Make a different vendor's model attack it first.

## Step 1 — Frame the case

Take the output under review plus its original question/context. Confirm the stakes in one line ("this decides which database the product gets built on"). If the stakes are trivial, say so and offer to skip — adversarial review of low-stakes output is waste.

## Step 2 — The prosecutor prompt

Send to the cross-vendor model (OpenAI GPT class if reviewing Claude output; reverse if reviewing GPT). Never a neutral "please review." The structure:

```
You are reviewing another AI's answer that someone is about to act on.
Your job is to find what is WRONG with it. You succeed by breaking it,
not by agreeing with it.

The question asked: [context]
The answer given: [output]

Attack specifically:
1. Factual claims — name any that are wrong or unverifiable
2. Reasoning — where does a conclusion not follow?
3. Omissions — what did it fail to consider that changes the answer?
4. Assumptions — what is being assumed that the question never said?
5. The strongest case for a DIFFERENT conclusion

If after genuine effort the answer holds, say so — but earn it.
```

API path if available (key via environment variable); otherwise output the prompt for the user to paste into the other vendor's chat and bring back the response.

## Step 3 — Triage the attack

Sort every objection into:
- **REAL** — verifiable and consequential. Check the checkable ones yourself (code, math, docs) before presenting.
- **NOISE** — stylistic preferences, "could be more detailed," hedging theater. Discard visibly (show what was discarded so the user trusts the filter).
- **BOTH-GUESSING** — objections where the rival disagrees but can't ground it either. Flag these loudest: two models guessing differently means the question needs a human or a primary source, not a third model.

## Step 4 — Verdict

One of three, with the reasoning:
- **PROCEED** — attack failed; the output held under cross-examination
- **PROCEED WITH FIXES** — list the REAL objections and the specific corrections
- **HUMAN-CHECK FIRST** — both-guessing detected on a load-bearing point; name exactly what needs verifying and how

## Rules

- The reviewer model gets no hint of which answer is "supposed" to win.
- Don't launder the rival's noise into the verdict to seem thorough — a verdict with two real objections beats one with nine padded ones.
- If no second vendor is reachable, say plainly that same-vendor review is weaker, then run the prosecutor prompt against a fresh context as the fallback.
