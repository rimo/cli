<!-- 翻訳時の注意: 見出し（## Note, ### Login and switch result など）は英語のまま
     にしてください。commands.md と output-and-errors.md から `responses.md#...` で
     リンクしており、日本語の見出しにするとアンカーが壊れます（VitePress は見出し
     ID を NFKD 正規化するため、濁点を含む日本語アンカーはリンク先と一致しません）。 -->

# レスポンスリファレンス

[English](../en/responses.md) | [日本語](../ja/responses.md)

各 `rimo` コマンドが返す値をフィールド単位でまとめたリファレンスです。コマンド
自体（構文・フラグ・例）については [コマンド](commands.md) を、出力の取り決めと
エラー形式については [出力とエラー](output-and-errors.md) を参照してください。

## このページの読み方

- 他ページからリンクされる見出しは英語のままにしています（アンカーを GitHub と
  ドキュメントサイトの両方で安定させるためです）。翻訳しないでください。
- **有無** は **常時**（すべてのレスポンスに含まれる）か **任意** のどちらかです。
  任意のフィールドは値がないとき**キーごと省略**されます。`null` や `""` として
  返るわけではないので、空の値と比較するのではなくキーの有無を確認してください。
  唯一の例外が [`Participant.user_id`](#participant) で、常に含まれますが Rimo
  アカウントを持たない話者では `""` になります。
- タイムスタンプはオフセット付きの RFC 3339 文字列です。例:
  `"2026-07-05T15:45:20.47178+09:00"`。オフセットはフィールドやコマンドによって
  異なる（UTC の `Z` のものもある）ため、文字列ではなく時刻として比較してください。
- キーの順序は取り決めの一部ではありません。順序に依存しないでください。

## 各コマンドが返すもの

| コマンド | 形式 | 形状 |
|---------|--------|-------|
| [`rimo auth login`](commands.md#rimo-auth-login) | JSON | [ログインと切り替えの結果](#login-and-switch-result) |
| [`rimo auth logout`](commands.md#rimo-auth-logout) | JSON | [ログアウト結果](#logout-result) |
| [`rimo auth status`](commands.md#rimo-auth-status) | JSON | [認証ステータス](#auth-status) |
| [`rimo auth switch`](commands.md#rimo-auth-switch) | JSON | [ログインと切り替えの結果](#login-and-switch-result) |
| [`rimo note list`](commands.md#rimo-note-list) | JSON | `{notes: `[Note](#note)`[], next_page_token}` |
| [`rimo note get`](commands.md#rimo-note-get) | JSON | `{note: `[Note](#note)`}` |
| `rimo note get --list-documents`（非推奨） | JSON | `{documents: `[Document](#document)`[]}` |
| `rimo note get --full`、および非推奨の `--transcript` / `--document` / `--meeting-chat` / `--document-id` | プレーンテキスト | [Note content](#note-content) |
| [`rimo note transcript get`](commands.md#rimo-note-transcript-get) | プレーンテキスト | [Transcript](#transcript) |
| `rimo note transcript get --format json` | JSON | `{note_id, segments: `[Transcript segment](#transcript-segment)`[]}` |
| [`rimo note document list`](commands.md#rimo-note-document-list) | JSON | `{documents: `[Document](#document)`[]}` |
| [`rimo note document get`](commands.md#rimo-note-document-get) | Markdown | `# <タイトル>` とドキュメント本文 |
| `rimo note document get --format json` | JSON | `{document: `[Document](#document)`}` |
| [`rimo note chat get`](commands.md#rimo-note-chat-get) | プレーンテキスト | [Meeting chat](#meeting-chat) |
| `rimo note chat get --format json` | JSON | `{web_meeting_chat_messages: `[Meeting chat message](#meeting-chat-message)`[]}` |
| [`rimo note search`](commands.md#rimo-note-search) | JSON | `{notes: `[Search result](#search-result)`[], total_count}` |
| [`rimo note ask`](commands.md#rimo-note-ask) | プレーンテキスト | [Ask answer](#ask-answer) |
| [`rimo note create`](commands.md#rimo-note-create) | JSON | `{note: `[Note](#note)`, document: `[Document](#document)`}` |
| [`rimo note append`](commands.md#rimo-note-append) | JSON | `{document: `[Document](#document)`}` |
| [`rimo note asset list`](commands.md#rimo-note-asset-list) | JSON | `{assets: `[Asset](#asset)`[]}` |
| [`rimo note asset get`](commands.md#rimo-note-asset-get) | Markdown | [Attachment](#attachment) |
| `rimo note asset get --json` | JSON | [AssetDetail](#assetdetail)（1件のフラットなレコード） |
| [`rimo note asset upload`](commands.md#rimo-note-asset-upload) | JSON | `{asset: `[Asset](#asset)`, document: `[Document](#document)`}` |
| [`rimo note frames`](commands.md#rimo-note-frames) | JSON | `{note_id, video, frames: [...], usage}` — 各フレームの画像はファイルに保存され、そのパスが `file` に入ります |
| [`rimo note storyboard`](commands.md#rimo-note-storyboard) | JSON | `{note_id, file, width, height, columns, rows, cells: [...], transcript, usage}` — 画像は `file` に保存されます |
| [`rimo note clip`](commands.md#rimo-note-clip) | JSON | `{note_id, clip: {url, expires_at, ranges, duration_ms, format, mime_type, file?}, transcript, usage}` |
| [`rimo note media-usage`](commands.md#rimo-note-media-usage) | JSON | `{note_id, has_video, duration_ms, usage}` |
| [`rimo team list`](commands.md#rimo-team-list) | JSON | `{teams: `[Team](#team)`[], next_page_token}` |
| [`rimo version`](commands.md#rimo-version) | プレーンテキスト | バージョン 1 行 |
| [`rimo upgrade`](commands.md#rimo-upgrade) | プレーンテキスト | ステータス 1 行 |
| [`rimo mcp`](commands.md#rimo-mcp) | — | stdio 上の MCP サーバーであり、データを返すコマンドではありません。[MCP](mcp.md) を参照。 |

`rimo login` と `rimo logout` は `rimo auth login` / `rimo auth logout` の
エイリアスで、同じ形状を返します。

どのコマンドも失敗する可能性があり、その場合は
[エラーオブジェクト](output-and-errors.md#エラー形式) を出力し、0 以外の
[終了コード](output-and-errors.md#終了コード) で終わります。終了コードは失敗の種類によって決まります。

## Envelopes

すべての JSON レスポンスは、ペイロード（本体）を
コンテナキーで包み、スカラーのメタデータをその隣に並べます。この包みをエンベロープと呼びます。

| エンベロープ | 返すコマンド |
|----------|-------------|
| `{notes: [...], next_page_token: "..."}` | `note list` |
| `{notes: [...], total_count: <int>}` | `note search` |
| `{teams: [...], next_page_token: "..."}` | `team list` |
| `{note: {...}}` | `note get` |
| `{documents: [...]}` | `note document list`、`note get --list-documents`（非推奨） |
| `{note: {...}, document: {...}}` | `note create` |
| `{document: {...}}` | `note append`、`note document get --format json` |
| `{web_meeting_chat_messages: [...]}` | `note chat get --format json` |
| `{accounts: [...], active_account: "..."}` | `auth status` |

`--fields` と `--excludes` はエンベロープの**内側のレコード**に適用され、スカラーの
メタデータ（`next_page_token`、`total_count`、`active_account`）は常に保持されます。
つまり `rimo note list --fields id,title` は各ノートを絞り込みつつ
`next_page_token` は残します。詳しくは
[出力とエラー](output-and-errors.md) の「フィールドのフィルタリング」を参照して
ください。

`next_page_token` はカーソルです。`--page-token` に渡すと次のページを取得でき、
返らなくなったら終わりです。

## Note

`note get` と `note create` は `{note: ...}` の中で、`note list` は
`{notes: [...]}` の中で返します。

| フィールド | 型 | 有無 | 説明 |
|-------|------|----------|-------------|
| `id` | string | 常時 | ノートの ID。`note get`、`note append` などのノートコマンドに渡します。 |
| `title` | string | 常時 | ノートのタイトル。 |
| `state` | string | 常時 | 録画・文字起こしパイプライン上の状態。[ノートの state](#note-states) を参照。 |
| `duration` | integer | 常時 | メディアの長さ（**ミリ秒**）。録音のないノートは `0`。 |
| `created_at` | string | 常時 | ノートの作成日時。 |
| `updated_at` | string | 常時 | ノートの最終更新日時。`note list --updated-since` で絞り込めます。 |
| `user_id` | string | 任意 | ノートの所有者のユーザー ID。 |
| `organization_id` | string | 任意 | ノートが属する組織の ID。個人ノートでは省略されます。 |
| `team_id` | string | 任意 | ノートが属するチームの ID。個人ノートでは省略されます。`note list --team` に渡せます。 |
| `locale` | string | 任意 | 文字起こしの言語設定。例: `ja-JP`。 |
| `media_type` | string | 任意 | 添付メディアの種別。例: `audio`、`none`。 |
| `source` | string | 任意 | ノートの作成経路。例: `none`、`zoom_import`。連携の追加に伴い値は増えます。 |
| `held_at` | string | 任意 | 会議の開催日時。`note list --since` / `--until` で絞り込めます。 |
| `memo` | string | 任意 | ノートに追加された自由記述のメモ。 |
| `share_mode` | string | 任意 | URL 共有の設定: `nothing`（共有しない）、`view`、`edit`。 |
| `custom_template_id` | string | 任意 | 議事録に使ったカスタムテンプレートの ID。 |
| `webhook_url` | string | 任意 | 処理完了時に呼ばれる Webhook。 |
| `document_markdown` | string | 任意 | メインのドキュメントの Markdown。下の注意を参照。 |
| `tags` | string[] | 任意 | ノートに付与されたタグ名。下の注意を参照。 |
| `participants` | [Participant](#participant)[] | 任意 | 会議の参加者。下の注意を参照。 |

**`note list` と `note get` はメタデータのみを返します。** `document_markdown`、
`tags`、`participants` は返しません。ノートのコンテンツの読み込みが重い処理であり、
多くの呼び出し側はメタデータだけを必要とするためです。コンテンツを読むには
`note get --full`、またはノートの一部を読むコマンド（`note transcript get`、
`note document list`、`note document get`、`note chat get`）を使ってください。これらは
[プレーンテキスト](#プレーンテキストの出力) または JSON のレコードを返します。

### Note states

`state` は録画・音声変換・音声認識を通したノートの状態を表します。値は増えうる
オープンな集合として扱い、必要な値だけを判定し、未知の値も安全に扱えるように
してください。

| state | 意味 |
|-------|---------|
| `NOTE_CREATED` | 音源を登録せず、ノートを作成しただけの状態（`note create` など）。 |
| `NOT_SCHEDULED` | Bot による自動録画が予約されていない状態。 |
| `RECORDING_SCHEDULED` | Bot による自動録画が予約済みの状態。 |
| `RECORDING_WAITING` | Bot が会議に参加し、録画開始（ホストの承認など）を待っている状態。 |
| `RECORDING_STARTED` | Bot による自動録画が進行中の状態。 |
| `RECORDING_PAUSED` | Bot による自動録画が一時停止中の状態。 |
| `RECORDING_DONE` | Bot による自動録画が終了した状態。 |
| `RECORDING_FAILED` | Bot による自動録画が失敗し、基本的にリトライできない状態。 |
| `MIC_RECORDING_REQUESTED` / `MIC_RECORDING_STARTED` / `MIC_RECORDING_DONE` | マイク録音が未開始／進行中／終了の状態。 |
| `HARDWARE_RECORDING_REQUESTED` / `HARDWARE_RECORDING_STARTED` | ハードウェア録音が未開始／進行中の状態。 |
| `TRANSCRIPTION_DONE` | リアルタイム文字起こしは完了したが、メディアがアップロードされていない状態。 |
| `MEDIA_PREPARING` | 動画・音声のアップロード中の状態。 |
| `VC_WAITING` | 音声がアップロードされ、解析許可を待っている状態。 |
| `VC_REQUESTED` | 音声変換の処理中。 |
| `VC_ERROR` | 音声変換処理が失敗した状態。 |
| `ASR_PROCESSING` | 音声認識の処理中。 |
| `ASR_ERROR` | 音声認識処理が失敗した状態。 |
| `ASR_DONE` | 音声認識処理が完了し、文字起こしと議事録が利用できる状態。 |

## Participant

[Note](#note) の `participants` 配列の中で返る会議の参加者です。

| フィールド | 型 | 有無 | 説明 |
|-------|------|----------|-------------|
| `user_id` | string | 常時 | 参加者の Rimo ユーザー ID。Rimo アカウントを持たない話者では空になります。`note search --participant` に渡せます。 |
| `id` | string | 任意 | 内部の参加者 ID。 |
| `name` | string | 任意 | 表示名。 |
| `email` | string | 任意 | メールアドレス。 |
| `calendar_name` | string | 任意 | カレンダー予定から作成されたノートでの、予定上の参加者名。 |
| `speaker_id` | string | 任意 | 話者分離の識別子。文字起こしの各行をこの参加者に対応づけるのに使います。 |

## Document

ノートに紐づくドキュメント（議事録）です。1 つのノートに複数（翻訳版、別テンプレート
など）持つことができ、`primary` がメインのドキュメントを示します。

`note document list`（`export_markdown` なし）と `note get --list-documents` は
`{documents: [...]}` の中で、`note create` と
`note append`、`note document get --format json` は `{document: ...}` の中で返します。

| フィールド | 型 | 有無 | 説明 |
|-------|------|----------|-------------|
| `id` | string | 常時 | ドキュメントの ID。`note document get` や `note append` に渡します。 |
| `note_id` | string | 常時 | このドキュメントが属するノートの ID。 |
| `title` | string | 常時 | ドキュメントのタイトル。 |
| `primary` | boolean | 常時 | ノートのメインの議事録なら `true`。 |
| `created_at` | string | 常時 | ドキュメントの作成日時。 |
| `updated_at` | string | 常時 | ドキュメントの最終更新日時。 |
| `export_markdown` | string | 任意 | ドキュメント本文（Markdown）。`note document list` では返りません。 |
| `locale` | string | 任意 | ドキュメントの言語。例: `ja-JP`。 |
| `category` | string | 任意 | ドキュメントの種別。例: `agenda`、`summary`、`translation`。 |
| `template_mode` | string | 任意 | 生成に使われたテンプレート。例: `minutes`。 |
| `custom_template_id` | string | 任意 | 使われたカスタムテンプレートの ID。 |

**`note get --list-documents`（非推奨）はすべてのドキュメントの `export_markdown` を丸ごと含みます。**
そのためレスポンスはノートのコンテンツ量に比例して大きくなり、翻訳版がいくつかある
ノートでは数十 KB になることもあります。ID とタイトルだけが必要なときは、本文なしで
一覧を返す `note document list` を使ってください:

```bash
rimo note document list <note_id>
```

## Asset

ノートのドキュメントが参照している添付ファイル（アップロードされたファイルや、
本文に埋め込まれた画像）です。

`note asset list` が `{assets: [...]}` の中で返すほか、`note asset upload`
がアップロードした添付ファイル 1 件を `{asset: ...}` として、`note asset get --json`
が [AssetDetail](#assetdetail) の `asset` として返します。

| フィールド | 型 | 有無 | 説明 |
|-------|------|----------|-------------|
| `id` | string | 常に | 添付ファイルの ID。 |
| `name` | string | 常に | ファイル名。 |
| `mime_type` | string | 任意 | ファイルの MIME タイプ。不明な場合は省略されます。 |
| `size_bytes` | integer | 任意 | ファイルサイズ（バイト）。不明な場合は省略されます — 本文に埋め込まれた画像は通常サイズを持ちません。 |
| `uploaded_at` | string | 常に | アップロード日時。 |
| `summary_status` | string | 常に | `summary` があるかどうか: `none`（現時点で要約が無く、解析がまだ始まっていないこともある — アップロード直後の添付ファイルは `pending` や `processing` に変わる前にしばらく `none` になることがある。解析対象外のファイル形式や、読み取れる内容が無かった場合、ノートの解析済み画像が上限に達していて画像の解析がスキップされた場合も `none`）、`pending`（解析待ち）、`processing`（解析中）、`completed`（要約がある）、`failed`（直近の解析が失敗した。自動で再試行される失敗もあるため、後で変わることがあります）。 |
| `summary` | string | 任意 | 添付ファイルの解析で作成された短い要約。`summary_status` が `completed` のときに限り含まれます。 |

## AssetDetail

添付ファイル1件と、その解析結果・抽出テキストです。`note asset get --json` が返します
（`--json` を付けない場合は同じ内容を Markdown で出力します —
[Attachment](#attachment) を参照）。1件のレコードなので、`--fields` / `--excludes` は
トップレベルのキーに適用されます（`--excludes content` でメタデータのみになります）。

| フィールド | 型 | 有無 | 説明 |
|-------|------|----------|-------------|
| `asset` | [Asset](#asset) | 常に | 添付ファイルの詳細。解析済みの場合は `summary` を含みます。 |
| `analysis` | object | 常に | 解析状態（以下のフィールド）。 |
| `analysis.status` | string | 常に | `none`（未解析）、`pending`、`processing`、`completed`、`unsupported`（解析対象外の形式）、`skipped`（ノートの解析済み画像が上限（200件）に達していたため、画像を解析しなかった。`error_code` は `image_limit_reached`、添付ファイルの `summary_status` は `none`）、`failed` のいずれか。 |
| `analysis.error_code` | string | 任意 | 解析に失敗した理由。`skipped` の画像では `image_limit_reached`。 |
| `analysis.coverage` | string | 任意 | テキストの取得方法: `text`、`ocr`、`visual_description`、`partial`（一部のみ読み取れた）、`none`。 |
| `analysis.page_count` | integer | 任意 | ページ数（分かる場合）。 |
| `analysis.unreadable_page_count` | integer | 任意 | 読み取れなかったページ数（分かる場合）。 |
| `analysis.vision_applied` | boolean | 常に | 画像認識で画像を読み取ったかどうか。 |
| `analysis.unread_visuals` | object | 任意 | 読み取られなかった画像やグラフ: `count`、`kinds`、`pages`、`pages_truncated`（ページの一覧が途中で打ち切られている）。 |
| `analysis.card` | object | 任意 | 解析が完了した場合のみ: `summary`、`document_type`（不明な場合は省略）、`language`。 |
| `content` | string | 任意 | 抽出テキスト（Markdown）。保存されている内容をそのまま、`<!-- @loc page_from=… page_to=… -->` のページマーカーも含めて返します。まだ無い場合は省略されます。解析に失敗した場合でも含まれることがあります。 |
| `content_size_bytes` | integer | 任意 | 抽出テキスト全体のサイズ（バイト）。 |
| `content_truncated` | boolean | 任意 | `content` が 1 MiB で（MCP ツール `note_get_asset` では 200,000 文字で）切り詰められた場合に `true`。 |

添付ファイルを読み取っても、解析が開始・再実行されることはありません。

## Transcript segment

ノートの文字起こしの発話（セグメント）1件です。`note transcript get --format json` が
ノートの `note_id` と並べて `segments` に返します。`--fields` / `--excludes` は各セグメント
のフィールドに適用され、`note_id` は残ります。セグメントは発話の順に並び、文字起こしが
無いノートでは `segments` は `[]` です。単語ごとのデータは含みません。

| フィールド | 型 | 有無 | 説明 |
|-------|------|----------|-------------|
| `start_time` | integer | 常に | セグメントの開始。録音開始からのミリ秒。 |
| `end_time` | integer | 常に | セグメントの終了。録音開始からのミリ秒。 |
| `speaker_uuid` | string | 任意 | セグメントの話者の ID。話者が設定されていない場合は省略されます。 |
| `speaker_name` | string | 任意 | セグメントを話した参加者の名前。話者に一致する参加者がいない場合は省略されます。 |
| `content` | string | 常に | 発話の本文。 |

## Meeting chat message

ノートを録音したウェブ会議（Zoom / Google Meet）のチャットメッセージ1件です。
`note chat get --format json` が古い順に `web_meeting_chat_messages` に返します。
`--fields` / `--excludes` は各メッセージのフィールドに適用されます。会議のチャットが
取得されていないノートでは `web_meeting_chat_messages` は `[]` です。

| フィールド | 型 | 有無 | 説明 |
|-------|------|----------|-------------|
| `id` | string | 常に | メッセージの ID。 |
| `note_id` | string | 常に | メッセージが属するノートの ID。 |
| `sender_name` | string | 常に | 会議での送信者の名前。不明な場合は空文字列。 |
| `is_host` | boolean | 常に | 送信者が会議のホストだった場合は `true`。 |
| `platform` | string | 常に | 送信者について報告されたプラットフォーム（例: `zoom`）。 |
| `text` | string | 常に | メッセージの本文。 |
| `sent_at` | string (RFC 3339) | 常に | メッセージが送信された日時。 |

## Team

`team list` が `{teams: [...]}` の中で返します。

| フィールド | 型 | 有無 | 説明 |
|-------|------|----------|-------------|
| `id` | string | 常時 | チームの ID。`note list --team`、`note search --team`、`note create --team` に渡せます。 |
| `name` | string | 常時 | チーム名。Rimo アプリ上で見えるフォルダ名です。 |
| `category` | string | 任意 | チームフォルダなら `"team"`。`"organization"` は組織自身のフォルダで、`--include-organization` を指定したときだけ返ります。`id` は組織の ID です。 |
| `is_private_channel` | boolean | 常時 | チームのメンバーだけがノートを閲覧できる場合に `true`。 |
| `member_ids` | string[] | 常時 | チームに所属するユーザーの ID。 |
| `created_at` | string | 常時 | チームの作成日時。 |
| `updated_at` | string | 常時 | チームの最終更新日時。 |
| `parent_id` | string | 任意 | 親チームの ID。 |
| `description` | string | 任意 | チームの説明。 |

## Search result

`note search` が `{notes: [...], total_count}` の中で返す検索ヒットです。完全な
[Note](#note) ではなく、検索インデックスが返した内容だけを持ちます。

| フィールド | 型 | 有無 | 説明 |
|-------|------|----------|-------------|
| `id` | string | 常時 | ノートの ID。`note get` に渡せます。 |
| `title` | string | 任意 | ノートのタイトル。 |
| `held_at` | string | 任意 | 会議の開催日時。 |
| `created_at` | string | 任意 | ノートの作成日時。 |
| `owner_name` | string | 任意 | ノート所有者の表示名。`--mode=filter` のみ。 |
| `snippet` | object | 任意 | ヒット箇所の抜粋。`--mode=filter` のみ。下記参照。 |

`--mode=filter` では、`total_count` は権限フィルター前の生のマッチ数です。現在の
ページではなく結果全体を数えており、これが `--page` / `--per` によるページ送りを
成り立たせています。`--mode=semantic` では返却された一意なノート数になります。

**`snippet`** はヒット箇所の抜粋を持ち、マッチした語は強調表示のため HTML タグで
囲まれます。各キーは文字列の配列で、4 つのキーはすべて存在します（その箇所が
マッチしなかった場合は空配列）。

| フィールド | 型 | 有無 | 説明 |
|-------|------|----------|-------------|
| `transcripts` | string[] | 常時 | 文字起こしからの抜粋。 |
| `headings` | string[] | 常時 | 見出しからの抜粋。 |
| `annotations` | string[] | 常時 | アノテーションからの抜粋。 |
| `document_markdowns` | string[] | 常時 | ドキュメント本文からの抜粋。 |

## 認証系のレスポンス

### Login and switch result

`auth login`（および `rimo login`）と `auth switch` が返します。すべての
フィールドが常に含まれます。

| フィールド | 型 | 説明 |
|-------|------|-------------|
| `status` | string | `auth login` では `logged_in`、`auth switch` では `switched`。 |
| `alias` | string | アカウントのエイリアス。`--account` で使います。 |
| `email` | string | サインインしたメールアドレス。 |
| `name` | string | 表示名。未設定ならメールアドレス、次にユーザー ID にフォールバック。 |
| `org` | string | 組織名。未設定なら組織 ID、次に `Personal` にフォールバック。 |

### Logout result

`auth logout`（および `rimo logout`）が返します。すべてのフィールドが常に
含まれます。

| フィールド | 型 | 説明 |
|-------|------|-------------|
| `status` | string | 常に `logged_out`。 |
| `alias` | string | ログアウトしたエイリアス。 |
| `active_account` | string | ログアウト後のアクティブなアカウント。自動昇格はしないため、アクティブだったアカウントをログアウトした場合は空になります。 |

### Auth status

`auth status` が返します。

| フィールド | 型 | 有無 | 説明 |
|-------|------|----------|-------------|
| `active_account` | string | 常時 | アクティブなアカウントのエイリアス。 |
| `accounts` | object[] | 常時 | 保存されているすべてのアカウント。下記参照。 |
| `active_credential` | string | 任意 | 環境変数が設定済みアカウントを上書きしている場合のみ含まれます: `env:RIMO_API_KEY` または `env:RIMO_TOKEN`。含まれるときは、`active_account` ではなくその認証情報がリクエストを認証しています。 |
| `api_key_hint` | string | 任意 | キーをマスクした表示。`env:RIMO_API_KEY` のときのみ含まれます。 |

`accounts` の各要素:

| フィールド | 型 | 有無 | 説明 |
|-------|------|----------|-------------|
| `alias` | string | 常時 | アカウントのエイリアス。`--account` で使います。 |
| `name` | string | 常時 | 表示名。 |
| `org` | string | 常時 | 組織名。 |
| `active` | boolean | 常時 | アクティブなアカウントなら `true`。 |
| `token_status` | string | 常時 | `valid`、`expiring_soon`、`expired`、`unknown`（有効期限を判定できなかった場合）。 |
| `email` | string | 任意 | アカウントのメールアドレス。 |

`auth status` は報告の前に期限切れ・期限間近のトークンを更新するため、
`token_status` は認証情報ストアに最後に書かれた値ではなく現在の状態を反映します。

## プレーンテキストの出力

以下のコマンドは、JSON で包むとかえって扱いにくくなるため、成功時にプレーンテキスト
を出力します。エラーは JSON のままです —
[出力とエラー](output-and-errors.md#エラー形式) を参照してください。

### Note content

`note get --full` は、ノートの中身をそのまま出力します。非推奨のコンテンツ系フラグも
これまでと同じ内容を出力します（代わりのコマンドは[非推奨のフラグ](commands.md#非推奨のフラグ)を参照）。

| フラグ | 出力 |
|------|--------|
| `--transcript`（非推奨） | 文字起こしのセグメントごとに 1 行、`Speaker: content` 形式。話者を特定できなかったセグメントは本文のみを出力します。空のセグメントはスキップされます。 |
| `--document`（非推奨） | メインのドキュメントの Markdown。先頭に `# <title>` が付きます。 |
| `--full` | ヘッダー、文字起こし、メインのドキュメントの順で、`---` の行で区切ります（下の [Full note](#full-note) を参照）。ドキュメントに配置された添付ファイルは、その位置に `[<name>](<asset_id> "<要約>")`（画像は `![<name>](<asset_id> "<要約>")`、要約が無い場合はタイトルなし）として表示します。ドキュメントに配置されていない添付ファイルがある場合は、続けて空行と `## Attachments` を出力します（添付ファイルごとに `- <name> (<id>, <size>[, image])` の行と、要約がある場合は次の行に 2 文字下げた要約）。 |
| `--document-id <id>`（非推奨） | 指定したドキュメントの Markdown。`--document` と同じ形式です。 |
| `--meeting-chat`（非推奨） | ウェブ会議チャットのメッセージごとに 1 行、`[HH:MM] sender: text` 形式（`HH:MM` は JST）。`[HH:MM]` と `sender:` は取得できない場合に省略され、空のメッセージはスキップされます。 |
| `--timestamps` | `--full`（または非推奨の `--transcript`）と併用すると、文字起こしの各行に `[HH:MM:SS]` を付与。**録音開始からの経過時間**であり、実時刻ではありません。開始時刻のないセグメントには付きません。 |

文字起こしやチャットのないノートでは何も出力せず、終了コード 0 で終わります。

この出力からはすべて、端末の制御文字（エスケープ文字や復帰文字など）を取り除きます。
文字起こしのセグメント、チャットのメッセージ、話者名・送信者名、タイトルの中の改行は
空白として出力するため、セグメントとメッセージはそれぞれ 1 行に、タイトルは見出しの行に
収まります。ドキュメント自体の改行、タブやその他の文字はそのままです。

#### Full note

`note get --full` は、ヘッダー、空行、文字起こしのセクション、空行、メインのドキュメントの
セクションの順に出力します。

```text
# 【定例】営業部 週次ミーティング
Note:          ZJ7Rk5pSFXgBj2l4iQBV
Held at:       2026-10-05 10:00–10:42 JST (42m 18s)
Folder:        J9yyjDQLJWqhiSTH0sAT
Participants:  山田 太郎, 佐藤 花子
Documents:     議事録 (primary, v9HNqz6bntLRm9BBaBEM)
               Acme 商談メモ (Qm3tLx8aPd2wKc5RyN1e)

--- transcript ---
山田 太郎: おはようございます。では週次ミーティングを始めます。
佐藤 花子: 新規で 3 件です。

--- document: 議事録 (primary) ---
## 決定事項
- 10/9 までに見積の最終版を送付する
```

- **ヘッダー。** `# <title>` に続けて、値をそろえた `Label: value` の行を 1 つずつ出力します。
  `Held at` は JST の開始・終了時刻と録音の長さ（秒単位）です（終了が別の日になる場合は日付も付きます）。
  開催日時の無いノートは `Duration:` のみ、長さの無いノートは開始時刻のみを出力します。
  `Folder` はフォルダの ID です（名前は API から取得できません）。`Participants` は参加者名
  （名前が無い参加者はカレンダー上の名前）です。`Documents` は閲覧できるすべてのドキュメントと
  その ID で、メインのドキュメントに `primary` が付きます。値の無い行は出力せず、
  各値は 1 行に収めます。
- **`--- transcript ---`。** `rimo note transcript get` と同じ行です（`--timestamps` では `[HH:MM:SS]` 付き）。
- **`--- document: <title> (primary) ---`。** メインのドキュメントの Markdown を出力し
  （区切り行がタイトルを示すため `# <title>` の行はありません。先頭の空行は省きます）、続けて上記の添付ファイルを
  出力します。ドキュメント一覧を取得できなかった場合、区切り行は `--- document (primary) ---` です。
- 中身の無いセクションは出力しないため、文字起こしもドキュメントも無いノートはヘッダーのみを
  出力します。区切りを `---` の行にしているのは、ドキュメント内の `##` 見出しとぶつからない
  ようにするためです。

### Transcript

`note transcript get`（`--format json` なし）は、セグメントごとに 1 行、API が解決した
話者名を使って `Speaker: content` 形式で出力します。話者名の無いセグメントは本文のみを
出力し、空のセグメントはスキップされます。同じ話者が続くセグメントも 1 行ずつのままです。
`--timestamps` を付けると各行に `[HH:MM:SS]`（**録音開始からの経過時間**）を付与します。
話者名と本文からは端末の制御文字を取り除き、各セグメントは 1 行に収めます（本文中の改行は
空白になります）。加工されていない
値は `--format json` で取得できます。文字起こしのないノートでは何も出力せず、終了コード 0
で終わります。

### Meeting chat

`note chat get`（`--format json` なし）は、各メッセージを古い順に `[HH:MM] sender: text`
形式で出力します。`HH:MM` はメッセージが送信された時刻（JST）で、`note get --meeting-chat`
と同じ行です。`[HH:MM]` と `sender:` は取得できない場合に省略され、メッセージ中の改行は
空白として出力されるため各メッセージは 1 行に収まり、本文の無いメッセージはスキップされます。会議のチャットが取得されていないノートでは何も
出力せず、終了コード 0 で終わります。

### Attachment

`note asset get`（`--json` なし）は添付ファイル1件を Markdown で出力します:
`# <name>`、`- Key: value` 形式のヘッダー（ID、種類、サイズ、アップロード日時、解析状態、
coverage、ページ数、文書の種類、言語）、結果が完全でない場合の引用形式の注記（未解析、
解析待ち、解析中、対象外、解析済み画像の上限によるスキップ、失敗、部分的な読み取り、読み取られていない画像、切り詰め）、
存在する場合は `## Summary`、最後に保存されている抽出テキストをそのまま出力する
`## Content`。内容の後には何も出力されないため、出力の末尾からそのまま切り出せます。この出力と、`note get --full` が追加する添付ファイルの名前と要約からは、端末の制御文字
（エスケープ文字や復帰文字など）を取り除きます。タブ・改行やその他の文字はそのままです。
加工されていない値は `--json` で取得できます。

### Ask answer

`note ask` は回答を生成されるそばからストリーミングし、続けて `Sources:` ブロック
（回答本文にインラインの引用は含まれないため、ここが正式な引用元の表示です）、
`Fetch a note:` ブロックを出力します。例外的にこの 3 つはすべて **stdout** に
出力されるため、stdout が機械可読でない唯一のコマンドです。この 3 つからは端末の
制御文字を取り除き、引用元はそれぞれ 1 行に収めます。実際の例は
[`rimo note ask`](commands.md#rimo-note-ask) を参照してください。

### Version and upgrade

どちらも stdout に 1 行だけ出力します。正確な文字列は
[`rimo version`](commands.md#rimo-version) と
[`rimo upgrade`](commands.md#rimo-upgrade) を参照してください。

## Dry-run output

書き込み系コマンド（`note create`、`note append`）に `--dry-run` を付けると、
リクエストは送信されません。レスポンス形状の**代表的な例**に `"dry_run": true` を
加えたものが返ります:

```json
{
  "document": { "id": "doc_abc123", "primary": true, "...": "..." },
  "dry_run": true
}
```

値は API スキーマ由来のプレースホルダーであり、入力内容のプレビューではありません。
レスポンスの形状の確認とコマンドが正しく解釈されるかの確認に使い、作成されるノートの
中身を見る用途には使えません。

読み取り系コマンドで `--dry-run` を指定すると
`dry-run not supported for read operations` で拒否されます。
