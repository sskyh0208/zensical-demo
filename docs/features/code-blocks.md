---
title: コードブロック
description: Zensical のコードブロック機能（ハイライト・行番号・アノテーション）のデモ
icon: lucide/code
---

# コードブロック

Pygments によるシンタックスハイライトに加え、タイトル・行番号・行ハイライト・アノテーションなどを指定できます。右上のコピーボタン（`content.code.copy`）と行選択ボタン（`content.code.select`）も有効です。

## タイトル・行番号・行ハイライト

```` markdown
``` python title="bubble_sort.py" linenums="1" hl_lines="2 3"
````

のようにフェンスに引数を付けます。

``` python title="bubble_sort.py" linenums="1" hl_lines="2 3"
def bubble_sort(items):
    for i in range(len(items)):
        for j in range(len(items) - 1 - i):
            if items[j] > items[j + 1]:
                items[j], items[j + 1] = items[j + 1], items[j]
    return items
```

## コードアノテーション

コメント位置に `# (1)!` を置き、コードブロック直後の番号付きリストが本文になります。番号のアイコンをクリックしてみてください。

``` toml title="zensical.toml"
[project.theme]
features = [
    "content.code.annotate", # (1)!
    "content.code.copy",     # (2)!
]
```

1.  アノテーションの本文には **Markdown が何でも**書けます。リンクも [アイコン](formatting.md) も :sparkles: も。
2.  このボタンでコードをクリップボードにコピーできます。

## インラインコードのハイライト

shebang 記法 `` `#!python range(10)` `` でインラインコードもハイライトできます: `#!python [x**2 for x in range(10)]`

## 各言語のハイライト例

``` rust title="main.rs"
fn main() {
    let greeting = String::from("Hello, Zensical!");
    println!("{greeting}");
}
```

``` sql title="query.sql"
SELECT id, title, published_at
FROM articles
WHERE published_at >= '2026-01-01'
ORDER BY published_at DESC
LIMIT 10;
```
