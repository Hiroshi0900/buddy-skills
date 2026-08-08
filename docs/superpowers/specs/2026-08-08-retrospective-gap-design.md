# retrospective-gap スキル設計

日付: 2026-08-08
ステータス: 承認済み

## 目的

Goal / Evidence / Gap / Action のフレームワークでギャップ分析型の振り返りを行うClaude Codeスキル。
利用シーンは「定期的なチーム振り返り」と「個人の評価・成長振り返り」。

## スコープ

- 対象者は個人(複数可)またはチーム。対象者ごとにGoalとEvidence元を紐付ける
- Evidenceはユーザーが提供するポインタ(SlackチャンネルやスレッドURL、Gitリポジトリ、議事録ファイル、Notionページ等)を元にスキルが収集する
- 分析内容: 定性的な強み/課題の抽出 + 次期に向けたAction提案(Evidence出典引用付き)
- スコープ外(YAGNI): 達成度スコアリング、前回振り返りとの自動比較

## ディレクトリ構成

```
skills/retrospective-gap/
├── SKILL.md                  # ワークフロー本体
└── templates/
    ├── config.yaml           # 設定ファイルのスキーマ例
    └── report.html           # HTMLレポート雛形
```

## ワークフロー

1. **設定の解決** — 引数に設定ファイルパスがあればロード。なければ対話でヒアリング
   (対象者/チーム、各人のGoal、Evidence元、対象期間)し、`retro-config.yaml` に保存。
   2回目以降はファイル指定+期間変更のみで再実行できる
2. **Evidence収集** — 設定のポインタを元に取得(Slack MCP、`git log --author`、
   ローカルファイル読込、Notion MCP等)。取得できなかったソースは明示的に報告する
3. **Gap分析** — 対象者ごとに Goal / Evidence(出典引用) / Gap / 強み・課題 / Action提案を作成
4. **ドラフト確認** — レポート生成前に要旨をテキストで提示し、事実誤認やEvidence不足を
   ユーザーと補正する(必須ステップ)
5. **レポート生成** — デフォルトは全員分を1つのHTML(サマリー + 対象者別セクション)。
   `--format markdown|pdf` で切替。PDFはHTMLからChrome headless printで生成

## 設定ファイルスキーマ

```yaml
period: 2026-07-01..2026-07-31
output: html   # html | markdown | pdf
subjects:
  - name: 田中
    goals:
      - "APIのレスポンス改善をリードする"
    evidence:
      - type: slack-channel   # slack-channel | slack-thread | git | file | notion
        ref: "#team-backend"
      - type: git
        ref: ~/develop/app
        author: tanaka
  - name: チーム全体
    goals: []
    evidence: []
```

## HTMLレポート構成

- ヘッダー: タイトル、対象期間、生成日
- サマリー: 全体傾向、主要なGapとActionのハイライト
- 対象者別セクション: Goal → Evidence(出典リンク/引用) → Gap → 強み・課題 → Action
- テーマ対応(ライト/ダーク)、単一ファイル・自己完結(外部リソース依存なし)

## エラーハンドリング

- Evidence元にアクセスできない場合(MCP未接続、権限不足等)は中断せず、
  該当ソースを「未収集」としてレポートとドラフト確認時に明示する
- Evidenceが不十分なGoalもエラーで終わらせない。「Evidenceが少ないため判断の確度が低い」
  ことを明記した上で、限られたEvidenceから見える範囲の見立てを記載する。
  事実と推測は明確に区別する
- Action提案はEvidence不足も踏まえて生成する。Goalに向けたアドバイスに加え、
  次回の振り返りで判断できるようにEvidenceを残す工夫(Slackでの発信、PR説明の充実等)も
  Actionに含める
