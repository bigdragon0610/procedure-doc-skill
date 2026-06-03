# procedure-doc

AIエージェントがブラウザを操作しながら、操作手順書を自動生成するスキルです。

## 何ができるか

- AIエージェントが [playwright-cli](https://github.com/microsoft/playwright-cli) で実際にブラウザを操作し、各ステップのスクリーンショットを取得
- Markdown で手順書を記載
- [pandoc](https://pandoc.org/) で **docx ファイル**に変換

docx で出力するため、Google ドキュメントにアップロードしてチームにシェアしたい場合に有効です。

## インストール

### 前提ツール

```bash
# playwright-cli（ブラウザ操作）
npm install -g @playwright/cli@latest

# pandoc（Markdown → docx 変換）
# https://pandoc.org/installing.html を参照
```

### スキルの配置

お使いのAIエージェントのスキルディレクトリに clone してください。

```bash
# Kiro の場合
git clone https://github.com/bigdragon0610/procedure-doc-skill.git ~/.kiro/skills/procedure-doc

# Claude Code の場合
git clone https://github.com/bigdragon0610/procedure-doc-skill.git .claude/skills/procedure-doc
```

## 使い方

AIエージェントに以下のように指示するだけです：

```
AWSマネジメントコンソールでのEC2インスタンス作成手順書を作成してください
```

エージェントがスキルを読み込み、以下を自動で実行します：

1. ブラウザを開く（`--headed` でユーザーも画面確認可能）
2. ユーザーにログインを依頼
3. 手順を実際に操作しながらスクリーンショットを取得
4. Markdown で手順書を作成
5. docx に変換（同梱の `reference.docx` テンプレートを使用）

## ライセンス

MIT
