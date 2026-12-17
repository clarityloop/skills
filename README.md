# ClarityLoop skills

Free agent skills for people work, from [ClarityLoop](https://www.clarityloop.com). Each skill teaches your AI assistant how to do one job well, such as preparing a fair performance review.

They work in Claude, ChatGPT, Claude Code, Codex, Cursor and other assistants that support agent skills.

## Skills

| Skill | What it does | Needs ClarityLoop? |
|---|---|---|
| [review-prep](skills/review-prep/SKILL.md) | Prepares a fair, evidence-based performance review from your notes or ClarityLoop data. Builds an evidence table first, and never invents examples or suggests ratings. | No. Works with your own notes, and uses ClarityLoop data if it's connected. |
| [self-assessment](skills/self-assessment/SKILL.md) | Writes an evidence-backed self-assessment from your feedback, goals and growth signals in ClarityLoop. | Yes. Connect ClarityLoop to your AI first ([how to connect](https://docs.clarityloop.com/clarityloop-ai/model-context-protocol/setup-mcp)). |

## Install

**Claude Code, Codex, Cursor and other coding agents**

```bash
npx skills add clarityloop/skills --skill review-prep -g
```

Swap `review-prep` for the skill you want, or leave out `--skill review-prep` to choose from a list.

**Claude**

Download the skill's ZIP from its page on our website (links below), then go to **Customize > Skills > + > Create skill > Upload a skill**.

**ChatGPT** (Business, Enterprise, Edu and Healthcare plans)

Download the skill's ZIP from its page on our website, then go to **Plugins > Skills > Add > Upload from your computer**.

**Any other AI chat**

Copy the contents of the skill's `SKILL.md` into the chat as your first message.

Skill pages, with downloads and the same steps: [Review prep skill](https://www.clarityloop.com/free-resources/review-prep-skill) · [Self-assessment skill](https://www.clarityloop.com/free-resources/self-assessment-skill).

## Use it

Once it's installed, ask your AI by name:

> Use the review prep skill to prepare Sam's review for July to December.

## Your data

The skills are instructions only. They don't send anything to ClarityLoop. Your AI reads ClarityLoop data only if you've connected ClarityLoop yourself, and then only what you can already see in ClarityLoop.

## Feedback

Found a problem or have an idea for a skill? [Open an issue](https://github.com/clarityloop/skills/issues).

## Licence

[CC0 1.0](LICENSE). The skills are in the public domain: use, adapt and share them however you like.
