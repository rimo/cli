# Response reference

[English](../en/responses.md) | [日本語](../ja/responses.md)

What every `rimo` command returns, field by field. For the commands themselves
(syntax, flags, examples) see [Commands](commands.md); for the output contract
and error format see [Output & errors](output-and-errors.md).

## How to read this page

- **Presence** is either **Always** (the field is in every response) or
  **Optional**. An optional field is **omitted entirely** when it has no value —
  it is not returned as `null` or `""`, so check for the key's presence rather
  than comparing to an empty value. The one exception is
  [`Participant.user_id`](#participant), which is always present but is `""`
  for a speaker with no Rimo account.
- Timestamps are RFC 3339 strings with an explicit offset, for example
  `"2026-07-05T15:45:20.47178+09:00"`. The offset can differ between fields and
  commands (some come in UTC, `Z`), so compare them as instants, not as text.
- Key order is not part of the contract — do not rely on it.

## What each command returns

| Command | Format | Shape |
|---------|--------|-------|
| [`rimo auth login`](commands.md#rimo-auth-login) | JSON | [Login and switch result](#login-and-switch-result) |
| [`rimo auth logout`](commands.md#rimo-auth-logout) | JSON | [Logout result](#logout-result) |
| [`rimo auth status`](commands.md#rimo-auth-status) | JSON | [Auth status](#auth-status) |
| [`rimo auth switch`](commands.md#rimo-auth-switch) | JSON | [Login and switch result](#login-and-switch-result) |
| [`rimo note list`](commands.md#rimo-note-list) | JSON | `{notes: `[Note](#note)`[], next_page_token}` |
| [`rimo note get`](commands.md#rimo-note-get) | JSON | `{note: `[Note](#note)`}` |
| `rimo note get --list-documents` (deprecated) | JSON | `{documents: `[Document](#document)`[]}` |
| `rimo note get --full`, and the deprecated `--transcript` / `--document` / `--meeting-chat` / `--document-id` | Plain text | [Note content](#note-content) |
| [`rimo note transcript get`](commands.md#rimo-note-transcript-get) | Plain text | [Transcript](#transcript) |
| `rimo note transcript get --format json` | JSON | `{note_id, segments: `[Transcript segment](#transcript-segment)`[]}` |
| [`rimo note document list`](commands.md#rimo-note-document-list) | JSON | `{documents: `[Document](#document)`[]}` |
| [`rimo note document get`](commands.md#rimo-note-document-get) | Markdown | `# <title>` and the document body |
| `rimo note document get --format json` | JSON | `{document: `[Document](#document)`}` |
| [`rimo note chat get`](commands.md#rimo-note-chat-get) | Plain text | [Meeting chat](#meeting-chat) |
| `rimo note chat get --format json` | JSON | `{web_meeting_chat_messages: `[Meeting chat message](#meeting-chat-message)`[]}` |
| [`rimo note search`](commands.md#rimo-note-search) | JSON | `{notes: `[Search result](#search-result)`[], total_count}` |
| [`rimo note ask`](commands.md#rimo-note-ask) | Plain text | [Ask answer](#ask-answer) |
| [`rimo note create`](commands.md#rimo-note-create) | JSON | `{note: `[Note](#note)`, document: `[Document](#document)`}` |
| [`rimo note append`](commands.md#rimo-note-append) | JSON | `{document: `[Document](#document)`}` |
| [`rimo note asset list`](commands.md#rimo-note-asset-list) | JSON | `{assets: `[Asset](#asset)`[]}` |
| [`rimo note asset get`](commands.md#rimo-note-asset-get) | Markdown | [Attachment](#attachment) |
| `rimo note asset get --json` | JSON | [AssetDetail](#assetdetail) (one flat record) |
| [`rimo note asset upload`](commands.md#rimo-note-asset-upload) | JSON | `{asset: `[Asset](#asset)`, document: `[Document](#document)`}` |
| [`rimo note frames`](commands.md#rimo-note-frames) | JSON | `{note_id, video, frames: [...], usage}` — each frame's image is saved to a file and its path is in `file` |
| [`rimo note storyboard`](commands.md#rimo-note-storyboard) | JSON | `{note_id, file, width, height, columns, rows, cells: [...], transcript, usage}` — the image is saved to `file` |
| [`rimo note clip`](commands.md#rimo-note-clip) | JSON | `{note_id, clip: {url, expires_at, ranges, duration_ms, format, mime_type, file?}, transcript, usage}` |
| [`rimo note media-usage`](commands.md#rimo-note-media-usage) | JSON | `{note_id, has_video, duration_ms, usage}` |
| [`rimo team list`](commands.md#rimo-team-list) | JSON | `{teams: `[Team](#team)`[], next_page_token}` |
| [`rimo version`](commands.md#rimo-version) | Plain text | One version line |
| [`rimo upgrade`](commands.md#rimo-upgrade) | Plain text | One status line |
| [`rimo mcp`](commands.md#rimo-mcp) | — | An MCP server on stdio, not a data command. See [MCP](mcp.md). |

`rimo login` and `rimo logout` are aliases for `rimo auth login` / `rimo auth
logout` and return the same shapes.

Any command can fail instead, in which case it prints an
[error object](output-and-errors.md#error-format) and exits non-zero, with an
[exit code](output-and-errors.md#exit-codes) that depends on the kind of failure.

## Envelopes

Every JSON response wraps its payload under a
container key, alongside any scalar metadata:

| Envelope | Returned by |
|----------|-------------|
| `{notes: [...], next_page_token: "..."}` | `note list` |
| `{notes: [...], total_count: <int>}` | `note search` |
| `{teams: [...], next_page_token: "..."}` | `team list` |
| `{note: {...}}` | `note get` |
| `{documents: [...]}` | `note document list`, `note get --list-documents` (deprecated) |
| `{note: {...}, document: {...}}` | `note create` |
| `{document: {...}}` | `note append`, `note document get --format json` |
| `{web_meeting_chat_messages: [...]}` | `note chat get --format json` |
| `{accounts: [...], active_account: "..."}` | `auth status` |

`--fields` and `--excludes` apply to the **records inside** the envelope; the
scalar metadata siblings (`next_page_token`, `total_count`, `active_account`)
are always preserved. So `rimo note list --fields id,title` trims each note but
keeps `next_page_token`. See
[Field filtering](output-and-errors.md#field-filtering).

`next_page_token` is a cursor: pass it back as `--page-token` to fetch the next
page, and stop when it is absent.

## Note

Returned inside `{note: ...}` by `note get` and `note create`, and inside
`{notes: [...]}` by `note list`.

| Field | Type | Presence | Description |
|-------|------|----------|-------------|
| `id` | string | Always | The note ID. Pass it to `note get`, `note append`, and the other note commands. |
| `title` | string | Always | The note title. |
| `state` | string | Always | Where the note is in the recording/transcription pipeline. See [Note states](#note-states). |
| `duration` | integer | Always | Media length in **milliseconds**. `0` for notes with no recording. |
| `created_at` | string | Always | When the note was created. |
| `updated_at` | string | Always | When the note was last updated. Filter on this with `note list --updated-since`. |
| `user_id` | string | Optional | ID of the user who owns the note. |
| `organization_id` | string | Optional | ID of the organization the note belongs to. Absent for personal notes. |
| `team_id` | string | Optional | ID of the team the note belongs to. Absent for personal notes. Pass it to `note list --team`. |
| `locale` | string | Optional | Transcription language, e.g. `ja-JP`. |
| `media_type` | string | Optional | Kind of media attached, e.g. `audio`, `none`. |
| `source` | string | Optional | How the note was created, e.g. `none`, `zoom_import`. New values are added as integrations are added. |
| `held_at` | string | Optional | When the meeting took place. Filter on this with `note list --since` / `--until`. |
| `memo` | string | Optional | Free-text memo added to the note. |
| `share_mode` | string | Optional | Link sharing: `nothing` (not shared), `view`, or `edit`. |
| `custom_template_id` | string | Optional | ID of the custom template used for the minutes. |
| `webhook_url` | string | Optional | Webhook called when processing completes. |
| `document_markdown` | string | Optional | The primary document's markdown. See the note below. |
| `tags` | string[] | Optional | Tag names on the note. See the note below. |
| `participants` | [Participant](#participant)[] | Optional | Meeting participants. See the note below. |

**`note list` and `note get` return metadata only.** They never populate
`document_markdown`, `tags`, or `participants`, because loading a note's content
is the expensive part and most callers only need the metadata. To read content,
use `note get --full`, or the command for one part — `note transcript get`,
`note document list`, `note document get`, `note chat get` — which return
[plain text](#plain-text-output) or JSON records.

### Note states

`state` tracks the note through recording, media conversion, and speech
recognition. Treat it as an open set: match the values you care about and handle
unknown ones gracefully, because new states are added as new capture methods
ship.

| State | Meaning |
|-------|---------|
| `NOTE_CREATED` | Note created with no media registered (e.g. by `note create`). |
| `NOT_SCHEDULED` | No bot recording scheduled. |
| `RECORDING_SCHEDULED` | Bot recording is scheduled. |
| `RECORDING_WAITING` | Bot joined the meeting and is waiting to start (e.g. host approval). |
| `RECORDING_STARTED` | Bot recording is in progress. |
| `RECORDING_PAUSED` | Bot recording is paused. |
| `RECORDING_DONE` | Bot recording finished. |
| `RECORDING_FAILED` | Bot recording failed and generally cannot be retried. |
| `MIC_RECORDING_REQUESTED` / `MIC_RECORDING_STARTED` / `MIC_RECORDING_DONE` | Microphone recording not yet started / in progress / finished. |
| `HARDWARE_RECORDING_REQUESTED` / `HARDWARE_RECORDING_STARTED` | Hardware recording not yet started / in progress. |
| `TRANSCRIPTION_DONE` | Real-time transcription finished, but the media has not been uploaded. |
| `MEDIA_PREPARING` | Audio or video is uploading. |
| `VC_WAITING` | Audio uploaded, waiting for permission to process. |
| `VC_REQUESTED` | Media conversion in progress. |
| `VC_ERROR` | Media conversion failed. |
| `ASR_PROCESSING` | Speech recognition in progress. |
| `ASR_ERROR` | Speech recognition failed. |
| `ASR_DONE` | Speech recognition finished — the transcript and minutes are ready. |

## Participant

A meeting participant. Returned inside a [Note](#note)'s `participants` array.

| Field | Type | Presence | Description |
|-------|------|----------|-------------|
| `user_id` | string | Always | The participant's Rimo user ID. Empty when the speaker has no Rimo account. Pass it to `note search --participant`. |
| `id` | string | Optional | Internal participant ID. |
| `name` | string | Optional | Display name. |
| `email` | string | Optional | Email address. |
| `calendar_name` | string | Optional | Attendee name from the calendar event, for notes created from a calendar. |
| `speaker_id` | string | Optional | Diarization speaker identifier, used to attribute transcript lines to this participant. |

## Document

A document (minutes) attached to a note. A note can have several — translations,
different templates — and `primary` marks the canonical one.

Returned inside `{documents: [...]}` by `note document list` (without
`export_markdown`) and `note get --list-documents`, and inside
`{document: ...}` by `note create`, `note append` and
`note document get --format json`.

| Field | Type | Presence | Description |
|-------|------|----------|-------------|
| `id` | string | Always | The document ID. Pass it to `note document get` and `note append`. |
| `note_id` | string | Always | ID of the note this document belongs to. |
| `title` | string | Always | The document title. |
| `primary` | boolean | Always | `true` for the note's canonical minutes document. |
| `created_at` | string | Always | When the document was created. |
| `updated_at` | string | Always | When the document was last updated. |
| `export_markdown` | string | Optional | The document body as markdown. Not returned by `note document list`. |
| `locale` | string | Optional | Document language, e.g. `ja-JP`. |
| `category` | string | Optional | What kind of document it is, e.g. `agenda`, `summary`, `translation`. |
| `template_mode` | string | Optional | Template the document was generated from, e.g. `minutes`. |
| `custom_template_id` | string | Optional | ID of the custom template used. |

**`note get --list-documents` (deprecated) includes every document's full `export_markdown`**, so the
response grows with the note's content — a note with a few translations can run
to tens of kilobytes. When you only need the IDs and titles, use
`note document list`, which lists the documents without their bodies:

```bash
rimo note document list <note_id>
```

## Asset

A file attachment — an uploaded file or an image embedded in the body —
referenced by one of a note's documents.

Returned inside `{assets: [...]}` by `note asset list`, as the single
`{asset: ...}` just-uploaded attachment by `note asset upload`, and as `asset`
in [AssetDetail](#assetdetail) by `note asset get --json`.

| Field | Type | Presence | Description |
|-------|------|----------|-------------|
| `id` | string | Always | The attachment's ID. |
| `name` | string | Always | The file name. |
| `mime_type` | string | Optional | The file's MIME type. Omitted when unknown. |
| `size_bytes` | integer | Optional | File size in bytes. Omitted when unknown — images embedded in the body usually don't carry a size. |
| `uploaded_at` | string | Always | When the file was uploaded. |
| `summary_status` | string | Always | Whether `summary` is available: `none` (no summary for now, and analysis may not have started yet — a newly uploaded attachment can show `none` for a short time before `pending` or `processing`; also used when the file type is not analyzed, nothing readable was found, or an image was skipped because the note reached its analyzed-image limit), `pending` (waiting to be analyzed), `processing` (being analyzed), `completed` (the summary is available) or `failed` (the latest analysis failed; some failures are retried automatically, so it can still change). |
| `summary` | string | Optional | A short summary from the attachment's analysis. Present exactly when `summary_status` is `completed`. |

## AssetDetail

One attachment with its analysis and extracted text. Returned by
`note asset get --json` (without `--json` the same data is printed as
Markdown — see [Attachment](#attachment)). It is one record, so `--fields` /
`--excludes` select its top-level keys (`--excludes content` keeps only the
metadata).

| Field | Type | Presence | Description |
|-------|------|----------|-------------|
| `asset` | [Asset](#asset) | Always | The attachment's details, including `summary` when analyzed. |
| `analysis` | object | Always | The analysis state — fields below. |
| `analysis.status` | string | Always | `none` (not analyzed), `pending`, `processing`, `completed`, `unsupported` (file type not analyzed), `skipped` (the image was not analyzed because the note already has the maximum number of analyzed images (200); `error_code` is `image_limit_reached` and the asset's `summary_status` is `none`), or `failed`. |
| `analysis.error_code` | string | Optional | Why the analysis failed, or `image_limit_reached` for a `skipped` image. |
| `analysis.coverage` | string | Optional | How the text was obtained: `text`, `ocr`, `visual_description`, `partial` (only part of the file could be read), or `none`. |
| `analysis.page_count` | integer | Optional | Number of pages, when known. |
| `analysis.unreadable_page_count` | integer | Optional | Pages that could not be read, when known. |
| `analysis.vision_applied` | boolean | Always | Whether images were read with image recognition. |
| `analysis.unread_visuals` | object | Optional | Images or charts that were not read: `count`, `kinds`, `pages`, and `pages_truncated` (the page list is cut short). |
| `analysis.card` | object | Optional | Present only for a completed analysis: `summary`, `document_type` (omitted when unknown) and `language`. |
| `content` | string | Optional | The extracted text as Markdown, exactly as stored, including `<!-- @loc page_from=… page_to=… -->` page markers. Absent when there is none yet. Can be present for a failed analysis. |
| `content_size_bytes` | integer | Optional | Size of the full extracted text, in bytes. |
| `content_truncated` | boolean | Optional | `true` when `content` was cut to 1 MiB (or, on the MCP tool `note_get_asset`, to 200,000 characters). |

Reading an attachment never starts or re-runs its analysis.

## Transcript segment

One speech segment of a note's transcript. Returned in `segments` by
`note transcript get --format json`, next to the note's `note_id`; `--fields` /
`--excludes` select the fields of each segment and keep `note_id`. Segments come
in the order they were spoken, and `segments` is `[]` for a note without a
transcript. Word-level data is not included.

| Field | Type | Presence | Description |
|-------|------|----------|-------------|
| `start_time` | integer | Always | Start of the segment, in milliseconds from the start of the recording. |
| `end_time` | integer | Always | End of the segment, in milliseconds from the start of the recording. |
| `speaker_uuid` | string | Optional | ID of the segment's speaker. Absent when no speaker is set. |
| `speaker_name` | string | Optional | Name of the participant who spoke the segment. Absent when no participant matches the speaker. |
| `content` | string | Always | The spoken text. |

## Meeting chat message

One chat message of the web meeting (Zoom / Google Meet) a note was recorded
from. Returned in `web_meeting_chat_messages` by `note chat get --format json`,
oldest first; `--fields` / `--excludes` select the fields of each message.
`web_meeting_chat_messages` is `[]` for a note whose meeting chat was not
captured.

| Field | Type | Presence | Description |
|-------|------|----------|-------------|
| `id` | string | Always | The message ID. |
| `note_id` | string | Always | ID of the note the message belongs to. |
| `sender_name` | string | Always | The sender's name in the meeting. Empty when unknown. |
| `is_host` | boolean | Always | `true` when the sender was the meeting host. |
| `platform` | string | Always | The platform reported for the sender (for example `zoom`). |
| `text` | string | Always | The message text. |
| `sent_at` | string (RFC 3339) | Always | When the message was sent. |

## Team

Returned inside `{teams: [...]}` by `team list`.

| Field | Type | Presence | Description |
|-------|------|----------|-------------|
| `id` | string | Always | The team ID. Pass it to `note list --team`, `note search --team`, and `note create --team`. |
| `name` | string | Always | The team name — this is the folder name shown in the Rimo app. |
| `category` | string | Optional | `"team"` for a team folder. `"organization"` marks your organization's own folder, returned only with `--include-organization`; its `id` is the organization ID. |
| `is_private_channel` | boolean | Always | `true` when only team members can read the team's notes. |
| `member_ids` | string[] | Always | User IDs of the team's members. |
| `created_at` | string | Always | When the team was created. |
| `updated_at` | string | Always | When the team was last updated. |
| `parent_id` | string | Optional | ID of the parent team. |
| `description` | string | Optional | The team description. |

## Search result

Returned inside `{notes: [...], total_count}` by `note search`. This is a
**search hit**, not a full [Note](#note) — it carries only what the search index
returns.

| Field | Type | Presence | Description |
|-------|------|----------|-------------|
| `id` | string | Always | The note ID. Pass it to `note get`. |
| `title` | string | Optional | The note title. |
| `held_at` | string | Optional | When the meeting took place. |
| `created_at` | string | Optional | When the note was created. |
| `owner_name` | string | Optional | Display name of the note's owner. `--mode=filter` only. |
| `snippet` | object | Optional | Matching excerpts. `--mode=filter` only — see below. |

In `--mode=filter`, `total_count` is the raw match count before permission
filtering — the whole result set rather than the current page, which is what
makes `--page` / `--per` navigation possible. In `--mode=semantic` it is the
number of unique notes returned.

**`snippet`** carries the matching excerpts, with the matched terms wrapped in
HTML tags for highlighting. Each key is an array of strings, and all four keys
are present — empty arrays where that part of the note did not match.

| Field | Type | Presence | Description |
|-------|------|----------|-------------|
| `transcripts` | string[] | Always | Excerpts from the transcript. |
| `headings` | string[] | Always | Excerpts from the note's headings. |
| `annotations` | string[] | Always | Excerpts from annotations. |
| `document_markdowns` | string[] | Always | Excerpts from the document body. |

## Authentication responses

### Login and switch result

Returned by `auth login` (and `rimo login`) and `auth switch`. Every field is
always present.

| Field | Type | Description |
|-------|------|-------------|
| `status` | string | `logged_in` for `auth login`, `switched` for `auth switch`. |
| `alias` | string | The account alias, used with `--account`. |
| `email` | string | The signed-in email address. |
| `name` | string | Display name, falling back to the email and then the user ID. |
| `org` | string | Organization name, falling back to the org ID and then `Personal`. |

### Logout result

Returned by `auth logout` (and `rimo logout`). Every field is always present.

| Field | Type | Description |
|-------|------|-------------|
| `status` | string | Always `logged_out`. |
| `alias` | string | The alias that was logged out. |
| `active_account` | string | The active account after the logout — empty if the one you logged out was active, since there is no auto-promotion. |

### Auth status

Returned by `auth status`.

| Field | Type | Presence | Description |
|-------|------|----------|-------------|
| `active_account` | string | Always | Alias of the active account. |
| `accounts` | object[] | Always | Every saved account — see below. |
| `active_credential` | string | Optional | Present only when an environment variable overrides the configured account: `env:RIMO_API_KEY` or `env:RIMO_TOKEN`. When it is present, that credential — not `active_account` — is what authenticates requests. |
| `api_key_hint` | string | Optional | Masked form of the key, present only with `env:RIMO_API_KEY`. |

Each entry in `accounts`:

| Field | Type | Presence | Description |
|-------|------|----------|-------------|
| `alias` | string | Always | The account alias, used with `--account`. |
| `name` | string | Always | Display name. |
| `org` | string | Always | Organization name. |
| `active` | boolean | Always | `true` for the active account. |
| `token_status` | string | Always | `valid`, `expiring_soon`, `expired`, or `unknown` (the expiry could not be determined). |
| `email` | string | Optional | The account's email address. |

`auth status` refreshes any expired or near-expiry token before reporting, so
`token_status` reflects live state rather than what was last written to the
credential store.

## Plain-text output

These commands print plain text on success because a JSON wrapper would only get
in the way. Errors are still JSON — see
[Output & errors](output-and-errors.md#error-format).

### Note content

`note get --full` prints the note's content directly. The deprecated content
flags print the same as before (see
[Deprecated flags](commands.md#deprecated-flags) for their replacements):

| Flag | Output |
|------|--------|
| `--transcript` (deprecated) | One line per transcript segment, as `Speaker: content`. Segments whose speaker could not be resolved print the content alone. Empty segments are skipped. |
| `--document` (deprecated) | The primary document as markdown, preceded by `# <title>`. |
| `--full` | A header, the transcript and the primary document, separated by `---` lines (see [Full note](#full-note) below). Each attachment the document places is shown where it stands as `[<name>](<asset_id> "<summary>")`, or `![<name>](<asset_id> "<summary>")` for an image (without the title when there is no summary). When the note has attachments the document does not place, a blank line and an `## Attachments` section follow: one `- <name> (<id>, <size>[, image])` line per attachment, with its summary on the next line (indented two spaces) when it has one. |
| `--document-id <id>` (deprecated) | One document's markdown, in the same form as `--document`. |
| `--meeting-chat` (deprecated) | One line per web-meeting chat message, as `[HH:MM] sender: text`, with `HH:MM` in JST. The `[HH:MM]` and `sender:` parts are dropped when unavailable, and empty messages are skipped. |
| `--timestamps` | With `--full` (or the deprecated `--transcript`), prefixes each transcript line with `[HH:MM:SS]` — time **elapsed from the start of the recording**, not wall-clock time. A segment with no start time stays unprefixed. |

A note with no transcript or no chat messages prints nothing and exits 0.

Terminal control characters (such as the escape character and carriage returns)
are removed from all of this output. A line break inside a transcript segment, a
chat message, a speaker or sender name, or a title is printed as a space, so each
segment and message stays on its one line and a title stays on its heading line.
A document's own lines, tabs and all other text are kept.

#### Full note

`note get --full` prints a header, a blank line, the transcript section, a
blank line and the primary document section:

```text
# Weekly sales meeting
Note:          ZJ7Rk5pSFXgBj2l4iQBV
Held at:       2026-10-05 10:00–10:42 JST (42m 18s)
Folder:        J9yyjDQLJWqhiSTH0sAT
Participants:  Taro Yamada, Hanako Sato
Documents:     Minutes (primary, v9HNqz6bntLRm9BBaBEM)
               Deal memo (Qm3tLx8aPd2wKc5RyN1e)

--- transcript ---
Taro Yamada: Good morning. Let's start the weekly meeting.
Hanako Sato: Three new orders this week.

--- document: Minutes (primary) ---
## Decisions
- Send the final quote by 10/9
```

- **Header.** `# <title>`, then one `Label: value` line each, with the values
  aligned. `Held at` is the start and end in JST and the recording length, to
  the second (the end carries its date when it falls on another day); a note
  with no time shows `Duration:` alone, and one without a duration shows the
  start alone.
  `Folder` is the folder's ID (the name is not available from the API).
  `Participants` lists the names (the calendar name when a participant has no
  name). `Documents` lists every document you can read with its ID, the primary
  one marked `primary`. A line whose value is missing is left out, and each
  value stays on its line.
- **`--- transcript ---`.** The same lines as `rimo note transcript get` (with
  `[HH:MM:SS]` under `--timestamps`).
- **`--- document: <title> (primary) ---`.** The primary document's markdown
  (no `# <title>` line: the separator names it; blank lines at its start are
  dropped), followed by the attachments
  as described above. When the document list could not be read, the separator
  is `--- document (primary) ---`.
- A section with nothing in it is left out, so a note with no transcript and no
  document prints the header alone. The separators are `---` lines so that they
  do not clash with the `##` headings inside the document.

### Transcript

`note transcript get` (without `--format json`) prints one line per segment, as
`Speaker: content`, with the speaker name the API resolved. A segment without a
speaker name prints the content alone, empty segments are skipped, and
consecutive segments of one speaker stay separate lines. `--timestamps` prefixes
each line with `[HH:MM:SS]` — time **elapsed from the start of the recording**.
Terminal control characters are removed from the speaker names and the text, and
each segment stays on one line (a line break inside a segment's text becomes a
space); use `--format json` for the unaltered values. A note with no transcript prints nothing and exits 0.

### Meeting chat

`note chat get` (without `--format json`) prints each message, oldest first, as
`[HH:MM] sender: text`, with `HH:MM` the time the message was sent in JST — the
same lines as `note get --meeting-chat`. The `[HH:MM]` and `sender:` parts are
dropped when unavailable, a line break inside a message is printed as a space
so each message stays on one line, and messages without text are skipped. A
note whose meeting chat was not captured prints nothing and exits 0.

### Attachment

`note asset get` (without `--json`) prints one attachment as Markdown:
`# <name>`, a `- Key: value` header (ID, type, size, upload time, analysis
status, coverage, pages, document type, language), a quoted note for anything
short of a complete result (not analyzed, pending, in progress, not supported,
skipped at the note's analyzed-image limit, failed, partial coverage, unread visuals, truncated), then `## Summary` when
present, and finally `## Content` with the extracted text exactly as stored.
Nothing follows the content, so it can be
cut from the end of the output as is. Terminal control characters (such as
the escape character and carriage returns) are removed from this output and
from the attachment names and summaries `note get --full` adds; tabs, newlines and all
other text are kept. Use `--json` for the unaltered values.

### Ask answer

`note ask` streams the answer as the model generates it, then a `Sources:` block
— the canonical citation surface, since the answer text carries no inline
citations — then a `Fetch a note:` block. Unusually, all three go to **stdout**,
so this is the one command whose stdout is not machine-readable. Terminal control
characters are removed from all three, and each source stays on its one line. See
[`rimo note ask`](commands.md#rimo-note-ask) for a full example.

### Version and upgrade

Both print a single line to stdout — see [`rimo version`](commands.md#rimo-version)
and [`rimo upgrade`](commands.md#rimo-upgrade) for the exact strings.

## Dry-run output

`--dry-run` on the write commands `note create` and `note append` sends no request.
It returns a **representative example** of the response shape with
`"dry_run": true` added:

```json
{
  "document": { "id": "doc_abc123", "primary": true, "...": "..." },
  "dry_run": true
}
```

The values are placeholders from the API schema, not a preview of your own
input — use it to check the response shape and confirm the command parses, not
to see what your note will contain.

`--dry-run` is rejected on read commands with
`dry-run not supported for read operations`.
