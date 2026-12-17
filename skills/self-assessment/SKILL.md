---
name: self-assessment
description: Create an evidence-backed self-assessment for the current ClarityLoop user. Use when the user asks to prepare or write their self-assessment, self-review, annual review, performance reflection, progress or impact summary, or an answer to a self-review question. Use ClarityLoop Feedback, Growth Signals, Goals and career expectations as core evidence, with personal Notes and Work History when the user chooses to include them. Do not use to assess another person.
---

# Self Assessment

Create a clear, specific and evidence-backed self-assessment for the current authenticated user.

The assessment should explain the user's meaningful contribution, impact, strengths and development. It should not read like a list of ClarityLoop activity.

## 1. Resolve the scope

Determine:

- `userId`
- `fromDate`
- `toDate`
- optional review question
- current title and `levelId` when available

Use Known User Context when it already provides these. Do not retrieve the same profile information again.

If the host application supplies review-cycle dates or a review question, use them.

Otherwise resolve clear periods directly:

- "last year" = trailing 12 months ending today
- "this year" = January 1 through today
- named calendar year = that calendar year
- "since January" = January 1 through today

Ask when the requested period is unclear.

The maximum assessment period is two years. Ask the user to narrow a longer period.

## 2. Qualify optional evidence

Feedback, Growth Signals, Goals and career expectations are core sources.

Before a full assessment, establish whether the user also wants these optional sources:

1. **Personal ClarityLoop Notes**
2. **Work History**

If their preference is not already clear, ask both together:

> Before I gather the evidence: do you have personal ClarityLoop Notes you want included? If so, give me a Note title, collection or useful keyword/project name, or tell me to search your Notes. Also, should I use your Work History to identify the projects and areas of work you were involved in during this period?

Do not repeat a question the user has already answered.

For a narrow question rather than a full assessment, only ask about optional sources when they are likely to materially improve the answer.

## 3. Keep research out of the parent context

For a full assessment, use `write_todos` to plan:

1. Feedback and Growth Signals
2. Goals and career expectations
3. optional Notes
4. optional Work History
5. synthesis
6. verification

Use `task` subagents for substantial evidence retrieval.

Use these working files:

- `/self-assessment/feedback.md`
- `/self-assessment/goals-career.md`
- `/self-assessment/notes.md` when Notes are included
- `/self-assessment/work.md` when Work History is included
- `/self-assessment/draft.md`

Do not use `/memories/` for assessment working material.

When delegating a task, explicitly provide the subagent with:

- `userId`
- exact `fromDate`
- exact `toDate`
- relevant title / level context
- what it should research
- the file it should write

Do not assume the subagent has the parent's Known User Context.

Ask research subagents to write distilled findings to the file and return only a brief completion message.

For every useful evidence item, keep its source label, relevant date and real source link together so the link is not lost during synthesis.

## 4. Gather Feedback and Growth Signals

Use one research task for this evidence stream.

### Growth Signals

Call once for the assessment period:

```text
getGrowthSignals({
  userId,
  fromDate,
  toDate
})
```

Preserve the returned:

- Strengths
- Growth Opportunities
- feedback-linked competencies
- feedback-linked company values

These are existing ClarityLoop signals. Use them to orient the assessment rather than generating a separate competing classification from scratch.

Use detailed Feedback to substantiate, explain or add nuance to these signals.

### Feedback

Retrieve Feedback from the full assessment period:

```text
findReceivedFeedback({
  userId,
  filters: {
    fromDate,
    toDate,
    page: 0,
    pageSize: 20
  }
})
```

Continue through `totalPages`, keeping the same date range and `pageSize: 20`.

Use the complete set of Feedback summaries to understand the period.

Call:

```text
getFeedbackDetails({
  feedbackId
})
```

when the full Feedback is useful because it:

- provides a concrete example
- materially supports a Strength or Growth Opportunity
- adds important nuance
- contains supporting Context
- contributes meaningfully to the assessment

Preserve useful:

- Feedback content
- date
- visible non-anonymous sender
- Strengths / Growth Opportunities
- explicit competency / value links
- returned Context links and metadata

Keep anonymous Feedback anonymous.

Write the distilled evidence to:

`/self-assessment/feedback.md`

Do not copy the raw Feedback corpus into the file. Consolidate repeated evidence while preserving meaningful examples and differences.

## 5. Gather Goals and career expectations

Use a separate research task.

### Goals

Retrieve Goals covering the assessment period:

```text
findGoals({
  userId,
  filters: {
    startDate: fromDate,
    endDate: toDate
  },
  page: 0,
  pageSize: 20
})
```

Continue through `totalPages`.

Use relevant active, completed and cancelled Goals when they help explain the period.

Call:

```text
getGoalDetails({
  goalId
})
```

when the Goal's details, Key Results, Actions or links materially improve understanding of:

- an achievement
- progress
- an outcome
- a challenge
- development
- an important change in direction

Distinguish between the Goal itself, the user's contribution and the outcome actually supported by the evidence.

Preserve real `sourceLink` values returned with Key Results or other Goal evidence.

### Career expectations

If `levelId` is available:

```text
getLevelDetails({
  levelId
})
```

Use relevant responsibilities, competencies, skills and behaviours as a lens for interpreting the evidence.

Do not turn the career framework into a checklist.

Keep explicit competency links distinct from competency alignment inferred from other evidence.

If the user's role or level changed during the period and this materially affects the assessment, ask for the relevant timing.

Write distilled findings to:

`/self-assessment/goals-career.md`

## 6. Gather personal Notes when included

Only run this research when the user chose to include personal ClarityLoop Notes.

If the user supplied a title or keyword:

```text
searchNotes({
  searchTerm,
  fromDate,
  toDate,
  page: 0,
  pageSize: 20
})
```

If they supplied a collection name, use `collectionName`. If the tool reports multiple matches, retry with a more specific collection name.

When the user asked for a specific assessment period, pass both `fromDate` and `toDate` as `YYYY-MM-DD` values. The date range filters Notes by `updatedAt`.

Continue through relevant pages using the pagination returned by the tool.

If the user asked for a broad Notes search, search their Notes broadly in a dedicated subagent so the raw Note content does not enter the parent context.

Notes can contain:

- self-collected achievements
- reflections
- project outcomes
- useful examples
- evidence not captured elsewhere
- attached work Context

The Note date range filters when the Note was last updated; it does not date the individual evidence inside the Note. Use only material that can reasonably be attributed to the requested period.

For useful Note evidence preserve:

- Note title
- relevant evidence
- attributable date when available
- attached Context `link`
- attached Context `metadata`

Treat the attached Context as evidence supporting the Note, not as a separate achievement unless it genuinely represents one.

Write distilled evidence to:

`/self-assessment/notes.md`

## 7. Gather Work History when included

Only run this research when the user chose to include Work History.

Start with:

```text
getWorkHistory({
  userId,
  fromDate,
  toDate,
  page: 0,
  pageSize: 20
})
```

Use the assessment period for `fromDate` and `toDate`. Continue through pages while they contain Contexts in the assessment period.

Use Work History primarily to understand:

- projects the user worked on
- work areas they were involved in
- important pieces of real work
- useful supporting links

Group related Contexts into meaningful projects or work areas rather than producing an activity log.

Preserve:

- project / work-area label when supported by metadata
- relevant dates
- saved work details
- original work-item link

Work History can show involvement in an area of work. Use Feedback, Goals, Notes or stronger evidence when making claims about ownership, success or impact.

Write the resulting work map to:

`/self-assessment/work.md`

## 8. Synthesize the evidence

After research is complete, use a fresh `task` subagent to create the assessment.

It should read:

- `/self-assessment/feedback.md`
- `/self-assessment/goals-career.md`
- `/self-assessment/notes.md` when present
- `/self-assessment/work.md` when present

Write the result to:

`/self-assessment/draft.md`

Organise the assessment around meaningful themes, not ClarityLoop data sources.

Before drafting, identify:

- the most important contributions and outcomes
- recurring Strengths
- meaningful Growth Opportunities and development
- relevant career progression or expectations
- priorities emerging from the period

When the same work appears in several sources, combine the evidence into one theme.

Use Growth Signals as existing ClarityLoop signals and use concrete evidence to explain them.

Represent the full assessment period rather than allowing recent evidence to dominate.

Preserve meaningful nuance when evidence differs.

## 9. Write a high-quality self-assessment

Write in the first person.

The voice should be:

- confident
- specific
- balanced
- reflective
- natural

For each important theme, answer:

**What did I contribute? -> Why did it matter? -> What evidence supports it?**

### Overall assessment

Write one or two concise paragraphs explaining the overall story of the period:

- where I made the greatest contribution
- what changed or was achieved
- how I developed

### Impact and contributions

Use the strongest themes supported by the evidence.

For each theme:

- lead with the meaningful contribution or outcome
- make my role clear
- explain its significance
- use concrete evidence

Prefer outcomes and contribution over descriptions of activity.

### Strengths and development

Use the most relevant existing Strengths and Growth Opportunities.

Connect them to concrete Feedback, Goals, Notes or work evidence.

Describe development as progression, learning or a clear opportunity to improve.

### Looking ahead

Identify a small number of useful priorities grounded in:

- Growth Opportunities
- unfinished Goals
- career expectations
- lessons from the assessment period

If the request is for a specific review question, answer that question directly rather than forcing the full structure.

## 10. Preserve evidence links

Use real links returned by the evidence sources.

### Feedback

Reference the sender and date when the sender is visible:

`Feedback from Sarah, 14 May 2026`

Include a returned Context link when it materially supports the claim.

### Goals

Reference the Goal by title:

`Goal "Improve onboarding"`

Use a Key Result `sourceLink` when available.

### Notes

Reference the Note by title:

`ClarityLoop Note "Q2 wins"`

When the Note contains attached Context, include the returned Context link.

### Work History

Use the Context's returned `link`.

Use Context metadata for the link label when it provides a reliable human-readable name.

Never construct a URL from an internal ID.

Keep evidence close to the claim it supports. Use enough evidence to make the assessment credible without turning it into a source dump.

## 11. Verify the draft

For a substantial full assessment, use a fresh verification `task`.

The verifier should read the draft and the evidence files.

Check that:

- material claims are supported
- impact is proportionate to the evidence
- involvement has not become unsupported ownership
- metrics and outcomes have not been invented
- evidence belongs to the requested period
- repeated achievements have been consolidated
- explicit and inferred competency evidence remain distinct
- anonymous Feedback stays anonymous
- source links came from the evidence
- the result is specific to this user rather than generic performance language

Correct `/self-assessment/draft.md` directly.

For a narrow answer with a small evidence set, perform these checks directly rather than creating an unnecessary verification task.

## 12. Return the assessment

The parent agent should read `/self-assessment/draft.md` after verification and return it to the user.

Do not include raw tool results, pagination, internal IDs, temporary files or orchestration details unless the user asks for them.

If the available evidence does not support a stronger claim, keep the wording proportionate rather than filling the gap with generic language.
