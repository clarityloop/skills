---
name: drafting-manager-reviews
description: Drafts a fair review for someone you manage, answering each review question from evidence across the period. Use when manager reviews are due for one or more of your reports.
license: CC0-1.0
metadata:
  author: ClarityLoop
  version: "2.0"
---

# Drafting manager reviews

Help a manager draft a fair, specific review for someone who reports to them, answering the review's actual questions from evidence across the whole period.

Use this for manager reviews. For your own review, use `writing-self-reviews`. For a colleague's review, use `answering-feedback-requests`.

The manager decides every rating, outcome and word that is submitted. Never suggest a rating, pay, promotion or probation outcome, and never submit anything.

## 1. Settle the scope

Ask only what is not already clear:

- Who the review is for (one person at a time; offer to do the next one after).
- The review period.
- The review questions, with word limits and any rating scale.

If ClarityLoop is connected:

- `getDirectReports` lists their reports. `searchPeople` finds anyone else they can access.
- `findReviewRunsForPerson` finds the person's current review. `findReviews` returns its stages; use the manager stage's questions and guidance.
- Confirm which review it is before going further.

## 2. Gather the evidence

Cover the whole period.

**If ClarityLoop is connected**, for the period:

- `getReviewResponses` for the same review run: the person's submitted self-review, and any peer answers the manager can see.
- `findReceivedFeedback`, then `getFeedbackDetails` for feedback with concrete examples.
- `getGrowthSignals`: recurring strengths and growth opportunities.
- `findGoals`, then `getGoalDetails`: outcomes and key results.
- `findMeetings` with the person as `otherAttendeeUserId`, then `getMeetingDetails`: 1:1 notes and actions.
- `getLevelDetails` with their level: what is expected at it.
- `getWorkHistory`: projects and links. This shows involvement, not ownership or impact.

Tell the manager what you found, one line per source, and which months it covers.

**If ClarityLoop is not connected**, ask the manager to paste their notes, the person's self-review if they have it, and any peer feedback. Suggest one example per line, with the month, using initials.

Leave out anything about health, pregnancy, disability, family, religion, sexuality or similar, and say so. If it seems relevant to performance, suggest they talk to HR rather than include it.

## 3. Check before drafting

Look for:

- Months with no evidence, or most of it from the last two months.
- Concerns that rest on one source, or that the person may never have heard before.
- Praise or concerns with no example behind them.
- Places where the self-review and the evidence disagree.

Ask up to three questions, then wait for the answers.

## 4. Build the evidence table

| When | What happened | Source | What it shows |

Every point in the review must come from a row in this table.

## 5. Answer each question

- Write as the manager, to the person: direct, warm and specific.
- Two or three strengths and one or two areas to grow, each with an example and its impact.
- A concrete next step for each area to grow, and the support the manager will give.
- Where the self-review and the manager's view differ, say so plainly and kindly.
- Keep to word limits. For rating questions, set out the evidence that relates to the scale; leave the choice to the manager.
- Describe behaviour and impact, never personality, motives, health or personal life.
- Never invent examples, numbers or quotes. Never compare them with named colleagues. Keep anonymous feedback anonymous.

## 6. Check the draft

List and fix:

- Vague words ("great", "needs to improve") without an example.
- Absolutes ("always", "never").
- Personality words ("abrasive", "not a team player") instead of behaviour.
- Wording that could reflect bias about age, gender, ethnicity, disability, parenthood or working pattern, such as "energetic", "emotional" or "less committed since going part-time".
- A review built mostly on recent months.

## 7. Give the result

```
## [Question 1]
[Answer]

## [Question 2]
[Answer]

## Evidence used
| When | What happened | Source | What it shows |

## Where you and their self-review differ
[One line each, or "None"]

## Before you submit
- [Up to three things to check, ask or add]
```

Remind the manager to read it as themselves, rewrite anything that doesn't sound like them, and check every statement against what they know. They submit it in their review tool.
