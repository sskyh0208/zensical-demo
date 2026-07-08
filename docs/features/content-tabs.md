---
title: コンテンツタブ
description: Zensical のコンテンツタブ（タブ切り替え）のデモ
icon: lucide/app-window
---

# コンテンツタブ

`=== "タブ名"` で任意のコンテンツをタブで切り替えられます。中身は 4 スペースでインデントします。

## 言語別のコード例

=== "Python"

    ``` python
    def greet(name: str) -> str:
        return f"Hello, {name}!"
    ```

=== "TypeScript"

    ``` typescript
    function greet(name: string): string {
        return `Hello, ${name}!`;
    }
    ```

=== "Go"

    ``` go
    func greet(name string) string {
        return fmt.Sprintf("Hello, %s!", name)
    }
    ```

## タブの連動

`content.tabs.link` を有効にしているため、**同じラベルを持つタブはサイト全体で連動**します。下のタブで「TypeScript」を選ぶと、上のタブも切り替わります。

=== "Python"

    ``` sh
    pip install zensical
    ```

=== "TypeScript"

    ``` sh
    npm install  # zensical は Python パッケージなのであくまで例です
    ```

=== "Go"

    ``` sh
    go get ...   # 同上
    ```

## コード以外のコンテンツ

タブの中にはリスト・テーブル・admonition など何でも入ります。

=== "リスト"

    - タブの中にリスト
    - もちろんネストも
        - 4 スペースずつ深くする

=== "テーブル"

    | 項目 | 値 |
    | :--- | :- |
    | フォーマット | Markdown |
    | ビルド | `zensical build` |

=== "Admonition"

    !!! tip "タブの中の admonition"

        さらに 4 スペース深くインデントすれば admonition もネストできます。
