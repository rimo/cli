# コマンド

[English](../en/commands.md) | [日本語](../ja/commands.md)

すべての `rimo` コマンドの完全なリファレンスです。インストールについては
[インストール](installation.md) を、出力の取り決めとエラー形式については
[出力とエラー](output-and-errors.md) を参照してください。

**出力の取り決め。** すべてのコマンドはデフォルトで stdout に JSON を出力します。
人間が読みやすい表形式が欲しい場合は `--pretty` を付けてください。
一部の人間向けコマンドは成功時にプレーンテキストを出力します（エラーは常に JSON）:
`rimo version`、`rimo upgrade`、`rimo note ask`、`rimo note get --full`（と非推奨の
コンテンツ系フラグ）、
`rimo note transcript get`、`rimo note document get`、`rimo note chat get`（`--format json` を指定しない場合）、
および `rimo note asset get`（`--json` を指定しない場合は Markdown）。

以下の例は各レスポンスの形状を示すものです。すべてのフィールドについて型・説明・
必ず含まれるかどうかを確認するには
[レスポンスリファレンス](responses.md) を参照してください。

**グローバルフラグ**（すべてのコマンドに適用）:

| フラグ | 説明 |
|------|-------------|
| `--account` | 使用するアカウントのエイリアス（設定の `active_account` を上書き） |
| `--fields` | 含めるフィールド: `""` (すべて)、`"compact"`、または `"f1,f2"` |
| `--excludes` | 出力から除外するフィールド（カンマ区切り） |
| `--dry-run` | 副作用なしでコマンドをシミュレーション（書き込み系のみ） |
| `--pretty` | JSON の代わりに人間が読みやすい表形式で出力 — [出力とエラー](output-and-errors.md#人間向け出力---pretty) を参照 |

---

## 認証

### `rimo auth login`

ブラウザベースのログインで Rimo に認証します。

**構文**

```
rimo auth login
```

（トップレベルの `rimo login` としても利用できます。）

**フロー**

デフォルトでは、`rimo auth login` はブラウザを開きます:

1. 既定のブラウザを開き、この CLI の認可ページに遷移します。
2. 必要に応じてサインインし、リクエストを承認するのを待機します。
3. アクセストークンとリフレッシュトークンを OS の認証情報ストアに安全に保存します。
4. `~/.config/rimo/config.yaml` にエイリアスを登録し、アクティブに設定します。

**`--no-browser` フロー**

ブラウザが利用できない環境向け:

1. URL を stderr に出力します。
2. 別の端末でその URL を開き、必要に応じてサインインしてリクエストを承認します。
   ページに短いコードが表示されます。
3. プロンプトでそのコードをターミナルに貼り付けます。
4. 上記と同様にトークンを保存し、エイリアスを登録します。

SSH 経由、ディスプレイのない Linux、Docker 内では、`rimo auth login` は自動的にこのフローを使います。

**フラグ**

| フラグ | 説明 |
|------|-------------|
| `--no-browser` | 別の端末で開く URL を出力し、表示された短いコードをターミナルに貼り付ける形式でログインします。 |

**エイリアスの生成。** メールアドレスと組織名から自動生成されます:

| メール | 組織名 | 生成されるエイリアス |
|-------|----------|-----------------|
| `alice@rimo.app` | （空） | `alice-rimo-personal` |
| `alice@rimo.app` | "Client A" | `alice-rimo-client-a` |
| `bob@gmail.com` | "Acme Co" | `bob-gmail-acme-co` |

同じ `(user_id, org_id)` で再ログインすると、元のエイリアスを維持してメタデータを
更新します。

**出力（stdout, JSON）**

```json
{
  "status": "logged_in",
  "alias": "alice-rimo-personal",
  "email": "alice@rimo.app",
  "name": "Alice",
  "org": "Personal"
}
```

フィールドの詳細: [ログインと切り替えの結果](responses.md#login-and-switch-result)。

---

### `rimo auth logout`

トークンを失効させ、設定と認証情報ストアからアカウントを削除します。

**構文**

```
rimo auth logout [--account <alias|email|org>]
```

`--account` を省略した場合、アクティブなアカウントがログアウトされます。アクティブな
アカウントが設定されていない場合は、保存済みアカウントを一覧表示し、`--account` での
指定を求めます。

**挙動**

1. 入力を正確なエイリアスに解決します（エイリアス → メール → 組織名の順）。
2. 失効エンドポイントを呼び出します（ベストエフォート。失敗は stderr に記録されますが、
   中断はしません）。別の Rimo のサーバーでログインしたアカウントはログアウトせず、
   何も送らずに `auth_error` で失敗します。
3. OS の認証情報ストアからトークンを削除します。
4. `config.yaml` からアカウントを削除します。アクティブだった場合は、アクティブ
   アカウントがクリアされます（自動昇格はありません）。

**出力（stdout, JSON）**

```json
{
  "status": "logged_out",
  "alias": "alice-rimo-personal",
  "active_account": ""
}
```

フィールドの詳細: [ログアウト結果](responses.md#logout-result)。

---

### `rimo auth status`

保存済みのすべてのアカウントとそのトークン状態を一覧表示します。

**構文**

```
rimo auth status
```

**出力（stdout, JSON）**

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

`token_status` の値: `valid`、`expiring_soon`、`expired`、`unknown`
（トークンの有効期限を判定できなかった）。

`RIMO_API_KEY` または `RIMO_TOKEN` が設定されている場合は、`active_credential`
（API キーの場合はあわせて `api_key_hint`）も返り、`active_account` ではなく環境変数が
リクエストを認証していることを示します。

フィールドの詳細: [認証ステータス](responses.md#auth-status)。

---

### `rimo auth switch`

アクティブなアカウントを切り替えます。

**構文**

```
rimo auth switch <alias|email|org-name> [--org <org-name>]
```

`rimo auth use` としても利用できます。

**解決の順序**

1. `alias` の完全一致。
2. `email` の一致 — `email` が複数の組織に対応し、`--org` が指定されていない場合はエラーになります。
3. `org-name` の一致。 - 現在有効なメールアドレスが所属する組織が優先されます。

**フラグ**

| フラグ | 説明 |
|------|-------------|
| `--org` | メールアドレスが複数の組織に登録されている場合に曖昧さを解消するための組織名。大文字・小文字と前後の空白は区別しません。それでもそのメールアドレスの複数の組織に一致する場合はエラーになり、それぞれのエイリアスを表示します。その場合はエイリアスで切り替えてください。 |

**例**

```bash
rimo auth switch alice-rimo-personal                       # 完全なエイリアス
rimo auth switch alice@rimo.app                            # メールで指定（複数組織の場合はエラー）
rimo auth switch "Client A"                                # 組織名で指定
rimo auth switch alice@rimo.app --org "Client B"           # メール + 組織で曖昧さを解消
```

**出力（stdout, JSON）**

```json
{
  "status": "switched",
  "alias": "alice-rimo-client-a",
  "email": "alice@rimo.app",
  "name": "Alice",
  "org": "Client A"
}
```

フィールドの詳細: [ログインと切り替えの結果](responses.md#login-and-switch-result)。

---

## note

ノートコマンドが返す内容はアクセス権によって異なります:

- `rimo note list`（デフォルト）は**自分が所有する**ノートのみを返します。
- `rimo note list --attended` は**自分が参加した**ノートを返します。
- `rimo note list --team <id>` は**チームのメンバー全員のノート**を返します
  （そのチームのメンバーである必要があります）。チーム ID は `rimo team list` で取得できます。
- URL のみで共有された（所有や参加によらない）ノートはどの一覧にも**表示されません**が、
  ID があれば `rimo note get <id>` で直接取得できます。
- アクセスできないノートに対する `rimo note get` は、ノートの存在を明かさずに
  not-found エラーを返します。

`rimo note create` と `rimo note append` は書き込み系で、`notes:write` スコープを
持つトークンが必要です（`append` はさらにノートの編集権限が必要）。それ以外の note
コマンドはすべて読み取り専用です。

### `rimo note list`

ノートを一覧表示します。

**構文**

```
rimo note list [--attended] [--team <id>] [--today] [--week]
               [--since <date>] [--until <date>] [--updated-since <date>]
               [--page-size <int>] [--page-token <string>]
```

**デフォルトモード。** 認証済みユーザーが作成したノートを一覧表示します。

**`--attended` モード。** 認証済みユーザーが参加したノートを一覧表示します。

**`--team` モード。** チームのメンバー全員のノートを一覧表示します。そのチームの
メンバーである必要があり、そうでない場合はリクエストが拒否されます。`--attended` は
`--team` や日付フィルタと併用できません。

`--since` / `--until` は打ち合わせ日時（ノートの `held_at`。設定がない場合は作成日時）で絞り込みます。
`--updated-since` は更新日時で絞り込むため、前回の取得以降に変更されたノートだけを取得したいときに便利です。
日付は `YYYY-MM-DD`（JST として解釈）または RFC3339 形式で指定できます。`--until` はその日時を含みません。

`--today` と `--week` は、よく使う `held_at` の範囲へのショートカットです。`--today` は
今日開催されたノート、`--week` は直近 7 日間（今日とその前 6 日間）に開催されたノートを
一覧表示します。いずれも JST で評価され、`--since`/`--until` を手動で指定した場合と完全に
同じ動作になるため、`--since`/`--until`（および相互、`--attended`）とは併用できません。

すべてのモードで `--page-size` と `--page-token` でページネーションできます。

**フラグ**

| フラグ | 型 | デフォルト | 説明 |
|------|------|---------|-------------|
| `--attended` | bool | `false` | 参加したノートを一覧表示 |
| `--team` | string | `""` | チームのメンバー全員のノートを一覧表示（チーム ID は `rimo team list`） |
| `--today` | bool | `false` | 今日開催されたノートのショートカット（JST）。`--since`/`--until` と併用不可 |
| `--week` | bool | `false` | 直近 7 日間に開催されたノートのショートカット（JST）。`--since`/`--until` と併用不可 |
| `--since` | string | `""` | この日時以降に開催されたノートのみ（`YYYY-MM-DD` または RFC3339） |
| `--until` | string | `""` | この日時より前に開催されたノートのみ（`YYYY-MM-DD` または RFC3339） |
| `--updated-since` | string | `""` | この日時以降に更新されたノートのみ（`YYYY-MM-DD` または RFC3339） |
| `--page-size` | int | `0` | ページサイズ（`0` の場合はサーバー側のデフォルトに従う。サーバーが返すのは最大 100 件）。負の値は終了コード 4 になります。 |
| `--page-token` | string | `""` | 前回の呼び出しの `next_page_token` |

**例**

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

**出力（stdout, JSON）**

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

メタデータのみです。`note list` は文字起こし・ドキュメントの Markdown・タグ・
参加者を返しません。それらが必要な場合は [`rimo note get`](#rimo-note-get) にコンテンツ系
フラグを付けてください。フィールドの詳細: [Note](responses.md#note)。

---

### `rimo note get`

単一のノートを取得します。デフォルトではメタデータのみが JSON 形式で出力されます。`--full` は
文字起こしとメインのドキュメントをプレーンテキストで出力します。

ノートの一部を読むには、それぞれのコマンドを使ってください:
[`rimo note transcript get`](#rimo-note-transcript-get)、
[`rimo note document list`](#rimo-note-document-list)、
[`rimo note document get`](#rimo-note-document-get)、
[`rimo note chat get`](#rimo-note-chat-get)。これまでこれを行っていた `note get` のフラグは
[非推奨](#非推奨のフラグ)です。

**構文**

```
rimo note get <note_id|link> [flags]
```

ノート ID の代わりに、アプリやメールからコピーした Rimo のリンクを渡すこともできます。

| リンク | 例 |
|------|---------|
| ノートのリンク | `https://rimo.app/notes/<note_id>` |
| 共有リンク | `https://rimo.app/shares/<token>` |
| 以前の形式の共有リンク | `https://rimo.app/notes/<token>?shared=true` |

共有リンクはまずリンク先のノートに変換され、そのノートをあなた自身の権限で読み取ります。リンクそのものが
アクセス権を与えるわけではありません。存在しない、または無効になった共有リンクは `not_found`
（終了コード 3）になります。それ以外の `http(s)` の URL（別の Rimo 環境のリンクや別のページのリンクなど）は、
リクエストを送る前に `validation_error`（終了コード 4）で拒否され、受け付ける形式がメッセージに示されます。
リンクのその他のクエリパラメータと `#` 以降は無視されます。以下のすべての
モードでリンクを使えます。ノートの各部分を読むコマンド（`rimo note transcript get`・
`rimo note document list`・`rimo note document get`・`rimo note chat get`）、`rimo note asset list`、
`rimo note asset get` とノートメディアのコマンド（`rimo note frames`・`storyboard`・`clip`・
`media-usage`）も同じリンクを受け付けます。`rimo note` のその他のコマンドはノート ID のみを受け付けます。

**フラグ**

| フラグ | 説明 |
|------|-------------|
| `--full` | ノート全体をテキストで出力。短いヘッダー（タイトル、ノート ID、JST の開催日時と長さ、フォルダ ID、参加者、ID 付きのドキュメント一覧）、文字起こし、メインのドキュメントの順。添付ファイルはドキュメント内の配置位置に表示し、ドキュメントに配置されていない添付ファイルは最後の `## Attachments` に一覧で出力。 |
| `--timestamps` | `--full` と併用し、文字起こしの各行に `[HH:MM:SS]` を付与。 |

**注意点**

- `--timestamps` は `--full`（または非推奨の `--transcript`）との併用が必須で、それ以外の
  組み合わせはエラーになります。指定しない場合、文字起こしの出力はこれまでと変わりません。

- `--timestamps` が表示するのは**録音開始からの経過時間**です（`[00:00:11]` は開始 11 秒後）。

- `--full` は stdout に JSON ではなく、プレーンテキストを出力します。

- `--full` はヘッダーに続けて `--- transcript ---` と `--- document: <title> (primary) ---` の
  セクションを出力します（形式は [レスポンス](responses.md#full-note)）。本文を出力するのは
  メインのドキュメントだけで、他のドキュメントは `rimo note document get <note_id> <document_id>`
  で読み取ります。ドキュメント一覧は 1 日あたりの上限にカウントされない別のリクエストで取得し、
  失敗した場合も `Documents:` の行を除いてノートを出力し、stderr に `warning:` の行を出力します。

- `--fields` / `--excludes` は `--full` と併用できません（終了コード 4）。JSON が必要な場合は
  `rimo note get <note_id>` または `rimo note transcript get <note_id> --format json` を使います。

- `--full` では、ドキュメントに配置された添付ファイルをその位置に、アセット ID を指し要約をリンクの
  タイトルにした形で表示します（ファイルは `[report.pdf](<asset_id> "<要約>")`、画像は
  `![photo.png](<asset_id> "<要約>")`。要約がまだ無い場合はタイトルなし）。アセット ID はパスや URL
  ではないため、`rimo note asset get <note_id> <asset_id>` で読み取ります。ドキュメントに配置されて
  いない添付ファイル（他のドキュメントのもの、またはファイル名から 1 つの添付ファイルに特定できない
  画像。画像はドキュメントに保存されたアセット ID で対応付けます。アセット ID を保存する前に保存された
  ドキュメントの画像はファイル名しか記録していないため、同名の画像を推測で対応付けることはせず、
  その場合はセクションの先頭に `>` の 1 行でその旨を出力します）は、末尾の
  `## Attachments` に添付ファイルごとに `- <name> (<id>, <size>[, image])` の行と、要約がある場合は
  次の行にその要約が続きます。添付ファイルのないノートにはこのセクションはありません。添付ファイルの
  一覧を取得できなかった場合も、ノートはそのまま出力され、stderr に `warning:` の行が出力されます。
- 内容を指定するフラグがない場合、メタデータの JSON の後に、ノートを読むコマンドを並べた `Next:` を
  **stderr** に出力します（`rimo note get <note_id> --full`、`rimo note transcript get <note_id>`、
  `rimo note document list <note_id>`）。リンクを渡した場合は、解決したノート ID を使います。stdout
  は変わらず（JSON でも `--pretty` でも同じ）、コマンドが失敗した場合は何も出力しません。

**例**

```bash
rimo note get note_abc123                          # メタデータ JSON
rimo note get note_abc123 --full                   # ヘッダー + 文字起こし + ドキュメント
rimo note get note_abc123 --full --timestamps      # 文字起こしに [HH:MM:SS] を付与
rimo note get note_abc123 --fields id,title        # JSON メタデータをフィルタ
rimo note get 'https://rimo.app/shares/<token>' --full   # リンクで共有されたノート
```

#### 非推奨のフラグ

次のフラグは引き続き使え、出力もこれまでとまったく同じですが、`--help` には表示されず、今後の
リリースで削除されます。使うと、代わりのコマンドを示す通知が stderr に 1 行出力されます。例:

```
Deprecated: "rimo note get --transcript" will be removed. Use "rimo note transcript get <note_id>".
```

| 非推奨のフラグ | 代わりに使うコマンド |
|-----------------|-------------|
| `--transcript`（`--timestamps` の有無を問わず） | [`rimo note transcript get <note_id>`](#rimo-note-transcript-get)（`--timestamps` も使えます） |
| `--document` | [`rimo note document get <note_id>`](#rimo-note-document-get) |
| `--document-id <document_id>` | [`rimo note document get <note_id> <document_id>`](#rimo-note-document-get) |
| `--list-documents` | [`rimo note document list <note_id>`](#rimo-note-document-list)（本文を含めません） |
| `--meeting-chat` | [`rimo note chat get <note_id>`](#rimo-note-chat-get) |
| `--full` と一緒に指定した `--transcript` または `--document` | `rimo note get <note_id> --full`（`--full` がノート全体を出力するため、非推奨のフラグを外すだけです） |

組み合わせのルールは変わりません。`--list-documents` / `--document-id` は `--transcript` /
`--document` / `--full` と併用できず、`--list-documents` と `--document-id` は同時に指定できず、
`--meeting-chat` はいずれとも併用できません。新しいコマンドも `rimo note get` と
同じく、ノート ID のほかに Rimo のリンクを受け付けます。

**出力 — デフォルト（stdout, JSON）**

ノートのメタデータを `note` エンベロープで包んで返します。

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

フィールドの詳細: [Note](responses.md#note)。

**出力 — `--list-documents`、非推奨（stdout, JSON）**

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
      "export_markdown": "## 決定事項\n\n- ...",
      "created_at": "2026-05-12T08:30:00+09:00",
      "updated_at": "2026-05-12T10:02:11+09:00"
    }
  ]
}
```

すべてのドキュメントの `export_markdown` が丸ごと含まれるため、レスポンスはノートの
コンテンツ量に比例して大きくなります。ID とタイトルだけが必要なときは、本文を含めない
`rimo note document list` を使ってください。フィールドの詳細:
[Document](responses.md#document)。

**出力 — `--full` と非推奨のコンテンツ系フラグ（stdout, プレーンテキスト）**

これらのフラグは JSON ではなくテキストを出力します。それぞれの正確な形式は
[Note content](responses.md#note-content) を参照してください。

**エラー**

エラーの JSON 形式と終了コードについては [出力とエラー](output-and-errors.md) を参照してください。

---

### `rimo note transcript get`

ノートの文字起こしを、発話（セグメント）ごとに `Speaker: content` の1行として
プレーンテキストで出力します。

**構文**

```
rimo note transcript get <note_id|link> [--format text|json] [--timestamps[=clock]]
```

ノート ID の代わりに、[`rimo note get`](#rimo-note-get) と同じく Rimo のノートへのリンク（ノートのリンク、
共有リンク、以前の形式の共有リンク）を渡すこともできます。エラーも同じです。

発話者名はノートの参加者から解決されます。発話者が不明なセグメントは本文のみを
出力します。同じ発話者の連続したセグメントはまとめずに別々の行として出力し、
空のセグメントは出力しません。文字起こしの無いノートでは何も出力しません。

`rimo note get --full` と同じく、ノート内容の1日あたりの閲覧数の上限にカウントされます。

**フラグ**

| フラグ | 型 | デフォルト | 説明 |
|------|------|---------|-------------|
| `--format` | string | `text` | `text` はプレーンテキスト、`json` はレスポンスを JSON で出力する。JSON の場合、`--fields` / `--excludes` は各セグメントに適用されます。 |
| `--timestamps` | string | — | テキスト出力の各行の先頭に `[HH:MM:SS]` を付ける。値なしの `--timestamps` は録音開始からの経過時間、`--timestamps=clock` は JST の時刻（ノートの開催日時 `held_at` ＋ 経過時間）。`=` を付けて指定します。 |

**注意**

- このコマンドでは `--pretty` は `--format text` と同じです。
- 次の組み合わせは、リクエストを送る前にエラー（終了コード 4）になります:
  `--format json` と `--pretty` または `--timestamps`（JSON には `start_time` と
  `end_time` が既に含まれます）、テキスト出力での `--fields` / `--excludes`
  （`--format json` を付けてください）。
- `--timestamps=clock` は、ノートの開催日時（`held_at`）に経過時間を足した時刻を
  表示します。開催日時は通常、録音を開始した時刻です。開催日時が変更されている
  場合は、表示される時刻がその差の分だけずれます。開催日時の無いノートは、
  文字起こしを読む前にエラー（終了コード 4）になります。その場合は
  `--timestamps` を使ってください。

**例**

```bash
rimo note transcript get note_abc123
rimo note transcript get note_abc123 --timestamps
rimo note transcript get note_abc123 --timestamps=clock
rimo note transcript get note_abc123 --format json
rimo note transcript get note_abc123 --format json --fields speaker_name,content
```

**出力（stdout、プレーンテキスト）**

```
山田: 本日はお集まりいただきありがとうございます。
山田: まず価格改定について始めましょう。
田中: はい、数字を用意しています。
```

`--timestamps` の場合:

```
[00:00:11] 山田: 本日はお集まりいただきありがとうございます。
[00:00:15] 山田: まず価格改定について始めましょう。
[00:00:22] 田中: はい、数字を用意しています。
```

`--timestamps=clock` の場合（10:00 JST に始まった会議）:

```
[10:00:11] 山田: 本日はお集まりいただきありがとうございます。
[10:00:15] 山田: まず価格改定について始めましょう。
[10:00:22] 田中: はい、数字を用意しています。
```

**出力（`--format json`）**

```json
{
  "note_id": "note_abc123",
  "segments": [
    {
      "start_time": 11690,
      "end_time": 14800,
      "speaker_uuid": "speaker-1",
      "speaker_name": "山田",
      "content": "本日はお集まりいただきありがとうございます。"
    }
  ]
}
```

`start_time` と `end_time` は録音開始からのミリ秒です。話者が設定されていない場合は
`speaker_uuid` が、話者に一致する参加者がいない場合は `speaker_name` が
省略されます。文字起こしの無いノートでは `segments` は `[]` です。

**エラー**

ノートを閲覧できない場合は `403`、ノートが存在しない場合は `404`、
1日あたりの上限に達した場合は `429` を返します。エラーは常に JSON です。
形式と終了コードについては [出力とエラー](output-and-errors.md) を参照してください。

---

### `rimo note document list`

ノートのドキュメント（議事録、翻訳、別のテンプレートで作ったドキュメント）の一覧を、
本文を含めずに取得します。

**構文**

```
rimo note document list <note_id|link>
```

ノート ID の代わりに、[`rimo note get`](#rimo-note-get) と同じく Rimo のノートへのリンク（ノートのリンク、
共有リンク、以前の形式の共有リンク）を渡すこともできます。エラーも同じです。

閲覧できるドキュメントだけが表示されます。ノートの主な議事録は `primary: true` の
ドキュメントです。本文（`export_markdown`）は含まれないため、ドキュメントが長くても
出力は小さいままです。本文は [`rimo note document get`](#rimo-note-document-get) で
取得できます。

このコマンドは、ノート内容の1日あたりの閲覧数の上限にカウントされません。

**注意**

- `--pretty` で表形式になります。`--fields` / `--excludes` は各ドキュメントの
  フィールドを選びます。
- `--pretty` の表には `id`・`title`・`updated_at` が表示されます。どれが primary の
  ドキュメントかを見るには `--fields id,title,primary` を付けます。
- `rimo note get <note_id> --list-documents` は引き続き使え、すべての本文を含みますが、[非推奨](#非推奨のフラグ)です。
- 一覧の後に、primary のドキュメント（primary がない場合は最初のドキュメント）を読む
  `rimo note document get <note_id> <document_id>` を `Next:` として **stderr** に出力します。stdout
  は変わらず、一覧が空の場合やコマンドが失敗した場合は何も出力しません。

**例**

```bash
rimo note document list note_abc123
rimo note document list note_abc123 --pretty
rimo note document list note_abc123 --pretty --fields id,title,primary
rimo note document list note_abc123 --fields id,title,primary
```

**出力（stdout, JSON）**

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

値の無いフィールドは省略されます。閲覧できるドキュメントが無い場合、`documents` は
`[]` です。フィールドの詳細: [Document](responses.md#document)。

**エラー**

ノートを閲覧できない場合は `403`、ノートが存在しない場合は `404` を返します。
エラーは常に JSON です。形式と終了コードについては [出力とエラー](output-and-errors.md)
を参照してください。

---

### `rimo note document get`

ノートのドキュメントを1つ、Markdown で出力します。

**構文**

```
rimo note document get <note_id|link> [document_id] [--format text|json]
```

ノート ID の代わりに、[`rimo note get`](#rimo-note-get) と同じく Rimo のノートへのリンク（ノートのリンク、
共有リンク、以前の形式の共有リンク）を渡すこともできます。エラーも同じです。

`document_id` を省略すると、ノートの primary のドキュメント
（[`rimo note document list`](#rimo-note-document-list) で `primary: true` のもの）を
出力します。primary のドキュメントが無いノートは `not_found`（終了コード 3）になります。
その場合は `rimo note document list` でドキュメントを選んでください。

出力は `# <タイトル>`、空行、本文の順で、
`rimo note get <note_id> --document-id <document_id>` と同じです。

ノート内容の1日あたりの閲覧数の上限にカウントされます。

**フラグ**

| フラグ | 型 | デフォルト | 説明 |
|------|------|---------|-------------|
| `--format` | string | `text` | `text` はドキュメントを Markdown で、`json` はレスポンスを JSON で出力する。JSON の場合、`--fields` / `--excludes` はドキュメントに適用されます。 |

**注意**

- このコマンドでは `--pretty` は `--format text` と同じです。
- 次の組み合わせは、リクエストを送る前にエラー（終了コード 4）になります:
  `--format json` と `--pretty`、テキスト出力での `--fields` / `--excludes`
  （`--format json` を付けてください）。

**例**

```bash
rimo note document get note_abc123
rimo note document get note_abc123 doc_xyz789
rimo note document get note_abc123 doc_xyz789 --format json --fields id,title,export_markdown
```

**出力（stdout, プレーンテキスト）**

```markdown
# Weekly sync

## Decisions

- ...
```

**出力 — `--format json`（stdout, JSON）**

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

値の無いフィールドは省略されます。フィールドの詳細: [Document](responses.md#document)。

**エラー**

ノートを閲覧できない場合は `403`、ノートまたはドキュメントが存在しない場合や
そのドキュメントを閲覧できない場合は `404`、1日あたりの上限に達した場合は `429` を
返します。エラーは常に JSON です。形式と終了コードについては
[出力とエラー](output-and-errors.md) を参照してください。

---

### `rimo note chat get`

ノートを録音したウェブ会議（Zoom / Google Meet）のチャットを出力します。

**構文**

```
rimo note chat get <note_id|link> [--format text|json]
```

ノート ID の代わりに、[`rimo note get`](#rimo-note-get) と同じく Rimo のノートへのリンク（ノートのリンク、
共有リンク、以前の形式の共有リンク）を渡すこともできます。エラーも同じです。

出力は各メッセージを古い順に `[HH:MM] sender: text` 形式で並べたもので、時刻はメッセージが
送信された時刻（JST）です。`rimo note get <note_id> --meeting-chat` と同じです。
`[HH:MM]` と `sender:` は取得できない場合に省略され、メッセージ中の改行は空白として出力されるため各メッセージは 1 行に収まり、
本文の無いメッセージはスキップされます。
会議のチャットが取得されていないノートでは何も出力せず、終了コード 0 で終わります。

ノート内容の1日あたりの閲覧数の上限にカウントされます。

**フラグ**

| フラグ | 型 | デフォルト | 説明 |
|------|------|---------|-------------|
| `--format` | string | `text` | `text` はメッセージをプレーンテキストで、`json` はレスポンスを JSON で出力する。JSON の場合、`--fields` / `--excludes` は各メッセージに適用されます。 |

**注意**

- このコマンドでは `--pretty` は `--format text` と同じです。
- 次の組み合わせは、リクエストを送る前にエラー（終了コード 4）になります:
  `--format json` と `--pretty`、テキスト出力での `--fields` / `--excludes`
  （`--format json` を付けてください）。

**例**

```bash
rimo note chat get note_abc123
rimo note chat get note_abc123 --format json
rimo note chat get note_abc123 --format json --fields sender_name,text,sent_at
```

**出力（stdout, プレーンテキスト）**

```
[14:30] 山田 太郎: 資料を共有します
[14:31] 佐藤 花子: ありがとうございます、見えています
```

**出力 — `--format json`（stdout, JSON）**

```json
{
  "web_meeting_chat_messages": [
    {
      "id": "bot_abc123_1718000000000000_42",
      "note_id": "ZJ7Rk5pSFXgBj2l4iQBV",
      "sender_name": "山田 太郎",
      "is_host": true,
      "platform": "zoom",
      "text": "資料を共有します",
      "sent_at": "2026-06-24T14:30:45.123456+09:00"
    }
  ]
}
```

チャットが取得されていない場合、`web_meeting_chat_messages` は `[]` です。フィールドの詳細:
[Meeting chat message](responses.md#meeting-chat-message)。

**エラー**

ノートを閲覧できない場合は `403`、ノートが存在しない場合は `404`、1日あたりの上限に
達した場合は `429` を返します。エラーは常に JSON です。形式と終了コードについては
[出力とエラー](output-and-errors.md) を参照してください。

---

### `rimo note search`

意味的類似度（デフォルト）、またはキーワードと属性フィルターでノートを検索します。
`rimo note list` と同じ `{notes, total_count}` 形式の JSON を返します。一覧ではなく
統合された回答が欲しい場合は [`rimo note ask`](#rimo-note-ask) を使ってください。

**構文**

```
rimo note search [query] [--mode=semantic|filter] [flags]
```

`--mode=filter` では `query` は**任意**です。省略すると、フィルター（チーム・期間・
参加者・タグ）だけで開催日時の新しい順に絞り込めます。

**フラグ**

| フラグ | 説明 |
|------|-------------|
| `--mode` | `semantic`（デフォルト）は意味でノートをランク付けし、`filter` はページネーション付きのキーワード／属性検索を行う。 |
| `--limit` | `--mode=semantic` の最大結果数（1 以上。省略時はサーバー側のデフォルト。サーバーが返すのは最大 20 件）。1 未満の値は終了コード 4 になります。 |
| `--page` | `--mode=filter` のページ番号（1〜10000、デフォルト 1）。範囲外の値は終了コード 4 になります。 |
| `--per` | `--mode=filter` のページサイズ（1〜100、デフォルト 10）。範囲外の値は終了コード 4 になります。 |
| `--content-type` | `--mode=filter` を次のいずれかに限定: `all` `transcripts` `headings` `annotations` `title` `document`。 |
| `--team` | `--mode=filter` 専用。1 つ以上のチームに絞り込む。繰り返しまたはカンマ区切り。チーム ID は `rimo team list` で取得。 |
| `--participant` | `--mode=filter` 専用。指定した参加者ユーザー ID を含むノートに絞り込む。繰り返しまたはカンマ区切り。 |
| `--note-tag` | `--mode=filter` 専用。指定したタグ ID を持つノートに絞り込む。繰り返しまたはカンマ区切り。 |
| `--since` | `--mode=filter` 専用。この日時以降に開催されたノートのみ。`YYYY-MM-DD`（JST として解釈）または RFC3339 タイムスタンプ。 |
| `--until` | `--mode=filter` 専用。この日時より前に開催されたノートのみ。`--since` と同じ形式。 |

**出力（stdout, JSON）**

stdout に JSON `{notes: [...], total_count: <int>}` を出力します。`Fetch a note:` の
ヒント（フィルターモードではさらにページ情報と次ページ用のコマンド）は **stderr** に
出力されるため、stdout は `| jq` 向けにパイプがクリーンなまま保たれます。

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

検索ヒットは完全なノートではなく、`id` に加えて検索インデックスが返した内容だけを
持ちます。`title`、`held_at`、`created_at` は取得できた場合に両モードで返り、
`owner_name` と `snippet` は `--mode=filter` のみです。`total_count` は
`--mode=filter` では現在のページではなく結果全体の件数、`--mode=semantic` では
返却されたノート数です。フィールドの詳細:
[Search result](responses.md#search-result)。

**例**

```bash
rimo note search "release plan"                                # セマンティック（デフォルト）
rimo note search "release plan" --limit 5
rimo note search "release" --mode=filter --per 5 --content-type transcripts
rimo note search "release" --mode=filter --team T_abc123        # キーワード + チーム絞り込み
rimo note search --mode=filter --team T_abc --since 2026-04-01  # フィルターのみ（query 省略）
rimo note search --mode=filter --since 2026-04-01 --until 2026-07-01
rimo note search "release" --mode=filter | jq '.notes[].id'
```

**エラー**

エラーの JSON 形式と終了コードについては [出力とエラー](output-and-errors.md) を参照してください。

---

### `rimo note ask`

自然言語で質問すると、ノートから AI が統合した回答を返します。AI による回答を生成する
唯一のコマンドです。

**構文**

```
rimo note ask <question>
```

フラグはありません。モデルはサーバー側で固定されています。

**出力（プレーンテキスト、ストリーミング）**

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

回答はモデルが生成するにつれてストリーミングされます。`Sources:` ブロックが正式な
引用元の表示です。3 つのブロックはいずれも stdout に出力されます。
[ask の回答](responses.md#ask-answer) を参照してください。

**使い分け**

- `rimo note search` — 返されたノートを自分で開いて読みたいとき。
- `rimo note ask` — 回答に対する答えを引き出すために開きたいとき。

**例**

```bash
rimo note ask "what did we decide about Q3 pricing?"
rimo note ask "今週の議事録を要約して"
```

**エラー**

エラーの JSON 形式と終了コードについては [出力とエラー](output-and-errors.md) を参照してください。

---

### `rimo note create`

録音を伴わない空のノートを作成します。編集用のドキュメントも同時に作成され、
マークダウンを渡すとその初期コンテンツとして取り込まれます。

`--media-file` を指定すると、代わりにローカルの音声・動画ファイルからノートを作成します。
ファイルを Rimo にアップロードし、文字起こしして新しいノートにします。

`notes:write` スコープを持つトークンが必要です。

**構文**

```
rimo note create [markdown] [flags]
```

初期マークダウンは位置引数か `--markdown-file`（`-` で標準入力）のどちらかで
渡します（両方は指定できません）。省略すると空のノートを作成します。複数行を
そのまま渡す場合は bash/zsh の `$'…'` 記法（`\n` が改行）を使い、長い内容は
`--markdown-file` を推奨します。

**フラグ**

| フラグ | 型 | デフォルト | 説明 |
|------|------|---------|-------------|
| `--title` | string | 自動 | ノートのタイトル（省略時は日時から自動生成。`--media-file` ではファイル名） |
| `--team` | string | `""` | 作成先のチーム ID（`rimo team list` で取得）。省略時は個人のノート |
| `--locale` | string | ユーザー設定 | ノートの言語設定（例: `ja-JP`）。`--media-file` では文字起こしの言語 |
| `--markdown-file` | string | `""` | 初期マークダウンをファイルから読み込む（`-` で標準入力） |
| `--media-file` | string | `""` | このローカルの音声・動画ファイル（5 GB 以下）からノートを作成する（アップロードして文字起こし）。マークダウンとは併用不可 |
| `--template` | string | `""` | 要約テンプレート（カスタムテンプレート）の ID。`--media-file` のときのみ |

**例**

```bash
rimo note create                                            # 空・自動タイトルのノート
rimo note create --title "ブログ下書き"
rimo note create --title "ブログ下書き" $'# はじめに\n本文はここに。'   # 複数行のマークダウン
rimo note create --markdown-file draft.md --team team_abc123
cat draft.md | rimo note create --markdown-file - --title "ブログ下書き"
rimo note create --title "ブログ下書き" --dry-run           # プレビュー（作成しない）
rimo note create --title "ブログ下書き" --fields id         # 新しい ID のみ
rimo note create --media-file standup.m4a                   # ローカルの録音を文字起こし
rimo note create --media-file call.mp4 --team team_abc123 --locale en-US --title "キックオフ"
```

**出力（stdout、JSON）**

```json
{
  "note": { "id": "note_abc123", "title": "ブログ下書き", "...": "..." },
  "document": { "id": "doc_xyz789", "primary": true, "...": "..." }
}
```

`rimo note append` はノート ID と**ドキュメント ID の両方**を取るので、両方を
保持しておいてください。

フィールドの詳細: [Note](responses.md#note) と [Document](responses.md#document)。
`--dry-run` を付けた場合は、プレースホルダーの例に `"dry_run": true` を加えたものが
返ります。[ドライランの出力](responses.md#dry-run-output) を参照してください。

`--media-file` の場合の出力は文字起こしの応答 `{"note": {...}}` です。要約は文字起こしの
後に作られるため、ドキュメントはまだありません。コマンドは文字起こしが始まった時点で
終了します。接続が切れてもアップロードは自動で再開し、文字起こしの依頼は 1 回だけ
送ります。サーバーまたはネットワークのエラーの後は、再実行する前に `rimo note list` で
ノートができていないか確認してください。

表示するノートからは `source` と `participants` を除きます。同じノートでも
`rimo note get` ではこれらのフィールドが返ります。

`--media-file` で `--dry-run` を付けると、入力とアップロード URL のリクエストを API 仕様に
照らして確認し、テキストのノートと同じく仕様のプレースホルダーの応答を表示します。
メディアはアップロードせず、`/transcribe` も呼ばないため、表示されるのは実際の
アップロード URL でも文字起こしの結果でもありません。

**エラー**

リクエストボディが不正、`locale` が非対応、無効化されたチャンネルへの作成は `400`、
指定したチームへの参加権限がない場合は `403` を返します。`--media-file` では、アップロードが
すでにノートに使われている場合に `409` を返します。ファイル・`--team`・`--locale` は
アップロード前に確認します。エラーの JSON 形式と終了
コードについては [出力とエラー](output-and-errors.md) を参照してください。

---

### `rimo note append`

ノートのドキュメントにマークダウンをセクションとして取り込みます。見出し・リスト等の
構造は維持されます。既定では末尾に追記されます。

ノートの編集権限と `notes:write` スコープを持つトークンが必要です。

**構文**

```
rimo note append <note_id> <document_id> [markdown] [flags]
```

マークダウンは必須で、位置引数か `--markdown-file`（`-` で標準入力）のどちらかで
渡します（両方は指定できません）。複数行をそのまま渡す場合は bash/zsh の `$'…'`
記法（`\n` が改行）を使います。ドキュメント ID は
`rimo note document list <note_id>` で確認できます。

**フラグ**

| フラグ | 型 | デフォルト | 説明 |
|------|------|---------|-------------|
| `--position` | string | `end` | 挿入位置: `end`（末尾に追記）または `start`（先頭に挿入） |
| `--markdown-file` | string | `""` | マークダウンをファイルから読み込む（`-` で標準入力） |

**例**

```bash
rimo note append note_abc123 doc_xyz789 $'## ネクストアクション\n- リリースノートを公開する'
rimo note append note_abc123 doc_xyz789 --markdown-file section.md
rimo note append note_abc123 doc_xyz789 --position start "## 概要"
rimo note ask "what did we decide?" | rimo note append note_abc123 doc_xyz789 -
rimo note append note_abc123 doc_xyz789 "## メモ" --dry-run
```

**出力（stdout、JSON）**

```json
{
  "document": {
    "id": "doc_xyz789",
    "export_markdown": "# はじめに\n\n## ネクストアクション\n\n- リリースノートを公開する",
    "...": "..."
  }
}
```

`export_markdown` は取り込み後のドキュメントを反映するので、反映内容を確認できます。
フィールドの詳細: [Document](responses.md#document)。
`--dry-run` を付けた場合は、プレースホルダーの例に `"dry_run": true` を加えたものが
返り、実際の取り込み結果は分かりません。[ドライランの出力](responses.md#dry-run-output) を参照してください。

**エラー**

`markdown` が空、`--position` が不正な場合は `400`、編集権限がない場合は `403`、
ノートまたはドキュメントが見つからない場合は `404`、ロックされている場合は `409` を
返します。エラーの JSON 形式と終了コードについては
[出力とエラー](output-and-errors.md) を参照してください。

### `rimo note asset list`

ノートのドキュメントが参照している添付ファイル（アップロードされたファイルや、
本文に埋め込まれた画像）の一覧を取得します。

**構文**

```
rimo note asset list <note_id|link> [--document-id <document_id>]
```

ノート ID の代わりに、[`rimo note get`](#rimo-note-get) と同じく Rimo のノートへのリンク（ノートのリンク、
共有リンク、以前の形式の共有リンク）を渡すこともできます。エラーも同じです。

既定ではノートのすべてのドキュメントにわたる添付ファイルを一覧表示します。
`--document-id` を指定すると、特定のドキュメントに絞り込めます。ドキュメント ID は
`rimo note document list <note_id>` で確認できます。

各添付ファイルには、短い要約（`summary`）があるかどうかを示す `summary_status` が
含まれます。`summary` は `summary_status` が `completed` のときに限り含まれます。

| `summary_status` | 意味 |
|------------------|------|
| `none` | 現時点で要約が無く、解析がまだ始まっていないこともある（アップロード直後の添付ファイルは、`pending` や `processing` に変わる前にしばらく `none` になることがある）。解析対象外のファイル形式や、ファイルから読み取れる内容が無かった場合、ノートの解析済み画像が上限（200件）に達していて画像の解析がスキップされた場合も `none` |
| `pending` | 解析待ち |
| `processing` | 解析中 |
| `completed` | 要約がある |
| `failed` | 直近の解析が失敗した（自動で再試行される失敗もあるため、後で変わることがあります） |

> 添付ファイルの解析は、現在一部の組織でのみ有効です。それ以外の組織では、すべての添付
> ファイルが `none` になり、`rimo note asset get` は `Not analyzed` を表示します。

解析結果の全体と抽出テキストは `rimo note asset get` で確認できます。

**フラグ**

| フラグ | 型 | デフォルト | 説明 |
|------|------|---------|-------------|
| `--document-id` | string | `""` | ノートの全ドキュメントではなく、このドキュメントの添付ファイルのみを一覧表示する |

**例**

```bash
rimo note asset list note_abc123
rimo note asset list note_abc123 --document-id doc_xyz789
rimo note asset list note_abc123 --fields id,name
rimo note asset list 'https://rimo.app/shares/<token>'   # リンクで共有されたノート
```

**出力（stdout、JSON）**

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
      "summary": "2026年第3四半期のプラン別価格改定案と移行スケジュール。"
    }
  ]
}
```

**出力（stdout、`--pretty`、100 桁）**

```
ID                                    NAME          SUMMARY STATUS  UPLOADED AT (JST)  MIME TYPE
b1f0c2d4-5e6a-47b8-9c0d-1e2f3a4b5c6d  2026Q3_pric…  completed       2026-08-07 00:04   application/…

1 asset
```

フィールドの詳細: [Asset](responses.md#asset)。

**エラー**

ノートへのアクセス権がない場合は `403`、ノートまたはドキュメントが見つからない場合は
`404` を返します。エラーの JSON 形式と終了コードについては
[出力とエラー](output-and-errors.md) を参照してください。

### `rimo note asset get`

添付ファイル1件の詳細、解析結果（要約など）、ファイルから抽出したテキストを
Markdown で表示します。

**構文**

```
rimo note asset get <note_id|link> <asset_id> [--json]
```

ノート ID の代わりに、[`rimo note get`](#rimo-note-get) と同じく Rimo のノートへのリンク（ノートのリンク、
共有リンク、以前の形式の共有リンク）を渡すこともできます。エラーも同じです。

添付ファイル ID は `rimo note asset list <note_id>` で確認できます。

Markdown は、添付ファイルの詳細と解析状態を示すヘッダー、解析で得られた場合の
`## Summary`、そして最後に保存されている抽出テキストをそのまま
（`<!-- @loc page_from=… page_to=… -->` のページマーカーも含めて）出力する
`## Content` で構成されます。

結果が完全でない場合は、内容の前の注記でその旨を示します。

| 状況 | 出力される注記 |
|------|----------------|
| 添付ファイルが解析されていない（添付ファイルの解析が使えるようになる前のアップロードなど） | `Not analyzed` — 要約・内容なし |
| 解析待ち、または解析中 | `Analysis pending` / `Analysis in progress` — 時間をおいて再実行してください |
| 解析対象外のファイル形式 | `Not supported` |
| ノートの解析済み画像が上限（200件）に達していたため、画像の解析がスキップされた（解析状態は `skipped`、エラーコードは `image_limit_reached`） | `Not analyzed` — 要約・内容なし |
| 解析に失敗した | エラーコード付きの `Analysis failed`。失敗前に抽出したテキストがあればそれも表示 |
| ファイルの一部しか読み取れなかった | `Partial coverage` |
| 画像やグラフが読み取られていない | ページ番号付きの `Unread visuals` |
| テキストが 1 MiB を超える | `Truncated` — 先頭 1 MiB と全体のサイズを表示 |

このコマンドは既にある解析結果を読むだけで、解析を開始・再実行することはありません。
`rimo note get --full` と同じく、ノート内容の1日あたりの閲覧数の上限にカウントされます。

**フラグ**

| フラグ | 型 | デフォルト | 説明 |
|------|------|---------|-------------|
| `--json` | bool | `false` | Markdown ではなくレスポンスを JSON で出力する。`--fields` / `--excludes` / `--pretty` はトップレベルのキーに適用されます。 |

**例**

```bash
rimo note asset get note_abc123 b1f0c2d4-5e6a-47b8-9c0d-1e2f3a4b5c6d
rimo note asset get note_abc123 b1f0c2d4-5e6a-47b8-9c0d-1e2f3a4b5c6d --json
rimo note asset get note_abc123 b1f0c2d4-5e6a-47b8-9c0d-1e2f3a4b5c6d --json --excludes content
```

**出力（stdout、Markdown）**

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
- Language: ja

## Summary

2026年第3四半期のプラン別価格改定案と移行スケジュール。

## Content

<!-- @loc page_from=1 page_to=1 -->
## 第3四半期の価格
...
```

`--json` の場合: `{asset, analysis, content, content_size_bytes, content_truncated}` —
[AssetDetail](responses.md#assetdetail) を参照してください。

**エラー**

ノートを閲覧できない場合は `403`、ノートが存在しない場合や、
`rimo note asset list` に表示されない添付ファイルの場合は `404`、1日あたりの上限に
達した場合は `429` を返します。エラーは常に JSON です。形式と終了コードについては
[出力とエラー](output-and-errors.md) を参照してください。

### `rimo note asset upload`

ローカルファイルをアップロードし、ノートのドキュメントに画像またはファイルとして
挿入します。アセットレコードの作成、署名付き URL へのファイル本体のアップロード、
挿入までを 1 ステップで行います。

ノートの編集権限と `notes:write` スコープが必要です。

**構文**

```
rimo note asset upload <note_id> <file> [flags]
```

`--document-id` を省略すると、ノートの既定のドキュメントに挿入されます（存在しない
場合は作成されます）。`--document-id` を指定すると、その特定のドキュメントにのみ
挿入されます — そのドキュメントはすでに存在している必要があり、既定のドキュメント
へのフォールバックは行われません（ドキュメント ID は
`rimo note document list <note_id>` で確認できます）。

`--section-title` を指定しない場合、`--position` はドキュメントの先頭または末尾を
指します。`--section-title` を指定すると、その見出しのセクションに対する位置に
なります: `start` は見出しの直後、`end`（既定）は配下の小見出しを含むセクションの
末尾です。一致する見出しがない場合は 404 で失敗し、ドキュメントは変更されません。

見出しのテキストは大文字・小文字を区別して完全一致で比較されます（`Backend` と
`backend` は別の見出しです）。前後の空白と先頭の `#` は無視されます。

同じテキストの見出しが複数ある場合は、最初の見出しを基準に配置されます。アップロードは
成功し（終了コード 0、標準出力の JSON も変わりません）、標準エラー出力に次の警告が
表示されます:

```text
warning: Multiple headings named "Backend" were found. The attachment was placed relative to the first matching heading.
```

MIME タイプは常にファイル拡張子から自動検出され、上書き用のフラグはありません。
対応形式: 画像（`.jpg`、`.jpeg`、`.png`、`.webp`）、PDF（`.pdf`）、Office
文書（`.doc`、`.docx`、`.xls`、`.xlsx`、`.ppt`、`.pptx`）。それ以外の拡張子、
または拡張子のないファイルは、リクエストを送る前に拒否されます。

最大ファイルサイズ: 画像は 10MB、それ以外のファイルは 100MB です。上限を超える
ファイルはリクエストを送る前にローカルで拒否されます。最終的な判定はバックエンド
側の同じ上限が担います。

挿入用のフラグも同様に、アセットを作成する前に確認されます。挿入時に拒否される値で
アップロード済みのファイルが残ることはありません: `--alt`、`--width`、`--height`、
`--section-title` は表の範囲内、空でない `--position` は `start` か `end` である
必要があり、指定した `--section-title` は前後の空白と先頭の `#` を除いた後に
テキストが残る必要があります（ドキュメント全体に対して配置する場合はフラグを
省略します）。指定した `--document-id` は空白、`.`、`..` にできません（既定の
ドキュメントに挿入する場合はフラグを省略します）。いずれも `validation_error`
（終了コード 4）で終了します。

**フラグ**

| フラグ | 型 | デフォルト | 説明 |
|------|------|---------|-------------|
| `--document-id` | string | 送信しない | ノートの既定のドキュメントではなく、このドキュメントに挿入する |
| `--name` | string | ファイルのベース名 | アセット名 |
| `--alt` | string | 送信しない | 画像の代替テキスト、1000 文字以内（省略時はバックエンドがアセット名をデフォルトとして使用） |
| `--width` | int | 送信しない | 画像の幅（ピクセル、1〜10000） |
| `--height` | int | 送信しない | 画像の高さ（ピクセル、1〜10000） |
| `--position` | string | `end` | 挿入位置: `start` または `end` |
| `--section-title` | string | 送信しない | 挿入先のセクションの見出しテキスト（大文字・小文字を区別した完全一致、1000 文字以内） |

**例**

```bash
rimo note asset upload note_abc123 pricing.pptx
rimo note asset upload note_abc123 diagram.png --document-id doc_xyz789
rimo note asset upload note_abc123 report.pdf --position start
rimo note asset upload note_abc123 spec.pdf --section-title "Architecture" --position start
rimo note asset upload note_abc123 photo.jpg --alt "チーム写真" --width 1200 --height 800
rimo note asset upload note_abc123 pricing.pptx --dry-run   # create-asset リクエストのみプレビュー
```

**出力（stdout、JSON）**

```json
{
  "asset": { "id": "b1f0c2d4-5e6a-47b8-9c0d-1e2f3a4b5c6d", "name": "pricing.pptx", "...": "..." },
  "document": { "id": "doc_xyz789", "primary": true, "...": "..." }
}
```

フィールドの詳細: [Asset](responses.md#asset) と [Document](responses.md#document)。
`--dry-run` は create-asset ステップのみをシミュレートします — アップロードと挿入
ステップには実際のレスポンスから得られる署名付き URL とアセット ID が必要なため、
クライアント側でシミュレートすることはできません。プレースホルダーの例に
`"dry_run": true` を加えたものが返ります。[ドライランの出力](responses.md#dry-run-output)
を参照してください。

**エラー**

サポート対象外のファイル形式、ファイルサイズの上限超過、上記で拒否される挿入用
フラグの値の場合は `validation_error`（終了コード 4、リクエストは送信されません）。
バックエンドからは、拒否される値（255 文字を超える `--name` など）の場合は `400`
（同じく終了コード 4）、編集権限がない場合や組織でファイルアップロードが無効化されている
場合は `403`、ノートが見つからない場合や `--document-id` がそのノートに属さない
（またはアクセスできない）場合は `404`、ノートまたはドキュメントがロックされて
いる場合は `409` を返します。
エラーの JSON 形式と終了コードについては [出力とエラー](output-and-errors.md) を
参照してください。

---

### ノートメディア: `rimo note frames`・`storyboard`・`clip`・`media-usage`

ノートの動画を（あなたや AI エージェントが）見るための 4 つのコマンドです。指定した
時刻の正確なフレーム、区間のストーリーボード画像、動画・音声の短いクリップを取得し、
その利用枠を確認できます。いずれも読み取り専用です。

**利用できる組織。** ノートメディアはすべての組織で使えます。組織の管理者（他の組織の
ノートなら、その組織の管理者）が無効にしている場合は、これらのコマンドはすべて
`feature_disabled`（HTTP `403`、終了コード 2）で失敗します。再試行しても結果は
変わりません。

**時刻の指定。** 時刻は動画の先頭からのミリ秒（小数可。例: `754321.5`）、または
`HH:MM:SS(.fff)` / `MM:SS(.fff)`（例: `00:12:34.3215`）で指定します。書いたとおりの
値が丸めずに送られ、時刻 `t` に対して返るのは `t` の時点で画面に表示されているフレーム
（表示時刻が `t` 以下の最後のフレーム）です。

**利用枠。** 1 つのノートは 1 日 1 回、メディアの上限「1 日 20 ノート」
（`media_notes_per_day`）に数えられます。この枠は `frames`・`storyboard`・`clip` で
共通で、ノート内容の読み取りの 1 日の上限とは別です。フレーム数とクリップの時間には
ノートごとの 1 日の枠があり（同じフレームや区間の再取得はこれらの枠を消費しません）、
メディアのリクエストは 1 分あたり 20 回・1 日あたり 300 回までです。上限に達すると
`rate_limit_exceeded`（終了コード 1）で失敗し、`details` に `limit_scope`・`limit`・
`used`・`reset_at` が入ります。利用枠のカウンターで `limit: 0` は「上限なし」を
意味します — その枠の対象外であり、枠を使い切ったわけではありません。事前に
`rimo note media-usage` で確認してください。

**ノートのリンク。** 4 つのコマンドはいずれも、ノート ID の代わりに [`rimo note get`](#rimo-note-get)
と同じく Rimo のノートへのリンク（ノートのリンク、共有リンク、以前の形式の共有リンク）を受け付けます。
エラーも同じです。ファイル名と出力には常にノート ID を使い、共有リンクのトークンは使いません。

4 つのコマンドはいずれも `--dry-run` を受け付けません（終了コード 4）。

#### `rimo note frames`

指定した時刻に表示されている動画のフレームを JPEG ファイルとして保存します。

```
rimo note frames <note_id|link> --at <time> [--at <time>...] [--offset-frames N] [--width 512|768|1280] [--output-dir DIR]
```

| フラグ | 型 | デフォルト | 説明 |
|------|------|---------|-------------|
| `--at` | 時刻 | — | フレームの時刻。最大 10 回まで繰り返し指定できます。必須。 |
| `--offset-frames` | int | `0` | 選んだ各フレームからこのフレーム数だけずらします（`-300`〜`300`、負の値は前方向）。シーンを 1 フレームずつ確認するときに使います。 |
| `--width` | int | `768` | 画像の幅（px）: `512`・`768`・`1280`。動画より大きくはなりません。 |
| `--output-dir` | string | `.` | JPEG ファイルの保存先ディレクトリ（なければ作成）。 |

各フレームは `<note_id>_<フレーム時刻>ms.jpg` として保存されます。stdout には、各
フレームの画像を保存先のパス（`file`）に置き換えたレスポンスが出力され、フレーム自身の
時刻（`frame_pts_ms`）、前後のフレームの時刻、その前後の文字起こし、呼び出し後の利用枠が
含まれます。`--fields` / `--excludes` は各フレームに適用されます。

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
      "transcript": [{ "start_ms": 752000, "end_ms": 756000, "speaker": "Yamada", "text": "新しい価格のスライドです。" }]
    }
  ],
  "usage": { "frames": { "used": 1, "limit": 60, "resets_at": "2026-12-12T00:00:00Z" } }
}
```

#### `rimo note storyboard`

区間内の等間隔の正確なフレームを格子状に並べた 1 枚の JPEG を保存します。画面で何が
起きているかを安く見渡し、その後 `rimo note frames` で正確な瞬間を取得する、という
使い方を想定しています。

```
rimo note storyboard <note_id|link> --from <time> --to <time> [--count N] [--cell-width 256|320|384] [-o FILE]
```

| フラグ | 型 | デフォルト | 説明 |
|------|------|---------|-------------|
| `--from` | 時刻 | — | 区間の開始。必須。 |
| `--to` | 時刻 | — | 区間の終了（この時刻を含む）。`--from` から 120 秒以内。必須。 |
| `--count` | int | `9` | コマ数（`2`〜`16`）。各コマはノートごとのフレーム枠を 1 つ消費します。 |
| `--cell-width` | int | `320` | 各コマの幅（px）: `256`・`320`・`384`。 |
| `-o`, `--output` | string | `<note_id>_storyboard_<from>-<to>ms.jpg` | JPEG の保存先ファイル。 |

stdout には画像を保存先のパス（`file`）に置き換えたレスポンスが出力されます。`cells` は
各コマの時刻と画像内の位置、`transcript` は区間の発話です。`--fields` / `--excludes` は
各コマに適用されます。

```bash
rimo note storyboard note_abc123 --from 10:00 --to 11:30
rimo note storyboard note_abc123 --from 600000 --to 690000 --count 16 -o board.jpg
```

#### `rimo note clip`

ノートの録画から 1 つ以上の区間を切り出し、時刻順につないで 1 つの mp4（映像）または
m4a（音声のみ）にします。切り出しは正確です。重なる区間や隣接する区間は結合され、結合後の
合計は 120 秒までです。

```
rimo note clip <note_id|link> --range FROM-TO [--range FROM-TO...] [--format video|audio] [-o FILE]
```

| フラグ | 型 | デフォルト | 説明 |
|------|------|---------|-------------|
| `--range` | `FROM-TO` | — | 切り出す区間（両端とも時刻）。最大 10 回まで繰り返し指定できます。必須。 |
| `--format` | string | `video` | `video`（mp4）または `audio`（m4a）。 |
| `-o`, `--output` | string | — | クリップをこのファイルにもダウンロードします。 |

stdout には 15 分間有効なダウンロード URL（`clip.url`）と、正規化後の区間が出力されます。
`-o` を指定すると、クリップをそのファイルにも保存し、パスを `clip.file` に追加します。
ダウンロードに失敗した場合も JSON は出力され、エラーが `clip.download_error` に入り、
stderr に警告が出て終了コードは 1 になります — `clip.expires_at` までに `clip.url` から
ダウンロードしてください。同じ区間を再度指定すると、作成済みのファイルが返ります。
AI モデルは動画を視聴できないため、画面の内容を見るには `storyboard` か `frames` を
使ってください。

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

ノートに動画があるか、その長さ、これまでの呼び出し後のメディアの利用枠を表示します。
このコマンドはどの枠も消費しません。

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

**エラー（4 つのコマンド共通）**

組織（またはノートの組織）でノートメディアが無効にされている場合は
`feature_disabled`（`403`、終了コード 2）。
ノートを閲覧できない場合は `403`、ノートが存在しない場合は `404`、利用枠の上限に
達した場合は `429` `rate_limit_exceeded`（終了コード 1）、メディア処理に時間が
かかりすぎた場合は `504` を返します（同じリクエストではなく、時刻の数を減らす・区間を
短くする・`--count` を小さくするなどしてから再試行してください）。エラーは常に JSON です —
[出力とエラー](output-and-errors.md) を参照してください。

---

## チーム

### `rimo team list`

組織内のチームを一覧表示します。返されたチーム ID は
`rimo note list --team <id>` に渡して、チームのメンバー全員のノートを一覧表示できます。

**構文**

```
rimo team list [--page-size <int>] [--page-token <string>] [--include-organization]
```

**フラグ**

| フラグ | 型 | デフォルト | 説明 |
|------|------|---------|-------------|
| `--page-size` | int | `0` | ページサイズ（`0` の場合はサーバー側のデフォルト（現在 20）に従う。サーバーが使うのは最大 1000 件）。負の値は終了コード 4 になります。 |
| `--page-token` | string | `""` | 前回の呼び出しの `next_page_token` から取得したカーソル |
| `--include-organization` | bool | `false` | 組織自身のフォルダも返す（下記参照） |

**例**

```bash
rimo team list
rimo team list --page-size 5
rimo team list --page-size 5 --page-token "eyJpZCI6..."
rimo team list --fields id,name
rimo team list --include-organization
```

**出力（stdout, JSON）**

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

チームの `name` は Rimo アプリ上で見えるフォルダ名です。フィールドの詳細:
[Team](responses.md#team)。

**組織自身のフォルダ**

組織にはチームフォルダとは別に、組織自身のフォルダがあります。他のフォルダと同じく
ノートが保存され、その `id` は組織の ID です。既定では一覧に含まれません。
`--include-organization` を指定すると返り、`"category": "organization"` で
チームフォルダと区別できます。

含まれるのは**最初のページのみ**です。そのページだけ `--page-size` より 1 件多くなり、
2 ページ目以降は変わりません。

---

## その他

### `rimo version`

CLI のバージョンを出力します。

**構文**

```
rimo version
```

**出力（stdout, プレーンテキスト）**

```
rimo version 1.0.0
```

---

### `rimo mcp`

Rimo の MCP サーバーを stdio で起動します。これにより MCP クライアント（Claude Code、
Cursor、Claude Desktop など）が、シェルコマンドではなくツール経由でノートを読めます。

**構文**

```
rimo mcp
```

**出力**

ありません。これは stdin/stdout で Model Context Protocol を話す常駐サーバーであり、
データを返すコマンドではありません。手動で実行せず、MCP クライアント側で設定して
ください。[MCP でできること](mcp.md) と
[コーディングツールで使う](setup-guide.md) を参照してください。

---

### `rimo upgrade`

インストール済みバイナリを最新リリースへアップグレードします。

`rimo upgrade` は**最新**リリースが実行中のバージョンより新しいときにインストールします — 古いバージョンへの固定（ピン留め）やダウングレードを行うフラグはありません。リリースアーカイブは HTTPS でダウンロードされ、実行中のバイナリを置き換える前にリリースの `checksums.txt` でチェックサムが検証されます。ログインは不要です。

**構文**

```
rimo upgrade [--check] [--use-sudo]
```

**フラグ**

| フラグ | 説明 |
|------|-------------|
| `--check` | 更新が利用可能かどうかを報告する。ダウンロードやインストールはしない。 |
| `--use-sudo` | インストールパスが書き込み不可の場合、`sudo install -m 0755` で再試行する。オプトイン。 |

**出力（stdout, プレーンテキスト）**

次のいずれか:

```
Already on the latest version (v1.0.0).
Already on v1.1.0, which is newer than the latest release (v1.0.0). Nothing to install.
Update available: v1.0.0 → v1.1.0. Run: rimo upgrade
Upgraded rimo from v1.0.0 → v1.1.0.
```

インストールするのは新しいリリースだけです。最新リリースが実行中のバージョンより古い
場合（リリースが取り下げられたときなど）は何もインストールしません。特定のリリースを
インストールするには、[手動インストール](installation.md#手動インストール) の手順に従ってください。
最新リリースのタグが完全なバージョン（`v1.2.3`。`-rc.1` のようなプレリリース部分は可）で
ない場合は、エラーで終了し何もインストールしません。

進捗メッセージは **stderr** に出力されるため、stdout をキャプチャするスクリプトには
最終的なステータス行のみが表示されます。

**例**

```bash
rimo upgrade --check                   # 新しいリリースはあるか？
rimo upgrade                           # 最新
sudo rimo upgrade --use-sudo           # root 所有のインストールディレクトリ向けに sudo で再試行
```

**エラー**

エラーの JSON 形式と終了コードについては [出力とエラー](output-and-errors.md) を参照してください。

**起動時の更新通知**

呼び出しのたびに、ノンブロッキングのバックグラウンドバージョンチェックが実行されます。
新しいリリースが利用可能な場合、1 行が **stderr** に出力されます（stdout には決して
出力されません）:

```
rimo: update available v1.0.0 → v1.1.0 (run: rimo upgrade)
```

この通知は、バイナリがローカルの開発ビルドである場合、`RIMO_NO_UPDATE_CHECK` が
設定されている場合、`CI` が設定されている場合、または `upgrade`、`version`、`--help` の
呼び出しでは抑制されます。結果は 24 時間キャッシュされます。
