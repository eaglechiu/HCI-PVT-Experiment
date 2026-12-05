# Task 1 PVT Results

## Scope and assumptions

此分析僅使用對話中貼出的列號 2–74，共 73 列。欄位名稱與 response type 意義是根據數值變化推定，尚未由 PsyToolkit 官方欄位說明確認。

本文件為了重現先前對話中的七項指標，採用以下計算規則：

1. 原始反應時間（Reaction Time, RT）以毫秒為單位。
2. RT = 0 ms 的 type 2 記錄視為過早反應（false response），不計算反應速度。
3. RT = 30,000 ms 的 type 3 記錄暫時視為一次 timeout / lapse，並納入「含 lapse」的倒數 RT 計算。
4. Lapse 門檻為 RT ≥ 500 ms。
5. 排除 lapse 的有效 RT 範圍為 100 ≤ RT < 500 ms。
6. 最快與最慢 10% 以 72 筆非零 RT 的 10% 四捨五入為 7 筆。
7. 第 10 與第 90 百分位數使用 Excel `PERCENTILE.INC` 的線性內插規則。

> [!CAUTION]
> 若 30,000 ms 只是「沒有反應」的 timeout 代碼，而不是實測 RT，則不應納入倒數 RT、百分位距或最慢 10% 指標。下列數值會因此改變，故目前只能視為條件式重算。

## Data audit

| Item | 73-row data | Feedback screenshot |
|---|---:|---:|
| Total rows / trials | 73 | 74 |
| Normal responses | 71 | 未顯示 |
| Too slow / timeout | 1 可辨識 | 2 |
| Too early / false response | 1 | 1 |
| Mean normal RT | 236.4225 ms | 237 ms（correct trials） |

## Seven PVT measures

倒數反應時間（Reciprocal Reaction Time）定義為：

```text
Reciprocal RT = 1000 / RT_ms   (unit: s^-1)
```

| No. | Measure | 73-row result | Interpretation |
|---:|---|---:|---|
| 1 | Mean Reciprocal RT | **4.2786 s⁻¹** | 納入 30,000 ms timeout 的 72 筆非零 RT |
| 2 | Mean Reciprocal RT without Lapses | **4.3384 s⁻¹** | 使用 71 筆 100–499 ms RT |
| 3 | 10th–90th Percentile Range of Reciprocal RT | **1.5164 s⁻¹** | P90 = 5.1154；P10 = 3.5989 |
| 4 | False Response Rate | **1.3889%** | 1 / 72；分母依先前對話採 73 列扣除 1 筆過早反應 |
| 5 | Lapses | **1（1.3889%）** | 1 筆 RT ≥ 500 ms；比例為 1 / 72 |
| 6 | Fastest 10% Reciprocal RT | **5.4444 s⁻¹** | 72 筆非零 RT 中最快 7 筆的平均倒數 |
| 7 | Slowest 10% Reciprocal RT | **2.6416 s⁻¹** | 72 筆非零 RT 中最慢 7 筆的平均倒數，含 30,000 ms timeout |

## Excel setup

將 [`pvt_raw_data.csv`](../data/pvt_raw_data.csv) 的十欄放在 `A1:J74`，資料從第 2 列開始。此處使用：

- `B`：推定 response type
- `F`：reaction time in milliseconds
- `K`：含 lapse 的 reciprocal RT
- `L`：排除 lapse 的 reciprocal RT

在 `K2` 輸入並向下填滿到 `K74`：

```excel
=IF(AND(F2>=100,F2>0),1000/F2,"")
```

在 `L2` 輸入並向下填滿到 `L74`：

```excel
=IF(AND(F2>=100,F2<500),1000/F2,"")
```

### Metric formulas

| Measure | Excel formula |
|---|---|
| Mean Reciprocal RT | `=AVERAGE(K2:K74)` |
| Mean Reciprocal RT without Lapses | `=AVERAGE(L2:L74)` |
| 10th–90th Percentile Range | `=PERCENTILE.INC(K2:K74,0.9)-PERCENTILE.INC(K2:K74,0.1)` |
| False Response Count | `=COUNTIF(B2:B74,2)` |
| False Response Rate | `=COUNTIF(B2:B74,2)/(ROWS(B2:B74)-COUNTIF(B2:B74,2))` |
| Lapses Count | `=COUNTIF(F2:F74,">=500")` |
| Lapses Rate | `=COUNTIF(F2:F74,">=500")/COUNTIF(F2:F74,">=100")` |
| Fastest 10% Reciprocal RT | `=AVERAGE(LARGE(K2:K74,SEQUENCE(ROUND(COUNT(K2:K74)*10%,0))))` |
| Slowest 10% Reciprocal RT | `=AVERAGE(SMALL(K2:K74,SEQUENCE(ROUND(COUNT(K2:K74)*10%,0))))` |

將 rate 儲存格設為百分比格式。`SEQUENCE` 公式需要支援動態陣列的新版 Excel。

## Interpretation

71 筆一般反應集中在 163–423 ms，平均為 236.4225 ms，顯示已取得部分的正常反應相對穩定。含 lapse 與排除 lapse 的平均倒數 RT 相差 0.0598 s⁻¹；在目前規則下，單一 30,000 ms timeout 對整體平均速度的影響有限，但會明顯拉低最慢 10% 的平均倒數。

這些數值只能描述目前可重算的 73 列。由於缺少一列，而且截圖另顯示第二次 too slow，不能據此推論完整 74-trial session 的七項指標，也不能單憑一次 session 判定疲勞或注意力障礙。

## Items to confirm before submission

- 取得完整 74-trial PsyToolkit 原始匯出檔。
- 取得十欄官方欄名與 response type 代碼表。
- 確認 30,000 ms 是否為 timeout 代碼，以及課程是否要求將 timeout 納入 reciprocal RT。
- 確認 false response rate 與 lapse rate 的指定分母。
- 確認最快／最慢 10% 的取整規則。
