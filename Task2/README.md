# 浮標守候（Float Watch）

釣魚版心理動作警覺測驗（Psychomotor Vigilance Test, PVT）。看到紅白浮標**開始下沉**就按一次空白鍵揚竿。畫面同步顯示反應計時、本輪判定與五種結果的累計次數。

## 試玩與正式測驗

1. 下載 [原始碼壓縮檔](float-watch-source.zip)，解壓後以桌面瀏覽器開啟 `float-watch.html`。也可以在 [單檔原始碼](float-watch.html) 頁面下載原始檔。圖像、動畫、樣式與計分均內嵌，開啟後可離線遊玩。
2. 首次選「20 秒試玩」熟悉訊號。正式測驗選 **3、4 或 5 分鐘**，按「開始釣魚」。每次按下空白鍵後放開，再等下一次咬鉤。
3. 每輪獨立抽取 1–3 秒等待時間。約 195 毫秒的揚竿回饋與下一輪等待同步進行。到時停止發出新刺激，已開始下沉的最後一輪可完成。
4. 結束時查看「釣魚日誌」，按「下載逐筆資料（CSV）」保存本場資料。提前結束或視窗失去焦點會結束本場，僅保留已結算試次。正式錄影請完整跑滿所選時長。

## 反應計時與五種結果

反應時間（Reaction Time, RT）以毫秒（ms）記錄。起點是瀏覽器在繪製浮標首次下移的畫格中取樣的時間，終點是處理首次空白鍵按下事件的時間，兩者都使用 `performance.now()`。畫面顯示整數毫秒，分類與運算使用原始精度。螢幕呈現與鍵盤輸入延遲未經硬體校正。

| 畫面結果 | 判定 | 匯出的 outcome 與 RT |
|---|---|---|
| 搶按 | 本輪咬鉤前按鍵，提前結束該輪 | `early`，記按鍵時間，RT 留空 |
| 咬鉤後過早 | 0 ≤ RT < 100 ms | `anticipation`，保留 RT |
| 正常 | 100 ≤ RT < 500 ms | `catch`，保留 RT |
| 慢反應 | 500 ≤ RT < 3000 ms | `slow`，保留 RT |
| 逾時 | 咬鉤後 3000 ms 內未收到按鍵 | `timeout`，RT 留空 |

逐筆欄位依序為試次序號、開始等待時間、抽取的等待長度、下沉起點、按鍵時間、RT 與結果。時間戳以該頁面的瀏覽器時鐘為基準。缺少按鍵的試次不填入虛構 RT。

## 七項指標的計算

取正常與慢反應的實測 RT，各自換算成速度 `v = 1000 / RT`（每秒，s⁻¹）。令 N 為這組速度筆數。搶按、咬鉤後過早與逾時均排除於速度分布之外。

| 指標 | 本版公式 |
|---|---|
| 1. 平均反應速度（Mean Reciprocal RT） | 全部 N 筆 v 的算術平均 |
| 2. 排除疏失後的平均速度（Mean Reciprocal RT without Lapses） | 僅正常反應的 v 平均值 |
| 3. 速度百分位距（10th–90th Percentile Range） | v 由小到大排序，取 P90 − P10。百分位在零起算位置 (N−1) × p 線性內插 |
| 4. 過早反應率（False Response Rate） | 100% ×（搶按＋咬鉤後過早）／已呈現且結算的咬鉤數。分母等於全部已結算試次扣除搶按，連續搶按可能使比率超過 100% |
| 5. 注意力疏失（Lapses） | 慢反應次數＋逾時次數；畫面分列兩項 |
| 6. 最快 10% 平均速度（Fastest 10% Reciprocal RT） | 最大 k 筆 v 的平均 |
| 7. 最慢 10% 平均速度（Slowest 10% Reciprocal RT） | 最小 k 筆 v 的平均 |

N > 0 時，k = max(1, round(N × 0.1))。平均值或百分位無資料、比率分母為零時，顯示「—」。若與 [Task 1](../Task1/analysis/PVT_results.md) 比較，應先統一逾時處理方式。

## Design rationale

Float Watch is a short vigilance game for students using a desktop computer between study sessions. Players watch a fishing float and press the space bar as soon as it starts to sink. Fishing gives the quiet intervals a purpose: waiting is part of the activity, and a brief rod lift acknowledges each response. Each new interval starts immediately, so the animation fits inside the next wait.

Cognitive load guided two choices. First, the float stays in one location, which reduces the need to search the lake for a target. Second, every bite calls for the same key, so players can prepare one movement and devote their attention to detecting the first downward motion. The randomly sampled delay preserves uncertainty about when the bite will occur. The reaction timer starts in the frame that draws this motion and stops when the browser handles the first space bar press. The fishing animation follows the response.

The fishing journal shows all seven vigilance measures after a session. It distinguishes slow catches from bites that received no response, and the downloadable trial record preserves this distinction for analysis. Players can try the controls in a short practice round before taking a full session. Whether the fishing setting improves engagement remains a question for participant testing.

## 240 秒模式實測結果

[下載 106 筆原始紀錄](data/float-watch-240s-trials.csv) · [查看五類核對與七項指標](analysis/float-watch-240s-results.md)

本次共 103 次實際咬鉤，另有 3 次咬鉤前搶按。101 次正常回應、1 次咬鉤後過早、1 次慢反應、0 次逾時。102 筆符合速度計算條件的回應，其平均反應速度為 3.8096 s⁻¹。

## 示範影片

[觀看《浮標守候》真人示範影片（Google Drive，MP4）](https://drive.google.com/file/d/1kQ-WSeHJtrKlGdUa0pIQnqTo89FLH794/view?usp=sharing)
