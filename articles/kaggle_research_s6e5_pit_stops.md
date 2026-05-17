# Kaggle Playground S6E5「Predicting F1 Pit Stops」リサーチログ

**収集日**: 2026-05-11 ｜ **コンペ**: https://www.kaggle.com/competitions/playground-series-s6e5

## 何のコンペか
- **タスク**: F1 のラップ単位データから「次の周にピットするか」を予測する二値分類
- **ターゲット**: `PitNextLap` (0/1)
- **評価指標**: ROC AUC
- **締切**: 2026-05-31 23:59 UTC
- **賞金**: Swag（記念品）
- **参加**: 1,201 チーム（収集時点）

## リサーチ手法の学び（記事ネタとして残す）
Kaggle のページは JavaScript で動的描画されるため、`WebFetch` で URL を叩いてもタイトル以上は取れない。Google にも個別ディスカッションはインデックスされない。

**結論として効いたのは Kaggle CLI 1.6.17**:
```pwsh
kaggle competitions list -s "playground-series-s6e5" --csv     # 基本情報・締切・賞金・チーム数
kaggle competitions files playground-series-s6e5 --csv         # データセットファイル一覧
kaggle competitions leaderboard playground-series-s6e5 --show  # 上位スコア（スコア帯から評価指標を推定可能）
kaggle kernels list --competition playground-series-s6e5 --sort-by voteCount --page-size 20 --csv
kaggle kernels pull <username>/<kernel-slug> -p <dir>          # ノートブック本文（.ipynb）取得
```

CLI で `.ipynb` を pull すれば全コード・全マークダウンセルが手に入る。ディスカッション本文は CLI でも取れないが、上位ノートの前書きセルが事実上同じ内容（合成データの性質、外部データ統合、評価指標の解釈など）を扱っていた。

**WebFetch / WebSearch は最後の手段**。Kaggle に対しては CLI を最初に当てる。

## トップ3 ノートブックから読み取った王道
1. **yekenot/ps-s6-e5-realmlp-pytabkit (80票)**: PyTabKit の `RealMLP_TD_Classifier` 単独で 0.954 帯。RaceProgress を 200 quantile bin、Race×Compound と Race×Year の相互作用を TargetEncoder で OOF 平均化。
2. **kospintr/pitstop-catb-hgbc-xgb-lgbm-realmlp-baseline (65票)**: XGB + HistGBM + LGBM + CatBoost + RealMLP の 5 モデル fold 平均。Driver_Race_Year の 3-gram カテゴリ結合、KBinsDiscretizer 512 bin + グループ別 mean/count 統計、SelectFromModel で特徴選択。
3. **flexonafft/f1-submission-blender-0-954 (59票)**: 0.95419 から上に動かす検証ノート。Rank Blend と Selective Consensus が AUC で効くと実証。

## データセット構造
| カラム | 説明 |
|---|---|
| Race / Driver / Compound (SOFT/MEDIUM/HARD/INTER/WET) | カテゴリ |
| Year / PitStop / Stint / Position | 低カーディナリティ整数（cat 扱い推奨） |
| LapNumber / RaceProgress (0-1) / TyreLife | 連続値 |
| LapTime (s) / LapTime_Delta / Cumulative_Degradation | 外れ値あり（>500 / 中央値置換が定型） |
| PitNextLap | ターゲット (0/1) |

## 上位を狙うための「次の一手」（lucabasa, yekenot, kospintr の合成）
- `EstimatedTotalLaps = LapNumber / RaceProgress` → `LapsRemaining`
- `PitWindowPressure = TyreLife × RaceProgress`
- `TyreAgeRatio = TyreLife / LapNumber`、`LapMinusTyreLife`
- Year×Race×Compound 単位の中央値ラップタイム → 差分 (`lap_time_deg`)
- Year×Race×Compound 単位のタイヤ寿命中央値 → 差分 (`tyre_life_delta`)
- Driver×Year×Race×Compound の median/min/max ラップタイム → 差分（ドライバー個別の癖を吸収）
- 外部データ `aadigupta1601/f1-strategy-dataset-pit-stop-prediction/f1_strategy_dataset_v4.csv` を fold 学習側にだけ concat（drop_duplicates 必須）

## 注意点
- **合成データなので時系列扱いしない**。VER × 2025 オランダ GP を取り出しても周回番号は連続しない（lucabasa の検証）。
- **CV-LB ギャップが小さい**ので 5-fold OOF AUC を実験指標として信頼してよい。
- **負重みブレンドは避ける**（既存メモリ feedback_kaggle_blend.md と整合）。AUC ベンチでは凸結合 + Rank Blend の組み合わせが安全。

## Notion 保管先
- 🏎️ Predicting F1 Pit Stops (S6E5): https://www.notion.so/35c5e8f10363810eb248f30a4d199905
- 📰 2026-05-11 ディスカッション＆公開コード サマリー: https://www.notion.so/35c5e8f1036381369ff4c04ef4500777
