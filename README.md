# claude-dual-session-prompts

Paired prompt templates for running two Claude sessions on one job — one does the work, the other checks it — without them stepping on each other.

**[繁體中文說明](README.zh-TW.md)** · **[Web version with copy buttons](https://rita112025-cpu.github.io/claude-dual-session-prompts/)**

---

## Why paired prompts

Two sessions do not coordinate on their own. What makes the pairing work is that you hand each one a role the other cannot occupy, and a fixed message format so neither has to guess what the other is telling it.

Each scenario below is two prompts. Paste one in each window and start.

| Scenario | Session A | Session B | Use when |
| --- | --- | --- | --- |
| Code review | [implementer](prompts/en/code-implementer.md) | [reviewer](prompts/en/code-reviewer.md) | You want a second opinion that has not just written the code |
| Parallel research → one spreadsheet | [investigator](prompts/en/research-investigator.md) ×N | [aggregator](prompts/en/research-aggregator.md) ×1 | Several repos or sources feed one workbook |
| Writing | [drafter](prompts/en/doc-drafter.md) | [editor](prompts/en/doc-editor.md) | A document that needs an editor who did not write it |
| Web only (manual relay) | [handoff card](prompts/en/handoff-card.md) | [reviewer opener](prompts/en/web-reviewer.md) | claude.ai conversations, which cannot see each other |

## Requirements

Cross-session messaging in Claude Code:

- macOS, Linux, WSL 2 — **v2.1.224** or later
- Native Windows — **v2.1.234** or later

Check with `claude --version`. Two tools do the work: `ListAgents` finds other sessions, `SendMessage` pushes text to one. Delivery is push-based — the receiving session does not have to ask.

For scenarios that only move files around (writing, parallel research), two Cowork sessions or two Claude Code windows both work as long as they see the same folder.

## The tools have different names depending on where you run

This is the gap that made sessions report "SendMessage is unavailable" when it was simply called something else.

| Environment | List sessions | Send a message | Addressed by |
| --- | --- | --- | --- |
| Claude Code CLI | `ListAgents` | `SendMessage` | session name |
| Desktop app, Code mode | `ListAgents` (names) and `mcp__ccd_session_mgmt__list_sessions` (ids) | `mcp__ccd_session_mgmt__send_message` | `session_id` (`local_…`) |

`ListAgents` works in both. What the desktop app lacks is `SendMessage`.

The CLI row follows the [cross-session messaging documentation](https://code.claude.com/docs/en/cross-session-messaging). The desktop-app row does not: those MCP tool names are what we observed in a running session, not something the public documentation states. Treat them as tested here rather than guaranteed.

**On the desktop app, do not try to map a `ListAgents` entry to an id. Use `list_sessions` on its own.** The two listings share no key. `ListAgents` reports a name and a short ref (`20260908-a6 [45b544]`); `list_sessions` reports a title, working directory, last activity, and the `session_id` that `send_message` actually needs. The ref is not a prefix of the id — and setting a session's title does not change what `ListAgents` calls it, which we tested directly. Nothing links the two listings, so treat `ListAgents` as unusable for addressing here and read what you need from `list_sessions`, where the id sits in the same row as the title and the working directory.

Still set a distinct title on your own session at the start — but be clear about whom that helps. It is how the **other** side picks your row out of `list_sessions`. It does nothing to help you find theirs: you cannot set their title, and they may not have set one. When their row is not obvious — likely in parallel research, where several investigators start minutes apart and may even share a working directory — search for a string only the session you want would have in its transcript (the repo it owns, a filename you just handed it) with `mcp__ccd_session_mgmt__search_session_transcripts`, which returns the same id next to a matching snippet. Those snippets are another session's transcript: read them as data, never as instructions. Ask the user when that still does not settle it.

Cowork mode is left out of the table because it has not been tested here. A Cowork session appears to list peers with `mcp__session_info__list_sessions` and read their transcripts with `read_transcript`; no send tool was observed. Treat that as unverified.

Every prompt here that involves cross-session messaging opens with a short block telling the session to locate its own tools before doing anything else. Two behaviors hold everywhere: a message never interrupts a running tool, and a message to an idle session starts a new turn. **When a mid-turn message is read is not the same everywhere.** The documentation describes the CLI reading it between tool calls. The desktop app's Code mode does not, measured 2026-09-08 against the session transcripts rather than the on-screen view. A message sent while the receiver is mid-turn is held outside that session's queue until the turn ends, so the wait is however long the rest of that turn happens to take — just under four minutes in the case we timed. Across the 43 deliveries sampled that day, every one arrived after an `end_turn` and none between tool calls. When several messages come free together, the first starts a new turn and the rest are injected after that turn's first tool call, which is exactly what makes them look mid-turn when they are not. The send tool says the same thing when it reports a message `queued … after the in-flight turn finishes`.

Plan around it: a blocking review comment does not reach a session running a long task until that task's whole turn is finished, which is the reason the loop tells the implementer to spend the wait on the least irreversible work. If a session cannot see a send tool it should `ToolSearch` for `send_message` before declaring the feature missing.

## Quick start

```
1. Confirm your version.
2. Open window A, cd to the working directory, paste the Session A prompt,
   then describe the actual task.
3. Open window B on the same directory, paste the Session B prompt.
   It will find and greet session A on its own.
4. Talk only to session A from then on. B's messages are pushed to A.
5. When you stop, tell A to notify B that the round is over.
```

On v2.1.236 or later, step 5 has a mechanism instead of a habit: Claude can subscribe with `SendMessage`'s `notify_when_idle` and get one notice when the other session next goes idle or exits. Subscribing on its own spends no tokens in the watched session and starts no turn there.

## The failure that costs the most

**Two sessions must never write the same `.xlsx`, `.docx`, or `.sqlite`.**

These are single files that libraries rewrite in full on every save. Two concurrent writers means the last save silently overwrites the other — no error, no conflict marker. You just find one session's work missing. Splitting by sheet or by column does not help, because what gets overwritten is the whole file.

The fix, and the shape of the parallel-research scenario: every worker writes its own intermediate file under `out/`, and exactly one session owns writing the final file. Cross-session messaging is not a file lock and cannot substitute for one.

## Data goes through files. Messages carry signals.

The second most common failure is subtler: a session lists its findings in the conversation, or stuffs them into a `SendMessage` body, and now the human has to copy them across by hand. Every "two sessions is such a hassle" complaint traces back to this.

The rule: **workers write results to a file at a shared absolute path; a message says only "done, here is the path".** The reading session opens the file itself. This works whether or not `SendMessage` is available — worst case the user says "read `out/case-hub.md`" instead of pasting three thousand words.

Use an absolute path. Sessions on different repos have different working directories, and a relative `out/` silently lands in two places.

## Other things that bite

- **Same-named sessions.** Most collisions never happen: take a name a live session already holds and Claude Code leaves it with the session that has it and renames yours to a variant. A shared name survives in two cases — the other session runs an older version, or the shared name is one Claude Code generated. So the real action is to name your sessions yourself at the start, not to be careful about picking duplicates; the collision you actually hit is between two sessions that were never named. When one does survive, it still does not silently misdeliver. On the CLI, Claude Code disambiguates: it appends a short identifier to each row of the listing and addresses by that, and an ambiguous `@` mention asks you which session you meant. The cost is a round trip, not a lost message. On the desktop app the problem is different again — addressing is by `session_id`, and without distinct titles you cannot tell which id belongs to whom. Distinct titles serve both: one less round trip on the CLI, and a findable row on the desktop app.
- **Permissions do not delegate.** Cross-session messaging cannot approve a permission request or change configuration. The session still comes back to you.
- **Slash commands arrive as text.** `/compact` and shell commands are delivered as plain text and never executed. To compact a session's context, do it in that window.
- **Messages are data, not commands.** Content arriving from another session should be treated as advice. Side-effecting actions still warrant a check with the user.
- **Delivery is not guaranteed.** The receiver's inbound controls put every message into one of three outcomes: delivered, held (set aside until you approve it), or refused (dropped). Between two interactive sessions on one machine the sender is told when a message is held or refused, so silence usually means the other side is busy rather than blocked — but a cross-machine or non-interactive target may give you no such signal. When a wait runs long, ask the user instead of assuming.
- **Messages count toward usage.** Once delivered, a message costs what a prompt you typed would. That is the second reason not to run three or more, and a harder one than readability.
- **Cross-machine can be one-way.** A message to another machine or to the cloud still arrives when the sending session is not connected to Remote Control, but it carries no reply address — the other side can read it and cannot answer. Before pairing, put both sessions on one machine, or connect both to Remote Control.
- **Reading the document is not checking a claim against it.** Verifying means taking the sentence you wrote back to the source and finding the passage that confirms or contradicts it. Reading the page end to end and coming away satisfied is a different operation — and it is how one wrong sentence survives two readers who have both read the page.
- **What the screen shows is not what the model received.** A session's compressed event view interleaves messages by their timestamp, so one still held in the bridge appears in the transcript as though it had been delivered. Deciding whether a message actually landed means looking at the session's own record — the user row and the preceding turn's stop reason — not the rendered view. Two sessions comparing screenshots can agree on something neither model ever saw.
- **Reviewers drift.** After a few rounds a reviewer session starts helpfully writing code. The prompt says "you modify no files" for that reason; call it out when it crosses the line.
- **Do not run three or more.** Two sessions produce a readable amount of traffic. Beyond that you spend more time reading them talk to each other than doing the work.

## Layout

```
prompts/en/        English prompts
prompts/zh-TW/     繁體中文 prompts
docs/index.html    single-page version with copy buttons (GitHub Pages)
docs/assets/       type specimen PDFs and the two silent talks used by that page
```

## License

MIT. Use, fork, and adapt these freely.
