# 🧪 mock — Personal App Ideas Lab

tatsumi の **個人で考えた WEB サービス・アプリのアイデア集** と、対応する **HTML モック** を集約したリポジトリです。

> 🌐 **公開ページ**: <https://tatsumicro2.github.io/mock/>

---

## このリポは何？

- 友人と一緒に作るかもしれない / いつか作る / 作りたかった、Web サービス・アプリのアイデアを置く場所
- 各アイデアに **HTML モック**（ビジュアルプロトタイプ）が付いているものは、ブラウザで動作確認できる
- 個人の人生 vault は別リポ（private）、アイデアだけここに集約・公開

## クイック統計

- アイデア: **191 本** + 課題リサーチ 140+
- モック HTML: **31 本**
- 13 ジャンル + 5 つの特別深掘り

---

## 構成

```
mock/
├── index.html          GitHub Pages トップ（ビジュアル一覧）
├── README.md           このファイル
├── ideas/              アイデアの Markdown 群
│   ├── README.md       アイデア総合インデックス
│   ├── 00-宝探し散歩-評価.md
│   ├── 01-観光-旅行.md
│   ├── ...
│   └── 33-地図-Zenly後継-2026.md
└── mocks/              HTML モック 31 本
    ├── README.md
    ├── SC-sub-cleaner.html
    ├── map-3nin.html
    └── ...
```

---

## アイデア一覧（13 ジャンル）

| # | ファイル | ジャンル | 本数 |
|---|---|---|---|
| 01 | [01-観光-旅行](ideas/01-観光-旅行.md) | 観光 × 旅行 | 10 |
| 02 | [02-語学学習](ideas/02-語学学習.md) | 語学学習 | 10 |
| 03 | [03-開発者ツール](ideas/03-開発者ツール.md) | IT / 開発者向け | 15 |
| 04 | [04-情報配信-ニュースレター](ideas/04-情報配信-ニュースレター.md) | 情報アグリゲーション | 10 |
| 05 | [05-AIラッパー](ideas/05-AIラッパー.md) | AI ラッパー / 垂直 AI | 10 |
| 06 | [06-個人生産性](ideas/06-個人生産性.md) | 個人生産性 | 10 |
| 07 | [07-趣味-ホビー](ideas/07-趣味-ホビー.md) | 趣味 × ホビー | 10 |
| 08 | [08-クリエイティブ](ideas/08-クリエイティブ.md) | コンテンツ / クリエイティブ | 10 |
| 09 | [09-コミュニティ-マッチング](ideas/09-コミュニティ-マッチング.md) | コミュニティ / 軽マッチング | 10 |
| 10 | [10-可視化-マイクロアプリ](ideas/10-可視化-マイクロアプリ.md) | データ可視化 / マイクロアプリ | 5 |
| 11 | [11-地図サービス](ideas/11-地図サービス.md) | 地図サービス | 40 |
| 12 | [12-歩く-散歩](ideas/12-歩く-散歩.md) | 歩く・散歩 | 20 |
| 13 | [13-投資-金融](ideas/13-投資-金融.md) | 投資・金融 | 1 |

## 特別深掘り

- [00-宝探し散歩-評価](ideas/00-宝探し散歩-評価.md) — 学習理論ベースの報酬設計
- [30-人々の課題-pain-points-2026](ideas/30-人々の課題-pain-points-2026.md) — 課題リサーチ 80+
- [31-Z世代α世代-サービス不満-2026](ideas/31-Z世代α世代-サービス不満-2026.md) — サービス不満リサーチ 60+
- [32-pain派生アイデア10-2026](ideas/32-pain派生アイデア10-2026.md) — pain 派生 10 本（モック付き）
- [33-地図-Zenly後継-2026](ideas/33-地図-Zenly後継-2026.md) — Zenly 後継 18 本（モック付き）

---

## モック HTML（31 本）

**ブラウザで直接確認**: <https://tatsumicro2.github.io/mock/mocks/>

### 32-pain 派生（10 本）
| Service | Theme | Mock |
|---|---|---|
| Sub Cleaner | サブスク棚卸し × 解約直結 | [open](mocks/SC-sub-cleaner.html) |
| Yomimori | 既読を出すか選べるメッセンジャー | [open](mocks/YM-yomimori.html) |
| 改悪トラッカー | サービス改悪を毎日検知 | [open](mocks/KT-kaikaku-tracker.html) |
| シニアモード | 4 タイル簡易モード | [open](mocks/SM-senior-mode.html) |
| Compass | 補助金リアルタイムアラート | [open](mocks/CG-compass-grant.html) |
| OYABO | 親子交渉スクリーンタイム | [open](mocks/OY-oyabo.html) |
| Calm Timeline | アルゴリズムなしテキスト SNS | [open](mocks/CT-calm-timeline.html) |
| Etsuji | エシカル度比較 EC | [open](mocks/ET-etsuji.html) |
| Tegami | 月 3 通の手紙サブスク | [open](mocks/TG-tegami-ai.html) |
| Honne Match | 業者ゼロのマッチング | [open](mocks/HM-honne-match.html) |

### 33-Zenly 後継（18 本）
| Service | Theme | Mock |
|---|---|---|
| 3-nin | 3 人プラン（親密 SNS） | [open](mocks/map-3nin.html) |
| Machiawase | 待ち合わせ限定共有 | [open](mocks/map-machiawase.html) |
| Iru / Inai | いる / いない | [open](mocks/map-iruinai.html) |
| Zone Meet | 半径偶然出会い | [open](mocks/map-zonemeet.html) |
| SOS Auto Share | 災害時自動オン | [open](mocks/map-sos.html) |
| Routine | ルーティン共有 | [open](mocks/map-routine.html) |
| Parental Light | 通学路だけ自動共有 | [open](mocks/map-parental.html) |
| Couple Map | カップル思い出マップ | [open](mocks/map-couple.html) |
| Jikka Map | 実家・故郷マップ | [open](mocks/map-jikka.html) |
| Alumni Map | 同窓会マップ | [open](mocks/map-alumni.html) |
| Trip Co-Planner | 旅行 共同プランナー | [open](mocks/map-trip.html) |
| Day Trace | 1 日の足跡を 1 枚絵に | [open](mocks/map-daytrace.html) |
| Urban Explorer | 都市探検家ランキング | [open](mocks/map-explorer.html) |
| Time Capsule | 過去の街にメッセージ | [open](mocks/map-capsule.html) |
| MicroEvent | 半径 500m イベント | [open](mocks/map-microevent.html) |
| Hashtag Walk | #朝散歩 で繋がる | [open](mocks/map-hashtag.html) |
| Travel Stats | 月次移動可視化 | [open](mocks/map-stats.html) |
| Kazoku Pulse | 実家のパルス | [open](mocks/map-pulse.html) |

### 11-地図 深掘り（3 本）
| Service | Theme | Mock |
|---|---|---|
| OMOTE JAPAN | 外国人視点マップ | [open](mocks/32-omote-japan.html) |
| Sanpo Quest | 地図パズル散歩 | [open](mocks/37-sanpo-quest.html) |
| MINE | 自分の足跡マップ | [open](mocks/38-mine-footprint.html) |

---

## 開発前提

すべて以下の条件で絞り込み:
- 友人と 2 人 × 非同期開発
- 短スプリントで MVP
- 収益化しやすい
- 機密情報保持リスク低い
- 資格・規制制約なし
- 大手と正面衝突しない

## 評価フレーム（8 項目）

各アイデアを以下で評価し、**6 つ以上 yes** が最低ライン:
- [ ] 自分たちが継続的に使うか？
- [ ] MVP 2 週間で可能？
- [ ] 競合は弱い / いない？
- [ ] 初期ユーザー 3 人すぐ見つかる？
- [ ] 収益化ルートが見える？
- [ ] 機密情報保持リスクなし？
- [ ] 資格 / 規制の制約なし？
- [ ] 大手が本気で来ない？

## 新規追加のやり方

1. 該当ジャンルの `ideas/NN-*.md` を開いて追記
2. 深掘りしたい 1 本は `ideas/00-<名前>-評価.md` で別ファイル化
3. モック欲しい 1 本は `mocks/<slug>.html` を追加
4. このファイルの対応表に行を追加
5. `index.html` の JS データ配列に追加（自動表示される）

## ライセンス

アイデア・モックコード共に CC0（自由利用可）。商用化・派生も歓迎。
