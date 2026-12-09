# 自駕 world model 進入規劃迴圈：開源工作盤點與 AMR 移植評估

查詢日期：2026-12-09（star 數、授權、repo 內容皆為當日以 GitHub API 查得）。

範圍：重點是「world model 怎麼進到規劃迴圈」。OccWorld、Drive-OccWorld、OccSora 的 AMR 可行性見 [world-models-for-amr-navigation.md](world-models-for-amr-navigation.md)；Vista、GenAD、DriveDreamer、Drive-WM、Epona、GAIA 等影片生成模型的廣度總覽見 [visual-world-models.md](visual-world-models.md)。本文只在必要處簡短提及，不重做。

來源規則：只採論文本身（arXiv 全文）、官方 repo（README、程式碼）。數字皆從論文表格或 README 讀出；經過摘要工具轉述、未回頭對照原文表格的數字會標「（轉述）」。二手搜尋結果只用來找線索（例如 Latent-WAM、WorldRFT、Auto-JEPA、World4Scorer、GraphWorld 是搜尋結果給的線索，之後都回到 arXiv 全文確認）。

## 1. 結論先講

- world model 進到規劃迴圈有四種角色，推論時的成本差很多：
  1. **訓練期輔助任務**（LAW、SSR、Latent-WAM、WorldRFT、DriveWorld、ViDAR）：預測未來潛特徵，只用來塑形 encoder，推論時丟掉，零額外成本。
  2. **候選軌跡評分**（WoTE、World4Drive、World4Scorer、Auto-JEPA 的 scorer、ReSim 的 Video2Reward）：對每條候選軌跡預測未來狀態，再打分選最好的。
  3. **在 world model 裡做 RL / 想像展開**（Think2Drive、Raw2Drive，Dreamer 系列）：policy 在潛空間想像中訓練，推論時不展開。
  4. **生成式閉環模擬 / 評估**（ReSim、Bench2Drive-R、Doe-1）：生成影像當環境，成本最高，成熟度最低。
- 目前沒有一個開源工作在「推論時」做多步 MPC 式的 world model 展開並贏過非 world model 方法；推論時用 world model 的（WoTE、World4Drive）都是單次、並行地對候選軌跡預測，不是迭代展開（依各論文方法段落，見 4.2、4.3）。
- 最值得搬到 AMR 的是兩個想法（依序）：**(a) LAW 式「未來潛特徵預測」輔助損失**（只需影像加 odometry，推論零成本）；**(b) WoTE 式「候選軌跡 + 學出來的評分器」**，因為 Nav2 本來就有候選軌跡，且 AMR 的 2D costmap 可以便宜地產生獎勵標籤。細節與「推測」標註見第 6 節。

## 2. 方法逐項

欄位：角色／感測器／動作與軌跡表示／規劃時域／速度與 GPU／主要數字／開源程度／連結與 star。

### 2.1 LAW（ICLR 2025）

- 角色：訓練期輔助任務（latent world model 預測下一幀潛特徵）。論文沒明說推論時是否使用；程式碼 `projects/mmdet3d_plugin/LAW/LAW.py` 的 `forward_test` 把預測特徵丟棄（接成 `_`），所以推論時不使用（來源：[LAW.py](https://github.com/BraveGroup/LAW/blob/main/projects/mmdet3d_plugin/LAW/LAW.py)）。
- 感測器：僅多相機（nuScenes 6 環景），論文全文未提 LiDAR。
- 動作／軌跡：BEV (x, y) 航點；world model 輸入為當前視覺潛特徵加上預測航點（經 MLP 融合成 action-aware 潛特徵），預測 t+1 潛特徵，損失為 L2。航點數 M 論文未載明。
- 時域：nuScenes 評 1/2/3 s；關鍵幀間隔 0.5 s；消融顯示預測 1.5 s 後的特徵最好（論文 Table 6）。
- 速度與 GPU：推論速度論文未載明（SSR 論文稱 LAW 與 SSR 速度相近）；訓練 8×A6000（nuScenes）。
- 數字（論文 arXiv v2）：
  - nuScenes 開環，perception-free 平均 L2 0.61 m、碰撞 0.30%；perception-based L2 0.49 m、碰撞 0.19%。
  - NAVSIM navtest PDMS 84.6（無潛預測消融為 77.5（轉述））。
  - CARLA Town05 Long：DS 70.1、RC 97.8、IS 0.72。
- 開源：程式碼 + 權重（Google Drive）、Apache-2.0。
- 連結：[repo](https://github.com/BraveGroup/LAW)（400 star）、[arXiv 2406.08481](https://arxiv.org/abs/2406.08481)。

### 2.2 SSR（ICLR 2025）

- 角色：訓練期輔助任務。以 16 個「導航引導 token」作稀疏場景表示，再用 Future Feature Predictor 以輸出軌跡預測下一幀 BEV 特徵並與真實未來 BEV 特徵做 L2 自監督；該模組僅訓練時使用（論文 Fig. 3）。嚴格說它比 LAW 更接近「自監督時序一致性」，但目的相同。
- 感測器：環景多相機 + 高階導航指令。
- 動作／軌跡：BEV 航點。
- 時域：nuScenes 3 s。
- 速度與 GPU：19.6 FPS（RTX 3090）；延遲佔比：影像 backbone + encoder 90.7%，Scenes TokenLearner 7.8%，規劃解碼器 1.5%；訓練 8×3090 約 11 小時。
- 數字（論文，UniAD 式指標）：nuScenes L2 avg 0.75 m、CR 0.15%；CARLA Town05 Long DS 78.9、RC 95.5、IS 0.83。
- 開源：程式碼 + 權重（Google Drive）、Apache-2.0。README 註明重構後釋出權重與論文數字有小差異（README：L2_MAX 0.74、CR_MAX 0.17）。
- 連結：[repo](https://github.com/PeidongLi/SSR)（280 star）、[arXiv 2409.18341](https://arxiv.org/abs/2409.18341)。

### 2.3 World4Drive（ICCV 2025）

- 角色：候選軌跡評分（推論時使用）。為每個「意圖」（K=6 個／指令，共三個指令）預測未來潛特徵，world model selector 以潛空間距離配對，ScoreNet 排序，推論取最高分（論文 4 節）。
- 感測器：僅相機（nuScenes 6 環景 360×640；NAVSIM 前＋左前＋右前拼接 256×1024），不用 LiDAR。
- 標註：不需人工 3D 框或地圖；用 Grounded-SAM 偽語意標籤與 Metric3D v2 深度偽標（依賴外部視覺基礎模型）。
- 軌跡表示：軌跡詞彙 N=8192，依終點 k-means 分群成意圖點。
- 時域：nuScenes 3 s @2 Hz；NAVSIM 4 s @2 Hz，再用 LQR 內插。
- 速度與 GPU：推論速度未載明；訓練 8×3090。
- 數字（arXiv v1）：nuScenes L2 0.50 m、碰撞 0.16%；NAVSIM PDMS 85.1（NC 97.4、DAC 94.3、TTC 92.8、EP 79.9）。
- 開源：repo 有訓練與測試程式（Apache-2.0）；README 沒有權重連結；論文 v1 寫「將釋出」。
- 連結：[repo](https://github.com/ucaszyp/World4Drive)（116 star）、[arXiv 2507.00603](https://arxiv.org/abs/2507.00603)。

### 2.4 WoTE（ICCV 2025）

- 角色：候選軌跡評分。BEV 編碼器先給出 256 條 K-means 錨點軌跡（以 cross-attention 微調），BEV world model 對每條軌跡並行遞迴預測未來 BEV 狀態，reward model 由未來狀態預測 imitation + 五項模擬獎勵（NC、DAC、TTC、Comfort、EP），取最高分。由 BEV 世界模型解碼語意圖做監督，監督來自 BEV 空間模擬器產生的標籤。
- 感測器：多相機 + LiDAR（NAVSIM：前＋左前＋右前拼接 256×1024，LiDAR 64 m × 64 m），BEV 編碼器為 ResNet34（沿用 TransFuser）。
- 標註：論文未說明是否需要人工地圖或 3D 框；監督用的 BEV 語意圖（道路、中心線、靜態物、車、行人）來自 nuPlan 的模擬器，故底層應有地圖與物件標註（此為推測，論文未明說）。
- 時域：4 s（消融預測 0→2→4 s；論文未直接寫總時域）。
- 速度與 GPU：256 條軌跡總延遲 18.7 ms（NVIDIA L20）；訓練 3 小時、22 GB、8×L20（README）。
- 數字：NAVSIM navtest PDMS 88.3（論文 Table 1 與 README；見第 7 節的內文矛盾）；Bench2Drive（CARLA）DS 61.71、SR 31.36%（對照 TCP 59.90／30.00，為 Bench2Drive 舊版資料的數字）。
- 開源：程式碼 + 權重（Google Drive）、Apache-2.0。
- 連結：[repo](https://github.com/liyingyanUCAS/WoTE)（276 star）、[arXiv 2504.01941](https://arxiv.org/abs/2504.01941)。

### 2.5 WorldRFT（AAAI 2026）

- 角色：LAW 系的訓練期 latent world model，加上階層式規劃分解與 GRPO 強化微調（安全獎勵）。
- 感測器：僅相機（論文：NAVSIM 87.8 PDMS 為 camera-only）。
- 數字：nuScenes 平均 L2 0.48 m（LAW 0.61）、碰撞 0.05%（LAW 0.30%）；NAVSIM PDMS 87.8（LAW 84.6，LiDAR 型 DiffusionDrive 88.1）。
- 速度與 GPU：未載明。
- 開源：**程式碼未釋出**。repo 只有 LICENSE（Apache-2.0）與 README，README 寫「code will be sorted out and uploaded soon」。
- 連結：[repo](https://github.com/pengxuanyang/WorldRFT)（43 star）、[arXiv 2512.19133](https://arxiv.org/abs/2512.19133)。

### 2.6 Latent-WAM（2026）

- 角色：訓練期輔助任務。Dynamic Latent World Model（因果 Transformer，自回歸預測多幀未來世界狀態）「只在訓練使用，推論完全略過」（論文 3 節、實作細節）。Spatial-Aware Compressive World Encoder 把多視角影像壓成少量 scene token，並從幾何基礎模型（WorldMirror）蒸餾幾何知識。
- 感測器：左／前／右三相機，各 224×448，T=4 幀歷史，不用 LiDAR。
- 軌跡：每個候選為 (x, y, θ) 序列；時域 4 s。
- 速度與 GPU：推論 107 ms（單張 A100；world encoder 100 ms + trajectory decoder 6 ms）；推論參數 104M；訓練 32×A100 約兩天。
- 數字：NAVSIM v2 EPDMS 89.3；HUGSIM（3DGS 重建的閉環）RC 45.9、HD-Score 28.9（zero-shot，從 NAVSIM v2 訓練的模型直接測）。
- 開源：程式碼 + 權重（ModelScope）、Apache-2.0；WorldMirror 另有 Tencent 社群授權，有額外限制（README）。
- 連結：[repo](https://github.com/yukki555/Latent-WAM)（15 star）、[arXiv 2603.24581](https://arxiv.org/abs/2603.24581)。

### 2.7 Auto-JEPA（2026）

- 角色：「意圖」潛空間預測 + 檢索。凍結 V-JEPA 2 視覺編碼器，Transformer predictor 預測連續的未來自車意圖潛向量（對齊到凍結的軌跡編碼器輸出），推論時從 110,335 條真實軌跡的非參數記憶庫檢索前 300 條候選，再由場景條件的 scorer 與可行駛區域 gate 選出最終軌跡。
- 感測器：**僅單一前視相機**（4 幀 256×256）、4 個歷史自車位置、路線指令。不使用物件框、佔據、語意圖或周圍車輛動作標註。
- 時域：預測 8 個時間潛 token；總時域論文未直接載明（NAVSIM 為 4 s）。
- 速度與 GPU：訓練與評測在 A100-80GB；推論延遲未載明。
- 數字：NAVSIM v1 PDMS 91.3；NAVSIM v2 EPDMS 89.1（更新版官方 evaluator），原版 evaluator 下為 85.6。
- 開源：**程式碼不完整**。repo 為 MIT，README 寫「code will be migrated from the research workspace」，無權重連結。scorer 從公開的 CLOVER 評分器初始化。
- 連結：[repo](https://github.com/NoctYang/Auto-JEPA)（25 star）、[arXiv 2607.29031](https://arxiv.org/abs/2607.29031)。

### 2.8 World4Scorer / Outcome-Grounded World Modeling（2026）

- 角色：候選評分器本身是 trajectory-conditioned 的 JEPA 式預測器：每條候選預測一個狀態，由狀態讀出分數；模擬器的結果標籤監督所有候選（含未執行者），真實未來只監督已執行軌跡作錨點。論點是「log 只記錄被執行軌跡的未來，評分器在未執行候選上缺乏約束」。
- 感測器：四相機轉 scene token + 自車狀態（LiDAR 與否未查證；表中標 C/L）。
- 速度與 GPU：訓練 4×80GB A800/A100 約 40 小時；延遲有表（fp32、A100、batch 1），本文未逐項抽取。
- 數字：NAVSIM v2 EPDMS 93.0、v1 PDMS 94.0；Bench2Drive 適配後 DS 73.27、SR 46.36%（論文自述該適配加入路線點輸入並使用模擬器自車狀態與路線重排，訓練資料與輸入介面與參考結果不一致，不可直接比較）。
- 開源：程式碼 + 權重（Hugging Face）、Apache-2.0。
- 連結：[repo](https://github.com/guobapei/World4Scorer)（19 star）、[arXiv 2609.36438](https://arxiv.org/abs/2609.36438)。

### 2.9 其他只做簡述、未逐項查證的同類工作

- GraphWorld（[arXiv 2606.16274](https://arxiv.org/abs/2606.16274)）：以 ego-centric interaction graph 建潛 world state 條件化規劃，不做顯式多步展開；宣稱在 Bench2Drive、NAVSIM v1/v2、nuScenes 上降低碰撞。數字、程式碼狀態未查證。
- Latent-WAM++（[arXiv 2611.10632](https://arxiv.org/abs/2611.10632)）、NegWAM（[arXiv 2611.08111](https://arxiv.org/abs/2611.08111)）：world-action model 後續與負樣本安全後訓練，僅確認摘要，未查數字與程式碼。
- Drive-JEPA、DreamerAD、SoAD：僅在 Latent-WAM、World4Scorer 的引用清單中出現，**未取得一手來源，未查證**。

### 2.10 DriveWorld（CVPR 2024）

- 角色：4D 預訓練（特徵預訓練）。Memory State-Space Model 從多相機影片與動作預測 3D 佔據，再 fine-tune 到偵測、地圖、追蹤、預測、規劃。
- 感測器：多相機（預訓練標籤來自 LiDAR 點雲與位姿的 3D 佔據標註）。
- 數字：相對 UniAD 基線，nuScenes 規劃平均 L2 降 0.34 m、碰撞降 0.12（OpenScene 預訓練版；表 8 絕對值約 0.69 m／0.19%）。
- 限制（論文自述）：標註仍依賴 LiDAR；只驗證 ResNet101。
- 開源：**未找到官方 repo**（arXiv 全文無程式碼連結，GitHub 搜尋 DriveWorld 只有無關專案）。
- 連結：[arXiv 2405.04390](https://arxiv.org/abs/2405.04390)。

### 2.11 ViDAR（CVPR 2024 Highlight）

- 角色：預訓練任務「視覺點雲預測」：視覺 BEV 編碼器 + Latent Rendering + 以自車運動為條件的自回歸 Future Decoder，預測未來 LiDAR 點雲。
- 感測器：多相機輸入；預訓練需要影像—LiDAR 配對序列（5 幀歷史、預測未來 3 s，0.5 s 間隔）。
- 數字：UniAD 加 ViDAR 預訓練，3 s 平均碰撞 0.23%、L2 0.91 m（UniAD 0.27%／1.12 m）；點雲預測比 4D-Occ 降低約 33% Chamfer Distance（1 s 歷史、1 s 未來）。
- 開源：程式碼 + 預訓練與微調權重（GitHub release），Apache-2.0。
- 連結：[repo](https://github.com/OpenDriveLab/ViDAR)（355 star）、[arXiv 2312.17655](https://arxiv.org/abs/2312.17655)。

### 2.12 Think2Drive（2024）

- 角色：在 world model 中做 RL（DreamerV3 式 RSSM + actor-critic，策略在潛空間想像；想像展開時域 T=15）。
- 感測器：**特權輸入**：模擬器給的 BEV 語意遮罩（128×128、34 通道）加速度、控制量等，不是原始感測器。
- 動作：連續控制離散成 30 個（油門、轉向、煞車組合）。
- 訓練：單張 A6000、3 天、解完 CARLA Leaderboard v2 的 39 個情境。
- 數字：官方測試路線 CARLA v1 DS 90.2、v2 DS 56.8（RC 98.6）；對照 PPO（Roach 式）v2 DS 0.7。
- 開源：**未找到官方獨立 repo**（論文只有 CornerCaseRepo 專案頁）。Bench2Drive repo 用它當專家蒐集訓練資料，並釋出該資料。
- 連結：[arXiv 2402.16720](https://arxiv.org/abs/2402.16720)。

### 2.13 Raw2Drive（NeurIPS 2025）

- 角色：雙流 MBRL。先用特權資訊訓練 privileged world model + planner，再訓練原始感測器 world model（BEVFormer 編碼器），以 Guidance Mechanism 對齊兩者的展開，最後在原始感測器 world model 中微調策略。論文稱為 CARLA v2 與 Bench2Drive 上唯一的 RL 端到端方法。
- 感測器：多相機 + IMU。
- 速度與 GPU：world model 與 policy 各 < 2 ms；BEVFormer 編碼器 600 ms；總訓練 64 H800 GPU-days（重用 Think2Drive 可降到 40）。
- 數字：Bench2Drive 220 routes DS 71.36、SR 50.24%（論文 Table 5，舊版資料；對照 TCP 59.90）。
- 開源：**程式碼未釋出**。repo 自稱 "Official inference code"，但實際只有 README（2026-12-09 查），Star 4、無授權。
- 連結：[repo](https://github.com/Thinklab-SJTU/Raw2Drive)、[arXiv 2505.16394](https://arxiv.org/abs/2505.16394)。

### 2.14 ReSim（2025）

- 角色：生成式 world model 兼閉環模擬器與評分：動作條件影片預測（使用 NAVSIM、OpenDV 與 CARLA 資料，含非專家動作），Video2Reward（凍結 DINOv2 + 輕量頭，在 CARLA 上學獎勵）把預測影片換成獎勵，用來選軌跡或在想像中跑閉環。
- 感測器：單前視影片（論文：front-view sensory videos only）。
- 速度與 GPU：模擬 4 秒影片在單張 A100 約 2 分鐘；訓練 40×A100 約 14 天。
- 數字：NAVSIM 規劃比 world model 基線 +2.0、比端到端基線 +2.6；挑選的 300 個困難場景（兩個候選策略一成一敗）上 PDMS 由 47.7／47.2 提到 74.1（均勻平均 66.8，Vista 獎勵 59.2）。
- 開源：程式碼 + 部分權重（OpenDV + NAVSIM 專家動作版，不含 CARLA 資料版；路線圖未打勾），Apache-2.0。
- 連結：[repo](https://github.com/OpenDriveLab/ReSim)（195 star）、[arXiv 2506.09981](https://arxiv.org/abs/2506.09981)。

### 2.15 Bench2Drive-R 與 Doe-1（閉環生成式評估的兩個例子）

- Bench2Drive-R（[arXiv 2412.09647](https://arxiv.org/abs/2412.09647)）：把感測器渲染（生成式 renderer）與行為展開（以 nuPlan 模擬器為基礎的行為控制器）解耦，做反應式閉環評估，並把它整合進 nuPlan。論文寫「將開源」，**GitHub 查無對應 repo**。
- Doe-1（[arXiv 2412.09627](https://arxiv.org/abs/2412.09627)，[repo](https://github.com/wzzheng/Doe)，112 star，授權 NOASSERTION）：以 Lumina-mGPT 7B 把感知、規劃、預測統一成 next-token 生成；僅前視相機（672×384）。nuScenes 規劃平均 L2 1.26 m、碰撞 0.53%（ST-P3 指標），不如多數對手（UniAD 1.03 m／0.31%）。其「閉環」指自身自回歸生成迴圈，不是外部模擬器閉環（見第 7 節）。

## 3. 比較表

| 方法 | 角色 | 感測器 | 推論用 WM？ | 主要數字 | 開源 | star |
|---|---|---|---|---|---|---|
| LAW | 訓練期輔助 | 多相機 | 否（程式碼確認） | nuScenes L2 0.61／CR 0.30；NAVSIM 84.6；Town05 Long DS 70.1 | 碼＋權重，Apache-2.0 | 400 |
| SSR | 訓練期輔助 | 多相機 | 否 | nuScenes L2 0.75／CR 0.15；Town05 DS 78.9；19.6 FPS（3090） | 碼＋權重，Apache-2.0 | 280 |
| World4Drive | 候選評分 | 多相機（無 LiDAR） | 是 | nuScenes L2 0.50／CR 0.16；NAVSIM 85.1 | 碼（無權重連結），Apache-2.0 | 116 |
| WoTE | 候選評分 | 相機＋LiDAR | 是（18.7 ms／256 條，L20） | NAVSIM 88.3；Bench2Drive DS 61.71 | 碼＋權重，Apache-2.0 | 276 |
| WorldRFT | 訓練期輔助＋RL 微調 | 相機 | 否（推測，LAW 系） | nuScenes L2 0.48／CR 0.05；NAVSIM 87.8 | 未釋出 | 43 |
| Latent-WAM | 訓練期輔助 | 三相機 | 否 | NAVSIM v2 EPDMS 89.3；107 ms（A100） | 碼＋權重，Apache-2.0 | 15 |
| Auto-JEPA | 意圖預測＋檢索評分 | 單前視相機 | 是（預測意圖） | NAVSIM v1 91.3；v2 89.1／85.6 | 碼不完整，MIT | 25 |
| World4Scorer | 候選評分 | 多相機 | 是 | NAVSIM v2 93.0；Bench2Drive 73.27（適配版） | 碼＋權重，Apache-2.0 | 19 |
| DriveWorld | 4D 預訓練 | 多相機 | 否 | UniAD 基線 L2 −0.34／CR −0.12 | 未找到 | — |
| ViDAR | 預訓練 | 多相機（需 LiDAR 配對） | 否 | UniAD 3 s CR 0.23／L2 0.91 | 碼＋權重，Apache-2.0 | 355 |
| Think2Drive | 潛空間 RL | 特權 BEV 遮罩 | 否（策略直接輸出） | CARLA v1 DS 90.2；v2 DS 56.8 | 未找到 | — |
| Raw2Drive | 潛空間 RL（雙流） | 多相機＋IMU | 否（策略輸出，各 <2 ms） | Bench2Drive DS 71.36 | 未釋出 | 4 |
| ReSim | 生成式模擬＋獎勵 | 單前視影片 | 是（約 2 分鐘／4 s） | 300 困難場景 PDMS 47→74 | 碼＋部分權重，Apache-2.0 | 195 |
| Bench2Drive-R | 生成式閉環評估 | 生成多相機 | — | 以生成品質為主 | 查無 repo | — |
| Doe-1 | 統一生成 | 單前視相機 | 是（自回歸） | nuScenes L2 1.26／CR 0.53 | 碼，授權 NOASSERTION | 112 |

數字來源與指標不同，**不要跨列直接比大小**：nuScenes 是開環 L2／碰撞（兩種指標協定：UniAD 式取最大、VAD 式取平均，數值差異大）；NAVSIM 是非反應式模擬的 PDMS／EPDMS；Bench2Drive／CARLA 是閉環 DS／SR；Bench2Drive 數字還有資料版本問題（見第 7 節）。

## 4. 閉環基準：怎麼評規劃、world model 型方法有沒有上榜

- **NAVSIM**（[arXiv 2406.15349](https://arxiv.org/abs/2406.15349)；[repo](https://github.com/autonomousvision/navsim)，1157 star，Apache-2.0）：規劃器只在每個場景的初始幀被查詢一次，輸出固定軌跡，之後環境不回饋（non-reactive 模擬）；以 PDMS = 懲罰項（NC、DAC）× 加權項（EP、TTC、Comfort）計分。資料為 OpenScene（nuPlan 的再發佈）。官方說明 NAVSIM v2 的 pseudo-simulation 以 3D Gaussian Splatting 預先產生合成觀測，與閉環模擬相關係數 R² = 0.8（開環最佳 0.7）（[arXiv 2506.04218](https://arxiv.org/abs/2506.04218)）。
  - 重點：它對「候選軌跡評分」型方法天然友善（評分器可學官方 PDMS 規則），但**不是互動式環境**，因此 WoTE、World4Drive 的高分不代表在反應式人群中的表現。
  - world model 型方法：LAW、WoTE、World4Drive、WorldRFT、Latent-WAM、Auto-JEPA、World4Scorer 都在論文中報告 NAVSIM 分數。**官方排行榜上這些方法是否有條目、名次如何：未查到**（排行榜在 Hugging Face space，本次未能擷取）。
- **Bench2Drive**（[arXiv 2406.03877](https://arxiv.org/abs/2406.03877)；[repo](https://github.com/Thinklab-SJTU/Bench2Drive)，1984 star；授權為 CC-BY-NC-ND，GitHub 顯示 NOASSERTION）：CARLA v2 上 44 個互動情境 × 220 條短路線，指標 DS、SR、Efficiency、Comfort 與多能力分項；官方訓練資料 200 萬幀、13,638 短片，由 Think2Drive（world model RL 專家）蒐集。換言之 world model 先出現在「資料專家」，其次才是被評估的方法。
  - README 目前（2026-12-09）的排行榜前列為 LEAD 95.59、Simlingo 86.55、Drive-π0 69.71、DriveTransformer 60.20 等；**列出的前 10 名中沒有 WoTE、Raw2Drive、World4Scorer 等 world model 型方法**（README 全文搜尋 raw2drive／wote／world4 無相符條目）。
  - 同 README 說明：nuScenes 開環 L2 並不是有意義的指標，主張停止以 nuScenes 開環規劃結果作論據（README 2025/02/05 條目，並引用 CARLA Garage 文件）。這對 LAW、SSR、WorldRFT 的 nuScenes 數字是重要警示。
- **HUGSIM**（3DGS 重建之閉環）：僅見於 Latent-WAM 的 zero-shot 評估，未深入查證。
- 生成式閉環評估（ReSim、Bench2Drive-R）目前沒有被公認的社群基準。

## 5. 4D 佔據 / BEV 預測與規劃的聯合訓練

- OccWorld、Drive-OccWorld、OccSora：見 [world-models-for-amr-navigation.md](world-models-for-amr-navigation.md)。
- 本文已涵蓋的相鄰代表作：DriveWorld（預測 3D 佔據 + 動作，預訓練後微調規劃）、ViDAR（以預測未來點雲作預訓練）、WoTE（BEV 狀態預測加語意圖監督）、Think2Drive／Raw2Drive（BEV 遮罩的 RSSM）。
- 共同模式：這些方法的「預測目標」多半來自 LiDAR 或高精地圖（DriveWorld 的佔據標註、ViDAR 的點雲、WoTE 的 BEV 模擬器標籤）。純相機的 LAW / SSR / World4Drive / Latent-WAM / Auto-JEPA 則把目標改成潛特徵，換取不需標註，在 NAVSIM 上也沒有輸給需要標註的方法（Auto-JEPA 91.3 PDMS，僅單前視相機），但這些是不同論文自報的數字，未在同一設定下重跑。

## 6. 搬到室內外 AMR 的可行性

前提：AMR 為單／雙相機加 2D LiDAR、速度約 0.5–1.5 m/s（推測，依一般商用 AMR；實際以你的車為準）、室內窄道與行人密集。以下除「已查證」者外都是**推測**，並附驗證方法。

### 6.1 感測器差異

| 方法 | 自駕設定 | AMR 差距 | 判斷 |
|---|---|---|---|
| Auto-JEPA | 單前視相機（已查證） | 與單相機 AMR 最接近；但記憶庫為 NAVSIM 軌跡、V-JEPA 2 預訓練為車載視角 | 概念可用；記憶庫需用 AMR 自己的軌跡重建（推測） |
| LAW | 多相機（已查證） | 2–3 相機視野遠小於 6 環景；2D LiDAR 沒有對應的輸入路徑 | 輔助損失本身與相機數無關（推測）；驗證：只用前向相機重訓，看預測損失與規劃是否仍有增益 |
| SSR／Latent-WAM | 多相機＋BEV（SSR）／三相機（Latent-WAM） | SSR 依賴 BEV 特徵構造，單相機需改；Latent-WAM 的 token 壓縮不需 BEV | Latent-WAM 較容易搬（推測） |
| WoTE | 相機＋LiDAR（已查證） | 3D LiDAR 的 BEV 編碼無法直接用 2D LiDAR（單線）；但可把 2D scan 轉成鳥瞰佔據格當輸入（推測） | 需改編碼器；其語意圖監督在 AMR 可以用 costmap 取代（推測） |
| Think2Drive／Raw2Drive | 特權 BEV 遮罩／多相機 | 需要模擬器（CARLA 對應到 Isaac Sim／Gazebo） | 室內／室外 AMR 場景模擬器要自建（見 6.3） |
| ReSim／Doe-1 | 單前視影片／單前視相機 | 感測器相符，但領域差距（車載視角、道路場景） | 推論成本與領域不符，見 6.2 |

### 6.2 速度與場景差異

- 時域與頻率：自駕論文多為 3–4 s、關鍵幀 2 Hz（nuScenes 0.5 s、NAVSIM 2 Hz，已查證）。AMR 若 1 m/s，4 s 只走 4 m，窄道中碰撞判定可能在 1 s 內決定；0.5 s 的潛空間步長可能過粗（推測）。驗證：把預測步長調到 0.1–0.2 s 重訓，比較 AMR 資料上的碰撞預測 AUC。
- 候選評分的推論成本可接受：WoTE 256 條軌跡 18.7 ms（L20，已查證）；但編碼器成本主導（SSR：影像 backbone 與 encoder 占 90.7%；Raw2Drive：BEVFormer 600 ms，World model 只有 2 ms，已查證）。AMR 邊緣硬體（如 Jetson）上要重測（未載明，需實測）。
- ReSim：4 秒影片約 2 分鐘（A100，已查證），遠超 AMR 即時需求，只能用於離線評估／資料擴增。
- 行人密集：NAVSIM 是非反應式評估（已查證），WoTE 等的 PDMS 增益不能代表在互動人群中有效；Bench2Drive 才有互動情境，但其情境是車輛互動為主（44 個情境含 cut-in、overtaking 等）。對行人密集 AMR 場景沒有直接對應的公開基準，需自建（推測）。

### 6.3 標註需求與 AMR 是否拿得到

| 需求 | 用到的方法 | AMR 是否拿得到 |
|---|---|---|
| 只要影像＋自車軌跡 | LAW、SSR、Latent-WAM、Auto-JEPA | 可以：AMR 的 odometry／規劃軌跡本來就有（推測：品質取決於你的定位） |
| 偽標籤（Grounded-SAM、Metric3D） | World4Drive | 可以，但依賴外部大模型，室內場景的偽標品質未知（驗證：抽樣人工檢查） |
| 3D 框／地圖／佔據 | DriveWorld、ViDAR（LiDAR 配對）、WoTE（BEV 語意圖） | 3D 框通常沒有；2D costmap／SLAM 地圖可部分取代地圖與佔據格（推測） |
| 模擬器的結果標籤（碰撞、可行駛、進度） | WoTE、World4Scorer、Think2Drive | AMR 可用 costmap 做 2D 剛體軌跡碰撞檢查近似（推測）；NAVSIM 的 PDM 評分器就是規則式模擬，概念相同 |
| 大量未標註行車影片 | ReSim（OpenDV 400 萬段） | 無，且領域不同 |

### 6.4 建議的搬移順序（皆屬推測，括號為驗證方法）

1. **LAW 式輔助損失**：成本最低（推論零成本、程式碼確認為訓練專用）；只需影像加自車軌跡。驗證：在 AMR 既有的模仿學習／行為複製基線上加入「預測 t+Δ 潛特徵」損失，比較真實 AMR 資料的開環軌跡誤差與離線重播碰撞數。注意：nuScenes 開環數字（L2）本身被 Bench2Drive README 質疑，應以閉環／重播碰撞作主指標。
2. **WoTE／World4Scorer 式候選評分**：Nav2（DWB／MPPI）已有候選軌跡；學一個「預測各候選未來狀態並打分」的模組，獎勵標籤用 costmap 重播產生。優點：保留傳統控制器作安全底線。驗證：離線重播中，學出來的評分器選出的軌跡 vs. 原控制器在碰撞、卡住、行進進度上的差異。
3. **Auto-JEPA 式單相機意圖檢索**：只在 AMR 軌跡記憶庫夠大、場景重複度高（倉庫、固定樓層）時才值得；其 91.3 PDMS 為自報、程式碼未完整，且高度依賴 NAVSIM 軌跡分佈（推測）。
4. 低優先：Think2Drive／Raw2Drive（需自建模擬器與特權狀態，Raw2Drive 無程式碼）、ReSim／Doe-1（推論成本與領域差距）。

## 7. 查不到或互相矛盾

- **LAW 論文與 README 數字不同**：論文 perception-free nuScenes 平均 L2 0.61／碰撞 0.30；README 為 0.62／0.21（分項亦不同：論文碰撞 1/2/3 s 為 0.14／0.21／0.54，README 為 0.10／0.15／0.38）。原因未說明，推測 README 是釋出權重的實測值（驗證：用釋出權重重跑 nuScenes 測試）。
- **LAW 論文未明說推論是否使用 world model**；程式碼 `forward_test` 丟棄預測特徵，故判定訓練專用。
- **WoTE 論文內部矛盾**：內文寫 PDMS 87.1，Table 1 與 README 為 88.3；消融表 256 條軌跡一列為 85.6／18.7 ms（設定與主表是否相同未載明）。
- **World4Drive**：L2 降幅摘要寫 18.1%，內文寫 18.0% 與 18.2%；arXiv v1 稱程式碼「將釋出」，repo 已有程式碼但 README 無權重連結；ICCV 正式版數字是否與 arXiv v1 的 85.1 一致，未查證。
- **SSR**：README 註明重構後釋出權重與論文有小差異（UniAD 式 L2 0.74／CR 0.17 對論文 0.75／0.15）。
- **Bench2Drive 資料版本**：README 現行（v0.0.4，2026/08 發佈）排行榜中 TCP DS 51.44，但 WoTE、Raw2Drive 論文用舊版（TCP 59.90），故論文中的 WoTE 61.71、Raw2Drive 71.36 不能與現行 README 排行榜數字直接比較。World4Scorer 自述其 Bench2Drive 為「適配版」（加路線點、用模擬器自車狀態），也不可比。
- **EPDMS 版本不一致**：Auto-JEPA 在同一 NAVSIM v2 上，原 evaluator 85.6、更新版官方 evaluator（含 human-behavior 過濾）89.1；Latent-WAM 89.3、World4Scorer 93.0 各自使用哪一版 evaluator 未逐一確認，故不排序。
- **ReSim 摘要與內文數字不一致**：摘要「政策選擇提升 25%」，內文引言「55.3%」，Fig. 說明「+26% PDMS」。三者基準可能不同（相對提升 vs. 絕對、不同子集），未查明。
- **Doe-1 的「閉環」**：標題與摘要稱 closed-loop，但實際評估是 nuScenes 開環 L2／碰撞；指的是模型自身自回歸迴圈，而非外部模擬器閉環。
- **程式碼／權重缺口**：Think2Drive 無獨立 repo；DriveWorld 查無 repo；Raw2Drive repo 自稱 inference code，實際僅 README；WorldRFT 僅 README；Bench2Drive-R 論文稱將開源，查無 repo；Auto-JEPA repo 說明為「整理中」，無權重連結；World4Drive 無權重連結；ReSim 含 CARLA 資料的權重尚未釋出。
- **未能取得的資訊**：NAVSIM 官方排行榜（Hugging Face）上各 world model 方法的實際條目；LAW、World4Drive、Auto-JEPA 的推論速度；WoTE 是否需要人工地圖／3D 框（論文未明說）；World4Scorer 是否用 LiDAR；GraphWorld、Latent-WAM++、NegWAM 的完整數字；Drive-JEPA、DreamerAD、SoAD 未取得一手來源。
- **數字抽取方式**：LAW、WoTE、World4Drive 的規格欄位先經網頁摘要工具初讀，後以 arXiv HTML 全文逐一對照；表格數字已對照，但 HTML 轉純文字後表格欄位可能錯位，LAW 感知版碰撞 0.19 等少數欄位僅以位置推定。

## 8. 出處

論文：[LAW 2406.08481](https://arxiv.org/abs/2406.08481)、[SSR 2409.18341](https://arxiv.org/abs/2409.18341)、[World4Drive 2507.00603](https://arxiv.org/abs/2507.00603)、[WoTE 2504.01941](https://arxiv.org/abs/2504.01941)、[WorldRFT 2512.19133](https://arxiv.org/abs/2512.19133)、[Latent-WAM 2603.24581](https://arxiv.org/abs/2603.24581)、[Auto-JEPA 2607.29031](https://arxiv.org/abs/2607.29031)、[World4Scorer 2609.36438](https://arxiv.org/abs/2609.36438)、[GraphWorld 2606.16274](https://arxiv.org/abs/2606.16274)、[Latent-WAM++ 2611.10632](https://arxiv.org/abs/2611.10632)、[NegWAM 2611.08111](https://arxiv.org/abs/2611.08111)、[DriveWorld 2405.04390](https://arxiv.org/abs/2405.04390)、[ViDAR 2312.17655](https://arxiv.org/abs/2312.17655)、[Think2Drive 2402.16720](https://arxiv.org/abs/2402.16720)、[Raw2Drive 2505.16394](https://arxiv.org/abs/2505.16394)、[ReSim 2506.09981](https://arxiv.org/abs/2506.09981)、[Bench2Drive-R 2412.09647](https://arxiv.org/abs/2412.09647)、[Doe-1 2412.09627](https://arxiv.org/abs/2412.09627)、[NAVSIM 2406.15349](https://arxiv.org/abs/2406.15349)、[Pseudo-Simulation（NAVSIM v2）2506.04218](https://arxiv.org/abs/2506.04218)、[Bench2Drive 2406.03877](https://arxiv.org/abs/2406.03877)。

Repo（2026-12-09 查詢）：[LAW](https://github.com/BraveGroup/LAW)、[SSR](https://github.com/PeidongLi/SSR)、[World4Drive](https://github.com/ucaszyp/World4Drive)、[WoTE](https://github.com/liyingyanUCAS/WoTE)、[WorldRFT](https://github.com/pengxuanyang/WorldRFT)、[Latent-WAM](https://github.com/yukki555/Latent-WAM)、[Auto-JEPA](https://github.com/NoctYang/Auto-JEPA)、[World4Scorer](https://github.com/guobapei/World4Scorer)、[ViDAR](https://github.com/OpenDriveLab/ViDAR)、[Raw2Drive](https://github.com/Thinklab-SJTU/Raw2Drive)、[Bench2Drive](https://github.com/Thinklab-SJTU/Bench2Drive)、[Bench2DriveZoo](https://github.com/Thinklab-SJTU/Bench2DriveZoo)（407 star）、[NAVSIM](https://github.com/autonomousvision/navsim)、[ReSim](https://github.com/OpenDriveLab/ReSim)、[Doe-1](https://github.com/wzzheng/Doe)。
