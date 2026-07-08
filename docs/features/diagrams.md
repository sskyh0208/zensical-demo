---
title: 図と数式
description: Mermaid による作図と MathJax による数式表示のデモ
icon: lucide/chart-network
---

# 図と数式

Mermaid 記法の図はテーマのフォント・配色に自動追従し、ライト／ダークモードの両方に対応します。ページ右上のトグルで切り替えて確認してみてください。

## フローチャート

``` mermaid
graph LR
  A[執筆] --> B{zensical build --strict};
  B -->|警告あり| C[リンク切れを修正];
  C --> B;
  B -->|OK| D[push];
  D --> E[GitHub Pages に公開];
```

## シーケンス図

``` mermaid
sequenceDiagram
  autonumber
  actor Dev as 執筆者
  participant GH as GitHub
  participant GA as GitHub Actions
  participant Pages as GitHub Pages

  Dev->>GH: git push
  GH->>GA: workflow 起動
  GA->>GA: zensical build --clean
  GA->>Pages: サイトをデプロイ
  Pages-->>Dev: 公開 URL で閲覧
```

## 状態遷移図

``` mermaid
stateDiagram-v2
  [*] --> Draft
  Draft --> Review: プルリクエスト
  Review --> Draft: 修正依頼
  Review --> Published: マージ
  Published --> [*]
```

## 数式（MathJax）

`pymdownx.arithmatex` 拡張により LaTeX 記法の数式を書けます。ブロック数式は `$$ ... $$` で囲みます。

$$
\cos x=\sum_{k=0}^{\infty}\frac{(-1)^k}{(2k)!}x^{2k}
$$

インライン数式は `\(f(x)\)` の形式です: 関数 \(f(x) = x^2 + 1\) を区間 \([0, 1]\) で積分すると \(\frac{4}{3}\) になります。

!!! info "MathJax の読み込みについて"

    このデモでは MathJax をこのページだけで `script` タグにより読み込んでいます。数式を多用するサイトでは `extra_javascript` で全ページに読み込む方法が公式ドキュメントで案内されています。

<script id="MathJax-script" src="https://unpkg.com/mathjax@3/es5/tex-mml-chtml.js"></script>
<script>
  window.MathJax = {
    tex: {
      inlineMath: [["\\(", "\\)"]],
      displayMath: [["\\[", "\\]"]],
      processEscapes: true,
      processEnvironments: true
    },
    options: {
      ignoreHtmlClass: ".*|",
      processHtmlClass: "arithmatex"
    }
  };

  document$.subscribe(() => {
    MathJax.startup.output.clearCache()
    MathJax.typesetClear()
    MathJax.texReset()
    MathJax.typesetPromise()
  })
</script>
