# HCI PVT Experiment

本儲存庫整理 HCI Assignment 3 的心理動作警覺測驗（Psychomotor Vigilance Task, PVT）資料。Task 1 保存現有實驗證據、73 列可重算資料、七項指標與 Excel 公式；Task 2 提供可離線試玩的釣魚警覺遊戲《浮標守候》。

> [!IMPORTANT]
> 結果截圖顯示 **74 trials、平均正確反應時間 237 ms、too slow 2、too early 1**，但目前可取得的貼文資料只有列號 2–74，共 **73 列**，其中可辨識 1 筆 30,000 ms timeout 與 1 筆 0 ms 過早反應。兩者不是同一完整資料集，不能用 73 列重算值冒充 74-trial 完整結果。

## Repository contents

```text
.
├─ README.md
├─ Task1/
│  ├─ README.md
│  ├─ analysis/
│  │  └─ PVT_results.md
│  ├─ data/
│  │  ├─ pvt_raw_data.txt
│  │  └─ pvt_raw_data.csv
│  └─ images/
│     ├─ pvt-experiment.webp
│     └─ pvt-feedback.webp
└─ Task2/
   ├─ README.md
   ├─ float-watch.html
   └─ float-watch-source.zip
```

## Task 1 evidence

### Experiment screen

![PVT experiment screen](Task1/images/pvt-experiment.webp)

### Feedback screen

![PVT feedback screen](Task1/images/pvt-feedback.webp)

詳細資料、計算假設與待確認項目請見 [Task 1 README](Task1/README.md) 與 [PVT results](Task1/analysis/PVT_results.md)。

## Task 2

下載並解壓 [《浮標守候》原始碼套件](Task2/float-watch-source.zip)，用桌面瀏覽器開啟 `float-watch.html`。操作方式、計分、英文設計理由與示範影片進度見 [Task 2 說明](Task2/README.md)。
