# 視覺基礎模型特徵做 AMR 感知任務，能否改用 C-RADIOv4

調查日期：2026-12-09。範圍：CLIP／SigLIP／DINO（v1/v2/v3）／SAM（1/2/3）的特徵或輸出用在移動機器人感知（變化偵測、人跟隨與 ReID、開放詞彙偵測分割、物體關係、深度、異常／keyframe／檢索、移動操作），逐篇評估能否換成 C-RADIOv4 的對應頭。導航、語意地圖、VLN、VPR、可通行性、探索不在本文（見 `vfm-features-for-navigation.md`）。

規則：只採一手來源（論文、官方 repo／README、model card、官方文件）。二手整理只當線索，追不到一手的就標「未追到」。我只讀了 arXiv 摘要頁或 HTML 全文的部分，每條都寫了讀到哪一層（「摘要」＝只讀摘要頁；「全文」＝讀了 HTML 內文，但 WebFetch 單次只回前約 10 萬字，長文後段可能沒讀到）。推測一律標「推測」並寫驗證方式。

不重做的內容：RADIO 本身的機器人用法、10 種用途表、Jetson 的 NGC 吞吐數字，見 `c-radio-for-amr.md`（下稱 [CR]）；nvblox 見 `nvblox-for-amr.md`；現行物體 scene graph 見 AMR repo `docs/SCENE_GRAPH.md`（`origin/main`，下稱 [AMR]）。

## 0. 結論摘要

1. 沒有任何一篇一手來源直接用 C-RADIO（任何版本）做本文七個題目。所有「能否替換」都是推測，證據只來自 C-RADIOv4 技術報告的基準（SPair 對應、Probe3d 深度、SA-Co 分割）與 [AMR] 自己的重播數字。
2. #112 物體搬走：最有用的新做法是「視角式缺席檢查」（FOUND-IT++：把快取的物體框投到現在的畫面，該看得到卻沒偵測到就判消失，實機 20/20 抓到），與現行 TSDF 投票是不同機制，可並行。它用的是 SAM3 文字提示；C-RADIOv4 換掉 SAM3 的 vision encoder 後 SA-Co 平均 cgF1 54.1 掉到 40.3–44.7，所以不保證等價，要實測。DINOv3 patch 配對式（OASIS-Map、SceneDiff）可用 `dino_v3` 頭近似，同樣無人量過。
3. #32 人跟隨：沒有 SAM2 跟人的輪式室內實機論文；SAM2 在 Jetson AGX Orin 只找到論壇一則約 2 FPS（PyTorch，模型大小未寫）；凍結 DINOv2／CLIP 做 ReID 在零樣本表上很弱（mAP 平均 0.7–2.0%，SigLIP2 約 6.7%）。C-RADIOv4 沒有 SAM2 對應頭（只有 SAM3）。建議以深度＋LiDAR 連續性為主，外觀特徵只當輔助。
4. 開放詞彙偵測分割：現行「C-RADIO 詞表分割」是固定詞表，其他方法（YOLOE、NanoOWL、Grounding DINO 1.5 Edge、SAM3）是自由文字或提示式。Jetson 上有一手速度的只有 NanoOWL（AGX Orin 25–95 FPS，僅 image encoder）與 NanoSAM（AGX Orin 8.1 ms 全流程）；SAM3 與 Grounding DINO 在 Thor／Orin 沒有官方速度。
5. #102 關係邊：所有找到的機器人場景圖（ConceptGraphs、OpenSplatGraph、Relational Scene Graphs）都用「3D 幾何規則或框 IoU 提候選，再由 LLM／VLM 標關係」，沒有一篇用 CLIP／SigLIP 特徵直接判 on/under/near；Open3DSG 明講 CLIP 類方法不適合關係預測。結論：on/under/near 用幾何，不需要 C-RADIO 特徵。
6. 深度：DINOv2 骨幹的 Depth Anything V2／3 有 Jetson 一手數字（Depth Anything V2 ViT-S 微調後 TensorRT BF16：AGX Orin 19.9 FPS、Thor 52.6 FPS，4 張一批、輪式 RoboMaster）。玻璃／反光：單目深度模型在透明物體上也不穩（LayeredDepth：最佳現成模型 70.43%）；AnchorD（DA3-Mono＋感測器深度因子圖）是目前最直接的補救，但無 Jetson 數字。C-RADIOv4 的深度只有線性探針數字，沒有可輸出公制深度的證據，不建議換。
7. 異常／keyframe／檢索：只有「DINOv2 patch 最近鄰」「DINOv2 相鄰幀餘弦分段選 keyframe」「CLIP 新穎度重排視角」這類類比證據，皆非輪式實機；ReMEmbR 家族存的是文字或 Cosmos-Embed1 向量，沒有 SigLIP／RADIO 影像向量的證據。
8. 授權要注意：YOLO-World GPL-3.0、YOLOE AGPL-3.0、Depth Anything V2 Base/Large 與 DA3 Large/Giant 是 CC-BY-NC-4.0、DINOv3 有專屬授權、SAM3 是 SAM License（需 HF 申請）。
9. 建議先試（第 5 節）：(1) #112 視角式缺席檢查＋dino_v3 patch 差異，在 B1 的 9 個搬走物體上與 TSDF 的 1/9 比；(2) 玻璃／反光深度：Depth Anything V2-S／DA3-Small＋AnchorD 式融合，先在 Thor 量速度；(3) #32 先量 sim／bag 上 dino_v3／siglip2-g 人框特徵當輔助 ReID 的換人率，SAM2 暫不採用。
10. 查不到或互相矛盾的清單見第 6 節。

## 1. C-RADIOv4 替換的共通前提

下面「對應頭」欄都依這幾點判斷，均為一手：

- C-RADIOv4 的 teacher 是 SigLIP2-g、DINOv3-7B、SAM3，SO400M 約 431M 參數，輸入 256–2048 px、每 16 px 一個 patch，授權 NVIDIA Open Model License（可商用）。HF card 輸出 `summary` 與 `features`（形狀 `(B,T,D)`），card 沒有寫 adaptor 名稱與取法 [HF]。`siglip2-g`／`dino_v3`／`sam3` 這三個頭名稱來自 [CR]／AMR repo，我沒在原始碼重新確認（見第 6 節）。
- SAM3 那條線不是「輸出特徵的頭」：技術報告寫 C-RADIOv4 讓核心視覺模型可以取代 SAM3 的 Perception Encoder，SAM3 的 decoder 保持不動；Table 5 的 SA-Co/Gold 實例分割 cgF1 平均：SAM3 54.1、C-RADIOv4 H-G 44.7、H-VDT8 43.7、SO400M-G 41.4、SO400M-VDT8 40.3；最差的子集是 fg_sports_equipment（SAM3 65.5 對 SO400M 38.4）與 wiki_common（42.5 對 22.2）[TR]。示範程式在 `mranzinger/sam3-radio`（SAM License，README 沒有 RADIO 用法與速度，細節在 demo 檔，我沒讀）[SR]。技術報告的圖只展示影像文字提示，沒有影片追蹤的量測（我讀到的範圍內），所以「用 C-RADIO 做 SAM3 影片追蹤」沒有證據。
- 沒有 SAM1／SAM2 的對應頭：技術報告只提 SAM3（並說舊版 RADIO 曾支援 SAM adaptor）[TR]。
- 對應與幾何：C-RADIOv4-H 的 SPair 60.57、NAVI 63.44；Probe3d 深度 85.55、法向 61.70；SO400M 為 60.01、62.44、85.29、61.91（Table 4；表頭五欄只有四個值，我依 Table 1 對照判斷欄位，見第 6 節）[TR]。C-RADIOv3-H 的深度 86.18 還比 v4-H 高 [TR]。
- patch 大小：DINOv3 是 /16 [D3]，DINOv2 是 /14 [D2]，C-RADIOv4 是 /16 [HF]。拿 DINOv2 的下游方法換 `dino_v3`，patch 格子大小不同，任何要在 patch 上做配對的方法都要重新量。16 px 以下小物體會漏是 [AMR] 已記的限制。
- 「不用重訓」的判斷：只吃凍結特徵、沒有可學習模組的方法（最近鄰、餘弦相似度、平均池化）換特徵不用重訓；有訓練好的 head／cross-attention 的方法（Robust SCD、Depth Anything 的 DPT）特徵空間變了就必須重訓。這是推測，驗證方式列在各條。

證據強度標記（兩個維度，總表以「原方法／替換」寫成 X／Y）：
- 原方法：實機輪式室內、實機其他（四足、無人機、固定臂）、模擬或離線。
- 替換（C-RADIO）：B＝有同類 C-RADIO 基準的間接證據；C＝只有其他 VFM 類比；D＝完全沒有。

## 2. 場景變化偵測與物體搬移／消失（#112）

現況對照：[AMR] 用 Khronos 式 mask 內外投票刪點，加 nvblox TSDF 投票（看穿的格子刪點、點刪光的節點移除）；#112 的 9 個搬走物體只抓到 1 個。

### 2.1 Khronos（MIT-SPARK）
- 任務：動態環境時空 SLAM，含短期動態與長期變化偵測。來源：[KH]（全文，部分）、repo README。
- 模型與特徵：變化偵測本身是幾何的：用「射線庫」檢查某片段上的點是否落在先前已觀測的自由空間，沒有學習式描述子；語意前端在真機用 OneFormer，消融用 SAM＋CLIP 開放詞彙分割。論文沒提 DINO。
- 實機：Clearpath Jackal（輪式，RealSense D455）與 Spot；運算是 i7-12700H 筆電 CPU、32 GB RAM（沒用 GPU 數字）。
- 速度：active window 每幀約 45.5 ± 9.2 ms；變化偵測與整併每次小於 100 ms。[AMR] 實測 Thor 約 2 幀/s、RAM 峰值 19.2 GB（[AMR] 已寫，與論文筆電數字不同機器，不可直接比）。
- 數字：Table I 4D 變化偵測 Apartment（真值位姿）precision 31.3、recall 69.1；Office 24.5／54.2。Jackal mezzanine：precision 87.0、recall 66.7。F1 欄與 P/R 的調和平均對不上，見第 6 節。
- 程式碼：ROS 2 版 2025-10 釋出，BSD-3-Clause，在 Ubuntu 24.04＋Jazzy 測過，README 自述「不穩定、功能未完備」；語意推論需 TensorRT（閉集），否則只剩開放集。
- 對應 C-RADIOv4：不適用（變化偵測不用特徵）。前端分割可換成 C-RADIO 詞表分割，[AMR] 已經這樣做。

### 2.2 FOUND-IT++（MIT-SPARK，2026-10，最相關）
- 任務：階層場景圖上的找物、抓取、歸位，含「物體消失／新增」偵測。來源：[FI]（全文）。
- 怎麼偵測：消失：把快取物體框的角點投到現在的相機畫面，判斷「應該看得到」；對應該看得到的物體，用物體標籤對當前 RGB 跑 SAM3，沒偵測到就判消失（沒報門檻）。新增：只看上次查詢之後的 submap，用 Perception Encoder 嵌入對查詢文字做餘弦排序，已顯示過的幀去掉，再依序跑 SAM3，第一次沒偵測到就停。
- 模型：SAM3（文字提示）、Perception Encoder（PE-L14 預設）、VGGT-Ω（256 px）；單目未校正 RGB。
- 實機：Cobot Magic 移動操作機器人（論文沒寫底盤型態，但用輪編碼器里程計，推測是輪式）；10 個任務、5 個場景、20 個物體、每場景交換兩個物體。消失 20/20、新增 18/20；兩次失敗是被移動的物體沒找到。
- 速度：論文說在 Jetson Thor 即時跑，但只給一個 Thor 數字：單次物體查詢約 100 ms；FPS（預設 8.2、純幾何 19.5）是 RTX 3090 的 Replica 數字，不是 Thor。session 約 520 MB。
- 限制：3RScan 110 組場景對的變化偵測 recall 0.408、precision 只有 0.064（大型家具被切成多個物體造成假變化）。
- 程式碼：摘要連結 MIT-SPARK/FOUND-IT；內文同時寫「發表後釋出」，授權未寫（見第 6 節）。
- 對應 C-RADIOv4：
  - 「文字提示偵測」換成 C-RADIO：兩條路。(a) `sam3` 路徑：用 sam3-radio 換掉 SAM3 的 vision encoder，decoder 仍是 SAM3，SA-Co 掉 10–14 分（[TR]），且要額外跑 848M 參數的 SAM3 [S3repo]；(b) 用 [AMR] 現成的 C-RADIO 詞表分割／`siglip2-g` patch 對文字的相似度，在「該看得到」的投影框內判斷標籤是否存在。(b) 零額外模型，但詞表固定、16 px 以下漏偵測（[AMR] 已記），而且 FOUND-IT++ 的消失偵測沒有 (b) 這種詞表固定的前提。
  - 可否直接替換：(b) 可以不重訓，但「等價於 SAM3 文字提示」是推測。驗證：見第 5 節實驗 1。
  - 注意誤報來源：被遮擋、視角太斜、光照；論文自己的 3RScan 數字 precision 0.064 說明要有「該看得到」的幾何檢查（深度遮擋、距離、視角），我們有 nvblox TSDF 可做這件事（推測）。

### 2.3 OASIS-Map（Oxford，2026-07，arXiv 2607.14899）
- 任務：多 session 建圖的物體層級變化偵測（取代／出現／消失）。來源：[OM]（全文）。
- 模型：DINOv3 patch 特徵做 patch 級語意對應、SAM2 產 RGB keyframe 的實例 mask、Depth Anything 3 當沒有原始深度時的深度；沒用 CLIP，沒提 DINOv2。（DINOv3 的尺寸我沒讀到。）
- 實機：論文未指名機器人；資料是 3RScan、自錄 Car Park（量化）、Market（定性）。運算：RTX 4090。
- 速度（每 keyframe）：DINOv3 抽取約 10 ms、偵測分割約 100 ms（10 個物體）、TSDF 約 50 ms、對應約 10 ms、射線投射約 100 ms；Car Park 276 keyframes、約 3 fps；GPU 記憶體小於 10 GB。
- 數字：Car Park 替換物 precision 0.924、recall 0.732、F1 0.783；靜態 0.736；出現／消失 0.592。3RScan 搬移物 3D 變化偵測 precision 0.699、recall 0.236、F1 0.353。
- 程式碼：無（只有專案頁）。
- 對應 C-RADIOv4：`dino_v3` 頭。可否直接替換：推測可以（C-RADIO 的 dino_v3 頭由 DINOv3-7B 蒸餾；SPair 60.57 顯示對應能力不弱，但沒有與原 DINOv3 同尺寸頭對比的數字，[TR] 未報 DINOv3 的 Probe3d 於同表）。是否要重訓：不用（只用餘弦匹配）；風險是 16 px 對應的粗細與蒸餾後特徵的噪音。驗證：同一批前後 keyframe 配對，比 dino_v3 頭與 backbone 特徵對 patch 匹配的 recall。
- 注意：和 topics 清單裡的「OASIS」（arXiv 2610.30589，Beihang）是不同論文，見第 6 節。

### 2.4 FOCUS（2026-10，arXiv 2610.05639）
- 任務：細粒度開放詞彙變化偵測（半靜態場景）。來源：[FO]（全文）。
- 模型：DART（建在 SAM3 上）產實例 mask、TAP 精修並產生描述、SBERT 把描述轉語意嵌入；沒用 CLIP／DINO。
- 實機：模擬 Isaac Sim 5.1 的 Clearpath Husky（輪式）；真實資料是 TorWIC（RealSense D435i，只含移除）。運算 RTX 5090；Jetson 未提。
- 速度：參考建圖 TorWIC 0.6 s/幀、再訪 0.27 s/幀；變化過濾每物體觀測 0.2 ms。
- 數字：物體替換 F1 0.20 → 0.84（對機率基線）；TorWIC 體素級 F1 0.75／0.79／0.85／0.81。程式碼：未列。
- 對應 C-RADIOv4：`sam3`（路徑同 2.2）；它的特徵是文字描述的 SBERT 向量，不是視覺特徵，C-RADIO 特徵幫不上。優先度低。

### 2.5 Where Did I Leave My Glasses?（arXiv 2509.19851）
- 任務：半靜態辦公室找物，邊探索邊更新物體地圖。來源：[WG]（全文，部分）。
- 模型：SAM 分割、CLIP 做視覺特徵與標籤；LLM 給物體靜止性先驗與相關度（模型未指名）。
- 實機：Hello Robot Stretch 3（輪式）、Orbbec Femto Bolt RGB-D、HybVIO；兩間辦公室加一間廚房；機器人無線連到 RTX 4090 工作站（沒有板載運算）。
- 速度：100 個物體時地圖更新平均 0.2 s。數字：偵測 95% 的地圖變化、效率比隨機／巡邏高 29% 以上。程式碼：專案站有影片，未見程式碼連結。
- 對應 C-RADIOv4：CLIP → `siglip2-g` 頭。推測可直接換（同為圖文對齊空間，且 [AMR] 已量過 C-RADIO 對 YOLOE＋SigLIP2 的差異）；需要驗證的是 mask 平均特徵與 CLIP 特徵在「是否同一物體」門檻上的分佈不同，門檻要重調。

### 2.6 REACT（Aalto，IROS 2025，arXiv 2503.03412）
- 任務：可更新 3D 場景圖，物體節點重定位。來源：[RE]（全文）。
- 模型：EfficientNet-B2（224×224）以 FaceNet 式三元組損失訓練的實例嵌入，不是 VFM。
- 實機：Hello Robot Stretch 2（輪式）、Astra 2 RGB-D、2D LiDAR＋SLAM Toolbox；運算是筆電 i7-11800H＋RTX 3070 Mobile（無 Jetson）。
- 速度：嵌入約 11 ms／mask（13 個 mask 峰值約 200 ms）；整體 3–4 Hz（0.025 m 解析度）；配對 86.99 FPS（SuperGlue 4.45）。
- 程式碼：github.com/aalto-intelligent-robotics/REACT（論文寫「將釋出」，repo 是否公開我沒確認，授權未讀）。
- 對應 C-RADIOv4：不是 VFM；可比較的是「用 dino_v3 池化特徵取代 EfficientNet 嵌入做同物體配對」。[AMR] 的 `graph.consolidate` 已用 dino_v3 外觀特徵整併節點，所以這是現有做法，不需新增。

### 2.7 SceneDiff（arXiv 2512.16908）
- 任務：多視角物體變化偵測（新增／移除／移動）基準與免訓練方法。來源：[SD]（全文）。
- 模型：π3（位姿、深度）、SAM（區域 mask）、DINOv3（預設語意／外觀特徵；消融 DINOv2、DINOv1，作者說 DINOv3 在物體層級最好）；不用 CLIP。
- 實機：只有 UFACTORY xArm 7 固定機械臂整理桌面示範，非移動機器人。
- 速度：A40 GPU，每個序列對 159.4 s（VLM 基線 30.5 s）；主要成本是 SAM 每張約 4 s。離線，不即時。
- 數字：相對 AP 提升 53.0%（多視角）、30.6%（雙視角）；350 組影片對。強光變化會增加假陽性。程式碼：論文寫「將公開」。
- 對應 C-RADIOv4：`dino_v3` 頭。可直接替換（推測，免訓練）；但離線 159 s/對不適合機上，用途是離線評估與當 #112 的對照基線。

### 2.8 Robust Scene Change Detection（Lin 等，arXiv 2409.16850）
- 任務：影像對的變化偵測（視角不同）。來源：[RS]（摘要）。
- 模型：凍結 DINOv2＋全影像 cross-attention；VL-CMU-CD、PSCD（含視角變化版）。無機器人實測，速度未寫。程式碼：github.com/ChadLin9596/Robust-Scene-Change-Detection，授權未讀。
- 對應 C-RADIOv4：`dino_v3` 頭，但 cross-attention 是訓練出來的，特徵空間、維度、patch 大小（14 → 16）都變，必須重訓（推測）。驗證：用 C-RADIO 特徵重訓 cross-attention，在 VL-CMU-CD 比 F1。優先度低於 2.2、2.3（它們不用訓練）。

### 2.9 ZeroSCD（arXiv 2409.15255）
- 任務：街景零樣本變化偵測。來源：[ZS]（全文）。模型：PlaceFormer（作者自己的地點辨識模型）＋SAM；DINOv2 只在消融：ViT-S/14 F1 70.8、ViT-B/14 74.0、PlaceFormer 75.4（VL-CMU-CD）。RTX 3090；無機器人；論文說兩模型設計較慢，沒給速度；文內未給程式碼連結。
- 對應 C-RADIOv4：消融顯示 DINOv2 特徵與專用地點辨識模型差距不大（1.4–4.6 F1），因此換 `dino_v3` 頭預期也在同一量級（推測）。非機器人，優先度低。

### 2.10 其他（只列，未深讀）
- DovSG（RA-L 2025，arXiv 2410.11989）：輪式 Agilex Ranger Mini＋xArm6＋RealSense D455，RTX 4090 筆電；局部更新靠重定位（README 列 LightGlue、ACE、DROID-SLAM），不是 VFM 特徵；授權 README 沒寫。[DV]
- MM-3DSGU（arXiv 2411.02938）：CoRL 2024 workshop，摘要未寫模型與實機，無程式碼連結。[摘要]
- Lost & Found（arXiv 2411.19162）：Aria 眼鏡第一人稱影片更新場景圖；只讀到搜尋摘要，非機器人底盤視角，不納入。

小結（#112）：視角式缺席檢查（FOUND-IT++）與特徵配對式（OASIS-Map、SceneDiff）都與 TSDF 投票互補；其中只有 FOUND-IT++ 是機上、實機有 20/20 的結果，但它用 SAM3 文字提示。

## 3. 人員跟隨與重識別（#32）

### 3.1 Follow Anything（arXiv 2308.05737）
- 任務：開放詞彙目標追蹤並用於控制。來源：[FA]（全文）。
- 模型：DINO（版本論文沒寫）當逐像素描述子與無 SAM 的偵測（DINO-SOLO）、SAM／FastSAM 產 mask、CLIP 做文字查詢；追蹤用 (Seg)AOT／DeAOT 或 SiamMask。重偵測：每 τ 幀存目標的平均 DINO 描述子，追丟時平均成一個查詢向量，與 SAM／追蹤器 mask 的描述子比相似度，高就恢復。
- 實機：自製四旋翼（PX4），追無人機、遙控車、積木；室內有 Vicon。非輪式。
- 速度（RTX 2070 筆電，320×240／640×480）：SAM 0.71／0.58 FPS、FastSAM 10.7／10.2、DINO 4.76／4.68（16-bit＋traced 17.46／17.44）、CLIP 16-bit 21.1／20.2、SiamMask 50.3／49.2、DeAOT 28.7／17.1；整體 6–20 FPS（6–8 GB 顯卡）。
- 程式碼：github.com/alaamaalouf/FollowAnything，授權未讀。
- 對應 C-RADIOv4：描述子重偵測 → `dino_v3` 頭（外觀）；文字查詢 → `siglip2-g`；分割仍需 SAM 類（`sam3` 要搭 decoder）。不用重訓（餘弦匹配），但 DINO 版本未知，無法確認哪個尺度的描述子。推測可替換；驗證：旁人交錯的 bag 上量重偵測成功率與誤認率。

### 3.2 SAM 2 與 Jetson
- 一手：SAM 2.1 速度（A100，torch 2.5.1／CUDA 12.4）：tiny 91.2、small 84.8、base_plus 64.1、large 39.5 FPS；程式碼與權重 Apache 2.0；`vos_optimized=True` 可整模型 torch.compile 加速影片推論 [S2repo]。
- Jetson：官方沒有數字。NVIDIA 論壇一則 Jetson AGX Orin 64 GB 的貼文回報約 2 FPS（影片傳播 115 幀 2.46 it/s），沒寫模型大小與解析度，回覆只建議開 MAXN 與鎖時脈 [FOR]；這是使用者貼文，不是官方基準。
- Isaac ROS：`isaac_ros_segment_anything2` 用 Triton＋ONNX 後端，只保留條件幀與最後一個偵測幀的記憶（不是官方影片 predictor），範例用 `sam2.1_hiera_tiny`；頁面無 FPS 表，也沒寫授權；頁面的套件是 `ros-lyrical-*`（release-5.1）[IS2]。我們是 Jazzy，是否有對應分支沒確認（見第 6 節）。
- SAM-MT（arXiv 2607.08688，搜尋結果摘要）報告 SAM2.1-B+ 在桌面 GPU 1 個目標 37.2 FPS、3 個目標 17.8 FPS；我沒讀原文，僅當線索。
- 對應 C-RADIOv4：沒有 SAM2 對應頭。若要跟人時追蹤，可用 SAM3 的追蹤器，但 SAM3 論文只寫「約 5 個併發物體近即時」，影片追蹤沒有 ms/FPS，單張 H200 約 30 ms（100+ 物體）[S3]；C-RADIO 換 PE 後的追蹤器行為沒有證據。

### 3.3 DobotTrack（arXiv 2611.09041，2026-11）
- 任務：語言／目標指定的具身人物追蹤 VLA。來源：[DT]（全文）。
- 模型：SAM 2 的 mask decoder 當輸出模組（可訓練投影餵入，decoder 吃未壓縮的當前幀特徵）；DINO 只當輔助任務（預測未來 DINO 特徵，比 mask＋框監督差：58.9% vs 63.7% DT SR）；SAM 3 只用來離線標註資料。
- 實機：四足機器人（前相機、LiDAR、板載 Orin Nano），室內辦公室、室外、人行區；真機結果只有定性圖，沒有量化追蹤指標。
- 速度：Orin Nano FP16、batch 1，p95 延遲約 204 ms（256-token 池化）、約 91 ms（16-token）、約 93 ms（Q-identity）；觀測 5 Hz，預測 8 個路點／0.8 s。訓練 8×B300。
- 程式碼：github.com/Dobot-Team/dobot_track，授權未讀。
- 對應 C-RADIOv4：它的主幹與 DINO 特徵不是這裡的重點；若要改用 C-RADIO 當視覺編碼器就是重訓整個 VLA，推測，沒人做過。價值在於「Orin Nano 上 SAM2 decoder＋小編碼器可以到 5 Hz」這個存在證明，但平台是四足。

### 3.4 ReID 的 VFM 證據（沿用並驗證 [CR] 引用的論文）
- 《Person Re-ID in 2025》（arXiv 2601.20598）Table 2 零樣本 mAP（9 個資料集平均，我自己算）：CLIP-B/32 0.68、B/16 0.50、L/14 0.70；SigLIP2-256 6.74、384 6.69；DINOv2-B/14 1.97、L/14 1.91；DINOv3 與 RADIO 都沒評。DINOv2 範圍 0.32–4.70 與文字「0.3–4.7%」吻合；其他文字與表有出入（見第 6 節）。[RI]（全文）
- RPF-Search（arXiv 2503.02188）：輪式差速 Scout-Mini＋立體相機、YOLOX＋深度的追蹤與 ReID（沿用作者前作，內文未用 DINO／CLIP／SAM）；辦公室 U 型轉角 10/10 成功、走廊多人場景成功次數比去掉自適應策略多 7、8 次；運算與 FPS 未寫（我讀到的範圍內）。這是「輪式室內跟人、不用 VFM」的對照基線，不是 VFM 的證據。[RP]
- CARPE-ID（arXiv 2310.19413）：持續適應 ReID，摘要說在移動機器人跟人任務實測；骨幹與平台摘要頁沒寫，未讀全文。

小結（#32）：沒有一手來源證明「凍結 DINO／CLIP／C-RADIO 特徵」能撐住跟人的 ReID；已有的零樣本數字顯示很弱。推測：外觀特徵只能當「追蹤器＋深度／LiDAR 連續性」之上的輔助分數。驗證與實驗見第 5 節。

## 4. 開放詞彙偵測分割、Jetson 速度、與 scene graph 現行做法對照

現行（[AMR]）：C-RADIOv4 SO400M 一次 forward → 詞表分割（每 16 px 對詞表取最像的詞）＋`siglip2-g` 查詢特徵＋`dino_v3` 外觀特徵；分割約 65 ms／keyframe（另一處寫 35 ms，見 [CR] 第 8 節）。優點是少掉 ultralytics（AGPL）與 open_clip；代價是詞表固定。

| 方法 | 輸入／提示 | 一手速度 | 平台 | 授權 | 與現行差異 |
|---|---|---|---|---|---|
| NanoOWL（OWL-ViT＋TensorRT）[NO] | 文字，含巢狀「[owl [wing, eye]]」與 CLIP 分類 | image encoder：ViT-B/32 768 px 95 FPS（28 mAP）、ViT-B/16 25 FPS（31.7 mAP），Jetson AGX Orin；Orin Nano 欄寫 TBD | Orin；README 說「Orin Nano 即時」但沒有量測 | Apache-2.0 | 自由文字，但只有框；要 mask 要搭 NanoSAM |
| NanoSAM [NS] | 點／框 | AGX Orin encoder 4.2 ms、全流程 8.1 ms；Orin Nano 全流程 27 ms（MobileSAM 146 ms）；COCO mIoU 0.706 | Orin | Apache-2.0 | 類別無關，蒸餾自 MobileSAM 編碼器 |
| YOLOE [YE] | 文字／視覺／無提示（內建 4,585 詞） | T4 上 prompt-free 95.8（v8-S）到 25.3 FPS（v8-L）（PyTorch）；LVIS 零樣本 v8-S 27.9、v8-L 35.9 AP；Ultralytics 文件只說 n、s 可在 Jetson／CPU 跑，沒給 FPS | T4；Jetson 無數字 | AGPL-3.0（repo） | [AMR] 已比過：C-RADIO＋VLM 命名 GT 命中 158 vs 144、top-1 131 vs 119 |
| YOLO-World [YW] | 文字 | V100 52.0 FPS、LVIS 35.4 AP | V100；ONNX 有、TensorRT「coming soon」 | GPL-3.0（可另洽商用授權） | 無 mask |
| Grounding DINO 1.5 Edge [GD15] | 文字 | TensorRT 75.2 FPS、LVIS-minival 零樣本 36.2 AP；摘要沒寫裝置 | 未確認 | 摘要寫「API 範例將釋出」，權重／授權未確認 | 以 API 為主 |
| Grounded-SAM-2 [GS2] | Grounding DINO 偵測＋SAM2 影片追蹤 | 無速度 | 無 | Apache-2.0 加三個其他授權檔 | 兩個大模型串接 |
| Isaac ROS Grounding DINO [IGD] | 文字（`set_prompt` 服務可執行時改） | 頁面無 FPS（指向 README）；Thor 上轉 TensorRT engine 要 10–15 分鐘 | Thor 有支援（Lyrical release-5.1） | 頁面沒寫 | 官方 ROS 2 包，但是 Lyrical |
| OWLv2 [OW2] | 文字 | 無（論文摘要） | 無 | 未讀 | LVIS rare AP 31.2 → 44.6（自訓練） |
| SAM3 [S3][S3repo] | 名詞短語／範例／影片 | H200 約 30 ms／張（100+ 物體）；影片約 5 個併發物體近即時；Jetson 無官方數字 | 需 CUDA 12.6+、Python 3.12+、HF 申請權重；848M 參數 | SAM License | SA-Co/Gold cgF1 54.1（OWLv2⋆ 24.6、gDino-T 3.3、LLMDet-L 6.5） |
| C-RADIOv4 SO400M（sam3-radio）[TR] | 同 SAM3（decoder 不變） | SA-Co 40.3–44.7；速度沒有 | 未量 | NVIDIA Open Model License＋SAM License（decoder 部分） | 共用 backbone 但仍要跑 SAM3 decoder |

Jetson 補充：SAM3 的 TensorRT 版本只找到 Embedl 的 HF card：「只在 TensorRT 10.1 與 10.3 驗證，較新版本會產生錯誤 mask」；card 的延遲（torch.compile FP16 137 ms、Embedl Deploy 104 ms，文字提示影片）所用裝置我沒確認（搜尋結果的截斷表格）。這是第三方 card，只當警告。Thor 上 INT8 與 FP16 無明顯差異的論壇回報是使用者貼文，不當依據。

### 4.1 3D 開放詞彙實例分割（離線，供對照）
- Open3DIS（CVPR 2024，arXiv 2312.10671）：2D 實例 mask 聚合到 3D 區域，加 3D 類別無關提案；repo 的 2D 分割器支援 RAM++、Grounding DINO、SAM、YOLO-World，3D 用 ISBNet；BSD-3-Clause；ScanNet200、S3DIS、Replica；README 沒寫速度與是否離線。[O3]
- OpenMask3D（arXiv 2306.13631）：類別無關 3D mask＋多視角 CLIP 嵌入融合；repo 說用 SAM ViT-H；需要帶位姿的 RGB-D、點雲 .ply；MIT；有 `OPTIMIZE_GPU_USAGE` 省記憶體選項；速度未寫。[OM3]
- 兩者都是離線整場景方法、無機器人實測。對應 C-RADIOv4：CLIP → `siglip2-g`、SAM → `sam3`；[AMR] 的做法本質上就是「per-mask 平均 patch 特徵」，與 OpenMask3D 的多視角融合同類。取代它們的優先度低（我們已有 5 cm 格子整併）。

### 4.2 Clio（arXiv 2404.13696）
- 任務：任務驅動的場景圖（資訊瓶頸分群）。模型：FastSAM 產片段、CLIP ViT-L/14（附錄 H 也試 OpenCLIP ViT-H-14）；Spot 實機，筆電 RTX 4090；每幀 0.23–0.31 s（RTX 3090）；批次全圖分群約 30 s，不適合線上；程式碼 MIT-SPARK/Clio，授權與 ROS 版本在我讀的範圍內未寫（[AMR] 寫它是 ROS 1）。[CL]（全文，部分）
- 對應：CLIP → `siglip2-g`（推測可替換，[AMR] 已用）；這是現行設計已吸收的部分。

### 4.3 與 scene graph 現行做法的結論
- 現行做法在這幾點不輸給對照方法：免 ultralytics／open_clip、一次 forward 同時給分割與兩種特徵；弱點是詞表固定與 16 px 以下漏偵測。
- 如果要補「自由詞彙」：Thor 上有一手速度的選項只有 NanoOWL（框）＋NanoSAM（mask），且兩者都 Apache-2.0；SAM3 無 Thor 數字。這是推測性的建議，驗證是在 Thor 上量 TensorRT 後的延遲與記憶體（含 vLLM、nvblox 同跑）。

## 5. 物體關係與空間推理（#102：on/under/near）

- ConceptGraphs（arXiv 2309.16650）：全文。關係邊：先算每對物體節點的 3D 框 IoU，用最小生成樹修剪，再把兩物體的描述與 3D 位置丟給 LLM，要它描述「可能的空間關係」，輸出開放詞彙標籤（例如「a on b」「a may be stored in b」），不是固定 on/under/near 規則。模型：SAM、CLIP（也可 DINO）、LLaVA 7B 描述、GPT-4（gpt-4-0613）；CG-D 變體用 RAM＋Grounding DINO。機器人：Jackal（VLP-16、RealSense D435i）導航、Spot Arm 抓放。論文無硬體與速度，並說 LVLM／專有 LLM 的成本「可能很高」。程式碼：專案站，授權未讀。[CG]
- Open3DSG（arXiv 2402.12259）：全文，部分。點雲輸入；OpenSeg 做像素特徵蒸餾、CLIP 編碼類別查詢（也當基線）、InstructBLIP（Vicuna 7B）預測關係、BERT 映射到 3DSSG 的固定標籤；內文明寫「直覺的 CLIP 類方法不適合開放詞彙關係預測」。ScanNet、3DSSG，無機器人；無程式碼連結（專案頁）。[OSG]
- What's "up" with VLMs（arXiv 2310.19785，EMNLP 2023）：摘要頁。18 個 VLM 在空間關係基準 What'sUp 上都很差（BLIP 56%，人類 99%）；原因之一是 LAION-2B 缺乏可靠的空間關係資料；摘要頁沒給 CLIP／SigLIP 逐關係（on／under／left／right）數字。資料與程式碼：github.com/amitakamath/whatsup_vlms。[WU]
- Relational Scene Graphs for Object Grounding（arXiv 2602.04635）：全文。用 GPT-4o 從建圖時的影像（目標與錨點用 mask 上色圈出）產生開放詞彙邊，閉集邊含 on、near；結果：開放與閉集沒有統計顯著差異（GPT-5：0.8462 vs 0.8077；GPT-4o：0.6923 vs 0.7308），作者說瓶頸是邊的可靠性；離線評估，無機器人實驗；只釋出 prompt（github.com/aalto-intelligent-robotics/object_grounding_scene_graph）。[RG]
- OpenSplatGraph（arXiv 2610.07569，ACCV 2026）：全文，部分。near = 質心距離低於門檻；on/under = 足夠的水平重疊加有限的垂直間隔；inside = 框包含；論文沒給這幾個門檻的數值；開放集關係用 GPT-4o-mini 在渲染 keyframe 上預測三元組、多視角支持才保留。模型：MobileSAMv2（實機）、OpenCLIP ViT-B/16；Stretch 3＋RealSense D435i，ORB-SLAM3；1.0–1.2 FPS（GPU 沒寫）；程式碼未明說釋出。[OSPG]
- DFKI 的 3DSSG 後端建圖（arXiv 2602.03781）：摘要頁只寫增量式場景圖預測，沒提 TIAGo（搜尋摘要提到，我沒在摘要頁確認），沒程式碼連結。[DFKI]

結論：
- 一手證據一致：on/under/near 由幾何決定（框重疊、垂直間隔、質心距離）；VLM／LLM 只用在開放語意關係，且收益有限（[RG]）。沒有一篇用 CLIP／SigLIP／RADIO 的特徵直接判 on/under/near，CLIP 類方法在這件事上反而被點名不適合（[OSG][WU]）。
- 對應 C-RADIOv4：不適用，不建議用 `siglip2-g` 特徵做關係分類；用 [AMR] 已有的 3D 框、TSDF／深度做幾何規則即可（推測可行；OpenSplatGraph 沒給門檻，要自己定）。可以順便用 `dino_v3` 外觀特徵避免把椅面疊在椅腳這種部位誤判成「on」（[AMR] 已有同類規則）。驗證：在實機重播上對人工標的 on/under/near 邊量 precision／recall，門檻掃 3 組。
- 若要自由詞彙關係：本機 vLLM Qwen3.6 35B 取代 GPT-4o 是推測，沒有一手證據；[RG] 說 GPT-4o 在 REACT 資料上比 GPT-5 弱（0.5405 vs 0.8514，完整邊），代表小模型品質是風險。

## 6. 深度、法向、幾何

- Depth Anything V2（arXiv 2406.09414）：摘要頁；模型 25M–1.3B；比 SD 系模型快 10 倍以上；repo：Small 24.8M 為 Apache-2.0，Base 97.5M／Large 335.3M 為 CC-BY-NC-4.0，Giant 1.3B「coming soon」；有 Small／Base 的公制深度模型；repo 無 Jetson 說明與速度表，連結了社群的 TensorRT／ONNX 實作。[DA2]
  - NVIDIA TAO 的 NvDepthAnythingV2（NGC）：ViT-L（建在 DINOv2 ViT-L，約 3.6×10⁸ 參數）、相對深度、NVIDIA Open Model License、可商用；FP16 ONNX trtexec、輸入 3×518×914、batch 32：Jetson AGX Orin 3.71 FPS、Jetson AGX Thor 3.34 FPS。[NGC]（Thor 比 Orin 慢，原因未說明，見第 6 節。）
- 輪式實機＋Jetson：〈用單眼深度的教師學生全向導航〉（arXiv 2603.01999）：DJI RoboMaster S1（麥克納姆輪）、Depth Anything V2 ViT-S（25M）以 24,499 組倉庫 RGB-深度微調、TensorRT BF16；4 張一批 50.16 ± 8.22 ms：AGX Orin 19.9 FPS、Orin NX 10.1、Thor 52.6；8 m × 8 m 場地 3 個終點各 10 次，LiDAR 教師約 37%、學生 80%；無程式碼連結。[TSN]（全文）
- Depth Anything 3（arXiv 2511.10647）：摘要說單一 plain transformer（如 vanilla DINO 編碼器）即可；repo 範例設定用 DinoV2 vitb。授權：Base、Small、Metric-Large、Mono-Large 是 Apache-2.0；Giant、Large、Nested 是 CC BY-NC 4.0。公制：`metric_depth = focal * net_output / 300`（DA3METRIC-LARGE）。repo 無 Jetson 指引，只連到社群的 ROS 2＋TensorRT 專案。[DA3]
- Prompt Depth Anything（arXiv 2412.14015）：以低成本 LiDAR 當提示、輸出可達 4K 的公制深度；摘要沒提透明物體，授權未讀。我們的 RealSense 是主動紅外立體，不是 LiDAR，是否能當提示是推測。[PDA]
- 玻璃／反光的補救（一手）：
  - AnchorD（arXiv 2605.02667）：免訓練，把原始感測器深度與單目深度先驗（DepthAnything3-Mono）用因子圖融合（patch 級仿射對齊、Huber 穩健代價、IRLS）；資料：SprayD（RealSense D415、ZED2、Azure Kinect 各 720×1280）、ClearPose、ScanNet++ iPhone LiDAR；SprayD 物體區 MAE 0.026 m（仿射對齊 0.034、修補 0.050、DA3-metric 0.088）；ClearPose MAE 0.075–0.112 m；沒有專屬玻璃門的結果；沒有執行時間與 Jetson；程式碼公開於 anchord.cs.uni-freiburg.de，授權未寫。[AD]（全文）
  - LayeredDepth（arXiv 2503.11633）：1,500 張透明物體實拍、10 種現成深度模型，只評第一層可見深度；Depth Anything V2 的 quadruplet 準確率 70.43% 最高，Metric3D V2 55.14%，用合成資料微調後 75.20%；資料 CC0。[LD]
  - OptiGeo（CoRL 2026，arXiv 2608.29881）：摘要頁；30M 參數，透明基準勝過 300M 單目與十億級多視角模型，附真實導航案例；骨幹未寫，無程式碼連結（只有專案頁）。[OG]
- DINOv2／DINOv3 本身：DINOv2 repo 有 NYUd／KITTI 的線性與 DPT 深度 head，Apache-2.0 [D2]；DINOv3 repo 的深度設定名為 `config-nyu-synthmix-dpt-inference.yaml`，授權是 DINOv3 License，權重要申請 [D3]。
- 對應 C-RADIOv4：`dino_v3` 頭＋重訓 DPT head 理論上可行但沒有任何一手證據；技術報告只有線性探針的深度分數（85.29／85.55，比 C-RADIOv3-H 的 86.18 低）[TR]。要把 Depth Anything 的 DINOv2 骨幹換成 C-RADIO 必須重訓整個深度頭（推測），而 ViT-S 級 Depth Anything（25M）本來就小、有 Jetson 數字，沒必要為了共用 forward 去換。結論：深度維持獨立模型；若要共用，只能把 C-RADIO 的 patch 特徵當輸入訓練新的深度 head，不在本輪範圍。
- 玻璃的 C-RADIO 證據：沒有。[CR] 已寫玻璃與細電線在 16 px patch 下很難且無證據；本輪也沒補到。

## 7. 異常、未知物體、keyframe 挑選、影像檢索進語意記憶

- AnomalyDINO（arXiv 2405.14529，WACV 2025）：DINOv2 patch 最近鄰、免訓練；repo Apache-2.0、DINOv2 與 faiss-gpu；README 沒寫速度與記憶庫大小；MVTec-AD 單樣本 AUROC 96.6% 沿用 [CR] 的引用（本輪沒重讀論文）。工業檢測，非移動機器人。[AN]
- GAFT（arXiv 2608.30858）：LoRA 微調視覺基礎模型做越野危險識別（高中心、受困）；mean F2 0.0607（基線）→ 0.3757，最佳 0.570；摘要頁沒寫被微調的骨幹（DINOv2 只出現在凍結基線）與機器人平台；森林戶外。[GA] 與室內 AMR 差距大，只當「少量失敗資料加 LoRA」的存在證明。
- Training-free OoD Segmentation（arXiv 2510.02909）：骨幹是 InternImage，不是 DINO／RADIO；道路場景；無機器人；不適用。
- 室內機器人的 patch 記憶庫 k-NN 危險偵測（ICCS 2026，搜尋摘要提到用 CNN 骨幹、MDDRobots 資料、影像級 ROC AUC 0.8070）：我只看到搜尋摘要，沒讀全文，只當線索。
- keyframe 挑選：
  - ImagineNav++（arXiv 2512.17435）：每幀 DINOv2 向量，相鄰幀餘弦高於 τ 就同一段，取最接近段內平均特徵的幀當 keyframe；三層記憶 τ=0.8（近）／0.73（中）／0.6（遠）；Habitat 模擬，非實機，無程式碼連結。[IN]（全文，部分）
  - AOV-GS（arXiv 2610.29374）：SAM ViT-H 實例 mask＋CLIP ViT-B/16 嵌入，對候選視角新穎度重排（K=8），只在探索第 0 階段；Habitat（Replica、MP3D）、RTX 4070 Ti SUPER，每個視角語意評分約 8 s；作者說不處理 SLAM 漂移與真實感測雜訊；程式碼 github.com/OptimusFaber/AOV-GS，授權未寫。[AO]
  - 對應 C-RADIOv4：`dino_v3` 的 summary／池化向量替代 DINOv2 向量做相鄰幀餘弦，不用重訓、成本近零（推測）；兩者都是模擬證據。[AMR] 現行是「轉太快跳過」規則。
- 影像檢索進語意記憶：
  - ReMEmbR（NVIDIA）：repo 用 VILA 產生描述、LLM 代理、MilvusDB 存記憶，README 沒指名嵌入模型、沒寫檢索排序法、沒提 Jetson Orin，授權在 LICENSE.md（我沒讀）。[RM]
  - Industrial ReMEmbR（arXiv 2610.28624）：機上傳 Cosmos-Embed1 的 768 維影片嵌入當檢索鍵（不是 SigLIP／CLIP／RADIO），加 Cosmos3-Edge 視覺 token、Wan2.2 VAE 潛變數、位姿、時間；原始影像留在機器人；Milvus＋cuVS；機上是 Jetson AGX Xavier，Cosmos3-Edge 編碼器約 196 ms／幀，Cosmos-Embed1 6 幀約 11.76 s（表中標在 edge 區，是否在 Jetson 上量測我沒確認）；程式碼授權未寫。[IR]（全文，部分）
  - 對應 C-RADIOv4：`siglip2-g` 向量當檢索鍵與文字查詢同空間（推測可行，[CR] 已列）；一手來源裡沒有人用 SigLIP／RADIO 影像向量做機器人記憶檢索。維度要分欄（[CR] 已提）。

## 8. 移動操作感知（簡列）

| 工作 | 用什麼 | 機器人 | 程式碼／備註 | C-RADIOv4 對應（推測） |
|---|---|---|---|---|
| OK-Robot（arXiv 2401.12202）[OK] | CLIP 語意記憶、OWL-ViT 偵測、SAM 精修、LangSAM、AnyGrasp；GPT-4V 寫查詢 | Hello Robot Stretch（輪式），10 個紐約住家：零樣本抓放 58.5%，整理後 82.4%；掃房間 1 分鐘內、建圖 5 分鐘內 | 專案站；授權未讀 | CLIP → `siglip2-g`；OWL-ViT 無對應（詞表固定） |
| DINOBot（arXiv 2402.13181）[DB] | DINO（ViT）影像級特徵檢索最相似示範物體，逐像素特徵對齊末端執行器 | 真實機械臂，ICRA 2024 | 專案站有程式碼；授權未讀 | `dino_v3` 頭；對應能力有間接證據（SPair 60.57） |
| F3RM（arXiv 2308.07931）[F3] | 蒸餾特徵場（摘要只寫 CLIP；內文是否含 DINO 未讀） | 摘要未明寫實機 | 專案站 | `siglip2-g` |
| FOUND-IT++（見 2.2） | SAM3、PE、VGGT-Ω | 輪式移動操作（推測），抓取 9/18、放置 17/18 | MIT-SPARK/FOUND-IT | 同 2.2 |
| DovSG（見 2.10） | 重定位為主 | 輪式（Ranger Mini）＋xArm6 | github BJHYZJ/DovSG | 不適用 |

## 9. 總表（用途 × 代表方法 × 原用模型 × C-RADIO 頭 × 證據強度 × 優先度）

證據強度寫成「原方法／替換」，定義見第 1 節。優先度是對這台 AMR（Nav2 不換、影子模式、先收資料）的我的判斷，不是一手來源。

| 用途（issue） | 代表方法 | 原用模型 | 對應 C-RADIOv4 頭 | 能否直接換、要不要重訓 | 證據強度 | 優先度 |
|---|---|---|---|---|---|---|
| 物體搬走：視角式缺席檢查（#112） | FOUND-IT++ | SAM3 文字提示＋PE＋VGGT-Ω | `sam3`（換 encoder）或 [AMR] 的詞表分割／`siglip2-g` | 路徑 (b) 不重訓；與 SAM3 等價是推測 | 實機輪式（推測）／D | 高 |
| 物體搬走：patch 特徵配對（#112） | OASIS-Map、SceneDiff | DINOv3 patch＋SAM2／SAM | `dino_v3` | 不重訓（餘弦），patch 粗細需驗證 | 離線／B | 高 |
| 物體搬走：幾何（#112） | Khronos | 射線庫，無特徵 | 不適用（前端分割已用 C-RADIO） | — | 實機輪式 Jackal／— | 中（[AMR] 已實作投票） |
| 影像對變化偵測 | Robust SCD、ZeroSCD | DINOv2＋cross-attention；PlaceFormer＋SAM | `dino_v3` | Robust SCD 要重訓；ZeroSCD 不用 | 離線／C | 低 |
| 長期地圖維護（實機） | Where Did I Leave My Glasses、REACT、DovSG | SAM＋CLIP；EfficientNet；LightGlue | `siglip2-g`；`dino_v3`（整併已有） | CLIP 換 `siglip2-g` 需重調門檻 | 實機輪式／C | 中 |
| 人跟隨 ReID（#32） | Follow Anything；ReID 基準 | DINO＋SAM＋CLIP；DINOv2／CLIP／SigLIP2 零樣本 | `dino_v3`、`siglip2-g` 當輔助 | 不重訓，但零樣本很弱 | 實機（無人機）；基準／C | 中低 |
| 人跟隨 追蹤（#32） | SAM 2、SAM3 追蹤器、DobotTrack | SAM2、PE、SAM2 decoder | 無 SAM2 頭；`sam3` 追蹤無證據 | 不能直接換 | 四足 Orin Nano／D | 低（先不採） |
| 開放詞彙 2D 偵測 | NanoOWL、YOLOE、Grounding DINO 1.5 Edge | OWL-ViT／YOLO／GD | 現行詞表分割（`siglip2-g` 對詞表） | 已替換（[AMR]）；自由詞彙是缺口 | 實機 Jetson（NanoOWL 僅 encoder）／B（[AMR] 重播） | 低 |
| 提示式分割 | SAM3、NanoSAM | PE／MobileSAM | `sam3`（換 encoder，SA-Co 掉 10–14 分） | 不重訓；decoder 仍要跑 | 離線／B | 低 |
| 3D 實例分割 | Open3DIS、OpenMask3D | SAM、CLIP、Grounding DINO | `sam3`、`siglip2-g` | 現行 5 cm 格子整併已涵蓋 | 離線／C | 低 |
| 關係邊（#102） | ConceptGraphs、OpenSplatGraph | 3D 幾何＋LLM／VLM；CLIP 只做特徵 | 不適用 | 用幾何，不靠特徵 | 實機輪式／D | 高（但與 C-RADIO 無關） |
| 深度（玻璃／反光） | Depth Anything V2／3＋AnchorD | DINOv2 骨幹 | `dino_v3`＋新 DPT head | 要重訓，且無必要 | 輪式 Jetson（TSN）；AnchorD 離線／D | 高（維持獨立模型） |
| 異常／未知物體 | AnomalyDINO、GAFT | DINOv2 | `dino_v3` | 不重訓（最近鄰） | 工業／戶外／C | 低 |
| keyframe 挑選 | ImagineNav++、AOV-GS | DINOv2；SAM＋CLIP | `dino_v3`、`siglip2-g` summary | 不重訓 | 模擬／C | 中 |
| 影像檢索進語意記憶 | ReMEmbR、Industrial ReMEmbR | VILA 文字／Cosmos-Embed1 | `siglip2-g` | 不重訓；維度分欄 | 實機（Xavier）／D | 中 |
| 移動操作（簡列） | OK-Robot、DINOBot | CLIP、OWL-ViT、SAM；DINO | `siglip2-g`、`dino_v3` | — | 實機輪式（OK-Robot）／C | 低 |

## 10. 建議先試的 2–3 項與最小驗證實驗

三項都不碰 Nav2 控制、離線重播或影子模式。

### 試 1：#112 視角式缺席檢查＋dino_v3 patch 差異
- 資料：#112 提到的 B1 run（`datasets/s106/b1/keyframes.pkl`）的 9 個搬走物體與其餘靜態節點。
- 做法：對每個節點、搬走後的每張 keyframe，用位姿與深度（可加 nvblox TSDF 判斷遮擋）把節點 3D 框投到畫面，只保留「應該看得到」的幀（距離、視角、未被遮擋）。在這些幀裡計兩個分數：(a) [AMR] 詞表分割在投影框內是否還有該節點的名詞；(b) 框內 `dino_v3` patch 特徵對節點儲存外觀特徵的最大餘弦。
- 指標：9 個搬走物體的 recall，與靜態節點的誤報率；與 TSDF 現行的 1/9 並排；若有空，在 x86 上用原版 SAM3 文字提示（SAM License、需 HF 申請）當上界，看 sam3-radio 與詞表分割各掉多少。
- 判讀：若 (a)(b) 任一可抓到明顯多於 1/9 而誤報可接受，就併入 `free_space` 之後的第二道反證（推測可行）；FOUND-IT++ 自己的 3RScan 數字 precision 0.064 提醒誤報要看。

### 試 2：玻璃／反光的 RealSense 深度補救
- 做法：先在 Thor 上量 Depth Anything V2-S（Apache-2.0）與 DA3-Small（Apache-2.0）的 TensorRT FP16 延遲（輸入 480×300 附近與實際相機解析度）。只有教師學生論文給了 Thor 52.6 FPS（ViT-S、4 張一批），與我們的批次與解析度不同，所以要自己量，同時跑 vLLM 與 nvblox。
- 融合：以 AnchorD 式（單目先驗＋RealSense 深度的局部仿射對齊）處理一段含玻璃門、反光地板的 bag，與同時刻 2D LiDAR 與 nvblox 的深度或障礙比對。
- 指標：玻璃區域有效深度比例、與 LiDAR 擬合的誤差、延遲與 GPU 記憶體。授權用 Small／Base（Apache）避開 CC-BY-NC。
- 風險：AnchorD 無執行時間與 Jetson 數字，只在離線資料驗證（第 6 節）；公制尺度要靠 RealSense 的有效像素。

### 試 3：#32 先量外觀特徵當輔助 ReID，不上 SAM2
- 做法：錄一段「目標與旁人交錯、短暫被擋」的 bag（含 sim 與實機各一）。基線：深度＋2D LiDAR 連續性＋偵測器。加分：人框內 `dino_v3` 與 `siglip2-g` 池化特徵的餘弦當輔助分數。
- 指標：換人次數、目標丟失後重新鎖定的時間；同時量 C-RADIO 人框池化的額外延遲。
- 對照：[RI] 的零樣本數字預期外觀特徵單獨很弱（推測此結論會在我們資料上成立，要驗證）。若要評估 SAM2／SAM3 追蹤器，先在 Thor 量 SAM2.1-tiny 的 PyTorch compile 與 Isaac ROS ONNX 版延遲，作為是否值得嘗試的門檻。

另外一個零成本項目（與 C-RADIO 無關）：#102 on/under/near 先用現有節點的 3D 框寫幾何規則，在實機重播上對人工標註算 precision／recall，再決定是否需要任何特徵。

## 11. 查不到或一手來源互相矛盾

查不到：
- 任何用 C-RADIO（含 RADIO、AM-RADIO）做變化偵測、ReID、人跟隨、關係邊、深度、異常偵測、keyframe 挑選的論文；本輪也沒找到 sam3-radio 以外的 C-RADIOv4 第三方使用。
- SAM2、SAM3 在 Jetson Thor／Orin 的官方 FPS：只有論壇使用者的約 2 FPS（AGX Orin，PyTorch，模型大小未寫）與第三方 Embedl card；Isaac ROS 的 SAM2 與 Grounding DINO 頁面沒有 FPS 表。
- sam3-radio 的速度、影片追蹤結果、README 的 RADIO 用法（README 只有 SAM3 內容，細節在 demo 檔，我沒讀）。
- Grounding DINO 1.5 Edge 的 75.2 FPS 用的是哪個裝置（摘要沒寫）；權重與授權是否開放。
- NanoOWL 在 Orin Nano 的實測 FPS（表中為 TBD）；YOLOE 在 Jetson 的 FPS（文件只說 n、s 可在 Jetson 跑）。
- FOUND-IT++ 在 Thor 的逐模組 FPS（只有單次查詢約 100 ms）、「消失」檢查的門檻、程式碼授權。
- Khronos 與 FOCUS／OASIS-Map／Where Did I Leave My Glasses／OpenSplatGraph 的程式碼授權或程式碼本身；OASIS-Map 用的 DINOv3 尺寸。
- on/under/near 的幾何門檻數值（OpenSplatGraph 沒給）；CLIP／SigLIP 在 What'sUp 的逐關係數字（只讀到摘要頁）。
- 玻璃門／玻璃牆的 RGB-D 補救中，同時有 Depth Anything、輪式實機與 Jetson 速度的論文；AnchorD 沒有玻璃專屬結果與執行時間。
- 室內輪式機器人用 DINO／CLIP／SigLIP 特徵做 ReID 跟人的 2025–2026 論文；SAM2 做輪式室內跟人的論文。
- DINOv3 depth／DPT head 的一手數字（repo 只有設定檔名稱）。

互相矛盾或需要保留：
- Khronos 論文 Table I：Apartment 真值位姿 precision 31.3、recall 69.1 但 F1 64.6；Jackal 實驗 precision 87.0、recall 66.7 卻寫 F1 93.9（調和平均約 75.5）。推測 F1 與 P/R 用不同定義，沒驗證。
- FOUND-IT++：摘要說「程式碼可取得」，內文說「發表後釋出」；底盤型態內文沒寫（輪式是我由輪編碼器推測）；使用者 topics 檔寫「在 Jetson Thor 上機」，論文只給 100 ms 單次查詢，FPS 是 3090。
- OptiGeo：使用者 topics 檔列 GitHub 連結，我讀到的摘要頁只有專案頁，沒有程式碼連結。
- OASIS：topics 檔的「OASIS」（arXiv 2610.30589，Beihang，ACM MM 2026，摘要頁無模型與程式碼細節）與本文的 OASIS-Map（arXiv 2607.14899，Oxford）是不同論文，不要混用。
- arXiv 2605.02667 是 AnchorD；搜尋工具的摘要把它與「GlassRecon 資料集、室內導航玻璃」連在一起，但我讀到的全文裡沒有這些內容，沿用的只有論文本文。
- NGC NvDepthAnythingV2：Thor（3.34 FPS）比 Orin（3.71 FPS）慢，與教師學生論文（ViT-S：Thor 52.6、Orin 19.9）方向相反；兩者模型大小、解析度、批次不同，原因我沒驗證（推測是 batch 32 下記憶體頻寬或 TensorRT 版本差異）。
- 《Person Re-ID in 2025》：文字說 SigLIP2 範圍 2.8–14.2%，表為 1.31–15.32；文字說 CLIP 0.1–2%，表最高 2.70；文字說 384 px 比 256 px 好約 1%，兩者 9 資料集平均幾乎相同（6.74 vs 6.69）；結論的 CLIP-ReID 數字與 Table 2 不同。本文用 Table 2。
- 技術報告 Table 4：表頭五欄只有四個值，SO400M 被寫成「SO440M」；我依 Table 1 的對照把欄位判為 Depth、Surface、NAVI、SPair。
- 「sam3 頭」：背景說 C-RADIOv4 提供 `sam3` 頭，但技術報告用語是「核心視覺模型可取代 SAM3 的 vision encoder」，HF card 只列 teacher 而沒有 adaptor 名稱與取法；頭名稱來自 [CR]／AMR repo，我沒在原始碼確認。
- Isaac ROS 5.1 套件以 ROS 2 Lyrical 發佈（`ros-lyrical-*`），我們是 Jazzy；是否有 Jazzy 分支沒查。
- YOLOE：repo 寫 AGPL-3.0，Ultralytics 文件頁沒寫授權；以 repo 為準。
- SAM3 repo 提到 SAM 3.1「多物體追蹤明顯更快」，論文只有 H200 約 30 ms／張與「約 5 個併發物體近即時」；兩者不同版本，沒有可比數字。

## 出處

arXiv 一律為 `https://arxiv.org/abs/<id>`（內文讀的是 `/html/<id>`），日期以頁面標示為準。

- [KH] Khronos：2402.13817；README：https://github.com/MIT-SPARK/Khronos
- [FI] FOUND-IT++：2610.23622；程式碼：https://github.com/MIT-SPARK/FOUND-IT
- [OM] OASIS-Map：2607.14899；專案頁：https://dynamic.robots.ox.ac.uk/projects/oasis-map/
- [FO] FOCUS：2610.05639
- [WG] Where Did I Leave My Glasses：2509.19851
- [RE] REACT：2503.03412；https://github.com/aalto-intelligent-robotics/REACT
- [DV] DovSG：2410.11989；https://github.com/BJHYZJ/DovSG
- [SD] SceneDiff：2512.16908；專案頁：https://yuqunw.github.io/SceneDiff
- [RS] Robust SCD：2409.16850；https://github.com/ChadLin9596/Robust-Scene-Change-Detection
- [ZS] ZeroSCD：2409.15255
- 其他：MM-3DSGU 2411.02938、Lost & Found 2411.19162、OASIS（Beihang）2610.30589
- [FA] Follow Anything：2308.05737；https://github.com/alaamaalouf/FollowAnything
- [S2] SAM 2：2408.00714；[S2repo] https://github.com/facebookresearch/sam2
- [IS2] https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_image_segmentation/isaac_ros_segment_anything2/index.html
- [FOR] https://forums.developer.nvidia.com/t/sam2-segmentation-on-jetson-agx-orin/325069
- [DT] DobotTrack：2611.09041；https://github.com/Dobot-Team/dobot_track
- [RI] Person Re-ID in 2025：2601.20598
- [RP] RPF-Search：2503.02188；CARPE-ID：2310.19413；EdgeTAM：2501.07256（只讀搜尋摘要，未引用數字）
- [S3] SAM 3：2511.16719；[S3repo] https://github.com/facebookresearch/sam3
- [GS2] https://github.com/IDEA-Research/Grounded-SAM-2；[GD15] 2405.10300；[OW2] 2306.09683
- [NO] https://github.com/NVIDIA-AI-IOT/nanoowl；[NS] https://github.com/NVIDIA-AI-IOT/nanosam
- [YW] 2401.17270；https://github.com/AILab-CVC/YOLO-World
- [YE] 2503.07465；https://github.com/THU-MIG/yoloe；https://docs.ultralytics.com/models/yoloe/
- [IGD] https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_object_detection/isaac_ros_grounding_dino/index.html
- [O3] 2312.10671；https://github.com/VinAIResearch/Open3DIS；[OM3] 2306.13631；https://github.com/OpenMask3D/openmask3d
- [CG] ConceptGraphs：2309.16650；[CL] Clio：2404.13696
- [OSG] Open3DSG：2402.12259；[WU] 2310.19785；[RG] 2602.04635；[OSPG] 2610.07569；[DFKI] 2602.03781
- [DA2] 2406.09414；https://github.com/DepthAnything/Depth-Anything-V2
- [NGC] https://catalog.ngc.nvidia.com/orgs/nvidia/teams/tao/models/nvdepthanythingv2
- [TSN] 2603.01999；[DA3] 2511.10647；https://github.com/ByteDance-Seed/Depth-Anything-3；[PDA] 2412.14015
- [AD] AnchorD：2605.02667；[LD] 2503.11633；[OG] 2608.29881
- [D2] https://github.com/facebookresearch/dinov2；[D3] https://github.com/facebookresearch/dinov3；DINOv3 論文 2508.10104（摘要頁，未讀深度結果）
- [AN] AnomalyDINO：2405.14529；https://github.com/dammsi/AnomalyDINO；[GA] GAFT：2608.30858；OoD segmentation：2510.02909
- [IN] ImagineNav++：2512.17435；[AO] AOV-GS：2610.29374
- [RM] https://github.com/NVIDIA-AI-IOT/remembr；ReMEmbR 論文 2409.13682；[IR] Industrial ReMEmbR：2610.28624
- [OK] OK-Robot：2401.12202；[DB] DINOBot：2402.13181；[F3] F3RM：2308.07931
- [TR] C-RADIOv4 技術報告：2601.17237；[HF] https://huggingface.co/nvidia/C-RADIOv4-SO400M；[SR] https://github.com/mranzinger/sam3-radio
- [CR] `docs/research/c-radio-for-amr.md`；[AMR] `git -C /Users/chenyouting/amr-g7-plus-thor show origin/main:docs/SCENE_GRAPH.md`
