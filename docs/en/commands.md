# Commands

[English](../en/commands.md) | [日本語](../ja/commands.md)

Complete reference for every `rimo` command. For installation see
[Installation](installation.md); for the output contract and error format see
[Output & errors](output-and-errors.md).

**Output contract.** All commands print JSON to stdout by default; add `--pretty`
for a human-readable table. A few
human-facing commands print plain text on success (errors are always JSON):
`rimo version`, `rimo upgrade`, `rimo note ask`, `rimo note get --full` (and
its deprecated content flags), `rimo note transcript get`, `rimo note document get` and `rimo note chat get`
(unless `--format json` is given), and `rimo note asset get` (Markdown unless
`--json` is given).

The examples below show the shape of each response. For every field with its
type, description, and whether it is always present, see the
[Response reference](responses.md).

**Global flags** (apply to every command):

| Flag | Description |
|------|-------------|
| `--account` | Account alias to use (overrides `active_account` in config) |
| `--fields` | Fields to include: `""` (all), `"compact"`, or `"f1,f2"` |
| `--excludes` | Comma-separated fields to exclude from output |
| `--dry-run` | Simulate the command without side effects (writes only) |
| `--pretty` | Human-readable tables instead of JSON — see [Output & errors](output-and-errors.md#human-readable-output---pretty) |

---

## Authentication

### `rimo auth login`

Authenticate with Rimo through a browser-based login.

**Syntax**

```
rimo auth login
```

(also available as the top-level `rimo login`.)

**Flow**

By default, `rimo auth login` opens your browser:

1. Opens your default browser to authorize this CLI.
2. Waits for you to sign in if needed and approve the request.
3. Stores the access + refresh tokens securely using your OS credential store.
4. Registers an alias in `~/.config/rimo/config.yaml` and sets it active.

**`--no-browser` flow**

For machines without a usable browser:

1. Prints a URL to stderr.
2. Open the URL on any other device, sign in if needed and approve; the page
   shows a short code.
3. Paste the code back into the terminal at the prompt.
4. Stores tokens and registers the alias as above.

Over SSH, on Linux without a display, and inside Docker, `rimo auth login` uses this flow automatically.

**Flags**

| Flag | Description |
|------|-------------|
| `--no-browser` | Print a URL to open on another device, then paste the displayed code back into the terminal. |

**Alias generation.** Auto-generated from the email and org name:

| Email | Org name | Generated alias |
|-------|----------|-----------------|
| `alice@rimo.app` | (empty) | `alice-rimo-personal` |
| `alice@rimo.app` | "Client A" | `alice-rimo-client-a` |
| `bob@gmail.com` | "Acme Co" | `bob-gmail-acme-co` |

Re-logging in to the same `(user_id, org_id)` keeps the original alias and
refreshes the metadata.

**Output (stdout, JSON)**

```json
{
  "status": "logged_in",
  "alias": "alice-rimo-personal",
  "email": "alice@rimo.app",
  "name": "Alice",
  "org": "Personal"
}
```

Field reference: [Login and switch result](responses.md#login-and-switch-result).

---

### `rimo auth logout`

Revoke the token and remove the account from config + credential store.

**Syntax**

```
rimo auth logout [--account <alias|email|org>]
```

If `--account` is omitted, the active account is logged out. When no active
account is configured, the command lists saved accounts and asks you to specify
one with `--account`.

**Behavior**

1. Resolves the input to an exact alias (alias, then email, then org name).
2. Calls the revoke endpoint (best-effort — failures are logged to stderr
   but do not abort). An account logged in on another Rimo server is not
   logged out: the command fails with `auth_error` and sends nothing.
3. Deletes the token from your OS credential store.
4. Removes the account from `config.yaml`. If it was active, the active account is
   cleared (no auto-promotion).

**Output (stdout, JSON)**

```json
{
  "status": "logged_out",
  "alias": "alice-rimo-personal",
  "active_account": ""
}
```

Field reference: [Logout result](responses.md#logout-result).

---

### `rimo auth status`

List all saved accounts and their token status.

**Syntax**

```
rimo auth status
```

**Output (stdout, JSON)**

```json
{
  "active_account": "alice-rimo-personal",
  "accounts": [
    {
      "alias": "alice-rimo-personal",
      "email": "alice@rimo.app",
      "name": "Alice",
      "org": "Personal",
      "active": true,
      "token_status": "valid"
    }
  ]
}
```

`token_status` values: `valid`, `expiring_soon`, `expired`, `unknown` (token expiry
could not be determined).

When `RIMO_API_KEY` or `RIMO_TOKEN` is set, the response also carries
`active_credential` (and `api_key_hint` for an API key) to show that the
environment variable — not `active_account` — is what authenticates requests.

Field reference: [Auth status](responses.md#auth-status).

---

### `rimo auth switch`

Switch the active account.

**Syntax**

```
rimo auth switch <alias|email|org-name> [--org <org-name>]
```

Also available as `rimo auth use`.

**Resolution order**

1. Exact `alias` match.
2. `email` match — errors if the `email` maps to multiple orgs and `--org` is not given.
3. `org-name` match — orgs belonging to the currently active email are preferred.

**Flags**

| Flag | Description |
|------|-------------|
| `--org` | Org name to disambiguate when an email is registered under multiple orgs. Compared ignoring case and surrounding spaces; if it still matches more than one of the email's orgs, the command fails and lists their aliases — switch by alias instead. |

**Examples**

```bash
rimo auth switch alice-rimo-personal                       # exact alias
rimo auth switch alice@rimo.app                            # by email (errors if multiple orgs)
rimo auth switch "Client A"                                # by org name
rimo auth switch alice@rimo.app --org "Client B"           # email + org disambiguation
```

**Output (stdout, JSON)**

```json
{
  "status": "switched",
  "alias": "alice-rimo-client-a",
  "email": "alice@rimo.app",
  "name": "Alice",
  "org": "Client A"
}
```

Field reference: [Login and switch result](responses.md#login-and-switch-result).

---

## Notes

What the note commands return depends on your access:

- `rimo note list` (default) returns only notes **you own**.
- `rimo note list --attended` returns notes **you participated in**.
- `rimo note list --team <id>` returns **a team's notes across all its members**
  (you must be a member of that team). Get team IDs with `rimo team list`.
- Notes shared with you by URL only (not via ownership or participation) do **not**
  appear in any list, but you can still fetch one directly with
  `rimo note get <id>` if you have the ID.
- `rimo note get` on a note you cannot access returns a not-found error rather
  than revealing that the note exists.

`rimo note create` and `rimo note append` write: they need a token with the
`notes:write` scope (and, for `append`, edit access to the note). Every other
note command is read-only.

### `rimo note list`

List notes.

**Syntax**

```
rimo note list [--attended] [--team <id>] [--today] [--week]
               [--since <date>] [--until <date>] [--updated-since <date>]
               [--page-size <int>] [--page-token <string>]
```

**Default mode.** Lists notes created by the authenticated user.

**`--attended` mode.** Lists notes the authenticated user participated in.

**`--team` mode.** Lists a team's notes across all its members. You must be a
member of the team; otherwise the request is rejected. `--attended` cannot be
combined with `--team` or the date filters.

`--since` / `--until` filter by meeting time — a note's `held_at`, or its
creation time if it has none. `--updated-since` filters by when a note was last
updated, so you can fetch only what changed since your last run. Dates accept
`YYYY-MM-DD` (read as JST) or an RFC3339 timestamp. `--until` is exclusive: a
note held on the `--until` date itself is not returned.

`--today` and `--week` are shortcuts for the two most common held_at ranges:
`--today` lists notes held today, `--week` those held in the trailing 7 days
(today plus the previous six). Both are evaluated in JST and are exactly
equivalent to setting `--since`/`--until` by hand, so they cannot be combined
with either (or with each other, or with `--attended`).

All modes are paginated via `--page-size` and `--page-token`.

**Flags**

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--attended` | bool | `false` | List notes you participated in |
| `--team` | string | `""` | List a team's notes across its members (team ID from `rimo team list`) |
| `--today` | bool | `false` | Shortcut for notes held today (JST); conflicts with `--since`/`--until` |
| `--week` | bool | `false` | Shortcut for notes held in the trailing 7 days (JST); conflicts with `--since`/`--until` |
| `--since` | string | `""` | Only notes held on or after this date (`YYYY-MM-DD` or RFC3339) |
| `--until` | string | `""` | Only notes held before this date (`YYYY-MM-DD` or RFC3339) |
| `--updated-since` | string | `""` | Only notes updated on or after this date (`YYYY-MM-DD` or RFC3339) |
| `--page-size` | int | `0` | Page size (`0` lets the server pick the default; the server returns at most 100). A negative value exits 4. |
| `--page-token` | string | `""` | Cursor from a previous call's `next_page_token` |

**Examples**

```bash
rimo note list
rimo note list --fields id,title,created_at
rimo note list --page-size 50
rimo note list --attended --page-size 50
rimo note list --attended --page-size 50 --page-token "eyJpZCI6..."
rimo note list --today
rimo note list --week
rimo note list --team J9yyjDQLJWqhiSTH0sAT --since 2026-06-01 --until 2026-07-01
rimo note list --team J9yyjDQLJWqhiSTH0sAT --updated-since 2026-06-08
```

**Output (stdout, JSON)**

```json
{
  "notes": [
    {
      "id": "ZJ7Rk5pSFXgBj2l4iQBV",
      "title": "Weekly sync",
      "state": "ASR_DONE",
      "duration": 584140,
      "locale": "ja-JP",
      "media_type": "audio",
      "held_at": "2026-05-12T09:00:00+09:00",
      "team_id": "J9yyjDQLJWqhiSTH0sAT",
      "share_mode": "nothing",
      "created_at": "2026-05-12T08:30:00+09:00",
      "updated_at": "2026-05-12T10:02:11+09:00"
    }
  ],
  "next_page_token": "eyJpZCI6..."
}
```

Metadata only — `note list` never returns the transcript, the document markdown,
the tags, or the participants. Use [`rimo note get`](#rimo-note-get) with a content flag
for those. Field reference: [Note](responses.md#note).

---

### `rimo note get`

Get a single note. By default, only metadata is output as JSON. `--full` prints
the transcript and the primary document as plain text.

To read one part of a note, use its own command:
[`rimo note transcript get`](#rimo-note-transcript-get),
[`rimo note document list`](#rimo-note-document-list),
[`rimo note document get`](#rimo-note-document-get) and
[`rimo note chat get`](#rimo-note-chat-get). The `note get` flags that used to
do this are [deprecated](#deprecated-flags).

**Syntax**

```
rimo note get <note_id|link> [flags]
```

Instead of the note ID you can pass a Rimo link to the note, as copied from the
app or an email:

| Link | Example |
|------|---------|
| Note link | `https://rimo.app/notes/<note_id>` |
| Share link | `https://rimo.app/shares/<token>` |
| Older share link | `https://rimo.app/notes/<token>?shared=true` |

A share link is first resolved to its note, and the note is then read with your
own permissions: the link does not give you access by itself. A share link that
does not exist or has been disabled fails with `not_found` (exit code 3). Any
other `http(s)` URL, such as a link from another Rimo environment or to another
page, is refused before any request with `validation_error` (exit code 4) and a
message listing the accepted forms. Other query parameters and the `#` part of
the link are ignored. Every mode below
accepts a link. The commands that read a note's parts
(`rimo note transcript get`, `rimo note document list`,
`rimo note document get`, `rimo note chat get`), `rimo note asset list`,
`rimo note asset get` and the note media commands (`rimo note frames`,
`storyboard`, `clip`, `media-usage`) accept the same links; the other
`rimo note` commands take the note ID only.

**Flags**

| Flag | Description |
|------|-------------|
| `--full` | Print the whole note as text: a short header (title, note ID, held-at time and duration in JST, folder ID, participants, and the documents with their IDs), then the transcript, then the primary document, with each attachment shown where the document places it. Attachments it does not place are listed in a final `## Attachments` section. |
| `--timestamps` | With `--full`, prefix each transcript line with `[HH:MM:SS]`. |

**Notes**

- `--timestamps` requires `--full` (or the deprecated `--transcript`); any other
  combination is rejected. Without it, transcript output is unchanged.
- `--timestamps` shows time **elapsed from the start of the recording**, so
  `[00:00:11]` is 11 seconds in.
- `--full` prints plain text to stdout, not JSON.
- `--full` starts with a header, then a `--- transcript ---` section and a
  `--- document: <title> (primary) ---` section (layout in
  [Responses](responses.md#full-note)). Only the primary document's body is
  included; read the others with `rimo note document get <note_id> <document_id>`.
  The document list comes from a separate request that does not count toward the
  daily limit; if it fails, the note is still printed without the `Documents:`
  line and a `warning:` line goes to stderr.
- `--fields` / `--excludes` cannot be combined with `--full` (exit 4): use
  `rimo note get <note_id>` or `rimo note transcript get <note_id> --format json`
  for JSON.
- In `--full`, an attachment the document places is shown where it stands,
  pointed at its asset ID with its summary as the link title:
  `[report.pdf](<asset_id> "<summary>")` for a file and
  `![photo.png](<asset_id> "<summary>")` for an image (no title while there is
  no summary). The asset ID is not a path or URL: read the attachment with
  `rimo note asset get <note_id> <asset_id>`. An image is matched by the asset
  ID the document saves with it. In a document saved before images kept their
  asset ID, an image records only its file name, so it is linked only when that
  name identifies exactly one attachment; the CLI never guesses between
  same-name images. Attachments
  it does not place (those of other documents, and images it cannot identify)
  are listed in a final `## Attachments` section: one
  `- <name> (<id>, <size>[, image])` line per attachment, with its summary on
  the next line when it has one. When images in the document could not be
  identified, a `>` line at the top of the section says so. A
  note without attachments has no such section. If the attachments cannot
  be listed, the note is still printed and a `warning:` line goes to stderr.
- Without a content flag, the metadata JSON is followed by a `Next:` block on
  **stderr** with the commands that read the note:
  `rimo note get <note_id> --full`, `rimo note transcript get <note_id>` and
  `rimo note document list <note_id>`. For a link, they use the note ID it
  resolves to. stdout is unchanged (JSON or `--pretty`), and nothing is
  printed when the command fails.

**Examples**

```bash
rimo note get note_abc123                          # metadata JSON
rimo note get note_abc123 --full                   # header + transcript + document
rimo note get note_abc123 --full --timestamps      # with [HH:MM:SS] on the transcript
rimo note get note_abc123 --fields id,title        # filter the JSON metadata
rimo note get 'https://rimo.app/shares/<token>' --full   # a note shared with you by link
```

#### Deprecated flags

These flags still work and print exactly what they printed before, but they are
hidden from `--help` and will be removed in a later release. Each one writes one
notice to stderr naming its replacement, for example:

```
Deprecated: "rimo note get --transcript" will be removed. Use "rimo note transcript get <note_id>".
```

| Deprecated flag | Use instead |
|-----------------|-------------|
| `--transcript` (with or without `--timestamps`) | [`rimo note transcript get <note_id>`](#rimo-note-transcript-get) (`--timestamps` works there too) |
| `--document` | [`rimo note document get <note_id>`](#rimo-note-document-get) |
| `--document-id <document_id>` | [`rimo note document get <note_id> <document_id>`](#rimo-note-document-get) |
| `--list-documents` | [`rimo note document list <note_id>`](#rimo-note-document-list) (leaves the bodies out) |
| `--meeting-chat` | [`rimo note chat get <note_id>`](#rimo-note-chat-get) |
| `--transcript` or `--document` together with `--full` | `rimo note get <note_id> --full`: `--full` already prints the whole note, so drop the deprecated flag |

Their rules are unchanged: `--list-documents` / `--document-id` cannot be
combined with `--transcript` / `--document` / `--full`, `--list-documents` and
`--document-id` are mutually exclusive, and `--meeting-chat` cannot be combined
with any of them. The new commands take a note ID or a Rimo link, as
`rimo note get` does.

**Output — default (stdout, JSON)**

The note's metadata, wrapped in a `note` envelope.

```json
{
  "note": {
    "id": "ZJ7Rk5pSFXgBj2l4iQBV",
    "title": "Weekly sync",
    "state": "ASR_DONE",
    "duration": 584140,
    "locale": "ja-JP",
    "media_type": "audio",
    "held_at": "2026-05-12T09:00:00+09:00",
    "team_id": "J9yyjDQLJWqhiSTH0sAT",
    "share_mode": "nothing",
    "created_at": "2026-05-12T08:30:00+09:00",
    "updated_at": "2026-05-12T10:02:11+09:00"
  }
}
```

Field reference: [Note](responses.md#note).

**Output — `--list-documents`, deprecated (stdout, JSON)**

```json
{
  "documents": [
    {
      "id": "v9HNqz6bntLRm9BBaBEM",
      "note_id": "ZJ7Rk5pSFXgBj2l4iQBV",
      "title": "Weekly sync",
      "primary": true,
      "locale": "ja-JP",
      "category": "agenda",
      "template_mode": "minutes",
      "export_markdown": "## Decisions\n\n- ...",
      "created_at": "2026-05-12T08:30:00+09:00",
      "updated_at": "2026-05-12T10:02:11+09:00"
    }
  ]
}
```

Every document's full `export_markdown` is included, so the response grows with
the note's content. When you only need the IDs and titles, use
`rimo note document list`, which leaves the bodies out. Field reference: [Document](responses.md#document).

**Output — `--full` and the deprecated content flags (stdout, plain text)**

These flags print text, not JSON — see
[Note content](responses.md#note-content) for the exact form of each.

**Errors**

See [Output & errors](output-and-errors.md) for the error JSON shape and exit code.

---

### `rimo note transcript get`

Print a note's transcript as plain text, one `Speaker: content` line per
speech segment.

**Syntax**

```
rimo note transcript get <note_id|link> [--format text|json] [--timestamps[=clock]]
```

Instead of the note ID you can pass a Rimo link to the note — a note link,
a share link or an older share link — exactly as with
[`rimo note get`](#rimo-note-get), with the same errors.

The speaker name is resolved from the note's participants; a segment whose
speaker is unknown prints its content only. Consecutive segments of the same
speaker stay separate lines, and blank segments are skipped. A note without a
transcript prints nothing.

Like `rimo note get --full`, this command counts toward the daily limit on
reading note contents.

**Flags**

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--format` | string | `text` | `text` prints plain text; `json` prints the response as JSON. `--fields` / `--excludes` then apply to each segment. |
| `--timestamps` | string | — | With text output, prefix each line with `[HH:MM:SS]`. A bare `--timestamps` shows the time elapsed from the start of the recording. `--timestamps=clock` shows the clock time in JST: the note's meeting start time (`held_at`) plus the elapsed time. Write it with `=`. |

**Notes**

- `--pretty` is the same as `--format text` on this command.
- These combinations are rejected (exit 4) before anything is requested:
  `--format json` with `--pretty` or `--timestamps` (the JSON already carries
  `start_time` and `end_time`), and `--fields` / `--excludes` with text output
  (add `--format json`).
- `--timestamps=clock` adds the elapsed time to the note's meeting start time
  (`held_at`). That is normally when the recording started; if the meeting
  start time was changed, the clock times are off by the difference. A note
  without a meeting start time is rejected (exit 4) before its transcript is
  read; use `--timestamps` for it.

**Examples**

```bash
rimo note transcript get note_abc123
rimo note transcript get note_abc123 --timestamps
rimo note transcript get note_abc123 --timestamps=clock
rimo note transcript get note_abc123 --format json
rimo note transcript get note_abc123 --format json --fields speaker_name,content
```

**Output (stdout, plain text)**

```
Yamada: Thanks for joining today.
Yamada: Let's start with the pricing update.
Tanaka: Sure, I have the numbers here.
```

With `--timestamps`:

```
[00:00:11] Yamada: Thanks for joining today.
[00:00:15] Yamada: Let's start with the pricing update.
[00:00:22] Tanaka: Sure, I have the numbers here.
```

With `--timestamps=clock`, for a meeting that started at 10:00 JST:

```
[10:00:11] Yamada: Thanks for joining today.
[10:00:15] Yamada: Let's start with the pricing update.
[10:00:22] Tanaka: Sure, I have the numbers here.
```

**Output (`--format json`)**

```json
{
  "note_id": "note_abc123",
  "segments": [
    {
      "start_time": 11690,
      "end_time": 14800,
      "speaker_uuid": "speaker-1",
      "speaker_name": "Yamada",
      "content": "Thanks for joining today."
    }
  ]
}
```

`start_time` and `end_time` are milliseconds from the start of the recording.
`speaker_uuid` is left out when no speaker is set, and `speaker_name` when no
participant matches the speaker.
`segments` is `[]` when the note has no transcript.

**Errors**

`403` when you cannot read the note; `404` when it does not exist; `429` when
the daily limit is reached. Errors are always JSON — see
[Output & errors](output-and-errors.md) for the shape and exit codes.

---

### `rimo note document list`

List the documents of a note (minutes, translations, documents made from other
templates) without their bodies.

**Syntax**

```
rimo note document list <note_id|link>
```

Instead of the note ID you can pass a Rimo link to the note — a note link,
a share link or an older share link — exactly as with
[`rimo note get`](#rimo-note-get), with the same errors.

Only the documents you can read are listed. The note's main minutes document
is the one with `primary: true`. The bodies (`export_markdown`) are left out,
so the output stays small however long the documents are. Read a body with
[`rimo note document get`](#rimo-note-document-get).

This command does not count toward the daily limit on reading note contents.

**Notes**

- `--pretty` prints a table; `--fields` / `--excludes` select the fields of
  each document.
- The `--pretty` table shows `id`, `title` and `updated_at`. To see which
  document is the primary one, add `--fields id,title,primary`.
- `rimo note get <note_id> --list-documents` still works and still includes
  every body, but it is [deprecated](#deprecated-flags).
- After the list, a `Next:` line on **stderr** gives
  `rimo note document get <note_id> <document_id>` for the primary document,
  or for the first one when none is primary. stdout is unchanged, and nothing
  is printed when the list is empty or the command fails.

**Examples**

```bash
rimo note document list note_abc123
rimo note document list note_abc123 --pretty
rimo note document list note_abc123 --pretty --fields id,title,primary
rimo note document list note_abc123 --fields id,title,primary
```

**Output (stdout, JSON)**

```json
{
  "documents": [
    {
      "id": "v9HNqz6bntLRm9BBaBEM",
      "note_id": "ZJ7Rk5pSFXgBj2l4iQBV",
      "title": "Weekly sync",
      "primary": true,
      "locale": "ja-JP",
      "category": "agenda",
      "template_mode": "minutes",
      "created_at": "2026-05-12T08:30:00+09:00",
      "updated_at": "2026-05-12T10:02:11+09:00"
    }
  ]
}
```

Fields without a value are left out. `documents` is `[]` when the note has no
document you can read. Field reference: [Document](responses.md#document).

**Errors**

`403` when you cannot read the note; `404` when it does not exist. Errors are
always JSON — see [Output & errors](output-and-errors.md) for the shape and
exit codes.

---

### `rimo note document get`

Print one document of a note as markdown.

**Syntax**

```
rimo note document get <note_id|link> [document_id] [--format text|json]
```

Instead of the note ID you can pass a Rimo link to the note — a note link,
a share link or an older share link — exactly as with
[`rimo note get`](#rimo-note-get), with the same errors.

Without `document_id`, the note's primary document (the one with
`primary: true` in [`rimo note document list`](#rimo-note-document-list)) is
printed. A note without a primary document is rejected with `not_found`
(exit 3); pick one of its documents with `rimo note document list`.

The output is `# <title>`, a blank line, then the body — the same as
`rimo note get <note_id> --document-id <document_id>`.

This command counts toward the daily limit on reading note contents.

**Flags**

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--format` | string | `text` | `text` prints the document as markdown; `json` prints the response as JSON. `--fields` / `--excludes` then apply to the document. |

**Notes**

- `--pretty` is the same as `--format text` on this command.
- These combinations are rejected (exit 4) before anything is requested:
  `--format json` with `--pretty`, and `--fields` / `--excludes` with text
  output (add `--format json`).

**Examples**

```bash
rimo note document get note_abc123
rimo note document get note_abc123 doc_xyz789
rimo note document get note_abc123 doc_xyz789 --format json --fields id,title,export_markdown
```

**Output (stdout, plain text)**

```markdown
# Weekly sync

## Decisions

- ...
```

**Output — `--format json` (stdout, JSON)**

```json
{
  "document": {
    "id": "v9HNqz6bntLRm9BBaBEM",
    "note_id": "ZJ7Rk5pSFXgBj2l4iQBV",
    "title": "Weekly sync",
    "primary": true,
    "locale": "ja-JP",
    "category": "agenda",
    "template_mode": "minutes",
    "export_markdown": "## Decisions\n\n- ...",
    "created_at": "2026-05-12T08:30:00+09:00",
    "updated_at": "2026-05-12T10:02:11+09:00"
  }
}
```

Fields without a value are left out. Field reference: [Document](responses.md#document).

**Errors**

`403` when you cannot read the note; `404` when the note or the document does
not exist, or you cannot read that document; `429` when the daily limit is
reached. Errors are always JSON — see [Output & errors](output-and-errors.md)
for the shape and exit codes.

---

### `rimo note chat get`

Print the chat of the web meeting (Zoom / Google Meet) a note was recorded
from.

**Syntax**

```
rimo note chat get <note_id|link> [--format text|json]
```

Instead of the note ID you can pass a Rimo link to the note — a note link,
a share link or an older share link — exactly as with
[`rimo note get`](#rimo-note-get), with the same errors.

The output is each message, oldest first, as `[HH:MM] sender: text`, with the
time the message was sent in JST — the same as
`rimo note get <note_id> --meeting-chat`. The `[HH:MM]` and `sender:` parts are
dropped when unavailable, a line break inside a message is printed as a space
so each message stays on one line, and messages without text are skipped. A note whose
meeting chat was not captured prints nothing and exits 0.

This command counts toward the daily limit on reading note contents.

**Flags**

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--format` | string | `text` | `text` prints the messages as plain text; `json` prints the response as JSON. `--fields` / `--excludes` then apply to each message. |

**Notes**

- `--pretty` is the same as `--format text` on this command.
- These combinations are rejected (exit 4) before anything is requested:
  `--format json` with `--pretty`, and `--fields` / `--excludes` with text
  output (add `--format json`).

**Examples**

```bash
rimo note chat get note_abc123
rimo note chat get note_abc123 --format json
rimo note chat get note_abc123 --format json --fields sender_name,text,sent_at
```

**Output (stdout, plain text)**

```
[14:30] Taro Yamada: I'll share the slides
[14:31] Hanako Sato: Thanks, I can see them
```

**Output — `--format json` (stdout, JSON)**

```json
{
  "web_meeting_chat_messages": [
    {
      "id": "bot_abc123_1718000000000000_42",
      "note_id": "ZJ7Rk5pSFXgBj2l4iQBV",
      "sender_name": "Taro Yamada",
      "is_host": true,
      "platform": "zoom",
      "text": "I'll share the slides",
      "sent_at": "2026-06-24T14:30:45.123456+09:00"
    }
  ]
}
```

`web_meeting_chat_messages` is `[]` when no chat was captured. Field reference:
[Meeting chat message](responses.md#meeting-chat-message).

**Errors**

`403` when you cannot read the note; `404` when the note does not exist; `429`
when the daily limit is reached. Errors are always JSON — see
[Output & errors](output-and-errors.md) for the shape and exit codes.

---

### `rimo note search`

Find notes by semantic similarity (default), or by keyword and attribute filter.
Returns JSON in the same `{notes, total_count}` shape as `rimo note list`. Use
[`rimo note ask`](#rimo-note-ask) when you want a synthesised answer instead of a
list.

**Syntax**

```
rimo note search [query] [--mode=semantic|filter] [flags]
```

In `--mode=filter` the `query` is **optional**: omit it to browse by filters alone
(team, date range, participant, tag), newest first.

**Flags**

| Flag | Description |
|------|-------------|
| `--mode` | `semantic` (default) ranks notes by meaning; `filter` does keyword and/or attribute search with pagination. |
| `--limit` | Max results for `--mode=semantic`, 1 or more (server default when omitted; the server returns at most 20). A value below 1 exits 4. |
| `--page` | Page number for `--mode=filter`, 1 to 10000 (default 1). A value outside that range exits 4. |
| `--per` | Page size for `--mode=filter`, 1 to 100 (default 10). A value outside that range exits 4. |
| `--content-type` | Limit `--mode=filter` to one of: `all` `transcripts` `headings` `annotations` `title` `document`. |
| `--team` | `--mode=filter` only: restrict to one or more teams. Repeatable or comma-separated; team IDs come from `rimo team list`. |
| `--participant` | `--mode=filter` only: restrict to notes with these participant user IDs. Repeatable or comma-separated. |
| `--note-tag` | `--mode=filter` only: restrict to notes with these tag IDs. Repeatable or comma-separated. |
| `--since` | `--mode=filter` only: only notes held on or after this date. `YYYY-MM-DD` (interpreted as JST) or an RFC3339 timestamp. |
| `--until` | `--mode=filter` only: only notes held before this date. Same formats as `--since`. |

**Output (stdout, JSON)**

JSON `{notes: [...], total_count: <int>}` on stdout. A `Fetch a note:` hint —
and, in filter mode, a page footer and a copy-pasteable next-page command — is
printed to **stderr** so stdout stays pipe-clean for `| jq`.

```json
{
  "notes": [
    {
      "id": "wn9K36p46RKJKaktjDvA",
      "title": "Release plan: Q3 launch",
      "owner_name": "Alice Smith",
      "held_at": "2026-04-28T09:21:00Z",
      "created_at": "2026-04-28T09:21:00Z",
      "snippet": {
        "transcripts": ["... the <em>release plan</em> for Q3 ..."],
        "headings": [],
        "annotations": [],
        "document_markdowns": []
      }
    }
  ],
  "total_count": 12
}
```

A search hit is not a full note: it carries `id` plus whatever the search index
returned. Both modes return `title`, `held_at`, and `created_at` when available;
only `--mode=filter` adds `owner_name` and `snippet`. In `--mode=filter`,
`total_count` counts the whole result set rather than the current page; in
`--mode=semantic` it is the number of notes returned. Field reference:
[Search result](responses.md#search-result).

**Examples**

```bash
rimo note search "release plan"                                # semantic (default)
rimo note search "release plan" --limit 5
rimo note search "release" --mode=filter --per 5 --content-type transcripts
rimo note search "release" --mode=filter --team T_abc123        # keyword, scoped to a team
rimo note search --mode=filter --team T_abc --since 2026-04-01  # filter-only browse (no query)
rimo note search --mode=filter --since 2026-04-01 --until 2026-07-01
rimo note search "release" --mode=filter | jq '.notes[].id'
```

**Errors**

See [Output & errors](output-and-errors.md) for the error JSON shape and exit code.

---

### `rimo note ask`

Ask a natural-language question and get an AI-synthesised answer drawn from your
notes. This is the only command that generates an AI answer.

**Syntax**

```
rimo note ask <question>
```

No flags. The model is fixed server-side.

**Output (plain text, streamed)**

```
The release is planned for Q3, with grandfathered pricing for existing
annual contracts until renewal.

Sources:
  - wn9K36p46RKJKaktjDvA  Pricing sync 2026-04-28
  - 3K72YiEy2dEius6xpTHy  Q3 planning offsite

Fetch a note:
  rimo note document get wn9K36p46RKJKaktjDvA    # markdown
  rimo note transcript get wn9K36p46RKJKaktjDvA  # speaker: text
  rimo note get wn9K36p46RKJKaktjDvA             # metadata JSON
```

The answer streams as the model generates it. The `Sources:` block is the
canonical citation surface. All three blocks go to stdout — see
[Ask answer](responses.md#ask-answer).

**When to use which**

- `rimo note search` — when you'd open the returned notes and read them yourself.
- `rimo note ask` — when you'd open them to extract a single answer.

**Examples**

```bash
rimo note ask "what did we decide about Q3 pricing?"
rimo note ask "今週の議事録を要約して"
```

**Errors**

See [Output & errors](output-and-errors.md) for the error JSON shape and exit code.

---

### `rimo note create`

Create a note with no recording attached. A primary document is created alongside
it for editing, optionally seeded with markdown.

With `--media-file`, the note is made from a local audio or video file instead: the
file is uploaded to Rimo and transcribed into the new note.

Requires a token with the `notes:write` scope.

**Syntax**

```
rimo note create [markdown] [flags]
```

Pass the initial markdown as the positional argument, or via `--markdown-file`
(`-` reads stdin) — not both. Omit it entirely to create an empty note. For
multi-line markdown inline, use bash/zsh `$'…'` quoting (`\n` = newline);
for anything longer, prefer `--markdown-file`.

**Flags**

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--title` | string | auto | Note title (defaults to an auto-generated timestamp title, or the file name with `--media-file`) |
| `--team` | string | `""` | Create the note under this team (ID from `rimo team list`); defaults to a personal note |
| `--locale` | string | your setting | Note locale, e.g. `ja-JP`; with `--media-file`, the transcription language |
| `--markdown-file` | string | `""` | Read the initial markdown from a file (`-` for stdin) |
| `--media-file` | string | `""` | Make the note from this local audio or video file (5 GB or less): upload and transcribe it. Not with markdown content |
| `--template` | string | `""` | Summary template (custom template) ID; only with `--media-file` |

**Examples**

```bash
rimo note create                                            # empty, auto-titled note
rimo note create --title "Blog draft"
rimo note create --title "Blog draft" $'# Intro\nNotes go here.'   # multi-line markdown
rimo note create --markdown-file draft.md --team team_abc123
cat draft.md | rimo note create --markdown-file - --title "Blog draft"
rimo note create --title "Blog draft" --dry-run             # preview, no note created
rimo note create --title "Blog draft" --fields id           # just the new IDs
rimo note create --media-file standup.m4a                   # transcribe a local recording
rimo note create --media-file call.mp4 --team team_abc123 --locale en-US --title "Kickoff"
```

**Output (stdout, JSON)**

```json
{
  "note": { "id": "note_abc123", "title": "Blog draft", "...": "..." },
  "document": { "id": "doc_xyz789", "primary": true, "...": "..." }
}
```

Keep both IDs — `rimo note append` takes the note ID *and* the document ID.

Field reference: [Note](responses.md#note) and [Document](responses.md#document).
With `--dry-run` the response is a placeholder example plus `"dry_run": true` —
see [Dry-run output](responses.md#dry-run-output).

With `--media-file` the output is the transcription's response, `{"note": {...}}`:
there is no document yet, because the summary is written after transcription. The
command returns as soon as transcription has started. The upload resumes by itself if
the connection drops, and transcription is requested once: after a server or network
error, check `rimo note list` before running the command again.

The printed note leaves out `source` and `participants`. `rimo note get` on the
same note still returns those fields.

With `--media-file`, `--dry-run` checks the inputs and the upload-URL request against
the API specification and prints the specification's placeholder response, as it does
for a text note. No media is uploaded and `/transcribe` is not called, so the output is
neither a real upload URL nor a transcription result.

**Errors**

`400` for a malformed body, an unsupported `locale`, or a disabled channel; `403`
if you are not a member of the given team. With `--media-file`: `409` if the upload was
already used for a note; the file, `--team` and `--locale` are checked before anything is
uploaded. See
[Output & errors](output-and-errors.md) for the error JSON shape and exit code.

---

### `rimo note append`

Merge markdown into a note's document as a new section, preserving heading and
list structure. Appends to the end by default.

Requires edit access to the note and a token with the `notes:write` scope.

**Syntax**

```
rimo note append <note_id> <document_id> [markdown] [flags]
```

The markdown is required — pass it as the positional argument or via
`--markdown-file` (`-` reads stdin), not both. For multi-line markdown inline,
use bash/zsh `$'…'` quoting (`\n` = newline). Find a note's document IDs with
`rimo note document list <note_id>`.

**Flags**

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--position` | string | `end` | Insertion position: `end` (append) or `start` (prepend) |
| `--markdown-file` | string | `""` | Read the markdown from a file (`-` for stdin) |

**Examples**

```bash
rimo note append note_abc123 doc_xyz789 $'## Action items\n- Ship the release notes'
rimo note append note_abc123 doc_xyz789 --markdown-file section.md
rimo note append note_abc123 doc_xyz789 --position start "## Summary"
rimo note ask "what did we decide?" | rimo note append note_abc123 doc_xyz789 -
rimo note append note_abc123 doc_xyz789 "## Notes" --dry-run
```

**Output (stdout, JSON)**

```json
{
  "document": {
    "id": "doc_xyz789",
    "export_markdown": "# Intro\n\n## Action items\n\n- Ship the release notes",
    "...": "..."
  }
}
```

`export_markdown` reflects the document after the merge, so you can confirm what
landed. Field reference: [Document](responses.md#document).
With `--dry-run` the response is a placeholder example plus `"dry_run": true`,
not a preview of your merge — see [Dry-run output](responses.md#dry-run-output).

**Errors**

`400` for empty markdown or an invalid `--position`; `403` without edit access;
`404` for an unknown note or document; `409` if the note or document is locked.
See [Output & errors](output-and-errors.md) for the error JSON shape and exit code.

### `rimo note asset list`

List the file attachments — uploaded files and images embedded in the body —
referenced by a note's documents.

**Syntax**

```
rimo note asset list <note_id|link> [--document-id <document_id>]
```

Instead of the note ID you can pass a Rimo link to the note — a note link,
a share link or an older share link — exactly as with
[`rimo note get`](#rimo-note-get), with the same errors.

By default, lists attachments across every document on the note. Pass
`--document-id` to scope the listing to one document instead. Find a note's
document IDs with `rimo note document list <note_id>`.

Each attachment carries a `summary_status` that says whether its short
`summary` is available. `summary` is included exactly when `summary_status` is
`completed`:

| `summary_status` | Meaning |
|------------------|---------|
| `none` | No summary for now, and analysis may not have started yet: a newly uploaded attachment can show `none` for a short time before it moves to `pending` or `processing`. Also used when the file type is not analyzed, nothing readable was found in it, or an image was skipped because the note already has the maximum number of analyzed images (200) |
| `pending` | Waiting to be analyzed |
| `processing` | Being analyzed |
| `completed` | The summary is available |
| `failed` | The latest analysis failed; some failures are retried automatically, so it can still change |

> Attachment analysis is currently enabled for selected organizations only. In
> other organizations every attachment shows `none`, and `rimo note asset get`
> reports `Not analyzed`.

Use `rimo note asset get` for the full analysis and the extracted text.

**Flags**

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--document-id` | string | `""` | List assets for this document only, instead of every document on the note |

**Examples**

```bash
rimo note asset list note_abc123
rimo note asset list note_abc123 --document-id doc_xyz789
rimo note asset list note_abc123 --fields id,name
rimo note asset list 'https://rimo.app/shares/<token>'   # a note shared with you by link
```

**Output (stdout, JSON)**

```json
{
  "assets": [
    {
      "id": "b1f0c2d4-5e6a-47b8-9c0d-1e2f3a4b5c6d",
      "name": "2026Q3_pricing.pptx",
      "mime_type": "application/vnd.openxmlformats-officedocument.presentationml.presentation",
      "size_bytes": 4194304,
      "uploaded_at": "2026-08-06T15:04:05Z",
      "summary_status": "completed",
      "summary": "Proposed Q3 price changes per plan and the migration schedule."
    }
  ]
}
```

**Output (stdout, `--pretty`, 100 columns)**

```
ID                                    NAME          SUMMARY STATUS  UPLOADED AT (JST)  MIME TYPE
b1f0c2d4-5e6a-47b8-9c0d-1e2f3a4b5c6d  2026Q3_pric…  completed       2026-08-07 00:04   application/…

1 asset
```

Field reference: [Asset](responses.md#asset).

**Errors**

`403` without access to the note; `404` for an unknown note or document.
See [Output & errors](output-and-errors.md) for the error JSON shape and exit code.

### `rimo note asset get`

Show one attachment: its details, the summary and other results of its
analysis, and the text extracted from the file, as Markdown.

**Syntax**

```
rimo note asset get <note_id|link> <asset_id> [--json]
```

Instead of the note ID you can pass a Rimo link to the note — a note link,
a share link or an older share link — exactly as with
[`rimo note get`](#rimo-note-get), with the same errors.

Get attachment IDs from `rimo note asset list <note_id>`.

The Markdown has a header with the attachment's details and analysis state,
then `## Summary` when the analysis produced one, and finally `## Content`
with the extracted text exactly as stored — including its
`<!-- @loc page_from=… page_to=… -->` page markers.

Anything short of a complete result is stated in a note above the content:

| Situation | What the output says |
|-----------|----------------------|
| The attachment has not been analyzed (for example, it was uploaded before attachment analysis was available) | `Not analyzed` — no summary or content |
| The analysis is queued or still running | `Analysis pending` / `Analysis in progress` — try again later |
| The file type is not analyzed | `Not supported` |
| The image was skipped because the note already has the maximum number of analyzed images (200); the analysis status is `skipped` with error code `image_limit_reached` | `Not analyzed` — no summary or content |
| The analysis failed | `Analysis failed` with the error code; text extracted before the failure is still shown when there is some |
| Only part of the file could be read | `Partial coverage` |
| Images or charts were not read | `Unread visuals` with their pages |
| The text is larger than 1 MiB | `Truncated` — the first 1 MiB is shown, with the full size |

This command only reads results that already exist; it never starts or
re-runs an analysis. Like `rimo note get --full`, it counts toward the daily
limit on reading note contents.

**Flags**

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--json` | bool | `false` | Print the response as JSON instead of Markdown. `--fields` / `--excludes` / `--pretty` then apply to its top-level keys. |

**Examples**

```bash
rimo note asset get note_abc123 b1f0c2d4-5e6a-47b8-9c0d-1e2f3a4b5c6d
rimo note asset get note_abc123 b1f0c2d4-5e6a-47b8-9c0d-1e2f3a4b5c6d --json
rimo note asset get note_abc123 b1f0c2d4-5e6a-47b8-9c0d-1e2f3a4b5c6d --json --excludes content
```

**Output (stdout, Markdown)**

```markdown
# 2026Q3_pricing.pdf

- ID: b1f0c2d4-5e6a-47b8-9c0d-1e2f3a4b5c6d
- Type: application/pdf
- Size: 205.9 KB
- Uploaded: 2026-08-06T15:04:05Z
- Analysis: completed
- Coverage: text
- Pages: 2
- Vision applied: no
- Document type: pricing proposal
- Language: en

## Summary

Proposed Q3 price changes per plan and the migration schedule.

## Content

<!-- @loc page_from=1 page_to=1 -->
## Q3 pricing
...
```

With `--json`: `{asset, analysis, content, content_size_bytes, content_truncated}` —
see [AssetDetail](responses.md#assetdetail).

**Errors**

`403` when you cannot read the note; `404` when the note does not exist, or
the attachment is not one `rimo note asset list` shows for it; `429` when the
daily limit is reached. Errors are always JSON — see
[Output & errors](output-and-errors.md) for the shape and exit codes.

### `rimo note asset upload`

Upload a local file and insert it into a note's document as an image or file,
in one step: create the asset record, upload the file bytes to the signed URL
the backend returns, then attach it.

Requires edit access to the note and the `notes:write` scope.

**Syntax**

```
rimo note asset upload <note_id> <file> [flags]
```

Omit `--document-id` to attach to the note's primary document (created if it
doesn't exist yet). Pass `--document-id` to attach to one exact document
instead (from `rimo note document list <note_id>`) — that document must
already exist; there is no fallback to the primary document.

Without `--section-title`, `--position` places the file at the start or end of
the document. With `--section-title`, it places it in the section under that
heading instead: `start` right after the heading, `end` (the default) at the
end of the section, after any subsections. If no heading matches, the command
fails with a 404 and the document is not changed.

The heading text must match exactly, including case: `Backend` and `backend`
are different headings. Surrounding spaces and leading `#` marks are ignored.

If several headings have the same text, the file is placed relative to the
first one. The upload still succeeds — exit code 0 and the same JSON on
stdout — and a warning is printed to stderr:

```text
warning: Multiple headings named "Backend" were found. The attachment was placed relative to the first matching heading.
```

The MIME type is always auto-detected from the file extension — there is no
override flag. Supported types: images (`.jpg`, `.jpeg`, `.png`, `.webp`),
PDF (`.pdf`), and Office documents (`.doc`, `.docx`, `.xls`, `.xlsx`, `.ppt`,
`.pptx`). A file with any other extension, or no extension, is rejected
before any request is made.

Maximum file size: 10MB for images, 100MB for other files. An oversized file
is rejected locally, before any request is made; the backend enforces the
same limit as the final authority.

The attach flags are checked the same way, before the asset is created, so a
value the attach step would refuse never leaves an uploaded file behind:
`--alt`, `--width`, `--height` and `--section-title` must be within the limits
in the table, a non-empty `--position` must be `start` or `end`, a given
`--section-title` must have text left after surrounding spaces and leading `#`
marks are removed (omit the flag to place the file in the document), and a
given `--document-id` must not be blank, `.` or `..` (omit the flag for the
primary document). Any of these exits with `validation_error` (exit 4).

**Flags**

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--document-id` | string | not sent | Attach to this document instead of the note's primary document |
| `--name` | string | file's base name | Asset name |
| `--alt` | string | not sent | Alt text for an image, up to 1000 characters (omitted — the backend defaults it to the asset's name) |
| `--width` | int | not sent | Image width in pixels, 1–10000 |
| `--height` | int | not sent | Image height in pixels, 1–10000 |
| `--position` | string | `end` | Insertion position: `start` or `end` |
| `--section-title` | string | not sent | Exact, case-sensitive heading text of the section to insert into, up to 1000 characters |

**Examples**

```bash
rimo note asset upload note_abc123 pricing.pptx
rimo note asset upload note_abc123 diagram.png --document-id doc_xyz789
rimo note asset upload note_abc123 report.pdf --position start
rimo note asset upload note_abc123 spec.pdf --section-title "Architecture" --position start
rimo note asset upload note_abc123 photo.jpg --alt "Team photo" --width 1200 --height 800
rimo note asset upload note_abc123 pricing.pptx --dry-run   # preview the create-asset request only
```

**Output (stdout, JSON)**

```json
{
  "asset": { "id": "b1f0c2d4-5e6a-47b8-9c0d-1e2f3a4b5c6d", "name": "pricing.pptx", "...": "..." },
  "document": { "id": "doc_xyz789", "primary": true, "...": "..." }
}
```

Field reference: [Asset](responses.md#asset) and [Document](responses.md#document).
With `--dry-run`, only the create-asset step is simulated — the upload and
attach steps need a real signed URL and asset ID from a real response, which a
client-side simulation can't produce. Response is a placeholder example plus
`"dry_run": true`; see [Dry-run output](responses.md#dry-run-output).

**Errors**

`validation_error` (exit 4, no request sent) for an unsupported file type, an
oversized file, or an attach flag value refused above; from the backend: `400`
(also exit 4) for a value it refuses, such as a `--name` over 255 characters;
`403` without edit access, or if file uploads are disabled for your
organization; `404` for an unknown note, or a `--document-id` that
doesn't belong to (or isn't accessible on) the note; `409` if the note or
document is locked. See [Output & errors](output-and-errors.md) for the error
JSON shape and exit code.

---

### Note media: `rimo note frames`, `storyboard`, `clip`, `media-usage`

Four commands let you (or an AI agent) see a note's video: exact frames at
given times, a storyboard image of a range, and short clips of the video or
audio, plus the quota left for them. They are read-only.

**Access.** Note media is on for every organization. If your organization's
admin (or, for a note of another organization, that organization's admin) has
turned it off, every one of these commands fails with `feature_disabled` (HTTP
`403`, exit 2); retrying does not help.

**Times.** A time is milliseconds from the start of the video (decimals
allowed, e.g. `754321.5`) or `HH:MM:SS(.fff)` / `MM:SS(.fff)` (e.g.
`00:12:34.3215`). It is sent exactly as written, never rounded: the frame
returned for a time `t` is the one on screen at `t` (the last frame whose
presentation time is at or before `t`).

**Quotas.** A note counts once per day against a media limit of 20 notes per
day (`media_notes_per_day`), shared by `frames`, `storyboard` and `clip` and
separate from the daily limit on reading note contents. Frames and clip time
have per-note daily budgets (fetching the same frame or range again is free for
those), and media requests are limited to 20 per minute and 300 per day. When
a limit is reached the command fails with `rate_limit_exceeded` (exit 1), and
`details` names the `limit_scope`, `limit`, `used` and `reset_at`. In the quota
counters, `limit: 0` means no limit — you are exempt from that quota, not out
of it. Check the counters first with `rimo note media-usage`.

**Note links.** Instead of the note ID, all four commands take a Rimo link to
the note — a note link, a share link or an older share link — exactly as
[`rimo note get`](#rimo-note-get) does, with the same errors. File names and
output always use the note's ID, never a share link's token.

`--dry-run` is refused (exit 4) on all four commands.

#### `rimo note frames`

Save the video frames shown at the given times as JPEG files.

```
rimo note frames <note_id|link> --at <time> [--at <time>...] [--offset-frames N] [--width 512|768|1280] [--output-dir DIR]
```

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--at` | time | — | Time of a frame. Repeat it for up to 10 frames. Required. |
| `--offset-frames` | int | `0` | Step this many frames from each selected frame (`-300` to `300`; negative = earlier), to walk a scene frame by frame. |
| `--width` | int | `768` | Image width in px: `512`, `768` or `1280`; never larger than the video. |
| `--output-dir` | string | `.` | Directory to save the JPEG files in (created if missing). |

Each frame is saved as `<note_id>_<frame time>ms.jpg`. stdout is the response
with each frame's image replaced by the saved file's path (`file`), plus each
frame's own time (`frame_pts_ms`), the previous and next frame times, the
transcript around it, and the quota usage after the call. `--fields` /
`--excludes` apply to each frame.

```bash
rimo note frames note_abc123 --at 00:12:34.3215 --at 754400
rimo note frames note_abc123 --at 12:34 --offset-frames 1 --output-dir frames
```

```json
{
  "note_id": "note_abc123",
  "frames": [
    {
      "requested_ms": 754321.5,
      "offset_frames": 0,
      "frame_pts_ms": 754300,
      "prev_frame_pts_ms": 754266.7,
      "next_frame_pts_ms": 754333.3,
      "width": 768,
      "height": 432,
      "mime_type": "image/jpeg",
      "file": "note_abc123_754300ms.jpg",
      "transcript": [{ "start_ms": 752000, "end_ms": 756000, "speaker": "Yamada", "text": "Here is the new pricing slide." }]
    }
  ],
  "usage": { "frames": { "used": 1, "limit": 60, "resets_at": "2026-12-12T00:00:00Z" } }
}
```

#### `rimo note storyboard`

Save one JPEG that lays out evenly spaced exact frames of a range as a grid —
the cheapest way to look over what happens on screen before picking exact
moments with `rimo note frames`.

```
rimo note storyboard <note_id|link> --from <time> --to <time> [--count N] [--cell-width 256|320|384] [-o FILE]
```

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--from` | time | — | Start of the range. Required. |
| `--to` | time | — | End of the range (included); at most 120 seconds after `--from`. Required. |
| `--count` | int | `9` | Number of cells, `2` to `16`. Each cell counts as one frame against the per-note frame budget. |
| `--cell-width` | int | `320` | Width of each cell in px: `256`, `320` or `384`. |
| `-o`, `--output` | string | `<note_id>_storyboard_<from>-<to>ms.jpg` | File to save the JPEG to. |

stdout is the response with the image replaced by the file's path (`file`);
`cells` gives each cell's time and position in the image, and `transcript` the
speech in the range. `--fields` / `--excludes` apply to each cell.

```bash
rimo note storyboard note_abc123 --from 10:00 --to 11:30
rimo note storyboard note_abc123 --from 600000 --to 690000 --count 16 -o board.jpg
```

#### `rimo note clip`

Cut one or more ranges of a note's recording and join them, in time order,
into one mp4 (video) or m4a (audio only). Each cut is exact. Overlapping or
touching ranges are merged; the total after merging is at most 120 seconds.

```
rimo note clip <note_id|link> --range FROM-TO [--range FROM-TO...] [--format video|audio] [-o FILE]
```

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--range` | `FROM-TO` | — | A range to cut; each side is a time. Repeat it for up to 10 ranges. Required. |
| `--format` | string | `video` | `video` (mp4) or `audio` (m4a). |
| `-o`, `--output` | string | — | Also download the clip to this file. |

stdout carries a download URL valid for 15 minutes (`clip.url`) and the
normalized ranges. With `-o`, the clip is also saved to that file and its path
is added as `clip.file`. If that download fails, the JSON is still printed with
the error as `clip.download_error`, a warning goes to stderr and the exit code
is 1 — download the clip from `clip.url` before `clip.expires_at`. Asking for
the same ranges again returns the file already made. An AI model cannot watch
video: to see what is on screen, use `storyboard` or `frames`.

```bash
rimo note clip note_abc123 --range 10:00-10:30 --range 754321.5-760000 -o clip.mp4
rimo note clip note_abc123 --range 00:05:00-00:06:00 --format audio -o clip.m4a
```

```json
{
  "note_id": "note_abc123",
  "clip": {
    "url": "https://storage.googleapis.com/...",
    "expires_at": "2026-12-11T10:15:00Z",
    "ranges": [{ "from_ms": 600000, "to_ms": 630000 }],
    "duration_ms": 30000,
    "format": "video",
    "mime_type": "video/mp4",
    "file": "clip.mp4"
  },
  "usage": { "clip_ms": { "used": 30000, "limit": 600000, "resets_at": "2026-12-12T00:00:00Z" } }
}
```

#### `rimo note media-usage`

Show whether the note has a video, its length, and the media quotas after the
calls made so far. This command consumes no quota.

```
rimo note media-usage <note_id|link>
```

```json
{
  "note_id": "note_abc123",
  "has_video": true,
  "duration_ms": 1200000,
  "usage": {
    "frames": { "used": 3, "limit": 60, "resets_at": "2026-12-12T00:00:00Z" },
    "clip_ms": { "used": 0, "limit": 600000, "resets_at": "2026-12-12T00:00:00Z" },
    "requests_per_minute": { "used": 1, "limit": 20 },
    "requests_per_day": { "used": 4, "limit": 300, "resets_at": "2026-12-12T00:00:00Z" },
    "media_notes_per_day": { "used": 1, "limit": 20, "resets_at": "2026-12-12T00:00:00Z" }
  }
}
```

**Errors (all four commands)**

`feature_disabled` (`403`, exit 2) when your organization (or the note's
organization) has turned note media off; `403` when you
cannot read the note; `404` when it does not exist; `429`
`rate_limit_exceeded` (exit 1) when a quota is reached; `504` when the media
work took too long — retry with fewer times, a shorter range or a smaller
`--count`, not the same request. Errors are always JSON — see
[Output & errors](output-and-errors.md).

---

## Teams

### `rimo team list`

List teams in your organization. The returned team IDs can be passed to
`rimo note list --team <id>` to list a team's notes across all its members.

**Syntax**

```
rimo team list [--page-size <int>] [--page-token <string>] [--include-organization]
```

**Flags**

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--page-size` | int | `0` | Page size (`0` lets the server pick the default, currently 20; the server uses at most 1000). A negative value exits 4. |
| `--page-token` | string | `""` | Cursor from a previous call's `next_page_token` |
| `--include-organization` | bool | `false` | Also return your organization's own folder (see below) |

**Examples**

```bash
rimo team list
rimo team list --page-size 5
rimo team list --page-size 5 --page-token "eyJpZCI6..."
rimo team list --fields id,name
rimo team list --include-organization
```

**Output (stdout, JSON)**

```json
{
  "teams": [
    {
      "id": "04EFtBS4DT4pWnZV7jBU",
      "name": "Engineering",
      "category": "team",
      "is_private_channel": false,
      "member_ids": ["1F9ikNPMAMZXiVNyujFPIDKJujW2", "AZ2zlcmEGKMeD30Fn4tAiuzd3U63"],
      "parent_id": "Dt788f7DnXb6azxNJMcO",
      "created_at": "2023-11-09T04:49:09.50961Z",
      "updated_at": "2024-06-24T01:53:51.906584Z"
    }
  ],
  "next_page_token": "eyJpZCI6..."
}
```

A team's `name` is the folder name you see in the Rimo app. Field reference:
[Team](responses.md#team).

**Your organization's own folder**

Alongside its team folders, an organization has a folder of its own — notes live
in it like any other folder, and its `id` is the organization's id. It is left
out by default; `--include-organization` returns it, with
`"category": "organization"` to tell it apart from a team folder.

It is added to the **first page only**, so that page carries one row more than
`--page-size` and later pages are unaffected.

---

## Misc

### `rimo version`

Print the CLI version.

**Syntax**

```
rimo version
```

**Output (stdout, plain text)**

```
rimo version 1.0.0
```

---

### `rimo mcp`

Run the Rimo MCP server on stdio, so an MCP client (Claude Code, Cursor, Claude
Desktop, …) can read your notes through tools instead of shell commands.

**Syntax**

```
rimo mcp
```

**Output**

None — this is a long-running server that speaks the Model Context Protocol on
stdin/stdout, not a data command. Do not run it by hand; configure it in your
MCP client. See [What you can do with MCP](mcp.md) and the
[Rimo in Coding Tools](setup-guide.md).

---

### `rimo upgrade`

Upgrade the installed binary to the latest release.

`rimo upgrade` installs the **latest** release when it is newer than the running version — there is no flag to pin or downgrade to an older version. The release archive is downloaded over HTTPS and its checksum is verified against the release's `checksums.txt` before the running binary is replaced; no login is required.

**Syntax**

```
rimo upgrade [--check] [--use-sudo]
```

**Flags**

| Flag | Description |
|------|-------------|
| `--check` | Report whether an update is available; do not download or install. |
| `--use-sudo` | Retry via `sudo install -m 0755` if the install path is not writable. Opt-in. |

**Output (stdout, plain text)**

One of:

```
Already on the latest version (v1.0.0).
Already on v1.1.0, which is newer than the latest release (v1.0.0). Nothing to install.
Update available: v1.0.0 → v1.1.0. Run: rimo upgrade
Upgraded rimo from v1.0.0 → v1.1.0.
```

Only a newer release is installed. If the latest release is older than the
running version (for example, after a release was withdrawn), nothing is
installed. To install a specific release, follow
[Manual install](installation.md#manual-install). If the latest release's tag
is not a full version (`v1.2.3`, optionally with a prerelease suffix such as
`-rc.1`), the command fails with an error and installs nothing.

Progress messages go to **stderr**, so a script capturing stdout sees only the
final status line.

**Examples**

```bash
rimo upgrade --check                   # is there a newer release?
rimo upgrade                           # latest
sudo rimo upgrade --use-sudo           # retry under sudo for root-owned install dirs
```

**Errors**

See [Output & errors](output-and-errors.md) for the error JSON shape and exit code.

**Startup update notice**

Every invocation runs a non-blocking background version check. If a newer release
is available, a single line is written to **stderr** (never stdout):

```
rimo: update available v1.0.0 → v1.1.0 (run: rimo upgrade)
```

The notice is suppressed when the binary is a local dev build, when
`RIMO_NO_UPDATE_CHECK` is set, when `CI` is set, or for the `upgrade`, `version`,
and `--help` invocations. The result is cached for 24 hours.
