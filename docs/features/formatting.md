---
title: テキスト装飾と要素
description: マーク・キー表示・脚注・タスクリスト・テーブル・アイコンなどのデモ
icon: lucide/type
---

# テキスト装飾と要素

インライン装飾から脚注・テーブルまで、文章中で使える細かい要素をまとめて紹介します。

## インライン装飾

| 書き方 | 結果 |
| :----- | :--- |
| `==マーク==` | ==マーク== |
| `^^挿入^^` | ^^挿入^^ |
| `~~削除~~` | ~~削除~~ |
| `H~2~O` | H~2~O |
| `A^T^A` | A^T^A |
| `++ctrl+alt+del++` | ++ctrl+alt+del++ |

SmartSymbols も有効です: `(c)` は (c) に、`-->` は --> に、`1/2` は 1/2 に変換されます。

## 脚注

脚注はこのように書きます[^1]。`content.footnote.tooltips` を有効にしているので、番号にマウスを乗せるとツールチップで本文が読めます[^2]。

[^1]: 1 行の脚注です。
[^2]:
    複数行の脚注は次の行から 4 スペースインデントで書きます。

    段落を分けることもできます。

## リスト

### タスクリスト

- [x] devcontainer を作成する
- [x] サンプルドキュメントを書く
- [x] GitHub Actions で自動デプロイする
- [ ] コンテンツを充実させる

### 定義リスト

`zensical serve`
:   ローカルプレビュー用のサーバを起動します。ソースの変更で自動リロードされます。

`zensical build --strict`
:   静的サイトを生成し、リンク切れなどの警告があればエラー終了します。

## テーブル

`:` の位置で列の寄せ方向を指定できます。

| コマンド | 説明 | 実行タイミング |
| :------- | :--- | -------------: |
| `zensical new` | プロジェクト作成 | 初回のみ |
| `zensical serve` | プレビュー | 執筆中 |
| `zensical build` | サイト生成 | 公開前・CI |

## アイコンと絵文字

ショートコードでアイコン（1 万種以上）と絵文字を挿入できます。

- `:sparkles:` → :sparkles:
- `:fontawesome-brands-github:` → :fontawesome-brands-github:
- `:material-check-circle:` → :material-check-circle:
- `:lucide-rocket:` → :lucide-rocket:
- ツールチップ付き: :material-information-outline:{ title="attr_list でツールチップを付けられます" }（マウスを乗せてみてください）

## ボタン

リンクに `{ .md-button }` を付けるとボタンになります。

[標準ボタン](index.md){ .md-button }
[プライマリボタン](index.md){ .md-button .md-button--primary }
[アイコン入り :fontawesome-solid-paper-plane:](index.md){ .md-button }

## ツールチップ

リンクの title 属性がリッチなツールチップとして表示されます: [マウスを乗せてみてください](https://zensical.org "Zensical 公式サイトへのリンクです")
