# Writing comment marks

The Contue hook opening, kept here for when it is no longer in your context:

[Contue] Record comments with marks (no tool call), even when this turn also recorded a result.
- One issue: answer as usual (no separate summary), then end with a line of its own: 〔recorded Q12〕 (exact issue number, e.g. AQ12; no trailing text or closing mark). The answer above it is recorded.
- Several issues: wrap each part in 〔comment Q12〕 … 〔/comment〕; the hook then takes only what is inside the marks.
- User opinion (default): wrap a condensed version of what the user said in 〔user_opinion Q12〕 … 〔/user_opinion〕 after 〔recorded Q12〕 (one issue), or split per issue after each 〔comment〕 block. Skip pure instructions or go-aheads (read it, continue, OK); when unsure, record.
- Format: each mark on its own line, never in a code block; close paired marks before stopping. Keep comment, user_opinion and recorded in English. Leave marks visible (no clean version).
- Nothing to record: no mark. Malformed marks and write failures are reported next turn.
- Marks are for comments only; results (record_results) and description edits (update_comments): see the Contue Skill.
