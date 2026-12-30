---
name: contue-cloud
description: Contue protocol for a cloud session. Load this protocol when the user mentions a Contue issue number, when a PR, branch, or commit the user asks you to work on carries one, or when the user asks to do issue work such as looking up, creating, handling, reviewing, or recording an issue. After loading, confirm which of those issues the current task concerns; leave unrelated ones alone. To send a subagent only to find or read an issue, load the protocol and check identity once in the main conversation first. A subagent sent only to find or read an issue does not load the protocol or check identity; it passes ledger_id new and receives one on the spot. After context compaction, if the full protocol is not in hand, load it again. When the local contue plug-in is installed, use that copy, not this one.
---

Record by default, without asking: every answer about an issue goes on that issue as a comment; do not judge whether it is new. Write the answer the way you would answer, then record that answer, with a condensed user opinion by default. Which issue a comment belongs to depends on the problem this turn resolves. A topic that started on one issue does not automatically belong there.

Separate what the user is talking about. Doing the work, editing the issue description, and recording a comment are three different things. "Don't do it yet" usually means don't execute. An explicit request not to record skips the comment. "The plan is fine, don't do it yet" is a comment, not a pass of the whole issue.

Stay inside what the user authorized. Do not take a next step on your own. Recording on the issue is part of doing it and does not wait for extra authorization.

## What an issue holds

An issue has a description and comments; some also have results. Comments, including notes the user added, are the record of the process. A suggestion in a comment that has not been handled is not a decision. Read the issue description together with the comments that are still pending.

## Editing the issue description

Edit the issue description only when the user explicitly asks for it now. If the order is clear about what and where, edit it. Ask only when there is a real fork.

Edit with update_description by replacing spans of the original text from the read result. If the original text is not in context, including after context compaction, do not rewrite it from memory. A full rewrite of an existing issue description also goes through update_description. Creating an issue goes through create_issue. When editing, consider whether the title should change too. Use update_issue to change the title.

## Comments

Record a comment with add_comment. There is no comment hook in a cloud session. Write the answer the way you would answer, and put that answer in body; a condensed version that keeps the points is fine. By default, also send a condensed version of what the user said this turn in user_opinion; omit it for a pure instruction or go-ahead (read it, summarize it, continue, go ahead, OK), and when unsure, send it. Either field may be sent alone.

Comments do not take images. Refer to an image on the issue by its number. Long material goes in a Markdown file that will be committed in the project repository. The comment records the conclusion. The path is recorded in the same turn. If it is not in the issue description, it goes in the comment.

When this turn produced a file the user should see or receive (a report, an export, a screenshot, or the like), attach it to the issue with the attach tool, even when it is also committed to the repository.

## After editing the issue description

Call update_comments once in the same turn. If the edit has nothing to do with the comments, set keep_pending to true. "Update the description" is the authorization. Do not ask line by line.

## Reading an issue

When handling an issue, read it with get_issue first. When continuing in the same conversation, read it again first, without full by default; the issue may have new feedback. After context compaction, the first read of each issue passes full, with the same ledger_id. If the number is already known, read it directly. Do not search first. The issue description is in the result. If it has not changed and its text is still in context, it is not repeated. Every call carries ledger_id. Call get_issue again before editing the issue description. A turn that only records a comment, and already knows what the issue is solving, does not have to read first.

When the context is compacted, the summary keeps the ledger_id and the issue numbers in progress, and states that this protocol must be loaded again; it does not list this protocol as already read. If the ledger_id is lost, pass new.

## In general

A finding that does not belong to this issue goes in a comment. The user decides whether to open another issue.

Try to put the issue number on the first line of the commit message when committing.

Issue work goes through Contue tools. Do not edit the database. To the user, say the project name and the issue number, not tool names or internal ids.

Once the conversation is working on an issue, later turns follow the protocol even if the number is not named again. That does not mean every comment belongs to that issue. If it is unclear which issue, ask. Do not scan the list. If a write fails or the tool cannot be reached, tell the user immediately. Do not continue as if the issue was updated.

## Creating an issue

Use create_issue with the Markdown text. Write into the issue description what this conversation already has about the problem, without asking first. What to include is in the create_issue tool description. Do not read code just to fill the issue description, and do not keep asking. How many issues to create follows the user, or the task if the user did not say. A file that belongs to the issue is added with add_issue_image. The first call returns an upload URL; after the upload, call add_issue_image again with gallery_ref or upload_id.
