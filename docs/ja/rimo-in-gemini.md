# Gemini で Rimo を使う

[English](../en/rimo-in-gemini.md) | [日本語](../ja/rimo-in-gemini.md)

Rimo を **Gemini** につなぐと、Gemini のチャットの中でそのまま自分のミーティングノートについて質問できます。Gemini が Rimo を調べて答えてくれます。

- *「先週の Rimo のノートを見せて。」*
- *「Rimo の先週のクライアント面談を要約して。」*

**インストールするものはありません。** Gemini の設定にリンクを 1 つ追加し、ブラウザでいつもの Rimo アカウントにサインインするだけです。

**追加するリンク:**

```
https://mcp.rimo.app/mcp
```

Rimo は **カスタムアプリ（custom app）** として追加します。これは、自分で追加する MCP サーバーを指す Google 側の呼び方です。**カスタマイズ → 連携サービス** で追加し、あとは通常の Gemini のチャットで使います。

> Claude、ChatGPT、Microsoft Copilot をお使いですか? [Claude で Rimo を使う](rimo-in-claude.md)、[ChatGPT で Rimo を使う](rimo-in-chatgpt.md)、[Microsoft Copilot で Rimo を使う](rimo-in-microsoft.md) を参照してください。自分のマシンのコーディングツール（Claude Code、Cursor、Codex）の場合は [コーディングツールで使う](setup-guide.md) を参照してください。

---

<a id="before-you-start"></a>

## はじめる前に

- **Rimo アカウント** — いつもサインインしているものと同じ。チーム／組織に所属していること。
- **Google AI Pro** または **Google AI Ultra** のプラン。ご自分のプランは、Gemini のサイドバー下部の名前の横に表示されます。
- **パソコン。** カスタムアプリの追加は Web 版の Gemini から行います。接続したあとは、Gemini のモバイルアプリでも使えます。

カスタムアプリは段階的に提供が広がっています。そのため、表示される内容はアカウントや地域によって変わることがあります。最新の条件は [Google のヘルプページ](https://support.google.com/gemini/answer/17209137) を参照してください。**カスタム** ボタンが見つからない場合は、これが理由です。

Rimo のパスワードやキーを Gemini に入力することはありません。サインインは、ブラウザ上の Rimo 自身のページで行います。

---

## Rimo をカスタムアプリとして追加する

1. パソコンで [gemini.google.com](https://gemini.google.com) を開き、サイドバーの **カスタマイズ（Customize）** をクリックします。
2. **連携サービス（Connectors）** タブを開き、**＋ カスタム（Custom）** をクリックします。

   ![Gemini のサイドバーで「カスタマイズ」を選び、「連携サービス」タブと「＋ カスタム」ボタンを表示した状態](../images/assets/ja/gemini-connectors.png)

3. **MCP サーバーに接続（Connect to an MCP server）** のダイアログが開きます。**MCP サーバーの URL** に Rimo の MCP サーバー URL を貼り付け、**その他の設定（Additional settings）** は触らずに **次へ（Next）** をクリックします。

   ```
   https://mcp.rimo.app/mcp
   ```

   ![「MCP サーバーに接続」ダイアログに Rimo の MCP サーバー URL を貼り付け、「次へ」ボタンが表示されている状態](../images/assets/ja/gemini-add-custom-app-link.png)

4. **この MCP サーバーに接続（Connect this MCP server）** で下までスクロールし、**「このカスタムアプリを接続することによるセキュリティとプライバシーのリスクを理解したうえで同意します。」** にチェックを入れて **接続（Connect）** をクリックします。

   ![「この MCP サーバーに接続」ダイアログをスクロールし、リスク同意のチェックボックスと「接続」ボタンを表示した状態](../images/assets/ja/gemini-accept-risks.png)

5. **Google アカウントを [Custom] Rimo アカウントと連携する（Link your Google Account and [Custom] Rimo account）** の画面で下までスクロールし、**同意して続行（Agree and continue）** をクリックします。

   ![「Google アカウントを [Custom] Rimo アカウントと連携する」ダイアログと「同意して続行」ボタン](../images/assets/ja/gemini-link-account.png)

---

## Rimo にサインインする

Gemini が Rimo 自身のページ **「Do you allow access to Google?（Google にアクセスを許可しますか?）」** に移動します。

1. **Account to grant access（アクセスを許可するアカウント）** で、Gemini が参照してよいアカウントを選びます。
2. **Allow access（アクセスを許可する）** をクリックします。（**Deny** でキャンセルできます。）

   ![Rimo の「Do you allow access to Google?」ページ。アクセスを許可するアカウントの選択欄と「Allow access」ボタン](../images/assets/ja/gemini-rimo-allow-access.png)

3. Gemini に戻ると **カスタムアプリの保存（Save your custom app）** が表示されます。名前は Rimo のロゴ付きで **Rimo** が入力済みです（名前は変更もできます）。**選択できる操作（Available actions）** に、Gemini が見つけた Rimo のツールが一覧表示されます。**接続** をクリックします。

   ![「カスタムアプリの保存」ダイアログ。Rimo のロゴと名前 Rimo、選択できる操作が一覧表示されている状態](../images/assets/ja/gemini-save-custom-app.png)

これで **連携サービス** タブの一番下の **カスタムアプリ（Custom apps）** に Rimo が並びます。ハンドルは **@Rimo** です。

![「連携サービス」タブの「カスタムアプリ」に表示された Rimo](../images/assets/ja/gemini-app-connected.png)

> 接続を解除するかアプリを削除しない限り、この操作をもう一度行う必要はありません。

---

## チャットで使う

1. **チャットを新規作成（New chat）** を開いて `@` を入力し、**連携サービス** の下の **Rimo** を選びます。（**カスタムアプリ** の Rimo の **⋯** から **今すぐ利用（Use now）** を選んでも同じです。）

   ![新しいチャットで「@」を入力し、「連携サービス」の下の Rimo をマークした状態](../images/assets/ja/gemini-at-mention.png)

2. 続けて普通の言葉で質問します。Rimo のノートについて尋ねれば Gemini が自分で Rimo を使うことも多いですが、**@Rimo** を選んでおけば確実です。

3. Gemini が Rimo を調べて回答します。例：*「先週の Rimo のノートを一覧で見せて。」*

   ![Gemini が「先週の Rimo のノートを一覧で見せて。」に回答し、開催日時・タイトル・長さ・ID の表でノートを一覧表示している状態](../images/assets/ja/gemini-chat-answer.png)

---

## 質問の例

- 「今週の Rimo のノートを見せて。」
- 「先週のスプリントで参加した Rimo のミーティングは？」
- 「直近の Rimo ミーティングの文字起こしを取得して。」
- 「そのミーティングには誰がいた？」
- 「価格戦略に関する Rimo のノートを探して。」
- 「オンボーディングに関するノートを探して。直接オンボーディングという単語がなくても関連するものは含めて。」
- 「Rimo のノートを見て、Q3 リリースについて何を決めたか教えて。」

Rimo は、**あなた自身が Rimo で閲覧権限があるもの** しか Gemini に見せません。

---

## アカウントの切り替えと停止

**カスタムアプリ** の **Rimo** をクリックすると、**接続を解除（Disconnect）** ボタンと **⋯** メニューのある Rimo のページが開きます。

![Rimo のページ。ハンドル @Rimo、「接続を解除」ボタン、「⋯」メニューをマークした状態](../images/assets/ja/gemini-app-details.png)

- **一度に 1 つのアカウント。** 接続は、**「Do you allow access to Google?」** の画面で選んだ 1 つのアカウントを対象にします。別のアカウントを使いたい場合は、アプリを削除してもう一度追加し、そのときに別のアカウントを選びます。
- **接続を解除する。** **接続を解除** をクリックします。Gemini は Rimo を使わなくなりますが、アプリは **カスタムアプリ** に残るので、あとでもう一度接続してサインインできます。
- **削除する。** **⋯** から **削除（Delete）** を選び、確認します。MCP サーバーが Gemini から削除され、Google アカウントとのリンクが解除されます。同じリンクでいつでも追加し直せます。

---

## うまくいかないとき

**「カスタム」ボタンがない。** **カスタマイズ** の **連携サービス** タブを開いているか確認してください。カスタムアプリには **Google AI Pro** または **Ultra** プランが必要で、提供も段階的です（「[はじめる前に](#before-you-start)」を参照）。

**Gemini が Rimo を使ってくれない。** **カスタムアプリ** に Rimo があり接続済みになっているかを確認し、プロンプトで **@Rimo** を選んでください。選ばないと、Gemini が別のアプリを使おうとすることがあります。

**存在するはずのノートを Gemini が見つけられない。** Gemini は、アクセスを許可した 1 つのアカウントの中で、あなた自身が閲覧権限のあるものしか参照しません。別の組織にあるノートなら、アプリを削除して追加し直し、**「Do you allow access to Google?」** の画面でそのアカウントを選んでください。同僚から共有されていないノートは表示されません。

**Rimo のツールが古いように見える。** アプリを削除して追加し直せば、ツール一覧を最新にできます。

**前は使えたのに使えなくなった。** **カスタムアプリ** の **Rimo** をクリックしてください。接続が解除された状態になっていれば、もう一度接続してサインインします。それでも直らなければ、アプリを削除して追加し直してください。

---

## Gemini 公式ヘルプ

- [Connect & manage custom apps for Gemini Apps](https://support.google.com/gemini/answer/17209137)

---

## 関連ページ

- [Claude で Rimo を使う](rimo-in-claude.md) — Claude 向けの同じ手順
- [ChatGPT で Rimo を使う](rimo-in-chatgpt.md) — ChatGPT 向けの同じ手順
- [Microsoft Copilot で Rimo を使う](rimo-in-microsoft.md) — DCR で Copilot Studio エージェントに接続する
- [MCP でできること](mcp.md) — 使えるツールと質問例（どのクライアントでも共通）
- [認証](authentication.md) — Rimo のサインインとアカウントの仕組み
