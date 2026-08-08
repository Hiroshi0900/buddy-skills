# retrospective-gap スキル実装計画

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Goal/Evidence/Gap/Action フレームワークでギャップ分析型の振り返りを行う Claude Code スキル `retrospective-gap` を作成する。

**Architecture:** `skills/retrospective-gap/SKILL.md`(5ステップのワークフロー定義)+ `templates/config.yaml`(設定スキーマ例)+ `templates/report.html`(自己完結HTMLレポート雛形)の3ファイル構成。コードは書かず、Claudeが実行時に解釈するワークフロー文書として実装する。

**Tech Stack:** Claude Code Skill(SKILL.md + YAML frontmatter)、Slack/Notion MCP、git CLI、Chrome headless(PDF生成)

## Global Constraints

- スペック: `docs/superpowers/specs/2026-08-08-retrospective-gap-design.md` に準拠
- 達成度スコアリング・前回比較は実装しない(YAGNI)
- Evidence不足はエラーにせず「判断の確度が低い」と明記して見立てを書く。事実と推測を区別する
- ドラフト確認ステップは必須(スキップ不可)
- HTMLレポートは単一ファイル・外部リソース依存なし・ライト/ダーク対応
- ユーザーへの応答は日本語(スキル本文の記述言語も日本語)

---

### Task 0: リポジトリ初期化

**Files:**
- Create: `.gitignore`

**Interfaces:**
- Produces: git管理されたリポジトリ(以降のタスクのコミット先)

- [ ] **Step 1: git init と初回コミット**

```bash
cd /Users/sakemihiroshi/develop/tools/buddy-skills
git init
printf '.DS_Store\n' > .gitignore
git add .gitignore docs/
git commit -m "chore: init repo with retrospective-gap spec and plan"
```

- [ ] **Step 2: 確認**

Run: `git log --oneline`
Expected: 初回コミットが1件表示される

---

### Task 1: SKILL.md 作成

**Files:**
- Create: `skills/retrospective-gap/SKILL.md`

**Interfaces:**
- Consumes: なし
- Produces: スキル本体。`templates/config.yaml`(Task 2)と `templates/report.html`(Task 3)を参照する

- [ ] **Step 1: SKILL.md を作成**

以下の内容で作成する(frontmatterの description はトリガー語を含める):

````markdown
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
| slack-channel | Slack MCP の read_channel / search で期間内のメッセージを取得 |
| slack-thread | Slack MCP の read_thread でスレッド全体を取得 |
| git | `git log --since --until [--author]` + 主要コミットの `git show --stat` |
| file | Read ツールで読み込み |
| notion | Notion MCP の fetch / search で取得 |

**ルール:**
- 収集できなかったソース(MCP未接続、権限不足、パス不存在等)は中断せず記録し、
  ドラフト確認時とレポートに「未収集」として明示する
- 対象者と Evidence の紐付けを保つ(誰の振り返り材料かを混同しない)
- 収集した Evidence には出典(URL、コミットハッシュ、ファイルパス)を必ず残す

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
  生成後 `open` で開く
- **markdown**: 同じ構成を Markdown で生成
- **pdf**: HTML を生成後、以下で変換する:
  `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --print-to-pdf=<出力パス> <HTMLパス>`

出力ファイル名は `retro-report-<期間>.html` のように期間がわかる名前にする。
````

- [ ] **Step 2: frontmatter 検証**

Run: `head -15 skills/retrospective-gap/SKILL.md`
Expected: `name: retrospective-gap` と description が正しい YAML として表示される

- [ ] **Step 3: Commit**

```bash
git add skills/retrospective-gap/SKILL.md
git commit -m "feat: add retrospective-gap SKILL.md"
```

---

### Task 2: templates/config.yaml 作成

**Files:**
- Create: `skills/retrospective-gap/templates/config.yaml`

**Interfaces:**
- Consumes: SKILL.md Step 1 が参照するスキーマ
- Produces: 設定ファイルの雛形(コメント付き)

- [ ] **Step 1: config.yaml を作成**

```yaml
# retrospective-gap 設定ファイル
# 使い方: このファイルをコピーして編集し、スキル実行時にパスを渡す
period: 2026-07-01..2026-07-31   # 振り返り対象期間 (YYYY-MM-DD..YYYY-MM-DD)
output: html                     # html | markdown | pdf

subjects:
  # 個人の例
  - name: 田中
    goals:
      - "APIのレスポンス改善をリードする"
      - "後輩メンバーのレビュー育成"
    evidence:
      - type: slack-channel      # slack-channel | slack-thread | git | file | notion
        ref: "#team-backend"
      - type: slack-thread
        ref: "https://example.slack.com/archives/C0123/p1720000000000000"
      - type: git
        ref: ~/develop/app
        author: tanaka           # git のみ: --author に渡す値
      - type: file
        ref: ~/docs/2026-07-mtg-notes.md
      - type: notion
        ref: "https://www.notion.so/xxxx"

  # チームの例
  - name: チーム全体
    goals:
      - "スプリントゴールの達成率を安定させる"
    evidence:
      - type: slack-channel
        ref: "#team-general"
```

- [ ] **Step 2: YAML 構文検証**

Run: `python3 -c "import yaml,sys; yaml.safe_load(open('skills/retrospective-gap/templates/config.yaml')); print('OK')"`
Expected: `OK`

- [ ] **Step 3: Commit**

```bash
git add skills/retrospective-gap/templates/config.yaml
git commit -m "feat: add config template for retrospective-gap"
```

---

### Task 3: templates/report.html 作成

**Files:**
- Create: `skills/retrospective-gap/templates/report.html`

**Interfaces:**
- Consumes: SKILL.md Step 5 が雛形として利用
- Produces: プレースホルダー(`{{TITLE}}` 等)入りの自己完結 HTML 雛形

- [ ] **Step 1: report.html を作成**

要件:
- `{{TITLE}}` `{{PERIOD}}` `{{GENERATED_AT}}` `{{SUMMARY}}` と、対象者セクションの
  繰り返し部(コメント `<!-- SUBJECT-SECTION-START/END -->` で囲む)を持つ
- CSS はインライン、外部リソースなし、`prefers-color-scheme: dark` 対応
- 対象者セクション構成: 名前見出し → Goal ごとのカード
  (Goal / Evidence(出典リンク付き引用) / Gap / 強み・課題 / Action)
- Evidence 不足の Goal 用に「確度低」バッジのスタイル(`.low-confidence`)を用意
- 未収集ソース一覧のセクション(`.uncollected`)を用意
- デザインは仕様書 HTML(`docs/superpowers/specs/2026-08-08-retrospective-gap-design.html`)
  と同系統のトーン(落ち着いた緑アクセント、カード型)で作る

- [ ] **Step 2: ブラウザで表示確認**

Run: `open skills/retrospective-gap/templates/report.html`
Expected: プレースホルダー入りの状態でレイアウトが崩れず表示される(ライト/ダーク両方)

- [ ] **Step 3: Commit**

```bash
git add skills/retrospective-gap/templates/report.html
git commit -m "feat: add HTML report template for retrospective-gap"
```

---

### Task 4: スキルレビューと最終確認

**Files:**
- Modify: `skills/retrospective-gap/SKILL.md`(指摘があれば)

**Interfaces:**
- Consumes: Task 1〜3 の成果物

- [ ] **Step 1: reviewing-skills スキルでレビュー**

`reviewing-skills` スキルを起動し、`skills/retrospective-gap/SKILL.md` を
ベストプラクティス観点でレビューする。

- [ ] **Step 2: 指摘を修正しコミット**

```bash
git add -A skills/retrospective-gap
git commit -m "refactor: apply skill review feedback"
```

(指摘ゼロならこのステップはスキップ)

- [ ] **Step 3: 仕様との突合**

スペックの各要件(5ステップフロー、Evidence type 5種、Evidence不足時の挙動、
ドラフト確認必須、出力3形式、YAGNI除外項目)が SKILL.md に反映されているか確認する。
