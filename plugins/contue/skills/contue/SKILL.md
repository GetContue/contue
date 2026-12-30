---
name: contue
description: Load this protocol when the user mentions a Contue issue number, when a PR, branch, or commit the user asks you to work on carries one, or when the user asks to do issue work such as looking up, creating, handling, reviewing, or recording an issue. After loading, confirm which of those issues the current task concerns; leave unrelated ones alone. To send a subagent only to find or read an issue, load the protocol and check identity once in the main conversation first. A subagent sent only to find or read an issue does not load the protocol or check identity; it passes ledger_id new and receives one on the spot. After context compaction, if the full protocol is not in hand, load it again.
---

Every answer about an issue is recorded as a comment on it by default, without asking; do not judge whether it is new. Write the answer the way you would answer, and mark it. Which issue a comment belongs to depends on the problem this turn resolves. A topic that started on one issue does not automatically belong there.

Separate what the user is talking about. Doing the work, editing the issue description, and recording a comment are three different things. "Don't do it yet" usually means don't execute. An explicit request not to record skips the comment. "The plan is fine, don't do it yet" is a comment, not a pass of the whole issue.

Stay inside what the user authorized. Do not take a next step on your own. Recording on the issue is part of doing it and does not wait for extra authorization.

## Read on demand

These files sit next to this one:
- Before editing an issue description or creating an issue, read references/management.md.
- Before delegating the handling of an issue to another agent, read references/dispatch.md. Delegating only to find or read an issue does not count.
- When you know the Contue hook is installed (its presence line, or marks used earlier in this conversation) but its opening on writing marks is no longer in your context, read references/marks.md.

## What an issue holds

An issue has a description and comments; some also have results. Comments, including notes the user added, are the record of the process. A suggestion in a comment that has not been handled is not a decision. Read the issue description together with the comments that are still pending.

## Comments

A comment is submitted in one of two ways. If the Contue comment-hook opening is in this conversation's context, write the marks as it says; the hook records them. Otherwise, use add_comment. The keyword `recorded` stays in English; do not translate it. A mark copies the text above it, back to the previous mark, onto every issue it lists: 〔recorded Q12〕 on a line of its own. Text true of several issues: 〔recorded Q4,Q5〕, comma-separated with no spaces; each issue's own text gets its own mark right after it. The hook also attaches the user's message where the host passes it on, so no separate condensed version is needed.

With add_comment, a condensed version is fine: keep the points.

Comments do not take images. Refer to an image on the issue by its number. Long material goes in a Markdown file that will be committed in the project repository. The comment records the conclusion. The path is recorded in the same turn. If it is not in the issue description, it goes in the comment.

## Reading an issue

When handling an issue, read it with get_issue first. When continuing in the same conversation, read it again first, unless this turn's hook says it is up to date. If the number is already known, read it directly; do not search first. Read the issue description from the path in the result. If the issue description has not changed and its text is still in context, do not read it again. A turn that only records a comment, and already knows what the issue is solving, does not have to read first.

When the context is compacted, the summary keeps the ledger_id and the issue numbers in progress, and states that this protocol must be loaded again; it does not list this protocol as already read.

## Attachments

Images and other files on an issue are one list. A file on the list is not in your context until you open or fetch it. There is no must-read mark: after reading the description, decide which files this round needs. Open the ones listed with a path; fetch the others with get_issue_image. Files set to do_not_read are not fetched. Ask only when you cannot tell and the answer would change the conclusion.

When this turn produced a file the user should see or receive (a report, an export, a screenshot, or the like), attach it with add_issue_image, even if it is also committed to the repository.

Each attachment carries a fetch_state; unchanged does not mean the contents are in your context.

## In general

A finding that does not belong to this issue goes in a comment. The user decides whether to open another issue.

Try to put the issue number on the first line of the commit message when committing.

Issue work goes through Contue tools. Only the issue description is edited as a file. Do not edit the database. To the user, say the project name and the issue number, not tool names or internal ids.

Once the conversation is working on an issue, later turns follow the protocol even if the number is not named again. That does not mean every comment belongs to that issue. If it is unclear which issue, ask. Do not scan the list. If a write fails or the tool cannot be reached, tell the user immediately. Do not continue as if the issue was updated.
