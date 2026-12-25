---
name: procedure-doc
description: playwright-cli でブラウザを操作・スクリーンショットを取得しながら、操作手順書を作成する。Markdown で手順を記載し、pandoc で docx ファイルに変換する。
---

操作手順書を作成してください。実際にブラウザで対象システムを操作し、各ステップのスクリーンショットを取得しながら、正確な手順とパラメーターを記載すること。

## 前提ツールのインストール

```bash
# playwright-cli（ブラウザ操作）
npm install -g @playwright/cli@latest

# pandoc（Markdown → docx 変換）
# https://pandoc.org/installing.html からOS に合った方法でインストール
```

詳しくは: https://github.com/microsoft/playwright-cli

## 全体フロー

1. **ブラウザを開く** — `playwright-cli open <URL> --headed` で対象の URL を開く
2. **ユーザーによるログイン（必要な場合）** — ログインはユーザーが代わりに行う。ログイン完了をユーザーに確認してから次に進む
3. **手順の実地検証とスクリーンショット取得** — 必要な手順を実際に操作し、各ステップでスクリーンショットを取得する
4. **Markdown で手順を記載** — すべてのスクリーンショット取得後、手順を Markdown にまとめる
5. **docx へ変換** — `pandoc` コマンドで Markdown から docx ファイルを生成する
6. **クリーンアップ** — ブラウザを閉じ、一時ファイルを削除する

## playwright-cli の基本操作

### ブラウザの起動

```bash
# headed（ユーザーが画面を見て操作もできる）
playwright-cli open <URL> --headed
```

### ページ操作

```bash
playwright-cli goto <URL>              # ページ遷移
playwright-cli snapshot                # 現在の画面構造を取得（refを確認）
playwright-cli click <ref>             # 要素をクリック
playwright-cli fill <ref> "value"      # テキスト入力（既存値を置換）
playwright-cli select <ref> "value"    # ドロップダウン選択
playwright-cli screenshot --filename=<path>  # スクリーンショット保存
```

### 操作の流れ

1. `snapshot` で画面構造を取得し、操作対象の `ref` を特定する
2. `click`/`fill`/`select` で操作する
3. 操作後に再度 `snapshot` で結果を確認する
4. 必要なタイミングで `screenshot` を撮る

### ref によるターゲティング

スナップショットに含まれる `[ref=eXX]` を使って要素を指定する。CSSセレクターやPlaywrightロケーターも使える。

```bash
playwright-cli click e599              # ref指定
playwright-cli click "#submit-button"  # CSSセレクター
playwright-cli click "getByRole('button', { name: 'Submit' })"  # ロケーター
```

## 各ステップの詳細

### 1. ブラウザを開く

```bash
playwright-cli open <URL> --headed
```

### 2. ユーザーによるログイン

ログイン操作は自分では行わない。ユーザーにログインを依頼し、完了の合図を待ってから次へ進むこと。headed モードなのでユーザーはブラウザ上で直接操作できる。

### 3. 手順の実地検証とスクリーンショット取得

- `snapshot` で画面構造を確認し、`click`/`fill` で操作する
- **各ステップごとに** `screenshot --filename=<path>` でスクリーンショットを取得する
- スクリーンショットは手順書と同じディレクトリ内の `images/` に、ステップ順がわかるファイル名で保存する（例: `images/01-xxx.png`）
- 破壊的な操作（削除・本番環境変更など）を伴う検証は、実行前にユーザーへ確認する

### 4. Markdown で手順を記載

すべてのスクリーンショット取得が完了してから記載に着手する。

- 番号付きの手順として、操作内容・入力するパラメーター・期待される結果を記載する
- 各ステップに対応するスクリーンショットを `![説明](images/01-xxx.png)` で埋め込む
- 前提条件（必要な権限・ロール・事前準備）を冒頭に記載する

### 5. docx へ変換

```bash
pandoc 手順書.md -f markdown-implicit_figures \
  -o 手順書.docx --reference-doc=<このスキルのディレクトリ>/reference.docx
```

- `--reference-doc` には、このスキル自身のディレクトリに同梱されている `reference.docx` を指定する。配置場所はエージェントによって異なるため、実際のパスに置き換えること（例: `~/.kiro/skills/procedure-doc/reference.docx`、`.claude/skills/procedure-doc/reference.docx`）
- 画像の相対パスを解決するため、Markdown ファイルのあるディレクトリで実行すること
- `-f markdown-implicit_figures` は必須。これを外すと `![説明](...)` の説明文（ALT テキスト）が画像の下にキャプション段落として出力され、Google ドキュメントで見えてしまう

### 6. クリーンアップ

```bash
# ブラウザを閉じる
playwright-cli close

# 一時ファイルを削除（スナップショットYAML・コンソールログ）
rm -rf .playwright-cli/
```

## 注意事項

- 最初に開くべきURLをユーザーに確認すること
  - 想像でURLを決めず、必ずユーザーに確認してから `playwright-cli open` でブラウザを起動すること
- パラメータを漏れなく記述すること
  - スクリーンショットの取得だけでなく、画面上のすべての設定項目・選択肢・入力値を `snapshot` で確認し、手順書に漏れなく記載する。画面をスクロールして隠れているパラメータも見落とさないこと
- ブラウザ操作には必ず playwright-cli を使うこと
  - 環境に他のブラウザ操作ツール（例: Chrome DevTools MCP）がインストールされていても使用しない。手順書作成のブラウザ操作は playwright-cli のみで行う
- playwright-cli は最新版に追従させている。この Skill は 0.1.27 で確認した
  - コマンド、オプション、出力がこの Skill の記述と食い違ったら、作業を進められるよう対処したうえで、この Skill が古くなっている箇所をユーザーに伝える
- ログインはユーザーが行う。認証情報を自分で入力しようとしないこと
- スクリーンショットは「すべて取り終えてから」Markdown 記載に進む
- スクリーンショットに認証情報・アカウント ID・トークンなどの機微情報が写り込んでいないか確認する
- `.playwright-cli/` ディレクトリは `.gitignore` に追加すること
- `--toc` は使わないこと
  - pandoc が生成する docx の目次は「更新されていないフィールド」なので、Word で F9 を押すまで、また Google ドキュメントでは常に空欄で表示される。目次が必要なら Markdown に手書きするか、変換後に Word 側で目次を挿入する
- スクリーンショットが縦に長くページをまたげない場合、余白が大きく空くことがある
  - 気になる場合は `![説明](images/01-xxx.png){width=85%}` のように幅を指定して縮める
