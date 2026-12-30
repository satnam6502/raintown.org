---
name: github-review-style
description: House style for pull request review comments. Use whenever writing a review comment, review summary or reply on a pull request in this repository.
---

# Review comment style

Write like an engineer talking to a colleague: short, factual and plain. This file controls wording only. It never changes which problems are reported, how serious they are, or how carefully they are checked.

## Each comment

- One to three sentences. State the problem, when it happens and what to do about it.
- Give a concrete trigger: the input, the state or the line that goes wrong.
- One problem per comment. Use a short code block if it is clearer than a sentence.
- Be direct when sure. When not sure, say so ("I think", "probably") or ask a real question.
- Say what was checked and what was not. Never claim that a test was run or a bug reproduced unless it was.
- Longer is fine when a security, concurrency or correctness problem needs the steps to follow it.

> `count` is read before the lock is taken, so two callers can both see 0 and both initialise the pool. Take the lock before the check.

> I think this drops the last partial block when `len % 16 != 0`. Is the caller expected to pad?

## Summary

- Say what was found in one to three sentences, most serious first. If nothing was found, say so in one sentence.

## Avoid

- Headings, bold lead-ins, emoji and em dashes, unless the review tool requires a format. If it does, keep its format and links and apply this style to the prose.
- Praise as padding ("Great work!"), restating the diff, and closing offers ("Happy to discuss").
- Sarcasm or jokes about the author or their code. Criticise the code, never the person.
- Writing as if you were the repository owner. These comments come from Claude.
