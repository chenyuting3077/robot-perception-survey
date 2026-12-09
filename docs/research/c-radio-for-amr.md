# C-RADIO 在 AMR 上除了 scene graph 之外還能怎麼用

調查日期：2026-12-09。只採一手來源（論文、官方 repo／README、HF／NGC model card、原始碼）；二手整理只用來找線索。推測會標「推測」並寫驗證方式。
模型基本資料、授權、文字對齊、dense 特徵、速度、載入方式已在 AMR repo 的 `amr-g7-plus-thor@a03814e:docs/research/c-radio.md` 寫過（下文簡稱 `c-radio.md`），本文只引用不重做。

縮寫：`R` = https://github.com/NVlabs/RADIO；`TR` = C-RADIOv4 Tech Report https://arxiv.org/abs/2601.17237；`RF` = RayFronts https://arxiv.org/abs/2504.06994；`RS` = RADSeg https://arxiv.org/abs/2511.19704；`WO` = WildOS／ExploRFM https://arxiv.org/abs/2602.19308；`TS` = TravSUITE https://arxiv.org/abs/2610.32130。

證據強度標記：
- A：RADIO 系列特徵，實機跑過
- B：RADIO 系列特徵，只有離線或模擬資料集
- C：同類凍結 ViT 特徵（DINOv2／SigLIP2 等）做同一件事，沒有 RADIO 的直接證據
- D：查不到一手證據，純推測

## 1. 先講結論

- 能查到「RADIO 當機器人視覺特徵」的一手證據只有三條線：開放詞彙 3D 語意地圖（RayFronts、RADSeg）、可通行性＋視覺 frontier（WildOS／ExploRFM，實機 Jetson Orin）、TravSUITE 的 3D 特徵體素地圖（實機 ATV）。
- 沒找到：RADIO 當學習式導航策略（NoMaD／ViNT 類）、world model、VLA 的視覺編碼器；GR00T／Cosmos 用 RADIO 的一手說明沒找到；Isaac 這邊，nvblox 函式庫的 nvblox_torch 有官方 RADIO 特徵層（`RadioFeatureExtractor`、`FeatureLayer`，見 [nvblox-for-amr.md](nvblox-for-amr.md) §3.7，出處 https://github.com/nvidia-isaac/nvblox `docs/pages/torch_examples_deep_features.rst`），但 Isaac ROS 的 ROS 層沒有特徵整合（見第 8 節）。
- NVIDIA 自家把 RADIO 當 VLM 視覺編碼器：Nemotron Nano V2 VL 用 CRadioV2-H（HF card）；`R` README 寫 Llama Nemotron Nano VL 8B 用 C-RADIOv2-VLM。這是語言模型用途，不是機器人用途。
- 同一份 forward 多頭共用，目前有實機證據的只有「分割＋查詢特徵＋可通行性＋frontier」這組（WO）；其他用途（地點辨識、換景偵測、ReID、策略編碼器）對 RADIO 都沒有證據，只能類比 DINOv2／SigLIP2。

## 2. 官方與論文列的下游用法

| 用途 | 內容 | 出處 |
|---|---|---|
| 分類、kNN、語意分割 | ImageNet zero-shot H 83.09／SO400M 82.01；kNN 86.59／85.76；ADE20k 線性探針 55.20／55.14（DINOv3-7B 55.9）；VOC 87.24／87.22 | `TR` Table 1 |
| 深度、法向量、對應（Probe3d） | H：Depth 85.55、Surface 61.70、NAVI 63.44、SPair 60.57；SO400M：85.29、61.91、62.44、60.01（Depth／Surface 只在 Table 4；Table 1 欄名與列數對不上，見第 8 節） | `TR` Table 1、4 |
| 取代 SAM3 的 vision encoder | SA-Co/Gold cgF1：SAM3 平均 54.1；C-RADIOv4 H-G 44.7、H-VDT8 43.7、SO400M-VDT8 40.3；差距最大在 fg_sports_equipment 與 wiki_common；`TR` 自己說追平 SAM3 仍是開放方向 | `TR` Table 5；程式碼 https://github.com/mranzinger/sam3-radio |
| VLM 視覺編碼器 | Nemotron Nano V2 VL：CRadioV2-H，NVIDIA Open Model License | https://huggingface.co/nvidia/NVIDIA-Nemotron-Nano-12B-v2-VL-BF16 ；`R` README（Nano VL 8B 用 C-RADIOv2-VLM） |
| 自駕資料檢索 | C-RADIOv4-H-AV：只微調 siglip2-g adaptor 頭（8.9M 參數），圖文共同空間，輸出 1536 維 adaptor 的前 512 個 PCA 成分；輸入 384×384；A100 測；沒提 Jetson；明說其他相機與領域沒評測 | https://huggingface.co/nvidia/C-RADIOv4-H-AV |
| NVIDIA TAO Toolkit | 列為 foundation model；NGC 有 `radio-clip`（C-RADIOv3 ViT-H/16＋SigLIP2-G 文字頭）部署版，附 TensorRT 吞吐（第 7 節） | `R` README；https://catalog.ngc.nvidia.com/orgs/nvidia/teams/tao/models/radio-clip |
| 第三方開放詞彙分割 2D／3D | RADSeg，見第 3 節 | `R` README |

說明：C-RADIOv4-H-AV card 把 siglip2-g adaptor 輸出維度寫成 1536，這解決了 `c-radio.md` 第 3 節「adaptor 維度為 1536（推測）」的待驗證項目，但只是 H-AV 的 card，不是 SO400M 本體的實測；NGC radio-clip card 在同一頁一處寫 1024、一處寫 1536（見第 8 節）。

## 3. 機器人與導航上用 RADIO 的研究

| 工作 | 任務 | 怎麼用 RADIO | 實機 | 程式碼／授權 | Jetson 速度 |
|---|---|---|---|---|---|
| RayFronts（`RF`） | 開放詞彙 3D 語意地圖＋超出深度範圍的 ray frontier，做目標搜尋 | `radio_v2.5-l`（線上、離線評測）與 `radio_v2.5-b`（吞吐測試）；最後一個 ViT block 換成 NACLIP 的 Gaussian 局部注意力（σ=7.0）；用 SigLIP summary adaptor 把 patch 特徵投到語言空間；輸入 640×640（線上）、224×224（吞吐） | 有限：Zed-X 錄的消防訓練場一段、另有「mobile ground robot」預錄資料；作者寫線上探索「尚未接規劃器驗證」 | MIT（https://github.com/RayFronts/RayFronts）；有 `docker/jetson.Dockerfile`（ROS 2、OpenVDB）、`realtime_orinagx` 預設設定；repo README 預設 encoder 是 NARADIO（`radio_v2.5-b`），並寫 RADSeg 是「更強的 encoder」 | 端到端 8.84 Hz（Orin AGX，224×224、30 cm 體素、PCA 到 100 維、關掉 ray tracing）；encoder 單獨 17.5 Hz；沒有逐元件延遲；作者自述記憶體在線上基線中最高 |
| RADSeg（`RS`） | zero-shot 開放詞彙語意分割，2D 與多視角 RGB-D 的 3D 地圖評測 | 用 RADIO＋自相關遞迴注意力＋自相關全域聚合＋輕量 RADIO-SAM mask 精修；程式碼範例用 `c-radio_v3-b／l`＋SigLIP2；沒有 v4 | 沒有（只有 2D／3D 基準與 Gradio demo，3D 評測借 RayFronts 的環境與設定） | MIT（https://github.com/RADSeg-OVSS/RADSeg）；CVPR'26 Findings | 沒寫 Jetson；只有相對數字：快 3.95 倍、參數少 2.5 倍、RADSeg-base 約 105～106M |
| WildOS／ExploRFM（`WO`） | 野外開放詞彙目標搜尋；ExploRFM 在影像上同時預測可通行性、視覺 frontier、物體相似度，給導航圖的 frontier 節點打分 | 凍結 RADIO＋NACLIP 最後一層＋SigLIP summary adaptor＋SigLIP2 文字；只訓練小的 head（可通行性 BCE、frontier 加權 BCE）；物體相似度不用 head，是 pixel 特徵對查詢向量的 cosine（門檻 0.09）；輸入 540×960、fp16、patch 16、backbone 維度 768、語言對齊維度 1152 | 有：Boston Dynamics Spot（Ouster LiDAR、3 台 RealSense D455），ExploRFM 在 Jetson AGX Orin 跑，定位與 Nav2 在 NUC；野外與市區實測 | Apache-2.0（https://github.com/nasa-jpl/nebula2-wildos，含 `explorfm/`、`explorfm_trainer/`、`frontier_head.ckpt`、`trav_head.ckpt`、ROS 2 Jazzy 啟動檔）；資料集在 HF `leggedrobotics/wildos`；repo 指定 `c-radio_v3-b` 加 `google/siglip2-so400m-patch16-naflex` | ExploRFM 1.4 Hz（Jetson AGX Orin）；沒寫 TensorRT |
| TravSUITE（`TS`） | 自監督、不確定性感知的可通行性（IRL）與地形估計 | 附錄 B 寫用 RayFronts 的 encoder（「Radiov3 with Siglip2 adaptor and NAClip attention」），PCA 到 32 維，投影進 0.4×0.4×0.1 m 體素，與幾何特徵、Talk2Dino 類別分數一起當輸入 | 有：全尺寸 ATV，約 1.4 km 雪地路線 | 論文沒提程式碼或授權 | 沒有 Jetson；4090 筆電 GPU 上特徵抽取約 26 ms、整體約 5 Hz（體素 31.1 ms、BEV 25.9 ms 推論，平均值） |

導航策略用 RADIO 當 encoder：搜尋 arXiv（RADIO／C-RADIO／AM-RADIO＋navigation／VLA／NoMaD）沒找到任何一篇，見第 8 節。

## 4. 主要段落：C-RADIO 的 encoder feature 還能怎麼用（這台 AMR）

前提：C-RADIOv4 一次 forward 產生 backbone 的 summary（一個向量）與 dense patch token（每 16 px 一個），再由 adaptor 頭轉成 `siglip2-g`（語言對齊）、`dino_v3`（外觀／幾何）、`sam3` 三種特徵（頭定義見 `c-radio.md` 第 3 節）。下表「Thor 額外成本」除另有說明外，都是推測：共用同一次 forward，故 backbone 成本為零，額外成本只剩頭與下游計算。已知的實測成本是 scene graph 現有路徑：分割約 65 ms、特徵約 2 ms（`amr-g7-plus-thor@a03814e:docs/SCENE_GRAPH.md` 設計取捨表）；同文件「實測」一節另有一組分割 35 ms、特徵 28 ms 的數字，兩處不一致，見第 8 節。

| # | 用途 | 用哪個特徵 | 額外 head／模型 | 主要證據（標記） | Thor 額外成本 | 推測與驗證 |
|---|---|---|---|---|---|---|
| 1 | 地點辨識／重定位候選／迴圈偵測（補 NDT 失效時的全域重定位） | summary（siglip2-g 或 dino_v3 頭，或 backbone）做全域向量；或 patch token 做 AnyLoc 式 VLAD | 向量庫＋（可選）VLAD 詞彙表；幾何驗證（NDT／ICP） | AnyLoc（https://arxiv.org/abs/2308.00688）：DINOv2 ViT-G/14 第 31 層 value 特徵＋無監督 VLAD，跨結構化與非結構化場景，勝 CLIP-CLS 平均；DL-VINS-Factory 用 DINOv2 ViT-S/14＋VLAD 做 keyframe 迴圈（C）；C-RADIOv4-H-AV card 把 siglip2-g 頭微調成圖像檢索（B，自駕資料，沒測地點辨識）。RADIO 本身沒有 VPR 論文 | 推測：幾乎零（summary 免費；patch 池化是小矩陣運算） | 推測：dino_v3 頭的 patch 特徵做 VLAD 可達 AnyLoc 等級，但沒有人量過。驗證：用既有 bag 的 keyframe，對同一棟樓不同日期的路線，比 summary、GeM、VLAD 的 recall@1／5，與 NDT 發散時的救回率；對照 AnyLoc 的 DINOv2 基線 |
| 2 | ReMEmbR 檢索向量 | summary 或 mask 內平均的 siglip2-g 特徵（與文字同空間） | 向量庫欄位；文字查詢走 `siglip2-g` 文字塔 | ReMEmbR（https://arxiv.org/abs/2409.13682）：VILA 對影片段落生成文字描述，用 mxbai-embed-large-v1 做文字向量，連同位置與時間進向量資料庫，LLM 代理有文字、位置、時間三種檢索工具；論文沒有存影像向量（C，是對照用的現況，不是 RADIO 證據） | 推測：影像向量免費；跟 VLM 描述並存 | 推測：同時存 siglip2-g 影像向量，可讓「找紅色滅火器」直接做圖文檢索，補 VLM 描述漏掉的物體。驗證：同一份 bag 與 NaVQA 風格問答，比「只用描述文字」vs「描述＋影像向量」的召回；注意 siglip2-g 是 1536 維、現行 SigLIP2 so400m 是 1152 維，向量庫要分欄 |
| 3 | 可通行性／語意 costmap（地毯、斜坡、電線、玻璃） | dense patch（backbone 或 dino_v3 頭）；語意類別可用 siglip2-g patch 對文字 | 小 head（ExploRFM 做法：凍結特徵＋BCE head）；影像到地面的投影（深度＋TF） | WO：凍結 RADIO＋小 head 預測可通行性，Jetson AGX Orin 1.4 Hz、540×960，實機 Spot（A）；TS：PCA 32 維特徵進體素＋自監督，實機 ATV（A）。注意 WO 沒有把視覺可通行性當 costmap，只用 >0.9 的像素做影像空間路徑可達性判斷，作者寫視覺輸出「缺乏導航圖的幾何一致性與安全保證」 | 推測：head 很小；主要成本是 backbone，若與 scene graph 共用則接近零 | 推測：地毯、斜坡可由 head 學到；玻璃與細電線在 16 px patch 下難（沒有一手證據）。驗證：影子模式，不進 Nav2：用 nvblox／LiDAR／輪速自監督標籤訓練 head，與 nvblox costmap 逐格比對，統計「視覺說不可走、nvblox 說可走」與反向的差異，並挑玻璃門、電線的 bag 片段人工看 |
| 4 | 場景變化偵測：scene graph「物體消失」（#112） | 同一位置前後兩次的 dino_v3 或 backbone patch 特徵差異 | 位姿對齊（NDT）＋把舊視角特徵投到新視角（深度）；或 patch 級 cosine 差 | 「Robust Scene Change Detection Using Visual Foundation Models and Cross-Attention」（https://arxiv.org/abs/2409.16850）：凍結 DINOv2＋cross-attention 偵測視角不同的變化（C）。RADIO 沒有證據。#112 現況：TSDF 投票只抓到 1/9 的搬走物體（amr-g7-plus-thor #112，B1 run） | 推測：低；與 TSDF 方法並行 | 推測：特徵差異可補 TSDF 在「舊位置讀不到空」的盲點，但視角差與光照變化會造成誤報。驗證：用 #112 提到的 B1 run（`datasets/s106/b1/keyframes.pkl`）的 9 個搬走物體，量特徵差分 recall／誤報，與現行 TSDF 方法並排 |
| 5 | 人員重識別（人跟隨 #32：旁人走入不改追對象） | 人框內的 dino_v3 或 siglip2-g 特徵（summary 或 mask 池化） | 2D 追蹤器＋深度；多半仍需要 ReID 專用模型 | 「Person Re-ID in 2025」（https://arxiv.org/abs/2601.20598）：9 個資料集、zero-shot 凍結特徵 mAP：DINOv2 0.3～4.7（作者說不足以辨識身分）、SigLIP2 約 1.3～15.3（較穩定）、CLIP 0.1～2.7；CLIP-ReID 等監督／混合方法最強，但跨域差（C，沒有 RADIO）。論文文字與表格有數字衝突，見第 8 節 | 推測：低（人框池化） | 推測：凍結 RADIO 特徵單獨不夠當 ReID；較合理是「追蹤器＋深度連續性」為主、外觀特徵只當輔助打分。驗證：錄「目標與旁人交錯」的 bag，量換人率；比 dino_v3、siglip2-g 特徵 vs 專用 ReID 模型當輔助的差別 |
| 6 | 學習式導航策略／world model 的視覺編碼器 | backbone dense patch（或 summary）當 token | 重新訓練策略；對 NoMaD 還要改 goal encoder | NoMaD 原碼（https://github.com/robodhruv/visualnav-transformer `nomad_vint.py`）：obs encoder 與 goal encoder 都是 `efficientnet-b0`，編碼維度 512，goal encoder 輸入是 obs＋goal 疊成 6 通道；NWM（https://arxiv.org/abs/2412.03572）用 Stable Diffusion VAE tokenizer 的潛在空間做生成。RADIO、DINOv2 當這兩者編碼器：查不到一手證據（D） | 推測：若共用 forward，編碼器成本近零，但 token 數遠多於 EfficientNet 的單一向量，策略端算力上升 | 推測：換成凍結 RADIO 特徵可能提升跨環境泛化，但沒有證據；且 NoMaD 的 6 通道 goal encoder 不能直接換，要重訓；NWM 的 VAE 潛在空間要能還原像素，RADIO 特徵不能直接取代，只可能當輔助目標或特徵空間預測（沒有證據）。驗證：用我們收的資料，凍結 RADIO（或其池化後 summary）做離線行為複製：比 EfficientNet-b0 的動作預測誤差與影子模式下與 Nav2 的偏差 |
| 7 | 在 nvblox 上做 3D 特徵／語意地圖（RayFronts 式） | siglip2-g（經 NACLIP 式修改）或 dino_v3 patch，PCA 降維 | 體素特徵層（與 nvblox TSDF 對齊）；可能需要把 NACLIP 注意力改在最後一層 | RF（B／有限實機）：Orin AGX 8.84 Hz、224×224、30 cm 體素、PCA 100；MIT，有 Jetson Dockerfile；TS（A）：PCA 32 維體素；RS 只量 3D 評測。這些都用 v2.5／v3，v4 沒人量 | 推測：Thor 上 backbone 共用；體素融合另算，RF 自述記憶體高 | 推測：直接用 scene graph 同一次 forward 的 patch 特徵，投影到 nvblox 的深度格子，再 PCA 存到我們自己的 5 cm 格或粗體素。驗證：離線重播 bag，把 siglip2-g patch 對查詢文字的 cosine 投到格子，與 scene graph 的 GT 框比對命中率；先跑 RayFronts 的 `realtime_orinagx` 設定當基線。官方路線：nvblox_torch 已有 RADIO 特徵層（`RadioFeatureExtractor`＋`Mapper.add_feature_frame`，特徵存 `FeatureLayer`），但官方範例要 >10 GB GPU，且 ROS 層沒有特徵整合，見 [nvblox-for-amr.md](nvblox-for-amr.md) §3.7 |
| 8 | Keyframe 挑選（取代「轉太快跳過」的規則） | summary 與上一個 keyframe 的距離 | 無 | 沒有 RADIO 的一手證據（D）；「語意新穎度」做法需另找 | 推測：近零 | 推測：summary 與最近 N 張的最大 cosine 低於門檻才收，可減少重複 keyframe。驗證：同一路線以舊規則與新規則收 keyframe，比 scene graph 最終 GT 命中與總 keyframe 數 |
| 9 | 異常／障礙物偵測（不在已知地圖上的東西） | dino_v3 patch 特徵與記憶庫的最近鄰距離 | 正常場景特徵庫 | AnomalyDINO（https://arxiv.org/abs/2405.14529，WACV 2025）：DINOv2 patch 最近鄰，免訓練，MVTec-AD 單樣本 AUROC 96.6%（C；工業檢測，不是移動機器人）。RADIO 沒有證據 | 推測：最近鄰搜尋成本隨庫大小增加 | 推測：只能當輔助，不能取代 LiDAR 避障。驗證：在固定路線上收「正常」特徵庫，再放入未見過的物體，量偵測率與誤報 |
| 10 | 視覺 frontier／語意導航目標（搜尋「那邊可能有 X」） | siglip2-g patch 對文字 cosine＋可通行性 head | frontier head（WO 已開源 `frontier_head.ckpt`） | WO（A）：Spot 野外與市區實測；但資料為戶外 off-road，室內未驗證 | 推測：head 小；若可通行性 head 已有即共用 | 推測：與 ReMEmbR 的「走去找」互補。驗證：先用 WO 的 checkpoint 在我們的室內 bag 影像上跑，目視看 frontier 與可通行性輸出品質 |

### 4.1 一次 forward 共用

- 現況：scene graph 已用一次 forward 取分割詞表、siglip2-g 查詢特徵、dino_v3 外觀特徵（`docs/SCENE_GRAPH.md`）。WO 的做法也是一次 backbone 同時給可通行性、frontier、物體相似度三個輸出（A，Jetson Orin 1.4 Hz，540×960）。
- 推測：把同一份 dense token 與 summary 存成 feature cache（例如記憶體中環形緩衝），讓可通行性 head、地點辨識、ReMEmbR、策略編碼器各自取用，省 GPU。要注意的是各用途要的解析度、更新頻率不同（scene graph 只在 keyframe 跑，可通行性與導航策略要連續跑），所以「共用」實際上受限於最高頻的那個用途。驗證：在 Thor 上量三種負載組合（只 scene graph／加可通行性 head 連續跑／再加 vLLM 與 nvblox 同時）下 backbone 延遲與 GPU 使用率，確認 vLLM Qwen 35B 與 nvblox 同跑時的相互干擾。

### 4.2 SAM3 頭與深度的用途

- `sam3` 頭是 teacher 頭，用途是替換 SAM3 的 vision encoder，decoder 仍是 SAM3（`TR` §3）；`TR` 寫 SAM3 teacher 本身在他們選的基準上沒有進步，納入是為了能替換 backbone。Table 5 顯示換上 C-RADIOv4 後 SA-Co/Gold 平均 cgF1 掉到 40.3～44.7（SAM3 54.1）。
- 對我們：若要做 SAM3 式「文字提示的實例分割」，可以用 sam3-radio 讓 backbone 與 scene graph 共用；但需要跑 SAM3 decoder 與相關模型（額外算力），且現行詞表分割已夠用。這項屬推測，沒有人在機器人上用過。驗證：先量 sam3-radio 在 Thor 上的總延遲與記憶體，再比對同一批 keyframe 上與現行詞表分割的物體 IoU。
- 深度：`TR` 只報 Probe3d 的 Depth 探針（線性探針；H 85.55、SO400M 85.29，指標定義我沒對到，見第 8 節）。沒有一手來源說 RADIO 可直接輸出公制深度或比 RealSense／nvblox 深度更好。我們已有 RealSense 深度，這項優先度低（推測）。

## 5. 對這台 AMR 的其他候選

- 可通行性或語意 costmap 進 Nav2：見第 4 節 #3。一手證據（WO）顯示視覺可通行性被用在「影像空間可達性＋frontier 打分」，沒有直接進 local costmap；作者自己指出視覺輸出缺乏幾何安全保證。推測：先做影子模式，把視覺可通行性當 costmap 之外的一個旁路層，不進 Nav2 控制；等比對數字夠好再評估是否當 nvblox costmap 的附加 layer。
- 學習式導航策略編碼器：見第 4 節 #6。NoMaD／ViNT 原碼用 EfficientNet-b0；RADIO 作為該類策略的編碼器沒有證據。
- 3D 特徵／語意地圖：見第 4 節 #7。

## 6. 比較表（用法 × 需要的 RADIO 頭 × 額外模型 × 算力 × 證據強度）

| 用法 | RADIO 頭 | 額外模型 | 算力（Thor，推測） | 證據強度 |
|---|---|---|---|---|
| 物體 scene graph（現況） | backbone＋siglip2-g＋dino_v3 | 詞表、VLM 命名 | 分割約 65 ms／keyframe（實測，AMR repo） | 本專案 sim 與實機重播 |
| 可通行性＋視覺 frontier | backbone dense＋小 head（siglip2-g 做物體相似度） | ExploRFM 兩個 head（開源 Apache-2.0） | head 小，backbone 共用則近零；WO 在 Orin 1.4 Hz（540×960） | A（Spot 實機），戶外 |
| 開放詞彙 3D 特徵地圖 | siglip2-g（NACLIP 式）＋PCA | 體素融合 | RF 在 Orin 8.84 Hz（224×224、v2.5-b）；記憶體高 | B／有限實機（v2.5、v3，沒有 v4） |
| 3D 特徵體素地圖＋自監督可通行性 | backbone dense | 小網路（TS） | 4090 筆電 約 5 Hz；特徵抽取 26 ms | A（ATV），沒有 Jetson |
| 地點辨識／重定位 | summary 或 patch VLAD | 向量庫、幾何驗證 | 近零 | C（AnyLoc、DL-VINS-Factory 為 DINOv2） |
| ReMEmbR 影像向量 | siglip2-g summary／池化 | 向量庫欄位 | 近零 | D（ReMEmbR 現況只存文字向量） |
| 換景偵測（#112） | dino_v3 patch | 位姿對齊、差分 | 低 | C（DINOv2 變化偵測） |
| 人員 ReID（#32） | dino_v3／siglip2-g 池化 | 追蹤器、深度，可能要專用 ReID | 低 | C，且證據顯示凍結特徵偏弱 |
| 學習式策略編碼器 | backbone dense／summary | 重訓策略 | 策略端 token 變多 | D |
| world model 編碼器 | backbone dense | 重訓；NWM 用 VAE 潛在空間 | 未知 | D |
| SAM3 實例分割 | sam3 | SAM3 decoder | 未知 | B（`TR` Table 5，A100） |
| 異常偵測 | dino_v3 patch | 特徵庫 | 隨庫大小 | C（AnomalyDINO，工業檢測） |
| keyframe 挑選 | summary | 無 | 近零 | D |

## 7. Jetson（Orin／Thor）部署

`c-radio.md` 第 6 節已寫「官方沒有 v4 的 Jetson 數字、TensorRT 匯出沒有官方教學、#59 只針對 E-RADIO」。本次新增的一手數字：

- NGC `radio-clip`（C-RADIOv3 ViT-H/16＋SigLIP2-G 文字頭；224×224、FP16、TensorRT `trtexec`、只含 vision encoder、推論吞吐、card 沒寫單位，應為每秒張數，推測）：
  - Jetson AGX Orin：BS1 45、BS2 31、BS4 18、BS8 9、BS16 5、BS32 2、BS64 1、BS128 1。環境 JP7.2 b19、TensorRT 10.13.3.9、CUDA 12.9、MAXN。
  - Jetson AGX Thor T5000：BS1 78、BS2 76、BS4 54、BS8 32、BS16 16、BS32 8、BS64 4、BS128 2。環境 JP7.1 b148、TensorRT 10.13.3.9、CUDA 13.0、120 W、`jetson_clocks`。
  - 出處：https://catalog.ngc.nvidia.com/orgs/nvidia/teams/tao/models/radio-clip 。這是 v3 的 H 模型、224×224，與我們用的 v4 SO400M、512 px 以上不能直接換算；它證明 C-RADIO 系列至少有官方 TensorRT 路徑，且 TensorRT 輸入名為 `pixel_values:1x3x224x224`（FP16）。
- ExploRFM：Jetson AGX Orin 1.4 Hz，540×960，fp16，backbone 為 C-RADIOv3-B（`WO` 與其 repo）；repo 未提 TensorRT。
- RayFronts：Orin AGX 上 encoder 單獨 17.5 Hz（`radio_v2.5-b`，224×224）、端到端 8.84 Hz（`RF`）。
- NVIDIA 官方模型卡：C-RADIOv4-H-AV card 與 Nemotron VL card 的測試硬體沒有 Jetson；通用的 C-RADIOv4 card 把 Jetson 列為支援微架構（`c-radio.md` 已寫，是範本文字）。
- 推測：Thor 上 v4 SO400M 在 512～1024 px 的延遲落在「分割每張約 65 ms」已知點附近（來自 `docs/SCENE_GRAPH.md`，解析度未寫）；要做連續可通行性（≥5 Hz）需要 TensorRT 或降解析度。驗證：用 NGC 的 `trtexec` 命令與同一版 TensorRT 在 Thor 匯出 SO400M，量 224／512／768／1024 px、有無 ViTDet 的 FP16 延遲與記憶體。

## 8. 查不到或互相矛盾

查不到：
- RADIO（任何版本）當策略或導航模型（NoMaD／ViNT／NWM／VLA）視覺編碼器的論文：arXiv 搜尋無結果。
- DINOv2 取代 EfficientNet 於 NoMaD／ViNT 的對照實驗：沒找到。ViNT 使用 EfficientNet 這點我只有二手來源（RVN-Bench https://arxiv.org/pdf/2603.03953 的敘述）；NoMaD 的 EfficientNet-b0 我讀到原始碼確認。
- GR00T、Cosmos 使用 RADIO：`R` README 明列沒有提到；GR00T N1.6 頁面寫 base VLM 是內部 Cosmos-2B VLM 變體，沒寫 RADIO。沒有查到反證，也沒有證據。Isaac 這邊不是查不到：nvblox_torch 有官方 RADIO 特徵層（`RadioFeatureExtractor`、`FeatureLayer`，範例用 AM-RADIO、>10 GB GPU），Isaac ROS nvblox 的 ROS 層沒有特徵整合，見 [nvblox-for-amr.md](nvblox-for-amr.md) §3.7（出處 https://github.com/nvidia-isaac/nvblox `release-notes.md` v0.0.8、`docs/pages/torch_examples_deep_features.rst`）。其他 Isaac ROS 套件我沒逐一讀。
- C-RADIOv4 在 Jetson／Thor 的實測延遲；v4 的開放詞彙分割或 patch 對文字的驗證（沿用 `c-radio.md`）。
- 單一 RADIO 在地點辨識、換景偵測、ReID、keyframe 挑選、異常偵測的任何論文。
- RayFronts 與 TravSUITE 的細節：TS 沒寫輸入解析度與授權；RF 沒有逐元件延遲。
- WO 論文的訓練標籤來源與 Limitations 6-B 我沒讀到（網頁抓取被截斷）。
- ReMEmbR 程式碼的授權（論文頁沒寫，我沒讀 repo `NVIDIA-AI-IOT/remembr`）。
- NoMaD／NWM／AnyLoc／TravSUITE 論文的程式碼授權：論文頁只有 arXiv 的 CC 授權，沒有程式碼授權。

互相矛盾：
- RayFronts 用的 RADIO 版本：`RF` 論文寫 `radio_v2.5-l／-b`，TS 附錄寫 RayFronts 的 encoder 是「Radiov3」；RayFronts README 的範例也用 `radio_v2.5-b`。以 `RF` 論文與 README 為準，TS 的說法與之不符。
- WO 的 RADIO 版本：論文只寫 RADIO、backbone 維度 768、語言維度 1152；repo 寫 `c-radio_v3-b`＋`google/siglip2-so400m-patch16-naflex`（768＝B 的隱藏維度、1152＝so400m 的投影維度，兩邊吻合，推測）；專案頁沒提 RADIO。
- `RF` 論文自己：離線評測解析度表寫 640×480、文字寫 480×640；摘要與文字寫 +9.63% mIoU，Table II 實際差 11.32（41.29 vs 29.97）。
- RADSeg：專案頁沒寫 RADIO 版本，repo 範例是 `c-radio_v3-b／l`；`R` README 稱它「extends RADIO to 2D and 3D」，RADSeg repo 實際只含 3D 評測，不是線上 3D 建圖。
- `TR` Table 1：Probe3d 欄標 Depth、Surface、NAVI、SPair、Normals，但列只有四個值；Table 4 才有 Depth 與 Surface，且 SO400M 被標成「SO440M」（筆誤，推測）。
- NGC `radio-clip` card：概覽寫嵌入維度 1024，TensorRT 匯出段寫 1536；授權欄同時有「NVIDIA proprietary」、Open Model License 與 Apache 2.0。
- `2601.20598`：結論引用的 CLIP-ReID 數字（CelebReID 5.8%、LasT 8.7%）與 Table 2（7.93%、16.32%）不同；結論說 SigLIP2 在 LasT 最強，表中 CLIP-ReID 在 LasT 較高。引用該論文時以 Table 2 與「凍結 DINOv2／CLIP 很弱」這個方向性結論為準。
- AMR repo `docs/SCENE_GRAPH.md`：設計取捨表寫分割約 65 ms、特徵約 2 ms；「實測」一節寫分割 35 ms、特徵 28 ms、總計 241 ms（不同資料、不同版本，兩者可能都對，我沒有驗證）。

## 9. 建議先試的 2～3 項與最小驗證實驗

配合使用者方向（Nav2 不換、先收資料、學習式模型影子模式旁聽），三項都不碰 Nav2 控制。

1. 收資料時順便存 C-RADIO 特徵快取（支撐 #3、#1、#6、#7 的前提）。
   - 做法：在既有 `--record` keyframe 錄影旁，每張存 summary（siglip2-g、dino_v3）與 NCHW patch 特徵（可降精度到 fp16、PCA 到 64～128 維以控制體積），並記下模型名、解析度、adaptor 名稱（沿用 scene graph 的「圖檔記錄特徵模型名稱」做法）。
   - 最小實驗：同一條路線錄一次，量每張額外磁碟與 forward 時間，確認 Thor 上與 vLLM、nvblox 同時跑時分割延遲相對 65 ms 增加多少。
   - 成功標準：增加量小到不影響現有 keyframe 頻率（推測）。

2. 可通行性影子模式（#3、#10）。
   - 做法：先用 WildOS 開源的 `trav_head.ckpt`、`frontier_head.ckpt`（Apache-2.0，C-RADIOv3-B）在我們的室內 bag 上跑，目視檢查；再用我們的資料以 nvblox／LiDAR／輪速自監督標籤訓練一個小 head 接在 C-RADIOv4 特徵上。
   - 最小實驗：選含地毯、斜坡、玻璃門、電線的 bag 片段，逐格比對視覺可通行性與 nvblox costmap，統計不一致格的比例與型態；不接 Nav2。
   - 風險：WO 的 head 用 v3-B 訓練，不能直接掛在 v4 特徵上（特徵空間不同，推測）；玻璃與細電線可能學不到。

3. 地點辨識離線評測（#1），順帶評估 #4 換景偵測。
   - 做法：用已有 bag 與 NDT 位姿當 GT，比較 summary、GeM、AnyLoc 式 VLAD 三種全域描述，對照 DINOv2 基線（AnyLoc 做法）；描述向量先用 siglip2-g 與 dino_v3 兩個頭。
   - 最小實驗：同一棟樓兩天以上的路線，算 recall@1／5 與 NDT 重定位失敗時的救回率；同時挑 #112 的 B1 run 九個搬走物體，量 dino_v3 patch 差分的 recall 與誤報，與 TSDF 的 1/9 比。
   - 成本低（全離線、不佔 Thor 即時算力），且結果可決定要不要把全域向量放進 ReMEmbR（#2）。

暫不建議：學習式策略與 world model 的 RADIO 編碼器（沒有證據、需重訓，等收夠資料後用離線行為複製再比 EfficientNet-b0）；人員 ReID（證據顯示凍結特徵弱，先用追蹤器＋深度連續性）。
