# World model 能幫 amr-g7-plus-thor 加的功能

2026-12-09 決定：AMR 目前不需要 world model 功能；走產品方向，Nav2 保留，先做資料收集（F0／階段 1）。本表留作日後有學習式元件時的參考。

整合同資料夾五份筆記，對照 [amr-g7-plus-thor](https://github.com/chenyuting3077/amr-g7-plus-thor)（2026-12-09 的 main，a03814e）的現況，列出 world model 能新增的功能與先後順序。

- 縮寫：**VWM** [visual-world-models.md](visual-world-models.md)、**NAV** [world-models-for-amr-navigation.md](world-models-for-amr-navigation.md)、**DRV** [driving-world-models-for-planning.md](driving-world-models-for-planning.md)、**TST** [tesla-autonomy-stack.md](tesla-autonomy-stack.md)、**TWM** [tesla-world-model.md](tesla-world-model.md)。
- 本檔的功能設計與排序都是**推測**；事實引用各筆記，筆記裡再追到一手來源。
- Tesla 的 world model 說法已用瀏覽器核對 X 原文與 YouTube 轉錄稿（2026-12-09，TWM 第 0 節）；但都是 Tesla 自己的宣稱，沒有公開指標，可信度仍低於附實驗的開源論文。

## 1. 出發點

### 1.1 Tesla 路線的四塊，對到這台車

| Tesla | 這台車現有的 | 缺的 |
|---|---|---|
| Data engine：觸發器、影子模式、自動標註（TST 5） | 搖桿接管有 `navigation_gate` 的 epoch；scene graph 有 keyframe 錄製與離線重播評估（`replay_keyframes.py`、`evaluate.py`）；Isaac Sim apt_0 有 GT；`drive_loop.py` 自動繞路線 | 觸發時自動存前後數秒的 bag，並把它當訓練與評估資料的流程 |
| 端到端策略（TST 4） | Nav2 + NDT + nvblox，規劃全是傳統方法 | 學習式導航策略（目前沒有） |
| 神經世界模擬器：閉環評估、失敗重現、RL（TWM 5）；同一模型也生成 Optimus 室內行走、可用直走／左轉／右轉控制（TWM 7.2） | Isaac Sim（傳統模擬器，場景要自己建） | 能從實車 bag 出發的模擬 |
| 純視覺 | 最多 4 台 RealSense + 前後 LiDAR | 不建議走純視覺（TST 11.4、DRV 6）：LiDAR 留作安全層與深度真值 |

### 1.2 硬限制

- **規劃速度**：world model 規劃在 Orin 上最快約 1–2 s 一次（NAV：ReL-NWM 1.49 s、LiteNWM 平均 2.2 s），進不了 MPPI 的控制迴圈；只能放在約 1 Hz 的高層或非即時的位置。
- **Thor 上沒有任何一手實測**（NAV 8、VWM 10）。Cosmos 3 Edge 4B 的 README 標示可跑 Thor，但沒給延遲（VWM）。
- **Thor 已經很滿**：vLLM（Qwen3.6 35B）、C-RADIOv4、nvblox 同時在跑，剩多少 GPU 與記憶體沒量過。
- **資料量**：數台車與 Tesla 車隊差四到五個數量級（TST 11），只能微調開源權重，不能從頭訓練。
- **授權**：NWM 是 CC BY-NC（不可商用）；RAE-NWM 是 MIT；Cosmos 3 是 OpenMDW-1.1（VWM 9、NAV 8）。

## 2. 功能清單

「放哪跑」：**Thor** 是車上即時，**工作站** 是離線 GPU 機器。

| # | 功能 | 使用者看得到的效果 | 對應 Tesla | 候選模型 | 放哪跑 | 風險 |
|---|---|---|---|---|---|---|
| F0 | 觸發式資料回收 | 接管、卡住、導航失敗時自動存前後數秒的 bag，網頁上可瀏覽與標記 | 觸發器（TST 5.1） | 不需要 world model | Thor | 低 |
| F1 | 失敗重播與參數回歸測試 | 改了 Nav2 參數或換模型，先拿失敗 bag 在 world model 裡跑反事實，篩掉變差的版本 | 神經世界模擬器的閉環評估、歷史資料驗證（TWM 5） | RAE-NWM、NWM 用自家 bag 微調；Cosmos 3 | 工作站 | 中：要先證明模擬和實車結果相關 |
| F2 | 聰明的 recovery | 卡住時想像幾個脫困方向，挑一個最可能走得通的，不再只是原地轉或後退 | — | RAE-NWM + CEM、NoMaD 當候選產生器（NAV 7） | Thor（約 1–2 s 可接受） | 低：失敗還有原本的 recovery 當備援 |
| F3 | 路線預覽 | 7860 網頁顯示「照這條路走，接下來會看到什麼」的預測畫面 | FSD Reality View（TWM 7.4，[瀏覽器核對]） | NWM 系列、Cosmos 3 | Thor 或工作站 | 低：不在控制迴圈裡 |
| F4 | 照片目標導航 | 「去這張照片的地方」：目標來自 ReMEmbR 記憶的影像或 scene graph 的物體截圖，不需要 map 座標 | — | NWM 系列（影像目標是它本來的任務，NAV 2） | Thor，約 1 Hz 出路點，Nav2 執行 | 中：走道長得像時容易認錯 |
| F5 | 影子模式比對 | 學習式策略在背景跟 Nav2 平行跑，兩者判斷不一致就觸發 F0 存檔 | 影子模式（TST 5.1） | NoMaD、RAE-NWM | Thor | 低：不接控制，只吃 GPU |
| F6 | 感知訓練資料 | 把 Isaac Sim 的畫面轉得更像真實；自動標註同一空間多趟經過的資料 | 模擬資料與多趟重建自動標註（TST 5.2） | Cosmos Transfer2.5、Cosmos 3（VWM） | 工作站 | 低 |
| F7 | 變化偵測 | 用「預期會看到的畫面」和實際畫面比對，抓物體搬走或不見（#112 目前 9 次只抓到 1 次；amr-g7-plus-thor #112，B1 run） | — | 沒有現成方法，要自己做 | Thor | 高：沒有研究支持，可能不如直接比特徵 |
| F8 | 跟人走、導覽（#32、#53） | 預測行人接下來怎麼走，提早讓路或跟上 | — | 沒有 AMR 實例；NWM 訓練資料含 SCAND 的社交場景 | Thor | 高：延遲和準度都沒有數據 |
| F9 | 訓練時的輔助任務 | 之後若有學習式策略，訓練時加「預測下一幀特徵」，推論零成本 | 訓練用 world model、部署時拿掉（TWM 13） | LAW 式做法（DRV） | 工作站訓練 | 低，但要先有 F5 的策略 |

### 2.1 各功能補充

- **F0** 不是 world model 功能，卻是其他功能的前提：F1 和 F4 要用自家 bag 微調，F5 要有觸發後的出口。可用的觸發訊號：
  - `NavigationGate.manual()`：auto 被搖桿接管
  - Nav2 的 recovery 或 abort
  - `navigation_control` 的失敗請求
  - scene graph 的 gone 或 revive 事件

  錄製內容要讓影像、`/wheel_odom`、`/cmd_vel_nav`、TF 的時間對齊誤差小於一個控制週期（TWM 13 可借用第 2 項）。
- **F1** 是 Tesla 神經模擬器最核心的用途（TWM 5 第 1–2 項），也是 Isaac Sim 補不了的：Isaac 要先建場景，F1 直接從實車失敗的那一刻開始。Tesla 的 world model 與策略分開訓練，world model 可用策略拿不到的特權資訊（TWM 4）；對到這台車，world model 訓練時可以多吃 LiDAR 與 nvblox，策略只用相機，兩者才不會犯同一種錯（推測）。上線前要做「可信度門檻」：拿 20 組以上真實試驗和 world model 的預測算相關性（TWM 13 搬不動 3），不夠高就只拿來找問題，不拿來決定能不能上線。
- **F2** 是 NAV 第 5 節建議的低風險整合點（recovery 節點）。recovery 本來就不要求即時，Thor 上 1–2 s 可接受。
- **F3** 是最容易做成 demo 的一項；模型輸出就算有幻覺，也只影響畫面，不影響行為。
- **F4** 跟現有的「開過去」（`standoff.py` 用 scene graph 的 map 座標）重疊。只有在 map 座標不可靠，或目標根本不在地圖上時才有額外價值。
- **F7、F8** 列出來是因為對到 open issue，但兩份導航筆記都沒找到支撐它們的研究，優先序最低。

## 3. 建議順序

| 階段 | 做什麼 | 完成條件 |
|---|---|---|
| 0. 量底 | Thor 在 vLLM、C-RADIO、nvblox 都開著時，量剩餘 GPU 記憶體與使用率；再跑 RAE-NWM 與 Cosmos 3 Edge 4B 的單次推論延遲 | 知道能不能在車上跑，以及能跑多大的模型 |
| 1. 收資料 | F0 觸發式回收；`drive_loop.py` 在實驗室或辦公室固定路線重複跑 | 累積數小時、帶動作標註的自家 bag |
| 2. 離線 | 用自家 bag 微調 RAE-NWM；離線量 ATE/RPE（NAV 7）；F1 的可信度門檻 | 在自家場地預測得比 NoMaD 準，且模擬和實車結果相關 |
| 3. 上車（非關鍵位置） | F2 recovery、F3 預覽、F5 影子模式 | 實機卡住次數下降；影子模式能回收不一致的片段 |
| 4. 延伸 | F4 照片目標、F6 感知資料、F9 輔助訓練 | 依前幾階段的數字決定 |

階段 0 的數字決定 F2、F3、F5 能不能留在 Thor；不行就只做工作站上的 F1、F6。

## 4. 待確認

- Tesla world model 的說法已核對原文（TWM）；Musk 的雷達、Dojo 貼文仍未找到原文（TST 12），本檔沒有用到。
- Thor 的實際延遲與剩餘資源：階段 0 量完前，所有「放 Thor」的判斷都是推測。
- F7、F8 沒有研究支持，要做之前得先另外調查。
