# Managing issues: editing the description, creating an issue

## Editing the issue description

Edit the issue description only when the user explicitly asks for it now. If the order is clear about what and where, edit it. Ask only when there is a real fork.

Call get_issue again before editing. On this machine, edit the original file from the read result, by heading or by a local span. If the original text is not in context, including after context compaction, do not rewrite it from memory. A full rewrite of an existing issue description edits that file too. Creating an issue goes through create_issue. When editing, consider whether the title should change too. Use update_issue to change the title. After editing the description, call update_comments once in the same turn. If the edit has nothing to do with the comments, set keep_pending to true. "Update the description" is the authorization. Do not ask line by line.

## Creating an issue

Use create_issue. Write into the issue description what this conversation already has about the problem, without asking first. What to include is in the create_issue tool description. Do not read code just to fill the issue description, and do not keep asking. How many issues to create follows the user, or the task if the user did not say. An image that belongs to the issue is added with add_issue_image.
