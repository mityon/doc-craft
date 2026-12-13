# 印刷・PDF保存への対応

印刷やブラウザからのPDF保存を依頼されたときだけ使う。用紙の指定がなければA4を使う。PDFファイル自体の作成は、成果物として求められた場合に行う。

## 印刷用のスタイル

ひな形のコピーの `style` 末尾に追加する。表にスクロール用の枠を付けた場合は印刷時に解除し、列幅や折り返しを用紙に合わせる。

```css
@page { size: A4; margin: 17mm; }
@media print {
  body { font-size: 10.5pt; line-height: 1.6; }
  main, main.with-toc { display: block; width: auto; margin: 0; }
  nav { display: none; }
  h1 { font-size: 19pt; padding-top: 10pt; }
  h2 { font-size: 14pt; margin-top: 12pt; }
  h3, .lead { font-size: 12pt; }
  h1, h2, h3, caption, summary, .keep-with-next { break-after: avoid; }
  figure, tr, .note, .decision, .keep-together { break-inside: avoid; }
  thead { display: table-header-group; }
  table, figure, details { margin-block: 8pt; }
  th, td { padding: 6pt; }
  summary { list-style: none; }
  .pair { gap: 1rem; }
}
```

- 短い手順は `<ol class="keep-together">` でまとめる。対になる条件、判定式と前提と小さな表、APIの説明と短いコード例は、見出しからまとめて `<section class="keep-together">` で囲む。
- 長い節や表はページをまたいでよい。表の直前の前提には `<p class="keep-with-next">` を使い、表には `thead` を付ける。

## 折りたたみがある場合

`body` の末尾に追加する。印刷後はもともと閉じていた項目だけを閉じる。

```html
<script>
  const collapsed = new Set();
  window.addEventListener("beforeprint", () => {
    for (const item of document.querySelectorAll("details:not([open])")) {
      collapsed.add(item);
      item.open = true;
    }
  });
  window.addEventListener("afterprint", () => {
    for (const item of collapsed) item.open = false;
    collapsed.clear();
  });
</script>
```

## 印刷プレビューでの確認

背景色なしで重要な情報と折りたたみ内の補足が読めるか、表の右端や図が切れないか確認する。前後のページを見比べ、短い手順の最後の項目、判定の前提と表、説明とコード例が分かれていないか調べる。範囲を調整したら、ほかの箇所に新たな分断や大きな空白が生じていないか再確認する。
