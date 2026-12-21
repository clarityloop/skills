---
name: writing-self-reviews
description: Writes your self-review from evidence across the whole period, answering each review question in your voice. Use when a self-review, self-assessment or annual review is due.
license: CC0-1.0
metadata:
  author: ClarityLoop
  version: "2.0"
---

# Writing self-reviews

Help the user write their own performance review: specific, balanced and backed by evidence from the whole period, in their own voice.

Use this for their own self-review, self-assessment or annual review. To review someone else, use `drafting-manager-reviews` or `answering-feedback-requests` instead.

The user decides what to submit and any rating they give themselves. Never submit anything for them.

## 1. Settle the scope

Ask only what is not already clear, in one message:

- The review period. If they don't say, use the time since their last review.
- The review questions, with any word limits or rating scale.
- Their role and level.

If ClarityLoop is connected:

- `getCurrentUser` gives their ID, title and level.
- `findReviewRunsForPerson` with their own ID finds the current review. `findReviews` returns its stages; use the self-review stage's questions and guidance.
- Confirm which review it is before going further.

If the period is longer than two years, ask them to narrow it.

## 2. Gather the evidence

Cover the whole period, not just the last few weeks.

**If ClarityLoop is connected**, for the period:

- `getGrowthSignals`: recurring strengths and growth opportunities. Use them to orient the review, not as the evidence itself.
- `findReceivedFeedback`, then `getFeedbackDetails` for feedback that gives a concrete example.
- `findGoals`, then `getGoalDetails` for outcomes, key results and changes of direction.
- `getLevelDetails` with their level: what is expected, as a lens for the evidence. Don't turn it into a checklist.
- `getWorkHistory`: projects and links from their work tools. This shows involvement, not ownership or impact; use other evidence for those.
- Ask before using their personal notes (`searchNotes`) or 1:1 notes (`findMeetings`, `getMeetingDetails`).

Then tell them what you found, in one line per source, and which months it covers.

**If ClarityLoop is not connected**, ask them to paste what they have: goals and how they went, feedback they received, their notes, and work they're proud of. Suggest one example per line, with the month.

Leave out anything about health, pregnancy, disability, family, religion or similar. Tell the user it was left out.

## 3. Check before drafting

Look for:

- Months or quarters with no evidence.
- Most of the evidence coming from the last two months.
- Nothing about what was hard or didn't go well. A review with an honest growth area is more credible.
- Claims that rest on a single source.

Ask up to three questions to fill the gaps, then wait for the answers.

## 4. Find the themes

Group the evidence into three or four themes, not a list of activity. For each theme, answer:

**What did I contribute? → Why did it matter? → What shows it?**

- When the same work appears in several sources, make it one theme.
- Separate what they did from what their team achieved.
- Keep a source and date for every piece of evidence, with its link when there is one.

## 5. Answer each question

- First person, plain and confident. Not modest, not boastful.
- If they've shared earlier reviews or writing, match their voice.
- Lead with the outcome, then their part in it, then the evidence.
- Use numbers only when the evidence has them.
- Include one honest growth area and what they are doing about it.
- Keep to word limits.
- For a rating question, set out the evidence that relates to the scale and let them choose. Don't pick the rating.
- Quote feedback only briefly. Name the sender only if they are visible and not anonymous.
- Never invent examples, numbers or quotes. Never compare them with named colleagues.

## 6. Check the draft

Before showing it, fix:

- Vague praise ("great", "strong") without an example.
- Absolutes ("always", "never").
- Underselling ("helped with" when they led it).
- Team results claimed as their own.
- Any statement you can't trace to the evidence.

## 7. Give the result

Use this format:

```
## [Question 1]
[Answer]

## [Question 2]
[Answer]

## Evidence used
| When | What happened | Source |

## Before you submit
- [Up to three things to check or add]
```

End by reminding them to read it as themselves, change anything that doesn't sound like them, and submit it in their review tool.

If ClarityLoop is connected, offer to save the draft as a personal note with `saveNote`. Save it only if they say yes.
