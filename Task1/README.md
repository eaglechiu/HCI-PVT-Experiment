# Task 1 — Traditional PVT Experiment

本資料夾保存目前對話中可取得的心理動作警覺測驗（Psychomotor Vigilance Task, PVT）原始證據與可重現計算。

## Evidence files

| File | Purpose | Status |
|---|---|---|
| [`images/pvt-experiment.webp`](images/pvt-experiment.webp) | 實驗進行畫面 | 原始 WebP 位元組，僅重新命名 |
| [`images/pvt-feedback.webp`](images/pvt-feedback.webp) | 實驗結果畫面 | 原始 WebP 位元組，僅重新命名 |
| [`data/pvt_raw_data.txt`](data/pvt_raw_data.txt) | 對話中貼出的 10 欄、73 列原始轉錄 | 無欄名，保留原始數值 |
| [`data/pvt_raw_data.csv`](data/pvt_raw_data.csv) | 同一批數值的 CSV 版本 | 欄名為依數值推定，並非軟體官方欄名 |
| [`analysis/PVT_results.md`](analysis/PVT_results.md) | 七項指標、Excel 公式、分析與限制 | 僅代表 73 列可取得資料 |

## Screenshot summary

結果截圖直接顯示：

- Total trials: **74**
- Average response time in correct trials: **237 ms**
- Too slow: **2**
- Too early: **1**

這些數字是截圖可讀到的軟體摘要，不是由目前 73 列資料重新計算所得。

## Recomputable pasted data

目前文字資料涵蓋列號 2–74，共 73 列：

- Response type 1: 71 列
- Response type 2: 1 列（RT = 0 ms，推定為 too early / false response）
- Response type 3: 1 列（RT = 30,000 ms，推定為 timeout / too slow）
- 71 筆一般反應平均 RT: **236.4225 ms**
- 一般反應範圍: **163–423 ms**

## Unresolved difference

第 2–74 列的第八欄由 1 數到 73。與截圖相差一次，但僅憑列號無法定位差異發生在哪個試次。以下項目待確認：

1. 逐筆資料與截圖為何相差一次，以及對應試次的十欄原始數值。
2. 截圖中的第二次 too slow 對應哪一列。
3. 軟體顯示 237 ms 時使用的精確納入與四捨五入規則。
4. 30,000 ms 是實際反應時間，還是無反應 timeout 代碼。
5. 十欄的官方欄位名稱及 response type 代碼定義。

因此，本儲存庫保留兩套描述：

- **Screenshot-reported summary**：74 trials、237 ms、too slow 2、too early 1。
- **73-row recomputation**：只能重算目前貼出的 73 列，不代表完整 74-trial session。

在取得完整 PsyToolkit 匯出檔與欄位說明前，不應將兩套結果合併。
