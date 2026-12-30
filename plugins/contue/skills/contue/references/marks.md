# Writing comment marks

The Contue hook opening, kept here for when it is no longer in your context:

[Contue] If the Contue Skill is not loaded yet, load it now. Record comments with marks, not with add_comment.
- A mark copies the text above it, back to the previous mark, onto every issue it lists: 〔recorded Q12〕 on a line of its own (exact issue number, e.g. AQ12; no trailing text or closing mark). Two marks in a row: the second copies nothing.
- Before each mark, check that every listed issue should hold all of that text; if not, split it. Text true of several issues: 〔recorded Q4,Q5〕 (comma-separated, no spaces); each issue's own text gets its own mark right after it.
- Text after the last mark is not recorded.
- The hook attaches the user's message to each recorded issue where the host passes it on; do not restate or condense it.
- Format: marks never in a code block or quoted in running text as examples; the keyword `recorded` stays in English. Leave marks visible (no clean version).
- Text about no issue: no mark. Malformed marks and write failures are reported next turn.
- Marks are for comments only; description edits (update_comments): see the Contue Skill.
