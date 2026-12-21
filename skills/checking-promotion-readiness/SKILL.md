---
name: checking-promotion-readiness
description: Compares your evidence with your next level's expectations, showing where you're ready, the gaps and what to do next. Use when you're thinking about promotion or your next step.
license: CC0-1.0
metadata:
  author: ClarityLoop
  version: "2.0"
---

# Checking promotion readiness

Help the user see honestly how their work compares with the expectations of the next level: where they already meet them, where the gaps are, and what to do about the gaps.

Use this for the user's own career. A manager can use it with a report's consent to prepare a growth conversation.

This is a guide, not a decision. Never say whether they will be promoted, or when. That belongs to their organisation's process.

## 1. Settle the scope

Ask only what is not already clear:

- Their current role and level, and the level they're aiming for.
- The period to look at. If they don't say, use the last 12 months.

**If ClarityLoop is connected:**

- `getCurrentUser` gives their level.
- `getCareerFramework` shows the track and the next level. Confirm the target level with them.
- `getLevelDetails` for both levels: responsibilities, competencies, skills and behaviours.

**If not**, ask them to paste the expectations for their current and next level, from their career framework or job descriptions. If they have none, say that a fair check needs written expectations, and offer to work from a typical description of the role, clearly labelled as general.

## 2. Gather the evidence

**If ClarityLoop is connected**, for the period:

- `getGrowthSignals`: strengths and growth opportunities.
- `findReceivedFeedback`, then `getFeedbackDetails` for examples.
- `findGoals`, then `getGoalDetails` for outcomes.
- `getWorkHistory` for projects and their scope.

**If not**, ask for examples of their work at the scope of the next level, feedback they've had, and goals they've delivered.

## 3. Compare, expectation by expectation

Focus on what changes between the two levels, not everything at the next level. For each change, decide:

- **Shows it:** two or more examples from different sources or times.
- **Partly:** one example, or examples at a smaller scope than the level expects.
- **Not yet:** no examples.

Be honest. Saying someone is ready when the evidence is thin doesn't help them.

## 4. Turn the gaps into a plan

For the two or three most important gaps:

- A specific opportunity to show it in the next three months (a project, a responsibility, a stretch).
- Who could see it and give feedback.
- How they'd know it's done.

## 5. Give the result

```
## Summary
[Two or three sentences: where they stand against the next level]

## Against the next level
| Expectation | Where you are | Evidence |

## What to work on
1. [Gap]: [opportunity], [who could give feedback], [how you'll know]

## Questions to take to your manager
- [Two or three]
```

**If ClarityLoop is connected**, offer two things, and do them only if they say yes:

- Create a growth goal for the main gap with `createGoal` and `addGoalItem`, linked to the next level with `linkToGoal`.
- Draft feedback requests with `requestFeedback` to people who could see the evidence they're missing. Show each request before sending.
