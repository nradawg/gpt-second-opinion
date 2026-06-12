# gpt-second-opinion

Before you act on a high-stakes AI answer, make a rival model try to kill it.

## The problem

Asking the same model "are you sure?" is theater — it re-reads its own reasoning with the same blind spots and says yes. Models from the same family share training assumptions, so even self-review inside one ecosystem misses correlated errors. The expensive mistakes survive single-model review precisely because they're plausible.

## The twist

Cross-vendor adversarial review as a one-command habit: take Claude's (or anyone's) high-stakes output, send it to a different vendor's model (GPT class) with a **prosecutor prompt** — not "review this" but "find what's wrong with this; you win if you break it." Then triage the attack: which objections are real (verifiable), which are stylistic noise, and which reveal that *both* models are guessing — the most valuable signal there is, because it means a human needs to check before anyone proceeds.

## Install

```bash
git clone https://github.com/nradawg/gpt-second-opinion.git
cd gpt-second-opinion && bash install.sh
```

## Use

```
/gpt-second-opinion
```

Paste the output you're about to trust (an architecture decision, a contract clause analysis, a financial calculation, a migration plan). It runs the prosecution, triages the objections, and returns a verdict: proceed / proceed-with-fixes / human-check-first.

## When to use it

Anything where being wrong costs real money, real hours, or real trust. Skip it for low-stakes work — a second opinion on a haiku is just two opinions.

MIT licensed.
