# 視覺領域開源 world model：研究與應用（含機器人導航與操作）

查詢日期：2026-12-09。stars 數與 license 欄位取自 GitHub API（`gh api repos/<owner>/<repo>`，同日查詢）。

## 方法與凡例

- 只採一手來源：論文（arXiv 摘要或全文）、官方 repo 的 README / LICENSE、官方 Hugging Face 卡、官方專案頁。二手整理（搜尋結果、新聞、部落格）只拿來找線索；沒有追到一手的寫成「線索，未驗證」。
- 「開源」= 至少公開程式碼或權重。閉源代表作另列於第 7 節。
- 「首次公開」以 arXiv v1 日期為準；沒有論文者以官方頁或 HF 建立日期，並註明。
- 「類型」：像素 = 在像素或影像 VAE 潛空間生成影片；表徵 = 在預訓練視覺特徵或自學潛空間預測；3D = 輸出點雲、mesh 或 3D 表示；VLA+WM = 同一模型同時輸出動作與未來影像。
- 「推論硬體」只填官方 README / 論文明寫的；沒寫的填「未載明」。
- 機構欄標 † 的，是依 repo 擁有者或一般認知填寫，我沒有逐篇核對作者單位。
- 各列的「輸入與動作條件」「主要結果」取自該列論文摘要（連結在「連結」欄）；授權與硬體取自 repo README / LICENSE。摘要沒有數字的，寫「摘要無數字」，不去推。

---

## 1. 影片生成式 world foundation model

| 名稱（機構） | 首次公開 | 類型；輸入與動作條件 | 公開程度與授權 | 連結 | stars | 推論硬體（官方） | 主要結果（論文） |
|---|---|---|---|---|---|---|---|
| Cosmos 平台 / Predict1（NVIDIA） | 2025-01 | 像素；文字、影像、影片（Predict1 含相機與動作後訓練範例） | 程式碼 + 權重；論文稱 permissive licenses | [repo](https://github.com/nvidia-cosmos/cosmos-predict1)；[論文 2501.03575](https://arxiv.org/abs/2501.03575) | 478 | 未載明（本次未讀 predict1 文件） | 平台論文，含資料策展、tokenizer、WFM 與後訓練範例；摘要無數字 |
| Cosmos-Reason1（NVIDIA） | 2025-03 | VLM（非生成）；影片 + 文字，輸出文字推理與下一步動作 | 程式碼 + 權重；程式碼 Apache-2.0、模型 NVIDIA Open Model License | [repo](https://github.com/nvidia-cosmos/cosmos-reason1)；[論文 2503.15558](https://arxiv.org/abs/2503.15558) | 966 | 1 張 24GB GPU（README） | 7B 物理常識與具身推理模型；摘要無數字 |
| Cosmos-Predict2.5 / Transfer2.5（NVIDIA） | 2025-10（README 發佈 2025-10-06；arXiv 2025-10-28） | 像素（flow-based）；文字 + 影像或影片，另有 robot action-cond、AV 多視角；Transfer 以 RGB、深度、分割等多種控制影片做 Sim2Real / Real2Real | 程式碼 Apache-2.0；模型 NVIDIA Open Model License（README）；2B / 14B 權重 | [predict2.5](https://github.com/nvidia-cosmos/cosmos-predict2.5)、[transfer2.5](https://github.com/nvidia-cosmos/cosmos-transfer2.5)；[論文 2511.00062](https://arxiv.org/abs/2511.00062) | 1407 / 771 | 需 Ampere（RTX 30 / A100）以上 GPU（[setup.md](https://github.com/nvidia-cosmos/cosmos-predict2.5/blob/main/docs/setup.md)）；VRAM 未載明 | 200M 影片片段訓練並做 RL 後訓練；Transfer2.5 比 Transfer1 小 3.5 倍仍有更高保真度。README 已標示停止主動開發、轉往 Cosmos 3 |
| Cosmos-Reason2（NVIDIA） | 2025-12-19（README） | VLM；2B / 8B / 32B | 同上 | [repo](https://github.com/nvidia-cosmos/cosmos-reason2) | 463 | 2B 24GB、8B 32GB（README；32B 未列） | 未查到獨立論文；README 附 benchmark |
| Cosmos 3（NVIDIA） | 2026-06-01（arXiv）；README 寫 2026-05 | 全模態（Mixture-of-Transformers）：Generator 輸入文字、視覺、音訊、動作，輸出視覺、音訊、動作；另有 Reasoner | 程式碼 + 權重；OpenMDW-1.1（README 與論文一致） | [repo](https://github.com/NVIDIA/Cosmos)；[論文 2606.02800](https://arxiv.org/abs/2606.02800) | 12576 | Super 64B：H200 / B200 / GB200；Nano 16B：RTX Pro 6000 / H100 / B200；Edge 4B：Jetson AGX Orin / Thor / RTX Pro 6000（README「Runs on」欄） | 論文稱在 Artificial Analysis 為最佳開源 T2I 與 I2V，RoboArena 為最佳 policy 模型（以論文撰寫時為準）；另有 DROID policy、雙臂互動模擬、AV 閉環模擬等範例 checkpoint |
| Oasis 500M（Decart + Etched） | 2024-10-31 | 像素；鍵盤、滑鼠，Minecraft | 500M 權重於 HF（gated，MIT 標籤）；完整模型未釋出 | [HF](https://huggingface.co/Etched/oasis-500m)；[專案頁](https://oasis-model.github.io)；無論文 | GitHub repo 404（見第 10 節） | 未載明 | 無論文；專案頁與新聞稱 20 FPS 即時（二手，只當線索） |
| Matrix-Game 1.0（Skywork） | 2025-06-23（README 稱 2025-05-12 釋出） | 像素；參考影像 + 鍵盤滑鼠，Minecraft；17B+ | 程式碼 + 權重；MIT | [repo](https://github.com/SkyworkAI/Matrix-Game)；[論文 2506.18701](https://arxiv.org/abs/2506.18701) | 3047（整個 Matrix-Game repo） | 單支 65 幀影片需 ≥80GB（A100/H100，Matrix-Game-1 README） | 自建 GameWorld Score，稱在可控性與物理一致性優於 Oasis、MineWorld；摘要無具體數字 |
| Matrix-Game 2.0 / 3.0 / 4.0（Skywork） | 2025-08-18 / 2026-04-10（repo 2026-03-27）/ 2026-10-20（repo 2026-10-15） | 像素；影像 + 鍵盤滑鼠；3.0 加相機感知記憶；4.0 為遊戲引擎低模畫面 + 文字，由模型做串流神經渲染 | 程式碼 + 權重；2.0 MIT、3.0 與 4.0 README 寫 Apache-2.0（見第 10 節） | 同上 repo；[2.0 論文 2508.13009](https://arxiv.org/abs/2508.13009)、[3.0 論文 2604.08995](https://arxiv.org/abs/2604.08995)、[4.0 論文 2610.27999](https://arxiv.org/abs/2610.27999) | 同上 | 2.0：≥24GB（A100/H100 測過）；3.0：僅寫 A/H 系列已測；4.0：A100 80GB、RTX 5090 / 5080 / 5070 Ti 皆有路徑 | 2.0：25 FPS 分鐘級影片；3.0：720p 最高 40 FPS（5B）；4.0：RTX 5090 上 480p 60 FPS、按鍵到顯示延遲 112ms，單步生成 83 FPS 穩態、峰值 18.2GiB |
| Hunyuan-GameCraft-1.0（Tencent） | 2025-06-20（權重 2025-08-14） | 像素；鍵鼠統一成相機表示，可延長歷史；訓練於 100+ 款 AAA 遊戲 | 程式碼 + 權重；Tencent Community License（排除歐盟、英國、南韓；MAU 超過 1 億需另申請） | [repo](https://github.com/Tencent-Hunyuan/Hunyuan-GameCraft-1.0)；[論文 2506.17201](https://arxiv.org/abs/2506.17201) | 774 | 最低 24GB 但很慢，建議 80GB；測試環境 8×H20/H800 | 摘要稱顯著優於既有模型，無數字 |
| Hunyuan-GameCraft-2（Tencent） | 2025-11-28 | 像素；自然語言指令 + 鍵鼠，14B MoE | 未查到公開 repo 或權重（見第 10 節） | [論文 2511.23429](https://arxiv.org/abs/2511.23429)；[專案頁](https://hunyuan-gamecraft-2.github.io) | — | — | 摘要無數字 |
| Yume 1.0 / 1.5（stdstu12 †） | 2025-07-23 / 2025-12-26 | 像素；影像 + 鍵盤（相機運動量化成離散鍵），1.5 加文字事件 | 程式碼 + 權重（Yume-I2V-540P 14B、Yume-5B-720P）+ 資料；Apache-2.0 | [repo](https://github.com/stdstu12/YUME)；[1.0 論文 2507.17744](https://arxiv.org/abs/2507.17744)、[1.5 論文 2512.22096](https://arxiv.org/abs/2512.22096) | 690 | 5B Web demo 建議 ≥16GB VRAM（RTX 4090 筆電 16GB 測過）；MVDT 訓練需 ≥16 張 A100 | 1.5 主打長影片、即時串流與文字控制事件；摘要無數字 |
| HY-WorldPlay（Tencent，又稱 HY-World 1.5） | 2025-12-16 | 像素；鍵鼠雙動作表示 + 重建式 context memory；720p 24 FPS | 程式碼 + 權重（含 WAN-5B 輕量版）；Tencent Community License（排除歐盟、英國、南韓；MAU 超過 100 萬需另申請）；部分 RL 蒸餾版「To be released」 | [repo](https://github.com/Tencent-Hunyuan/HY-WorldPlay)；[論文 2512.14614](https://arxiv.org/abs/2512.14614)；後續 [WorldCompass 2602.09022](https://arxiv.org/abs/2602.09022) | 1645 | AR 蒸餾版 125 幀：sp=8 28G、sp=4 34G、sp=1 72G（README） | 摘要稱長時序幾何一致且優於現有方法，無數字 |
| LingBot-World（Robbyant，Ant Group 旗下 †） | 2026-01-28 | 像素（Wan2.2 基底）；相機位姿或動作條件；480P / 720P | 程式碼 + 權重；Apache-2.0；repo 已不維護，後繼為 lingbot-world-v2 | [repo](https://github.com/Robbyant/lingbot-world)；[論文 2601.20540](https://arxiv.org/abs/2601.20540) | 4604 | 未載明 | 分鐘級記憶、16 FPS 下延遲 <1 秒；摘要無其他數字 |
| WorldMem（xizaoqu / S-Lab） | 2025-04-16 | 像素；記憶庫（影格 + 位姿 + 時間戳）+ 動作，Minecraft；以 Oasis 權重為起點 | 程式碼 + 權重 + 資料；S-Lab License 1.0（僅限非商用） | [repo](https://github.com/xizaoqu/WorldMem)；[論文 2504.12369](https://arxiv.org/abs/2504.12369) | 405 | 訓練 4×H100；評估 1 張 A100 約 6 分鐘 / 例；推論 VRAM 未載明 | 摘要稱能在大視角或時間差下重建舊場景；無數字 |
| Vid2World（thuml †） | 2025-05-20 | 像素；把預訓練影片擴散模型因果化 + 因果動作引導；機器人操作、3D 遊戲、開放世界導航（RECON） | 程式碼；MIT 標章 vs LICENSE 為 Apache-2.0（見第 10 節）；權重未在 README 確認 | [repo](https://github.com/thuml/Vid2World)；[論文 2505.14357](https://arxiv.org/abs/2505.14357) | 81 | 未載明 | 摘要無數字 |
| Open-Sora 2.0（hpcaitech） | 2025-03-12 | 像素；純影片生成基底，無動作條件 | 程式碼 + 權重；Apache-2.0 | [repo](https://github.com/hpcaitech/Open-Sora)；[論文 2503.09642](https://arxiv.org/abs/2503.09642) | 29983 | 未載明（本次未讀） | 訓練成本約 20 萬美元，VBench 與人評接近商用級（摘要） |

## 2. 潛空間 / 預測表徵式與 RL world model

| 名稱（機構） | 首次公開 | 類型；輸入與動作條件 | 公開程度與授權 | 連結 | stars | 推論硬體（官方） | 主要結果（論文） |
|---|---|---|---|---|---|---|---|
| V-JEPA 2 / V-JEPA 2-AC（Meta） | 2025-06-11 | 表徵；V-JEPA 2 以 100 萬小時以上網路影片預訓練，AC 版為 300M block-causal transformer，輸入影像特徵 + 機器人動作 | 程式碼 + 權重；多數 MIT，部分檔案另有授權（README） | [repo](https://github.com/facebookresearch/vjepa2)；[論文 2506.09985](https://arxiv.org/abs/2506.09985) | 4969 | README 未載明；論文：AC 版每個動作規劃 16 秒，Cosmos baseline 在單張 RTX 4090 上每個動作 4 分鐘 | SSv2 top-1 77.3、EK-100 動作預期 recall@5 39.7；AC 版用不到 62 小時無標註 Droid 影片後訓練，零樣本部署到兩個實驗室的 Franka，以影像目標規劃做 pick-and-place |
| DINO-WM（gaoyuezhou；NYU / Meta †） | 2024-11-07 | 表徵；預訓練 DINOv2 patch 特徵 + 動作，預測未來特徵，不重建像素 | 程式碼；MIT | [repo](https://github.com/gaoyuezhou/dino_wm)；[論文 2411.04983](https://arxiv.org/abs/2411.04983) | 639 | 未載明 | 六個環境零樣本解題（迷宮、推物、多粒子），優於先前 SOTA（摘要，無數字） |
| Navigation World Models, NWM（Meta） | 2024-12-04 | 像素（CDiT，1B 參數）；過去觀測 + 導航動作 + 時間位移；egocentric 人與機器人影片 | 程式碼 + 權重；CC BY-NC 4.0（僅限非商用） | [repo](https://github.com/facebookresearch/nwm)；[論文 2412.03572](https://arxiv.org/abs/2412.03572) | 708 | 未載明；訓練為 8 台 ×8 張 H100，README 規劃範例用 8 GPU 取樣 120 條軌跡 | RECON 目標導航（2 秒軌跡）ATE / RPE：NWM 規劃 1.13 / 0.35，NoMaD 1.93 / 0.52，GNM 1.87 / 0.73；NWM + NoMaD 排序（×32）1.78 / 0.48（論文 Table 2） |
| DreamerV3（danijar †） | 2023-01-10 | 潛空間 RL world model；像素或向量觀測 + 獎勵 | 程式碼；MIT | [repo](https://github.com/danijar/dreamerv3)；[論文 2301.04104](https://arxiv.org/abs/2301.04104) | 4060 | 未載明 | 單一設定在 150+ 任務勝過專用方法，首個從零在 Minecraft 取得鑽石（摘要） |
| TD-MPC2（nicklashansen †） | 2023-10-25 | 潛空間（無解碼器）+ 局部軌跡最佳化 | 程式碼 + 模型；MIT | [repo](https://github.com/nicklashansen/tdmpc2)；[論文 2310.16828](https://arxiv.org/abs/2310.16828) | 1014 | 需 GPU；單任務線上 RL 12GB RAM、80 任務離線 128GB RAM（README）；VRAM 未載明 | 104 個線上 RL 任務單一超參數；317M 參數單一 agent 完成 80 任務（摘要） |
| IRIS（eloialonso †） | 2022-09-01 | 離散 autoencoder + 自迴歸 Transformer，Atari | 程式碼；GPL-3.0 | [repo](https://github.com/eloialonso/iris)；[論文 2209.00588](https://arxiv.org/abs/2209.00588) | 907 | 未載明 | Atari 100k 人類標準化平均 1.046，26 款中 10 款勝過人類（摘要） |
| DIAMOND（eloialonso †） | 2024-05-20 | 像素；擴散 world model，Atari、CS:GO | 程式碼 + agent；MIT | [repo](https://github.com/eloialonso/diamond)；[論文 2405.12399](https://arxiv.org/abs/2405.12399) | 2139 | 未載明 | Atari 100k 人類標準化平均 1.46，為完全在 world model 內訓練的最佳（摘要） |
| Dreamer 4（Hafner 等） | 2025-09 | 像素 world model + 離線訓練 agent | 官方程式碼未查到（線索：社群重現 open-dreamer） | [論文 2509.24527](https://arxiv.org/abs/2509.24527) | — | — | 摘要沒有本次可核對的數字；「離線取得鑽石」之數字來自二手，不採用 |

## 3. 自動駕駛

| 名稱（機構） | 首次公開 | 類型；輸入與動作條件 | 公開程度與授權 | 連結 | stars | 推論硬體（官方） | 主要結果（論文） |
|---|---|---|---|---|---|---|---|
| Vista（OpenDriveLab †） | 2024-05-27 | 像素；意圖（指令、目標點）到低階（軌跡、角度、速度）多種動作控制 | 程式碼 + 權重；Apache-2.0 | [repo](https://github.com/OpenDriveLab/Vista)；[論文 2405.17398](https://arxiv.org/abs/2405.17398) | 920 | 未載明 | 在 70% 以上比較中優於最先進通用影片生成器；FID 比最佳駕駛 world model 好 55%、FVD 好 27%（摘要） |
| GenAD（OpenDriveLab †） | 2024-03-14 | 像素；2000 小時以上網路駕駛影片 + 文字，可轉成動作條件模型或規劃器 | 只釋出 OpenDV-YouTube 資料清單與 mini 子集；未見 GenAD 權重或模型程式碼 | [DriveAGI repo](https://github.com/OpenDriveLab/DriveAGI)；[論文 2403.09630](https://arxiv.org/abs/2403.09630) | 811（DriveAGI） | — | 零樣本泛化到未見資料集（摘要，無數字） |
| DriveDreamer（GigaAI / 作者個人 repo） | 2023-09-18 | 像素；結構化交通條件 + 動作，nuScenes | 研究程式碼 2024-11-02 釋出；README 未提權重；Apache-2.0 | [repo](https://github.com/GigaAI-research/DriveDreamer)；[論文 2309.09777](https://arxiv.org/abs/2309.09777) | 43 | 未載明 | 摘要無數字 |
| DriveDreamer-2 | 2024-03-11 | 像素；LLM 把文字轉成軌跡與 HDMap，再生成多視角影片 | repo 只有 README，無程式碼與權重 | [repo](https://github.com/GigaAI-research/DriveDreamer2)；[論文 2403.06845](https://arxiv.org/abs/2403.06845) | 6 | — | FID 11.2、FVD 55.7（相對改善 30% 與 50%）；生成影片可提升 3D 偵測與追蹤訓練（摘要） |
| OccWorld（wzzheng †） | 2023-11-27 | 3D 佔據；GPT-like 生成佔據 token 與自車軌跡 | 程式碼；Apache-2.0 | [repo](https://github.com/wzzheng/OccWorld)；[論文 2311.16038](https://arxiv.org/abs/2311.16038) | 601 | VQVAE 訓練、OccWorld 訓練與評估皆用 RTX 4090 24GB（README） | nuScenes 上建模場景演化；不用實例與地圖監督仍有具競爭力的規劃結果（摘要，無數字） |
| Drive-WM（BraveGroup †） | 2023-11-29 | 像素；多視角、依駕駛動作展開多種未來，以影像獎勵選軌跡 | 程式碼；README 的權重與訓練程式碼待辦未勾（見第 10 節）；Apache-2.0 | [repo](https://github.com/BraveGroup/Drive-WM)；[論文 2311.17918](https://arxiv.org/abs/2311.17918) | 440 | 未載明 | 首個與端到端規劃模型相容的駕駛 world model（摘要，無數字） |
| Epona（Kevin-thu †） | 2025-06-30 | 像素；自迴歸擴散，軌跡與影片模組化預測，nuPlan / NAVSIM | 程式碼 + 權重；MIT | [repo](https://github.com/Kevin-thu/Epona)；[論文 2506.24113](https://arxiv.org/abs/2506.24113) | 400 | 推論腳本單張 RTX 4090 可跑（README） | FVD 改善 7.4%、可預測長達分鐘級；在 NAVSIM 上作為即時規劃器勝過強端到端規劃器（摘要） |

## 4. 3D / 4D 可探索世界生成

| 名稱（機構） | 首次公開 | 類型；輸入與動作條件 | 公開程度與授權 | 連結 | stars | 推論硬體（官方） | 主要結果（論文） |
|---|---|---|---|---|---|---|---|
| HunyuanWorld 1.0（Tencent） | 2025-07-29 | 3D（分層 mesh，全景代理）；文字或影像，無動作條件 | 程式碼 + 權重；Tencent Community License（排除歐盟、英國、南韓；MAU 超過 100 萬需另申請） | [repo](https://github.com/Tencent-Hunyuan/HunyuanWorld-1.0)；[論文 2507.21809](https://arxiv.org/abs/2507.21809) | 3007 | 未載明（README 僅稱 lite 量化版可在 4090 等消費級 GPU 跑） | 摘要稱為 SOTA，無數字 |
| HunyuanWorld-Voyager（Tencent） | 2025-06-04（權重 2025-09-02） | 3D（RGB-D 影片擴散 + 世界快取）；單張影像 + 自訂相機路徑 | 程式碼 + 權重；Tencent Community License（排除歐盟、英國、南韓；禁止用輸出改善其他 AI 模型） | [repo](https://github.com/Tencent-Hunyuan/HunyuanWorld-Voyager)；[論文 2506.04225](https://arxiv.org/abs/2506.04225) | 1617 | 540p 峰值 60GB，建議 80GB（README） | 視覺品質與幾何精度優於既有方法（摘要，無數字） |
| Matrix-3D（Skywork） | 2025-08-11 | 3D（全景影片擴散 + 全景重建）；影像或文字 + 軌跡 | 程式碼 + 權重；MIT | [repo](https://github.com/SkyworkAI/Matrix-3D)；[論文 2508.08086](https://arxiv.org/abs/2508.08086) | 871 | 整條流程最低 16GB；低 VRAM 模式生成 720p 影片 19GB，5B 低 VRAM 模式 12GB（README） | 全景影片生成與 3D 世界生成 SOTA（摘要，無數字）；Matrix-Pano 資料集 11.6 萬段 |

## 5. 機器人（操作為主）

| 名稱（機構） | 首次公開 | 類型；輸入與動作條件 | 公開程度與授權 | 連結 | stars | 推論硬體（官方） | 主要結果（論文） |
|---|---|---|---|---|---|---|---|
| Genie Envisioner, GE（AgiBot） | 2025-08-07 | 像素（GE-Base、GE-Act、GE-Sim）；指令 + 機器人動作；含 EWMBench | 程式碼 + 權重；README：改編自 Diffusers / LTX / Cosmos / openpi 的部分 Apache-2.0，其餘 CC BY-NC-SA 4.0；GitHub 無偵測到授權 | [repo](https://github.com/AgibotTech/Genie-Envisioner-V1)；[論文 2508.05635](https://arxiv.org/abs/2508.05635) | 594 | 未載明 | 統一策略學習、評估與模擬的平台（摘要，無數字） |
| GE-Sim 2.0（AgiBot） | 2026-05-26（權重 2026-06-25） | 像素；動作條件閉環模擬器，含 state expert、world judge | 程式碼 Apache-2.0，其餘 CC BY-NC-SA 4.0（README） | [repo](https://github.com/AgibotTech/GE-Sim-V2)；[論文 2605.27491](https://arxiv.org/abs/2605.27491) | 169 | 論文：單張 H100 上 25 幀 rollout 2.3 秒 | 2B 參數，宣稱登上公開 WorldArena 排行榜首位（摘要；排行榜本身未核對） |
| IRASim（ByteDance） | 2024-06-20 | 像素；DiT + 逐幀動作條件，歷史觀測 + 機器人軌跡 | 程式碼 + 資料；Apache-2.0；權重連結在 README（未逐一核對） | [repo](https://github.com/bytedance/IRASim)；[論文 2406.14540](https://arxiv.org/abs/2406.14540) | 168 | 未載明 | 策略評估與真實模擬器高度相關；Push-T 以模型規劃使 IoU 由 0.637 升至 0.961（摘要） |
| Ctrl-World（Stanford、Tsinghua，見 README） | 2025-10-11 | 像素（SVD 基底）；多視角、逐幀動作條件、位姿記憶檢索，DROID | 程式碼 + 權重（HF，約 8GB）；MIT | [repo](https://github.com/Robert-gyj/Ctrl-World)；[論文 2510.10125](https://arxiv.org/abs/2510.10125) | 591 | 未載明 | 可在不做真實 rollout 下排序策略；以想像中的成功軌跡做 SFT 使策略成功率提升 44.7%；新場景可達 20 秒以上一致軌跡（摘要） |
| WorldVLA → RynnVLA-002（Alibaba DAMO） | 2025-06-26 / 2025-11-21 | VLA+WM；自迴歸，影像 + 語言 + 動作 | 程式碼 + 權重；README 為 Apache-2.0，GitHub 無偵測到授權 | [repo（已更名）](https://github.com/alibaba-damo-academy/RynnVLA-002)；[WorldVLA 論文 2506.21539](https://arxiv.org/abs/2506.21539)、[RynnVLA-002 論文 2511.17502](https://arxiv.org/abs/2511.17502) | 1144 | 未載明 | RynnVLA-002 在 LIBERO 97.4%（無預訓練）；真機 LeRobot 上整合 world model 使成功率提升 50%（摘要） |
| GR-1（ByteDance） | 2023-12-20 | VLA+WM；GPT 式，語言 + 影像序列 + 機器人狀態，輸出動作與未來影像；大規模影片生成預訓練 | 程式碼；Apache-2.0 | [repo](https://github.com/bytedance/GR-1)；[論文 2312.13139](https://arxiv.org/abs/2312.13139) | 310 | 未載明 | CALVIN 成功率 88.9% 升至 94.9%；零樣本未見場景 53.3% 升至 85.4%（摘要） |
| GR-2（ByteDance） | 2024-10-08 | VLA+WM；3800 萬影片片段預訓練 | 未找到官方 repo（`bytedance/GR-2` 為 404） | [論文 2410.06158](https://arxiv.org/abs/2410.06158) | — | — | 100+ 任務平均成功率 97.7%（摘要） |
| 1X World Model Challenge（1x-technologies） | 2024（repo 最後推送 2024-11-08） | 離散 token（MAGVIT2）自迴歸 baseline；機器人影格與動作 | 程式碼 + 資料；Apache-2.0 | [repo](https://github.com/1x-technologies/1xgpt)；無論文（挑戰賽 repo） | 568 | 未載明 | 挑戰賽 baseline；無論文數字 |
| DreamGen / GR00T-Dreams（NVIDIA） | 2025-05-19 | 像素；影片 world model 生成「neural trajectories」，再用 IDM 或 latent action 還原動作 | 程式碼；Apache-2.0 | [repo](https://github.com/NVIDIA/GR00T-Dreams)；[論文 2505.12705](https://arxiv.org/abs/2505.12705) | 634 | 未載明 | 人形機器人僅用單一環境單一 pick-and-place 遙操作資料，學會 22 個新行為（摘要） |
| LingBot-VA（Robbyant） | 2026-01-29 | VLA+WM；自迴歸擴散，視覺與動作共享潛空間，MoT | 程式碼 + 權重；Apache-2.0 | [repo](https://github.com/Robbyant/lingbot-va)；[論文 2601.21998](https://arxiv.org/abs/2601.21998) | 2010 | 未載明 | 摘要稱長時序操作與後訓練資料效率佳，無數字 |
| GigaWorld-0 / GigaWorld-1（GigaAI） | 2025-11-25 / 2026-07-02 | 像素 + 3D；資料引擎 / 策略評估；WMBench | 程式碼 Apache-2.0；Stage-1 權重釋出，Stage-2 蒸餾權重「coming soon」（見第 10 節） | [giga-world-1 repo](https://github.com/open-gigaai/giga-world-1)；[論文 2511.19861](https://arxiv.org/abs/2511.19861)、[論文 2607.02642](https://arxiv.org/abs/2607.02642) | 1137 | 8×H20 或 8×A100 為生產設定；Nano（1.3B）與 Pro（5B）可用消費級 GPU 搭配省記憶體設定推論（README） | GigaWorld-1：評估品質取決於長時序且忠於動作的 rollout 一致性，而非短期視覺真實感（摘要） |
| DW05（Dexmal） | 2026-07（README） | 像素 + 動作 + 價值（MoT，Wan 基底）；語言、影像、機器人型態、狀態、動作 | 程式碼 + 權重；Apache-2.0；value expert 之後更新 | [repo](https://github.com/dexmal/opendw) | 972 | 未載明 | 未查到論文（README 無 arXiv 連結） |

## 6. 導航專用 world model（後續查到的 2025–2026 新作）

| 名稱 | 首次公開 | 類型；輸入與動作條件 | 公開程度與授權 | 連結 | stars | 推論硬體 | 主要結果（論文） |
|---|---|---|---|---|---|---|---|
| UniWM | 2025-10-09 | 自迴歸多模態統一模型：視覺預見 + 規劃 + 階層記憶 | 程式碼 + 資料集；README MIT 標章，但 repo 無 LICENSE 檔（見第 10 節） | [repo](https://github.com/UWMILab/UniWM)；[論文 2510.08713](https://arxiv.org/abs/2510.08713) | 316 | 未載明 | 四個 benchmark 與 1X Humanoid 資料集上導航成功率最多提升 30%，零樣本泛化到 TartanDrive（摘要） |
| VISTAv2 | 2025-11-14 | CDiT 影片預測器；指令 + 候選動作序列，輸出 value map 供規劃，室內 VLN | 未查到 repo | [論文 2512.00041](https://arxiv.org/abs/2512.00041) | — | 摘要稱 VAE 潛空間 rollout，單張消費級 GPU 可跑（本次未核對全文） | 摘要無數字 |
| RAE-NWM | 2026-03-10 | 在 DINOv2 稠密特徵空間建模導航動態（CDiT-DH）；ECCV 2026 | 程式碼 + 權重（HF zmkun20/raenwm）；MIT | [repo](https://github.com/20robo/raenwm)；[論文 2603.09241](https://arxiv.org/abs/2603.09241) | 44 | 未載明 | 摘要稱結構穩定度與動作準確度提升，無數字 |
| MWM | 2026-03-08 | 行動 world model；動作條件一致性後訓練 + 少步蒸餾，影像目標導航 | 程式碼；LoRA 權重（基於 NWM）於 HF；GitHub 授權 NOASSERTION；由於基於 NWM 權重，是否繼承 CC BY-NC 未查證 | [repo](https://github.com/AIGeeksGroup/MWM)；[論文 2603.07799](https://arxiv.org/abs/2603.07799) | 16 | 未載明 | 摘要稱視覺保真、軌跡精度、規劃成功率與推論效率皆提升，無數字 |
| LCVN | 2026-03-23 | 語言條件導航：LCVN-WM（擴散）+ actor-critic，及 LCVN-Uni（自迴歸） | 程式碼 + 資料集（39,016 條軌跡）；README MIT 標章，但 repo 無 LICENSE 檔 | [repo](https://github.com/UWMILab/LCVN)；[論文 2603.26741](https://arxiv.org/abs/2603.26741) | 229 | 未載明 | 兩種範式各有強項；摘要無數字 |
| ImagiNav | 2026-03-14 | 以語言生成未來第一人稱影片作高階計畫，再用逆動力學抽出軌跡；VLN | 未查到程式碼 | [論文 2603.13833](https://arxiv.org/abs/2603.13833) | — | — | 摘要稱零樣本遷移到機器人導航，無數字 |
| WNM-3D | 2026-08-07 | 世界-動作模型；3D 場景條件，連續 VLN（VLN-CE） | HF 權重，授權標籤為 fair-noncommercial-research-license；程式碼未查 | [HF](https://huggingface.co/TeleEmbodied/WNM-3D)；[論文 2608.07267](https://arxiv.org/abs/2608.07267) | — | 未載明 | 在 GN-Bench 與 VLN-CE 上勝過 2D 對照，並有實體機器人閉環部署（摘要，無數字） |

---

## 7. 閉源對照（無公開程式碼與權重）

| 名稱（機構） | 首次公開 | 說明 | 出處 |
|---|---|---|---|
| GAIA-1（Wayve） | 2023-09-29 | 影片、文字、動作輸入的自迴歸 token 世界模型。查無公開程式碼或權重 | [論文 2309.17080](https://arxiv.org/abs/2309.17080) |
| GAIA-2（Wayve） | 2025-03-26 | 潛空間擴散、多相機；條件含自車動態、他車配置、環境、道路語意；用到專有駕駛模型的潛在嵌入。成果以影片頁展示，查無程式碼 | [論文 2503.20523](https://arxiv.org/abs/2503.20523) |
| UniSim（作者單位 †） | 2023-10-09 | 通用互動模擬器；在其中訓練高階 VLM policy 與低階 RL policy，可零樣本部署真機。查無公開程式碼 | [論文 2310.06114](https://arxiv.org/abs/2310.06114) |
| Genie 1（Google DeepMind） | 2024-02-23 | 11B，從無標註網路影片學 latent action | [論文 2402.15391](https://arxiv.org/abs/2402.15391) |
| Genie 3（Google DeepMind） | 2025-08-05 | 文字生成可即時導航世界，720p、24 FPS、數分鐘一致；官方稱為 research preview，僅限選定測試者與研究者（2025-08 部落格；其後狀態本次未查） | [官方部落格](https://deepmind.google/blog/genie-3-a-new-frontier-for-world-models/) |
| RTFM / Marble（World Labs） | 2025-10-16（RTFM） | RTFM 為即時影格模型研究預覽，目標單張 H100 即時；Marble 為商用產品 | [官方部落格](https://www.worldlabs.ai/blog/rtfm) |
| Oasis 3（Decart） | 2026-06 | 只有 API，非開源。僅有二手報導（TechCrunch），未追到 Decart 官方頁，列為線索 | 見第 10 節 |

---

## 8. 應用分類

| 應用 | 代表作 | 一手出處與重點 |
|---|---|---|
| 規劃（MPC / 搜尋） | NWM、DINO-WM、V-JEPA 2-AC、IRASim、TD-MPC2、Drive-WM、Epona、VISTAv2 | NWM 以 world model 做 MPC 規劃，RECON ATE 1.13，優於 NoMaD 1.93（[2412.03572](https://arxiv.org/abs/2412.03572) Table 2）。V-JEPA 2-AC 以影像目標規劃，Franka 零樣本 pick-and-place（[2506.09985](https://arxiv.org/abs/2506.09985)）。IRASim 在 Push-T 以模型規劃使 IoU 0.637 升至 0.961（[2406.14540](https://arxiv.org/abs/2406.14540)）。Drive-WM 以影像獎勵選軌跡（[2311.17918](https://arxiv.org/abs/2311.17918)） |
| 策略評估 | Ctrl-World、GE-Sim 2.0、IRASim、GigaWorld-1、Cosmos 3 | Ctrl-World 不做真實 rollout 即可排序策略（[2510.10125](https://arxiv.org/abs/2510.10125)）。IRASim 報告與真實模擬器相關性高（[2406.14540](https://arxiv.org/abs/2406.14540)）。GigaWorld-1 以 WMBench 分析 7 個影片 world model、32.4 萬次以上 rollout（[2607.02642](https://arxiv.org/abs/2607.02642)）。GE-Sim 2.0 提供 world judge 給出成功訊號（[2605.27491](https://arxiv.org/abs/2605.27491)） |
| 合成訓練資料 | DreamGen、Cosmos Transfer2.5、GigaWorld-0、Ctrl-World、DriveDreamer-2 | DreamGen 以 world model 生成 neural trajectories（[2505.12705](https://arxiv.org/abs/2505.12705)）。Cosmos Transfer2.5 做 Sim2Real / Real2Real（[2511.00062](https://arxiv.org/abs/2511.00062)）。GigaWorld-0 為 VLA 資料引擎（[2511.19861](https://arxiv.org/abs/2511.19861)）。DriveDreamer-2 生成影片提升 3D 偵測與追蹤（[2403.06845](https://arxiv.org/abs/2403.06845)） |
| 模擬器替代 | Matrix-Game 系列、LingBot-World、HY-WorldPlay、Cosmos 3 Sim 範例、DIAMOND、Genie 3（閉源） | Matrix-Game 4.0 讓遊戲引擎管狀態、影片模型做渲染，單張 RTX 5090 480p 60 FPS（[2610.27999](https://arxiv.org/abs/2610.27999)）。Cosmos 3 提供閉環駕駛與機器人互動模擬範例 checkpoint（[README](https://github.com/NVIDIA/Cosmos)）。DIAMOND 的 world model 可獨立當 CS:GO 神經遊戲引擎（[2405.12399](https://arxiv.org/abs/2405.12399)） |
| 導航 | NWM、RAE-NWM、MWM、UniWM、LCVN、VISTAv2、ImagiNav、WNM-3D、Vid2World | 見第 1、6 節各列。NWM 系列是目標影像導航；VISTAv2、LCVN、ImagiNav、WNM-3D 面向語言指令 / VLN |

---

## 9. 對 AMR / VLN 最可能用得上的 5 個

以下理由的「事實」部分只根據論文與 repo；標「推測」者是我的判斷，未驗證。

1. **NWM（連同 RAE-NWM、MWM 這條線）**
   - 事實：唯一在論文中把 world model 當 MPC 規劃器，並與 NoMaD / GNM 在 RECON 比較的開源導航 world model（ATE 1.13 對 1.93 與 1.87）。輸入是過去觀測 + 導航動作（平面位移與轉角），資料為 egocentric 人與機器人影片。RAE-NWM 的 repo 沿用 NoMaD 的資料處理流程，MWM 的 LoRA 以 NWM 權重為基底（兩者 README）。
   - 限制：NWM 程式碼與權重為 CC BY-NC 4.0（僅限非商用）；README 規劃範例用 8 GPU 取樣 120 條軌跡。
   - 推測：這個規劃成本不適合直接上 AMR 機載即時閉環，較適合離線評估或排序候選軌跡；MWM 的少步蒸餾（摘要）是針對這點，但未驗證。
2. **V-JEPA 2 / V-JEPA 2-AC**
   - 事實：MIT 授權、含權重；AC 版 300M，只用不到 62 小時無標註 Droid 影片後訓練，就能零樣本在 Franka 上以影像目標規劃；論文報告每個動作 16 秒，比 Cosmos baseline 的 4 分鐘快。
   - 推測：對移動操作的抓取子任務有參考價值（影像目標 + 規劃，不需任務資料）。但沒有導航動作空間的實驗，用在 AMR 底盤需要自行以導航資料重新訓練 AC 層；16 秒 / 動作仍不是即時。
3. **Cosmos 3（含 Cosmos-Reason）**
   - 事實：程式碼與權重 OpenMDW-1.1；Edge 4B 官方標示可跑在 Jetson AGX Orin / Thor；Generator 輸入含動作，輸出含動作；有 DROID policy 與 Edge policy 範例 checkpoint。Cosmos-Transfer 系列做 Sim2Real 與多控制影片轉換。
   - 推測：最適合當「合成資料與 Sim2Real 工具箱」（把 Nav2 / Isaac 類模擬畫面轉成擬真影片來擴增視覺訓練資料）；README 與論文摘要都沒有導航 benchmark，導航成效未知。
4. **Ctrl-World（備選：GE-Sim 2.0）**
   - 事實：MIT；多視角、逐幀動作條件、位姿記憶；用於評估並改進 VLA 策略（想像中的成功軌跡做 SFT，成功率 +44.7%，摘要）。GE-Sim 2.0 有 world judge 與 25 幀 2.3 秒（H100），但大部分程式碼為 CC BY-NC-SA 4.0。
   - 推測：對移動操作的手臂策略做離線評估、減少實機試錯；受限於 DROID 固定臂場景，不直接涵蓋移動底盤視角。
5. **VLN 專用：UniWM / LCVN（備選：VISTAv2、WNM-3D）**
   - 事實：UniWM 在四個導航 benchmark 與 1X Humanoid 資料上導航成功率最多提升 30%；LCVN 提供 39,016 條軌跡、117,048 條人工驗證指令的語言條件導航資料集，並有 world model + actor-critic 的程式碼。VISTAv2 把想像 rollout 轉成 value map 與既有規劃器做分數融合，不取代規劃器。
   - 限制：UniWM / LCVN 的 repo 沒有 LICENSE 檔；WNM-3D 權重為非商用研究授權；VISTAv2 與 ImagiNav 未查到程式碼。
   - 推測：VISTAv2「不取代規劃器、只融合分數」的設計，最容易接進既有 Nav2 / VLN 流程做實驗，但沒有開源可驗證。

未列入前 5 但值得注意（推測）：LingBot-World、Matrix-Game 3.0、HY-WorldPlay 可當「可操控的場景生成器」測試視覺策略的魯棒性，但都以遊戲或一般場景資料訓練，與 AMR 室內導航的分佈差距未驗證。

---

## 10. 查不到或互相矛盾

**授權與釋出狀態矛盾**

1. **Cosmos 授權三種說法**：Predict2.5 論文摘要稱程式碼與權重皆在 NVIDIA Open Model License；Predict2.5 / Reason 的 README 寫程式碼 Apache-2.0、模型 NVIDIA Open Model License；Cosmos 3 的 README 與論文寫 OpenMDW-1.1；`NVIDIA/Cosmos` 的 GitHub 授權偵測為 NOASSERTION。商用前需逐個 checkpoint 看 HF 卡。
2. **Cosmos 3 發佈日期**：`NVIDIA/Cosmos` README 寫 2026-05，各子 repo README 與 arXiv v1 寫 2026-06-01。
3. **Matrix-Game 授權分裂**：repo 根目錄 MIT；3.0 子目錄 README 與 4.0 README 寫 Apache-2.0，4.0 README 並註明早期版本保留原授權。另 3.0 的 HF 卡標 Apache-2.0（來自搜尋結果的片段，未直接讀 HF 卡），與 GitHub 根目錄 MIT 不同。Matrix-Game 1.0 的 README 稱 2025-05-12 釋出，arXiv v1 為 2025-06-23。
4. **Oasis**：搜尋結果與 WorldMem README 都連到 `github.com/etched-ai/open-oasis`，但今日該 repo 與 GitHub API 皆為 404；HF 上 `Etched/oasis-500m` 存在（gated，MIT 標籤）。完整大模型未釋出（官方頁），也無論文。WorldMem 依賴「從 Oasis 下載預訓練權重」，該連結已失效。
5. **Drive-WM**：README 待辦的「條件影像生成、條件影片生成、動作條件預測權重」與「全部訓練程式碼」皆未勾選，等於權重與訓練碼未釋出；440 stars 不代表可重現。
6. **DriveDreamer-2**：repo 只有 README 與 .DS_Store，沒有程式碼與權重。DriveDreamer 的研究程式碼 2024-11-02 釋出，README 沒提預訓練權重。GenAD 只釋出資料集清單，沒有模型。
7. **Vid2World**：README 授權標章 MIT，repo 內 LICENSE 為 Apache-2.0。
8. **UniWM、LCVN**：README 授權標章 MIT，但 repo 根目錄沒有 LICENSE 檔，GitHub 偵測為無授權；法律上能否使用需向作者確認。
9. **GE（Genie Envisioner）、RynnVLA-002**：GitHub 無偵測到授權；GE README 寫部分 Apache-2.0、其餘 CC BY-NC-SA 4.0；RynnVLA-002 README 寫 Apache-2.0。WorldVLA 的 repo 已更名為 RynnVLA-002（API 轉址），WorldVLA 論文是 2506.21539，RynnVLA-002 是另一篇 2511.17502，兩者權重與程式碼是否同 repo 未逐一驗證。
10. **非商用 / 地區限制**：NWM（CC BY-NC 4.0，程式碼與權重）、WorldMem（S-Lab License，僅限非商用）、GE 與 GE-Sim 2.0（多數 CC BY-NC-SA 4.0）、WNM-3D（fair-noncommercial-research-license 標籤）。Tencent 系列（HunyuanWorld 1.0、Voyager、GameCraft、WorldPlay）授權明文不適用歐盟、英國、南韓，MAU 門檻 100 萬（GameCraft 為 1 億），Voyager 另禁止用其輸出改善其他 AI 模型；台灣不在排除清單內是我對授權文字的讀法，非法律意見。
11. **GigaWorld-1**：README 寫「arXiv coming soon」，但同 repo 已連到 arXiv 2607.02642；Stage-2 蒸餾權重、RL 後訓練、加速框架皆標 coming soon。
12. **HY-WorldPlay**：「HY-World1.5-Autoregressive-480P-I2V-rl-distill」模型標「To be released」。

**查不到**

13. **Hunyuan-GameCraft-2**：專案頁只連到 GameCraft-1 的頁面，猜測的 GitHub 名稱皆為 404；未確認有開源。
14. **Dreamer 4**：找到論文，沒找到官方程式碼；社群的 open-dreamer 不是官方。
15. **GR-2**：只有論文，`bytedance/GR-2` 為 404；GR-1 才有程式碼。
16. **GAIA-1 / GAIA-2 / UniSim**：查無公開程式碼與權重，但我沒找到官方「不會開源」聲明，只能寫「查無」。
17. **Genie 3 與 World Labs 的最新狀態**：只有 2025-08 與 2025-10 的官方部落格；之後是否開放存取未查。
18. **推論硬體**：多數 repo（DINO-WM、DreamerV3、IRIS、DIAMOND、Vista、IRASim、Ctrl-World、LingBot-World、LingBot-VA、DW05、導航系列）README 沒寫 VRAM。LingBot-World 有第三方整合頁寫約 120GB，屬二手，不採用。Open-Sora、Cosmos-Predict1、HunyuanWorld 1.0 的需求本次沒有逐頁讀，標「未載明」不代表官方沒寫。
19. **V-JEPA 2 README** 的論文連結仍是 `arxiv.org/abs/TODO`，論文實際為 2506.09985。
20. **論文與 README 數字**：本次抽查的數字（Matrix-Game 4.0 的 FPS 與記憶體、NWM Table 2、V-JEPA 2-AC 16 秒對 4 分鐘）論文與 README 沒有發現不一致；其餘模型的論文數字沒有逐一與 README 對照。
21. **線索未驗證**：Runway Praxis-1（僅一篇第三方部落格稱 27B、Apache 2.0）、InSpatio-WorldFM（arXiv 2603.11911 提到的開源 frame model）、Matrix-Game 3.5（arXiv 2608.29910，未確認 repo）、ImagineUAV、LingBot-Navi / LingBot-Map 2.0（導航地圖模型，非影片 world model）、OpenDWM（SenseTime 的駕駛 world model repo，其 README 引用的 arXiv 2502.06764 是 History-Guided Video Diffusion 而非專屬論文）。皆未列入表格。
22. **機構欄** 標 † 者未逐篇核對作者單位。
