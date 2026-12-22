# Yap skills

7 ready-made agents and 26 skills for everyday office work. Copy them, change them and use them, free under the
[MIT licence](LICENSE).

A skill is one job written down: what to ask first, the steps and the rules. An agent is a set of skills for one
kind of work. They write drafts. A person checks and sends. Where a fact is missing, an answer says
`[CHECK: ...]`: a gap for you to fill.

Want this for your whole team? [Yap](https://yapmachines.com) keeps it in one place.

## Agents and their skills

| Agent | What it does | Skills |
|---|---|---|
| [Support desk](agents/support-desk.md) | Replies to tickets and reviews, help articles and escalations. | [Reply to a support ticket](skills/support-ticket-reply/SKILL.md)<br>[Reply to an online review](skills/support-review-reply/SKILL.md)<br>[Turn a solved ticket into a help article](skills/support-help-article/SKILL.md)<br>[Write an escalation note for a long ticket](skills/support-escalation-note/SKILL.md) |
| [Sales helper](agents/sales-helper.md) | First replies, call prep, follow-ups and quotes. | [Answer a new enquiry](skills/sales-enquiry-reply/SKILL.md)<br>[Prepare for a sales call](skills/sales-call-prep/SKILL.md)<br>[Summarise a sales call](skills/sales-call-summary/SKILL.md)<br>[Write a follow-up email after a call](skills/sales-follow-up-email/SKILL.md)<br>[Draft a quote or proposal](skills/sales-quote-draft/SKILL.md) |
| [Writing helper](agents/writing-helper.md) | Fixes drafts, answers emails and sums up long documents. | [Fix my draft](skills/writing-fix-draft/SKILL.md)<br>[Answer an email](skills/writing-email-reply/SKILL.md)<br>[Sum up a long document](skills/writing-long-document/SKILL.md) |
| [Marketing](agents/marketing.md) | A month of posts, newsletters and customer stories. | [Plan a month of posts](skills/marketing-post-plan/SKILL.md)<br>[Write social posts from an update](skills/marketing-social-post/SKILL.md)<br>[Draft the customer newsletter](skills/marketing-newsletter/SKILL.md)<br>[Draft a customer story](skills/marketing-customer-story/SKILL.md) |
| [Finance helper](agents/finance-helper.md) | Payment reminders, expenses and supplier bills. | [Write a reminder for an unpaid invoice](skills/finance-payment-reminder/SKILL.md)<br>[Summarise a list of expenses](skills/finance-expense-summary/SKILL.md)<br>[Write to a supplier about a bill](skills/finance-supplier-email/SKILL.md) |
| [Office helper](agents/office-helper.md) | Meeting actions, how-to guides and the weekly update. | [Turn meeting notes into decisions and actions](skills/ops-meeting-actions/SKILL.md)<br>[Write a step-by-step process](skills/ops-process-doc/SKILL.md)<br>[Write the weekly team update](skills/ops-weekly-update/SKILL.md) |
| [HR helper](agents/hr-helper.md) | Job posts, interviews, first weeks and staff notes. | [Plan a new hire's first week](skills/hr-first-week/SKILL.md)<br>[Write a job post](skills/hr-job-post/SKILL.md)<br>[Write interview questions for a role](skills/hr-interview-questions/SKILL.md)<br>[Draft a policy update for staff](skills/hr-policy-update/SKILL.md) |

## Use a skill

Each folder in `skills/` is one skill: a `SKILL.md` file in the open [Agent Skills](https://agentskills.io) format.
To get the folders, press Code, then Download ZIP, on this repository, and unzip it.

**Claude.** Make a ZIP of the skill folder itself, not only the file in it. On your own plan, turn on code execution
in Settings, Capabilities. On a Team or Enterprise plan, an owner turns skills on in Organization settings, Plugins &
skills (on Team they are on by default). Then open Plugins, press Add, then Upload plugin, and pick your ZIP. If your
sidebar shows Customize, open Customize, then Skills, press +, then Create skill, then Upload a skill.
[Claude's help page](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

**ChatGPT** (Business, Enterprise, Healthcare and Edu, if your workspace allows uploads). Open Plugins, then the
Skills tab. Press Add, then Upload from your computer, and pick the skill.
[ChatGPT's help page](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).

**Any other AI tool, or no upload.** Open the skill's `SKILL.md`, copy all of it into your chat, and write what you
need under it.

Menu names are from December 2026. Where a skill says "the company", you can write your company's name.

The skills are plain text, with no code. They are not legal, HR, tax or accounting advice. Do not paste passwords,
card numbers or private data. Read a skill before you use it, and check every draft before you send it.
