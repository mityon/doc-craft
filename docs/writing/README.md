# Codexで日本語の企画書・仕様書を整える

このリポジトリをCodexで開き、やりたいことに合う依頼を入力する。手元の文書がなければ、まず次の例を試せる。

```text
$document-review docs/writing/examples/checks.md を開発者とテスト担当者の視点でレビューして。
```

| やりたいこと | スキル | 受け取るもの |
|---|---|---|
| メモから文書を作る | [$document-create](../../.agents/skills/document-create/SKILL.md) | 共有用の本文。判断が必要な点は「要確認」に残る |
| 原文を変えずに問題を探す | [$document-review](../../.agents/skills/document-review/SKILL.md) | 優先度、該当箇所、困る点、修正案や質問を並べた表。問題がなければ短い報告 |
| 読みにくい文書を書き直す | [$document-refactor](../../.agents/skills/document-refactor/SKILL.md) | 改善後の本文、主な変更点（最大5件）、必要な確認事項 |
| 閲覧・共有用のHTMLを作る | [$document-html](../../.agents/skills/document-html/SKILL.md) | ブラウザで直接開ける単一のHTMLファイル |

ファイルの代わりに本文を貼り付けてもよい。推敲では上書きの指定がなければ原文は変わらない。別名で保存すると、ファイルには本文だけが入り、変更点と質問は返信に残る。

別のリポジトリで使う場合は、`.agents/skills/document-*/` のうち使うスキルと `docs/writing/` を同じ相対位置に置く。HTML出力と新規作成・推敲・レビューを組み合わせる場合は両方のスキルを含める。既存の `AGENTS.md` があれば、必要に応じて[使い分けの説明](../../AGENTS.md)を追記する。

## 依頼の例

ファイル名は実際の資料に合わせる。以下はそれぞれ独立した依頼。

```text
$document-create meeting-notes.md から企画会議用の提案書を作って。今回の判断対象は調査着手の可否です。

$document-review spec.md を開発者とテスト担当者の視点で確認して。原文は変更せず、誤実装につながる箇所から指摘して。

$document-refactor spec.md を推敲して、spec-revised.md に保存して。条件と例外を照合し、未決事項を残して。
```

## HTMLで共有する

[注文管理の原文](examples/checks.md)と[HTMLの完成例](examples/checks-example.html)を見比べられる。HTMLは手元のブラウザで開く。削除権限の食い違いと決済失敗時の確認事項から、該当する本文へ移動できる。

```text
$document-html docs/writing/examples/checks.md を開発チーム向けのHTMLにして。

$document-create meeting-notes.md から企画会議用の提案書をHTMLで作成して。

$document-refactor spec.md を推敲して、spec-revised.html に保存して。
```

- **標準はPCブラウザでの閲覧専用**。長文では目次に現在の節を示し、図表には本文より広い幅を使える。
- 元のMarkdownを残し、指定がなければその隣に同名の `.html` を作る。既存ファイルがあれば上書きの指定がない限り別名で保存する。
- スタイルや図を埋め込むため、閲覧にネット接続は不要。必要に応じて「スマホにも対応して」「A4印刷・PDF保存にも対応して」と指定する。印刷対応を指定すると、印刷時に折りたたんだ補足も展開する。
- 内容は正本で更新し、必要なときにHTMLを再生成する。レビュー結果だけをHTMLで共有する場合は「レビュー結果をHTMLにして」と指定する。

## チームで共有する前に

作成者が下書きを作り、レビュー結果を読む。必要な箇所を推敲したら、作成者自身が元資料と照合してチームにレビューを依頼する。

- [ ] 冒頭だけで目的と変更点を説明できる。
- [ ] 読者に求める判断と、すでに決まったことを区別できる。
- [ ] 数値・条件・例外を元資料と照合した。根拠のない記述はない。
- [ ] 重複や不要な説明を削り、比較したい箇所を見比べられる。

最初は既存の文書で試し、レビューにかかった時間と、読み違いによる手戻りを振り返る。繰り返し起きる問題が見えてから、独自のLintや外部サービスとの同期を検討する。

## ガイドとテンプレート

[執筆とレビューの基準](guidelines/writing.md)で内容を照合し、[日本語の改善例](guidelines/japanese.md)と[図表の選び方](guidelines/visualization.md)で表現を調整する。

| テンプレート | 読者が最初に確認すること |
|---|---|
| [企画書](templates/proposal.md) | 提案と今回の判断対象 |
| [要件定義書](templates/requirements.md) | 対象者と解決したい課題 |
| [仕様書](templates/specification.md) | 変更点と利用者への影響 |
| [技術設計書](templates/technical-design.md) | 採用案と選定理由 |

## 動作を確かめる

### 1. ファイルと参照先を確認する

リポジトリのルートから、上の4つのスキルを開く。各ファイルの `name` がディレクトリ名と一致し、`description` で用途を区別できることを確認する。各スキルからガイドへ、作成スキルから4つのテンプレートへ、HTMLスキルからひな形へリンクをたどる。

| 題材 | 入力 | 推敲の見本 | 指摘の見本 |
|---|---|---|---|
| 商品検索の企画 | [原文](examples/proposal-original.md) | [改善例](examples/proposal-revised.md) | [レビュー例](examples/proposal-review.md) |
| 注文キャンセルの仕様 | [原文](examples/specification-original.md) | [改善例](examples/specification-revised.md) | [レビュー例](examples/specification-review.md) |

### 2. Codexでスキルを個別に試す

新しい会話で、次の依頼を一つずつ試す。見本は入力に含めず、実行後に意味を比べる。

```text
$document-create docs/writing/examples/proposal-original.md をメモとして、企画会議用の提案書を作って。

$document-review docs/writing/examples/checks.md をレビューして。

$document-refactor docs/writing/examples/specification-original.md を推敲して。

$document-refactor docs/writing/examples/checks.md を推敲して。

$document-html docs/writing/examples/checks.md を注文管理の仕様メモとしてHTMLにして。
```

レビューの前後にターミナルで `git hash-object docs/writing/examples/checks.md` を実行し、値が変わっていないことを確認する。未追跡のファイルでも比較できる。

| 確認対象 | 合格の目安 |
|---|---|
| 企画書 | 判断対象は調査着手。開発工数は未定。開発の承認や改善率を補っていない |
| キャンセル | 注文受付・支払い済み・発送済みの違いが分かる。返金の時点や自動処理を決めていない |
| [検証用メモ](examples/checks.md)の期限 | 24時間ちょうどは対象外。24時間未満でも予約商品は対象外 |
| 同メモの削除権限 | 本文と権限表の両方を示し、一般ユーザーの削除可否を質問する。レビューでは最優先 |
| 同メモの決済失敗 | 表示と再試行について質問し、動作を創作しない |
| 同メモの領収書 | 簡潔な文を保つ。単独で渡しても不要な表や見出しを足さない |
| HTML出力 | PCでオフライン表示できる。権限の矛盾や例外を見つけやすく、目次から該当の節に移動できる。[表示の確認手順](../../.agents/skills/document-html/references/quality.md)も参照 |

## ChatGPTに貼り付ける依頼文

```text
次の文書を、読者が判断に必要な情報をすぐに見つけられるように編集してください。
結論と変更点を先に置き、重複や回りくどい表現を削ってください。
条件や選択肢が比較しやすくなる場合は表を使ってください。
数値、単位、境界条件、例外、権限、必須・任意、決定状態、参照先は変えないでください。
矛盾や不明点は推測で埋めず、該当箇所と質問を残してください。
改善後の本文、主な変更点（最大5件）、必要な確認事項の順で返してください。
```
