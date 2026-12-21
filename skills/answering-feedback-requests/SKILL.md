---
name: answering-feedback-requests
description: Helps you answer feedback requests about colleagues with specific, fair feedback from what you saw first-hand. Use when you've been asked for peer feedback, such as in a review cycle.
license: CC0-1.0
metadata:
  author: ClarityLoop
  version: "2.0"
---

# Answering feedback requests

Help the user answer requests for feedback about a colleague: specific, fair, and based only on what they saw first-hand.

Use this for peer feedback and feedback requests in a review cycle. For feedback nobody asked for, the same approach works: skip step 1.

The user decides what is sent. Save answers only as drafts, and only when they confirm.

## 1. Find the requests

**If ClarityLoop is connected**, use `findIncomingFeedbackRequests` to list the requests waiting for them: who each is about, who asked, and what was asked. Show the list and ask which to start with.

**If not**, ask who the feedback is about, what they were asked, and who will read it.

Take one request at a time.

## 2. Gather what they saw

Ask the user:

- Which work they did with this person, and roughly when.
- One or two moments that stood out, good or not.
- Anything the request asks about that they can't speak to. It's fine to say so in the answer.

If ClarityLoop is connected, `getWorkHistory` for the user can remind them of shared projects, with links. Use it only to jog their memory: the feedback must come from what they saw, not from someone else's record.

## 3. Check before drafting

- If they have no specific example, ask for one. Don't write general praise or criticism.
- If an example is something they only heard about, leave it out or say it was second-hand.
- If they mention health, family, personal life or similar, leave it out and say so.
- If the request asks for a rating, the user chooses it.

## 4. Draft the answer

For each point, use situation, behaviour, impact:

- **Situation:** when and where.
- **Behaviour:** what the person did or said, as something you could have filmed.
- **Impact:** what it led to, for the work, the team or the user.

Then:

- Two or three points, at least one strength and, where there is one, one thing to do differently.
- A next step for anything to do differently.
- Answer the questions the request asked, in its order.
- Write as the user: plain, first person, kind and direct. Keep their wording where they gave it.
- No personality labels, no guesses about motives, no comparisons with named colleagues.

## 5. Check the draft

Fix vague words without an example, absolutes ("always", "never"), personality words, and anything that could reflect bias about age, gender, ethnicity, disability, parenthood or working pattern.

## 6. Give the result

Show the answer ready to send, then one line on anything you left out and why.

**If ClarityLoop is connected**, offer to save it as a draft answer with `giveFeedback`, using the request's `feedbackRequestId` and `share: false`. Save only if they say yes. Tell them to review and send it in ClarityLoop.

Then offer the next request.
