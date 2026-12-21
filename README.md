# ClarityLoop skills

Free agent skills for the people work that matters most: reviews, 1:1s, feedback and people decisions. Each skill guides your AI through one job, step by step, with fairness checks built in.

Every skill works on its own with notes you paste in. Connect [ClarityLoop](https://www.clarityloop.com) and your AI finds the evidence itself: feedback, goals, 1:1 notes, growth signals, career levels, review answers and survey results. Skills never save or send anything in ClarityLoop until you say yes.

They work in Claude, ChatGPT, Claude Code, Codex, Cursor and other assistants that support agent skills.

## Skills

**For everyone**

| Skill | Use it when |
|---|---|
| [writing-self-reviews](skills/writing-self-reviews/SKILL.md) | Your self-review is due. Answers each question from evidence across the whole period, in your voice. |
| [answering-feedback-requests](skills/answering-feedback-requests/SKILL.md) | You've been asked for feedback about a colleague. Specific and fair, from what you saw first-hand. |
| [checking-promotion-readiness](skills/checking-promotion-readiness/SKILL.md) | You're thinking about your next step. Compares your evidence with the next level, and plans the gaps. |

**For managers**

| Skill | Use it when |
|---|---|
| [drafting-manager-reviews](skills/drafting-manager-reviews/SKILL.md) | Reviews for your reports are due. Drafts each answer from evidence, and shows where you and their self-review differ. |
| [preparing-one-to-ones](skills/preparing-one-to-ones/SKILL.md) | You have a 1:1 coming up, as manager or report. A short agenda from what's happened since the last one. |
| [preparing-difficult-conversations](skills/preparing-difficult-conversations/SKILL.md) | You need to raise a concern about performance or behaviour. The facts, how to open, and when to involve HR. |

**For HR and leaders**

| Skill | Use it when |
|---|---|
| [preparing-calibration](skills/preparing-calibration/SKILL.md) | A calibration or promotion meeting is coming up. Evidence per person, and flags where ratings and evidence disagree. |
| [writing-people-updates](skills/writing-people-updates/SKILL.md) | You report to leadership on your people. What changed, what matters and what to do. |
| [acting-on-survey-results](skills/acting-on-survey-results/SKILL.md) | Survey results are in. Three themes, three actions, and a message back to the team. |

## Install

**Claude Code**, with the ClarityLoop connector included:

```
/plugin install clarityloop --marketplace clarityloop/skills
```

On older versions of Claude Code, run `/plugin marketplace add clarityloop/skills`, then `/plugin install clarityloop@clarityloop`.

**Cursor**, with the connector included: add this repository as a plugin marketplace, then install **ClarityLoop**.

**Codex and other coding agents**:

```bash
npx skills add clarityloop/skills
```

Add `--skill writing-self-reviews` (or any skill name) to install just one.

**Claude and ChatGPT**: download each skill's .zip from [our website](https://www.clarityloop.com/free-resources/ai-skills), then upload it. In Claude, go to **Customize > Skills > + > Create skill > Upload a skill**. In ChatGPT (Business, Enterprise, Edu and Healthcare plans), go to **Plugins > Skills > Add > Upload from your computer**.

**Any other AI chat**: paste the contents of a skill's `SKILL.md` at the start of a chat.

## Connect ClarityLoop

The Claude Code and Cursor plugins include the connector: your browser opens to sign in the first time a skill uses it. Anywhere else, add ClarityLoop as a connector ([how to connect](https://docs.clarityloop.com/clarityloop-ai/model-context-protocol/setup-mcp)).

Your AI sees only what you can already see in ClarityLoop.

## Use them

Ask for what you need. Your AI picks the right skill, or you can name it:

> Use writing-self-reviews to write my self-review for this year.

## Your data

The skills are plain instructions. They contain no code and send nothing anywhere themselves. Your AI reads ClarityLoop only if you've connected it, and only what you have access to.

The skills that handle sensitive moments (difficult conversations, calibration) tell your AI when to suggest involving HR. They are not legal advice.

## Feedback

Found a problem or have an idea for a skill? [Open an issue](https://github.com/clarityloop/skills/issues).

## Licence

[CC0 1.0](LICENSE). The skills are in the public domain: use, adapt and share them however you like.
