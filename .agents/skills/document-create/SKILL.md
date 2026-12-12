---
name: document-create
description: 会議メモや要件、箇条書きから日本語の企画書・要件定義書・仕様書・技術設計書を新規作成する。読者に求める判断や、条件ごとの動作を明確にした下書きが欲しいときに使う。
---

# メモから文書を作る

リンクはこの SKILL.md を基準にたどる。[執筆とレビューの基準](../../../docs/writing/guidelines/writing.md)と[日本語の改善例](../../../docs/writing/guidelines/japanese.md)を読む。比較や分岐があれば[図表の選び方](../../../docs/writing/guidelines/visualization.md)も参照する。

1. 入力から読者、目的、読後の行動を読み取る。共有だけなら判断依頼を作らない。
2. 指定された種類、または読者の問いに合うテンプレートを一つ開く。指定の書式があればそれに合わせる。

   | 読者の問い | テンプレート |
   |---|---|
   | どの案をどこまで承認するか | [企画書](../../../docs/writing/templates/proposal.md) |
   | 誰のどんな課題をどこまで解決するか | [要件定義書](../../../docs/writing/templates/requirements.md) |
   | この条件で何が起きるか | [仕様書](../../../docs/writing/templates/specification.md) |
   | どう実装するか。なぜこの方法か | [技術設計書](../../../docs/writing/templates/technical-design.md) |

3. 事実・決定事項・提案・未決事項を分け、必要な項目だけ書く。情報不足でも確定部分から下書きし、判断に必要な質問を「要確認」に残す。
4. 共通基準で元資料と照合する。表現の問題は直し、記入ガイドや空欄を取り除く。

## 出力

そのまま共有できる本文を返す。保存先があれば本文をそこに書く。作成過程や自己レビューの記録は本文に含めない。

HTMLでの作成を求められたら、本文を確定後に [document-html](../document-html/SKILL.md) の「HTMLを組み立てる」以降に従う。
