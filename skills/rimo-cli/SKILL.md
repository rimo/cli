---
name: rimo-cli
description: Use the `rimo` CLI to interact with the Rimo platform — list/read/search meeting notes, transcripts, and documents, ask AI questions across them, see a meeting's video (frames, storyboards, clips), create notes (from markdown or by transcribing a local audio or video file) or append markdown sections to them. Trigger when the user mentions Rimo, asks about meeting notes/minutes/transcripts/documents stored in Rimo, or invokes `rimo` directly.
---

# rimo CLI Skill

This skill teaches AI coding agents (Claude Code, Codex, and others) how to use the [`rimo` command-line tool](https://github.com/rimo/cli) to access [Rimo](https://rimo.app) meeting notes, transcripts, documents, and AI-powered Q&A — all from the terminal.

`rimo` is purpose-built for both humans and AI agents:

- **JSON-first** on stdout (a few narrow plain-text exceptions, see §3 below).
- **Errors are JSON too**, on stdout — the exit code tells success from failure, and the error's `code` says what went wrong.
- **Field filtering** (`--fields`, `--excludes`) is a first-class feature so responses stay small.
- **`--dry-run`** simulates writes without side effects.

If anything below is out of date with the installed binary, prefer `rimo <command> --help`.

---

## Using this skill

This skill works with any AI agent that can read markdown documentation and execute shell commands.

### With Claude Code

**Recommended — install the `rimo` plugin.** It ships this skill in one step:

```
/plugin marketplace add rimo/cli
/plugin install rimo@rimo
```

Or drop the skill file in manually — Claude Code auto-discovers skills placed in
either of these locations:

```bash
# Project-local (recommended for team-shared usage — commit to your repo)
mkdir -p .claude/skills/rimo-cli
curl -fsSL https://raw.githubusercontent.com/rimo/cli/main/skills/rimo-cli/SKILL.md \
  -o .claude/skills/rimo-cli/SKILL.md

# Or user-global (available across all your projects)
mkdir -p ~/.claude/skills/rimo-cli
curl -fsSL https://raw.githubusercontent.com/rimo/cli/main/skills/rimo-cli/SKILL.md \
  -o ~/.claude/skills/rimo-cli/SKILL.md
```

Then just ask naturally in Claude Code:

> "Summarize my Rimo notes from this week"
> "Find my Rimo notes about the Q3 release plan"

Claude Code loads the skill automatically when it detects a Rimo-related request.

### With Codex (or other AI agents)

For agents that don't auto-load skills, point them at this file at the start of a session:

```bash
# Hand the skill to the agent as context
cat ~/.claude/skills/rimo-cli/SKILL.md
```

Or include the contents of this file in the agent's system/initial prompt. Any agent that can run shell commands and read documentation can follow the operating manual below.

### Prerequisites

Make sure `rimo` is installed and you have an authenticated session:

```bash
# Install
curl -fsSL https://rimo.app/cli/install.sh | sh

# Authenticate — opens your browser, token is saved securely in the OS keyring
rimo auth login

# Verify
rimo auth status
```

---

# Agent operating manual

Everything below is intended for the AI agent driving the CLI.

## 1. Check before doing anything

```bash
rimo version          # confirm the binary exists, see the installed version
rimo auth status      # confirm there is an authenticated account
```

If `rimo` is not on `PATH`, stop and tell the user to install it:

```bash
curl -fsSL https://rimo.app/cli/install.sh | sh
```

(Or download the archive for their OS/arch from <https://github.com/rimo/cli/releases>, verify it against the published `checksums.txt`, and put `rimo` on their `PATH`.) Do not try to install it silently.

## 2. Authentication

The recommended way to authenticate is `rimo auth login`. It opens the browser, completes a secure consent flow, and stores the token in the OS keyring. Tokens auto-refresh transparently on every call, so the agent does not need to manage refresh.

### Recommended: `rimo auth login` (browser-based)

In an interactive session with a user present, it is fine to run `rimo auth login` yourself — just walk the user through it. The flow:

1. You run `rimo auth login`.
2. The CLI opens the user's default browser to authorize this CLI.
3. The user signs in if needed and approves the request.
4. On success the CLI prints a JSON line to stdout (`{"status":"logged_in", ...}`), stores the token in the OS keyring, and sets the new account as active. You can proceed with the original task.

If the user is on a machine without a usable browser (SSH, container, headless CI), run `rimo auth login --no-browser` instead: the CLI prints a URL, the user opens it on any other device, approves, and pastes the short code from the page back into the terminal.

If `rimo auth login` takes more than ~10 minutes the code expires — re-run if the user is still with you.

When to instead ask the user to run it themselves:

- **Non-interactive agent run** (no human attached to relay the stderr code) — `rimo auth login` will hang. Bail out and tell the user.
- **User declines** — never push.

### Token resolution order (first hit wins)

1. `--account <alias>` flag → keyring
2. `active_account` in `~/.config/rimo/config.yaml` → keyring
3. Otherwise the command exits 2 with a JSON `auth_error` on stdout — run `rimo auth login` (or ask the user to)

### If already authenticated

Just use it. `rimo auth status` confirms which account is active and its `token_status` (`valid` / `expiring_soon` / `expired` / `unknown`). Tokens auto-refresh transparently on each call.

### Other account ops (only when the user asks)

```bash
rimo auth status                    # JSON list of accounts + token_status
rimo auth switch <alias|email|org>  # change active account
rimo auth logout [--account <id>]   # revoke + remove
```

## 3. Output contract

| Surface           | Format             |
|-------------------|--------------------|
| Success (default) | JSON on stdout     |
| Errors            | JSON on stdout (always, regardless of mode) |
| `rimo version`    | Plain text on stdout |
| `rimo upgrade`    | Plain text on stdout; progress on stderr |
| `rimo note get --full` (and the deprecated `--transcript / --document / --meeting-chat / --document-id`) | Plain text on stdout |
| `rimo note transcript get` (without `--format json`) | Plain text on stdout |
| `rimo note document get` (without `--format json`) | Markdown on stdout |
| `rimo note chat get` (without `--format json`) | Plain text on stdout |
| `rimo note asset get` (without `--json`) | Markdown on stdout |
| `rimo note ask <question>` | Plain text on stdout (streamed); `Sources:` / `Fetch a note:` blocks follow |

Everything you pipe to `jq` is safe **except** the plain-text exceptions above. For plain-text modes, treat stdout as opaque markdown/text.

## 4. Error format

Any failure writes a JSON error to **stdout** and exits non-zero:

```json
{ "code": "validation_error", "message": "unknown flag: --bogus" }
```

**Branch on `code` (and the exit code), never on `message`.** `message` is for
the user; `details` (optional) carries structured data whose shape depends on
`code`.

| Exit | `code` | What to do |
|------|--------|------------|
| 4 | `validation_error`, `unknown_command` | Fix the command or input and retry. `details` names what was wrong (for `unknown_command`, `details.suggestion`). |
| 2 | `auth_error` | No usable credentials: ask the user to run `rimo auth login` (or set `RIMO_API_KEY`). Do not retry. |
| 2 | `permission_denied` | The token is not allowed. If `details.required_scopes` is present, tell the user which scope to grant. Do not retry. |
| 2 | `feature_disabled` | The feature has been turned off for the user's organization, or for the note's organization (e.g. note media). Tell the user; only that organization's admin can turn it back on. Do not retry. |
| 3 | `not_found` | Wrong ID, or not visible to this user. Re-list (`rimo note list`, …) to find the right one. |
| 1 | `conflict` | The resource's state blocks the request (e.g. a locked note). Report it; do not loop. |
| 1 | `rate_limit_exceeded` | The user's daily cap on reading note contents is used up, or (for the note media commands) a media quota named by `details.limit_scope`. It resets at the time in `message` / `details.reset_at`: do not retry before then; tell the user, and use metadata-only `rimo note get <id>`, `note list` or `note search` meanwhile. |
| 1 | `rate_limited`, `server_error`, `network_error` | Transient: retry once after a pause. For a write, check whether it already took effect before retrying. |
| 1 | `error`, `api_error` | Report `message` to the user. |

When the API returns its own error type, `code` is that value and the exit code
follows the HTTP status (`400` → 4, `401`/`403` → 2, `404` → 3, others → 1). An
unfamiliar `code` is therefore still classified by its exit code.

## 5. Commands you can use today

### `rimo note list`

```bash
rimo note list                                  # notes owned by the authenticated user
rimo note list --attended                       # notes the user attended
rimo note list --team <id>                      # a team's notes across all members
rimo note list --today                          # notes held today (JST)
rimo note list --week                           # notes held in the trailing 7 days (JST)
rimo note list --team <id> --since 2026-06-01 --until 2026-07-01  # held_at range
rimo note list --updated-since 2026-06-08       # changed since last sync (incremental)
rimo note list --page-size 50
rimo note list --attended --page-size 50 --page-token "<cursor>"
rimo note list --fields id,title,created_at     # smaller payload
```

- `--team <id>` lists a team's notes across all members (you must be a member). Get IDs from `rimo team list`.
- `--since`/`--until` filter by meeting time (`held_at`, falling back to creation time); `--updated-since` filters by update time. Dates are `YYYY-MM-DD` (JST) or RFC3339; `--until` is exclusive. `--attended` cannot combine with `--team` or the date filters.
- `--today`/`--week` are JST shortcuts that expand into `--since`/`--until` (today, or the trailing 7 days). They cannot be combined with `--since`/`--until`, with each other, or with `--attended`.
- All modes are cursor-paginated via `--page-size` / `--page-token`.
- Response shape: `{ "notes": [...], "next_page_token": "..." }`. Loop until `next_page_token` is empty when you need everything.

### `rimo note get`

Default mode = metadata JSON (backend gets `meta=true`, so it's cheap).

**Note ID or Rimo link.** `rimo note get` takes the note ID or a Rimo link to the note, in every mode below. When the user pastes a link, pass it as is (quote it — it may contain `?`):

- `https://rimo.app/notes/<note_id>` — a note link. Used as `<note_id>`, no extra request.
- `https://rimo.app/shares/<token>` — a share link.
- `https://rimo.app/notes/<token>?shared=true` — an older share link, still in older emails and calendar events.

A share link carries a token, not the note ID — never pass the token on its own, and never guess the note ID from it. `rimo note get` resolves the link to its note and reads it with the user's own permissions: the link gives no access by itself, so a note the user cannot view fails as usual (`permission_denied`, exit 2). A share link that does not exist or was disabled is `not_found` (exit 3, `share link not found or disabled`). Any other `http(s)` URL (another Rimo environment, `www.`, a deeper path) is `validation_error` (exit 4, `link not recognized: …`) and nothing is sent: check the link with the user rather than editing it into a note ID. Other query parameters and `#…` are ignored.

**Next steps.** In metadata mode a `Next:` block on stderr lists `rimo note get <note_id> --full`, `rimo note transcript get <note_id>` and `rimo note document list <note_id>`, with the resolved note ID even when you passed a link. stdout stays pure JSON. They are options, not steps to run in turn: `--full` and `transcript get` each count toward the daily note-read limit (`document list` does not), so run only the one the task needs.

**Other commands that take a link the same way:** `rimo note transcript get`, `rimo note document list|get`, `rimo note chat get`, `rimo note asset list`, `rimo note asset get` and the note media commands (`rimo note frames`, `storyboard`, `clip`, `media-usage`). Pass the link as is there too, with the same errors; their saved file names and output use the resolved note ID, never the token.

**Every other `rimo note ...` command takes the raw note ID only** — `note append` and `note asset upload`. For those, get the ID with `rimo note get '<link>' --fields id` (the `note.id` in the output), or, for a plain note link, take the path segment after `/notes/`. To avoid resolving a share link again on every call, you may also do this once and pass the note ID to the commands above.

```bash
rimo note get <note_id>                        # metadata JSON
rimo note get <note_id> --fields id,title      # filter the metadata JSON
rimo note get <note_id> --full                 # plain text: header + transcript + primary document, attachments shown where they are placed
rimo note get <note_id> --full --timestamps    # same, transcript lines prefixed "[HH:MM:SS] " (elapsed from recording start)
```

`--fields` / `--excludes` cannot be combined with `--full` (exit 4): its output is text. For JSON use the metadata, `rimo note get <note_id>`, or a command below with `--format json`.

To read one part of a note, use its own command (sections below):

```bash
rimo note transcript get <note_id>             # plain text: "Speaker: content" lines
rimo note document list <note_id>              # JSON list of the note's documents, without bodies
rimo note document get <note_id> [doc_id]      # markdown: the primary document, or that one
rimo note chat get <note_id>                   # plain text: "[HH:MM] sender: text" Zoom/Meet chat
```

**Deprecated `note get` flags — don't use them.** They still work and print what they printed before, but write a `Deprecated:` notice to stderr and will be removed: `--transcript` → `note transcript get` (`--timestamps` works there too), `--document` → `note document get <note_id>`, `--document-id <doc_id>` → `note document get <note_id> <doc_id>`, `--list-documents` → `note document list`, `--meeting-chat` → `note chat get`. If a script or the user's instructions use one, the notice on stderr is not an error (exit 0).

When the user asks "summarize this Rimo note", the cheapest correct flow is usually:

```bash
rimo note get <note_id> --full     # one call, header + transcript + primary document as text
```

`--full` starts with a header (`# <title>`, then `Note:`, `Held at:` start–end in JST and duration, `Folder:` the folder ID, `Participants:`, and `Documents:` every document with its ID, the primary one marked `primary`), then a `--- transcript ---` section, then `--- document: <title> (primary) ---` with the primary document's body. Only the primary document's body is there: read another one with `rimo note document get <note_id> <document_id>`, taking the ID from the `Documents:` line. If the document list cannot be read, the `Documents:` line is left out and a `warning:` line goes to stderr.

In `--full`, each attachment appears where it was placed in the document, pointed at its asset ID with its summary as the link title: `[report.pdf](<asset_id> "<summary>")` for a file, `![photo.png](<asset_id> "<summary>")` for an image (no title when there is no summary yet). Attachments the document does not place are listed in a final `## Attachments` section: `- <name> (<asset_id>, <size>[, image])`, plus the summary on the next line. An image saved without its asset ID (older documents) is linked only when its file name identifies one attachment; otherwise it stays `<img … src="">` / `![name]()`, and the section starts with a `>` line saying images in the document could not be matched — an image attachment listed there may be one of them. If the attachments cannot be listed, the note still prints and a `warning:` line goes to stderr. When the task may depend on them, follow **Using a note's attachments** below.

### `rimo note transcript get`

Prints a note's transcript: one `Speaker: content` line per speech segment (content only when the speaker is unknown). Consecutive segments of one speaker are not merged; a note without a transcript prints nothing.

```bash
rimo note transcript get <note_id>                          # plain text: "Speaker: content" lines
rimo note transcript get <note_id> --timestamps             # same, prefixed "[HH:MM:SS] " (elapsed from recording start)
rimo note transcript get <note_id> --timestamps=clock       # same, prefixed with the clock time in JST (meeting start time + elapsed; the meeting start time is normally when the recording started, so the times are off if it was changed); write it with "="
rimo note transcript get <note_id> --format json            # JSON {note_id, segments: [{start_time, end_time, speaker_uuid?, speaker_name?, content}]}
rimo note transcript get <note_id> --format json --fields speaker_name,content   # filter each segment
```

- `--pretty` is the same as `--format text` here.
- Rejected before any request: `--format json` with `--pretty` or `--timestamps` (JSON already has `start_time` / `end_time` in ms), and `--fields` / `--excludes` without `--format json`.
- It counts toward the daily note-read limit, like `note get --full`.
- Errors: `403` (no access), `404` (unknown note), `429` (daily limit reached).

### `rimo note document list`

Lists a note's documents as JSON `{documents: [{id, note_id, title, primary, locale?, category?, template_mode?, custom_template_id?, created_at, updated_at}]}` — without their bodies (`export_markdown`), so it stays small. Use it to find a document ID; the primary minutes document has `primary: true`.

```bash
rimo note document list <note_id>                      # JSON, no bodies
rimo note document list <note_id> --fields id,title,primary
```

- Only the documents you can read are listed; `documents` is `[]` when there are none.
- It does not count toward the daily note-read limit.
- Read a body with `rimo note document get` (below). The deprecated `note get --list-documents` still returns every body.
- Errors: `403` (no access), `404` (unknown note).
- A `Next:` line on stderr gives the `rimo note document get <note_id> <doc_id>` command for the primary document (or the first one when none is primary). stdout stays pure JSON.

### `rimo note document get`

Prints one document as markdown: `# <title>`, a blank line, then the body. Without a document ID it prints the note's primary document.

```bash
rimo note document get <note_id>                      # markdown: the primary document
rimo note document get <note_id> <doc_id>             # markdown: that document (IDs from `note document list`)
rimo note document get <note_id> <doc_id> --format json --fields id,title,export_markdown   # JSON {document: {...}}
```

- A note without a primary document is `not_found` (exit 3); pick a document ID with `rimo note document list`.
- `--pretty` is the same as `--format text` here. Rejected before any request: `--format json` with `--pretty`, and `--fields` / `--excludes` without `--format json`.
- It counts toward the daily note-read limit.
- Errors: `403` (no access to the note), `404` (unknown note or document, or a document you cannot read), `429` (daily limit reached).

### `rimo note chat get`

Prints the Zoom / Google Meet chat of the meeting a note was recorded from, each message as `[HH:MM] sender: text` (HH:MM in JST) — the same lines as the deprecated `note get --meeting-chat`. A line break inside a message is printed as a space, so each message is one line.

```bash
rimo note chat get <note_id>                          # plain text, oldest message first
rimo note chat get <note_id> --format json --fields sender_name,text,sent_at   # JSON {web_meeting_chat_messages: [...]}
```

- A note whose meeting chat was not captured prints nothing (exit 0); with `--format json`, `web_meeting_chat_messages` is `[]`.
- `--pretty` is the same as `--format text` here. Rejected before any request: `--format json` with `--pretty`, and `--fields` / `--excludes` without `--format json`.
- It counts toward the daily note-read limit, like `note get --full`.
- Errors: `403` (no access to the note), `404` (unknown note), `429` (daily limit reached).

### `rimo note search`

Find notes by semantic similarity (default), or by keyword and attribute filter. Returns JSON in the same `{notes, total_count}` shape as `rimo note list` — use this when you want a *list of candidate notes*. Use `rimo note ask` when you want a synthesised answer instead.

```bash
rimo note search "release plan"                                # semantic (default)
rimo note search "release plan" --limit 5                      # cap semantic results
rimo note search "release" --mode=filter --per 5 --content-type transcripts
rimo note search "release" --mode=filter --team T_abc123       # keyword, scoped to a team
rimo note search --mode=filter --team T_abc --since 2026-04-01 # filter-only browse (query omitted)
rimo note search "release" --fields id,title | jq '.notes'
```

Flags:

| Flag             | Mode     | Meaning                                                                 |
|------------------|----------|-------------------------------------------------------------------------|
| `--mode`         | both     | `semantic` (default, meaning-based) or `filter` (keyword and/or attribute search + pagination). |
| `--limit`        | semantic | Max results (defaults to server-side).                                  |
| `--page`         | filter   | 1-based page number (defaults to 1).                                    |
| `--per`          | filter   | Page size (defaults to 10, max 100).                                    |
| `--content-type` | filter   | Restrict to `all`/`transcripts`/`headings`/`annotations`/`title`/`document`. |
| `--team`         | filter   | Restrict to one or more teams (repeatable / comma-separated; IDs from `rimo team list`). |
| `--participant`  | filter   | Restrict to notes with these participant user IDs (repeatable / comma-separated). |
| `--note-tag`     | filter   | Restrict to notes with these tag IDs (repeatable / comma-separated).    |
| `--since`        | filter   | Only notes held on or after this date (`YYYY-MM-DD` as JST, or RFC3339). |
| `--until`        | filter   | Only notes held before this date (same formats as `--since`).           |

In `--mode=filter` the query argument is optional — omit it to browse by filters alone. Passing a filter-only flag with `--mode=semantic` is rejected with an error. A hit carries `id` plus whatever the search index returned: both modes populate `title`, `held_at`, `created_at`, and filter mode adds `owner_name` and `snippet`. In `--mode=filter` `total_count` counts the whole result set, not just this page; in `--mode=semantic` it is the number of notes returned. A `Fetch a note:` hint is written to **stderr** so stdout stays pipe-clean for `| jq`.

### `rimo note ask`

The only command that calls the LLM. Streams a synthesised plain-text answer drawn from the user's notes.

```bash
rimo note ask "what did we decide about Q3 pricing?"
rimo note ask "今週の議事録を要約して"
```

No flags — the model is fixed server-side. Output structure:

```
<streamed plain-text answer, multiple lines>

Sources:
  - <note_id>  <title>
  - <note_id>  <title>

Fetch a note:
  rimo note document get <note_id>    # markdown
  rimo note transcript get <note_id>  # speaker: text
  rimo note get <note_id>             # metadata JSON
  other IDs in this result: <id> <id> ...
```

Inline `[xxxxx]` chunk-ref citations the model emits are stripped from the visible answer — treat the `Sources:` block as the canonical citation surface. Pipe the IDs from there into `rimo note get` when the user wants to drill in.

**Choose between search and ask:**

- `rimo note search` — when the user would open the returned notes one by one and read them.
- `rimo note ask` — when the user wants a *single answer* extracted from across notes.

### `rimo note create` — writes

Creates a note with no recording attached, plus a primary document for editing — or, with `--media-file`, a note transcribed from a local audio or video file. **Only run this when the user explicitly asks to create a note.** Requires a token with the `notes:write` scope.

```bash
rimo note create                                          # empty, auto-titled note
rimo note create --title "Blog draft" "# Intro"           # seeded with markdown
rimo note create --markdown-file draft.md --team team_abc  # from a file, in a team
cat draft.md | rimo note create --markdown-file -          # from stdin
rimo note create --title "Blog draft" --dry-run            # preview, creates nothing
rimo note create --media-file standup.m4a                  # transcribe a local recording
rimo note create --media-file call.mp4 --locale en-US --title "Kickoff"
```

- Markdown comes from the positional argument **or** `--markdown-file` (`-` = stdin), never both. Omit it for an empty note.
- Other flags: `--title` (defaults to a timestamp), `--team` (ID from `rimo team list`; omit for a personal note), `--locale` (e.g. `ja-JP`).
- Response shape: `{ "note": {...}, "document": {...} }`. **Keep both IDs** — `rimo note append` needs the note ID *and* the document ID.
- Errors: `400` (bad body, unsupported `locale`, disabled channel), `403` (not a member of that team).

**From a recording: `--media-file <path>`.** Use it when the user asks to transcribe, or make a note from, an audio or video file on their computer (5 GB or less). The file is uploaded to Rimo and transcribed into a new note.

- Not with markdown content (positional argument or `--markdown-file`). `--title` defaults to the file name; `--team` works as above; `--locale` is the transcription language.
- `--template <id>` picks the summary template (custom template ID); only with `--media-file`.
- The command returns as soon as transcription has started — it does **not** wait for the transcript. The output is `{ "note": {...} }` with no `document` yet: the summary is written after transcription. Tell the user it is processing; read it later with `rimo note get <note_id>` / `rimo note transcript get <note_id>`.
- Transcription is requested once. After a `server_error` or `network_error`, check `rimo note list` for the new note **before** running the command again, so the file is not transcribed twice. `409` means that upload was already used for a note.
- The file, `--team` and `--locale` are checked before anything is uploaded. `--dry-run` uploads nothing and starts no transcription.

### `rimo note append` — writes

Merges markdown into an existing note's document as a new section, preserving heading and list structure. **Only run this when the user explicitly asks to add content to a note.** Requires edit access to the note and the `notes:write` scope.

```bash
rimo note append <note_id> <document_id> $'## Action items\n- Ship the release notes'
rimo note append <note_id> <document_id> --markdown-file section.md
rimo note append <note_id> <document_id> --position start "## Summary"   # prepend
rimo note append <note_id> <document_id> "## Notes" --dry-run            # preview
```

- The markdown is **required** — positional argument or `--markdown-file` (`-` = stdin), not both.
- Get the document ID from `rimo note document list <note_id>` (or from `note create`'s output).
- `--position` is `end` (append, the default) or `start` (prepend).
- Response shape: `{ "document": {...} }` — check `export_markdown` to confirm what landed.
- Errors: `400` (empty markdown, bad `--position`), `403` (no edit access), `404` (unknown note/document), `409` (note or document locked).

Both write commands support `--dry-run`, which returns a mocked response and sends no request. Use it to show the user what would happen when you're unsure.

### `rimo note asset list`

Lists the file attachments — uploaded files and images embedded in the body — referenced by a note's documents.

```bash
rimo note asset list <note_id>                          # every document on the note
rimo note asset list <note_id> --document-id <doc_id>    # one document only
rimo note asset list <note_id> --fields id,name          # smaller payload
```

- Without --document-id, lists attachments across every document on the note; with it, scopes to one (get document IDs from `rimo note document list <note_id>`).
- Response shape: `{ "assets": [...] }`. Each attachment carries `summary_status`: `completed` (it also carries `summary`), `pending` / `processing` (try again later), `failed` (the latest analysis failed), or `none` (no summary for now — not proof one will never appear: a newly uploaded attachment can show `none` before it moves to `pending` / `processing`; the file type may also not be analyzed, nothing readable was found, or the image was skipped because the note already has the maximum number of analyzed images (200)). `summary` is present exactly when `summary_status` is `completed` — never guess one. Attachment analysis is enabled for selected organizations only; elsewhere every attachment stays `none`, so tell the user summaries are not available rather than that the file is empty.
- Errors: `403` (no access to the note), `404` (unknown note/document).

### `rimo note asset get`

Shows one attachment as Markdown: its details and analysis state, `## Summary`, then `## Content` with the extracted text exactly as stored (including `<!-- @loc page_from=… page_to=… -->` page markers you can cite).

```bash
rimo note asset get <note_id> <asset_id>                        # Markdown
rimo note asset get <note_id> <asset_id> --json --excludes content   # JSON metadata + analysis only
```

- Get `<asset_id>` from the note's `--full` output (the link target of an attachment reference, or the id in `## Attachments`) or from `rimo note asset list <note_id>`.
- A quoted note above the content states anything incomplete: `Not analyzed`, `Analysis pending` / `Analysis in progress` (try later), `Not supported`, `Not analyzed` for a `skipped` image (`error_code` `image_limit_reached`: the note already has the maximum number of analyzed images (200); its `summary_status` is `none`), `Analysis failed`, `Partial coverage`, `Unread visuals` (with pages), `Truncated` (content cut at 1 MiB). Tell the user about these instead of treating the content as complete.
- Read-only: it never starts or re-runs an analysis. It counts toward the daily note-read limit, like `note get --full`.
- `--json` returns `{asset, analysis, content, content_size_bytes, content_truncated}`; `--fields` / `--excludes` select those top-level keys.
- Errors: `403` (no access), `404` (unknown note, or an attachment that `note asset list` does not show), `429` (daily limit reached).

### Using a note's attachments

Notes often carry attachments (reports, slides, spreadsheets, screenshots) that the meeting relies on. When a task uses a note as context, also use the attachments the task depends on:

1. Read the note: `rimo note get <note_id> --full`.
2. Find the attachments. In the document, a file reads `[name](<asset_id> "<summary>")` and an image `![name](<asset_id> "<summary>")`, at the place the user put it; the text around it says what it is for. Attachments the document does not place are in the final `## Attachments` section. The link target is an asset ID, not a path or URL — don't try to open or download it; read it with the CLI.
3. Decide which attachments the task needs, from the user's request, the text around each reference and its summary. A reference with no title has no summary yet; `rimo note asset list <note_id>` shows each attachment's `summary_status`.
4. Read each one you need in full: `rimo note asset get <note_id> <asset_id>`. Use its `## Content` in your answer, and cite the `<!-- @loc … -->` page markers when you quote it.
5. If what you read is not enough, or contradicts the note, read the next most relevant attachment.

Rules:

- A summary is a short overview for choosing what to read. For figures, dates, names, quotes or anything you must verify, read the full content — never answer those from a summary alone.
- Don't read every attachment by default. Read the ones the task needs; each `note asset get` counts toward the daily note-read limit.
- Say you checked an attachment's contents only if `note asset get` returned them. If you only saw its summary, say so.
- When `note asset get` reports a notice (`Analysis pending` / `Analysis in progress`, `Analysis failed`, `Not analyzed`, `Not supported`, `Partial coverage`, `Unread visuals`, `Truncated`), tell the user what could not be read instead of filling the gap. `pending` / `processing` can be retried later; `none` can also mean a just-uploaded attachment whose analysis has not started yet.

### `rimo note asset upload`

Uploads a local file and inserts it into a note's document as an image or file, in one step (create the asset, upload the bytes, attach it).

```bash
rimo note asset upload <note_id> <file>                              # attach to the primary document
rimo note asset upload <note_id> <file> --document-id <doc_id>       # attach to one exact document instead
rimo note asset upload <note_id> <file> --alt "..." --position start
rimo note asset upload <note_id> <file> --section-title "Architecture" --position start   # right after that heading
```

- Omit `--document-id` to attach to the note's primary document (created if missing). Pass it to target one exact document instead — that document must already exist, with no fallback to the primary one.
- The MIME type is always auto-detected from the file extension — there is no override flag. Other flags: `--name` (defaults to the file's base name), `--alt`, `--width`, `--height`, `--position` (`start`/`end`, default `end`).
- `--section-title <heading>` makes `--position` relative to that heading's section: `start` right after the heading, `end` (default) at the end of the section including its subsections. The backend does the heading matching: exact and case-sensitive (`Backend` and `backend` differ), surrounding spaces and leading `#` ignored, and with duplicate headings the first one is used. No match is a `404` and the document is unchanged.
- If more than one heading matches `--section-title`, the upload still succeeds (exit 0, unchanged JSON on stdout) and stderr gets one line: `warning: Multiple headings named "<title>" were found. The attachment was placed relative to the first matching heading.` Check the placement if the duplicate matters; re-running attaches the file again.
- Max file size: 10MB for images, 100MB for other files — rejected locally before any request; the backend enforces the same limit as the final authority.
- The placement flags are also checked before the asset is created, so a refused value never leaves an uploaded file behind: `--width`/`--height` 1–10000, `--alt` and `--section-title` at most 1000 characters, a non-empty `--position` `start` or `end`, a given `--section-title` (empty included) must have text after surrounding spaces and leading `#` are removed, and a given `--document-id` must not be blank, `.` or `..` (omit it for the primary document).
- Response shape: `{ "asset": {...}, "document": {...} }`.
- `--dry-run` only simulates the create-asset request — the upload and attach steps need a real signed URL and asset ID a client-side simulation can't produce.
- Errors: `validation_error` (exit 4, no request sent) for an unsupported file type, an oversized file or a placement flag value above; from the backend: `400` (also exit 4, e.g. `--name` over 255 characters), `403` (no edit access, or uploads disabled for the org), `404` (unknown note, `--document-id` not on/accessible on the note, or no heading matching `--section-title`), `409` (note or document locked).

### Seeing a note's video: `rimo note storyboard` / `frames` / `clip` / `media-usage`

Read-only. On for every organization by default; if the user's organization admin (or, for a note of another organization, that organization's admin) has turned note media off, every call fails with `feature_disabled` (exit 2) — tell the user, do not retry.

```bash
rimo note media-usage <note_id>                                   # has_video, duration, quotas left (consumes none)
rimo note storyboard <note_id> --from 10:00 --to 11:30 -o board.jpg   # one grid image of a range (<= 120 s)
rimo note frames <note_id> --at 00:12:34.3215 --at 754400 --output-dir frames   # exact frames as JPEG files
rimo note frames <note_id> --at 12:34 --offset-frames 1             # step one frame forward
rimo note clip <note_id> --range 10:00-10:30 -o clip.mp4            # mp4 (or --format audio → m4a), <= 120 s in total
```

- Times are milliseconds (decimals allowed) or `HH:MM:SS(.fff)` / `MM:SS(.fff)`, sent exactly: the frame for `t` is the one on screen at `t`.
- Look over a range with `storyboard` first, then fetch exact moments with `frames`. Then open the saved image files (the JSON on stdout has each one's path in `file`) to see them. You cannot watch a clip; `clip` is for handing a file to the user or another tool.
- Quotas: a note counts once a day against 20 media notes/day (separate from the note-read cap); frames and clip time have per-note daily budgets; 20 media requests/minute and 300/day. `limit: 0` in a counter means no limit. Check `media-usage` before bulk work.
- `clip` prints a download URL valid for 15 minutes (`clip.url`); with `-o` it also saves the file (`clip.file`). If that download fails, the JSON still prints with `clip.download_error` and the exit code is 1.
- `--dry-run` is refused. On a `504`, retry with fewer times / a shorter range / a smaller `--count`, not the same request.

### `rimo version` / `rimo upgrade`

Plain text. `rimo upgrade` downloads the latest release over HTTPS and verifies its checksum before replacing the binary — no GitHub login or extra tooling is required, and there is no flag to pin or downgrade. It installs only a release newer than the running version: when the latest release is older, it prints `Already on …, which is newer than the latest release (…). Nothing to install.` and changes nothing. Do not run `rimo upgrade` autonomously — let the user trigger it.

### `rimo team list`

```bash
rimo team list                                     # all teams in your org
rimo team list --page-size 20 --page-token "<cursor>"
rimo team list --fields id,name                    # smaller payload
rimo team list --include-organization              # also the org's own folder
```

- Cursor-paginated via `--page-size` / `--page-token`.
- Response shape: `{ "teams": [...], "next_page_token": "..." }`. Loop until `next_page_token` is empty when you need all teams.
- `--include-organization` also returns the organization's own folder — a real folder whose `id` is the organization's id. It is left out by default, and `category` (`team` or `organization`) tells the two apart. It is added to the **first page only**, so that page carries one row more than `--page-size`.
- Requires an org account — returns an empty list or 403 for personal workspace tokens.

### Support under development

The following commands are planned but not yet available — support is under active development. If the user asks for one of these, let them know it is coming soon and avoid calling them:

- `rimo note delete`, `rimo note share`
- `rimo team create`, `rimo team delete` (and other team write operations)
- `rimo user *`
- `rimo transcribe *`
- `rimo commands` (introspection)

## 6. Global flags — use these to keep responses small

| Flag         | Use                                                                       |
|--------------|---------------------------------------------------------------------------|
| `--fields`   | `""` (all), `"compact"` (long strings → `"[omitted]"`), or `"f1,f2,..."` |
| `--excludes` | Drop noisy fields (e.g. `transcript,document_markdown`) — applied after `--fields` |
| `--dry-run`  | Simulate a write. `note create` / `note append`: a mocked response, no request sent |
| `--account`  | Override default account                                                  |
| `--pretty`   | Human-readable tables instead of JSON — **for people, not for you**; see below |

```bash
rimo note list --fields compact
rimo note list --fields id,title,created_at
rimo note list --excludes transcript,document_markdown
```

**Do not pass `--pretty` when you are the one reading the output.** It renders a
terminal table sized to the current window, which means values get truncated to
fit and the layout is not a stable contract. Parse the JSON instead, and narrow
it with `--fields`. Suggest `--pretty` only when the user says they want to read
the result themselves — e.g. "just show me my meetings this week" — and then
give them the command to run rather than running it and relaying the table.

## 7. Recipes

**"List my recent notes":**

```bash
rimo note list --fields id,title,created_at | jq '.notes[:10]'
```

**"Show the transcript of note X":**

```bash
rimo note transcript get <note_id>
```

**"Summarize note X":** fetch transcript + document, then summarize from the text yourself.

```bash
rimo note get <note_id> --full
```

**"What meetings did I attend last week?":** the CLI does **not** interpret relative dates — you must convert "last week", "yesterday", etc. into absolute `YYYY-MM-DD` values yourself (using today's date from your context), then filter with `jq`.

```bash
# Step 1: compute the absolute date range from today.
#   Example — if today is 2026-05-28 (Thu), "last week" spans 2026-05-18 (Mon) → 2026-05-24 (Sun).
# Step 2: pull the attended notes and filter on created_at.
rimo note list --attended --page-size 50 --fields id,title,created_at \
  | jq '.notes[] | select(.created_at >= "2026-05-18" and .created_at < "2026-05-25")'
```

The same pattern works for any time range — always substitute the absolute start/end dates, never pass relative phrases to `jq` or the CLI.

**"Find me notes about X":** prefer search (cheap, list back) over ask (LLM, single answer).

```bash
rimo note search "<topic>" --fields id,title
```

**"Find notes from the <team-folder name> folder":** a team-folder name shown in the app
(e.g. "Voicy_Public_Recordings"; users may also say "room" or "channel") is a **team name**,
not searchable text — passing it to `note search`'s free-text `query` silently returns
unrelated notes, not an error. Resolve the name to a team id via `rimo team list`, then
filter by `--team`.

```bash
rimo team list --fields id,name | jq '.teams[] | select(.name | test("<room name>"; "i"))'
rimo note search --mode=filter --team <team_id> --fields id,title,held_at             # browse, newest first
rimo note search "<topic>" --mode=filter --team <team_id> --fields id,title,held_at   # keyword search within the room
```

If the user instead pastes a `https://rimo.app/channels/<id>_team` URL, the team id is the
`<id>` segment directly — no need to call `rimo team list`.

**"What did we decide about X across all our meetings?":** this is the ask case.

```bash
rimo note ask "<question>"
```

## 8. Things NOT to do

- ❌ Don't run `rimo auth login` in a non-interactive context (CI, headless, no human attached) — it blocks on Enter and a browser flow. In an interactive session it's fine; see §2.
- ❌ Don't hit the Rimo backend with raw `curl` — use `rimo`. The CLI handles token resolution, refresh, and error normalization.
- ❌ Don't assume `note delete` / `note share` / `team create` / `team delete` / `user *` / `transcribe *` work — support is still under development. (`rimo team list` is available.)
- ❌ Don't ignore the exit code. JSON on stdout + nonzero exit = error, not data.
- ❌ Don't pipe `note get --full` / `note ask` / `note asset get` (without `--json`) / `note transcript get` / `note document get` / `note chat get` (without `--format json`) / `version` / `upgrade` into `jq` — those are plain text on stdout.
- ❌ Don't use the deprecated `note get` flags (`--transcript`, `--document`, `--document-id`, `--list-documents`, `--meeting-chat`) — use `note transcript get`, `note document get`, `note document list` and `note chat get`.
- ❌ Don't try `--yes` or any confirmation-skip flag — they don't exist. Safety is enforced via token scopes.
- ❌ Don't create or modify notes on your own. `rimo note create` and `rimo note append` write to the user's workspace — run them only on an explicit request, and prefer `--dry-run` first when the target is ambiguous.
- ❌ Don't run `rimo upgrade` on your own — let the user decide when to update.
- ❌ Don't pass relative dates ("last week", "yesterday") to `jq` filters or CLI flags — convert to absolute `YYYY-MM-DD` first.

## 9. When in doubt

```bash
rimo --help
rimo <command> --help
rimo <command> <subcommand> --help
```

Every command supports `--help` and follows the conventions above.
