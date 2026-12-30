# Contue

English · [简体中文](README.zh-CN.md)

**Let different agents track the same issue: latest description, per-point status, change history.**

Maybe you often switch between agents to talk through the same topic. You ask an agent to sum it up, and by now you're used to copying and pasting, or writing a Markdown file to hand off to the next one.

That's neither efficient nor easy to follow. With Contue, you can track a topic as one issue. Every issue has its own number (say, Q12). With the plugin installed, your agents automatically add the relevant discussion as comments on that issue. When you move to the next agent, give it the number and it picks up from there.

You can also have an agent consolidate past discussion into an updated issue description at any time, so whoever takes over doesn't have to dig through old comments. And when you do want to look back, the full history is still there.

Results don't have to be buried in one long summary either. Turn on “Log results” in Settings, and your agents record them point by point. Each point has its own status, managed by a state machine: done, passed review, problem found, fixed. Open the issue and you see which ones still need attention.

Work handed to subagents is written back to the issue the same way, instead of disappearing into a chat. For UI changes, an agent can take before-and-after screenshots, draw boxes around the problem and the change, and attach them to the issue so you can compare and approve them.

Reading and writing issues does cost extra tokens, so Contue keeps that down in a few ways:

1. **Only what changed:** Each agent has its own ledger ID. Reading the same issue again before its context is compacted returns only the changes; after compaction it returns everything again.
2. **No rereading consolidated content:** Comments already folded into the description aren't handed to the next agent one by one.
3. **Nothing written twice:** In the Mac app, for agents that support hooks, the agent's reply is captured directly, with no extra tool call.

Contue works through a local MCP server or a cloud HTTP MCP server. Install the Mac app to use it locally: free, no account required, and your records stay on your computer by default. If you use cloud agents, web chats, or don't have a Mac, sign up and connect to the cloud.

Works with Claude Code, Codex, Cursor, and more. Download: [getcontue.com/download](https://getcontue.com/download) (the Mac app requires Apple silicon and macOS 15 or later) · [Website](https://getcontue.com)

https://github.com/user-attachments/assets/7e303297-bb08-483d-a939-4d5e2d4d9d41

<img src="assets/shot-issue.png" alt="An issue with its description, results and timeline" width="900">

A real project takes many rounds of discussion, changes and checking, and more than one agent works on it. The usual problems:

- One piece of work is spread across several chats, and only you know where it stands.
- Switching agents means copying the context again, or saving it to Obsidian first and moving it over.
- The process goes unrecorded. What is recorded is a wall of text where finished and verified look the same.
- The agent reports it done, and nobody has verified it.
- Weeks later, there is no way to find out why it was decided that way.

Contue is issue tracking for AI agents. One piece of work, one issue. Agents record decisions, changes and check results as they work, and every change can be traced to who made it and when. Over time, these records become the project's memory.

## How it works

A Skill tells your agent when to read an issue and how to record on it. A hook that runs when the agent finishes answering writes the discussion to the timeline (over the cloud, or in tools without that hook, the agent writes the comment with an MCP tool call instead). Issues and results are created through MCP tools.

To start: connect your agent, say *"Create an issue for this"*, and carry on talking. Later, in any connected agent: *"Work on Q12."*

## Done and verified are recorded separately

In our own project, 1,640 result points have been reviewed, and **one in four was returned at least once.**

<img src="assets/shot-history.png" alt="The history of one result point: written, returned, fixed, passed, returned again, fixed, passed" width="900">

Every result point carries its own status: **✓** done, awaiting review · **✓✓** passed review · **✕** problem found · fixed, awaiting another review.

The point above passed a code review, still failed on a real phone, and was returned.

## Check the UI with screenshots

When the work is on the interface, the agent takes its own screenshot, boxes each problem and describes it. After the fix it captures the page again and boxes what changed. Both sit under the same image number on the issue, so you can compare before and after in one place and sign off quickly.

<img src="assets/before-after-en.png" alt="Before and after on one issue: the boxed problems on the left, the fixed page on the right" width="900">

*A change to Contue's settings window.*

## Group issues under a note

<img src="assets/shot-note.png" alt="A release checklist note with its linked issues" width="900">

Notes hold what stays useful: goals, rules, checklists. Attach issues to a note and each is ticked once it passes. Our pre-release audit was 31 issues under one note.

## Hand work out and keep the results

From any agent's chat, ask it to start another agent on an issue. A subagent's report normally returns only to that chat, where it is soon buried or lost to context compaction. With an issue, the subagent also writes its results there when it finishes: the issue is the board, and every result keeps its status, author and time. Here is one chat working through thirty issues:

<img src="assets/handoff-fan-en.png" alt="One chat hands out 30 issues in 4 batches; each is worked and reviewed by separate subagents, and 12 were returned before passing" width="900">

You can also have a subagent review by a skill of your choice. Its verdict is marked on each point: passed, or returned with the reason.

*Starting a subagent requires its command-line tool on your machine.*

## Long-term value

<img src="assets/long-term-v3-en.jpg" alt="One question lights up fourteen related issues: some found by search, the rest reached through mentions" width="900">

Decisions and failed attempts stay on the issue, giving your agents a knowledge base for RAG (retrieval-augmented generation): they retrieve the issues related to a question, then read back through them to reconstruct what happened.

Above is one search over our own issues: **blue** came back as search results; **copper** were not in the top 15 and were reached by following mentions.

- **Mentions are automatic:** write another issue's number and that issue gets a backlink with the quote.
- **Search by meaning (optional):** runs on your Mac (needs Ollama) and also covers past agent sessions.
- **Related issues (optional):** offered to the agent when you send a message, in Claude Code, Codex, Antigravity and Z Code.

## Built with Contue

<img src="assets/shot-board.png" alt="The Contue project’s own board: all 1,192 issues, filtered by state" width="900">

From September to December 10, 2026, the Contue project itself recorded 1,192 issues. Claude Code, Codex, Cursor, Grok Build, Antigravity, OpenCode and Z Code have all written to them.

Three of them: [a screenshot check](examples/settings-screenshot-check.md) · [a fix that was returned and redone](examples/resumable-upload.md) · [a decision that came back six weeks later](examples/old-decision-comes-back.md).

## Good to know

- **Tokens:** the Skill takes up context, and reading and recording issues use tokens too.
- **Record marks:** answers end with one line. The hook writes everything above it to the timeline, together with your own message, with no extra tool call. For several issues, write `〔recorded Q4,Q5〕`. If a mark is malformed, you are told on the next turn.

  ```
  〔recorded Q12〕
  ```

## Install

### Mac app

[Download](https://getcontue.com/download) (Apple silicon, macOS 15 or later), then open **Settings → Connect agents → Local**.

### Cloud

For cloud agents, web chats, and machines without the Mac app. Register with an email; 100 MB of space is included. The auto-recording hooks come with the Mac app; over the cloud, the agent writes comments and results through MCP tool calls.

**Coding agents: install the plugin** (connection and Skill in one step).

```
# Claude Code
/plugin marketplace add GetContue/contue
/plugin install contue-cloud@getcontue

# Codex
codex plugin marketplace add GetContue/contue
codex plugin add contue-cloud@getcontue
```

Cursor: add this repository as a plugin source, then install `contue-cloud`.

**Web chats (ChatGPT, Gemini and others) or tools without plugin support: connect MCP on its own.** Add `https://getcontue.com/mcp`, sign in and approve, then upload the [Skill](https://getcontue.com/skills/contue-cloud.zip) so the agent records on its own initiative.

Use the plugin or the direct connection, not both. Where no browser is available to sign in, such as a remote server or cloud container, use a device code or an access token; to upload attachments from there, add `getcontue.com` to the network allowlist. See the [docs](https://getcontue.com/docs).

## Data, pricing and source

- With the Mac app, issues stay on your Mac until you turn on Contue Cloud and choose what to sync.
- Local use is free with no account. Signing up includes 100 MB of cloud space; paid plans differ only in space and will open later.
- The iPhone board app is on the App Store; a web version will be built according to demand.
- This repository holds the plugins (MIT licensed): install `plugins/contue-cloud/` from here. `plugins/contue/`, the local plugin, **ships with the Mac app, so you don't need to install it from here.**
- We plan to open-source the full Mac app later.

[Data model](docs/data-model.md) · [Docs](https://getcontue.com/docs) · [Pricing](https://getcontue.com/pricing) · [Privacy](https://getcontue.com/privacy) · [Terms](https://getcontue.com/terms)

## Team

Contue is built by the Contue team, who use it every day to build Contue itself.

Contact: [support@getcontue.com](mailto:support@getcontue.com)
