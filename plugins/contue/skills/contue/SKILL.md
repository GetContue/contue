---
name: contue
description: Load this protocol when the user mentions a Contue issue number, when a PR, branch, or commit the user asks you to work on carries one, or when the user asks to do issue work such as looking up, creating, handling, reviewing, or recording an issue. After loading, confirm which of those issues the current task concerns; leave unrelated ones alone. To send a subagent only to find or read an issue, load the protocol and check identity once in the main conversation first. A subagent sent only to find or read an issue does not load the protocol or check identity; it passes ledger_id new and receives one on the spot. After context compaction, if the full protocol is not in hand, load it again.
---

New decisions, conclusions, reasons, and findings from this turn are recorded by default as a comment on the issue they resolve, without asking. Restated content is not recorded. What bears on the facts an existing result point states is submitted on that point as passed, problem, or fixed, and a change you made is recorded as a result. Which issue a comment belongs to depends on the problem this turn resolves. A topic that started on one issue does not automatically belong there.

Separate what the user is talking about. Doing the work, editing the issue description, and recording a comment are three different things. "Don't do it yet" usually means don't execute; the discussion is still recorded. Only an explicit request not to record skips the comment. "The plan is fine, don't do it yet" is a comment, not a pass of the whole issue.

Stay inside what the user authorized. Do not take a next step on your own. Recording a comment, recording results, and submitting a review are part of doing the issue. They do not wait for extra authorization.

## Read on demand

These files sit next to this one:
- Before editing an issue description, reporting a settlement, or creating an issue, read references/management.md.
- Before delegating the handling of an issue to another agent, read references/dispatch.md. Delegating only to find or read an issue does not count.
- When you know the Contue hook is installed (its presence line, or marks used earlier in this conversation) but its opening on writing marks is no longer in your context, read references/marks.md.

## What an issue holds

An issue has three parts: the issue description, results, and comments. Results do not record issue maintenance, and they do not take part in settling pending comments. Comments, including notes the user added, are the record of the process. A suggestion in a comment that has not been handled is not a decision. Read the issue description together with the comments that are still pending.

## Comments

A comment is submitted in one of two ways. If the Contue comment-hook opening is in this conversation's context, write the marks as it says; the hook records them. Otherwise, use add_comment. When there is something to record, use one of the two; do not use neither.

A summary, or organizing the user asked for, is recorded too. When the turn has a result, record the result first.

Comments do not take images. Refer to an image on the issue by its number. Long material goes in a Markdown file that will be committed in the project repository. The comment records the conclusion. The path is recorded in the same turn. If it is not in the issue description or the results, it goes in the comment.

## Results

Results are recorded point by point. One point holds one concrete thing that was finished or got stuck and can be judged on its own. What has not been done yet, along with opinions, reasons, and suggestions, goes in a comment or the reply. When unsure, ask yourself whether the sentence is one concrete thing that was finished or got stuck. There are only two actions:

- Open a new point when code, configuration, or a file was changed (even if not yet compiled, run, or committed). If the change is to an existing point, update that point; do not open another.
- Read the issue before reviewing. Update an existing point after personally checking the current facts it rests on. Reading them during a review or an analysis counts; after reviewing a whole piece of work (such as a commit or a diff), go back over the existing points and submit on each one whose facts you checked. When a finding means the point no longer holds, submit problem on that point; a comment alone is not enough.

A problem the existing points do not mention, an unconfirmed suspicion, and a finding that does not belong to this issue go in a comment, not a new point. The user decides whether to open another issue.

Try to put the issue number on the first line of the commit message when committing. A commit or a push does not get its own result point.

When this turn produced a file the user should see or receive (a report, an export, a screenshot, or the like), attach it with add_issue_image, even if it is also committed to the repository.

## Reading an issue

When handling an issue, read it with get_issue first. When continuing in the same conversation, read it again first; the issue may have new feedback. If the number is already known, read it directly; do not search first. Read the issue description from the path in the result. If the issue description has not changed and its text is still in context, do not read it again. A turn that only records a comment, and already knows what the issue is solving, does not have to read first.

When the context is compacted, the summary keeps the ledger_id and the issue numbers in progress, and states that this protocol must be loaded again; it does not list this protocol as already read.

## Attachments

Images and other files on an issue are one list. A file on the list is not in your context until you open or fetch it. There is no must-read mark: after reading the description, decide which files this round needs. Open the ones listed with a path; fetch the others with get_issue_image. Files set to do_not_read are not fetched. Ask only when you cannot tell and the answer would change the conclusion.

Each attachment carries a fetch_state; unchanged does not mean the contents are in your context.

## In general

Issue work goes through Contue tools. Only the issue description is edited as a file. Do not edit the database. To the user, say the project name and the issue number, not tool names or internal ids.

Once the conversation is working on an issue, later turns follow the protocol even if the number is not named again. That does not mean every comment belongs to that issue. If it is unclear which issue, ask. Do not scan the list. If a write fails or the tool cannot be reached, tell the user immediately. Do not continue as if the issue was updated.

Before delivery, stopping, or handing the work on, if comments are still pending, ask the user whether to update the issue description.
