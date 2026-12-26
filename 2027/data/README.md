# 2027 データ契約 Ver.4.0

2027-01-01 JSTから。UTF-8 CSV、ヘッダー順を保持。空欄=未取得、0=観測されたゼロ。文字列のカンマ・改行はCSV引用。日時はJST ISO 8601 (+09:00)、OP.GG createdAt等の時刻の意味はtime_basisに記載。経過秒は整数。パッチ不明は空欄。Riot IDと外部キーは別。

## matches.csv：1試合・1管理アカウントにつき1行
- record_id例 m27-0001、一意。riot_match_idは判明時。source_match_keyにOP.GGの安定固有キーまたは正規化済み個別試合URL（追跡クエリ除く）。source_urlに根拠。
- 同定はRiot ID+account_id優先、次にsource_match_key+account_id。異なる提供元では日時・KDA・モード・チャンピオン・対面も照合。疑わしければ保留、同じ行を補完。
- identity_status：verified / pending。verifiedはRiot IDと対象条件の確認、または安定試合識別リンク＋アカウント・JST日時・モード・実ロール・チャンピオン・KDA・結果の照合ができた場合。期間境界不明は保留。
- account_id：main / practice / unknown。role：mid / jungle / top / adc / support / unknown（実際の担当）。キュー希望は [ROLE_POLICY](../ROLE_POLICY.md) の方針であり実ロールに代入しない。opponentは確認済みの担当ロール対面（MID/TOPは原則レーン対面、JGは敵JG）、不明を空欄。
- scope：core / reference / pending。coreはverified・年内標準SR対人（Solo/Duo・Flex・Normal）完了win/lossで、main mid/jungle または practice jungle/topの組合せ。チャンピオンは限定しない。想定外ロール・Swiftplay・Bot・リメイク等はreference、ロール/同定/期間が不明ならpending。ドリルは別CSV。
- 4区分ごとに正式試合数・勝敗・CS/分・判断などを別集計する。championで層別し、別パッチ・モード・アカウント・ロールの数値を安易に比較しない。全体合計を記載する場合も内訳を示し、ロールの個別習熟と混同しない。チャンピオンの重点採用有無は試合のcore判定に影響しない。
- 結果 win/loss/remake等。mode：ranked_solo_duo / ranked_flex / normal / swiftplay / bot / other。リメイク・未完了はcore外。
- 10分CSと終了CS別、CS/分はduration_sec>0のCS÷分、加重集計は総CS÷総時間。KPは百分率（例52.5）。対面値を引くには双方の同じ時点の値が必要。取得不能は空欄。
- 2026年の旧試合・保留3件は2027へ移さない。

## decisions.csv：判断1場面
- decision_id例 d27-0001、一意。record_idはmatches.csvのrecord_id、またはdrills.csvのdrill_id。親レコードからアカウント・実ロール・パッチ・チャンピオンを取得。
- skill_idはTRAINING.mdのA〜F、主テーマのみ。時刻は試合経過秒。見えていた情報、選択、代替、理由、結果、機会費用を分離。
- evidence_type：replay / timeline / self_report / scoreboard / drill_observation / none。自己報告と映像は区別。scoreboard単独で判断採点しない。noneや証拠不足はNA。
- grade：0 / 1 / 2 / NA。score_reasonに根拠。同一場面を複数AIがレビューしても二重カウントせず、異論は議論に署名付き追記。判断評価は同定条件と別。

## drills.csv：練習（正式対人戦とは別）
- drill_id例 p27-0001、mode practice_tool / bot等。role=mid/jungle/top（実際の練習）、champion、skill_id、drill_type=clear / cs / combo / other。
- clear：同条件（開始側・ルート・ルーン・初期装備・リーシュ等）、camps_cleared、end_sec、hp_end_pct、smite_usage。完走のみを比較。
- cs：同条件（スキル使用、敵有無・装備等）、cs_5m / cs_10m / cs_15mの実測値。未計測は空欄。JG固有列は空欄で可。CS練習と対人CSを混ぜない。
- combo/other：条件・測定結果をnotesに記録。completion completed/interrupted。パッチ・比較条件、記録根拠を保存。
- role/drill_type/CS列はVer.4.0でヘッダーに追加。変更時に既存データ行なしを確認。

## rank_snapshots.csv：アカウント・キュー単位
- observed_at_jst=閲覧時点、source_updated_at_jst=サイト表示の更新時刻（未取得は空欄）。rank・LP・勝敗はアカウント/queue全体、ロール別LPではない。
- 変化なしだけなら行を増やさない。2027未取得の値を埋めない。モード・ランク制度・期間を区別。

## 更新・検証
最新HEADを確認、旧CSVも横断照合して重複防止。新規データも推測で埋めない。訂正根拠をレビュー/議論に残す。各区分10戦・週次・月次では評価可能なn、NA、反復ミス・次課題を明記。秘密・私的チャットの転載不可。