---
name: preparing-one-to-ones
description: Prepares a focused 1:1 agenda from open actions, recent feedback, goal progress and work since the last one. Use before a 1:1 with your manager or someone you manage.
license: CC0-1.0
metadata:
  author: ClarityLoop
  version: "2.0"
---

# Preparing one-to-ones

Help the user walk into a 1:1 prepared: a short agenda built from what's actually happened since the last one.

Use this for 1:1s between a manager and someone they manage, from either side.

## 1. Settle the scope

Ask only what is not already clear:

- Who the 1:1 is with, and whether the user is the manager or the person being managed.
- Anything they already want to raise.

**If ClarityLoop is connected:**

- `getCurrentUser`, then `getDirectReports` or `searchPeople` to find the other person.
- `findMeetings` with them as `otherAttendeeUserId`, over the past month and the next week, to find the last 1:1 and the next one.

## 2. Gather what's happened since the last 1:1

**If ClarityLoop is connected:**

- `getMeetingDetails` for the last 1:1: open actions, and notes worth following up.
- `findGoals`, then `getGoalDetails`: progress since then, and anything stuck.
- `findReceivedFeedback` since then, for the person being managed.
- `getGrowthSignals`, for a growth topic.
- `getWorkHistory` since then: what they've been working on.

**If not**, ask for the notes or actions from last time, current goals, and anything notable since.

## 3. Build the agenda

Three to five items, in this order:

1. **Open actions** from last time, if any.
2. **What matters most now:** a stuck goal, a decision, a deadline.
3. **Something to recognise:** specific work or feedback since last time.
4. **One growth topic**, linked to a growth opportunity or goal.
5. **Their item.** If the user is the manager, leave room for the other person's topics.

For each item: one line on what to discuss and one question to open it. Add the link to the evidence when there is one.

If the user is the person being managed, help them frame anything they need: support, a decision, feedback or a career question.

Don't put performance concerns that haven't been raised before on an agenda the other person can see. Suggest raising them in conversation, and `preparing-difficult-conversations` if it's serious.

## 4. Give the result

```
## 1:1 with [name], [date]
1. [Item]: [question to open it]
...

## Worth knowing beforehand
- [Up to three lines of context, with links]
```

**If ClarityLoop is connected**, offer to add the items to the next 1:1 with `addMeetingAgendaItem`, each with its link. If there's no 1:1 booked and the user is the manager, offer to book one with `scheduleMeeting`. Do either only if they say yes, and remember the agenda is visible to both people.
