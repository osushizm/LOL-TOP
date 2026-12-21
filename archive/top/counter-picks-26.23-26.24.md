# TOP 後出し候補メモ（パッチ26.23・26.24）

取得日：2026-12-21 JST／作成：ChatGPT

旧TOPプロジェクトの参考資料。現行のJGヴィエゴ育成方針・進捗・チャンピオンプールには変更を加えない。

## 集計方法

- 対象：全地域、エメラルド以上、TOP対TOP、ランクソロ・デュオ。対象敵チャンピオンは [OP.GGの26.24 TOP使用率](https://op.gg/lol/champions?position=top&tier=emerald_plus) 上位24体。
- 対面データはLoLalytics（表記16.23/16.24）。同じサイトの敵TOP側の勝率を100%から引いた候補側勝率を使用。個々のプレイヤーのランクで集計するLoLalyticsの方式上、両プレイヤーが必ずエメラルド以上という意味ではなく、候補本人を起点に集計した勝率と一致するとは限らない。
- 各500戦以上、総計3,000戦以上、両パッチの候補側勝率50%超。試合数で加重平均し、取得確認できた候補から最高の1体を選ぶ。公開勝率は丸め済みなので加重値も概算。ピック順不問、試合全体勝率であってレーン勝率ではない。異なるサイトの対面母数は合算しない。
- ウェブ取得結果はスナップショットであり、ページによって取得時点が異なる。Sionの26.24は直接表示の旧パッチを除外し、検索インデックスに表示された26.24同条件の抜粋を照合。Yoneの26.24では一覧に見えなかったKled/Cassiopeiaについて同条件の検索抜粋を確認。条件該当なしは今回の確認範囲を指し、カウンターが存在しない意味ではない。

| 敵TOP | 使用率26.24 | 候補 | 26.23勝率 / 戦数 | 26.24勝率 / 戦数 | 合算勝率 / 戦数 | 対面出典 |
|---|---:|---|---:|---:|---:|---|
| Garen | 7.37% | Kayle | 52.84% / 7298 | 55.01% / 3416 | 53.5% / 10714 | [26.23](https://lolalytics.com/lol/garen/counters/?patch=16.23)・[26.24](https://lolalytics.com/lol/garen/counters/) |
| Yone | 6.99% | Fiora | 52.53% / 6647 | 52.18% / 3754 | 52.4% / 10401 | [26.23](https://lolalytics.com/lol/yone/counters/?patch=16.23)・[26.24](https://lolalytics.com/pl/lol/yone/counters/?lane=top) |
| Malphite | 6.88% | Dr. Mundo | 52.93% / 8126 | 53.54% / 4352 | 53.1% / 12478 | [26.23](https://lolalytics.com/lol/malphite/counters/?patch=16.23)・[26.24](https://lolalytics.com/lol/malphite/counters/) |
| Darius | 6.78% | 条件該当なし | — | — | — | [26.23](https://lolalytics.com/lol/darius/counters/?patch=16.23)・[26.24](https://lolalytics.com/lol/darius/counters/) |
| Jax | 6.51% | Singed | 55.51% / 2942 | 55.21% / 1496 | 55.4% / 4438 | [26.23](https://lolalytics.com/lol/jax/counters/?patch=16.23)・[26.24](https://lolalytics.com/lol/jax/counters/) |
| Aatrox | 6.51% | Singed | 52.44% / 2952 | 53.56% / 1531 | 52.8% / 4483 | [26.23](https://lolalytics.com/lol/aatrox/counters/?patch=16.23)・[26.24](https://lolalytics.com/lol/aatrox/counters/) |
| Renekton | 5.84% | Illaoi | 53.20% / 4107 | 55.17% / 2126 | 53.9% / 6233 | [26.23](https://lolalytics.com/lol/renekton/counters/?patch=16.23)・[26.24](https://lolalytics.com/lol/renekton/counters/) |
| Jayce | 5.46% | Malphite | 54.49% / 15984 | 55.24% / 8550 | 54.8% / 24534 | [26.23](https://lolalytics.com/lol/jayce/counters/?patch=16.23)・[26.24](https://lolalytics.com/lol/jayce/counters/) |
| Sett | 5.37% | Vayne | 51.39% / 2707 | 52.50% / 1461 | 51.8% / 4168 | [26.23](https://lolalytics.com/lol/sett/counters/?patch=16.23)・[26.24](https://lolalytics.com/lol/sett/counters/?vslane=top) |
| Gangplank | 5.29% | Kayle | 53.18% / 3744 | 53.14% / 1961 | 53.2% / 5705 | [26.23](https://lolalytics.com/lol/gangplank/counters/?patch=16.23)・[26.24](https://lolalytics.com/lol/gangplank/counters/) |
| Mordekaiser | 5.17% | Singed | 51.31% / 2097 | 52.88% / 1216 | 51.9% / 3313 | [26.23](https://lolalytics.com/lol/mordekaiser/counters/?patch=16.23)・[26.24](https://lolalytics.com/lol/mordekaiser/counters/) |
| Camille | 4.87% | Shen | 51.19% / 4202 | 50.34% / 1740 | 50.9% / 5942 | [26.23](https://lolalytics.com/lol/camille/counters/?patch=16.23)・[26.24](https://lolalytics.com/lol/camille/counters/) |
| Fiora | 4.61% | Warwick | 54.62% / 2131 | 51.43% / 1225 | 53.5% / 3356 | [26.23](https://lolalytics.com/lol/fiora/counters/?patch=16.23)・[26.24](https://lolalytics.com/lol/fiora/counters/) |
| Irelia | 4.39% | Malphite | 53.60% / 6870 | 54.06% / 3598 | 53.8% / 10468 | [26.23](https://lolalytics.com/lol/irelia/counters/?patch=16.23)・[26.24](https://lolalytics.com/lol/irelia/counters/) |
| Ambessa | 4.22% | Irelia | 53.31% / 4127 | 55.42% / 2187 | 54.0% / 6314 | [26.23](https://lolalytics.com/lol/ambessa/counters/?patch=16.23)・[26.24](https://lolalytics.com/lol/ambessa/counters/) |
| Volibear | 4.16% | Jax | 54.70% / 7274 | 54.75% / 4305 | 54.7% / 11579 | [26.23](https://lolalytics.com/lol/volibear/counters/?patch=16.23)・[26.24](https://lolalytics.com/lol/volibear/counters/) |
| K'Sante | 4.07% | Kayle | 59.04% / 3743 | 58.53% / 1577 | 58.9% / 5320 | [26.23](https://lolalytics.com/lol/ksante/counters/?patch=16.23)・[26.24](https://lolalytics.com/lol/ksante/counters/) |
| Gnar | 4.04% | Malphite | 54.26% / 9580 | 54.26% / 4355 | 54.3% / 13935 | [26.23](https://lolalytics.com/lol/gnar/counters/?patch=16.23)・[26.24](https://lolalytics.com/lol/gnar/counters/) |
| Zaahen | 3.84% | Teemo | 53.90% / 3278 | 51.97% / 1880 | 53.2% / 5158 | [26.23](https://lolalytics.com/lol/zaahen/counters/?patch=16.23)・[26.24](https://lolalytics.com/vi/lol/zaahen/counters/?vslane=top) |
| Teemo | 3.78% | Sion | 52.63% / 4725 | 51.74% / 2041 | 52.4% / 6766 | [26.23](https://lolalytics.com/lol/teemo/counters/?patch=16.23)・[26.24](https://lolalytics.com/lol/teemo/counters/) |
| Sion | 3.61% | Zaahen | 50.67% / 3418 | 51.92% / 1666 | 51.1% / 5084 | [26.23](https://lolalytics.com/lol/sion/counters/?patch=16.23)・[26.24](https://lolalytics.com/lol/sion/counters/?lane=top) |
| Dr. Mundo | 3.59% | Gwen | 55.06% / 4724 | 54.31% / 2180 | 54.8% / 6904 | [26.23](https://lolalytics.com/lol/drmundo/counters/?patch=16.23)・[26.24](https://lolalytics.com/lol/drmundo/counters/?vslane=top) |
| Ornn | 3.52% | 条件該当なし | — | — | — | [26.23](https://lolalytics.com/lol/ornn/counters/?patch=16.23)・[26.24](https://lolalytics.com/lol/ornn/counters/?lane=top&tier=emerald_plus) |
| Olaf | 3.45% | Kled | 51.87% / 2055 | 53.98% / 993 | 52.6% / 3048 | [26.23](https://lolalytics.com/lol/olaf/counters/?patch=16.23)・[26.24](https://lolalytics.com/lol/olaf/counters/) |
