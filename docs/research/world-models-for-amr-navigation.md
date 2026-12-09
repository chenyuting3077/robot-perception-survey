# World model 用於 AMR 導航規劃：調查筆記

查詢日期：2026-12-09。GitHub star 數與 license 皆為當日用 GitHub API 查得（來源：`gh api repos/<owner>/<repo>`）。
只採一手來源（論文本文、官方 repo、Nav2 原始碼、NVIDIA 官方文章）。標「推測」的是我的推論，括號內附驗證方式。
論文數字取自 arXiv 全文（HTML 或 PDF）；僅讀到 arXiv 摘要頁的論文，速度、機器人等欄位寫「未載明（僅讀摘要）」。

## 1. 結論摘要

- NWM（Meta, CVPR 2025）是這個方向的基準。它在離線資料集上能規劃，但論文本身沒有實機實驗，原始 1B 模型不能在板上即時跑（RTX 6000 Ada 上模擬單條軌跡 30.3 s）。
- 2025-11 之後出現一批「NWM 變體 + 實機」：ReL-NWM（Jetson Orin 上約 1.49 s/次規劃、人形 G1、9 次試驗成功 6 次）、LiteNWM（Go2 EDU 上的 Jetson Orin，規劃延遲平均 2.228 s、實機 30 次試驗 83.3%）、NavWAM（Diablo 底盤、24 次 79.2%）。這些是目前最接近 AMR 的證據，但沒有一個是在差速 AMR 上用 Nav2 整合。
- 沒有任何一手來源在 Jetson Thor 上量過 world model 規劃。Thor 的數字全部是推測。
- 動作空間：NWM 系列用 (Δx, Δy, Δyaw) 的 2D 平面位姿差、目標是影像；和差速底盤需要一層轉換（推測）。
- 佔據格 / BEV 系（OccWorld、Drive-OccWorld、OccSora）只有 nuScenes 開環評估，沒有實車或閉環，搬到 AMR 證據不足。
- VLN / 物件目標系（WMNav、NavMorph、DreamWalker、MindJourney）全部只在模擬器（Habitat 等）或 VQA benchmark 評估，沒有實機。
- 建議先試：RAE-NWM（MIT、約 350M 參數、有訓練與 CEM 規劃腳本）離線評估，NWM 官方權重當對照；詳見第 7 節。

## 2. 各方法逐項整理

### 2.1 NWM（Navigation World Models）

- 出處：[arXiv 2412.03572](https://arxiv.org/abs/2412.03572)（Bar, Zhou, Tran, Darrell, LeCun；CVPR 2025）；[官方 repo](https://github.com/facebookresearch/nwm)；[HF 權重](https://huggingface.co/facebook/nwm)。
1. 動作與條件：動作 a = (u, φ, k)，u 為平面平移、φ 為 yaw、k 為時間位移（論文 3.1 節；腳註說明假設平地、固定 pitch/roll，作者列 3 DoF 為限制）。以過去 4 幀（預設 context 4）加動作預測下一幀的 VAE 潛在表示。目標為影像。訓練時各資料集的動作以平均步長（公尺）正規化，並濾掉後退動作（沿用 NoMaD）。
2. 規劃：獨立規劃用 CEM（只優化直線軌跡的終點 3 個變數 (Δx, Δy, φ)，映射成 8 個等距步、步距 k=0.25 s，即 2 s 時域）；N=120 個候選、每個候選模擬 3 次取平均、LPIPS 對目標影像打分、只跑 1 次 CEM 迭代（附錄 7、8.2 節）。另一種模式是用 NoMaD 取 16 或 32 條各 8 步軌跡，再用 NWM 排序。可加動作約束（forward-first 等，把特定動作歸零）。
3. 速度：RTX 6000 Ada 上模擬單條軌跡 30.3 ± 0.2 s；time skip 後 14.7 s；蒸餾（250 步降到 6 步）後 0.4 s；4-bit 量化「0.1 (est.)」，是引用估計值、作者自己未實測（論文 Table 8，「Real-World Applicability」段）。訓練用 8 台 H100 機器、每台 8 卡。Jetson 上未載明。
4. 實機：論文沒有實機實驗。評估是離線：RECON 上預測 2 s 軌跡，ATE/RPE：GNM 1.87/0.73、NoMaD 1.93/0.52、NWM+NoMaD(×16) 1.83/0.50、NWM+NoMaD(×32) 1.78/0.48、NWM 獨立規劃 1.13/0.35（Table 2；是和資料集中紀錄的軌跡比對，不是閉環成功率）。
5. 資料：SCAND（8.7 h，Jackal 與 Spot）、TartanDrive（5 h，ATV）、RECON（40 h，Jackal）、HuRoN/SACSoN（75 h 以上，Roomba）、另用 Ego4D 908 h 無動作標註影片（只用時間位移）；GO Stanford 只當 out-of-domain 評估（附錄 8.1）。自家資料格式（官方 repo README）：沿用 NoMaD 的處理流程，每條軌跡一個資料夾，內含 `0.jpg, 1.jpg, ...` 與 `traj_data.pkl`，解析度由 160x120 改為 320x240；repo 的 SACSoN/HuRoN 版本為私有高解析度版，需聯絡作者。微調需要多少資料：repo 沒寫；論文做過 test-time adaptation，在未知環境軌跡上微調 2k 步，LPIPS 由 0.652 降到 0.650（附錄 Table 9，改善很小）。
6. 開源：程式碼與權重皆為 CC BY-NC 4.0（repo README；GitHub API 的 license 欄位顯示 NOASSERTION）。HF 提供 S/B/L/XL（約 50M 到 1B），為 gated repo；README 說人臉模糊後重訓，結果可能與論文不同。708 stars（2026-12-09）。

### 2.2 對照：GNM / ViNT / NoMaD（非 world model 的導航基礎模型）

- GNM（[arXiv 2210.03370](https://arxiv.org/abs/2210.03370)，ICRA 2023）：用 6 種機器人共 60 小時資料訓練單一目標影像條件策略，並部署到新機器人。
- ViNT（[arXiv 2306.14846](https://arxiv.org/abs/2306.14846)，CoRL 2023）：Transformer 基礎模型，訓練資料「數百小時」，可接擴散式子目標做探索，可換 goal encoder 適應 GPS 路點等任務。
- NoMaD（[arXiv 2310.07896](https://arxiv.org/abs/2310.07896)）：一個擴散策略同時處理目標導向與無目標探索。
- 與 NWM 的關係（NWM 論文 1 節與 3.3 節）：這三者是「訓練後行為固定」的策略，NWM 把它們當對照基線；NWM 可獨立規劃，也可拿 NoMaD 的取樣軌跡來排序。NWM 的資料與動作空間沿用它們的資料管線。
- 官方 repo [visualnav-transformer](https://github.com/robodhruv/visualnav-transformer)：MIT，1356 stars；包含 GNM、ViNT、NoMaD 的訓練與部署程式；部署主要針對 LoCoBot（ROS Noetic），README 說推論部署描述於 Jetson Orin Nano 上，並有人在 Jackal、TurtleBot2 等上自行部署；機器人速度限制等在 `deployment/config/robot.yaml`。這給了「策略層」在 Jetson 上跑的基準，但這是策略不是 world model。

### 2.3 DINO-WM

- 出處：[arXiv 2411.04983](https://arxiv.org/abs/2411.04983)；[repo](https://github.com/gaoyuezhou/dino_wm)。
1. 動作與條件：預測 DINOv2 patch 特徵（14×14×384，輸入 196×196）的未來，以動作為條件；目標為觀測影像。PointMaze 是力驅動的 2-DoF 球，Wall 是自訂 2D 導航環境，皆非輪式底盤；論文沒有導航用的車輛運動模型。
2. 規劃：CEM + MPC；repo 範例 goal_H=5、30 次優化步。
3. 速度：A6000 上單次前向（batch 32）0.014 s；CEM（100 樣本 × 10 迭代）規劃一次 53.0 s（附錄 A.8 Table 10）。
4. 實機：無。成功率（Table 1）：Maze 0.98、Wall 0.96（與 DreamerV3 的 1.00 相當）、PushT 0.90 等。
5. 資料：PointMaze 2000 條隨機軌跡；Wall 固定版 1920 條、每條 50 步；隨機牆版 10240 條。資料格式 repo 未說明。
6. 開源：MIT，639 stars；權重只有 PointMaze、PushT、Wall，資料與權重放在 OSF。
- 作者承認的限制：需要覆蓋足夠的離線狀態動作資料；仰賴真實動作標註；只在動作空間規劃，建議未來做階層式。

### 2.4 V-JEPA 2-AC

- 出處：[arXiv 2506.09985](https://arxiv.org/abs/2506.09985)；[repo](https://github.com/facebookresearch/vjepa2)（MIT，4969 stars）。
1. 動作與條件：7 維末端執行器狀態變化（Franka 手臂）；目標為影像。
2. 規劃：CEM 最小化 L1 能量，receding horizon，只執行第一個動作。
3. 速度：每個動作約 16 s（對照 Cosmos 約 4 分鐘）；GPU 型號在我讀到的範圍內未確認（論文全文前 100000 字元）。
4. 是否有導航實驗：沒有。論文只評估抓取、到達、pick-and-place。所以對 AMR 導航沒有直接證據。
5. 資料：Droid 約 62 小時無標註影片。
- 作者承認的限制：相機位置敏感（座標軸在單目下不明確）、長時域誤差累積、需要影像目標。

### 2.5 PlaNet / DreamerV3 / DayDreamer

- 我在本次調查中沒有逐字查證 PlaNet、DreamerV3 原論文是否有導航實驗（見第 8 節）。DINO-WM 論文把 DreamerV3 當 baseline，在 Maze/Wall 的成功率為 1.00。
- DayDreamer（[arXiv 2206.14176](https://arxiv.org/abs/2206.14176)，僅讀摘要）：Dreamer 直接在真實世界學習；四台機器人包含一台輪式機器人，只用相機影像學習導航到目標位置。具體機型、動作空間、規劃方式在摘要裡沒有，未載明（僅讀摘要）。這是無模擬器、線上強化學習的路線，和 NWM 的離線資料路線不同。

### 2.6 WMNav

- 出處：[arXiv 2503.02247](https://arxiv.org/abs/2503.02247)（IROS 2025，依 arXiv 論文頁的引用資訊，未查 IEEE 紀錄）；[專案頁](https://b0b8k1ng.github.io/WMNav/)。
1. 動作與條件：極座標 (r, θ) 路點，原地轉到 6 個朝向拼全景；目標為物件類別（ObjectNav）。「world model」是 VLM（PredictVLM）對各方向打 0 到 10 分的「目標可能在此」估計，加上 Curiosity Value Map；不是影像生成。
2. 規劃：PlanVLM 切子任務 + 兩階段動作提議器；零樣本，VLM 不微調。
3. 速度與 GPU：未載明。
4. 實機：無。HM3D SR 58.1 / SPL 31.2，MP3D SR 45.4 / SPL 17.2。
5. 資料：不需訓練（用 Gemini 等 VLM；開源 Qwen2.5-VL 3B/7B 的 SR 為 29.7 與 46.1）。
6. 開源：論文與專案頁未提供 repo（我只查了論文與專案頁連結，沒有另外搜尋 repo）。
- 限制：依賴 VLM 能力、幻覺風險。

### 2.7 NavMorph

- 出處：[arXiv 2506.23468](https://arxiv.org/abs/2506.23468)（ICCV 2025）；[repo](https://github.com/Feliciaxyao/NavMorph)（99 stars，GitHub 未偵測到 license 檔）。
1. 動作與條件：Habitat 低階動作（前進 0.25 m、轉 15°）與預定義角度距離的路點；預測的是特徵不是像素；條件為語言指令（R2R-CE、RxR-CE）。
2. 規劃：RSSM 潛空間往前推演 T_p 步，無明確搜尋或獎勵；作者把導航獎勵函數列為開放問題。
3. 速度：RTX 3090；每個指令平均 21.22 s（Val Unseen；基礎模型 20.53 s）。
4. 實機：無。R2R-CE 單目 Val Unseen SR 47.9 / SPL 33.2。
5. 資料：R2R-CE、RxR-CE（Matterport3D）。
6. 開源：有 code。
- 限制：只在模擬；測試時記憶持續累積可能有公平性疑慮。

### 2.8 MindJourney

- 出處：[arXiv 2507.12508](https://arxiv.org/abs/2507.12508)（NeurIPS 2025）；[專案頁](https://umass-embodied-agi.github.io/MindJourney/)。
1. 動作與條件：相機的前進 0.25 m、左右轉 9°；任務是空間推理問答（SAT），不是導航控制。world model 為影片擴散模型（作者的 SWM 基於 Wan2.2-TI2V-5B，另用 SVC）。
2. 規劃：VLM 引導的 beam search，深度 3、beam 寬 2。
3. 速度：GPT-4o + SWM 一個 SAT 樣本約 41 s 到 161 s（依搜尋步數與迭代）；SWM 跑在 A40，SVC 跑在 H100。
4. 實機：無。SAT-Real 平均提升約 7.7%。
5. 開源：論文與專案頁未見 repo（只查了這兩處）。
- 限制：單張參考影像；世界模型與問題無關而可能產生無關或矛盾的視角；離輸入視角越遠品質越差；超出分佈（人、動物）會失敗。
- 對 AMR：它不是控制規劃器，只是「想像看看再回答」。

### 2.9 UniWM

- 出處：[arXiv 2510.08713](https://arxiv.org/abs/2510.08713)；[repo](https://github.com/UWMILab/UniWM)（316 stars，無 license 檔；API 回傳 none）。
1. 動作與條件：連續 (u, φ) 或 Stop，每維以 0.01 為 bin 離散成 token；目標為影像。
2. 規劃：自回歸多模態模型（Anole-7B + LoRA），在同一模型內交錯「預測下一個動作」與「生成想像的下一幀」，帶記憶庫。
3. 速度：未載明（推論延遲沒報）。訓練 4×A100 80GB。7B 參數，Jetson 上是否可行屬推測。
4. 實機：無（列為 future work）。Go Stanford SR 0.75（NWM 0.45）、ReCon 0.93、SCAND 0.68、HuRoN 0.76；TartanDrive 零樣本 0.42。
5. 資料：每資料集約 2560 到 4652 條訓練軌跡。
- 限制：領域偏移（機器人本體部件）、固定 token 預算。

### 2.10 DreamWalker

- 出處：[arXiv 2308.07498](https://arxiv.org/abs/2308.07498)（ICCV 2023）；[repo](https://github.com/HanqingWangAI/Dreamwalker)（20 stars，無 license）。
1. 動作與條件：低階（轉 15°、前進 0.25 m）與路點（3° 角度 bin、0.25 到 3.00 m）；語言指令（VLN-CE）。world model 是環境圖 + 預測全景 RGBD 的 Scene Synthesizer（沿用 Pathdreamer）。
2. 規劃：MCTS，每步 50 次迭代、時域 4 步。
3. 速度：1.43 s/步；單張 RTX 3090 訓練。
4. 實機：無。R2R-CE test SR 49。
- 限制：只用 61 個場景訓練、靜態環境、合成視圖可能模糊或穿牆、FID 誤差隨時域累積。

### 2.11 佔據格 / BEV 系

這三篇都來自自駕，皆無實車或閉環。

- OccWorld（[arXiv 2311.16038](https://arxiv.org/abs/2311.16038)；[repo](https://github.com/wzzheng/OccWorld)，Apache-2.0，601 stars）：輸入 3D 佔據，預測未來佔據與自車軌跡（BEV 2D 路點）；歷史 2 s 預測 3 s。nuScenes 規劃 L2 平均 1.17 m、碰撞率 0.60%（OccWorld-O，用真值佔據輸入）；速度：OccWorld-O 18.0 FPS、相機版 2.8 FPS，推論 GPU 未載明；訓練 8×RTX 4090。
- Drive-OccWorld（[arXiv 2408.14197](https://arxiv.org/abs/2408.14197)；[repo yuyang-cloud/Drive-OccWorld](https://github.com/yuyang-cloud/Drive-OccWorld)，Apache-2.0，160 stars；我沒有確認該 repo 是論文頁面所連的官方 repo）：動作條件含速度 (vx, vy)、轉向曲率、軌跡位移、高階指令；規劃為取樣候選軌跡，用佔據與 flow 的成本（agent safety、road safety、學習的 volume cost）選最低者再 BEV 精修。僅開環 nuScenes，L2 平均 0.85 m、碰撞 0.29%；推論速度我讀到的範圍內未載明。
- OccSora（[arXiv 2405.20337](https://arxiv.org/abs/2405.20337)；[repo](https://github.com/wzzheng/OccSora)，Apache-2.0，207 stars）：以自車軌跡為條件生成 4D 佔據；論文只說「有潛力」做決策，未做規劃；不報推論速度；訓練用 8×A100，擴散模型每卡約 47 GB。
- 能否搬到 AMR（推測）：它們的輸入是 3D 佔據（需要環繞鏡頭或 LiDAR 加標註的佔據真值，nuScenes + Occ3D），體素與尺度為車輛尺度。若 AMR 已有 Nav2 的 costmap / 3D 佔據（例如 LiDAR 建圖）可當輸入，概念上更接近 AMR 現有表示；但沒有輪式底盤資料集與實驗支持。驗證方式：用自家 bag 建立佔據序列、訓練小模型後在離線 bag 上比較預測與實際 costmap。

### 2.12 其他：2025-11 到 2026 的新作（含實機）

| 方法 | 出處 | 重點 |
|---|---|---|
| ReL-NWM | [arXiv 2511.11011](https://arxiv.org/abs/2511.11011) | DINOv3 潛空間 NWM；MPC + CEM（120 候選、3 次迭代、8 步）；Table 3：每步規劃 1.49 s（NWM 55.31 s）；實機全部算在板上 Jetson Orin（16GB），路點約 1 Hz 送給 FALCO 自主堆疊產生速度；Unitree G1，9 個試驗成功 6 次（66.7%）；Habitat Gibson SR 60%（NWM 20%）；論文未提 code。 |
| RAE-NWM | [arXiv 2603.09241](https://arxiv.org/abs/2603.09241)；[repo](https://github.com/20robo/raenwm)（MIT，44 stars） | DINOv2 稠密特徵空間的 NWM（CDiT-DH），約 350M 參數（NWM 約 1B）；A800 上單次動態前向 19.4 ms（NWM 28.8 ms），50 步 Euler；CEM 120 候選、8 步；無實機；Habitat SR 78.95%；RECON 上 NWM 的 ATE 較好（1.13 對 1.36）；訓練約 2 天、2 張 A800；ECCV 2026。 |
| LiteNWM | [arXiv 2610.12368](https://arxiv.org/abs/2610.12368) | 共享視覺編碼的潛空間 NWM，凍結的 NoMaD 提 K=16 候選，每條 H=4；RTX 5090 上每個狀態 0.691 s、峰值 VRAM 2459 MiB；板上 Jetson Orin（Unitree Go2 EDU）規劃延遲 311 次呼叫平均 2.228 s、中位數 2.085 s、P95 3.883 s；實機三種場景各 10 次共 30 次，83.3%（NoMaD 43.3%）；論文未提 code。作者自述 4 步預測只評估局部後果，長路徑靠重複規劃。 |
| NavWAM | [arXiv 2606.13494](https://arxiv.org/abs/2606.13494)；[專案頁](https://dachii-azm.github.io/navwam/) | 世界動作模型：一個 DiT 同時預測未來觀測、進度值與動作 chunk（H=4，(Δx,Δy,Δψ)），預設不用 CEM；Cosmos Predict2 2B 骨幹；RTX PRO 6000 上每動作 205.7 ms；底盤 Diablo + Jetson AGX Orin，ROS 2 `cmd_vel`，但論文沒說 NavWAM 是在 Orin 上跑；實機 24 次：NavWAM 19/24（79.2%）、OmniVLA 14/24、NWM 4/24；訓練含 HM3D 模擬約 18.5 萬條軌跡再用 RECON/SACSoN/SCAND 實機資料適應；程式碼未見。 |
| WAVE-Go | [arXiv 2609.18193](https://arxiv.org/abs/2609.18193)；[repo](https://github.com/vigorlee/wave-go)（101 stars，無 license 檔） | 輪足 Go2-W；把世界動作預測與可中斷的指令執行分離；L20s GPU；模擬/評測 SR 74.1%（分佈內）、動態 OOD 63.3%；實機數字不清（見第 8 節）。 |
| WAM-Nav | [arXiv 2606.04907](https://arxiv.org/abs/2606.04907) | 僅讀摘要：共享 DiT 同時生成長時域動作與短時域視覺預見；宣稱真實室內外平均成功率 85%；速度、GPU、機器人、code 未載明（僅讀摘要）。 |
| NavWM | [arXiv 2606.24101](https://arxiv.org/abs/2606.24101) | 僅讀摘要：錨點軌跡預測 + 視覺預見評估路徑；ECCV 2026；其餘未載明（僅讀摘要）。 |
| UniNav | [arXiv 2608.03244](https://arxiv.org/abs/2608.03244) | 僅讀摘要：影像目標；UniNav-Fast 去掉未來影像 token，一步推論 0.1 s（GPU 未載明）；摘要說「Code will be released」；實機未載明（僅讀摘要）。 |
| ImagiNav | [arXiv 2603.13833](https://arxiv.org/abs/2603.13833) | 僅讀摘要：由語言生成未來第一人稱影片，再用逆動力學轉成公制軌跡；宣稱零樣本遷移；數字未載明（僅讀摘要）。 |
| Skytopia | [arXiv 2609.26007](https://arxiv.org/abs/2609.26007) | 無人機；訓練時用 world model 輔助，部署時丟掉預測器（省 59.4% 推論成本）；非輪式。 |
| FS-Nav、NavCWM | [2611.27418](https://arxiv.org/abs/2611.27418)、[2611.41729](https://arxiv.org/abs/2611.41729) | 僅讀摘要，VLN／語言導航類；速度與實機未載明。 |

（這幾筆論文日期為 2026-06 到 2026-12，我只讀到 arXiv 頁面，同儕審查狀態除標註的 ECCV 2026 外皆未知。）

## 3. 比較表

| 方法 | 動作／條件 | 規劃 | 時域 | 推論速度（GPU） | 實機 | 開源（2026-12-09） |
|---|---|---|---|---|---|---|
| NWM | (Δx,Δy,Δyaw,k)；影像目標 | CEM／NoMaD 取樣排序 | 8 步×0.25 s | 30.3 s／條（RTX 6000 Ada）；蒸餾 0.4 s | 無 | CC BY-NC 4.0；708 stars |
| ReL-NWM | 同上；影像目標 | CEM | 8 步 | 1.49 s／次（Jetson Orin 16GB） | G1，6/9 | 未提 code |
| LiteNWM | (Δx,Δy,Δψ)；影像目標 | NoMaD 提 16 候選 + 學習評分 | 4 步 | 0.691 s（RTX 5090）；Orin 平均 2.228 s | Go2 EDU，25/30 | 未提 code |
| RAE-NWM | (ux,uy,ω)；影像目標 | CEM | 8 步 | 前向 19.4 ms（A800） | 無 | MIT；44 stars |
| NavWAM | (Δx,Δy,Δψ) chunk；影像目標 | 直接輸出動作，不做搜尋 | 4 步 | 205.7 ms／動作（RTX PRO 6000） | Diablo，19/24 | 僅專案頁 |
| UniWM | (u,φ) token；影像目標 | 自回歸交錯生成 | 未載明 | 未載明（7B） | 無 | 無 license；316 stars |
| DINO-WM | 環境動作；影像目標 | CEM／MPC | 5 步 | 前向 14 ms；規劃 53 s（A6000） | 無 | MIT；639 stars |
| V-JEPA 2-AC | 7D 末端位姿差 | CEM | 未載明（已讀範圍） | 16 s／動作 | 手臂，無導航 | MIT；4969 stars（vjepa2） |
| WMNav | 極座標路點；物件類別 | VLM 評分 + 提議器 | 未載明 | 未載明 | 無 | 未見 repo |
| NavMorph | Habitat 動作；語言 | 潛空間推演 | T_p 步 | 21.22 s／指令（RTX 3090） | 無 | 有 code；99 stars；無 license |
| MindJourney | 相機前進／轉向；問答 | VLM beam search | 深度 3 | 約 41–161 s／樣本（A40/H100） | 無 | 未見 repo |
| DreamWalker | 路點；語言 | MCTS | 4 步 | 1.43 s／步（RTX 3090） | 無 | 20 stars；無 license |
| OccWorld | 2D BEV 路點 | 直接預測軌跡 | 3 s | 18 FPS（GPU 未載明） | 無 | Apache-2.0；601 stars |
| Drive-OccWorld | 速度／曲率／位移／指令 | 候選軌跡 + 佔據成本 | 3 s | 未載明（已讀範圍） | 無（開環） | Apache-2.0；160 stars |
| OccSora | 自車軌跡 | 未做規劃 | 16 s 生成 | 未載明 | 無 | Apache-2.0；207 stars |

## 4. 對 Jetson 的可行性

事實：
- NWM 論文：1B CDiT 在 RTX 6000 Ada 上模擬單條軌跡 30.3 s；蒸餾後 0.4 s；4-bit 為估計值（見 2.1）。
- ReL-NWM 全部在板上 Jetson Orin（16GB）跑，每步規劃 1.49 s、路點約 1 Hz（見 2.12）。
- LiteNWM 在 Go2 EDU 的 Jetson Orin 上規劃延遲平均 2.228 s（P95 3.883 s），同論文在 RTX 5090 為 0.691 s，約 3.2 倍落差。論文未明說板上跑的是哪個變體；它在限制中提到「Onboard NWM-S probes were exploratory」，這些 probe 排除在總體比較外，所以板上延遲對應哪個模型我無法確認。
- NVIDIA 官方文章：Jetson AGX Thor 為 Blackwell GPU，稀疏 FP4 最高 2070 TFLOPS、128 GB LPDDR5X（273 GB/s）、40 到 130 W；相對 AGX Orin「最高 7.5 倍 AI 算力」，文章的 LLM／VLM／VLA benchmark 加速為 1.34 到 4.87 倍（[來源](https://developer.nvidia.com/blog/introducing-nvidia-jetson-thor-the-ultimate-platform-for-physical-ai/)）。

推測（驗證方式：在實機同款 Orin／Thor 上，用同一組輸入跑 20 次以上 warm 之後取 P50/P95 延遲與峰值記憶體）：
- Orin：原版 NWM 以 CEM 規劃不可行（秒級到數十秒）；蒸餾或潛空間輕量版（ReL-NWM、LiteNWM 類）可達約 0.5 到 1 Hz 規劃，只適合作為高層（路點）規劃，不能在 10 Hz 以上的控制迴路中。
- Thor：沒有任何一手 world model 實測。依 NVIDIA 對 VLM/VLA 的 1.5 到 2.7 倍加速（不是 7.5 倍；7.5 倍是最高算力數字），擴散模型的加速比未知。我推測 Thor 可讓蒸餾後的 NWM 規劃落在數 Hz，但這要實測。

## 5. 接進 Nav2 的可能做法（全節為推測）

支撐事實（Nav2 原始碼）：
- `nav2_core::GlobalPlanner` 要實作 `createPlan` 回傳 `nav_msgs::msg::Path`（[global_planner.hpp](https://github.com/ros-navigation/navigation2/blob/main/nav2_core/include/nav2_core/global_planner.hpp)）。
- MPPI 控制器是 `nav2_core::Controller` 外掛，README 說在 4 代 i5 上量到 50 Hz 以上、僅 CPU、支援 DiffDrive / Omni / Ackermann；預設 `batch_size` 1000、`time_steps` 56、`model_dt` 0.05 s（約 2.8 s 時域）；評分器是可替換的 critic 外掛，介面 `CriticData` 帶有整批軌跡與 `costs` 陣列（[mppi README](https://github.com/ros-navigation/navigation2/blob/main/nav2_mppi_controller/README.md)、[critic_data.hpp](https://github.com/ros-navigation/navigation2/blob/main/nav2_mppi_controller/include/nav2_mppi_controller/critic_data.hpp)）。
- NWM 系列的動作是 (Δx, Δy, Δyaw)、每步 0.25 s、規劃時域約 2 s，並在訓練時濾掉後退（見 2.1）。

| 放置位置 | 做法 | 利 | 弊 |
|---|---|---|---|
| Global planner | 自訂 planner 外掛：取多條候選（例如拓樸圖路點、NoMaD 取樣），用 world model 預測到達目標影像的相似度，輸出 Path | 規劃頻率只需約 1 Hz，符合 Orin 上 1 到 2 s 的延遲；介面簡單；world model 的 2 s 時域可當作局部「下一路點」 | 時域短，全域路徑仍需要地圖；要把影像目標轉成 Nav2 的目標位姿，需要拓樸圖或定位；沒有碰撞安全保證，需交給 costmap 與 controller |
| Local controller 的評分器（MPPI critic） | 在 critic 內用 world model 為軌跡打分 | 能直接影響軌跡選擇 | MPPI 一次 1000 條、50 Hz，world model 一次只能評估幾十條、秒級；兩個量級差，直接放進 critic 不可行。可行變體是只評估 MPPI 的少數精選軌跡（K 約 16 到 32），降低更新頻率，或讓 world model 只在 1 Hz 更新一個 path 偏好項。差速底盤無法做橫向 Δy，需要把 (Δx,Δy,Δyaw) 投影到 (vx, wz)；備註：NWM 沒有後退資料 |
| Recovery / 探索 | 行為樹節點：卡住時用 world model（或 NoMaD 探索模式）提出新路點 | 對延遲不敏感，失敗風險隔離在 recovery 內；現有 Nav2 逐步嘗試的 recovery 本來就是低頻 | 只在卡住時才有價值，無法提升常態表現；探索品質依賴訓練分佈 |

我推薦先走「全域／高層路點 + 低頻」或「recovery 節點」，把 MPPI 保留為安全層（推測；驗證：先離線評估再用 rosbag 重播）。

## 6. 已知限制與失敗案例（作者自述）

- NWM：out-of-distribution 時逐漸遺失上下文、輸出趨近訓練資料（mode collapse）；對行人運動等時間動態模擬困難；目前只有 3 DoF 動作；未知環境會「幻覺」出路徑（Table 4/5 與圖 10）。
- RAE-NWM：DINOv2 特徵難以表示草地等高頻紋理；SCAND 碰撞後幻覺出不一致場景；動態多主體與突然接觸仍難；RECON 上短時域 ATE 不如 NWM。
- LiteNWM：4 步預測以外的準確度未驗證；凍結的候選提議器沒有回饋；激進地優化分數可能暴露模型錯誤；離線 SR@1 不等於閉環成功。
- NavWAM：只評估室內影像目標導覽；實機 24 次樣本小；失敗類型為偏移（3）與碰撞（2）。
- ReL-NWM：實機只有 9 次、消融只用 RECON。
- DINO-WM：需要有足夠覆蓋的離線資料；仰賴真值動作。
- V-JEPA 2-AC：相機擺放敏感、長時域誤差累積。
- DreamWalker：靜態環境假設、合成視圖品質差、誤差隨時域累積。
- MindJourney：離輸入視角越遠越不可靠、可能產生矛盾視角。
- OccWorld：3 s 時的 L2 比 UniAD 差（1.99 對 1.65 m）；新進入視野的物體無法預測。
- Drive-OccWorld：僅開環；用預測軌跡當條件比用真值差（0.85 對 0.56 m）。
- OccSora：體素粒度限制細節；移動物體細節不一致。
- WMNav：依賴 VLM、有幻覺風險。
- WAVE-Go：失敗預算是估計值，不是認證的碰撞界；停止與對接未評估。

## 7. 建議的第一步實驗（全節為推測）

目標：回答「world model 排序／規劃在自家 AMR 資料上是否比現有控制更好，延遲可否在 Orin／Thor 上接受」。

1. 模型：先用 RAE-NWM（MIT、約 350M，repo 提供 `train.py` 與 `run_plan.sh`）；NWM 官方權重（CC BY-NC，需 HF 申請）作基準對照；候選提議器用 NoMaD（MIT，Jetson Orin Nano 部署有 README 說明）。
2. 資料：先用 NWM / RAE-NWM repo 指引的 RECON、SCAND 與 SACSoN 子集，跑通 `planning_eval` 並重現論文 Table 2 的 ATE/RPE（驗證流程）；再用自家 AMR 的 rosbag 轉成 NoMaD 格式（每條軌跡 `0.jpg...` + `traj_data.pkl`，其中 `position` [T,2]、`yaw` [T]，NWM 要 320×240）。
3. 量測：離線 ATE / RPE（2 s 時域）、LPIPS 的長時域漂移曲線（1、2、4、8、16 s）、動作約束遵守度；延遲（P50/P95）與峰值記憶體，在 Orin 和 Thor 上各量一次（fp16；之後再試 TensorRT／蒸餾）。
4. 通過條件（自訂，建議先設）：Orin 上規劃 P95 在 1 到 2 s 內（以 1 Hz 高層規劃可用為準）、自家資料上排序後 ATE 優於單獨 NoMaD。
5. 下一步：通過後再做閉環，做成 Nav2 的 recovery 或全域層節點（見第 5 節），在 rosbag 重播與低速實機上比較；差速底盤需先實作 (Δx,Δy,Δyaw) 到 (vx, wz) 的轉換並量化誤差。
6. 微調量：官方沒有建議值（NWM repo 未寫）。可參考的數量級：UniWM 每資料集約 2.5k 到 4.7k 條軌跡；NavWAM 的實機適應用 372 到 11835 條；NWM 的 test-time adaptation 只做 2k 步微調。這些是別人訓練設定，不是自家資料需求。

## 8. 查不到或互相矛盾

查不到：
- 任何 world model 在 Jetson Thor 上的實測：一手來源皆無。
- NWM 論文與 repo 沒有最小 GPU 記憶體需求；沒有實機實驗；沒有自家資料微調量的建議。
- ReL-NWM、LiteNWM、NavWAM（只有專案頁）、WAM-Nav、NavWM、ImagiNav、Skytopia、FS-Nav、NavCWM、WMNav、MindJourney：我在論文頁面與專案頁都沒找到 code 連結；UniNav 只說「Code will be released」。我沒有另外用 GitHub 搜尋這些名稱，所以不排除有 repo。
- LiteNWM 板上 Jetson Orin 跑的是哪個變體、哪個 Orin 型號，論文沒講清楚；ReL-NWM 的「Jetson Orin (16GB)」也未指明 AGX 或 NX。
- NavWAM 是否在 Orin 上推論：論文只列了 Orin 為機載算力，延遲是在 RTX PRO 6000 上量的。
- PlaNet、DreamerV3 原論文有無導航實驗：我沒有逐字查證；DayDreamer 只讀摘要。
- V-JEPA 2-AC 規劃用的 GPU：在讀到的前 100000 字元內未確認；全文其餘部分未讀。
- Drive-OccWorld 的推論速度、OccWorld 的推論 GPU：已讀範圍內未載明。Drive-OccWorld 的 repo 是否為論文官方連結未確認。
- WAM-Nav、NavWM、UniNav、ImagiNav、FS-Nav、NavCWM、Skytopia、WMNav 等只讀摘要或部分段落的欄位，已在各處標註。

互相矛盾或不一致：
- NWM 授權：GitHub API 的 license 為 NOASSERTION；README 寫 CC BY-NC 4.0（程式碼與權重）；HF 卡片 metadata 列 cc-by-4.0 但內文寫 CC BY-NC 4.0。我採 NC 版本，商用前需向 Meta 確認。
- NavWAM 對 NWM 的描述與 NWM 原論文不符：NavWAM 稱 NWM 為 11B CDiT-XL，NWM 原論文與 HF 卡片為約 1B。NavWAM 自己的骨幹也寫 2B（Table S3）與 22B（附錄 C.1）兩種，且「55 Hz」與 205.7 ms 延遲（約 5 Hz）不合，推測為筆誤（驗證：看作者後續版本或專案頁）。
- NWM 規劃耗時三種不可比的數字：NWM 論文 30.3 s／條（RTX 6000 Ada）；ReL-NWM 稱 NWM 每步 55.31 s；NavWAM 稱 NWM N=120 每動作約 233.8 s。三者硬體與設定不同，不可相互換算。
- NWM 論文「2–10 Hz 可即時」是靠蒸餾（實測 0.4 s，約 2.5 Hz）加上 4-bit 估計值 0.1 s（作者自己未實測）。
- ReL-NWM：文字說 3 倍與 36 倍加速，表中數字約 3.5 與 37 倍；論文 3.4 節沒指明優化器、4.4 節說用 CEM；參考文獻 [29] 的 arXiv ID 與本篇相同。
- WMNav：成功判定閾值寫 1.0 又寫 0.1 m；Table I 中 SGM（零樣本）HM3D SR 60.2 高於 WMNav 的 58.1，與「超越既有零樣本方法」的說法不完全一致。
- OccSora：文字說保留「近 50%」mIoU、表題說「過半」，但表值 27.4 對 65.7 約為 42%。
- 工具限制：本次 GitHub MCP 連線失敗，改用 `gh api` 查 repo；Nav2 官方文件網站（docs.nav2.org）部分頁面抓取回 404，Nav2 事實改引原始碼與 README。
