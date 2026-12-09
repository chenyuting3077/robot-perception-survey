# Tesla 自駕（Autopilot / FSD）技術堆疊與 data engine 演進

查詢日期：2026-12-09。

範圍：Tesla 自駕的硬體與軟體世代、感知與規劃架構、data engine、模擬、訓練算力、專利、純視覺決策、官方承認的限制與監管事件，最後推論能否搬到數台規模的室內外 AMR。world model / 神經世界模擬器由 [tesla-world-model.md](tesla-world-model.md) 專門處理，本文只在相關處一句帶過。

## 0. 來源規則與標記

Tesla 幾乎不發論文，「一手來源」定義為：Tesla 官方網站與官方影片、Tesla 員工本人在研討會的演講、SEC 文件、Tesla 專利、FSD release notes、監管機關文件。新聞與部落格只用來找線索。

標記：

- **[SEC]**：從 sec.gov 抓原檔（8-K 附件 Update deck、10-K、10-Q），本次實際讀過文字。Update deck 的圖表是圖片，只有圖軸讀得到，曲線上的數值讀不到，文中會註明。
- **[NHTSA]**：從 static.nhtsa.gov 抓原檔 PDF 讀過。
- **[專利]**：Google Patents 頁面（標題、發明人、日期、摘要、claim 1）讀過。
- **[官網快照]**：tesla.com 直接連線回 403，改讀 Internet Archive 保存的 Tesla 官網頁面，內容為 Tesla 原文，但不是現行頁面。
- **[第三方逐字稿]**：影片本身是官方或研討會官方頻道，但文字是 YouTube 自動字幕（用 youtube-transcript-api 取得），可能有誤聽。附原始影片連結與時間點（秒數 t=）。
- **[摘錄]**：只有二手轉述（新聞、部落格、release notes 第三方鏡像），原始 X 貼文或 Tesla 頁面我沒讀到。必須核對才能引用。
- 影片時間點是 YouTube 播放位置，不是演講內部時間。
- 除了 Elluswamy 2025-10-24 長文（2026-12-09 核對，見 [tesla-world-model.md](tesla-world-model.md) 第 4 節），X（Twitter）貼文原文都沒讀到。凡是出自其他 X 貼文的說法一律是 [摘錄]。

## 1. 結論先講

- Tesla 的技術路線是「純相機 + 自家晶片 + 車隊資料迴圈」：2021 年起從 Model 3/Y 移除雷達，2022 年起移除超音波，官方理由是 Tesla Vision 的安全評等與主動安全表現持平或較好（見第 8 節）。
- 感知從單張影像的 HydraNet，演進為多相機 transformer 轉 BEV 向量空間、加時序 video module（2021），再到直接預測體素佔據的 Occupancy Network 與語言模型式的車道解碼（2022）。
- 規劃在 2021、2022 是「搜尋 + 連續最佳化」，神經網路只當啟發式與評分；FSD v12（2024 初）起官方說法是整個城市道路堆疊換成單一端到端網路，取代超過 30 萬行 C++（[摘錄]，來源為 release notes 第三方鏡像，未核對原文）。
- Data engine 的核心是影子模式 + 觸發器 + 離線大模型自動標註。2021 年的數字：1000 人以上的標註組織、2.5 百萬個片段、100 億個標籤；2022 年的數字：自動標註每天處理約 50 萬個片段（影片 [第三方逐字稿]）。
- 算力：Dojo 在 AI Day 2021、2022 大力宣傳；2025 年 8 月傳出關閉（[摘錄]），但 2026 年 Q1 的 SEC deck 仍寫「Dojo 3」繼續。GPU 叢集 Cortex 是主力，Q1 2026 deck 寫 Cortex 1 超過 10 萬、Cortex 2 超過 13 萬 H100 等效。
- 2025 年 6 月 Austin Robotaxi 上路（初期有安全員），2026 年 1 月起部分無安全員，2026 年 9 月 Cybercab 載客，Q3 2026 deck 說累計無人 Robotaxi 里程接近 200 萬英里。
- 官方文件承認的問題主要來自 NHTSA 文件：23V-085、23V-838 兩次召回，以及 PE24031 升級成 EA26002、PE25012 等調查。
- 對少量 AMR 的借鏡：影子模式、觸發器、自動標註的「概念」搬得動，端到端與純視覺要有條件，細節見第 11 節（全為推測）。

## 2. 時間軸

| 時間 | 事件 | 來源 |
|---|---|---|
| 2014 | HW1（Mobileye 方案）| 未取得一手來源，本次未驗證 |
| 2016-10-19 | 所有新出廠車輛搭 HW2：8 顆環景相機（最遠 250 m）、12 顆超音波、前向雷達、算力為前代 40 倍以上的車載電腦 | [Tesla 官網部落格快照](https://web.archive.org/web/20170112085423/https://www.tesla.com/blog/all-tesla-cars-being-produced-now-have-full-self-driving-hardware) [官網快照] |
| 2019-03/04 | FSD 電腦（HW3）自家晶片量產，Model S/X 約一個月前、Model 3 約十天前由 NVIDIA 方案切換 | [Autonomy Day](https://www.youtube.com/watch?v=Ucp0TTmvqOE&t=5658s) [第三方逐字稿] |
| 2019-04-22 | Autonomy Day | [影片，發布日 2019-04-22](https://www.youtube.com/watch?v=Ucp0TTmvqOE) |
| 2020-06-15 | Karpathy CVPR 2020 Scalability in Autonomous Driving 工作坊演講 | [影片](https://www.youtube.com/watch?v=g2R2T631x7k) [第三方逐字稿] |
| 2021-05 | Model 3/Y（北美）起不再搭雷達 | [官網快照](https://web.archive.org/web/20210525182045id_/https://www.tesla.com/support/transitioning-tesla-vision) [官網快照] |
| 2021-06 | Karpathy CVPR 2021 WAD 演講，講雷達移除背後的資料迴圈 | [影片](https://www.youtube.com/watch?v=g2R2T631x7k) 與 [WAD 2021](https://www.youtube.com/watch?v=g6bOwQdCJrc) [第三方逐字稿] |
| 2021-08-19 | AI Day 2021：HydraNet、BEV transformer、video module、搜尋式規劃、auto-labeling、模擬、D1 / Dojo | [影片](https://www.youtube.com/watch?v=j0z4FweCy4M) [第三方逐字稿] |
| 2022-09-30 | AI Day 2022：Occupancy Network、Lanes 語言、interaction search、multi-trip auto-labeling、Dojo ExaPOD 計畫 | [影片](https://www.youtube.com/watch?v=ODSJsviD_SU) [第三方逐字稿] |
| 2022-10 起 | 新出廠 Model 3/Y 移除超音波，改用 Occupancy Network | [官網快照](https://web.archive.org/web/20230109100137/https://www.tesla.com/support/transitioning-tesla-vision) [官網快照] |
| 2023-02 | 召回 23V-085（FSD Beta）| [NHTSA](https://static.nhtsa.gov/odi/rcl/2023/RCLRPT-23V085-3451.PDF) [NHTSA] |
| 2023-06-18 | Elluswamy CVPR 2023 WAD 演講「Building Foundation models for Autonomy」 | [影片](https://www.youtube.com/watch?v=6x-Xb_uT7ts) [第三方逐字稿] |
| 2023-12 | 召回 23V-838（Autosteer 駕駛監控）| [NHTSA](https://static.nhtsa.gov/odi/rcl/2023/RCLRPT-23V838-8276.PDF) [NHTSA] |
| 2024 初 | FSD v12：城市道路堆疊換成端到端網路 | release notes 鏡像 [摘錄]，見第 4 節 |
| 2024-12 | FSD v13：4.2 倍資料、5 倍訓練算力（Cortex）、AI4 原生輸入 | release notes 鏡像 [摘錄]；Q4 2024 deck [SEC] 交叉印證 |
| 2025-06 | Austin Robotaxi 上路，有安全員 | Q2 2025 deck [SEC]；10-Q Q3 2026 [SEC] |
| 2025-08 | 傳出 Dojo 關閉 | [摘錄]，見第 6 節 |
| 2025-10 | FSD v14 開始推出 | Q3 2025 deck [SEC] |
| 2025-12 / 2026-01 | Austin 開始無人車測試、部分客戶行程移除安全員 | Q4 2025 deck [SEC] |
| 2026-03-18 | NHTSA 把 PE24031 升級為 EA26002 | [NHTSA](https://static.nhtsa.gov/odi/inv/2026/INOA-EA26002-10023.pdf) [NHTSA] |
| 2026-04 | v14.3；AI5 晶片設計完成（final chip design）；Dallas、Houston 無人 Robotaxi | Q1 2026 deck [SEC] |
| 2026-06-29 | v14 lite 給 HW3 | release notes 鏡像 [摘錄]；Q2 2026 deck [SEC] 同說 |
| 2026-07 | Miami、Orlando、Tampa 無人 Robotaxi；Cybercab 投產 | Q2 2026 deck [SEC] |
| 2026-09-03 | Cybercab 在 Austin 開始載客 | Q3 2026 deck [SEC] |

SEC 文件連結（本文引用的 Update deck 皆為 8-K 的 Exhibit 99.1，CIK 1318605）：

- Q4 2024：[0001628280-25-002993](https://www.sec.gov/Archives/edgar/data/1318605/000162828025002993/exhibit991.htm)
- Q2 2025：[0001628280-25-035738](https://www.sec.gov/Archives/edgar/data/1318605/000162828025035738/exhibit991.htm)
- Q3 2025：[0001628280-25-045861](https://www.sec.gov/Archives/edgar/data/1318605/000162828025045861/exhibit991.htm)
- Q4 2025：[0001628280-26-003837](https://www.sec.gov/Archives/edgar/data/1318605/000162828026003837/exhibit991.htm)
- Q1 2026：[0001628280-26-026551](https://www.sec.gov/Archives/edgar/data/1318605/000162828026026551/exhibit991.htm)
- Q2 2026：[0001628280-26-049213](https://www.sec.gov/Archives/edgar/data/1318605/000162828026049213/exhibit991.htm)
- Q3 2026：[0001628280-26-066738](https://www.sec.gov/Archives/edgar/data/1318605/000162828026066738/exhibit9914.htm)
- 10-K FY2025：[0001628280-26-003952](https://www.sec.gov/Archives/edgar/data/1318605/000162828026003952/tsla-20251231.htm)
- 10-Q Q3 2026：[0001628280-26-066775](https://www.sec.gov/Archives/edgar/data/1318605/000162828026066775/tsla-20260930.htm)

### 2.1 硬體世代

- HW2（2016）：見上表，官方規格是 8 相機、12 超音波、前雷達。
- HW3 / FSD 電腦（2019）：Autonomy Day 的晶片介紹（[第三方逐字稿]）：每顆晶片有兩個神經網路加速器，各 36 TOPS，兩個合計 72 TOPS（[t=4957](https://www.youtube.com/watch?v=Ucp0TTmvqOE&t=4957s)）；整機兩顆晶片 144 TOPS，對比 NVIDIA 方案單顆 21 TOPS（[t=5560](https://www.youtube.com/watch?v=Ucp0TTmvqOE&t=5560s)）；功耗目標低於 100 W，實測整機約 72 W，其中約 15 W 在跑神經網路（[t=5481](https://www.youtube.com/watch?v=Ucp0TTmvqOE&t=5481s)）。
- HW4 / AI4：官方的一手來源我只拿到間接證據。Elluswamy 2026 演講說 A3、A4 系列，A4 是目前車上廣泛搭載的，每台車兩顆 SoC，互為冗餘，兩顆都正常時用來提供更高智慧（[t=490](https://www.youtube.com/watch?v=i2hB_8BeueM&t=490s)，[第三方逐字稿]）。AI4 的上市日期未取得一手來源。
- AI5 / AI6：Q4 2025 deck [SEC] 寫自家設計的 AI5、AI6 推論晶片，量產規劃分別是 2027、2028；目標 AI5 相對 AI4 效能提升 50 倍，構成是 10 倍原始算力、9 倍記憶體容量、5 倍的硬化 block quantization 與 softmax。Q1 2026 deck [SEC] 寫 4 月完成 AI5 最終晶片設計。
- HW3 的後續：Q2 2026 deck [SEC] 寫 FSD v14 lite 把 AI4 上 v14 的駕駛行為蒸餾到 AI3（相機與算力配置都是 AI3 的）。

## 3. 感知架構演進

主要來源：AI Day 2021 Karpathy 部分、AI Day 2022 Phil（Occupancy）與 John Emmons（Lanes）、Elluswamy CVPR 2023。

### 3.1 HydraNet（單張影像、多任務）

- 輸入 1280x960、12 bit、約 36 Hz；backbone 用 RegNet，BiFPN 融合多尺度，之後接各任務的 head；因為共用 backbone 加多個 head 而叫 HydraNet（[AI Day 2021 t=3236](https://www.youtube.com/watch?v=j0z4FweCy4M&t=3236s)，[第三方逐字稿]）。
- 官方給的好處（同一處）：共用特徵讓車上推論攤提成本；各任務解耦，換資料集或 head 不必重驗其他任務；可以把特徵快取到硬碟，只微調 head。
- 動機：先是單車道高速公路，後來要做 Smart Summon 與城市道路，單張影像預測不夠用。

### 3.2 從影像空間到向量空間（BEV）

- 動機（[AI Day 2021 t=3371](https://www.youtube.com/watch?v=j0z4FweCy4M&t=3371s)）：原本用 C++ 寫「occupancy tracker」把各相機的路緣偵測縫合，調參數太複雜；而且影像空間不是對的輸出空間，要投影到鳥瞰就需要每個像素都有極準的深度，被遮住的區域也預測不到；一輛車可能橫跨 8 顆相機中的 5 顆。
- 解法（[t=3607](https://www.youtube.com/watch?v=j0z4FweCy4M&t=3607s)）：用 transformer 的多頭注意力，輸出空間的每個位置是 query，影像特徵提供 key 與 value；相機標定用一層「虛擬共同相機」的 rectification 處理（[t=3708](https://www.youtube.com/watch?v=j0z4FweCy4M&t=3708s)）。
- 官方說法是單相機偵測與多相機偵測差很多（同一處之後的對照影片）。

### 3.3 時序（feature queue + video module）

- feature queue 存過去的特徵、車輛運動學與位置編碼；時間式與空間式（每行進固定距離）兩種 queue 並用（[t=3856](https://www.youtube.com/watch?v=j0z4FweCy4M&t=3856s)）。
- video module 比較過 3D 卷積、transformer、axial transformer、多種 RNN，最後說他們喜歡的是空間 RNN：隱藏狀態排成二維格網，用車輛運動學移動位置，只更新附近與可見的區域（[t=4025](https://www.youtube.com/watch?v=j0z4FweCy4M&t=4025s)）。
- 官方的效果主張：被遮擋的車輛能保持偵測；深度與速度的估計「基本上貼在雷達訊號上」（[t=4237](https://www.youtube.com/watch?v=j0z4FweCy4M&t=4237s)），這是移除雷達的依據之一。

### 3.4 Occupancy Network（AI Day 2022，約 [t=4345](https://www.youtube.com/watch?v=ODSJsviD_SU&t=4345s)）

- 輸入 8 相機影片，輸出每個 3D 位置被佔據的機率，加上語意（路緣、車、行人、路面雜物）與 occupancy flow（運動）；不分靜態動態，所以能處理任意形狀（例如彎曲的公車）。
- 架構：用 12 bit 原始光子計數影像（不經 ISP，官方說動態範圍比 8 bit 大 16 倍且降低延遲）、RegNet + FPN backbone、3D 位置 query 對影像特徵做注意力、用車輛 odometry 對齊時序、反卷積輸出固定大小體素格網；在車上每約 10 ms 跑一次（[t=4418](https://www.youtube.com/watch?v=ODSJsviD_SU&t=4418s)）。
- 也輸出可行駛面（有 3D 幾何與語意）。Phil 提到想把 NeRF 式監督納入（同一段）。
- 訓練資料：Occupancy 使用大量自動標註資料集，沒有人在迴圈中（同一段）。訓練 1.4 billion 個 frame；若有 10 萬張 GPU 約一小時，單張 GPU 要 10 萬小時（[t=4777](https://www.youtube.com/watch?v=ODSJsviD_SU&t=4777s)）。
- 後續用途：2022 年 10 月起用它取代超音波（見第 8 節，Tesla 官網快照）。Elluswamy 2023 把它稱為「foundation model 任務」之一，因為不需要特定 ontology（[CVPR 2023 t=109](https://www.youtube.com/watch?v=6x-Xb_uT7ts&t=109s)）。

### 3.5 Lanes：語言模型式解碼（AI Day 2022，約 [t=5210](https://www.youtube.com/watch?v=ODSJsviD_SU&t=5210s)）

- 動機：路口的車道拓撲複雜，要預測的是「節點是車道片段、邊是連通性」的稀疏圖，傳統做法（逐像素分割）在路口失效。
- 做法：自回歸地一個 token 一個 token 預測車道點，token 類型有 start（新車道起點）、continuation（延續）等，用樣條係數回歸精確幾何，每個預測編碼後加入「句子」，作者稱為「language of lanes」（[t=5365](https://www.youtube.com/watch?v=ODSJsviD_SU&t=5365s)）。
- Elluswamy 2023 說法：用類似 GPT 的自回歸 transformer 對車道做 tokenization，輸出圖結構，幾乎不需要後處理（[CVPR 2023 t=319](https://www.youtube.com/watch?v=6x-Xb_uT7ts&t=319s)）。

### 3.6 之後

- 2023：Elluswamy 說規劃也可視為「多一個任務」交給網路（[t=約 460](https://www.youtube.com/watch?v=6x-Xb_uT7ts&t=460s)，我只確認大意，逐字有字幕誤差風險）。
- 2026：整合成單一端到端網路（見第 4 節）。Q1 2026 deck [SEC] 寫 v14.3「enhanced the neural network vision encoder for sharper perception in low-visibility scenarios」。

## 4. 規劃演進

### 4.1 AI Day 2021：搜尋 + 連續最佳化（手寫程式 + 神經啟發式）

- 動機（[t=4381](https://www.youtube.com/watch?v=j0z4FweCy4M&t=4381s)）：動作空間非凸（有多個局部最小）且高維（10 到 15 秒的位置、速度、加速度）；離散搜尋能避開局部最小但高維時不用梯度很慢；連續最佳化相反。
- 做法：階層式。先用粗搜尋找出凸走廊，再用連續最佳化產生平滑軌跡（[t=4505](https://www.youtube.com/watch?v=j0z4FweCy4M&t=4505s)）；對場景中每個相關物件也跑一次自己的規劃器，聯合規劃。
- 神經網路的角色（[t=4860](https://www.youtube.com/watch?v=j0z4FweCy4M&t=4860s) 起）：用停車場的玩具問題示範，A* 用歐氏距離啟發式用了約 40 萬個節點、加導航路線啟發式仍約 2.2 萬個節點，神經網路給的價值函數配合 MCTS 只要 288 個節點；官方稱要用 MuZero / AlphaZero 類方法，把「神經網路的狀態與動作分佈」接進蒙地卡羅樹搜尋，成本函數可以是顯式（碰撞、舒適度）也可以來自人類接管。官方當時的描述是「正在做」，不是已量產。

### 4.2 AI Day 2022：interaction search

- 規劃器每 50 ms 要做一次決策；聯合軌跡最佳化即使大量近似也約 10 ms 等級，物件多時組合爆炸，所以用「平行的 maneuver 軌跡搜尋」（[t=4029](https://www.youtube.com/watch?v=ODSJsviD_SU&t=4029s)）。
- 種子軌跡來自傳統最佳化與「用車隊資料訓練的 network planner」；每個節點評估原本 1 到 5 ms，改用輕量可查詢網路後約 100 微秒（[t=4164](https://www.youtube.com/watch?v=ODSJsviD_SU&t=4164s)）。
- 剪枝評分：碰撞、舒適度，加兩個網路，一個用 FSD Beta 車隊的接管資料訓練（預測某動作未來幾秒內導致接管的可能性），一個用人類駕駛示範（與人類軌跡的接近程度）（[t=4218](https://www.youtube.com/watch?v=ODSJsviD_SU&t=4218s)）。
- 被遮擋處用 occupancy 的可見區域產生「ghost objects」。

### 4.3 FSD v12 起：端到端

- FSD Beta v12.2.1 release notes 原文（取自第三方鏡像 [Not a Tesla App](https://www.notateslaapp.com/software-updates/version/2023.44.30.20/release-notes)，頁面稱 Tesla 官方，我沒能直接核對 Tesla 原頁）：「upgrades the city-streets driving stack to a single end-to-end neural network trained on millions of video clips, replacing over 300k lines of explicit C++ code.」[摘錄]。
- Musk 在直播說 v11 有超過 30 萬行 C++，v12 基本沒有，只有二手轉述（InsideEVs），X 直播原文未讀到 [摘錄]。
- 2026 年 Elluswamy 演講（[影片](https://www.youtube.com/watch?v=i2hB_8BeueM)，WDFM-EAI 工作坊頻道，影片發布日 2026-07-22）[第三方逐字稿]：
  - 「一個巨大的神經網路，吃所有原始感測資料（相機影片、地圖與導航、客製 prompt、車輛運動學、音訊）直接輸出下一個動作」（[t=490](https://www.youtube.com/watch?v=i2hB_8BeueM&t=490s) 附近）。
  - 不用模組化的官方理由：很難用程式碼寫下人類想要什麼；感知、預測、規劃之間的介面有損；延遲是確定的；長尾表現好（[t=527](https://www.youtube.com/watch?v=i2hB_8BeueM&t=527s)）。
  - 難點：輸入約 20 億個 token（7 相機 x 5 MP x 30 秒歷史，他強調是示意而非確切設定）壓成約 2 個輸出 token（轉向與加速度）（[t=765](https://www.youtube.com/watch?v=i2hB_8BeueM&t=765s)）。
  - 可除錯性：網路同時輸出傳統任務（車輛偵測、號誌、路界）與自然語言推理痕跡；用前饋 Gaussian splat 做 3D 推理（[t=1051](https://www.youtube.com/watch?v=i2hB_8BeueM&t=1051s)）。
  - 評估靠 world simulation 神經網路（[t=1269](https://www.youtube.com/watch?v=i2hB_8BeueM&t=1269s)），詳見 [tesla-world-model.md](tesla-world-model.md)。
- v13（2024-12）鏡像 release notes：36 Hz、全解析度 AI4 輸入、4.2 倍資料、5 倍訓練算力（Cortex 叢集）、photon-to-control 延遲減半 [摘錄，[鏡像](https://www.notateslaapp.com/software-updates/version/2024.45.25.5/release-notes)]。Q4 2024 deck [SEC] 獨立印證：「Cortex, a ~50k H100 training cluster」，v13「4.2x increase in data, higher resolution video inputs, 2x reduction in photon-to-control latency and redesigned controller」。
- v14：Q3 2025 deck [SEC]：2025 年 10 月開始推出，把相當大一部分 Robotaxi FSD 模型帶給消費者。Q4 2025 deck [SEC]：「end-to-end foundation model trained on both customer and Robotaxi real-world data」。Q1 2026 deck [SEC]：v14.3 升級強化學習階段、改進視覺 encoder、重寫 AI compiler 與 runtime，推論延遲最多降 20%。release notes 鏡像另列「Expand reasoning to all behaviors beyond destination handling」為待做 [摘錄，[鏡像](https://notateslaapp.com/software-updates/version/2026.21.5/release-notes)]。
- 規則類程式碼是否「完全」消失：官方只說「取代超過 30 萬行 C++」，沒說剩多少；有二手研究頁估計剩 2000 到 3000 行，沒有 Tesla 來源，不採用。

## 5. Data engine

### 5.1 官方描述的迴圈

- Autonomy Day 2019（Karpathy，[t=7726](https://www.youtube.com/watch?v=Ucp0TTmvqOE&t=7726s) 起，[第三方逐字稿]）：部署偵測器；當網路不確定或駕駛接管等情況，由「觸發器基礎設施」把資料送回；以 cut-in 為例，先把網路以影子模式（不接控制）部署到車隊，找出誤判（漏報、誤報）當觸發，這些片段「免費」進訓練集，重訓再部署，轉幾圈（[t=7877](https://www.youtube.com/watch?v=Ucp0TTmvqOE&t=7877s)；他說可取得約 50 萬張左右的影像）。他也說觸發器只回傳「剛好需要的資料」，不是海量（[t=9156](https://www.youtube.com/watch?v=Ucp0TTmvqOE&t=9156s) 附近）。
- Karpathy CVPR 2020（[t=621](https://www.youtube.com/watch?v=g2R2T631x7k&t=621s)，[第三方逐字稿]）：「我們有一百萬輛車，可以依我們指定的條件送觸發」，例如從約 10 個被樹葉遮住的停車標誌出發，訓練分類器，讓車隊在行駛時找可能的情形並回傳影像。他說他們「不太用模擬」。這與 2021、2022 年模擬的份量不同（見第 7 節）。
- Karpathy CVPR 2021 雷達移除案例（[t=891](https://www.youtube.com/watch?v=g6bOwQdCJrc&t=891s)，[第三方逐字稿]）：手寫 221 個觸發器；七輪影子模式；累積 100 萬個困難且多樣的片段（約 10 秒、36 fps）；約 60 億個物件標了深度與速度；資料集約 1.5 PB（字幕寫成 "metabytes"，依上下文與後文 "1.5 petabyte" 判斷為 PB）；此案例在約四個月內完成。
- AI Day 2022 Kate Park（[t=6806](https://www.youtube.com/watch?v=ODSJsviD_SU&t=6806s)，[第三方逐字稿]）：以「停著的車誤判成等紅燈」為例，建工具找誤判、更正標籤、歸入評估集（此類共 126 個）；從車隊挖出數千個類似例子，「手術式」修正 13,900 個片段，不改模型架構，只加權重，問題就解決。強調「學術界常固定資料，Tesla 相反」。該年「vehicle movement」訊號更新了五次。
- 觸發器的種類（AI Day 2022 Q&A [t=11337](https://www.youtube.com/watch?v=ODSJsviD_SU&t=11337s)）：訊號之間不一致（例如 parked 位元在 parked 與 driving 間閃爍）；影子模式邏輯（駕駛員忽略但我們認為該停）。
- 影子模式也用於新功能上線前的驗證：AI Day 2021 Q&A「導入車隊前會先在影子模式下跑」（[t=10487](https://www.youtube.com/watch?v=j0z4FweCy4M&t=10487s)）。
- 專利對應：US 2021/0271259 A1 描述在神經網路中間層輸出上套「trigger classifier」決定是否回傳資料（見第 9 節）。

### 5.2 Auto-labeling

- 人工標註比例的變化：
  - AI Day 2021（[t=5140](https://www.youtube.com/watch?v=j0z4FweCy4M&t=5140s)）：約三、四年前資料集向第三方取得，延遲高、品質差，改為自建、在美國與工程師同地辦公的標註組織，成長到超過 1000 人；早期在影像空間畫多邊形，後來直接在 3D/4D 向量空間標註再投影回影像（[t=5217](https://www.youtube.com/watch?v=j0z4FweCy4M&t=5217s)）。
  - 因為標註需求遠超人力，建大型自動標註管線（[t=5295](https://www.youtube.com/watch?v=j0z4FweCy4M&t=5295s)）：每個 clip 約 45 秒到 1 分鐘，含影像、IMU、GPS、里程計；離線跑大網路產生分割、深度、點匹配等中間結果，再經機器人學演算法得到最終標籤；路面用類似 NeRF 的隱式表示；多輛車、多個 clip 做聯合優化（[t=5408](https://www.youtube.com/watch?v=j0z4FweCy4M&t=5408s)，示範 16 個 clip 合併）。
  - AI Day 2021 的數字：自動標註加模擬產生了「10 billion 個標籤、2.5 million 個 clip」用於雷達移除專案，動用數千 GPU 與近 2 萬個 CPU 核心，另有 2000 多台實際的 FSD 電腦接在模擬迴圈中（[t=6145](https://www.youtube.com/watch?v=j0z4FweCy4M&t=6145s)）。
  - AI Day 2022 Ashok 的總結（[t=6358](https://www.youtube.com/watch?v=ODSJsviD_SU&t=6358s)）：許多任務的標籤（包含 planner）幾乎「全自動、無人介入」，例如物件的運動學、形狀、未來軌跡；Occupancy 也是。
- AI Day 2022 multi-trip reconstruction（[t=6026](https://www.youtube.com/watch?v=ODSJsviD_SU&t=6026s) 起）：
  - 目標是為 Lanes 網路取得「數千萬趟行程、約 100 萬個路口」的資料；官方說已有「每天約 50 萬趟」的快取率（[t=6079](https://www.youtube.com/watch?v=ODSJsviD_SU&t=6079s)）。
  - 三步：(1) 車上的多相機 visual-inertial odometry 恢復高精度軌跡（漂移約 1.3 cm/m、0.45 mrad/m，[t=6165](https://www.youtube.com/watch?v=ODSJsviD_SU&t=6165s)）；(2) 多趟重建，把不同車輛的行程對齊、聯合優化，最後由人類分析師定稿；(3) 新行程只對先前建好的重建做對齊，每趟約 30 分鐘，而人工要數小時（[t=6247](https://www.youtube.com/watch?v=ODSJsviD_SU&t=6247s)）。
  - 官方對照：「可取代 5 百萬小時人工標註，以叢集上 12 小時處理 1 萬趟」（[t=6123](https://www.youtube.com/watch?v=ODSJsviD_SU&t=6123s)）。
  - 工程面：標註管線是 Python 函式圖；目標 10 萬個 clip/天，後來做到每天 2000 萬次函式呼叫，約每天 50 萬個 clip（[t=6376](https://www.youtube.com/watch?v=ODSJsviD_SU&t=6376s)）。
- Elluswamy CVPR 2023（[t=490](https://www.youtube.com/watch?v=6x-Xb_uT7ts&t=490s)）：數百萬個影片片段、多趟重建，車道、道路線與紅綠燈都可自動標註；是 NeRF 與傳統重建的混合法，目的是幾何準確。
- 離線大模型：AI Day 2021 Q&A 說自動標註用的模型沒有延遲限制，已訓練許多「無法部署」的更大模型（[t=9824](https://www.youtube.com/watch?v=j0z4FweCy4M&t=9824s) 附近，字幕時間點不確定，請核對）。

### 5.3 規模與官方數字

| 項目 | 數字 | 來源 |
|---|---|---|
| FSD Beta 車隊 | 2021 年約 2000 台；2022-09 已推到 16 萬位客戶；一年訓練 7.5 萬個模型（約每 8 分鐘一個），上線 281 個 | AI Day 2022 [t=3502](https://www.youtube.com/watch?v=ODSJsviD_SU&t=3502s) [第三方逐字稿] |
| FSD Beta（美加）| 約 40 萬輛 | Elluswamy CVPR 2023 [t=36](https://www.youtube.com/watch?v=6x-Xb_uT7ts&t=36s) [第三方逐字稿]；後面的里程數字字幕不清（「250 mile 50 million miles」），不採用 |
| Autopilot 搭載車輛 | 2019-04 預計季末 50 萬輛 8 相機車、一年後超過 100 萬輛有 FSD 電腦 | Autonomy Day [t=6526](https://www.youtube.com/watch?v=Ucp0TTmvqOE&t=6526s) [第三方逐字稿]（這是預測）|
| 累計 FSD (Supervised) 里程 | 2025-01 超過 30 億英里 | Q4 2024 deck [SEC] |
| 累計 FSD 里程（之後）| 只有圖表，圖軸上限逐季 5、8、10、12、16（單位 billion），讀不到曲線終點的值 | Q2 2025 / Q4 2025 / Q1 2026 / Q2 2026 / Q3 2026 deck [SEC] |
| 里程聲明 | 「超過 100 億英里，用 FSD 比手動駕駛安全 2 倍」；「出貨 130 萬輛」 | Elluswamy 2026 [t=177](https://www.youtube.com/watch?v=i2hB_8BeueM&t=177s)、[t=391](https://www.youtube.com/watch?v=i2hB_8BeueM&t=391s) [第三方逐字稿]。這是 Tesla 的說法，沒有獨立驗證 |
| 資料收集速度 | 「全球車隊每天可收集相當於超過 500 年連續駕駛的資料」，註腳以平均 30 mph 計算 | Q4 2025 deck [SEC]；換算約每天 1.3 億英里是我的推算 |
| 里程 | Q4 2024 Autopilot 車輛每 594 萬英里一次事故，美國平均 70 萬英里 | Q4 2024 deck [SEC]，這是 Tesla 自己的安全報告數字 |
| Robotaxi | Q3 2026 累計無人里程「接近 200 萬英里」、季增 8 倍 | Q3 2026 deck [SEC] |
| 影片快取 / 訓練 | 30 PB 分散式影片快取 | AI Day 2022 [t=4817](https://www.youtube.com/watch?v=ODSJsviD_SU&t=4817s) [第三方逐字稿] |

## 6. 訓練算力

- 2021-06 GPU 叢集：720 節點 x 8 A100 80 GB（等於 5,760 張 GPU），10 PB 高速儲存，Karpathy 說依 FLOPS 約世界第五（[t=1196](https://www.youtube.com/watch?v=g6bOwQdCJrc&t=1196s)，[第三方逐字稿]，時間點約數）。
- AI Day 2021 Dojo：D1 晶片 7 nm、500 億電晶體；25 顆 D1 組成訓練 tile，9 PFLOPS；1 ExaPOD 約 100 萬個訓練節點、10 個機櫃（[t=6744](https://www.youtube.com/watch?v=j0z4FweCy4M&t=6744s)、[t=7070](https://www.youtube.com/watch?v=j0z4FweCy4M&t=7070s)、[t=7202](https://www.youtube.com/watch?v=j0z4FweCy4M&t=7202s)，[第三方逐字稿]）。字幕寫 "50 billion"、"1500 d1 chips"，我只採有交叉一致的數字。
- AI Day 2022：三座自建超算共約 14,000 張 GPU，約 10,000 張訓練、約 4,000 張自動標註（[t=4797](https://www.youtube.com/watch?v=ODSJsviD_SU&t=4797s)）；Dojo 預計第一座 ExaPOD 在 2023 Q1 完成，4 個 Dojo 機櫃可取代自動標註用的 4,000 GPU（72 個機架），預計總共建 7 座 ExaPOD（[t=8662](https://www.youtube.com/watch?v=ODSJsviD_SU&t=8662s)，[第三方逐字稿]）。
- Dojo 的後來：
  - 2025-08 Musk 在 X 發文稱 Dojo 2 是「evolutionary dead end」、關閉 Dojo，改走 AI5 / AI6；我沒讀到貼文原文，只有 [TechCrunch](https://techcrunch.com/2025/08/11/elon-musk-confirms-shutdown-of-tesla-dojo-an-evolutionary-dead-end) 等轉述 [摘錄]。
  - Q1 2026 deck [SEC] 卻寫「We are also continuing our custom silicon development with Dojo 3 in an effort to reduce the cost of training over time」。兩者的關係（關閉 vs 繼續）一手來源沒有解釋，見第 12 節。
- Cortex（德州 Gigafactory）[SEC]：Q4 2024 deck 完成部署約 5 萬張 H100；Q2 2025 deck 加 1.6 萬張 H200，共 6.7 萬 H100 等效；Q3 2025 deck 8.1 萬 H100 等效；Q4 2025 deck Cortex 1 超過 10 萬 H100 等效；Q1 2026 deck Cortex 1 超過 10 萬、Cortex 2 超過 13 萬 H100 等效（初期上線，開始跑訓練）；Q2 2026 deck 改用功率：Cortex 1 超過 90 MW、Cortex 2 超過 115 MW，且上半年現場算力以 MW 計超過兩倍；Q3 2026 deck：105 MW 與 120 MW（另有 40 MW 不屬於這兩者），計畫年底達 400 MW。單位從 GPU 數改成 MW，兩者不能直接換算。
- Q4 2024 deck [SEC] 說 2024 年 AI 訓練算力成長超過 400%。
- 官方術語：2026 年 Update deck 與 10-Q 把「AI」多處改稱「SI」，文中未解釋縮寫，我不臆測全稱。

## 7. 模擬

- AI Day 2021（[t=5695](https://www.youtube.com/watch?v=j0z4FweCy4M&t=5695s) 起，[第三方逐字稿]）：為了標註與稀有情境用模擬。官方列的有用情境：資料罕見、難標註（行人很多）、需要閉環行為。要求感測器模擬精確（雜訊、動態模糊、光學畸變、頭燈）。大部分訓練場景是「程序化」用演算法產生，不是美術。把真實失敗 clip 經自動標註重建成 3D，再做成模擬場景重播（[t=6040](https://www.youtube.com/watch?v=j0z4FweCy4M&t=6040s) 附近）。已用於「3 億張影像、近 5 億個標籤」的訓練（[t=6095](https://www.youtube.com/watch?v=j0z4FweCy4M&t=6095s)）。Q&A 說底層是傳統遊戲技術（光柵化、即時渲染），類似 GTA，神經渲染是「錦上添花」，目前做類似 photorealism enhancement（[t=9391](https://www.youtube.com/watch?v=j0z4FweCy4M&t=9391s)）；為了讓網路不過擬合模擬器才引入。
- AI Day 2022（[t=6473](https://www.youtube.com/watch?v=ODSJsviD_SU&t=6473s) 起，[第三方逐字稿]）：用自動標註的真值（道路邊界、車道圖、燈號位置）送進 Houdini 做的「世界創造工具」，約 5 分鐘生成原本美術需要兩週的場景，快約千倍；可以對參數亂數化（植被、建物、材質、生物群系），甚至改變車道圖來創造新的車流，專門補特定任務缺的資料。
- 2019 年態度：Musk 在 Autonomy Day 被問到 Waymo 模擬里程時說，模擬抓不到真實世界的長尾（[t=6592](https://www.youtube.com/watch?v=Ucp0TTmvqOE&t=6592s) 附近，[第三方逐字稿]）。
- 神經世界模擬器（2023 起，Elluswamy CVPR 2023 [t=837](https://www.youtube.com/watch?v=6x-Xb_uT7ts&t=837s)；2026 演講）：不在本文處理，見 [tesla-world-model.md](tesla-world-model.md)。

## 8. 純視覺決策

- 官方時間：
  - 2021-05 起交付的北美 Model 3/Y 不再配雷達；Model S/X 與北美以外市場暫時維持有雷達，「until we determine the appropriate time」（[官網快照 2021-05-25](https://web.archive.org/web/20210525182045id_/https://www.tesla.com/support/transitioning-tesla-vision)）。
  - 2022 年 Model S/X 也移除雷達；2022-10 起新出廠 Model 3/Y 移除超音波，2023 年 Model S/X 跟進；用 Occupancy Network 取代超音波的輸入，並暫時停用 Park Assist、Autopark、Summon、Smart Summon，之後以 OTA 恢復（[官網快照 2023-01](https://web.archive.org/web/20230109100137/https://www.tesla.com/support/transitioning-tesla-vision)）。
- 官方理由：
  - Tesla 官網（2023-01 快照）：「Compared to radar-equipped vehicles, Model 3 and Model Y with Tesla Vision have either maintained or improved their active safety ratings in the US and Europe, and perform better in pedestrian AEB intervention」，並說有信心這是最佳策略；網頁沒有講技術原因。
  - Karpathy CVPR 2021（[t=456](https://www.youtube.com/watch?v=g6bOwQdCJrc&t=456s)，[第三方逐字稿]）引用 Musk 的貼文：「雷達與視覺不一致時要相信哪個？視覺精度高得多，所以加倍押視覺比做感測器融合好」，並說視覺到了比雷達「好 100 倍」的程度，感測器反而成為拖累；他說三週前開始出貨無雷達車。該貼文我沒讀到原文 [摘錄]。技術依據是第 3.3 節的 video module 深度速度估計，以及雷達的問題（鎖定穩定時才可靠，約 [t=618](https://www.youtube.com/watch?v=g6bOwQdCJrc&t=618s) 起）。
- 2019 年的立場不同：Autonomy Day Musk 說 lidar 是「fool's errand」（[t=6083](https://www.youtube.com/watch?v=Ucp0TTmvqOE&t=6083s)）；但仍保留前向雷達與 12 顆超音波，理由是雷達用 4 mm 等級波長穿透霧塵雪（[t=9276](https://www.youtube.com/watch?v=Ucp0TTmvqOE&t=9276s)）。所以「純視覺」是 2021 之後才成立的立場。
- 10-K FY2025 [SEC]：「We utilize vision-based technologies, systems and software to train our artificial neural networks」；Q2 2025 deck [SEC] 寫「a camera-only architecture with neural networks trained on data from our global fleet」。
- 地圖：Karpathy CVPR 2020（[t=358](https://www.youtube.com/watch?v=g2R2T631x7k&t=358s)，[第三方逐字稿]）說 LiDAR 高精地圖在百萬輛規模建置與維護成本極高、變更偵測困難，呼籲不要假設全球部署可靠高精地圖。

## 9. 相關專利（Google Patents 頁面已讀；claim 與摘要為頁面所示）

| 專利 | 一句重點 |
|---|---|
| [US 2021/0271259 A1](https://patents.google.com/patent/US20210271259A1/en)（EP3850549B1 為歐洲對應，2025-05-28 公告）| 發明人 Karpathy；對神經網路中間結果套 trigger classifier 得分，依分數決定是否把感測資料回傳，即 data engine 觸發器。美國核准號我只看到新聞說 2026-11 核准為 US 12,792,972 B2，未驗證 |
| [US 10,997,461 B2](https://patents.google.com/patent/US10997461B2/en)（延續案 US 11,748,620、US 12,223,428）| Generating ground truth from time series elements：用一段時間序列中多個元素算出某一元素的真值（例如利用整段時間最清楚的影像定車道線），即自動標註的核心想法 |
| [WO 2024/073033 A1](https://patents.google.com/patent/WO2024073033A1/en) | Labeling training data using high-volume navigation data：用一組車輛的導航與影像資料建 3D 模型，把標籤轉移到另一輛不在集合中的車的新影像上，對應 multi-trip 自動標註 |
| [US 2024/0185445 A1](https://patents.google.com/patent/US20240185445A1/en) | Vision-based occupancy determination：由相機影像預測各體素的佔據屬性並生成資料集，對應 Occupancy Network |
| [US 11,288,524 B2](https://patents.google.com/patent/US11288524B2/en)（延續案 US 11,790,664 B2）| Estimating object properties using visual image data：用相機影像預測物體距離，訓練標籤來自「發射式距離感測器」（雷達）的對應輸出，與 Autonomy Day 的 sensor annotation 一致，也是純視覺深度的基礎 |
| [US 11,150,664 B2](https://patents.google.com/patent/US11150664B2/en) | Predicting three-dimensional features for autonomous driving：由影像預測特徵的 3D 軌跡 |
| [US 11,215,999 B2](https://patents.google.com/patent/US11215999B2/en)（延續案 US 11,734,562 B2、US 12,260,332 B2）| 標題是 Data pipeline and deep learning system for autonomous driving，但摘要講的是把感測器影像分解成多個分量影像，分別餵給網路不同層。名稱聽起來像 data engine，內容不是，不要當成 data engine 專利 |

注意：專利顯示的受讓人以 Google Patents 頁面為準；US 2024/0185445 A1 與 WO 2024/073033 A1 的發明人名單與 Tesla 員工的對應我沒有逐一確認，只確認 original / current assignee 欄位含 Tesla Inc。專利是否實際用於量產系統，專利文件本身不能證明。

## 10. 官方承認的限制、失敗案例與監管事件

只引用 SEC 或監管機關原件。

- 召回 23V-085（2023-02-15 提交，[NHTSA 原件](https://static.nhtsa.gov/odi/rcl/2023/RCLRPT-23V085-3451.PDF)）：362,758 輛。Tesla 描述 FSD Beta 為 SAE Level 2，在少見情況下可能在駕駛員介入前違反當地交通法規或習慣，列四種情境：(1) 經過剛轉黃的燈；(2) 在無人的停止標誌路口停留時間不符慣例；(3) 通過可變限速區時的車速調整；(4) 從只能轉彎的車道換道直行。Tesla 不同意 NHTSA 的分析，但於 2023-02-07 決定自願召回；2023-02-14 前找到 18 件可能相關的保固索賠，未知有傷亡；修正是 OTA。起因是 NHTSA 2023-01-25 通知 Tesla 的疑慮。
- 召回 23V-838（2023-12-12 提交，[NHTSA 原件](https://static.nhtsa.gov/odi/rcl/2023/RCLRPT-23V838-8276.PDF)）：2,031,220 輛；缺陷描述為 Autosteer 的駕駛監控控制的「prominence and scope」可能不足以防止駕駛濫用。時序：2021-08-13 開 PE21-020（11 件撞上靜止的救援車輛事故），2022-06-08 升為 EA22-002，2023-12-05 Tesla 在不同意 NHTSA 分析的情況下決定自願召回；到 2023-12-08 有 9 件相關保固索賠；修正是 OTA，隨 2023.44.30 版開始。
- RQ24009（2024-04-25 開，[NHTSA](https://static.nhtsa.gov/odi/inv/2024/INOA-RQ24009-12046.pdf)）：評估 23V-838 修正是否足夠，母體估計 2,031,220 輛。
- PE24031（2024-10-17 開，[NHTSA](https://static.nhtsa.gov/odi/inv/2024/INOA-PE24031-23232.pdf)）：FSD 在能見度降低（日眩、霧、揚塵）時的碰撞，約 2,410,002 輛。升級為 EA26002（2026-03-18，[NHTSA](https://static.nhtsa.gov/odi/inv/2026/INOA-EA26002-10023.pdf)），約 3,203,754 輛，問題描述為 FSD 的「degradation detection system」在能見度降低時沒有偵測到降級狀態並適當警告駕駛。
- PE25012（2025-10-07 開，[NHTSA](https://static.nhtsa.gov/odi/inv/2025/INOA-PE25012-19171.pdf)）：FSD 啟用時的交通法規違規，包含闖紅燈與逆向行駛，約 2,882,566 輛。我沒找到結案或召回的一手文件。
- 10-K FY2025 [SEC]：揭露 Autopilot/FSD 相關多件集體訴訟、政府查詢，並寫「To our knowledge no government agency in any ongoing investigation has concluded that any wrongdoing occurred」；風險因子寫 Robotaxi 或搭載駕駛輔助的客戶車輛涉及死傷碰撞會引來關注，NHTSA 的 Standing General Order 要求通報。
- 產品面的自承：所有對外文件都標「Active driver supervision required; does not make the vehicle autonomous」（Update deck [SEC]）；Elluswamy 2026 說「還有很多改進要做」（[t=1560](https://www.youtube.com/watch?v=i2hB_8BeueM&t=1560s) 附近）。v14 之後 release notes 仍列待做的 pothole avoidance 等 [摘錄]。
- 2023-02、2023-12 兩次召回都是 Tesla 以「不同意但自願」的方式處理。
- Robotaxi 的事故資料：NHTSA SGO 有通報資料，我這次沒有分析，所以不寫 Robotaxi 的事故率。

## 11. 對室內外 AMR 的可借鏡之處（全部為推測）

前提：數台 AMR，與 Tesla 的百萬輛車隊差四到五個數量級。以下全是我的推測，驗證方式附在每項。

1. **影子模式 + 觸發器**
   - 推測：可以搬，而且是最便宜的一項。AMR 是少量車隊，但每台每天跑固定場域，可把「Nav2 / 目前導航堆疊」當 legacy stack，把新模型安靜地平行跑，依不一致（例如新模型與 costmap 對障礙物的判斷不同、新模型建議停但實際沒停、人工接管）觸發存檔。Tesla 的觸發器種類（訊號不一致、影子模式、接管）都不依賴車隊規模。
   - 瓶頸：觸發出來的稀有事件數量隨車數線性減少，數台可能一個月才有幾十個。
   - 驗證：在現有 AMR 上先錄 rosbag，統計「接管 / 緊急停止 / 重新規劃」的每台每週次數；再寫兩三個觸發規則，看一週能回收多少片段，是否足以補一個失敗類別（Tesla 的例子是 126 個評估片段與 13,900 個訓練片段，量級差很多，所以要看小模型加權重加上少量真資料能否收斂）。
2. **自動標註（離線大模型 + 多趟重建）**
   - 推測：這是最值得搬的概念，而且在 AMR 上比 Tesla 容易：室內外場域固定，同一條路會被走很多次，多趟重建（對齊多次行程、聯合優化）幾乎是 SLAM 與地圖維護的日常；離線可以用不受延遲限制的大模型（例如大型分割或深度基礎模型）出偽標籤，再丟給車上小模型。Tesla 把人工降到「分析師定稿」，AMR 也可只讓人審核差異大的片段。
   - 風險：偽標籤的錯誤會被學進小模型；Tesla 有多相機 + 里程計 + 千萬級行程做交叉一致性，AMR 數台資料少，錯誤不容易被平均掉。
   - 驗證：取 100 到 200 個人工標註的片段當真值，比較「單趟自動標註」與「多趟重建後自動標註」的標籤誤差（例如可行駛面 IoU），並比較用兩種偽標籤訓練的小模型在留出場景上的表現。
3. **端到端**
   - 推測：端到端「訓練整個策略」需要的資料量不是數台 AMR 能累積的（Tesla 自己說有 v13 的 4.2 倍資料、5 倍算力才有進步，v12 用「數百萬個影片片段」）。比較可行的是 Tesla 2022 之前的混合法：感知用學習式（BEV / occupancy），規劃保留搜尋或 Nav2 的 candidate 軌跡，再用學習式評分器排序（這與 interaction search 中的「由接管與人類示範訓練的評分網路」同構）。
   - 驗證：用現有 AMR 的人類遙控與接管資料，訓練軌跡評分器，只在離線重放中比較其選擇與人類選擇的一致率，再上線 A/B；同時估計需要多少小時的資料才收斂（畫學習曲線）。
4. **純視覺**
   - 推測：室外有條件可行（Tesla 證明相機在大規模資料下可取代雷達的測距與速度，但其依據是「雷達標註的訓練資料 + 百萬輛規模」，見專利 US 11,288,524 與 Autonomy Day 的 sensor annotation）；數台 AMR 沒有那個資料規模，且室內有玻璃、反光地面、低照度，Tesla 自己 2026 年因為低能見度被 NHTSA 升級調查（EA26002），顯示純視覺在劣化條件的偵測退化是未解問題。AMR 的成本結構也和乘用車不同，2D LiDAR 很便宜，沒有移除的動機。
   - 較合理的借鏡：保留低成本測距感測器當「訓練時的標註來源」與「執行時的安全監控」，這正是 Tesla 2019 到 2021 年用雷達做 sensor annotation 的方式；視覺網路用它來學深度，之後再評估能否降級。
   - 驗證：在同一批場景同時錄相機與 2D / 3D LiDAR，訓練視覺深度模型，用 LiDAR 當真值，分場景（室內走道、玻璃牆、夜間、戶外逆光）量測深度誤差與近距離障礙物漏檢率，再決定能否拿掉測距感測器。
5. **Dojo / 大規模訓練算力**
   - 推測：不適用。數台 AMR 的資料量，單機多 GPU 或雲端即可；Tesla 的算力結論（Cortex 數十萬 H100 等效）對 AMR 沒有參考價值。

## 12. 查不到或互相矛盾

查不到（本次沒有一手來源）：

- HW1（2014、Mobileye）與 HW2.5（2017）、HW4 / AI4 的官方上市日期與規格：tesla.com 連線 403，Internet Archive 的相關支援頁也是 403 或空白。
- FSD v12 發布日期與 Musk 直播原文、「30 萬行 C++」的 Tesla 原頁：只有 release notes 第三方鏡像（Not a Tesla App）與新聞轉述。
- X（Twitter）貼文：Elluswamy ICCV 2025 長文已核對全文（核對方式：以瀏覽器讀 X 原文，2026-12-09，見 `tesla-world-model.md` 第 4 節）。Musk 關於雷達與視覺的貼文（2021-04）、Dojo 關閉貼文（2025-08）、Tesla_AI 的貼文仍沒讀到原文：X 搜尋要登入，網路搜尋也只找到新聞轉述，沒有貼文網址。
- 累計 FSD 里程在各季的具體數值：Update deck 只有圖，數字讀不到；只有「2025-01 超過 30 億英里」是文字。
- AI Day 2021、2022、Autonomy Day、Karpathy、Elluswamy 的演講都沒有官方逐字稿或投影片，我用的是 YouTube 自動字幕，可能有誤聽（例如「metabytes」、「nine flops」、「250 mile 50 million miles」）。
- PE25012 的結案或後續、Robotaxi 的事故資料（NHTSA SGO）。
- 新聞提到 2026-11 核准的 Karpathy trigger classifier 專利 US 12,792,972 B2：未驗證。

互相矛盾或需要注意：

- Dojo：2025-08 的新聞與 Musk 貼文轉述說關閉，Q1 2026 SEC deck 卻寫繼續開發 Dojo 3。Musk 的貼文據轉述把 Dojo 3 描述為「一塊板子上大量 AI6」，這可能是兩者並存的原因，但這是我讀轉述後的推測，需看貼文原文確認。
- 「Karpathy 的模擬立場」：2019（Autonomy Day）與 2020（CVPR）他說不太靠模擬，2021 AI Day 起模擬成為大宗（Ashok 部門負責）。這是不同講者、不同時間的說法，不算矛盾但容易被混用。
- 雷達：2019 Musk 說保留前向雷達有其價值，2021 起移除；官方說法是視覺精度更高，但官方網頁的理由是安全評等持平或更好，兩個理由在文件中同時存在。
- 資料量：AI Day 2022 說自動標註「每天約 50 萬個 clip」（Ashok 與 Jagen 各自的段落分別說「50 萬趟」與「約 50 萬個 clip」），指標略有不同（行程與 clip），沒有交代換算。
- 里程數字：Elluswamy 2026 說「超過 100 億英里」，同期 Update deck 圖軸到 16（billion），兩者不矛盾但我無法驗證。
- Elluswamy 演講（已解決）：「20 億 token 壓成 2 個 token」兩場都有。ICCV 2025 長文（2025-10-24）原文為「7 cameras x 36 FPS x 5 Megapixels x 30s history / (5x5 pixel patch)」加導航地圖、100 Hz 運動學、48 kHz 音訊，約 20 億 token 到 2 個 token [瀏覽器核對]。WDFM-EAI 頻道那支影片是 CVPR 2026 工作坊（2026-06-03）的演講，YouTube 頁面顯示 2026-07-23 上傳（見 `tesla-world-model.md` 第 7.3 節）。
- 無人 Robotaxi 的時間：Q4 2025 deck 說「2026 年 1 月起在有限範圍移除安全員」，不是全面無人；Q3 2026 deck 說累計「接近 200 萬英里無人里程」，沒有給確切數字。
- 「SI」用詞：2026 年 Update deck 與 10-Q 大量用「SI」，Q4 2025 deck 還用「AI」，文件內沒有定義。
