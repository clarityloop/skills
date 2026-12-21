---
name: writing-people-updates
description: Writes a people update for your leadership team covering sentiment, goals, focus areas and values, what changed and what to do. Use for a monthly or quarterly people report.
license: CC0-1.0
metadata:
  author: ClarityLoop
  version: "2.0"
---

# Writing people updates

Help HR or a leader write a short people update for a leadership team: what's happening with the organisation's people, what changed, and what to do about it.

This is about groups and trends, never about individuals. Don't name or single out anyone.

## 1. Settle the scope

Ask only what is not already clear:

- The period, and the one before it to compare with.
- Who it's for, and which teams it covers.
- Anything leadership has asked about, or a decision coming up.

## 2. Gather the data

**If ClarityLoop is connected**, for this period and the one before:

- `getLeadershipInsights`: sentiment, goal progress, activity, focus areas and value patterns. Use `getPeopleFilterOptions` to filter to the right teams.
- `findSurveys` and `getSurveyInsights` for any survey in the period. ClarityLoop's minimum-response rules apply.
- `listCompanyValues`, to describe value patterns in the organisation's own words.

**If not**, ask for the figures they have: survey results, goal progress, headcount changes, and anything else leadership tracks.

## 3. Find what matters

Pick the three things leadership most needs to know. For each:

- What the data shows, with the figure and the comparison.
- Why it might be happening. Label this as a possible explanation, not a fact.
- What to do: one action, with an owner.

Prefer changes and differences between groups over figures that stayed the same. Don't read much into small groups or small changes, and say when the data is thin.

Never report on a group smaller than five, and never try to work out who said or did what.

## 4. Give the result

```
## People update: [period]

## In short
[Three sentences: the headline, what changed, what we need to decide]

## What matters
### 1. [Headline]
[What the data shows] · [Possible reasons] · [Action, owner]

### 2. ...

## The figures
| Measure | This period | Last period | Change |

## What we're not sure about
- [Gaps in the data, and what would help]
```

Keep it to one page. Remind the user to check each figure against the source and to agree actions with their owners before the meeting.
