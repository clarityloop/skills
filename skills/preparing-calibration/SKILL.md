---
name: preparing-calibration
description: Prepares a calibration or promotion meeting with an evidence summary per person and flags where ratings and evidence disagree. Use before a calibration or promotion panel.
license: CC0-1.0
metadata:
  author: ClarityLoop
  version: "2.0"
---

# Preparing calibration

Help HR or a group of managers prepare a calibration or promotion meeting: one short evidence summary per person, and flags where a proposed rating or outcome isn't backed by evidence, or where patterns look uneven.

This supports people's decisions. Never decide or recommend a rating, promotion, pay or other outcome, and never change anything in the review.

## 1. Settle the scope

Ask only what is not already clear:

- Which review or promotion round, and which people or teams.
- The rating scale or promotion criteria, and any guidance on how ratings should be spread.
- Who will see the output. It contains personal data: keep it to people who need it.

**If ClarityLoop is connected:**

- `findReviews` lists reviews and their runs. Confirm the run.
- `getReviewResults` for that run: progress, proposed ratings, calibration status and decisions so far, for the people the user can access. Use `getPeopleFilterOptions` to filter by department, role or level.

**If not**, ask for an export with one row per person: name or initials, team, level, manager, proposed rating or outcome, and a short justification.

## 2. Gather each person's evidence

**If ClarityLoop is connected**, for each person:

- `getReviewResponses` for the run: self-review, manager review and any peer answers.
- `getGrowthSignals` and `getLevelDetails`: strengths, growth opportunities and what their level expects.
- `findGoals`: delivery against goals.

Keep it to what the meeting needs. Don't pull everything for everyone.

## 3. Summarise each person

One short block per person:

- Proposed rating or outcome.
- Two or three strongest pieces of evidence.
- One or two concerns or growth areas, with evidence.
- How well the evidence supports the proposal: **strong**, **mixed** or **thin**.

## 4. Flag what the meeting should discuss

Flag a person when:

- The proposal and the evidence point different ways.
- Evidence is thin, from one source, or mostly from the last two months.
- Self, manager and peer views differ a lot.
- The justification uses vague or personality-based words, or wording that could reflect bias.

Then look at the group, in aggregate only:

- How ratings are spread by team, manager, level and working pattern (such as part-time), compared with the guidance.
- Managers whose ratings are much higher or lower than everyone else's.

Look at protected characteristics such as gender or ethnicity only if HR provides that data and asks, only in groups of five or more, and never person by person.

## 5. Give the result

```
## Summary
[Progress, how many people, and the main things to discuss]

## People to discuss
| Person | Proposed | Evidence | Why it's flagged |

## Patterns
- [Spread by team, manager, level, working pattern]

## Everyone else
[One block per person, as in step 3]

## Questions for the meeting
- ...
```

Remind the user that the meeting decides, that every flag is a question rather than a conclusion, and that the document holds personal data.
