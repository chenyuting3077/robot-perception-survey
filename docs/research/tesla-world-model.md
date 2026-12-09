# Tesla 的 world model / 神經世界模擬器（neural world simulator）：FSD 與 Optimus 上的官方說法

查詢日期：2026-12-09。範圍：Tesla 官方公開說法（官網、官方影片、員工本人演講與貼文、SEC 文件、專利）。FSD 堆疊演進與 data engine 另見 `tesla-autonomy-stack.md`（另一份筆記，本文只在相關處一句帶過）。

## 0. 方法、凡例與存取限制

Tesla 幾乎不發論文，所以本文的「一手」定義為：Tesla 官網與官方影片、員工本人在研討會的演講、Tesla 官方與其主管的 X 貼文、SEC 文件、專利。新聞與部落格只拿來找線索。每個說法後面標來源等級：

- **[直讀]**：我直接讀到該頁面。
- **[摘錄]**：頁面本身我打不開（X 一律回 HTTP 402/403），文字是搜尋工具回傳的該頁摘錄或引文，措辭可能有出入，引用時請回原貼文核對。這類來源的內容仍屬一手（作者本人），但我沒有親眼讀過全文。
- **[第三方逐字稿]**：影片內容只能透過第三方逐字稿取得；附影片原始連結與時間點（能找到的話）。
- **[線索]**：二手報導，只用來找方向，結論不依賴它。
- **[瀏覽器核對]**：核對方式：以瀏覽器讀 X 原文與 YouTube 影片頁的官方「轉錄稿」（2026-12-09；轉錄稿是 YouTube 自動字幕，可能有誤聽，時間點為影片時間）。效力等同 [直讀]。

核對範圍（2026-12-09）：Elluswamy 2025-10-24 長文全文與三則相關貼文、Kovac 2025-05-21、Musk 2025-08-05 回覆原串、Musk 2026-11-22 兩則、CVPR 2023 WAD keynote、ScaledML 2026 keynote、CVPR 2026 WDFM-EAI keynote 的 YouTube 轉錄稿。以下凡已核對的段落都改標 [瀏覽器核對]；仍標 [摘錄] 的是沒核對到的。ICCV 2025 的完整演講影片是 X 原生影片（畫面標題「Building an Autonomous Future」），沒有逐字稿，未核對。

## 1. 結論摘要

1. Tesla 公開講「world model」始於 2023-06 CVPR WAD keynote：一個以過去影片為條件預測未來的神經網路，可以一次預測車身周圍 8 路相機，也可以「action conditioned」，換不同動作就想像出不同未來；Q&A 說「doesn't ship to customers yet and we are still optimizing it」[瀏覽器核對]。
2. 2025-10 Elluswamy 在 ICCV 2025（WDFM-AD 工作坊，10-20）演講並發表 X 長文〈Tesla's approach to Autonomy〉，正式稱為 neural world simulator：用與策略同一批 curated fleet 資料訓練，輸入「當前狀態 + 下一步動作」，輸出所有相機與其他感測器的未來資料，可與駕駛策略閉環互動；長文示範一段約一分鐘的生成，以及調低 test-time 算力後的即時版本：8 路相機、24 fps、人類駕駛超過 6 分鐘 [瀏覽器核對]。
3. 官方列的用途：閉環評估、在歷史資料上驗證新模型（重播失敗片段看新策略是否正確偏離）、注入對抗情境測 corner case、大規模閉環 RL 追求「超人表現」；理由是開環預測 loss 不一定與實際表現相關 [瀏覽器核對]。
4. 規格：ScaledML 2026 演講說完整品質的生成是 8 路相機、36 fps、5MP、約一分鐘；即時版是降低 test-time 算力換來的（長文：8 路、24 fps）。兩者是同一模型的兩種算力設定，不是矛盾 [瀏覽器核對]。模型大小、架構、訓練資料量、算力仍查不到。
5. world model 和策略分開訓練：world model 可用策略拿不到的特權資訊，所以兩者能互相獨立驗證（ScaledML 2026，18:14–18:23）[瀏覽器核對]。
6. Optimus：同一個影片生成網路也能生成 Optimus 在工廠室內走動的畫面，可用直走、左轉、右轉等動作控制，也示範了開抽屜等操作；兩個網路都「trained on common data across all of the robots」（ScaledML 2026、CVPR 2026、長文）[瀏覽器核對]。Optimus 從人類影片學習：Kovac 2025-05 貼文（目前只有第一人稱影片）與財報會議（2026-01、2026-07）。Optimus 版世界模擬器的規格沒有公開。
7. 2025-10 之後：NeurIPS 2025 與 CVPR 2026 的 Tesla 官方活動頁都有「開車進 AI 生成世界」的展示；Q3 2025 財報會議 Musk 稱模擬器產生的影片與真實影片「看起來一模一樣」；2026-11-22 Musk 稱去年起就有「~pixel-perfect world model」用於合成資料，車上的 Reality View 是小得多的 conditional mean-flow 模型（約 1B 擴散模型，條件為 3B 駕駛模型共用的 UVE 特徵）[瀏覽器核對]；「FSD v15」這個版本名只出現在轉述貼文。
8. 專利：我沒找到 Tesla 與「動作條件影片生成 / 神經模擬器」直接對應的專利；只找到合成資料、模板式場景生成的舊專利（第 9 節）。
9. 官方自述限制很少：Elluswamy 2023 說架構是 work in progress；2025 長文只講開環 loss 不可靠這個動機；Musk 承認 Reality View 延遲偏高，並說車上 TRIP 加速器只支援 8-bit 整數、softmax 要模擬執行。沒有官方的一致性、漂移、評估可信度量化數字（第 11 節）。
10. 開源界最接近的是 NVIDIA Cosmos 系列與 OmniDreams；開源沒有對應物的是 fleet 規模訓練、8 路高解析度長時域、與端到端策略聯合訓練的 generative Gaussian splatting（第 12 節）。
11. 對 AMR：可借用的是「動作條件 world model 當閉環評估與失敗重播工具」這個用法，不是 Tesla 的規模（第 13 節，全為推測）。

## 2. 時間線（一手來源）

| 日期 | 事件 | 來源與等級 |
|---|---|---|
| 2023-06（週日 17:00） | CVPR 2023 WAD keynote，Elluswamy | 官方議程頁 [直讀]；影片 YouTube `6x-Xb_uT7ts`（WAD at CVPR 頻道）轉錄稿 [瀏覽器核對] |
| 2025-05-21 | Milan Kovac：Optimus 從人類影片學習的突破 | X 貼文 [瀏覽器核對] |
| 2025-08-05 | Musk 回覆 Jim Fan 談機器人 world model 的貼文：「Tesla has this too for Optimus」 | X [瀏覽器核對]（第 8 節） |
| 2025-10-20 | ICCV 2025 WDFM-AD 工作坊，Elluswamy 列為 keynote | 工作坊官網 [直讀] |
| 2025-10-22 | Q3 2025 財報會議，Musk 提到 world simulator 做 RL | 第三方逐字稿 |
| 2025-10-24 | Elluswamy X 長文 + 全程影片（X 原生影片） | X [瀏覽器核對] |
| 2025-11-06 | 股東會 | 第三方逐字稿，未見相關發言 |
| 2025-12-02／03 | NeurIPS 2025 Tesla 展位與 spotlight 演講（閉環模擬 + 即時生成建模） | Tesla 活動頁 [摘錄] |
| 2026-01-28 | Q4 2025 財報會議 | 第三方逐字稿 |
| 2026-02-03（上傳日） | ScaledML 2026，Elluswamy keynote「Building Foundational Models for Robotics at Tesla」 | YouTube `LFh9GAzHg1c`（Matroid 頻道）轉錄稿 [瀏覽器核對] |
| 2026-06-03 | CVPR 2026：WDFM-EAI 工作坊 keynote + Tesla 展位 | 工作坊官網 [直讀]；Tesla 活動頁 [摘錄]；YouTube `i2hB_8BeueM`（WDFM-EAI 頻道，2026-07-23 上傳）轉錄稿 [瀏覽器核對] |
| 2026-07-22 | Q2 2026 財報會議 | 第三方逐字稿 |
| 2026-10-21 | Q3 2026 財報會議 | 第三方逐字稿 |
| 2026-11-22 | Musk 解釋 Reality View 與 world model（兩則） | X [瀏覽器核對] |
| 2026-12-03 | 2026 股東會（Giga Texas） | 只找到二手報導 |

X 貼文日期由貼文 ID 換算（Snowflake 時間戳）：1981644831790379245 → 2025-10-24；2124458557525397780 → 2026-11-22。

## 3. 2023：CVPR WAD keynote 的「general world model」

來源：議程頁 https://cvpr.thecvf.com/virtual/2023/23489（Elluswamy，WAD 2023 keynote，下午 5:00，無標題、無摘要、無投影片；「Project Page」連到影片 https://www.youtube.com/watch?v=6x-Xb_uT7ts）；工作坊頁 https://cvpr2023.thecvf.com/virtual/2023/workshop/18447（站台 https://cvpr2023.wad.vision/）。[直讀]

逐字稿：YouTube 影片頁的轉錄稿 [瀏覽器核對]（自動字幕，引文已修正明顯誤聽；時間點為影片時間）。先前用的第三方轉錄頁 https://ceointerviews.ai/interview/721771/ 與之相符。

- 13:39–13:48：「we are working on learning a more general world model … a neural network that can be conditioned on the past or other things to predict the future」。
- 14:14–14:44：給過去影片，網路預測未來樣本，「not just for one camera but … all the eight cameras around the car jointly」；車色跨相機一致、物體運動在 3D 一致，沒有明確要求 3D、也沒加 3D 先驗。
- 14:53–15:08：預測的是 RGB，所以 ontology 很一般，行車影片、YouTube、手機影片都能訓練這個「general dynamics model of the world」；「additionally it can also be action conditioned」。
- 15:15–16:07：同一段過去，要求直行就直行、要求右切換道就換道；「now you have essentially a neural network simulator that can simulate different futures based on different actions」。
- 16:37–16:52：不限 RGB，也可預測語意分割或 3D 空間的未來。
- 18:04–18:16（沿用第三方逐字稿，未逐句核對）：Dojo 預計下個月開始量產；需要大量算力做實驗。
- Q&A 21:03–21:26：被問架構（VQ tokenizer + 自迴歸或 masked）時答「work in progress」，不必執著於現在的架構，重點是「future prediction tasks are starting to work now」。
- Q&A 27:03–27:12：被問推論時間、何時上車：「it doesn't ship to customers yet and we are still optimizing it, maybe later this year, I don't know」。

2023 版沒有幀率、解析度、時長的數字。

## 4. 2025：neural world simulator 的規格

主要來源：Elluswamy X 長文〈Tesla's approach to Autonomy〉 https://x.com/aelluswamy/article/1981644831790379245（貼文 https://x.com/aelluswamy/status/1981644831790379245，2025-10-24）[瀏覽器核對，全文]。另有他本人的說明貼文（https://x.com/aelluswamy/status/1981649758465994815：同樣內容本週在 ICCV 發表，分享目的是展示團隊工作並招募）與「全程影片」貼文（https://x.com/aelluswamy/status/1981742083129159687 內含 t.co 連結，未展開；https://x.com/aelluswamy/status/1981760576591393203 為 X 原生影片，畫面標題「Building an Autonomous Future」）[瀏覽器核對]。先前摘錄稱的 youtu.be/IRu-cPkpiFk 未核對。

| 項目 | 官方說法 | 備註 |
|---|---|---|
| 輸入 | 當前狀態 + 下一步動作。「instead of predicting the actions given state, the neural world sim synthesizes future state given current state and next action」 | 與策略模型方向相反 |
| 輸出 | 「all of the vehicle's cameras and other sensor data」；「high-resolution, high-frame-rate, and high-quality」 | 長文沒給解析度；ScaledML 2026 說 5MP（下列） |
| 完整品質 | 長文：一段「minute-long rollout」；ScaledML 2026 18:41：「eight camera videos at 36 fps and 5 megapixel resolution … about a minute long」 | [瀏覽器核對] |
| 即時版 | 「By adjusting the amount of test-time compute used, the same model can simulate the world in real-time」；示範人類駕駛超過 6 分鐘，網路合成 8 路相機、24 fps | 即時是降低 test-time 算力換來的；硬體與延遲未載明 |
| 互動性 | 「It is causal, and responds to commands of the driving policy model」 | 閉環 |
| 訓練資料 | 「trained on the same massive dataset that we have curated」 | 資料量未載明；fleet 每天可產生相當於 500 年駕駛的資料（長文與 SEC 附件 99.1，見第 10 節） |
| 與策略的關係 | ScaledML 2026 18:14–18:23：兩個網路訓練方式不同，world 網路可用策略拿不到的特權資訊，「that is how they can be verified independently」 | [瀏覽器核對] |
| 模型架構、參數、算力 | 查不到 | 見第 14 節 |

長文另一段（第 1 個挑戰「curse of dimensionality」）給的是**策略**的輸入規模，不是模擬器：「7 cameras x 36 FPS x 5 Megapixels x 30s history / (5x5 pixel patch)」加導航地圖、100 Hz 運動學資料、48 kHz 音訊，約 20 億個輸入 token，要壓到 2 個輸出 token（下一步轉向與加速）。端到端網路的輸入包含相機、車速等運動學訊號、音訊、地圖與導航 [瀏覽器核對]。

## 5. 官方列出的用途

以下出自 X 長文，並對照 ScaledML 2026 與 CVPR 2026 演講轉錄稿 [瀏覽器核對]：

1. **閉環評估**：「Even with a high quality dataset, loss on open-loop predictions might not correlate to great performance in the real-world.」評估要「diverse and mode covering」，所以建神經世界模擬器，接上策略閉環跑。ScaledML 2026 17:16–17:33 補充：長尾情境在真實世界很難測全，所以訓練 world simulator。
2. **歷史資料驗證 / 重現失敗案例**：長文「validate newer driving models against historical data」，從同一段起始影片出發，依新動作展開成不同狀態。CVPR 2026 22:40–23:04 的例子：夜間有人遛狗，舊版軟體靠太近、駕駛接管；同一片段在新軟體上重播，車子拉開距離，「this would give you signal that you're improving your driving policy」。ScaledML 2026 20:06–20:15 用同一例子，並說重現的是重要細節（行人與狗），不重要的細節（如消失的停車標誌）可以不準。
3. **對抗情境與罕見情境**：長文「synthetically create new adversarial scenarios」，從同一段起始影片讓模擬中的車輛做出對抗行為。CVPR 2026 23:11–23:26：拿一段一般高速公路片段，讓右側車輛切入前方，其餘畫面不變。
4. **大規模閉環 RL**：長文「It can be used to perform large-scale reinforcement learning in closed-loop to achieve superhuman performance.」
5. **Generative Gaussian Splatting**（長文第 2 個挑戰「可解釋性」）：約 220 ms、不需初始化、可建模動態物體、可與端到端模型聯合訓練，只用量產車的相機；用途是讓端到端模型輸出可解讀的中間結果以便除錯。同一節另說端到端模型能做影片為根據的自然語言推理，「A small version of this reasoning model is already running in the FSD v14.x release」。

Q3 2025 財報會議（2025-10-22，Musk；[第三方逐字稿] https://www.fool.com/earnings/call-transcripts/2025/10/22/tesla-tsla-q3-2025-earnings-call-transcript/；Tesla 官方 webcast 在 ir.tesla.com，我沒核對時間點）：
- 「Our world simulator for reinforcement learning is pretty incredible.」
- Tesla reality simulator 產生的影片與實際影片「looks exactly the same」，因此「a very powerful reinforcement learning loop」。
- 這是 CEO 的定性宣稱，沒有指標；Elluswamy 的長文也沒有保真度數字。

## 6. 與端到端策略的關係

- 同一篇長文的主軸是單一端到端網路：「the gradients flow all the way from controls to sensor inputs」[瀏覽器核對]。長文列的理由：人類價值難以寫成規則、感知與規劃的介面難定義、容易擴展到長尾、運算同質且延遲固定、符合 bitter lesson。世界模擬器與策略共用資料，方向相反（策略：狀態到動作；模擬器：狀態 + 動作到下一狀態），兩者接起來就是閉環。
- Q2 2026 財報會議：Elluswamy 說「It's the same end-to-end strategy that drives FSD, pixels in, controls out.」Musk：「It's photons in, controls out.」（[第三方逐字稿] https://www.fool.com/earnings/call-transcripts/2026/08/05/tesla-tsla-q2-2026-earnings-call-transcript/，通話日 2026-07-22。）
- Q1 2026 update letter（SEC 附件 99.1，[直讀] https://www.sec.gov/Archives/edgar/data/1318605/000162828026026551/exhibit991.htm）：FSD v14.3 把 RL 訓練階段升級以處理長尾邊緣情境，沒說 RL 是否在世界模擬器內進行（見第 14 節）。
- FSD 的堆疊演進與 data engine 見 `tesla-autonomy-stack.md`。

## 7. 2025-10 之後的進展

### 7.1 NeurIPS 2025（2025-11-30 至 12-08，San Diego）

Tesla 活動頁（[摘錄]，來源 https://www.tesla.com/en_ph/event/tesla-x-neurips，我讀到 403）：展位 #933；「Drive in 'Video Generation'」活動讓訪客握方向盤在 AI 生成環境中開車；Patrick Cho 的 spotlight 演講主題為「closed-loop simulation with real-time generative modeling」，12-03 15:45；Daniel Kurek 在 12-02 有機器人基礎模型的 expo 演講。無演講摘要內容。

### 7.2 ScaledML 2026（約 2026-02）

Elluswamy keynote「Building Foundational Models for Robotics at Tesla」；影片 https://www.youtube.com/watch?v=LFh9GAzHg1c（Matroid 頻道，2026-02-03 上傳）轉錄稿 [瀏覽器核對]：

- 17:33–18:14：world simulator 用「state 與 action 成對」的資料訓練，「given current video and current steering or pedal actions, it produces what the next video frames is going to look like」，再接上策略網路輪流推進。
- 18:14–18:23：兩個網路訓練方式不同，world 網路可用策略拿不到的特權資訊，所以能獨立驗證。
- 18:41–18:57：生成 8 路相機、36 fps、5MP，約一分鐘，跨相機一致。
- 20:06–20:42：重播舊失敗，新策略「deviates correctly away from the pedestrian」；可在任何片段注入對抗場景或不同運動。
- 20:56–21:20：大幅降低 test-time 算力就能即時，人可以用方向盤與踏板在全生成的畫面中開車。
- 21:48–22:30：端到端駕駛網路與模擬網路都是「foundational neural network for robotics」，「trained on common data across all of the robots」；同一影片生成網路「generalizes to generating indoor scenes for Optimus to walk around」，可把單一片段改成動作條件，選直走、左轉、右轉，生成結果正確反映動作。
- 22:42–22:50：也能做操作，例如開抽屜、拿起物品。
- 23:02–23:10：用生成式 world model 的代價是「you have to spend a lot of money」（半開玩笑）。

先前的線索（Korean X 摘要稱 5MP / 36 fps / 8 路 / 一分鐘以上）與上列一手內容相符。

### 7.3 CVPR 2026（2026-06-03，Denver）

- WDFM-EAI 工作坊官網 [直讀]：https://wdfm-eai.github.io/CVPR26/，Elluswamy「Building Foundational Models for Robotics at Tesla」，14:35–15:15（MDT）；無摘要。
- Tesla 活動頁 [摘錄]（例 https://www.tesla.com/en_pr/event/tesla-x-cvpr-2026）：展位 #255 有 Optimus；「Drive in 'Video Generation'」展示；Phil Duan（Director of Engineering）談端到端駕駛策略訓練；Elluswamy 在 Room 603 的演講預告為「這場演講將描述 Tesla 建構機器人基礎模型的原則與方法」。各語系頁面內容不完全相同，只有部分版本列出 video generation 展示。
- 官方影片：https://www.youtube.com/watch?v=i2hB_8BeueM（WDFM-EAI 頻道，2026-07-23 上傳）轉錄稿 [瀏覽器核對]。world model 段落與 ScaledML 2026 大致相同：
  - 21:09–21:46：world simulation 網路用與策略相同的資料集訓練，輸入狀態與動作、輸出下一狀態，與策略輪流推進；「applicable again for any robot」。
  - 22:01–22:22：8 路相機全生成，車輛從前相機經側相機到後相機，跨視角一致。
  - 22:40–23:26：夜間遛狗的失敗重播、讓右側車輛切入的對抗場景（見第 5 節）。
  - 23:40–24:09：同樣用於 Optimus，生成機器人在工廠內行走的影片，可動作控制（直走、左轉、右轉），用來「validate your software」與「close the reinforcement learning loop」。
  - 這場沒有講幀率與解析度；二手報導的「36 Hz」在本場轉錄稿中沒找到。

### 7.4 FSD v15 Reality View 與 Musk 的 world model 說明（2026-11-22）

Musk X 貼文 https://x.com/elonmusk/status/2124458557525397780 [瀏覽器核對，全文]：
- 「We've had a ~pixel-perfect world model since last year, which is critical for synthetic data generation.」
- 車上的「(much) smaller version」是 conditional mean-flow 模型，條件是近期一串 Tesla Universal Vision Encoder（UVE）特徵；這組特徵也接到「the 3B encoder model that produces the driving actions」。從 UVE 特徵分叉後跑一個獨立的約 1B 擴散模型：把上一張 reality-view 畫面加噪，再去噪成目前的視覺化。
- 每次輸出一小段影片：8 張影像、36 fps、UI 螢幕解析度；由半個 TRIP 引擎在每個 UVE 影格（18 Hz）執行，分散在 4 個週期。
- 延遲偏高是算力限制；沿 diffusion transformer 層交錯較新的 UVE 特徵可降約 35% 延遲。

同一串的下一則 https://x.com/elonmusk/status/2124459444620628193 [瀏覽器核對]：小型 decoder 移進 SRAM 後，SoC B 的三個 TRIP 只剩半個給這個 reality visualizer；TRIP 基本上只處理 8-bit 整數，softmax 要以模擬方式分 28 步執行；AI5 的算力約為 12 倍。

轉述貼文 https://x.com/tslaming/status/2124301719798731119 [瀏覽器核對，但屬二手]：把這項功能稱為「FSD v15」的「Reality View」，並引用 Musk 一句「real-time AI video generation (no gaming engine!) using just half of one AI4 TRIP accelerator」。這句 Musk 原貼文我沒找到；「v15」這個版本名也只見於轉述。

MeanFlow 的出處（開源對應）：論文 https://arxiv.org/abs/2505.13447（Geng、Deng、Bai、Kolter、He，2025-05-19，1 步生成）；Musk 貼文沒有引用這篇，兩者關係是我的對應，不是 Tesla 的聲明。

這顯示 Tesla 內部其實有兩個不同東西：雲端的生成式 world model（合成資料、評估）與車上的小型視覺化生成器（Reality View）。後者是把「看到的世界」畫出來，不等於可預測任意未來的模擬器（見第 11 節）。

## 8. Optimus

**同一套世界模擬器**
- Elluswamy 長文 [瀏覽器核對]：「The same video generation models also work for Optimus robots navigating the Tesla gigafactory.」附 Optimus 在工廠走動的模擬影片，以及「Different Optimus actions are accurately reflected in the world sim」。
- 2023 Q&A（[第三方逐字稿]，未逐句核對，24:57）：人形機器人「the same should apply」。
- ScaledML 2026（21:48–22:50）與 CVPR 2026（23:40–24:09）[瀏覽器核對]：同一影片生成網路能生成 Optimus 走動的室內工廠場景，可用直走、左轉、右轉控制；也示範開抽屜、拿物品；用途是驗證軟體與閉合 RL 迴圈。
- Optimus 版模擬器的輸入（幾路相機）、解析度、是否已實際用於 Optimus RL：一手沒有。

**從人類影片學習**
- Milan Kovac（Optimus 工程副總），2025-05-21，https://x.com/_milankovac_/status/1925047791954612605（[瀏覽器核對]）：「One of our goals is to have Optimus learn straight from internet videos of humans doing tasks…」已能把一大塊學習直接從人類影片轉移到機器人，**目前只有第一人稱視角**；下一步是第三人稱（隨機網路影片），並用真實或合成（sim / world models）世界中的自我對弈 RL 提升可靠度。
- Musk，2025-08-05（UTC）[瀏覽器核對]：原話在 https://x.com/elonmusk/status/1952763463295545482，回覆 Jim Fan（NVIDIA）談機器人 world model 很難的貼文（該貼文比較 Genie 3 的遊戲操控、FSD 只需避免接觸，並提到 GR00T Dreams）：「Tesla has this too for Optimus. As you say, it is essential for humanoid robot training.」之後 Sawyer Merritt 轉述為「Optimus robot has a world model for training」，Musk 再引用回「Only way to learn the world」（https://x.com/elonmusk/status/1952781209962201485）。Optimus world model 的內容沒有說明。
- Q4 2025 財報會議（2026-01-28，[第三方逐字稿] https://www.fool.com/earnings/call-transcripts/2026/01/28/tesla-tsla-q4-2025-earnings-call-transcript/）：Musk 稱 Optimus 是能「learn by observing human behavior」的通用機器人，「Even show it a video, it will be able to do that task.」；此通話沒有 world model / simulation 字眼。
- Q2 2026 財報會議（2026-07-22，同上 fool 逐字稿）：Elluswamy 說 Optimus 可以從觀察工廠工人學，也可用「the entire Internet of data that shows demonstrations」，再用少量高品質示範做 post-training，之後機器人自己嘗試的資料與 RL 迴圈補上體型差異。
- Q3 2026 財報會議（2026-10-21，[第三方逐字稿] https://www.fool.com/earnings/call-transcripts/2026/10/22/tesla-tsla-q3-2026-earnings-call-transcript/）：Musk 稱需要約 1 萬到 2 萬台機器人自我對弈（「Optimus Academy」），因為沒有像車隊那樣的資料來源；Elluswamy：「do a lot of self-play both in simulation and in the real world」、「Optimus has to learn by watching other people do task initially」。「simulation」是哪一種模擬（物理引擎或神經世界模擬器）沒說。

## 9. 專利

我用 Google Patents / Justia 搜尋，沒有找到 Tesla 名下與「動作條件未來影片生成 / 神經模擬器 / world model」直接對應的專利或公開申請。找到的相關者都屬於另一類（合成資料、參數化模擬）：

| 專利 | 內容 | 與 world model 的距離 | 來源 |
|---|---|---|---|
| US12020476B2 Data synthesis for autonomous control systems（原 DeepScale，優先權 2017-03-23，2024-06-25 核准） | 修改已蒐集的感測資料或模擬虛擬環境的感測資料來訓練模型；描述中 CNN/DNN/GAN 用於補雜訊或預測雷達資料，大量為物理式光線追蹤 | 遠：沒有以動作預測未來影片 | https://patents.google.com/patent/US12020476B2/en [直讀，只讀前 10 萬字元] |
| US20240378899A1 Vision-based system training with simulated content（2021-08-19 優先權，2024-11-14 公開） | 純視覺系統用「情境生成元件」依屬性（色彩、物件類型、天氣、車流）產生模擬影像與標註 | 遠：參數化／模板式，非學習生成的 world model | https://patents.google.com/patent/US20240378899A1/en [直讀，只讀前 10 萬字元，未讀請求項] |
| US20230385698A1 Generating training data for vision systems detecting moving objects（2023-05-19 申請） | 以雷達做 ground truth 訓練純視覺偵測 | 無關：真實資料 | https://patents.google.com/patent/US20230385698A1/en [直讀] |

一則二手報導稱 CVPR 2026 的演講「連結到一項專利」，我沒找到專利號，無法驗證（[線索]）。結論：與 world model 對應的專利「查不到」，不代表不存在（USPTO 申請有 18 個月公開延遲）。

## 10. 財報、股東會與 SEC 文件

| 場合 | 結果 | 來源 |
|---|---|---|
| Q3 2025 通話（2025-10-22） | Musk 提到 world simulator、reality simulator、RL 迴圈（第 5 節） | [第三方逐字稿] fool.com |
| Q3 2025 update letter（SEC 附件 99.1） | 無 world model / 模擬 / RL / 合成資料字眼；Cortex 81k H100 等效 | https://www.sec.gov/Archives/edgar/data/1318605/000162828025045861/exhibit991.htm [直讀] |
| 2025 股東會（2025-11-06） | 逐字稿（只掃描前 10 萬字元，共約 10.29 萬）未見世界模擬器、合成資料、RL；Musk 談 Optimus 需要大量訓練算力、可能數百億美元 | https://singjupost.com/teslas-2025-annual-shareholder-meeting-transcript/ [第三方逐字稿] |
| Q4 2025 通話（2026-01-28） | 無 world model；有 Optimus 從觀察與影片學習（第 8 節） | fool.com |
| Q4 2025 update letter（附件 99.1） | 無；fleet 每日可蒐集相當於 500 年以上連續駕駛資料；基礎模型用客戶與 Robotaxi 真實資料訓練 | https://www.sec.gov/Archives/edgar/data/1318605/000162828026003837/exhibit991.htm [直讀] |
| Q1 2026 通話（2026-04-22） | 逐字稿被付費牆擋住，沒讀到 | 見第 14 節 |
| Q1 2026 update letter | 僅「FSD v14.3 升級 RL 訓練階段」 | 附件 99.1 [直讀] |
| Q2 2026 通話（2026-07-22） | 無 world model / 模擬字眼；Optimus RL 與觀察學習（第 8 節） | fool.com |
| Q3 2026 通話（2026-10-21） | 無 world model；Optimus Academy、自我對弈、模擬 + 真實（第 8 節） | fool.com |
| 2026 股東會（2026-12-03） | 只有二手報導，內容為 Optimus 營收占比與量產時程；沒有找到世界模型相關發言 | [線索] notateslaapp |
| FY2025 10-K | 只確認有「用視覺技術訓練神經網路」「把自駕經驗用於 Optimus」的一般性描述與 Optimus 風險因素；沒找到 world simulator 字樣（全文未逐頁讀） | https://ir.tesla.com/_flysystem/s3/sec/000162828026003952/tsla-20251231-gen.pdf [摘錄] |

Q2 2026 的 update letter 沒有查；各季通話的 Tesla 官方 webcast 影片（ir.tesla.com）我沒有取得時間點，上表引文是第三方逐字稿。

## 11. 官方自己講的限制

- 2023 CVPR [瀏覽器核對]：架構是 work in progress、尚未出貨、仍在優化；需要大量算力做實驗。
- 2025 長文 [瀏覽器核對，全文]：開環預測 loss 不一定對應真實表現，這是建模擬器的動機；評估工作「tedious」，要花很大力氣才能讓評估指標有高訊雜比。全文沒有一致性、長時域漂移、模擬與真實差距的度量。
- ScaledML 2026 [瀏覽器核對]：重播時不重要的細節（例如停車標誌）可能不見，只要求重要細節正確；成本高（「you have to spend a lot of money」）。world 網路與策略分開訓練，是官方給的「獨立驗證」理由，但沒有給驗證結果。
- 即時性的條件：要靠調整 test-time 算力才能即時（隱含品質與速度要取捨），沒有量化。
- Reality View [瀏覽器核對]：Musk 自述「the latency is a bit high due to compute constraints」，可再降約 35%；車上只分到半個 TRIP，TRIP 只支援 8-bit 整數、softmax 要分 28 步模擬執行（第 7.4 節）。外界評論指出 Reality View 是重建眼前環境，不能證明有預測任意未來的通用物理模擬（[線索]）。
- 一位旁觀者提到模擬的車流與原片略有不同（[線索]，非 Tesla 說法）。
- 結論：官方沒有公開任何一致性、漂移、保真度量化或「模擬分數與實車表現相關性」的資料；Musk 的「looks exactly the same」只是主觀陳述。

## 12. 開源對照

先備說明：與 `visual-world-models.md`（以下稱 VWM）、`world-models-for-amr-navigation.md`（NAV）、`driving-world-models-for-planning.md`（DRV）已記錄的項目重疊處只引用，不重做；新增項目另附一手出處（論文摘要頁或 GitHub API，2026-12-09 查）。

| Tesla 公開的能力 | 最接近的開源方案 | 一手證據 | 差距 |
|---|---|---|---|
| 動作條件、多相機未來影片生成（8 路，24 fps，6 分鐘以上） | **NVIDIA OmniDreams**：Cosmos 擴散模型再訓練於 2.1 萬小時駕駛資料，自迴歸即時生成多相機影片，條件為一張起始影格、文字、每影格粗略 HD 地圖與軌跡位姿 | arXiv 摘要頁 https://arxiv.org/abs/2606.03159 [直讀]；repo https://github.com/nv-tlabs/omni-dreams（Apache-2.0，377 stars，README 稱 multi-camera、real-time；權重在 HF，gated）；後訓練最低需 8 張 Ampere/Hopper GPU 的單節點 | 條件是地圖與軌跡，不是策略即時輸出的低階控制；解析度與幀率 README 未載明；訓練資料不是 fleet 規模。Cosmos-Predict2.5 / Transfer 另見 VWM 第 1 節；Vista、Epona、Drive-WM 見 VWM 第 3 節（多為前視或較低解析度） |
| 閉環評估（策略在生成環境中跑） | OmniDreams 與 Alpamayo 1 策略、AlpaSim 協調器閉環（摘要）；ReSim（DRV 2.14，單前視） | 同上 arXiv 摘要；ReSim 見 DRV | 社群沒有公認的生成式閉環基準（DRV 第 4 節）；Bench2Drive-R 宣稱開源但查無 repo（DRV 2.15） |
| 重播失敗、注入對抗與罕見情境 | **Cosmos-Drive-Dreams**：多視角、時空一致的合成駕駛資料，用來補長尾（3D 車道線、3D 偵測、策略學習），稱開源工具、資料集與權重 | https://arxiv.org/abs/2506.09042 [直讀摘要頁]（2025-06-10；repo 名稱我猜 `nvidia-cosmos/cosmos-drive-dreams` 為 404，實際位置未確認） | 它是「從控制輸入生成」，不是「對指定歷史片段做反事實展開」；後者開源未見明確等價物 |
| 以世界模型做 RL（超人表現） | 開源有潛空間 / 影像 world model RL：DreamerV3、DIAMOND 等（NAV 2.5、VWM 第 2 節）、Think2Drive、Raw2Drive（DRV 2.12–2.13） | 見各筆記 | 像素級、fleet 規模、與真實策略聯合的 RL：開源沒有對應物 |
| 即時（調整 test-time 算力） | OmniDreams 即時；Matrix-Game 系列等（VWM 第 1 節） | 同上 | Tesla 的 24 fps、8 路同時的算力與延遲未公開，無法比較 |
| Generative Gaussian Splatting（約 220 ms，可與端到端聯合訓練） | **DrivingForward**：前饋 3DGS，環景輸入、即時重建（AAAI 2025）；DRV 提到 NAVSIM v2 pseudo-simulation 用 3DGS 預產合成觀測 | https://arxiv.org/abs/2409.12753 [直讀摘要頁；程式碼狀態摘要頁未確認] | 「與端到端 AI 聯合訓練、可建模動態物體、不需初始化」三者合一，我沒找到開源對應 |
| 車上輕量生成（約 1B 擴散，conditional mean-flow，UVE 特徵為條件） | MeanFlow 一步生成 | https://arxiv.org/abs/2505.13447 [直讀]（ImageNet 256x256 一步 FID 3.43） | 只有演算法，沒有「以感知特徵為條件、車內即時跑影片」的開源實作；UVE 本身無公開 |
| 從人類第一人稱影片學習（Optimus） | **EgoMimic**：用 Aria 眼鏡第一人稱影片 + 3D 手部追蹤與機器人示範共訓；摘要稱多一小時人類手部資料勝過多一小時機器人資料 | https://arxiv.org/abs/2410.24221 [直讀摘要頁；程式碼未確認] | 臂式操作，非全身人形步行；第三人稱隨機網路影片轉移開源沒有成熟方案 |
| 用影片世界模型生成合成機器人資料 | **DreamGen / GR00T-Dreams**：影片世界模型產生「neural trajectories」，以逆動力學或 latent action 補動作；人形機器人在只有單一任務遙操作資料下做出 22 個新行為 | https://arxiv.org/abs/2505.12705 [直讀]；repo https://github.com/NVIDIA/GR00T-Dreams（Apache-2.0，634 stars，最後 push 2025-10-24） | 屬 NVIDIA 產品線，與 Tesla 做法不同，但最接近「世界模型當機器人資料來源」 |
| 室內走廊導航 world model（Optimus 走廠區） | NWM、ReL-NWM、LiteNWM 等（NAV 第 2、4 節） | 見 NAV | Tesla 版本的規格未公開，無法對照 |
| 單一端到端網路含中間可讀 token | LAW、SSR、Epona 等（DRV 第 2 節） | 見 DRV | 長文（第 2 個挑戰「可解釋性」）說端到端模型可輸出可解讀的中間 token，以 Generative Gaussian Splatting 與影片為根據的自然語言推理為例，推理的小版本已在 FSD v14.x 上跑（第 5 節第 5 項）[瀏覽器核對]；長文沒給這些 token 的架構細節，無法與開源方案逐項比 |

**開源界沒有對應物（或我查不到）的能力**：(1) fleet 規模（每天約 500 年駕駛）資料訓練的 8 路高解析長時域世界模型；(2) 與策略聯合 RL 的像素級閉環；(3) 與端到端模型聯合訓練的 generative Gaussian splatting；(4) 車上即時生成並共用感知編碼器特徵；(5) 對真實失敗片段做反事實重播的標準化工具。

## 13. 對 AMR 的啟示（全節為推測）

前提：數台機器人、室內外、1 至 4 台 RealSense 加前後 2D LiDAR、Jetson Thor、ROS 2 Nav2。Jetson Thor 的官方算力與記憶體數字見 [world-models-for-amr-navigation.md](world-models-for-amr-navigation.md) 第 4 節；world model 在 Thor 上沒有一手實測，下列「搬得動」都需要實測。

**可借用**
1. **用 world model 當閉環評估與失敗重播工具，而不是即時規劃器**（推測）。Tesla 的核心使用情境是離線評估與資料生成，不要求上車即時。AMR 可在工作站 GPU 上離線跑，輸入實際 bag 的起始影格與歷史動作，比較不同 Nav2 參數或策略的反事實結果。驗證：選 10 段已知失敗（卡角落、玻璃、人群），用 NWM 類或 Cosmos 類模型重播，看生成的結果是否與實際失敗一致、換參數後的預測是否合理；一致率低就放棄。
2. **「同一份資料訓練策略與模擬器」的資料設計**（推測）。AMR 錄 bag 時同步存影像、里程計、cmd_vel，格式對齊後即可兩用。驗證：確認 rosbag 內影像、動作、時間戳對齊誤差小於一個控制週期。
3. **單相機起手、再擴到多相機**（推測）。Tesla 8 路是為了環景；RealSense 單前視加 LiDAR 的導航 world model 已有開源（NAV）。驗證：先在 NAV 第 7 節的最小實驗做，單相機結果不行就不必擴相機。
4. **訓練時用 world model、部署時丟掉**（推測）。這是 Skytopia（NAV 2.12）的思路，與 Tesla 在車上只留策略 + 小型視覺化模型的分工類似。驗證：比較有無 world model 輔助訓練的策略在同一批 bag 重播中的偏離程度。
5. **人類影片學習**（推測）。操作員用手機或頭戴相機錄示範，與 Kovac 的「第一人稱影片先行」同構。驗證：EgoMimic 類方法能否在你的場景用不到 1 小時人類影片就讓策略改善；第三人稱網路影片遷移我認為短期不可行。

**搬不動**
1. **fleet 規模資料**：Tesla 每天約 500 年駕駛資料；數台 AMR 一天的資料量差好幾個數量級（推測，未量化）。結果是無法從頭訓練高保真多相機世界模型，只能微調開源權重（OmniDreams 後訓練最低 8 張 Ampere/Hopper GPU 單節點，已超出單台 Thor）。驗證：以 NWM 類小模型在自己的 10 小時資料上微調，看 held-out 預測品質。
2. **8 路 24 fps 即時生成與像素級 RL**：算力與延遲 Tesla 都沒公開；用 Thor 同時跑模擬與策略我認為不可行（推測）。驗證：量測 Cosmos / OmniDreams 在 Thor 上單路 720p 的每影格時間。
3. **信任度**：Tesla 沒有公開保真度與模擬—實車相關性的資料；AMR 若用生成式模擬做上線決策，要自己建立這個相關性。驗證：以 20 組以上的真實試驗與模擬結果算相關係數（可參考 NAVSIM v2 報告的模擬—閉環 R² = 0.8，見 DRV 第 4 節），低於門檻只用於找問題、不用於放行。
4. **室外、車速與玻璃等 AMR 特有分佈**：Tesla 的資料是道路；AMR 的低速、人群與反光面在開源駕駛模型中分佈差距大（DRV 第 6 節已論述）。

## 14. 查不到或互相矛盾

**互相矛盾**
1. **幀率與時長（已解決）**：長文的 24 fps、6 分鐘以上是降低 test-time 算力的即時版；ScaledML 2026 的 36 fps、5MP、約一分鐘是完整品質的生成（長文也有一段「minute-long rollout」）。Reality View 的 36 fps 是車上另一個小模型（第 7.4 節）。三者都已 [瀏覽器核對]。
2. **ICCV 演講標題（部分解決）**：Elluswamy 貼的 ICCV 全程影片畫面標題是「Building an Autonomous Future」[瀏覽器核對]；「Building Foundational Models for Robotics at Tesla」是 ScaledML 2026 與 CVPR 2026 的標題。ICCV 官方工作坊頁仍無標題。
3. **Optimus 學習影片視角**：Kovac 原貼文是第一人稱；有二手文章寫成第三人稱，與原貼文矛盾，以原貼文為準。
4. **2023 說「未出貨」與 2026 說「去年就有像素完美的 world model」**：未見 Tesla 對「何時從研發變成可用」的一手說明。
5. **Musk 2025-08 的「Optimus world model」（已解決）**：原話是回覆 Jim Fan 談機器人 world model 的貼文；「Optimus 從人類影片學到任務」是 Sawyer Merritt 轉述時加上的（第 8 節，[瀏覽器核對]）。
5a. **相機數**：長文講策略輸入時寫「7 cameras」，同一篇的模擬器示範與 2023、2026 的演講都說 8 路。可能是策略不用其中一路（推測），一手沒有解釋。

**查不到**
6. 世界模擬器的解析度、參數量、架構（擴散 / 自迴歸 / 其他）、訓練資料量、訓練與推論算力：一手均無。
7. ICCV 2025 全程影片（X 原生影片）的內容與問答：沒有逐字稿，未核對。長文全文已核對。
8. ScaledML 2026 與 CVPR 2026：已讀 YouTube 轉錄稿中 world model 相關段落（自動字幕）；投影片未取得，其他段落未逐句讀。
9. Optimus 版世界模擬器的規格、Optimus 是否已在世界模擬器內做 RL：一手無。
10. Q3 2025 通話的官方 webcast 時間點；Q1 2026 通話逐字稿（付費牆）；Q2 2026 update letter；2026 股東會逐字稿。
11. 與 world model 對應的 Tesla 專利：查不到（見第 9 節）；專利公開有延遲，不能推論不存在。
12. 「AI Day 2021 / 2022」的模擬與 NeRF 相關內容：本次未重新查證，由 `tesla-autonomy-stack.md` 負責。
13. 10-K 全文：只讀到搜尋摘錄，沒有逐頁檢查 Item 1 / 1A 有無模擬相關措辭。
14. OmniDreams 的實際推論幀率與解析度；Cosmos-Drive-Dreams 的實際 repo 位置；DrivingForward、EgoMimic 的程式碼狀態：本次沒查。
15. 「3B」「約 1B」已在 Musk 原貼文核對（第 7.4 節）。仍查不到：Musk「half of one AI4 TRIP accelerator」那句的原貼文；「FSD v15」版本名的官方出處。

## 15. 出處清單

一手（Tesla 與其人員、SEC、官方活動頁）
- CVPR 2023 WAD keynote 頁：https://cvpr.thecvf.com/virtual/2023/23489 、 https://cvpr2023.thecvf.com/virtual/2023/workshop/18447 、 影片 https://www.youtube.com/watch?v=6x-Xb_uT7ts
- ICCV 2025 WDFM-AD：https://wdfm-ad.github.io/iccv25
- CVPR 2026 WDFM-EAI：https://wdfm-eai.github.io/CVPR26/ ；Tesla 活動頁 https://www.tesla.com/en_pr/event/tesla-x-cvpr-2026 ；影片 https://www.youtube.com/watch?v=i2hB_8BeueM
- NeurIPS 2025 Tesla 活動頁：https://www.tesla.com/en_ph/event/tesla-x-neurips
- Elluswamy：https://x.com/aelluswamy/article/1981644831790379245 、 https://x.com/aelluswamy/status/1981644831790379245 、 https://x.com/aelluswamy/status/1981649758465994815 、 https://x.com/aelluswamy/status/1981742083129159687
- Kovac：https://x.com/_milankovac_/status/1925047791954612605
- Musk：https://x.com/elonmusk/status/2124458557525397780 、 https://x.com/elonmusk/status/2124459444620628193 、 https://x.com/elonmusk/status/1952763463295545482 、 https://x.com/elonmusk/status/1952781209962201485
- Elluswamy 其他演講影片：ScaledML 2026 https://www.youtube.com/watch?v=LFh9GAzHg1c ；ICCV 2025 全程影片 https://x.com/aelluswamy/status/1981760576591393203
- SEC：Q3 2025、Q4 2025、Q1 2026 附件 99.1（連結見第 10 節）；10-K https://ir.tesla.com/_flysystem/s3/sec/000162828026003952/tsla-20251231-gen.pdf
- 專利：https://patents.google.com/patent/US12020476B2/en 、 https://patents.google.com/patent/US20240378899A1/en 、 https://patents.google.com/patent/US20230385698A1/en

第三方逐字稿（官方活動的轉錄）
- 2023 keynote：https://ceointerviews.ai/interview/721771/（已用 YouTube 轉錄稿核對，見第 3 節）
- 財報會議：fool.com 的 Q3 2025、Q4 2025、Q2 2026、Q3 2026 逐字稿（連結見正文）
- 2025 股東會：https://singjupost.com/teslas-2025-annual-shareholder-meeting-transcript/

線索（二手，未作為結論依據）
- Humanoids Daily：https://www.humanoidsdaily.com/news/tesla-ai-chief-details-unified-world-simulator-for-fsd-and-optimus 、 https://www.humanoidsdaily.com/news/abundance-and-the-bitter-lesson-ashok-elluswamy-outlines-tesla-s-unified-ai-future
- NextBigFuture、Medium（byaman019）、Teslarati、36Kr、questforai 部落格、各 X 轉述貼文

開源對照用的一手
- OmniDreams：https://arxiv.org/abs/2606.03159 ；https://github.com/nv-tlabs/omni-dreams
- Cosmos-Drive-Dreams：https://arxiv.org/abs/2506.09042
- DrivingForward：https://arxiv.org/abs/2409.12753
- EgoMimic：https://arxiv.org/abs/2410.24221
- DreamGen：https://arxiv.org/abs/2505.12705 ；https://github.com/NVIDIA/GR00T-Dreams
- MeanFlow：https://arxiv.org/abs/2505.13447
