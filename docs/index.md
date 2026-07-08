---
title: ホーム
description: Zensical の記法・機能を一覧できるデモサイト
icon: lucide/house
---

# Zensical Demo

[Zensical](https://zensical.org/) は Material for MkDocs チームが開発する次世代の静的サイトジェネレータです。このサイトは Zensical で何ができるかを実際のレンダリング結果で確認できるデモサイトで、GitHub Actions によって GitHub Pages へ自動デプロイされています。

[記法デモを見る](features/index.md){ .md-button .md-button--primary }
[リポジトリを見る](https://github.com/sskyh0208/zensical-demo){ .md-button }

## このサイトで確認できること

<div class="grid cards" markdown>

-   :material-alert-circle-outline:{ .lg .middle } __Admonition__

    ---

    note / tip / warning など 12 種類の注意書きブロックと折りたたみ表示。

    [:octicons-arrow-right-24: Admonition](features/admonitions.md)

-   :material-code-braces:{ .lg .middle } __コードブロック__

    ---

    シンタックスハイライト、行番号、行ハイライト、コードアノテーション。

    [:octicons-arrow-right-24: コードブロック](features/code-blocks.md)

-   :material-tab:{ .lg .middle } __コンテンツタブ__

    ---

    言語別のコード例などをタブで切り替え。同一ラベルのタブはサイト全体で連動。

    [:octicons-arrow-right-24: コンテンツタブ](features/content-tabs.md)

-   :material-graph-outline:{ .lg .middle } __図と数式__

    ---

    Mermaid によるフローチャート・シーケンス図と、MathJax による数式表示。

    [:octicons-arrow-right-24: 図と数式](features/diagrams.md)

-   :material-format-font:{ .lg .middle } __テキスト装飾と要素__

    ---

    ハイライト、キーボードキー、脚注、タスクリスト、テーブル、アイコンなど。

    [:octicons-arrow-right-24: テキスト装飾と要素](features/formatting.md)

-   :material-rocket-launch-outline:{ .lg .middle } __自動デプロイ__

    ---

    `main` への push で `zensical build` が走り、GitHub Pages に公開されます。

    [:octicons-arrow-right-24: ワークフローを見る](https://github.com/sskyh0208/zensical-demo/blob/main/.github/workflows/docs.yml)

</div>

## このサイト自体の構成

``` text
.
├─ .devcontainer/           # zensical 入りの開発コンテナ
├─ .github/workflows/
│  └─ docs.yml              # push で build → GitHub Pages へデプロイ
├─ docs/                    # このサイトのソース（Markdown）
└─ zensical.toml            # サイト設定
```
