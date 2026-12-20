# Changelog

All notable changes to the Rimo CLI are documented here. This project follows
[Semantic Versioning](https://semver.org/).

## v1.3.2

### Added

- `rimo note get` and the `rimo mcp` tools `note_get` and `note_read` now also take a Rimo link to the note instead of its ID: a note link (`https://rimo.app/notes/<note_id>`), a share link (`https://rimo.app/shares/<token>`), or an older share link (`https://rimo.app/notes/<token>?shared=true`). A share link is resolved to its note, which is read with your own permissions — the link does not give access by itself. A share link that does not exist or has been disabled is reported as `not_found` (exit code 3). Any other `http(s)` URL, such as a link from another Rimo environment, is refused before any request as `validation_error` (exit code 4), with a message listing the accepted forms. Other commands still take the note ID.
- The other `rimo mcp` tools that take a note ID (`note_list_participants`, `note_list_documents`, `note_get_document`, `note_get_meeting_chat`, `note_list_assets` and `note_get_asset`) now take the same Rimo links as `note_get` and `note_read`, so an AI agent can pass a link it was given to any of them.
- `rimo note transcript get`, `rimo note document list`, `rimo note document get`, `rimo note chat get`, `rimo note asset list`, `rimo note asset get`, `rimo note frames`, `rimo note storyboard`, `rimo note clip` and `rimo note media-usage` now take the same Rimo links as `rimo note get`, with the same errors, so you no longer need `rimo note get '<link>' --fields id` first. The files `rimo note frames` and `rimo note storyboard` save are named after the note's ID, never after a share link's token. `rimo note append` and `rimo note asset upload` still take the note ID.
- `rimo note transcript get <note_id>` — print a note's transcript, one `Speaker: content` line per segment, with the speaker names resolved by Rimo and without word-level data. `--timestamps` prefixes each line with `[HH:MM:SS]`, the time elapsed from the start of the recording, and `--timestamps=clock` with the clock time in JST, counted from the meeting start time. `--format json` prints the segments as JSON (`start_time`, `end_time`, `speaker_uuid`, `speaker_name`, `content`), and `--fields` / `--excludes` then select the fields of each segment. Like `rimo note get --full`, it counts toward the daily limit on reading note contents.
- `rimo note document list <note_id>` — list a note's documents (ID, title, primary, locale and dates) without their bodies, so the output stays small however long the documents are. Only the documents you can read are listed. `--pretty` prints a table, and `--fields` / `--excludes` select the fields of each document. It does not count toward the daily limit on reading note contents. `rimo note get --list-documents` is unchanged and still includes every body.
- The `rimo mcp` tool `note_list_documents` takes an optional `include_body`; `false` lists the documents without their bodies.
- Next-step hints on stderr. `rimo note get <note_id>` (metadata) now prints a `Next:` block after the JSON with the commands that read the note (`rimo note get <note_id> --full`, `rimo note transcript get <note_id>` and `rimo note document list <note_id>`), and `rimo note document list <note_id>` prints `rimo note document get <note_id> <document_id>` for the primary document (or the first one when none is primary). stdout is unchanged, in JSON and with `--pretty`, so scripts that read it are not affected. Nothing is printed when the command fails or the note has no documents.
- `rimo note document get <note_id> [document_id]` — print one document as markdown (`# title`, then the body), the note's primary document when no document ID is given. `--format json` prints the document as JSON, and `--fields` / `--excludes` then select its fields. Like `rimo note get --document`, it counts toward the daily limit on reading note contents.
- `rimo note chat get <note_id>` — print the Zoom / Google Meet chat of the meeting a note was recorded from, each message as `[HH:MM] sender: text` with the time in JST, the same as `rimo note get --meeting-chat`. `--format json` prints the messages as JSON, and `--fields` / `--excludes` then select the fields of each message. Like `rimo note get --meeting-chat`, it counts toward the daily limit on reading note contents.
- Note media — see a meeting's video. `rimo note storyboard <note_id>` saves one image of evenly spaced exact frames over a range (up to 120 seconds); `rimo note frames <note_id>` saves the exact frames shown at given times (up to 10) as JPEG files, with `--offset-frames` to step frame by frame; `rimo note clip <note_id>` joins up to 10 ranges of the video (mp4) or audio (m4a) into one clip of up to 120 seconds and prints a download link valid for 15 minutes (`-o` also saves it); `rimo note media-usage <note_id>` shows the quotas left. Times are milliseconds or `HH:MM:SS(.fff)` and are never rounded. The same features are available as the MCP tools `note_get_storyboard`, `note_get_frames`, `note_get_clip` and `note_media_usage`, in `rimo mcp`, the hosted MCP server and the Claude Desktop extension. Note media is on for every organization; an organization's admin can turn it off, and then these commands and tools fail with `feature_disabled` (HTTP 403, exit code 2). A note counts once a day against a media limit of 20 notes per day, separate from the note-read limit; frames and clip time also have per-note daily budgets, and media requests are limited to 20 per minute and 300 per day — see [Commands](docs/en/commands.md#rimo-note-frames).
- `rimo note create --media-file <path>` — make a note from an audio or video file on your computer (5 GB or less): the file is uploaded to Rimo and transcribed into a new note. The command prints the note as soon as transcription has started; it does not wait for the transcript. `--title`, `--team` and `--locale` apply, and the new `--template` picks the summary template. See [Commands](docs/en/commands.md#rimo-note-create).
- `rimo note asset list`, `rimo note asset get` and `rimo note asset upload` — work with the files attached to a note. `list` shows each attachment with a short summary when there is one, `get` prints one attachment's analysis and extracted text as Markdown (`--json` for JSON), and `upload` adds an image, a PDF or an Office file to a document, at its start or end or in the section named by `--section-title`. `upload` needs the `notes:write` scope, and `get` counts toward the daily note-read limit. Summaries and extracted text are available in selected organizations only for now. See [Commands](docs/en/commands.md#rimo-note-asset-list).
- The MCP tools `note_list_assets` and `note_get_asset` list a note's attachments and read one attachment's analysis and extracted text, in `rimo mcp`, the hosted MCP server and the Claude Desktop extension.
- The MCP tool `note_read` takes an optional `offset`, so an AI agent can read a long note in parts. When the text is cut, the result says which `offset` to continue from.

### Changed

- `rimo note get --full` now starts with a short header — title, note ID, held-at time and duration in JST, folder ID, participants, and every document with its ID (the primary one marked) — followed by a `--- transcript ---` section and a `--- document: <title> (primary) ---` section with the primary document. The document no longer starts with a `# <title>` line. `--fields` / `--excludes` with `--full`, which used to be ignored, are now rejected with exit code 4. The `rimo mcp` tool `note_read` with `format: full` is unchanged.
- An out-of-range page size or result count on `rimo note list`, `rimo team list` and `rimo note search` is now rejected before the command sends any request, as `code: "validation_error"` with exit code 4, instead of being silently replaced with the default (a negative `--page-size`, `rimo note search --limit 0`) or clamped to 100 (`rimo note search --per` over 100). A very large `rimo note search --page`, which could return wrong results or an empty list instead of an error, is now rejected before any request (anything above 10000). `--page-size 0` still lets the server pick the default.
- **Exit codes and error codes now tell you what went wrong.** Every failure used to exit with 1 and `code: "error"`. A wrong command, flag or input now exits with 4 (`validation_error`, or `unknown_command` with a suggestion for a mistyped command), missing or refused credentials and permissions with 2 (`auth_error`, `permission_denied`), and something that does not exist with 3 (`not_found`). Other failures still exit with 1, with a code such as `network_error`, `rate_limited` or `server_error`. Success is still 0, so a script that checks for zero or non-zero keeps working; one that checks for exactly 1, or for `code: "error"`, needs an update. See [Output & errors](docs/en/output-and-errors.md#exit-codes).
- `rimo note get --full` and the MCP tool `note_read` with `format: full` now show the note's attachments: in place where the document has them, with their summary when there is one, and the rest in a final `## Attachments` section.
- `rimo mcp` tools now reject an argument name they do not know, and list the names they accept. Such an argument used to be ignored.
- The Claude Code plugin's bundled skill now passes Rimo links as they are to `rimo note get` and the other commands that take them, instead of cutting the note ID out of them — run `/plugin update rimo` to pick it up.
- The Claude Code plugin's bundled skill now covers the note media commands and the `feature_disabled` error — run `/plugin update rimo` to pick it up.
- An invalid `--fields` value (a name with characters other than letters, digits, and underscores) is now rejected before the command sends any request to Rimo, as `code: "validation_error"` with exit code 4. It used to be reported as `code: "error"` with exit code 1, after the request had already been sent, so every command that changes something had already made its change: for example `rimo note create`, `rimo note append`, `rimo note asset upload`, `rimo auth logout`, and `rimo auth switch`.
- The same check now covers commands that print plain text, such as `rimo version --fields bad-name`, which used to ignore the value and succeed, and every `rimo mcp` tool that takes a `fields` parameter. `rimo mcp` and `rimo upgrade` given an invalid `--fields` now refuse to start instead of running.
- A note, document or asset ID that is blank, `.` or `..`, or contains `/`, is now rejected before the command sends any request, as `code: "validation_error"` with exit code 4. Such an ID used to be sent and could reach a different API route. `rimo mcp` tools reject the same values in their ID arguments. A Rimo note or share link given to `rimo note get` or to a `rimo mcp` tool that takes a note ID is still accepted, and the note ID it resolves to is checked the same way.
- `--pretty` now shows every timestamp in Japan time (JST, UTC+9) and marks its column header or label, as in `HELD AT (JST)`. It used to show each time in the zone the API sent, without naming it, so a meeting time in UTC could appear next to a creation time in JST. JSON output is unchanged.
- A mistyped subcommand under a command group, such as `rimo note serch`, `rimo team lst` or `rimo auth stats`, now fails as `code: "unknown_command"` with exit code 4, like a mistyped top-level command, with a suggestion when one is close and the group's help on stderr, also when a flag follows the name (`rimo note serch q --limit 5` used to blame `--limit`). It used to print the group's help and exit 0. `rimo help` fails the same way for a topic that is not a command (`rimo help nope`, `rimo help note serch`) instead of exiting 0. A group run alone (`rimo note`) and `rimo help note` still print the help; `rimo note help` is now a mistyped subcommand. A flag mistake under a group also prints that command's help on stderr. An invalid `--fields` value given to a group (`rimo note --fields a-b`) and `rimo auth --dry-run` are now rejected with exit code 4 instead of printing the help. `details.suggestion` is now the name that starts with what was typed, or else the closest one, at the top level too: `rimo nute` suggested `auth` and now suggests `note`.
- `-h`/`--help` no longer takes the word after it as its value. `rimo note --help asset list` now prints the help of `rimo note asset list` (it printed the help of `rimo note list`), `rimo --help --fields id` prints the help instead of failing with `unknown command "id"`, and `rimo -h nope` fails as `code: "unknown_command"` with exit code 4, like `rimo nope`, instead of printing the help. `rimo help note serch --zz` now reports the mistyped `serch`, as `rimo note serch --zz` does, instead of the flag.
- When none of the `--fields` names is in the response, a `warning:` line on stderr now says so and lists the fields its records have. stdout and the exit code are unchanged.
- `rimo upgrade` now installs only a release newer than the version you run. When the latest release is older, it prints `Already on <version>, which is newer than the latest release (<version>). Nothing to install.` and exits with 0; when the latest release's tag is not a full version (`v1.2.3`, optionally with a prerelease suffix), it fails and installs nothing. The update notice follows the same rule.
- `rimo auth logout` now revokes the session on the Rimo server, so the saved tokens stop working. If that fails, or the saved session cannot be read, a `warning:` line on stderr says so; the account is still removed and the exit code is 0.
- The MCP tools `note_list_participants`, and `note_get` with `meta: false`, no longer return meeting participants' email addresses. Names and IDs are unchanged, and so is the output of `rimo note get`.
- Commands start faster: the check for a new version no longer delays every command. `rimo note get --transcript`, `rimo note get --full` and the MCP tool `note_read` send one request fewer per transcript.

### Deprecated

- The `rimo note get` flags that print one part of a note are deprecated and will be removed in a later release: `--transcript` (use `rimo note transcript get <note_id>`), `--document` (use `rimo note document get <note_id>`), `--document-id <document_id>` (use `rimo note document get <note_id> <document_id>`), `--list-documents` (use `rimo note document list <note_id>`) and `--meeting-chat` (use `rimo note chat get <note_id>`). They still work: what they print on stdout and the exit code are unchanged, but each one given writes one line to stderr, such as `Deprecated: "rimo note get --transcript" will be removed. Use "rimo note transcript get <note_id>".` They are no longer listed in `rimo note get --help`. `--full` and `--timestamps` are not deprecated. The new commands take the same Rimo links as `rimo note get`. The fetch hints printed by `rimo note ask` and `rimo note search` now suggest the new commands.

### Fixed

- Terminal control characters in note text written by other people are no longer printed. This covers the transcript, document and meeting-chat text of `rimo note get`, `rimo note transcript get`, `rimo note document get` and `rimo note chat get`, the answer and sources of `rimo note ask`, and the `rimo mcp` tool `note_read`. Such characters could clear the screen or change colors in your terminal.
- A line break inside a transcript segment, a chat message, a name or a title is now printed as a space in the same text output, so it can no longer start a line that looks like another speaker, another message or a heading. The line breaks of a document are kept.
- On Windows, `rimo auth login` could not sign in: the browser received a cut-off sign-in URL and showed a `redirect_uri` error. When the browser cannot be opened at all, on any system, the command now says so and asks you to copy the URL into a browser or rerun with `--no-browser`, instead of waiting without a word.
- `rimo auth login` on Linux without a display (`DISPLAY` and `WAYLAND_DISPLAY` unset), or inside a Docker container, now uses the paste-code sign-in of `--no-browser` instead of waiting for a browser that cannot reach it.
- `rimo auth switch <email> --org <name>` switched to one of the matching accounts at random when more than one matched the organization name. It now fails with `validation_error` (exit code 4), lists the matching accounts, and leaves the active account unchanged.
- `rimo` no longer reads the `APP_ENV` environment variable. When another tool had set it, for example in a project's `.env` file or in CI, your saved login, `RIMO_API_KEY` or `RIMO_TOKEN` could be sent to another server. A saved login is now only sent to the server it was made on.
- `rimo auth login` is harder for other programs on the same computer to interfere with: a request to its local sign-in address without the right `state` is ignored instead of ending the sign-in, and on macOS and Linux the sign-in URL is no longer visible in the browser launcher's command line.

## v1.3.1

### Added

- `--pretty` — show results as human-readable tables (lists) or aligned key/value blocks (single records) instead of JSON. JSON stays the default. IDs are never shortened, so you can still copy them into the next command.
- `rimo note get --timestamps` — prefix each transcript line with `[HH:MM:SS]`, the time elapsed from the start of the recording. Works with `--transcript` and `--full`.
- `rimo mcp` `note_read` — a new optional `timestamps` parameter adds the same `[HH:MM:SS]` prefix to transcript lines.
- `rimo team list --include-organization` — also return your organization's own folder. Its `category` tells it apart from teams.
- New guides for using Rimo in Gemini, Genspark, Notion, and Slack, and a response reference describing the output of every command.

### Changed

- Rimo Voice is now Rimo. The CLI help, the MCP server name, and the Claude Desktop extension and Claude Code plugin descriptions use the new name.
- `rimo` and `rimo --help` show a new banner based on the new Rimo logo.
- The Claude Desktop extension uses the new Rimo logo as its icon.
- `rimo mcp` now explicitly marks every tool as read-only and non-destructive, so MCP clients can apply settings such as "always allow read-only tools" correctly.
- The Claude Code plugin's bundled skill now covers `--pretty`, `--timestamps`, and `--include-organization` — run `/plugin update rimo` to pick it up.

### Fixed

- The Claude Desktop extension now lists the `note_read` tool. It was already available but missing from the extension's tool list.

## v1.3.0

### Added

- `rimo note create` — create a note from the CLI, with an editable document
  created alongside it. Seed it with markdown from an argument, a file, or
  standard input, and set the title, team, and locale. Needs a token that is
  allowed to write notes.
- `rimo note append` — merge markdown into a note's document as a new section,
  either at the end or at the start. Heading and list structure is preserved.

### Fixed

- `rimo auth login` now tells you how to authenticate with a personal API key
  when your system has no usable keyring (for example a container or a headless
  Linux machine), instead of failing with an unclear error.

### Changed

- The Claude Code plugin's bundled skill now covers the two write commands —
  run `/plugin update rimo` to pick it up.

## v1.2.2

### Added

- **Claude Desktop extension** — install `rimo` in Claude Desktop with one
  click. The extension bundles the CLI binaries, so you can connect Rimo in
  Claude Desktop without touching a terminal.
- `rimo note list --today` / `--week` — list notes held today or this week
  (JST) without typing out a date range.
- `rimo mcp` `note_read` — read a note's contents as text or markdown directly
  from MCP clients, instead of fetching raw JSON.

### Changed

- `rimo mcp` tools now have clearer English titles and "when to use"
  descriptions, so MCP clients present them better.

### Fixed

- `rimo mcp` `note_get` now returns a note's metadata only by default, instead
  of pulling its full contents unexpectedly.

## v1.2.1

### Added

- Personal API key authentication — set `RIMO_API_KEY` to a `rimo_pat_…` key to
  use the CLI without a browser login (ideal for headless and CI use). See the
  personal API key guide.
- `rimo note search` — new filters in filter mode: `--team`, `--participant`,
  `--note-tag`, and `--since` / `--until` for a date range.
- `rimo note get --meeting-chat` — fetch the in-meeting chat (Zoom / Google
  Meet) for a note.

### Fixed

- The `rimo mcp` server now marks `note_ask` and `note_semantic_search` as
  read-only, so MCP clients correctly show that they make no changes.

## v1.2.0

### Added

- Claude Code plugin — install the `rimo` agent skill in one command with
  `/plugin marketplace add rimo/cli`, then `/plugin install rimo@rimo`.
- `rimo note list` — new filters: `--team` lists a team's notes across its
  members, and `--since` / `--until` / `--updated-since` filter notes by date.

## v1.1.0

### Added

- `rimo team list` — list the teams you belong to (paged automatically for
  large accounts).
- Windows installation support — you can now install rimo on Windows via
  PowerShell. See the installation guide for the command.

### Fixed

- `rimo upgrade` now retries automatically when a download is interrupted, so a
  brief network problem no longer makes the upgrade fail.
- `rimo auth` commands now show a clear error when `--dry-run` is used, since
  that option does not apply to them.

## v1.0.1

### Fixed

- `--fields` and `--excludes` now apply consistently across every command,
  including `rimo note search`. List and object responses keep their metadata
  (e.g. `total_count`) while the records inside are filtered.
- `rimo auth status` now refreshes renewable tokens before reporting, so an
  account whose session is still valid is shown as `valid`.

## v1.0.0

Initial public release.

### Added

- `rimo auth login` / `logout` / `switch` / `status` — browser-based login
  with credentials stored in your OS keyring.
- `rimo note list` — list your notes (`--attended` for notes you participated in).
- `rimo note get` — fetch a note by ID (metadata, transcript, or document).
- `rimo note search` — find notes by semantic similarity or keyword.
- `rimo note ask` — ask a question and get an AI-synthesised answer from your notes.
- `rimo version` — print the CLI version.
- JSON-first output with `--fields` / `--excludes` filtering and `--dry-run`.
- Install script: `curl -fsSL https://rimo.app/cli/install.sh | sh`.
