# dataset-ascendance-of-a-bookworm

日本語 | [English](README.en.md)

[相関図ビューアー](https://github.com/izanmaacv/relationship-visualizer) 用の人物相関データです。原作ライトノベル『本好きの下剋上 〜司書になるためには手段を選んでいられません〜』（Ascendance of a Bookworm）の第一部〜第五部を対象とし、人物119人、グループ47件、人物間の関係178件、グループ間の関係15件を収録しています。時間軸は全6時点で、それぞれの範囲を読み終えた時点の状態を表示します。

## 見る・使う

1. このリポジトリの [`dist/dataset.json`](dist/dataset.json) を手元に保存します。
2. [相関図ビューアー](https://relationship-visualizer.izanma-acv.workers.dev/) を開きます。
3. 左上の作品名 → 「手元の dataset.json を開く」の順に選び、保存したファイルを開きます。

このデータは「主要人物のみ」で開きます。「人物」セレクターから脇役も表示できます（アプリ 1.7.0 以降）。
人物によっては、死亡・退場などを機に指定時点から脇役となり、主要人物のみの表示から外れます。

## バージョン

| 項目 | 値 |
|---|---|
| データ形式（`schema_version`） | `1.4` |
| 対応するアプリ | `1.8.0` 以降 |
| 同梱ツール（`tools/dataset.mjs`） | `1.8.0` |
| 確認 | `node tools/dataset.mjs version` |

## 権利とライセンス

- 非公式のファン制作データです。作品名、登場人物、世界設定の権利は、香月美夜氏・TOブックスをはじめとする各権利者に帰属します。本プロジェクトは権利者とは無関係です。
- 独自に整理したデータと執筆した文章には [CC0 1.0](LICENSE) を適用します。原作の権利には適用されません。
- `tools/` は CC0 の対象外です。同梱ツールと Zod は [MIT License](tools/THIRD_PARTY_LICENSES.txt) です。

## ファイル

| 場所 | 内容 |
|---|---|
| `meta.json` | 作品名、時間軸、配置の設定 |
| `characters/` | 人物。1人1ファイル |
| `groups/` | 家族、組織、領地など。1グループ1ファイル |
| `dist/dataset.json` | アプリが読み込む生成ファイル。手で編集しない |
| `tools/dataset.mjs` | 検査と統合のツール。生成ファイルなので手で編集しない |

書き方はアプリ側の [DATA_SCHEMA.md](https://github.com/izanmaacv/relationship-visualizer/blob/main/DATA_SCHEMA.md) を参照してください。

## 直し方

Node.js 24 を使います。追加のインストールは不要です。

```sh
node tools/dataset.mjs validate .
node tools/dataset.mjs build .
```

データを直したら `build` を実行し、生成した `dist/dataset.json` も一緒にコミットします。

## このデータの決まり

- **表示の時点:** 第一部〜第四部は各部に1時点、第五部は第XI巻を境に「第五部 女神の化身 I〜X」（`p5`）と「第五部 女神の化身 XI〜XII」（`p5_2`）に分けます。ネタバレを防ぐため、第五部のラベルには出来事の名前を入れず、巻の範囲だけで区別します。
- **改名:** マインとローゼマインは同じ人物IDで扱い、第三部から `states` で表示名を変え、以前の名前を `aliases` に入れます。
- **親子:** `child_of` の `kind` で実の親子（`biological`）と養親子（`adoptive`）などを区別します。
- **血縁以外の親子:** 継親・養親・育ての親も `child_of` の `kind` で記録します。例：フェルディナンドの継母、エグランティーヌとレティーツィアの養父、ローゼマインの表向きの実母。
- **ネタバレ防止:** `appear_at` で登場、`reveal_at` で事実の判明を制御します。人物の状態、関係、所属は時点ごとに記録します。

## 出典

- [TOブックス公式サイト](https://www.tobooks.jp/booklove/)／[J-Novel Club](https://j-novel.club/series/ascendance-of-a-bookworm)：作品・刊行情報
- [香月美夜による原作ウェブ版](https://ncode.syosetu.com/n4830bu/)：人物や所属の参考。ネタバレの区切りはウェブ版の話数ではなく、書籍版の巻に従います。
- [Ascendance of a Bookworm Wiki (Fandom)](https://ascendance-of-a-bookworm.fandom.com/wiki/Ascendance_of_a_Bookworm)：補足資料。人物別の参照先は `external_links` に記載しています。
- [Wikipedia「本好きの下剋上」](https://ja.wikipedia.org/wiki/本好きの下剋上)：作品の概要

外部リンク先には全編のネタバレが含まれることがあります。

| 内容 | このデータでの扱い |
|---|---|
| カルステッド・エルヴィーラとローゼマイン | 洗礼上の父母として `foster` で記録し、正式な養子縁組（`adoptive`）とは区別 |
| フェルディナンドの出自 | アーデルベルト、セラディーナ、イルムヒルデとの関係を、それぞれの判明時点から記録 |
