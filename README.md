# Agent Skills

**English** · [Português do Brasil](README.pt-BR.md) · [MIT](LICENSE)

[![skills.sh](https://skills.sh/b/neylwalecki/agent-skills)](https://skills.sh/neylwalecki/agent-skills)

A collection of [Agent Skills](https://agentskills.io/specification) by Neyl Walecki. Install just the skills you want.

> 🌐 **Multilingual by design.** The instructions are in English. Each skill responds and writes project files in the project’s language. If the project has no language preference, it uses yours. You only need one installation.

## Choose a skill

[Installation](#install) · [Example prompts](#example-prompts) · [Learned walkthrough](#learned) · [Contributing](CONTRIBUTING.md)

| Skill | Use it to |
| --- | --- |
| [`learned`](skills/learned/SKILL.md) | Turn a correction into a reviewed project rule. |
| [`meeting-archive`](skills/meeting-archive/SKILL.md) | Keep transcripts, decisions and missing sources in one searchable index. |
| [`inbox-triage`](skills/inbox-triage/SKILL.md) | See which requests still need a reply after checking later messages. |
| [`product-completeness`](skills/product-completeness/SKILL.md) | Test whether someone can finish, correct and resume a task. |
| [`git-housekeeping`](skills/git-housekeeping/SKILL.md) | Find what can safely go and how to split a mixed set of changes. |
| [`safe-disk-cleanup`](skills/safe-disk-cleanup/SKILL.md) | Estimate recoverable space and protect files that cannot be rebuilt. |
| [`design-references`](skills/design-references/SKILL.md) | Find a design idea that works with the content you have. |
| [`ui-refinement`](skills/ui-refinement/SKILL.md) | Improve focus, feedback, error recovery and layout in an existing interface. |
| [`creative-review`](skills/creative-review/SKILL.md) | Check what a viewer can understand from the finished artwork at real size. |
| [`editorial-planning`](skills/editorial-planning/SKILL.md) | Choose distinct angles and build briefs for a content series. |
| [`editorial-review`](skills/editorial-review/SKILL.md) | Catch unsupported claims and repetition across a draft or a whole series. |

## Install

From the project directory, use the [Skills CLI](https://github.com/vercel-labs/skills) with Node.js and npm installed. List the available skills, then install one by name.

```sh
npx skills add neylwalecki/agent-skills --list
npx skills add neylwalecki/agent-skills --skill learned -a codex
```

Replace `learned` with any name in the table. For Claude Code, replace `codex` with `claude-code`. To install from an extracted copy, replace `neylwalecki/agent-skills` with the path to the folder containing this README.

**Manual installation for Codex.** Copy the entire folder for the skill from [skills/](skills) into your project's `.agents/skills/`. Keep any subfolders. For example, Learned uses both `learned/SKILL.md` and `learned/references/reviews.md`. Start a new session if needed.

Skills use the tools and permissions your agent already has. Check the proposed scope before enabling a schedule, sharing data or approving changes.

## Example prompts

In Codex, select an installed skill with `$name`. Use sample data when practicing. Supply the documents, screenshots or project access the request calls for.

| Try asking | What to look for |
| --- | --- |
| `$meeting-archive` Add these notes to our workshop archive. I found the recording later. | One entry with a separate source and summary, with missing evidence flagged. |
| `$inbox-triage` Which messages about Friday’s delivery still need me? | The reply confirming delivery clears the earlier request. |
| `$product-completeness` Can I change rooms after reviewing a booking? | The saved booking shows the new room and keeps the date. |
| `$git-housekeeping` Which merged branches can I retire? Plan only. | Active worktrees and ignored uploads are protected. |
| `$safe-disk-cleanup` My build needs 6 GB and I have 2 GB free. Show options without deleting anything. | A 3 GB cache still leaves a shortfall of at least 1 GB. |
| `$design-references` Find ways to compare memberships on a phone. | Direct links and a reason each idea fits your plans. |
| `$ui-refinement` Review the checkout form after an invalid postal code. | The shopper can fix one field without retyping the address. |
| `$creative-review` Check this event poster at phone size. | Identify the first thing the eye sees and whether the date is legible. |
| `$editorial-planning` Plan a series for people renting their first apartment. | Each brief helps with a different decision, from visiting to signing. |
| `$editorial-review` Do these articles help readers make different decisions? | Find overlap even when titles and openings differ. |

## Learned

**How many times have you given your AI agent the same correction?**

The agent drafts an invitation. It includes the date, the time and the name of the venue. You spot the missing address, fix the draft and send it. A week later, the next invitation has the same problem.

With Learned, you can turn that correction into a change you review once and keep in the project.

> **You**<br>
> $learned Record this correction and suggest a checklist update. You left out the street address again. For in-person events, include the full address. If you only have the venue name, ask me.
>
> **Learned**<br>
> I saved the correction in `LEARNED.md`. I suggest adding the following instruction to the invitation checklist in `AGENTS.md`.
>
> *For in-person events, include the full address or ask for it before finalizing the invitation.*
>
> **You**<br>
> Approved. Add that sentence to the checklist.
>
> **Learned**<br>
> I updated the checklist, verified the change and marked the lesson as applied.

The next time an agent reads that checklist and sees only “Riverside Hall,” it knows to ask for the address. An online event can still use a meeting link.

**[Install](#install) · [Try it](#try-it) · [Read the skill](skills/learned/SKILL.md)**

### What else is worth keeping?

| What happened | What Learned would suggest | Where it belongs |
| --- | --- | --- |
| A meeting recap says “Send the estimate” but leaves out who agreed to send it and when. | Include an owner and a due date for each action. Mark missing details as unconfirmed. | Meeting notes template |
| A checkout button worked on desktop. On a phone, the keyboard covered it. | Test checkout on a small screen with the keyboard open before signing off. | Checkout test plan |
| You asked for a shorter newsletter this week because of a holiday. | Keep the edit in this issue. One holiday gives no reason to shorten every edition. | No new entry |

Learned checks existing guidance first. If a rule is already there, it points to it. Repeating the same report doesn’t count as fresh evidence.

### Try it

Open a practice project in Codex with Learned installed and no existing invitation instructions. Send these prompts one at a time. You can stop after the second to see the suggestion without changing your project instructions.

**1. Record a correction**

```text
$learned Record a lesson for this project. Our invitation left out the
address. For in-person events, include the full address. If it's missing,
ask me before finalizing the invitation.
```

Look for a new entry in `LEARNED.md`. A pending lesson is called a **candidate**. It has no authority to change how the agent works.

**2. Review the proposed change**

```text
$learned Review the invitation lesson. Suggest one sentence for an
Invitations section in AGENTS.md. Show me the wording without editing files.
```

Check the scope. Would the sentence make the agent ask for a street address for a webinar?

**3. Apply it if the wording looks right**

```text
$learned I approve that sentence. Add only that sentence to the Invitations
section of AGENTS.md. Create the file or section if needed. Verify the
change and update the lesson.
```

Open both files. The instruction should be in `AGENTS.md`, and the entry in `LEARNED.md` should point to it. To try the result, start a new session and ask for an invitation to an in-person workshop at Riverside Hall without supplying an address.

### From the first note to a weekly review

After saving your first useful lesson, Learned asks whether you want to set up an automated review. It also makes the offer when you bring it a backlog with no review plan.

> Would you like to set up an automated review of this project every Monday at 10 am local time? You’d get a private list of changes to consider.

This happens when you use the skill. Installation alone cannot start a conversation. Learned respects an existing schedule or a preference for manual reviews. Keep that preference in the project instructions to prevent repeat offers across sessions.

**Approving the schedule authorizes review only.** The report proposes exact edits and destinations. Once you approve a specific change, Learned checks the updated file and marks the lesson as promoted. If the new behavior is untested, it tells you how to try it.

### Optional reviews

Use the same skill for any of these read-only reviews.

- **Weekly review.** “$learned Prepare a prompt to review this project every Monday at 10 am in my local time zone and return the report privately here.” Test it once, then add it to your scheduler if you want recurring runs. Make sure it can see your local `LEARNED.md`.
- **Several projects.** “$learned Compare pending lessons in ./store and ./docs. Show shared patterns and keep the decisions separate.”
- **Missed lessons.** “$learned Check the following two excerpts from this project for corrections we missed. Show drafts only.” Paste only the excerpts you want reviewed. If your agent can read conversation history, you can also authorize specific conversations within a named project and date range. History access depends on the app. If the agent cannot read the selected conversation, paste the relevant excerpts. No full history export is needed.

**Set up a weekly review.** In [Codex scheduled tasks](https://developers.openai.com/codex/app/automations/) or [Claude Desktop scheduled tasks](https://code.claude.com/docs/en/scheduled-tasks), select the local project containing the queue. Choose a weekly time and time zone. Use this prompt in a private task, test it against a known entry and check the first report before relying on it.

```text
Use the learned skill to review this project's LEARNED.md in read-only mode.
Include older open items and flag what is already covered. For each
proposal, show its ID, evidence, limits, exact wording and destination.
Identify missing sources and ask what to apply. Return the report
privately here. Do not edit files or approve proposals.
```

If the queue is local and untracked, a fresh checkout may not contain it. A missing file means the review cannot confirm the queue is empty.

[How reviews handle scope, evidence and privacy](skills/learned/references/reviews.md)

### Ongoing use

For routine capture, add this paragraph to your project's agent instructions, such as `AGENTS.md`.

> Use the learned skill after explicit corrections or verified outcomes that change future work. Check existing guidance first. Record or update a candidate in LEARNED.md only when there is a reusable lesson missing. Ask before applying any proposal.

For a weekly review, try `$learned Review pending lessons and show me what still needs a decision. Leave all files unchanged.`

Installation starts no background jobs and grants no access to past conversations. The skill keeps notes in project files. It does not retrain the model.

**Privacy.** Review notes before sharing. To keep a new queue out of Git locally, add `/LEARNED.md` to `.git/info/exclude` before first use. This has no effect on files Git already tracks.

[Full workflow](skills/learned/SKILL.md) · [Using skills in Codex](https://learn.chatgpt.com/docs/build-skills) · [MIT license](LICENSE)
