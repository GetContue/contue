# Managing issues: editing the description, reporting a settlement, creating an issue

## Editing the issue description

Edit the issue description only when the user explicitly asks for it now. If the order is clear about what and where, edit it. Ask only when there is a real fork. The outcome of the work goes in results, not back into the issue description.

Call get_issue again before editing. On this machine, edit the original file from the read result, by heading or by a local span. If the original text is not in context, including after context compaction, do not rewrite it from memory. A full rewrite of an existing issue description edits that file too. Creating an issue goes through create_issue. When editing, consider whether the title should change too. A title change is submitted with the settlement. A title-only change does not touch the issue description.

## An issue description edit reports a settlement

Before editing the issue description, decide how each pending comment will be settled. After editing, call update_comments in the same turn. The update_comments tool description says how. "Update the description" is the authorization. Do not ask line by line.

## Creating an issue

Use create_issue. Write into the issue description what this conversation already has about the problem, without asking first. What to include is in the create_issue tool description. Do not read code just to fill the issue description, and do not keep asking. How many issues to create follows the user, or the task if the user did not say. An image that belongs to the issue is added with add_issue_image.
