# 日本語の文書作業

企画書・要件定義書・仕様書・技術設計書などを扱うときは、[執筆とレビューの基準](docs/writing/guidelines/writing.md)に従う。表現は[日本語の改善例](docs/writing/guidelines/japanese.md)、比較や分岐は[図表の選び方](docs/writing/guidelines/visualization.md)を参照する。

- メモや要件から新しい文書を作る場合は [$document-create](.agents/skills/document-create/SKILL.md) を使う。
- 問題点の指摘だけを求められたら [$document-review](.agents/skills/document-review/SKILL.md) を使い、原文を変更しない。
- 既存の文書を書き直す場合は [$document-refactor](.agents/skills/document-refactor/SKILL.md) を使う。保存先・上書き・HTML出力の指定がなければ改善案を返信する。
- 文書のHTML出力には [$document-html](.agents/skills/document-html/SKILL.md) を使う。作成や推敲も依頼されたら、本文を整えてからHTMLにする。標準はPC専用。モバイル対応は明示された場合だけ追加する。HTMLを入力としてレビューするだけなら、HTMLファイルは作らない。

依頼例と検証手順は[文書作業の手引き](docs/writing/README.md)にある。
