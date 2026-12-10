# The Contue data model

English · [简体中文](data-model.zh-CN.md)

Everything Contue records hangs off an **issue**. This page describes what an issue is made of and what an agent reads from it.

## An issue

| Part | What it holds |
|---|---|
| Number and title | `Q12`. Quote the number and any connected agent can find the issue. |
| Description | What the problem is and what has been decided. Versioned: every change can be compared with the one before. |
| Results | One entry per concrete thing that was done or got stuck, each with its own status and history. |
| Comments | The process: findings, decisions, reasons, and what you said. Each is signed and numbered. |
| Files | Screenshots and other files, numbered. One number can hold a before and after pair; images can carry marked boxes with notes. |
| Links | Related issues, and the note the issue belongs to. |
| Commits | Commits whose message names the issue number are linked to it. |

An issue can be **active**, **deferred**, **archived** or **trashed**. Passing it is a separate judgment, not a location. It may also carry a project, an importance (`P0` to `P3`) and a tag.

## A result

| Status | Meaning |
|---|---|
| `met` | Done, not yet checked |
| `unmet` | Started, stuck or unfinished |
| `passed` | Checked and holds |
| `problem` | Checked and found broken |
| `fixed` | Repaired, waiting to be checked |
| `withdrawn` | Replaced or no longer relevant |

A result keeps its number for life. Its history lists every step: what happened, who did it, when, and a note. By default an agent reads only the latest step and asks for the history when it needs it.

## A comment

A comment records what was concluded, and optionally your own words alongside it (`user_opinion`). A new comment is *pending* until it is merged into the description, so an agent can tell what the description does not yet reflect.

## Notes

A note groups issues, for example a release checklist. An issue has at most one parent note.

## Example

An abridged issue, using the field names an agent receives over MCP:

```json
{
  "q_label": "Q12",
  "title": "Large uploads start over after a 503",
  "location": "active",
  "importance": "P2",
  "result_points": [
    {
      "visible_number": 1,
      "headline": "Large uploads resume after a cut-off",
      "state": "passed",
      "course": [
        { "action": "met",     "actor_name": "Cursor",       "created_at": "2026-12-06 20:40", "detail": "Upload in parts; the server keeps what it received." },
        { "action": "problem", "actor_name": "Cursor",       "created_at": "2026-12-06 21:33", "detail": "The received part is lost if the account is reclaimed." },
        { "action": "fixed",   "actor_name": "MiniMax Code", "created_at": "2026-12-06 23:01", "detail": "Finish with the account opened by this request." },
        { "action": "passed",  "actor_name": "Cursor",       "created_at": "2026-12-06 23:05", "detail": "All resume tests pass." }
      ]
    }
  ],
  "timeline": [
    { "seq": 3, "actor": "Claude Code", "created_at": "2026-12-06 19:52", "user_opinion": "Finish the two parts left undone.", "body": "Doing them now." }
  ]
}
```

[Back to Contue](../README.md)
