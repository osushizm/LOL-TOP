# 2027 LoL習熟度向上プロジェクト（osushi）

2026-12-18にTOPから始まった育成計画を、2027年は**根拠のある判断・反復改善・再現性**を中心に再構築する。現行のヴィエゴJGを主軸とし、習得した技能を他ロール・チャンピオンにも転用できるようにする。新たな主ロール・チャンピオンへの変更は本人承認が必要。

2027版は2026-12-26 JSTにosushiが承認し、[PR #1](https://github.com/osushizm/LOL-TOP/pull/1)をmainへマージ済み。2027-01-01 JST以降に適用。2026年の記録はすべて保持。

## 管理アカウント（JP）

| ID | 用途 | Riot ID | 戦績 |
|---|---|---|---|
| main | メイン | 時すでにお寿司#sushi | [OP.GG](https://op.gg/lol/summoners/jp/時すでにお寿司-sushi) |
| practice | 練習 | ネタとシャリfeat醤油#sushi | [OP.GG](https://op.gg/ja/lol/summoners/jp/ネタとシャリfeat醤油-sushi) |

アカウント・モード別のランク・LP・勝率を混ぜない。

## まず読む

- [AGENTS.md](AGENTS.md)：AI共通指示書 Ver.3.0
- [ROADMAP-2027.md](ROADMAP-2027.md)：年間計画とランク目標案
- [TRAINING.md](TRAINING.md)：技能ゲートと練習
- [TODO.md](TODO.md)：最優先タスク
- [PROGRESS.md](PROGRESS.md)：現在地、次回課題
- [プロジェクト設定に貼る共通プロンプト](2027/PROJECT_PROMPT.md)
- [2026振り返り・設計根拠](archive/2026/RETROSPECTIVE.md)
- [旧資料一覧](archive/2026/README.md)

## 運用

1. 練習前にテーマを一つ決定。
2. 対人戦は結果を取得し、初回判断等の一場面を記録（本人の報告は一言で可）。
3. AIは事実・所感・仮説を区別して評価、次回課題を最大2つ提示。
4. 習熟度ゲートで進み、10試合ごと／必要に応じ週次・月次で再評価。

| 記録 | 用途 |
|---|---|
| [2027/data/](2027/data/README.md) | 試合・判断場面・反復ドリル・ランク観測（2027専用） |
| [2027/templates/](2027/templates/README.md) | 少ない負担で記録するための報告・レビュー |
| [2027/reviews/](2027/reviews/README.md) | 週次・10戦・月次レビュー |
| [2027/research/](2027/research/README.md) | 現行パッチの研究・対面攻略 |
| [discussions/](discussions/README.md) | Muse・ChatGPT・Dotの署名付き非同期討議 |
| [archive/2026/](archive/2026/README.md) | 2026年TOP及びJGの資料索引・根拠 |
| [CHANGELOG.md](CHANGELOG.md) | 変更履歴 |

2026のデータ・攻略は移動・削除せず既存パスを維持し、2027データと混在させない。全体の育成方針はAGENTS.mdが正式な情報源。リポジトリ名は過去の連携URLを守るため維持する。
