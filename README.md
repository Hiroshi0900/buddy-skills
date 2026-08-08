# buddy-skills

Claude Code 用のスキル集。

## Skills

### retrospective-gap

Goal / Evidence / Gap / Action フレームワークでギャップ分析型の振り返りを行うスキル。

- 対象: 個人(複数可)またはチーム
- Evidence 元: Slack チャンネル / スレッド、Git 履歴、議事録ファイル、Notion ページ
- 出力: HTML(デフォルト)/ Markdown / PDF。Slack プロフィールアイコンの埋め込みに対応
- 詳細: [skills/retrospective-gap/SKILL.md](skills/retrospective-gap/SKILL.md)

## セットアップ

スキルを `~/.claude/skills/` にシンボリックリンクする:

```bash
ln -sfn "$(pwd)/skills/retrospective-gap" ~/.claude/skills/retrospective-gap
```

Claude Code のセッションで `/retrospective-gap` または「振り返りをしたい」で起動できる。
