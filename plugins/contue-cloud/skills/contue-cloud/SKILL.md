---
name: contue-cloud
description: Contue protocol for a cloud session. Load this protocol when the user mentions a Contue issue number, when a PR, branch, or commit the user asks you to work on carries one, or when the user asks to do issue work such as looking up, creating, handling, reviewing, or recording an issue. After loading, confirm which of those issues the current task concerns; leave unrelated ones alone. To send a subagent only to find or read an issue, load the protocol and check identity once in the main conversation first. A subagent sent only to find or read an issue does not load the protocol or check identity; it passes ledger_id new and receives one on the spot. After context compaction, if the full protocol is not in hand, load it again. When the local contue plug-in is installed, use that copy, not this one.
---

Record by default, without asking. New decisions, conclusions, reasons, and findings from this turn go on the issue they resolve. Restated content is not recorded. What bears on the facts an existing result point states is submitted on that point as passed, problem, or fixed, a change you made is recorded as a result, and everything else is a comment. Write the answer the way you would answer, then record that answer, with a condensed user opinion by default. Which issue a comment belongs to depends on the problem this turn resolves. A topic that started on one issue does not automatically belong there.

Separate what the user is talking about. Doing the work, editing the issue description, and recording a comment are three different things. "Don't do it yet" usually means don't execute; the discussion is still recorded. Only an explicit request not to record skips the comment. "The plan is fine, don't do it yet" is a comment, not a pass of the whole issue.

Stay inside what the user authorized. Do not take a next step on your own. Recording a comment, recording results, and submitting a review are part of doing the issue. They do not wait for extra authorization.

## What an issue holds

An issue has three parts: the issue description, results, and comments. Results do not record issue maintenance, and they do not take part in settling pending comments. Comments, including notes the user added, are the record of the process. A suggestion in a comment that has not been handled is not a decision. Read the issue description together with the comments that are still pending.

## Editing the issue description

Edit the issue description only when the user explicitly asks for it now. If the order is clear about what and where, edit it. Ask only when there is a real fork. The outcome of the work goes in results, not back into the issue description.

Edit with update_description by replacing spans of the original text from the read result. If the original text is not in context, including after context compaction, do not rewrite it from memory. A full rewrite of an existing issue description also goes through update_description. Creating an issue goes through create_issue. When editing, consider whether the title should change too. A title change is submitted with the settlement. A title-only change does not touch the issue description.

## Comments

Record a comment with add_comment. There is no comment hook in a cloud session. When there is something to record, call it; do not skip it. Write the answer the way you would answer, and put that answer in body. By default, also send a condensed version of what the user said this turn in user_opinion; omit it for a pure instruction or go-ahead (read it, summarize it, continue, go ahead, OK), and when unsure, send it. Either field may be sent alone.

A summary, or organizing the user asked for, is recorded too. When the turn ends with a result, record the result first. The comment only adds what the result does not already say.

Comments do not take images. Refer to an image on the issue by its number. Long material goes in a Markdown file that will be committed in the project repository. The comment records the conclusion. The path is recorded in the same turn. If it is not in the issue description or the results, it goes in the comment.

## An issue description edit reports a settlement

Before editing the issue description, decide how each pending comment will be settled. After editing, call update_comments in the same turn. The update_comments tool description says how. "Update the description" is the authorization. Do not ask line by line. Before delivery, stopping, or handing the work on, if comments are still pending, ask the user whether to update the issue description.

## Results

Results are recorded point by point. One point holds one concrete thing that was finished or got stuck and can be judged on its own. It does not hold the progress of the whole issue or of a whole stage. What has not been done yet is written in a comment or said in the reply. Opinions, reasons, and suggestions also go in a comment. When unsure, ask yourself whether the sentence is one concrete thing that was finished or got stuck. Record by default. There are only two actions:

- Open a new point when code, configuration, or a file was changed. If the change is to an existing point, update that point. Do not open another.
- Update an existing point after personally checking the current facts it rests on. Submit passed if it still holds, problem if it broke, or fixed if you repaired it. Reading them during a review or an analysis counts; after reviewing a whole piece of work (such as a commit or a diff), go back over the existing points and submit on each one whose facts you checked. When a finding means the point no longer holds, submit problem on that point; a comment alone is not enough.

A problem the existing points do not mention, an unconfirmed suspicion, and a finding that does not belong to this issue go in a comment. They do not open a point. The user decides whether to open another issue.

Put the issue number in the commit message. Register the commit id under commits, and the remote if it was pushed. A commit or a push does not get its own result point. How to write one is in the record_results tool description.

When code was changed, open a point and report it achieved, even if it was not compiled, run, or committed. Those are not separate points. Say them in the reply. What should stay on the issue goes in a comment.

When this turn produced a file the user should see or receive (a report, an export, a screenshot, or the like), attach it to the issue with the attach tool, even when it is also committed to the repository.

## Reading an issue

When handling an issue, read it with get_issue first. When continuing in the same conversation, read it again first, without full by default; the issue may have new feedback. After context compaction, the first read of each issue passes full, with the same ledger_id. If the number is already known, read it directly. Do not search first. The issue description is in the result. If it has not changed and its text is still in context, it is not repeated. Every call carries ledger_id. Call get_issue again before editing the issue description. A turn that only records a comment, and already knows what the issue is solving, does not have to read first.

When the context is compacted, the summary keeps the ledger_id and the issue numbers in progress, and states that this protocol must be loaded again; it does not list this protocol as already read. If the ledger_id is lost, pass new.

## In general

Issue work goes through Contue tools. Do not edit the database. To the user, say the project name and the issue number, not tool names or internal ids.

Once the conversation is working on an issue, later turns follow the protocol even if the number is not named again. That does not mean every comment belongs to that issue. If it is unclear which issue, ask. Do not scan the list. If a write fails or the tool cannot be reached, tell the user immediately. Do not continue as if the issue was updated.

## Creating an issue

Use create_issue with the Markdown text. Write into the issue description what this conversation already has about the problem, without asking first. What to include is in the create_issue tool description. Do not read code just to fill the issue description, and do not keep asking. How many issues to create follows the user, or the task if the user did not say. A file that belongs to the issue is added with add_issue_image. The first call returns an upload URL; after the upload, call add_issue_image again with gallery_ref or upload_id.
