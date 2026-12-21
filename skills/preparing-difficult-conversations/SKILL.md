---
name: preparing-difficult-conversations
description: Helps a manager prepare a difficult conversation about performance or behaviour, with the facts, what to say and how to open. Use before raising a concern with someone you manage.
license: CC0-1.0
metadata:
  author: ClarityLoop
  version: "2.0"
---

# Preparing difficult conversations

Help a manager prepare a conversation about a concern with someone they manage, such as missed expectations, quality, reliability or behaviour: fair, specific and kind, and focused on what happens next.

This prepares the manager. It is not legal or HR advice. Recommend involving HR before the conversation when:

- It could lead to a formal process: a warning, a performance improvement plan, or a probation or disciplinary outcome.
- It involves possible harassment, discrimination, misconduct, or a complaint about someone else.
- The person has mentioned health, disability, pregnancy, caring responsibilities or a personal crisis. These may change what is fair and what the law requires.

## 1. Understand the concern

Ask, only if not already clear:

- What the concern is, in a sentence.
- What the expectation was, and whether the person knew it.
- Whether this has been raised before, and what happened.
- What good would look like a month from now.

## 2. Gather the facts

**If ClarityLoop is connected**, for the last three to six months:

- `findMeetings` and `getMeetingDetails` with the person: whether it has come up in 1:1s, and any agreed actions.
- `findGoals` and `getGoalDetails`: what was expected and what happened.
- `findReceivedFeedback` and `getFeedbackDetails`: feedback the person has already had about this, and strengths to acknowledge.
- `getLevelDetails` with their level: the written expectations.

**If not**, ask for dates, examples and anything written down.

Then sort everything into:

- **Facts:** what happened, when, and the impact. Things the person could see too.
- **Impressions:** interpretations, other people's opinions, guesses about motives. Leave these out of the conversation.

If there are fewer than two clear facts, say so. Suggest gathering more, or raising it as an early observation rather than a concern.

## 3. Plan the conversation

- **Opening (two or three sentences):** why you're meeting, the concern in plain words, and that you want to understand and solve it together. No small talk first, and no compliment sandwich.
- **The facts:** one or two specific examples, with their impact.
- **Questions to understand their side:** open questions, and listen before suggesting solutions.
- **The expectation:** what needs to change, as clearly as possible.
- **Support:** what you'll do to help.
- **Next step:** what both of you will do, and when you'll check in.

Add likely reactions (surprise, disagreement, upset, mentioning something personal) with a calm response for each. If something personal or health-related comes up, the manager should listen, not decide anything there and then, and talk to HR afterwards.

## 4. Check the plan

Remove:

- Personality labels ("lazy", "negative", "not a team player").
- Absolutes ("always", "never").
- Anything about health, family or personal life, unless the person raised it.
- Anything that could reflect bias about age, gender, ethnicity, disability, parenthood or working pattern.
- Threats or outcomes the manager can't decide alone.

## 5. Give the result

```
## The concern
[One sentence]

## Facts
| When | What happened | Impact |

## How to open
[Two or three sentences to say]

## Questions to ask
- ...

## What needs to change, and your support
...

## If they...
- [Reaction]: [response]

## After the conversation
- [Write up what was agreed, and when you'll follow up]
- [Talk to HR if: ...]
```

**If ClarityLoop is connected**, offer to save the plan as a private note with `saveNote`, and afterwards to record the agreed actions on their next 1:1 with `addMeetingActionItem`. Do either only if they say yes. Remind them that the person can see 1:1 actions.
