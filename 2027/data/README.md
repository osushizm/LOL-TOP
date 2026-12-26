# 2027 データ契約

正式運用は新年度方針承認後。UTF-8 CSV、ヘッダー順を維持。空欄=未取得、0=観測されたゼロ。文字列のカンマ・改行はCSV引用。時刻は取得できたときJST ISO 8601 (+09:00)、OP.GG createdAt等の意味はtime_basisに明記。経過秒は整数。パッチが分からない場合は空欄。Riot IDと外部識別キーを混ぜない。

## matches.csv：1試合・1管理アカウントにつき1行
- record_id：例 m27-0001、一意。riot_match_idは判明時。source_match_keyにOP.GGの安定固有キーまたは正規化済み個別試合URL（追跡クエリ除く）。source_urlで根拠を保存。
- 同定：Riot ID+account_id優先、次にsource_match_key+account_id。異なる提供元では日時・KDA・モード・チャンピオン・対面も照合。疑わしければ保留し同じ行を補完する。
- identity_status：verified / pending。verifiedはRiot ID＋対象の確認、または安定した試合識別リンク＋アカウント・JST日時・モード・ロール・チャンピオン・KDA・結果の照合ができた場合。期間境界が不明なら保留。
- scope：core / reference / pending。core=2027年標準SR対人（Solo/Duo、Flex、Normal）のヴィエゴJG、verifiedのみ正式対象。別ロール・他チャンピオン・Swiftplay・Bot・練習はreference（ドリルは別CSV）。対人戦か実ロール不明ならpending。旧2026の保留3件は新年度に移さない。
- 結果 win/loss/remake等。リメイクはreference。modeはranked_solo_duo / ranked_flex / normal / swiftplay / bot / other。remakeと未完了は正式対象外。
- 終了時・10分CSは別列。CS/分は duration_sec>0 のCS÷分から算出し、レビューに有効なnを明記。KPは百分率（例 52.5）、HPも%で統一。
- 取得できる統計だけ補完する。その他のオブジェクト・場面はdecisions.csvへ。本人の報告とAIの仮説を混ぜない。

## decisions.csv：判断場面
- decision_id：例 d27-0001。一意。record_idはmatches.csvの行に対応、ドリルの場合はdrills.csvのdrill_idでも可。追加時に参照先が存在することを確認。
- skill_id：A〜F（TRAINING.md）、時刻は試合経過秒。何が起きたか、選択時に見えた情報、選択、代替案、理由、結果、機会費用、根拠を分ける。
- evidence_type：replay / timeline / self_report / scoreboard / drill_observation / none。自己報告は原文の要旨と明示。scoreboardのみでは判断の採点をしない。none・不足はNA。
- grade：0 / 1 / 2 / NA。明確な証拠をscore_reasonに書く。同一状況を複数AIがレビューした場合は行を増やして件数を水増しせず、異論はレビューまたはdiscussionsに追記し、更新時に根拠を残す。

## drills.csv：プラクティス（対人試合の件数とは別）
- drill_id：例 p27-0001。mode practice_tool / bot 等。skill_idと条件（ルート、サイド、ルーン装備、パッチ、スマイト等）を記録。
- completion：completed / interrupted。終了秒・残HP等は確認分のみ。何が改善したかと次課題を記録。比較は同条件の完走どうし。

## rank_snapshots.csv：アカウント・ランクキュー別の変化
- observed_at_jst：閲覧時点。source_updated_at_jst：サイト表示の更新時刻。未取得は空欄。ランクは事実として確認できる場合のみ記録。変化なしだけなら行を増やさない。
- 2027値を未取得のまま埋めない。期間・キュー・アカウント別に比較する。

## 更新・検証
既存IDと全旧CSVを照合し重複防止、同じ試合の補完は既存行。訂正はレビュー/議論に日付・担当・根拠を残す。2026記録は既存 data/ にある。週次/10戦/月次レビューには対象期間、比較条件、n（有効件数）、未評価数、反復したミス、次課題を示す。CSVに私的チャットや認証情報を転載しない。
