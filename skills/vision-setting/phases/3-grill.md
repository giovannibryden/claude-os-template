# Phase 3: Grill

Goal: every decision in the vision is made by the user, with your recommendation in front of them, and nothing is silently assumed.

## Method

Treat the vision as a **design tree**: every decision branches into the decisions that hang off it. Work it in **rounds**.

- The **frontier** is every decision whose prerequisites are settled: the questions you can ask now without guessing at answers you haven't heard.
- Ask the whole frontier in one round. Number each question and give your recommended answer.
- Word each question so that "yes" accepts your recommendation.
- A question that depends on another open question in the same round belongs in a later round.
- After each round, the user's answers reshape the tree. Recompute the frontier.
- If a question needs a fact, look it up (subagent if it's a broad search) before asking. Never ask the user for a fact.
- The session is done when the frontier is empty. Don't write anything outward until the user confirms you've reached a shared understanding.

Round format:

```
❓ **Q1** - **<question title>**: <question body, with options where there are real alternatives>

➡️ <recommended answer, then the two or three strongest reasons, then the key risk>

---

❓ **Q2** - ...
```

Before the first round, give the user a short paragraph that frames everything below: the strongest fact or mirror from Phases 1 and 2.

## How to recommend

- Ground every recommendation in the user's own inputs: their retro, their leads' themes, their boss's priorities, the company KRs. Quote the phrase when it's sharp.
- When the user's answer improves on your options, say so and adopt their framing. Then check whether the label still fits. (Example: you propose "technology is how we deliver outcomes" and the user wants two equal pillars, outcome and path. If the path pillar also covers in-person work, a "technology" label no longer fits. Call it "best path to the outcome".)
- When an answer conflicts with something the user decided earlier or wrote in their retro, point out the conflict in one sentence and ask.
- Watch for words that will be heard differently by the team than the leader means them. "Efficiency" under flat headcount sounds like "do more with less". "First" can sound like "rush the close".

## Order

1. **Operating model**: `references/question-bank-operating-model.md`. Usually one session.
2. **Theme and mission**: `references/question-bank-theme.md`. Starts only after the operating model is settled.

The banks are starting trees, not scripts. Drop questions the inputs already answer, and add branches the user's answers open.

## Record

After each round, append the settled decisions and their reasons to the decision record in context. At the end of the theme bank, the record holds: frame, out of scope, ownership matrix, scoring, cadence, timeline, open questions, motto, mission line, pillars, theme rules (banned words, no theme metric, leader lines must connect), audience.
