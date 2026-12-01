# 変更履歴

## v0.1.0 - 2026-12-01

最初のリリース。

### 追加

- syuki: 物語の台帳を持ち、原稿を台帳と照らして検査するCLI。`syuki init`は文体パックの作品テンプレートを使う。
- shosai: 縦書きで赤入れと組版をするビューア。`npx`で起動できる。
- noveler: `new`・`add`・`open`・`build`・`update`・`doctor`を持つCLI。`new`と`add`はpackages構成にも対応する。`update`はマニフェストに載ったハーネスのファイルだけを入れ直す。
- ルートのインストールスクリプト。道具はmiseか、miseを使わない方法で管理する。
- エージェントのハーネス: 役の定義、ルール、スキルと、役ごとの担い手を決める`roles.toml`。Claude Code、Codex、pi、OpenCode、Antigravity（agy）につなぐインストールスクリプト。
- 一章を書くときの流れを`full`・`standard`・`lite`の三段から選べる。
- 添削モード（作者が本文を書く）と、指摘を書斎の指摘ファイルに積む`review_add`。
- 文体パック: 既定の`general`と、ライトノベル・Web小説向けの`light-novel`。
- 見本作品と、そのPDF・EPUBのビルド（Vivliostyle）。ハーネスを使う前と後の比較。
- CI: syuki・shosai・ハーネスのテスト。タグ`syuki-v*`でsyukiをPyPIに公開する。

### 変更

- 担い手`agy-print`、sparのagyの経路、herdrの外でのfirst-readの軽い読みで、`agy -p`を設定なしで使えるようにした。`roles.toml`の`[agy] allow_print`は廃止した。
- CLIとスクリプトのラベル・ヘルプ・エラーを英語に、指摘と助言を丁寧な日本語にした。
- 見る役の既定のモデルをsonnetとhaikuにした。
