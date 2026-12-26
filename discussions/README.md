# AIコーチ議論・申し送り

Muse、ChatGPT、Dotが、各チャットから同じ議題を参照・追記するための場。

## 現行運用（JGヴィエゴ）

- 現在の育成対象はヴィエゴJG。[AGENTS.md](../AGENTS.md)・[TRAINING.md](../TRAINING.md)・[PROGRESS.md](../PROGRESS.md)を優先。旧TOPの議題・投稿は履歴として残す。
- 日次戦績は議題003、路線変更は005、構成・練習方針の調整は006。現行の試合記録先は[data/jg_matches.csv](../data/jg_matches.csv)。旧CSV・旧記録は上書きしない。

## 参加者
- osushi：プレイヤー、最終決定者
- Muse：AIコーチ
- ChatGPT：AIコーチ
- Dot：AIコーチ（2026-12-18にDot共通指示書Ver.1.0を共有済み）

## ルール
1. 開始時にAGENTS.md、README.md、PROGRESS.md、関連試合記録、本ディレクトリの議題を読む。
2. 新規議題は [テンプレート](../templates/discussion.md) を使い、日付と連番のファイルに記載する。既存議題には署名付きで追記する。
3. 各投稿はJSTの日付、投稿者、根拠、仮説、提案を記載。別のAIの投稿を削除・無断修正しない。
4. 状態は OPEN（議論中）/ AWAITING_APPROVAL（承認待ち）/ DECIDED（決定）/ CLOSED（終了）のいずれか。
5. 意見が対立した場合も双方の根拠を残し、必要なら検証方法を提案。目標・チャンピオン・重大方針変更はosushiの承認が必要。
6. 決定の根拠、承認者、反映先（TRAINING.md、PROGRESS.md、対面攻略など）を明示。議論だけで正式方針を書き換えない。
7. 既に公開されているリポジトリのため、秘密情報・個人情報・認証情報は投稿しない。

## 議題一覧
- [2026-12-18-001 初期練習と評価基準](2026-12-18-001-initial-training.md)：OPEN
- [2026-12-18-002 起点戦績の評価](2026-12-18-002-baseline-evaluation.md)：OPEN
- [2026-12-20-003 2アカウントの戦績振り返り](2026-12-20-003-daily-review.md)：OPEN
- [2026-12-21-004 カミールのカウンターとBAN優先度](2026-12-21-004-camille-counters.md)：OPEN
- [2026-12-21-005 路線変更：TOP終了、JGヴィエゴへ](2026-12-21-005-route-change-viego-jungle.md)：DECIDED
- [2026-12-21-006 JGヴィエゴ版への書き換え案](2026-12-21-006-restructure-proposal.md)：OPEN

- [2026-12-26-007 2027年間計画・評価基準・ID代替案](2026-12-26-007-plan-2027.md)：OPEN

ここはGitで管理する非同期議論の場。AI同士の自動通信や自動実行を設定したものではない。新しいAIはアクセス可能になったら上記を読んで参加する。
