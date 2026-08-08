---
name: retrospective-gap
description: >-
  Goal / Evidence / Gap / Action フレームワークでギャップ分析型の振り返りを行うスキル。
  対象は個人(複数可)またはチーム。ユーザーが提供するポインタ(Slackチャンネル・スレッド、
  Gitリポジトリ、議事録ファイル、Notionページ等)からEvidenceを収集し、Goalとのギャップを
  定性的に分析して、強み・課題とAction提案をHTMLレポート(またはmarkdown/pdf)で出力する。
  トリガー:「振り返りをしたい」「レトロスペクティブ」「ギャップ分析」「評価の振り返り」
  「チームの振り返り」「retrospective-gap」。引数に設定ファイルパスを渡すと再実行できる。
---

# retrospective-gap: ギャップ分析型振り返り

Goal(目標)に対して Evidence(事実)を集め、Gap(乖離)を特定し、Action(次の一手)を
提案する振り返りワークフロー。

## 全体フロー

1. 設定の解決(ヒアリング or 設定ファイルロード)
2. Evidence収集
3. Gap分析
4. ドラフト確認(必須・スキップ禁止)
5. レポート生成

## Step 1: 設定の解決

引数に設定ファイルパスが渡された場合はそれをロードし、`period` の更新だけ確認する。

渡されない場合は AskUserQuestion や対話で以下をヒアリングする:

- 対象期間(例: 2026-07-01..2026-07-31)
- 対象者(個人名を複数、または「チーム全体」)
  - 任意: アイコン用の Slack ユーザー(表示名・@ハンドル・メンバーID)または画像ファイルパス。
    Slack Evidence を使う対象者には「Slackのアイコンをレポートに載せますか?」と確認するとよい
- 対象者ごとの Goal(1つ以上。評価目標、スプリントゴールなど)
- 対象者ごとの Evidence 元(以下の type から複数指定可)
  - `slack-channel`: チャンネル名または URL
  - `slack-thread`: スレッド URL
  - `git`: ローカルリポジトリパス(author 指定可)
  - `file`: 議事録・資料などのローカルファイルパス
  - `notion`: Notion ページ URL または検索キーワード
- 出力形式(html がデフォルト。markdown / pdf も選択可)

ヒアリング結果は `templates/config.yaml` のスキーマに従って、カレントディレクトリの
`retro-config.yaml` に保存する(保存場所はユーザーに確認してよい)。

## Step 2: Evidence収集

設定の各 evidence エントリについて、type に応じて収集する:

| type | 収集方法 |
|------|----------|
| slack-channel | Slack MCPの`slack_read_channel`(チャンネル指定時)または`slack_search_public`/`slack_search_public_and_private`(キーワード検索時)で期間内のメッセージを取得 |
| slack-thread | Slack MCPの`slack_read_thread`でスレッド全体を取得 |
| git | `git log --since --until [--author]` + 主要コミットの `git show --stat` |
| file | Read ツールで読み込み |
| notion | Notion MCPの`notion-fetch`(URL指定時)または`notion-search`(キーワード検索時)で取得 |

Slack/Notion MCPのツール名はサーバー設定により実際のプレフィックス(`mcp__<server>__<tool>`)が
異なる場合がある。利用可能なMCPツール一覧から該当サーバーのツールを確認して呼び出す。

**ルール:**
- 収集できなかったソース(MCP未接続、権限不足、パス不存在等)は中断せず記録し、
  ドラフト確認時に「未収集」として明示する(レポート本体には記載しない)
- 対象者と Evidence の紐付けを保つ(誰の振り返り材料かを混同しない)
- 収集した Evidence には出典(URL、コミットハッシュ、ファイルパス)を必ず残す

**アイコン取得(任意):**

対象者に `slack_user` が設定されている場合、プロフィールアイコンを取得する:

1. Slack MCP の `slack_search_users` でユーザーを特定し、`slack_read_user_profile` で
   プロフィール画像 URL(`image_192` 等)を取得する
2. `curl -sL <画像URL> -o <一時ファイル>` でダウンロードし、
   `base64 -i <一時ファイル>` で base64 化する(レポートには data URI として埋め込む。
   外部 URL 参照は自己完結 HTML の方針に反するので禁止)
3. `icon` にローカルファイルパスが設定されている場合は、そのファイルを base64 化して使う

取得に失敗した場合はエラーにせず、名前の頭文字を使ったフォールバック表示にする。

## Step 3: Gap分析

対象者ごとに、Goal 単位で以下を作成する:

- **Evidence サマリー**: Goal に関連する事実の要約。出典引用付き
- **Gap**: Goal と現状の乖離。Evidence に基づいて記述
- **強み / 課題**: Evidence から見える行動パターンの定性的評価
- **Action 提案**: Gap を埋めるための次期アクション(具体的で実行可能なもの)

**Evidence が少ない Goal の扱い(重要):**
- エラーや「分析不能」で終わらせない
- 「Evidence が少ないため判断の確度が低い」ことを明記した上で、
  限られた Evidence から見える範囲の見立てを書く
- 事実(Evidence に基づく)と推測(確度が低い見立て)を明確に区別して書く
- Action には Goal に向けたアドバイスに加えて、次回の振り返りで判断できるように
  Evidence を残す工夫(Slack での進捗発信、PR 説明の充実、議事録化など)を含める

## Step 4: ドラフト確認(必須)

レポート生成前に、必ず以下をテキストで提示してユーザーの確認を取る:

- 対象者ごとの Gap / 強み・課題 / Action の要旨(箇条書き)
- 未収集だったソースの一覧
- Evidence 不足で確度が低い判断の一覧

事実誤認の指摘や追加 Evidence の提供を受けたら、Step 2〜3 に戻って反映する。
ユーザーの承認が得られるまで Step 5 に進まない。

## Step 5: レポート生成

- **html(デフォルト)**: `templates/report.html` を雛形として、全員分を1ファイルに生成。
  構成: ヘッダー(タイトル・期間・生成日) → サマリー(全体傾向・主要 Gap と Action の
  ハイライト) → 対象者別セクション(Goal → Evidence → Gap → 強み・課題 → Action)。
  対象者名の横にはアイコン(base64 data URI)を表示。アイコンが無い対象者は
  雛形の `.avatar-fallback`(頭文字表示)を使う。`確度低` バッジ(`.low-confidence`)は
  Evidence 不足の Goal にのみ付ける。生成後 `open` で開く
- **markdown**: 同じ構成を Markdown で生成
- **pdf**: HTML を生成後、以下で変換する(macOS想定。Chromeのインストールパスが異なる場合や
  他OSの場合は環境に応じたパス/コマンドに置き換える):
  `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --print-to-pdf=<出力パス> <HTMLパス>`

出力ファイル名は `retro-report-<期間>.html` のように期間がわかる名前にする。
