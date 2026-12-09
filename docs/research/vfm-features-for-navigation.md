# 視覺基礎模型特徵（CLIP／SigLIP／DINO／SAM）做導航與建圖，能否改用 C-RADIOv4 的對應頭

調查日期：2026-12-09。只採一手來源（論文本文、官方 repo／README、HF config、GitHub API 授權欄）；二手整理只用來找線索，每個說法都回到論文或 repo 確認。推測會標「推測」並寫驗證方式。
RADIO 本身在機器人上的用法（RayFronts、RADSeg、WildOS／ExploRFM、TravSUITE）已在 `c-radio-for-amr.md` 寫過，本文不重做，只引用；nvblox 見 `nvblox-for-amr.md`。

縮寫：`TR` = C-RADIOv4 Tech Report https://arxiv.org/abs/2601.17237；`CR` = 同資料夾 `c-radio-for-amr.md`。論文一律寫 arXiv 編號，連結為 `https://arxiv.org/abs/<編號>`。

**證據強度**（指「該用途在原模型上」的證據，不是 RADIO 的）：
- E1：實機，輪式室內（和這台 AMR 最像）
- E2：實機，其他機型（四足、人形、戶外）
- E3：只有模擬或離線資料集
- E4：只有摘要或我沒讀到實機段落

**RADIO 直接證據**：有人拿 RADIO 系列特徵做同一件事的記為「有」，否則「無」。除 CR 與本文第 3 節標出的少數幾篇，其餘「換成 C-RADIOv4 頭」都是推測。

## 1. 先講結論

1. 讀過的方法，視覺模型只有四種用法：(a) 全域向量（CLIP／SigLIP 的 CLS 或 summary）做檢索與打分；(b) dense patch 特徵（CLIP 對齊的像素特徵、DINO patch）投影到地圖；(c) SAM 出遮罩，再對遮罩內區域取 (a)；(d) 當策略或 VLM 的視覺編碼器，跟下游一起訓練或微調。(a)(b)(c) 可以換 C-RADIOv4 頭而不重訓；(d) 一定要重訓下游。
2. 很多「看起來用 CLIP／DINO」的方法其實不是：VLFM 的 value map 用 BLIP-2 ITM，偵測用 GroundingDINO（那是偵測器，不是 DINO 特徵）；ESC 用 GLIP；InstructNav 用 GPT-4V＋GLEE；NaVid／Uni-NaVid 的 EVA-CLIP、NaVILA 的 VILA 視覺塔在 VLM 裡面。這些沒有 C-RADIO 頭可「直接」替換，要嘛換成 siglip2-g 分數（需重調門檻），要嘛整個 VLM 重訓。
3. 對這台 AMR（輪式、室內、Nav2 不換）證據最強的是三件：
   - `FAINT`（2509.11791）：凍結的多教師蒸餾編碼器 Theia-Tiny（教師含 CLIP、DINOv2、Depth Anything、SAM 類）做導航策略，TurtleBot4＋Jetson Orin AGX、4 Hz，實機成功率 0.80；同架構換成凍結 ImageNet EfficientNet-B0 只有 0.13，ViNT（EfficientNet 未凍結）0.40。這是「蒸餾型凍結編碼器優於 ImageNet CNN」最接近 RADIO 的一手證據（E1），但 Theia 不是 RADIO。
   - `Memory Over Maps`（2603.20530）：SigLIP2 嵌入＋FAISS 檢索、VLM 重排、SAM 3 切目標，不建全域地圖；Spot 實機 22/25（88%）。它用的三個模型剛好對應 C-RADIOv4 的 siglip2-g 與 sam3 頭（E2）。
   - `R2F`（2603.08475）：RayFronts 式語意射線 frontier，影像特徵用 NA-RADIO、查詢用 SigLIP；TIAGo 實機，筆電 RTX 4070 8 GB 上 25 Hz（E1，且是 RADIO 直接證據，CR 沒收這篇）。
4. 沒有人用 C-RADIOv4 頭做過這些事（RADIO 直接證據都是 v2.5／v3，見 CR）；所以所有「可替換」都停在推測，驗證方式見第 6 節。
5. 反例要記住：`OWLS`（2610.32596）在真實 4 輪 rover 上，DINOv3 patch 相似度與 DINOv3 語言嵌入當速度場，成功率明顯低於 Grounded SAM 2（室內靜態障礙 40% 與 0% vs 100%，各 5 趟）。DINOv3 patch 當可通行性來源不能假設好用；C-RADIO 的 `dino_v3` 頭是蒸餾自 DINOv3-7B 的特徵頭（`TR` §2.1），不是 DINOv3 的 dino.txt 文字對齊頭，OWLS 的 DINOv3-lang 結果不能直接套到它身上（推測）。
6. 授權提醒：SALAD 的 repo 是 GPL-3.0；OneMap repo 沒有授權檔且 README 寫 Coming Soon；CoWs repo 沒有授權欄；其餘多為 MIT／Apache-2.0／BSD。模型權重授權（CLIP、SAM、LSeg 等）我沒有逐一查。

## 2. C-RADIOv4 頭對照原則

頭對應：`siglip2-g` ↔ CLIP／SigLIP、`dino_v3` ↔ DINO、`sam3` ↔ SAM3 的 vision encoder（`TR` §2.1）。基本資料與基準數字見 CR §2 與 `amr-g7-plus-thor@a03814e:docs/research/c-radio.md`。以下是本文用的對應規則。

| 原本用的 | 在方法裡的角色 | 對應 C-RADIOv4 | 能否直接替換 |
|---|---|---|---|
| CLIP／SigLIP 的 CLS 或 summary | 圖文檢索、對遮罩裁切圖取嵌入、value 打分 | `siglip2-g` 頭 summary，文字走 siglip2-g 文字塔 | 可（推測）。不重訓，但：向量空間與舊 CLIP 不相容，已存的嵌入要重算；cosine 分布不同，門檻要重調 |
| CLIP 對齊的 dense 特徵（LSeg、OpenSeg、SED、MaskCLIP 類） | 像素級語言特徵，投到 3D 或 2D 地圖 | `siglip2-g` 頭的 patch 特徵 | 半可（推測）。一般 ViT 的 patch 與文字對得不好，RayFronts 把最後一層改成 NACLIP 式局部注意力才能用（CR）；v4 沒人量過 |
| DINO／DINOv2／DINOv3 的 patch 特徵 | 相似度、聚類、自監督可通行性、VPR | `dino_v3` 頭 patch，或 backbone patch | 多半可（推測）。特徵空間不同，要重訓下游的小 head 或重建 VLAD 詞彙；已訓練好的 head（如 WVN、STEPP）不能直接掛 |
| DINO 的 CLS | 地點辨識全域向量 | `dino_v3` 頭 summary，或 backbone summary | 推測可；AnyLoc 用的是中層 value 特徵不是 CLS，CR 已列驗證方式 |
| SAM／SAM2 的遮罩 | 提供候選物件、區域 | `sam3` 頭 | 只能換 SAM3 的 vision encoder，解碼器仍是 SAM3（`TR` §3.2）；換上 C-RADIOv4 後 SA-Co cgF1 低於 SAM3 原 encoder，見 CR §4.2。若方法用的是 SAM1／2，要驗證換成 SAM3 提示介面是否相容（推測） |
| 在 VLM 裡面的視覺塔（EVA-CLIP、SigLIP） | LLM 的視覺 token | backbone patch＋重新對齊 | 不能直接換。NVIDIA 自家 Nemotron Nano V2 VL 用 CRadioV2-H（CR §2），表示可行，但要重做視覺語言對齊訓練 |
| 策略的 EfficientNet／ResNet | 端到端導航策略的影像編碼器 | backbone dense／summary | 要重訓策略。有證據顯示凍結蒸餾型或 DINO 編碼器有利（第 3.3 節） |
| BLIP-2 ITM、GLIP、GroundingDINO、GLEE | 偵測或圖文匹配分數 | 無對應頭 | 不能。最多用 siglip2-g 的 cosine 近似 ITM 分數（推測） |

## 3. 逐方法整理

每列：任務；用什麼模型與特徵；怎麼用；實機與機型；平台與速度；程式碼授權（GitHub API 欄位，2026-12-09 查）；對應 C-RADIO 頭與是否重訓。「無」表示論文沒寫，不是沒有。

### 3.1 開放詞彙語意地圖與場景圖

| 方法 | 原用模型與特徵 | 怎麼用 | 實機與平台／速度 | 程式碼授權 | 對應 C-RADIOv4 |
|---|---|---|---|---|---|
| VLMaps（2210.05714，E1） | LSeg 視覺編碼器：每像素嵌入在 CLIP 特徵空間；CLIP 文字 | 以 RGB-D 把像素嵌入投到 2D 格子地圖，文字查詢地圖格；可依物件類別即時生成障礙圖 | 有：HSR 室內導航（記錄 374 幀）；模擬用 Habitat、AI2THOR。速度無 | MIT（vlmaps/vlmaps，2024-07 後無更新） | `siglip2-g` patch 取代 LSeg；LSeg 是專為像素對齊 CLIP 訓練的，換 patch 會有對齊品質風險，要 NACLIP 式處理（推測）。不重訓地圖邏輯 |
| ConceptFusion（2302.07241，E2） | 通用遮罩（Mask2Former 或 SAM）＋ CLIP（OpenAI／OpenCLIP）、AudioCLIP 的全域與區域特徵，做成像素對齊特徵（細節在附錄 A4，我只確認了遮罩來源與 CLIP 套件） | 把像素特徵用 SLAM 同一套表面融合法融進 3D 地圖，支援文字、圖片、聲音、點選查詢 | 有：桌面操作與自駕平台，沒有輪式室內導航。速度無 | MIT（concept-fusion/concept-fusion） | `siglip2-g` summary 取代 CLIP 區域嵌入；`sam3` 頭可出遮罩（需 SAM3 解碼器）。不重訓（推測） |
| ConceptGraphs（2309.16650，E1／E2） | SAM 遮罩＋ CLIP 影像編碼器（文中也寫 DINO 可當 Embed）；LLaVA 標註、GPT-4 | 遮罩→嵌入→3D 融合成物件節點；使用者已調查過，只簡列 | 有：輪式與四足 | MIT（concept-graphs/concept-graphs，2025-10 仍有推送） | 現有 scene graph 就是用 C-RADIO 頭，見 CR |
| HOV-SG（2403.17846，E2） | SAM 遮罩；OpenCLIP ViT-H-14（laion2B）；整張圖、遮罩裁切、去背景裁切三種 CLIP 特徵加權相加 | 階層：樓層→房間→物件；房間以多視角嵌入 k-means 取代表向量，與房間類別文字比 cosine | 有：Boston Dynamics Spot＋Azure Kinect＋3D LiDAR，兩層樓。速度無 | MIT（hovsg/HOV-SG，2026-01 仍有推送） | `siglip2-g` summary 取代 OpenCLIP；三種裁切加權做法可直接沿用；不重訓（推測）。房間分類門檻要重調 |
| Clio（2404.13696，E2） | SAM 段落＋ CLIP 類嵌入（附錄有 OpenCLIP 版本）；以資訊瓶頸依任務聚類 | 即時、只用機載算力建任務導向場景圖 | 有：Spot 加機械臂，線上建圖並抓取。算力型號我沒抓到 | BSD-2-Clause（MIT-SPARK/Clio） | `siglip2-g` summary；不重訓（推測）。已調查過，只簡列 |
| OpenScene（2211.15654，E3） | 2D 端 LSeg 或 OpenSeg 特徵，蒸餾到 3D 網路，使 3D 點特徵與 CLIP 空間共空間 | 3D 點雲零樣本查詢 | 沒有機器人實驗（只在摘要與內文提到應用） | Apache-2.0（pengsongyou/openscene，2023-10 後無更新） | 蒸餾目標可改 `siglip2-g` patch，但那是重訓 3D 網路；與這台 AMR 優先度低 |
| LERF（2303.09553，E3） | 多尺度 CLIP 特徵＋ DINO 特徵做正則（DINO Regularization） | 把 CLIP 嵌入蒸餾進 NeRF，輸出文字查詢的相關性圖；手持手機拍攝約 45 分鐘重建 | 沒有機器人實驗 | MIT（kerrj/lerf） | 可改 `siglip2-g`＋`dino_v3` 當監督，但要重訓場，離線，優先度低 |
| OneMap（2409.11764，E2） | SED 編碼器（逐 patch CLIP 對齊特徵）；不是 DINO | 每個 patch 特徵投影到 3D 再到 2D 地圖，做機率式融合，地圖存可查詢的語言特徵（不像 VLFM 只存某次查詢的分數） | 有：室內四足機（論文寫 legged），Jetson Orin AGX 整體 2 Hz | repo 無授權欄、README 寫 Coming Soon（2025-09 最後推送） | `siglip2-g` patch 取代 SED，是 RayFronts 同路線（CR 已有 Orin 8.84 Hz 數字）。不重訓，但 v4 未量（推測） |
| Memory Over Maps（2603.20530，E2） | SigLIP2 嵌入（變體我沒讀到）＋ FAISS；VLM 重排；SAM 3 切目標 | 不建全域地圖：keyframe 的 SigLIP2 嵌入檢索 top-K，VLM 去除誤報，SAM 3 在候選 keyframe 切目標並用深度反投影成 3D 位置；GOAT-Core 基準 | 有：Spot，場景先用 iPad 掃描、離線建索引，25 趟 22 次成功（88%），只用嵌入檢索 19/25（76%）。速度我沒抓到 | 論文有 GitHub 連結，我沒有查 repo 授權 | `siglip2-g`（取代 SigLIP2）＋ `sam3`（取代 SAM 3 encoder）剛好都有頭；與 ReMEmbR 影像向量與現有 scene graph keyframe 很接近（推測）。sam3 頭效果比 SAM3 低（cgF1 掉），要驗證定位誤差 |

### 3.2 物件目標、探索、VLN

| 方法 | 原用模型與特徵 | 怎麼用 | 實機與平台／速度 | 程式碼授權 | 對應 C-RADIOv4 |
|---|---|---|---|---|---|
| CoWs（2203.10421，E4） | CLIP 影像切成 k 個 patch，逐 patch 取 CLIP 特徵與文字嵌入相乘；另有 Grad-CAM、MDETR 類比較 | 以顯著圖當目標偵測，配傳統 frontier 探索 | 我只讀到摘要與方法段，沒確認實機 | repo（real-stanford/cow）無授權欄 | `siglip2-g` patch 對文字 cosine 即可；做法等同 RayFronts 簡化版，不重訓（推測） |
| ESC（2301.13166，E4） | 偵測用 GLIP（不是 CLIP／DINO）；LLM 提供常識；PSL 做軟約束 | 把房間與物件關係變成 frontier 打分的軟約束 | 我沒讀到實機 | 我沒找到 repo | 無對應頭（GLIP 是偵測器）；只有 LLM 常識部分與 C-RADIO 無關 |
| VLFM（2312.03275，E2） | BLIP-2 ITM 圖文 cosine 做 value map；GroundingDINO 偵測、MobileSAM 切輪廓、ZoeDepth | 以 value map 給 frontier 打分，目標偵測到則走過去 | 有：Spot；模型在筆電 RTX 4090 MaxQ 16 GB 即時跑，無 Hz 數字 | MIT（rai-opensource/vlfm，README 寫「as is、無維護」，2025-11 有推送） | value 來源可換 `siglip2-g` summary 對文字 cosine（推測）；GroundingDINO 與 MobileSAM 無對應頭，可用 sam3 頭取代 MobileSAM。不重訓，但 ITM 分數與 SigLIP cosine 分布不同，要重新校準 value map 的正規化 |
| GOAT（2311.06430，E2） | CLIP 做圖文比對，SuperGlue 做圖與圖比對 | 多模態（文字、圖片、類別）目標的長期終身導航，有記憶 | 有：Spot（量化實驗）、Stretch（質性）。速度無 | GOAT-Bench 等 repo 我沒查到授權 | CLIP 部分換 `siglip2-g`；圖與圖比對要 SuperGlue 類幾何，C-RADIO 頭不取代它 |
| InstructNav（2406.04882，E1） | GPT-4V 與 GLEE 分割（RTX 4090）；沒有 CLIP／DINO | 動態思維鏈＋多源價值地圖 | 有：TurtleBot4（輪式室內），ORBBEC Astra Pro Plus | 我沒找到 repo | 無對應頭；可用性只在「GLEE 換成詞表分割」層次（CR 已有 scene graph 分割），與本題關係低 |
| R2F（2603.08475，E1） | NA-RADIO 的 patch 特徵＋ SigLIP 文字查詢（RayFronts 的後續） | 從深度外射線取樣語意射線，歸到 frontier 區域，以嵌入打分，不做反覆大模型推理 | 有：TIAGo，在筆電（Core Ultra 9 185H、RTX 4070 8 GB）25 Hz | 論文沒寫（我沒查 repo） | RADIO 直接證據；`siglip2-g` patch 即是同路線，v3→v4 要重新驗證 |
| NaVid（2402.15852，E1） | EVA-CLIP 視覺編碼器 → 投影 → Vicuna；影片 token | 單目影片 VLM 直接預測下一步動作 | 有：TurtleBot4＋Kinect DK（輪式室內）；伺服器推論，每個動作 1.2～1.5 s；訓練 24×A100 28 小時 | MIT（jzhzhang/NaVid-VLN-CE） | 不能直接換；換視覺編碼器要重訓投影與 LLM（推測）。優先度低 |
| Uni-NaVid（2412.06224，E2） | EVA-CLIP；token 合併 | 統一 VLN、物件導航、問答、跟隨 | 有：Unitree Go2＋RealSense D455；遠端 A100 推論；論文寫約 0.2 s 一步、5 Hz | MIT（jzhzhang/Uni-NaVid，finetune 與評測碼） | 同上 |
| NaVILA（2412.04453，E2） | VILA（視覺編碼器＋投影＋LLM）。我在論文沒讀到編碼器名稱；HF 模型 config 的 `mm_hidden_size` 是 1152（推測為 SigLIP so400m 的寬度，未驗證） | VLA 產生語言動作，下層 locomotion 策略避障 | 有：Go2、H1、Booster T1；25 條指令 88%。速度無 | Apache-2.0（AnjieCheng/NaVILA） | 同上，要重訓 |

### 3.3 導航策略與基礎模型的視覺編碼器

| 方法 | 編碼器 | 怎麼用 | 實機與平台／速度 | 程式碼授權 | 對應 C-RADIOv4 |
|---|---|---|---|---|---|
| GNM／ViNT／NoMaD（2306.14846、2310.07896，E1） | GNM：MobileNetV2；ViNT、NoMaD：EfficientNet-B0（觀測與目標編碼器，從頭訓練）。出處：2603.25937 Table I 與 CR 對 `nomad_vint.py` 的確認 | 拓樸圖上的影像目標導航；NoMaD 加擴散策略 | 有，多機型 | MIT（robodhruv/visualnav-transformer） | backbone dense／summary 取代；goal encoder 輸入是 obs＋goal 6 通道疊圖，不能直接換，要重訓（CR §4 #6）。NoMaD 作者的消融寫 ViT 編碼器端到端訓練表現差（作者歸因於擴散端到端優化困難，來源為搜尋摘要，我沒讀原文表格），故建議「凍結」特徵 |
| CityWalker（2411.17820，E2） | DINOv2，凍結；版本與尺寸我沒讀到 | 2000+ 小時城市步行影片訓練＋少量專家資料微調，點目標導航 | 有：Unitree Go1 四足，城市戶外 | Apache-2.0（ai4ce/CityWalker，2026-11 有推送） | `dino_v3` 頭或 backbone patch 取代 DINOv2；重訓策略（推測）。室外街景為主，室內不確定 |
| FAINT（2509.11791，E1，重點） | Theia-Tiny（CDDSV）凍結，蒸餾自 CLIP、DINOv2、Depth Anything、SAM 類等 | 拓樸圖影像目標策略，加 binocular 目標編碼器；12M 參數 | 有：TurtleBot4＋ZED 2i＋Jetson Orin AGX，0.3 m/s，子目標與策略各 4 Hz；室內 50 小時以上評測；也部署到無人機 | 論文稱有程式碼與權重（連結我沒展開查授權） | 概念上最接近 C-RADIO（多教師蒸餾、凍結）。Table III：Theia CDDSV＋DAgger 實機 0.80（BC 0.23）、CDIV 0.60、凍結 ImageNet EfficientNet-B0 0.13、ViNT 0.40。換 C-RADIOv4 summary 或 patch：重訓策略（推測），驗證見第 6 節 |
| LiMo（2601.17815，E2） | DINOv2 patch embedding＋ transformer 解碼器（凍結與否我沒確認） | 單張 RGB＋SE(2) 目標，預測路徑，當本地規劃器替代；資料以幾何規劃器擴增 | 有：ANYmal，Jetson Orin 6 Hz | 論文稱釋出資料與模型，沒確認授權 | `dino_v3` patch；重訓 |
| VLD（2512.07976，E3＋實機） | 凍結 DINOv2-Small，224×224 得 257 token×384 | 學習式「視覺距離」當 RL 導航介面，RL 與感知分開訓練 | 模擬為主，附錄 N 有實機（機型我沒抓到） | 未查 | 同 CityWalker；其附錄 F 比較了不同編碼器架構，我沒讀到結果 |
| VISTA（2606.17294，E2） | DINOv3 ViT-S 當 tokenizer | 尺度感知的影像目標導航（以動作歷史條件化），零樣本實機 | 有：Bunker 輪式、Unitree G1 人形、Spot；機載 Jetson Orin（論文圖示，未寫 Hz）；室外、森林為主 | 未查 | `dino_v3` 頭，同家族；重訓（推測） |
| X-Nav（2507.14731） | 我沒確認編碼器（抓到的全文只有 5 KB） | 跨機體端到端導航 | 有實機（輪式與四足，來源為摘要） | 專案頁連結存在，repo 我沒找到 | 查不到，見第 7 節 |
| PoliFormer（2406.20083，E3＋零樣本實機） | 凍結 DINOv2；消融：CLIP ResNet-50 換成 DINOv2 ViT-S，平均成功率 +5.2%（模擬消融，論文語句）。論文並寫「模擬訓練時要保持 ViT 凍結」 | 大規模 RL 訓練的 ObjectNav 策略 | LoCoBot、Stretch RE-1 | 未查 | 支持「DINO 類凍結特徵優於 CLIP ResNet」，仍是模擬 |

**DINOv2 vs EfficientNet／ResNet 的直接對照**：沒有任何一篇在 ViNT／NoMaD 架構內只換編碼器的消融。可用的間接證據只有 FAINT Table III（凍結 EfficientNet-B0 vs 凍結 Theia）與 PoliFormer（CLIP ResNet-50 vs DINOv2 ViT-S）。NoMaD 作者的 ViT 消融是「端到端訓練的 ViT」，結論與「凍結 DINO 編碼器」不同。

### 3.4 地點辨識、重定位、拓樸地圖

| 方法 | 模型與特徵 | 怎麼用 | 實機與速度 | 程式碼授權 | 對應 C-RADIOv4 |
|---|---|---|---|---|---|
| AnyLoc（2308.00688，E2） | DINOv2 ViT-G14，第 31 層 value facet 的 patch 特徵＋無監督 VLAD（詞彙表由領域影像建） | 通用 VPR，結構化與非結構化都測過 | 資料集評測，無機載速度 | BSD-3-Clause（AnyLoc/AnyLoc，2024-03 後無更新） | `dino_v3` patch＋自建 VLAD 詞彙；CR #1 已有驗證方案。無需訓練 backbone，但層與 facet 要重新掃（推測） |
| SALAD（2311.15937，E3） | DINOv2 微調（只解凍最後幾個 block）；最佳傳輸（Sinkhorn）的 NetVLAD 聚合，另加全域 token | 單階段 VPR；論文寫推論速度每張低於 3 ms（GPU 型號我沒抓到） | 資料集評測 | GPL-3.0（serizba/salad）：整合進非 GPL 專案要先評估 | 聚合層要重訓；backbone 換 `dino_v3` 頭需要微調（推測）。凍結 backbone＋自訓聚合頭是最小實驗 |
| BoQ（2405.07364，E3） | DINOv2（BoQ-DINOv2）或 ResNet50（BoQ-ResNet50）；可學習查詢的交叉注意力聚合 | 單階段 VPR，勝過部分兩階段方法 | 資料集評測 | MIT（amaralibey/Bag-of-Queries） | 同上，聚合層重訓 |
| SelaVPR（2402.14505，E3） | DINOv2 ViT-L/14＋輕量 adapter；全域與局部適配；局部特徵直接匹配重排 | 兩階段；重排只用約 3% 的 RANSAC 空間驗證時間（論文語句） | 資料集評測 | MIT（Lu-Feng/SelaVPR，2026-02 有推送） | 要微調，不是凍結特徵直接用 |
| CricaVPR（2402.19231，E3） | 蒸餾版 DINOv2 ViT-B/14，跨影像相關性注意力 | 利用同批影像相關性的全域表示 | 資料集評測 | MIT（Lu-Feng/CricaVPR） | 同上 |
| AnyLoc 進 DPV-SLAM（2601.02723，E3） | 用 AnyLoc（DINOv2＋VLAD）取代 DPV-SLAM 的詞袋迴路偵測 | 室內外資料集上迴路閉合精度與穩健性顯著優於原版 | 資料集；速度我沒抓到 | 未查 | 說明 DINOv2 VPR 進 SLAM 前端是可行的，仍是離線資料集 |

觀察：
- 論文裡的 VPR 評測多半是室外街景（Pitts、MSLS 等，從各論文資料集名稱判斷，我沒逐篇列出）；AnyLoc 附錄列有室內資料集（Baidu Mall、17 Places 等）。這台 AMR 在室內走廊與辦公室，重複紋理多，需要用自己的 bag 驗證。
- 機器人上實際用 DINOv2 VPR 的證據：FAINT 以「place recognition model＋Bayesian filtering」做子目標選擇（來源 2509.11791，模型名我沒追到引用，查不到）；其餘只有 2601.02723 的離線資料集。
- 這類方法的重點在「聚合頭」而不是 backbone，所以換 C-RADIO 的實際工作量是重訓聚合頭或建 VLAD 詞彙，不是整套換。

### 3.5 可通行性與地形

| 方法 | 模型與特徵 | 怎麼用 | 實機與速度 | 程式碼授權 | 對應 C-RADIOv4 |
|---|---|---|---|---|---|
| WVN（2305.08510，E2） | 自監督 DINO（v1 ViT）特徵，含 STEGO 式分割；線上以腿式機器人的接觸與運動訊號當自監督標籤 | 線上學習的可通行性，約數分鐘內適應新環境 | 有：ANYmal，機載 Jetson Orin AGX（ROS 1、PyTorch）；戶外森林草地。無室內。Hz 我沒抓到 | MIT（leggedrobotics/wild_visual_navigation，2026-05 有推送） | `dino_v3` patch 取代 DINO v1，小 head 重訓（推測）。CR 的 ExploRFM 做法等同，但 ExploRFM 也是戶外 |
| STEPP（2501.17594，E2） | DINOv2 密集特徵＋ MLP 編解碼器，從人類行走示範做重建式學習 | 以重建誤差當不可通行分數 | 有：ANYmal，室內與戶外都有實驗，ZED2＋Jetson Orin AGX。Hz 我沒抓到 | 論文寫「code is open-source」，我沒找到 repo，授權查不到 | 室內有證據的少數案例；`dino_v3` 取代 DINOv2，重訓編解碼器（推測）。優先度高，因為是示範學習、不需要標註 |
| CAT（2607.20679，E2） | DINOv3 編碼 RGB 與深度，CLIPSeg 處理地形提示，機器人向量調製 | 依機體能力（四足 vs 輪式）預測密集可通行性 | 有：四足與輪式 skid-steer，嵌入式硬體 4.8 Hz（型號我沒抓到） | HF 有權重（CAT-IROS-2026/cat，授權未查） | `dino_v3` 頭＋ `siglip2-g` patch 對文字，剛好取代 DINOv3＋CLIPSeg；重訓 head（推測） |
| ViTA（2605.29565，E2） | 以 SAM2 的 Hiera-B+ 為基礎做可通行性適配；比較 DINOv3 ViT-B 與 SAM2（作者說這兩者缺乏可通行性理解） | 提示式可通行性分割 | Jetson AGX Orin 約 9 FPS（512×512）；戶外越野 | 未查 | 作者自己的結論是「通用特徵凍結不夠，需要適配」，與 OWLS 一致，要微調 |
| OWLS（2610.32596，E2） | Grounded SAM 2 vs DINOv3 patch 相似度 vs DINOv3 語言嵌入，當最小時間規劃的速度場 | 零樣本 rover 導航 | 有：實體 4 輪 rover，室內與戶外各 5 趟；GSAM2 100／80／100／40%，DINOv3 patch 40／20／40／0%，DINOv3-lang 0／0／0／0%（依序：室內靜態、室內動態、戶外靜態、戶外動態） | 專案頁有，授權未查 | 反例：直接拿 DINO 類 patch 相似度當成本圖不夠；若要用 C-RADIO，建議 siglip2-g 查詢＋ sam3 切割而非 dino_v3 相似度（推測，驗證：同樣 5 趟協議） |
| BEV-Diffusion（2611.24155，E2） | 凍結 DINOv2 ＋ BEV 記憶＋擴散 | 相機單獨的可通行性＋路徑 | 兩種四足（室外輪足、室內小型腿式）；RTX 5090 bfloat16 約 20 Hz | 論文授權 CC BY-NC-ND；程式碼授權未查 | 重訓；論文授權限制要留意 |
| 經驗持續學習可通行性（2609.39755，E2） | 凍結 DINOv3，預接觸描述子映射到五個本體感測指標 | 持續學習地形可通行性 | Unitree Go2，模擬與硬體 | 未查 | `dino_v3` 取代，重訓 |

**室內是否有**：WVN 只有戶外；STEPP、BEV-Diffusion、OWLS 與 CAT 有室內實驗，但機型都是四足或 rover；輪式室內的 DINO／CLIP 可通行性實機，我沒找到（見第 7 節）。

### 3.6 探索與 frontier 打分

- VLFM（見 3.2）：BLIP-2 value map，Spot 實機。
- OneMap（3.1）：特徵地圖取代 value map，Jetson Orin AGX 2 Hz。
- R2F、RayFronts、WildOS／ExploRFM：RADIO 直接證據（R2F 見 3.2，其餘見 CR）。
- OpenFrontier（2603.05377）：用 VLM 的 set-of-marks 給 frontier 打分，Spot 大型室內實機；我沒看到它用 CLIP／DINO 特徵，無對應頭。
- 判斷（推測）：value map 的「分數來源」可以直接用 `siglip2-g` summary 對文字 cosine 取代 BLIP-2 ITM，是這一節最便宜的替換；已有 R2F 與 ExploRFM 在 RADIO 上證明 patch 級做法可行。

## 4. 依用途整理的總表

「RADIO 直接證據」：有＝RADIO 系列特徵做過；無＝沒有。優先度針對這台 AMR（輪式、室內、Nav2 不換、影子模式）。

| 用途 | 代表方法 | 原用模型 | C-RADIOv4 頭 | 證據強度（原模型） | RADIO 直接證據 | 優先度 |
|---|---|---|---|---|---|---|
| 圖文檢索式物件定位（keyframe 檢索＋切割） | Memory Over Maps | SigLIP2＋ SAM 3＋ VLM | `siglip2-g` summary＋ `sam3` | E2（Spot，88%） | 無 | 高 |
| 開放詞彙 2D／3D 特徵地圖 | OneMap、VLMaps、RayFronts | SED／LSeg／NA-RADIO | `siglip2-g` patch | E1（VLMaps，HSR）、E2（OneMap，Orin 2 Hz） | 有（RayFronts、R2F；v2.5／v3） | 中 |
| 物件場景圖 | ConceptGraphs、HOV-SG、Clio | SAM＋ CLIP | `siglip2-g` summary、`sam3` | E1／E2 | 有（本專案） | 已在做 |
| 語意 frontier 與 value map | VLFM、R2F | BLIP-2 ITM、NA-RADIO＋SigLIP | `siglip2-g` | E2（VLFM Spot）、E1（R2F TIAGo，25 Hz） | 有（R2F、ExploRFM） | 高 |
| 凍結特徵當導航策略編碼器 | FAINT、CityWalker、VISTA | Theia-Tiny、DINOv2、DINOv3 ViT-S | backbone summary／patch 或 `dino_v3` | E1（FAINT，TurtleBot4＋Orin） | 無（CR 也無） | 中（影子模式資料有了才做） |
| VLM 式 VLN | NaVid、Uni-NaVid、NaVILA | EVA-CLIP、VILA 視覺塔 | 無（要整套重訓） | E1／E2 | 無 | 低 |
| 地點辨識與重定位 | AnyLoc、SALAD、BoQ、SelaVPR、CricaVPR | DINOv2 | `dino_v3` 或 summary | E3（機器人實機只有 DPV-SLAM 離線） | 無 | 中（補 NDT 失效） |
| 自監督可通行性 | WVN、STEPP、CAT | DINO、DINOv2、DINOv3＋ CLIPSeg | `dino_v3` patch＋小 head | E2（室內四足 STEPP） | 有（ExploRFM、TravSUITE；戶外） | 中 |
| 零樣本語意速度場／成本圖 | OWLS | DINOv3 patch／語言嵌入 vs GSAM2 | `dino_v3` 不建議；`siglip2-g`＋`sam3` | E2（rover，DINOv3 表現差） | 無 | 低 |
| 3D 神經場語言蒸餾 | LERF、OpenScene | CLIP＋ DINO、LSeg／OpenSeg | `siglip2-g`＋ `dino_v3` 當監督 | E3 | 無 | 低 |

## 5. 哪些可以共用 scene graph 那一次 C-RADIO forward（推測）

前提：現行 scene graph 只在 keyframe 跑 forward（CR §4.1），其餘用途頻率更高。

| 用途 | 需要的輸出 | 能否共用 | 理由與條件（推測） |
|---|---|---|---|
| 圖文檢索（keyframe 嵌入存庫） | `siglip2-g` summary | 可，零額外 forward | scene graph 已在算；只要把 summary 多存一欄。維度 1536，與現行 SigLIP2 so400m 的 1152 要分欄（CR #2） |
| Memory Over Maps 式檢索＋切割 | summary＋ `sam3` | 檢索可共用；切割要另跑 SAM3 解碼器 | `sam3` 頭不含解碼器（CR §4.2） |
| 語意 frontier／value map | summary 或 patch 對文字 | 若只在 keyframe 更新，可共用；要連續 2 Hz 以上則不能 | 頻率受限於 keyframe |
| 開放詞彙 3D 特徵地圖 | `siglip2-g` patch（可能需 NACLIP 式最後一層） | 可共用 patch；NACLIP 改最後一層會破壞原本 summary 路徑，要另跑一次（推測，RayFronts 的做法就是改最後一層） | 驗證：比較改前後 summary 的檢索結果 |
| 可通行性 head | backbone／`dino_v3` patch | 只有 keyframe 頻率時可共用；要連續（≥5 Hz）就要獨立連續 forward | 與 CR §4.1 同 |
| 策略編碼器（影子模式） | backbone patch 或 summary | 連續 forward；只能共用同一份 backbone，不能共用 keyframe 結果 | 若把連續 forward 當唯一 forward，scene graph 可抽取其 keyframe 輸出，反過來共用 |
| VPR 全域描述 | `dino_v3` summary 或 patch VLAD | 可共用 | 低頻即可；VLAD 要自建詞彙 |
| VLM 式 VLN（NaVid 類） | 自己的 EVA-CLIP | 不可 | 視覺塔在模型內 |

最簡單的共用架構（推測）：連續 forward（1～2 Hz 起）產生 summary 與 patch，放環形緩衝；keyframe 取其中一幀給 scene graph；其他用途讀同一份。驗證：在 Thor 上量 vLLM Qwen 35B＋nvblox＋連續 forward 同時跑時的延遲，這一項 CR 已列為待量。

## 6. 建議先試的 2～3 項與最小驗證實驗

三項都不碰 Nav2 控制，且沿用已有的 keyframe 與 bag。

1. **語意 value／檢索（取代 BLIP-2 ITM、對照 Memory Over Maps）**
   - 做法：用 `siglip2-g` summary 對文字做 value，與 ReMEmbR 的文字檢索並存；有目標時用 `sam3` 切割並以 nvblox 深度定位。
   - 最小實驗：選室內 20 個物件與 3 種查詢（類別、屬性如「紅色滅火器」、概念如「可以坐的地方」），在已掃描的場景 keyframe 上比：只用 summary 檢索、summary＋VLM 重排（Qwen 已在 Thor）、現行 ReMEmbR 文字描述檢索的 top-1／top-5 命中與定位誤差（公尺）。對照 Memory Over Maps 的 76% vs 88% 是否重現。
   - 成功標準：嵌入檢索不低於現行；VLM 重排帶來的增益與論文同量級（推測）。
2. **凍結 C-RADIO 特徵當策略編碼器的影子模式（對照 FAINT）**
   - 做法：把收來的 bag（Nav2 軌跡當專家）離線訓練小策略，編碼器分三組：凍結 EfficientNet-B0（ImageNet）、凍結 C-RADIOv4 summary、凍結 C-RADIOv4 patch（池化）。
   - 最小實驗：同一份資料、同樣的小頭，量動作預測誤差與影子模式下和 Nav2 的偏差；至少保留「新場地」一組。FAINT 的 0.13 vs 0.80 是實機閉環，離線誤差不能等同，但可先排除明顯無效的選項。
   - 風險：FAINT 的優勢來自 DAgger（BC 0.23 vs DAgger 0.80），只用行為複製可能看不出差異；要有一些 on-policy 資料才公平。
3. **室內可通行性影子模式（對照 STEPP）**
   - 與 CR §9 第 2 項相同，合併執行。
   - 做法：接 `dino_v3` patch 的重建式編解碼器（STEPP 做法），訓練資料用人帶車或遙控走過的路徑；與 nvblox ESDF 逐格比對。
   - 最小實驗：挑含地毯、斜坡、玻璃門、電線的 bag 片段，統計視覺「可走」但 nvblox「不可走」與反向的比例，並抽樣人工看。同時加 OWLS 的對照組：`dino_v3` patch 相似度（不訓練）vs `siglip2-g` 對文字（「地板」「地毯」）＋ `sam3`。
   - 風險：OWLS 顯示不訓練的 DINOv3 patch 相似度很差；STEPP 是在腿式機器人上測的，輪式機器人相機視角較低、樣本分布不同（推測）。

VPR（3.4 節）建議排在第 4 順位：用 CR #1 的驗證方案（同棟樓不同日期的 recall@1／5，加 NDT 發散時救回率），聚合頭可先用 AnyLoc 式免訓練 VLAD。與 CR §9 第 3 項相同，合併執行。

## 7. 查不到或互相矛盾

查不到：
- 輪式室內機器人上，用 DINO／CLIP／SAM 特徵做可通行性的實機論文：沒找到（STEPP、CAT、BEV-Diffusion 與 OWLS 有室內，但機型為四足或 rover；WVN 只有戶外）。
- X-Nav（2507.14731）的視覺編碼器：抓到的全文只有 5 KB，沒確認；專案頁存在，repo 沒找到。
- 在 ViNT／NoMaD 架構內只換編碼器（EfficientNet→DINOv2）的消融：沒找到。NoMaD 的 ViT 消融結論只來自搜尋摘要，我沒有核對原文表格。
- CityWalker 使用的 DINOv2 尺寸與版本；LiMo 的 DINOv2 是否凍結；VLD 實機機型；VISTA 的機載推論速度。
- 多篇方法的程式碼授權：ESC、InstructNav、GOAT 的 repo、X-Nav、STEPP、FAINT、LiMo、VLD、VISTA、CAT、OWLS、ViTA、Memory Over Maps、R2F 我沒查到或沒查；模型權重授權（CLIP、SAM、LSeg 等）全部沒查。
- NaVILA 論文沒有寫視覺編碼器名稱；我只讀到 HF config 的 `mm_hidden_size=1152`，「是 SigLIP so400m」是推測。
- Clio 的機載算力型號、Memory Over Maps 的 SigLIP2 變體與速度、AnyLoc 進 DPV-SLAM 的速度。
- 實際用 SALAD／BoQ／SelaVPR／CricaVPR 做機器人機載閉迴路的一手證據：沒找到（搜尋只找到 AnyLoc 進 DPV-SLAM 與一篇 DINOv2＋LiDAR 迴路論文 2511.05404，我沒讀後者）。
- 這些方法在 C-RADIOv4 上的實測：沒有。

互相矛盾或需要小心：
- 「DINO」一詞：VLFM 的 GroundingDINO 是偵測器，不是 DINO 特徵；LERF 與 WVN 才是 DINO 特徵。不要把「用了 DINO 名稱」當成能換 `dino_v3` 頭。
- DINOv3 當可通行性來源：ViTA 與 OWLS 都說通用 DINOv3 特徵缺乏可通行性理解，CAT 與 VISTA 卻用 DINOv3 做得不錯（CAT 另加 CLIPSeg 與機體向量，VISTA 是導航策略不是可通行性）。這不算矛盾，是「凍結特徵＋有沒有適配」的差別。
- 2603.25937 的表（GNM 用 MobileNetV2、ViNT／NoMaD 用 EfficientNet-B0）與 CR 的原始碼確認一致；CR 自己還有 `radio-clip` card 的 1024／1536 維與 scene graph 速度數字不一致，沿用 CR，不重列。
- FAINT 的 Table III 欄位標頭在 HTML 抽出文字裡不完整；我依內文敘述（BC 與 DAgger 在模擬相近、實機差很大）判定第一欄為實機、第二欄為模擬，數字 0.23／0.80／0.60／0.13／0.40 取自實機欄。若要引用請對原表再確認一次。
- C-RADIOv4 `sam3` 頭的表現：`TR` 自己說追平 SAM3 仍是開放方向，與「`sam3` 頭可取代 SAM3 encoder」的說法有落差（CR 已記）；對 Memory Over Maps 這類流程，定位誤差會受影響，未驗證。
