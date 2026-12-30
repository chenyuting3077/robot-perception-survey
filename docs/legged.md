<!-- 本檔由 scripts/build_readme.py 產生，請改 topics/、data/ 後重跑 -->

# 四足與輪足

- [四足](#四足)
- [輪足（雙足輪、四足輪）](#輪足雙足輪四足輪)

## 四足

### 在解決的問題

- 感知不可靠時仍要穩（反光、草叢、高度圖雜訊）：融合外部感知與本體感知。
- sim-to-real：大規模平行模擬 + domain randomization + 特權教師蒸餾。
- 敏捷技能（跑酷、跳躍、越溝）與技能切換。
- 從「跟隨速度指令」走向「運動與導航一體」，直接走到目標。

### 重要論文（資料日期 2026-11-23）

| 分級 | 理由 | 年 | 論文 | 機構 | 重點 | 來源 | 引用 | Star |
|---|---|---|---|---|---|---|---|---|
| 奠基 | 引用、Star | 2021 | [Learning to Walk in Minutes](https://arxiv.org/abs/2109.11978) · [專案頁](https://leggedrobotics.github.io/legged_gym/) | ETH | GPU 大規模平行 RL，幾分鐘訓練出運動策略（legged_gym） | CoRL 2021 | 1,265 | [3,196](https://github.com/leggedrobotics/legged_gym) |
| 奠基 | 引用、獲獎、推薦 | 2022 | [Perceptive Locomotion in the Wild](https://arxiv.org/abs/2201.08117) | ETH | 高度圖感知 + 本體感知的注意力融合，ANYmal 野外實機 | Science Robotics 2022 | 1,336 | 未公開 |
| 奠基 | 引用 | 2021 | [RMA](https://arxiv.org/abs/2107.04034) · [專案頁](https://ashish-kmr.github.io/rma-legged-robots/) | UC Berkeley / CMU | 快速自適應模組：以本體感知線上估計環境參數 | RSS 2021 | 1,205 | 未公開 |
| 主流 | 引用、Star | 2023 | [Extreme Parkour](https://arxiv.org/abs/2309.14341) · [專案頁](https://extreme-parkour.github.io/) | CMU | 單一神經網路以深度相機做極限跑酷 | ICRA 2024 | 445 | [1,198](https://github.com/chengxuxin/extreme-parkour) |
| 主流 | 引用、Star、獲獎 | 2023 | [Robot Parkour Learning](https://arxiv.org/abs/2309.05665) · [專案頁](https://robot-parkour.github.io) | Stanford / Shanghai Qi Zhi | 低成本四足以深度相機學跑酷技能 | CoRL 2023<br>入圍 Best Systems Paper | 363 | [1,149](https://github.com/ZiwenZhuang/parkour) |
| 主流 | 引用、Star | 2022 | [Walk These Ways](https://arxiv.org/abs/2212.03238) · [專案頁](https://gmargo11.github.io/walk-these-ways/) | MIT | 多樣行為參數化的單一策略，可調步態 | CoRL 2022 | 355 | [1,473](https://github.com/Improbable-AI/walk-these-ways) |
| 主流 | 引用、Star、機構 | 2024 | [DrEureka](https://arxiv.org/abs/2406.01967) · [專案頁](https://eureka-research.github.io/dr-eureka/) | UPenn / NVIDIA / UT Austin | LLM 自動設計獎勵與域隨機化參數做 sim-to-real | RSS 2024 | 158 | [947](https://github.com/eureka-research/DrEureka) |
| 主流 | 引用、獲獎 | 2025 | [Attention Map Encoding](https://arxiv.org/abs/2506.09588) | ETH / Disney Research | 以本體感知為條件的注意力地圖編碼，泛化稀疏落腳地形 | Science Robotics 2025 | 114 | 未公開 |
| 主流 | 引用、Star、HF、獲獎 | 2024 | [ABS](https://arxiv.org/abs/2401.17583) · [專案頁](https://agile-but-safe.github.io/) | CMU | 敏捷策略 + 學到的可達避碰價值函數，高速且安全 | RSS 2024<br>入圍 Outstanding Student Paper | 193 | [633](https://github.com/LeCAR-Lab/ABS) |
| 主流 | 引用、Star、獲獎、機構 | 2024 | [DIAL-MPC](https://arxiv.org/abs/2409.15610) · [專案頁](https://lecar-lab.github.io/dial-mpc/) | CMU | 擴散式退火取樣 MPC，免訓練做全階力矩控制 | ICRA 2025<br>入圍 Best Paper on Robot Manipulation and Locomotion | 129 | [1,016](https://github.com/LeCAR-Lab/dial-mpc) |
| 主流 | 引用、獲獎 | 2023 | [ANYmal Parkour](https://arxiv.org/abs/2306.14874) · [專案頁](https://sites.google.com/leggedrobotics.com/agile-navigation) | ETH | 感知、移動、技能選擇分模組的跑酷導航 | Science Robotics 2024 | 514 | 未公開 |
| 主流 | 引用、機構 | 2022 | [DayDreamer](https://arxiv.org/abs/2206.14176) · [專案頁](https://danijar.com/daydreamer) | UC Berkeley | 世界模型讓實體機器人免模擬器直接在線學習 | CoRL 2022 | 671 | [476](https://github.com/danijar/daydreamer) |
| 主流 | Star | 2022 | [Elevation Mapping CuPy](https://arxiv.org/abs/2204.12876) · [專案頁](https://leggedrobotics.github.io/elevation_mapping_cupy/) | ETH | GPU 加速的機器人中心高度圖，多數感知式運動策略的輸入 | IROS 2022 | 218 | [1,178](https://github.com/leggedrobotics/elevation_mapping_cupy) |
| 主流 | 引用 | 2025 | [Parkour in the Wild](https://arxiv.org/abs/2505.11164) | ETH RSL | 多專家策略蒸餾後再 RL 微調的通用敏捷運動 | IJRR 2026 | 73 | 未公開 |
| 主流 | 引用、獲獎 | 2025 | [High-Speed Legged Navigation](https://arxiv.org/abs/2506.02835) | KAIST | 取樣式落腳規劃加物理模擬篩選的高速離散地形導航 | Science Robotics 2025 | 73 | 未公開 |
| 主流 | 引用、機構 | 2022 | [Rapid Locomotion](https://arxiv.org/abs/2205.02824) · [專案頁](https://agility.csail.mit.edu/) | MIT | 自適應課程 RL 讓 Mini Cheetah 跑出紀錄速度 | RSS 2022 | 437 | [304](https://github.com/Improbable-AI/rapid-locomotion-rl) |
| 主流 | 引用、機構 | 2025 | [MoE-Loco](https://arxiv.org/abs/2503.08564) · [專案頁](https://moe-loco.github.io/) | Tsinghua / Shanghai Qi Zhi / MIT | 混合專家緩解多任務 RL 梯度衝突，單策略跨地形 | IROS 2025 | 57 | [63](https://github.com/hrh6666/MoE-Loco) |
| 主流 | 引用 | 2023 | [DreamWaQ](https://arxiv.org/abs/2301.10602) · [專案頁](https://sites.google.com/view/dreamwaq) | KAIST | 無外部感知的盲走策略，用隱式地形想像過複雜地形 | ICRA 2023 | 276 | 未公開 |
| 主流 | 引用、獲獎 | 2023 | [Locomotion on Deformable Terrain](https://doi.org/10.1126/scirobotics.ade2256) | KAIST | 在沙地等可變形地形上的四足 RL 運動，模擬可變形接觸 | Science Robotics 2023 | 271 | 未公開 |
| 主流 | 引用、機構 | 2025 | [SPI-Active](https://arxiv.org/abs/2505.14266) · [專案頁](https://lecar-lab.github.io/spi-active_/) | CMU / Google DeepMind | 取樣式系統辨識加主動探索縮小 sim-to-real 差距 | CoRL 2025 | 34 | [233](https://github.com/LeCAR-Lab/SPI-Active) |
| 主流 | 引用、機構 | 2024 | [DiffuseLoco](https://arxiv.org/abs/2404.19264) · [專案頁](https://diffuselo.co/) | UC Berkeley / Simon Fraser | 從離線資料訓練擴散策略並即時跑在實機 | CoRL 2024 | 85 | [202](https://github.com/HybridRobotics/DiffuseLoco) |
| 主流 | 引用、獲獎 | 2023 | [DTC](https://arxiv.org/abs/2309.15462) | ETH | RL 策略追蹤軌跡最佳化參考，兼顧精準與強健 | Science Robotics 2024 | 211 | 未公開 |
| 主流 | 引用 | 2025 | [TRG-planner](https://arxiv.org/abs/2501.01806) · [專案頁](https://trg-planner.github.io/) | KAIST | 以穿越風險圖兼顧地形安全與距離的路徑規劃 | RA-L 2025 | 39 | [35](https://github.com/wasahaiah/TRG-planner) |
| 主流 | 引用、獲獎 | 2025 | [LocoFormer](https://arxiv.org/abs/2509.23745) | Skild AI | 在程序生成的大量機體上做長上下文 RL，測試時靠歷史自行適應未見過的腿式與輪式機體 | CoRL 2025<br>入圍 Best Paper | 41 | 未公開 |
| 主流 | 引用、獲獎 | 2025 | [Unified Force-Position Policy](https://arxiv.org/abs/2505.20829) · [專案頁](https://unified-force.github.io/) | BUPT / BIGAI | 不靠力感測器，單一策略同時建模接觸力與位置控制，用於四足帶手臂的接觸型移動操作 | CoRL 2025<br>🏆 Best Paper | 38 | 未公開 |
| 主流 | 引用、獲獎 | 2022 | [Legged Locomotion with Egocentric Vision](https://arxiv.org/abs/2211.07638) · [專案頁](https://vision-locomotion.github.io) | CMU / Berkeley | 直接用深度影像端到端學運動，不建高度圖 | CoRL 2022<br>🏆 Best Systems Paper | 377 | 未公開 |
| 主流 | 引用 | 2024 | [PIE](https://arxiv.org/abs/2408.13740) | Zhejiang | 單階段隱式＋顯式雙層估計的端到端跑酷策略 | RA-L 2024 | 97 | 未公開 |
| 主流 | 引用、獲獎 | 2023 | [Legged Planetary Exploration Team](https://arxiv.org/abs/2307.10079) | ETH | 多隻技能互補的四足機器人團隊探勘行星類比地形 | Science Robotics 2023 | 173 | 未公開 |
| 主流 | 引用、獲獎 | 2022 | [Legged Optimization Control Survey](https://arxiv.org/abs/2211.11644) | Notre Dame / UPenn / LAAS-CNRS 等 | 回顧足式機器人模型式最佳化控制的綜述 | T-RO 2024 | 335 | 未公開 |
| 主流 | 引用、獲獎、知名 | 2022 | [Perceptive NMPC](https://arxiv.org/abs/2208.08373) | ETH | 以凸落腳區約束嵌入全身 NMPC 的感知式運動 | T-RO 2023 | 333 | 未公開 |
| 新興 | 獲獎、知名 | 2022 | [AMP for Locomotion](https://arxiv.org/abs/2203.15103) | UC Berkeley / Google | 用對抗式動作先驗取代繁瑣的手調獎勵，四足實機學出自然且節能的步態 | IROS 2022<br>入圍 Best Paper | 219 | 未公開 |
| 新興 | 推薦 | 2026 | [SuperVisualMimic](https://arxiv.org/abs/2612.23596) · [專案頁](https://supervisualmimic.github.io/) | Yale / MIT / UCSD | 在地形感知的可微分 world model 裡，特權動作追蹤器與深度影像策略共用馬達解碼器單階段聯合訓練；單 GPU 7 小時學會 16 種跑酷障礙，2 GPU 小時勝過訓練 41 小時的 PHP，G1 實機 | arXiv | 0 | [284](https://github.com/SuperVisualMimic/SuperVisualMimic) |
| 新興 | 獲獎 | 2026 | [DAWN](https://arxiv.org/abs/2609.29092) · [專案頁](https://dawn-parkour.github.io/) | KOREATECH | 在 world model 裡學習去除深度雜訊，跑酷策略不需手調深度濾波器 | IROS 2026<br>入圍 Best Paper | 1 | 未公開 |

### 最新論文

| 日期 | 論文 | 機構 | 重點 | 數據 | 程式碼 | 來源 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12 | [ConRobo-Nav](https://arxiv.org/abs/2612.33888) | 未確認 | 營建工地四足導航：兩階段 RL，先訓練崎嶇地形的低階步態控制，再訓練由相機觀測直接輸出導航指令的端到端策略，取代人工設計的模組化流程 | | 未公開 | ISARC 2026 |
| 2026-12 | [TrustLoco](https://arxiv.org/abs/2612.23745) | 未確認 | 以信任感知融合視覺與本體感知：視覺信任估計器遮蔽不可靠的深度區域，統一策略再融合可信視覺，單次 RL 內把特權幾何指導逐步蒸餾給可部署學生 | 輪式四足實機（實驗室與戶外）在視覺劣化下完成 0.8 m 攀爬、0.9 m 跳躍與異質地形（作者自報） | 未公開 | AAAI 2027 |
| 2026-12 | [Adaptive Arbitration in Command Space](https://arxiv.org/abs/2612.16210) | 未確認 | 腿式機器人跟人穿越雜亂通道時，凍結解析式前進偏航跟隨與預訓練側向避障兩個專家及運動策略，只學一個依風險調整權限的仲裁閘 | 留出測試成功率 95.3%（0.60 m/s，高於訓練最高速 20%）；機載目標偵測加雙目深度實機 40 次試驗成功 37 次（作者自報） | 未公開 | RA-L 2027 |
| 2026-11 | [Terrain-Grounded Imagination](https://arxiv.org/abs/2611.41771) | ETH Zurich | world model 只學機器人對預生成地形的反應，獎勵、終止與感知由可微的地形幾何查詢算出，換地形或感測不必重學；可預測各身體接觸力並用於想像中的獎勵 | 與 PPO 成功率相當或更高；人形 2.5D 地形訓練快 6.1 倍、接觸豐富的四足快 4.9 倍（作者自報） | [GitHub](https://github.com/leggedrobotics/terrain-grounded-imagination) | arXiv |
| 2026-11 | [ROAM](https://arxiv.org/abs/2611.25215) · [專案頁](https://roam-hiking.github.io) | ETH Zurich | VLM 評估場景風險並替語意標籤指定通行成本，經開放詞彙分割變成即時風險圖，供運動與局部導航兩個 RL 策略使用 | 阿爾卑斯與都會環境公里級路線實機行走，少量人為介入（作者自報） | 未公開 | Science Robotics 2026 |
| 2026-11 | [Uni-Mo](https://arxiv.org/abs/2606.28237) | Alibaba AMAP | 不經動物動捕：LLM 提動作描述、影片擴散生成機器狗影片、提升成 3D 參考軌跡訓練追蹤策略，加身分一致性損失穩定生成 | 開源 7,488 段（18.5 小時）動作資料集；Go2 實機抽測 392 段成功率 96.7% | [GitHub](https://github.com/Amap-Robotics/Quad-Imaginarium) | CoRL 2026 |
| 2026-11 | [QWM](https://arxiv.org/abs/2604.08780) · [專案頁](https://modanesh.github.io/papers/qwm/) | Mila / McGill / ETH Zurich | 以尺度不變的形態特徵條件化單一生成式動力學模型，策略完全在 world model 想像中訓練 | 未見過的四足形態零樣本轉移，同樣形態資訊的 model-free 策略則退化（作者自報） | [GitHub](https://github.com/modanesh/QWM) | CoRL 2026 |
| 2026-11 | [LoComposition](https://arxiv.org/abs/2606.15896) · [專案頁](https://sites.google.com/view/locomposition) | TUM / Univ. of Tübingen / MPI-IS | 任務用獎勵、操作限制用約束、步態交給能量最小化、地形適應交給外感知，去掉所有步態先驗 | 地形通過率相當下運輸成本降 56%、限制違反降 96%；Go2 + LiDAR 高程圖零樣本實機 | 未公開 | CoRL 2026 |
| 2026-11 | [MorFiC](https://arxiv.org/abs/2603.14554) · [專案頁](https://prakharmishra27.github.io/MorFiC) | UMD / George Mason Univ. | 共享 critic 會平均不相容的跨機體價值目標；改用形態潛變量乘法調變 critic，單一機體加形態隨機化訓練 | 零樣本轉移 7 款機器人，AlienGo 1.98 m/s（加法式 PPO < 0.65 m/s）；訓練 2 小時；Go1、Go2 實機 | [GitHub](https://github.com/prakharmishra27/morfic-rl) | CoRL 2026 |
| 2026-10 | [SHOES](https://arxiv.org/abs/2610.16457) | Univ. of Tokyo / Tokyo Univ. of Agriculture and Technology | 凍結模擬訓練的策略，只在實機微調恆等初始化的輕量調變模組，適應穿鞋造成的足部形態改變；SafeBox 限制線上適應範圍 | 同預算下勝過 FiLM-only、Linear Adapter、residual RL；Go2 穿人鞋實機 | 未公開 | CoRL 2026 |
| 2026-10 | [End-to-End RL for Quadrupedal Jumping in Lunar Gravity](https://arxiv.org/abs/2610.29586) | ETH RSL | 多階段 RL 訓練單一端到端策略，只用任務可用的機載感測做指定點跳躍 | 模擬落點誤差小於機身尺寸；月球重力卸載下實機垂直跳 | 未公開 | arXiv |

更早的 4 篇見 [topics/quadruped.md](../topics/quadruped.md)。

## 輪足（雙足輪、四足輪）

### 在解決的問題

- 混合運動：何時滾、何時走、何時跨越，以及模式切換。
- 高速下的感知延遲：建圖更新跟不上速度（Lee et al. 2024 指出這限制了自主時的速度）。
- 硬體負載：輪驅動改變關節受力（Go2-W 髖關節過熱）。
- 雙足輪的平衡與越障；研究多停在運動控制，經典論文少。

### 重要論文（資料日期 2026-11-23）

| 分級 | 理由 | 年 | 論文 | 機構 | 重點 | 來源 | 引用 | Star |
|---|---|---|---|---|---|---|---|---|
| 主流 | 引用、獲獎 | 2024 | [Wheeled-Legged Urban Navigation](https://arxiv.org/abs/2405.01792) | ETH | 階層式 RL 導航 + 運動，都市公里級自主任務 | Science Robotics 2024 | 241 | 未公開 |

### 最新論文

| 日期 | 論文 | 機構 | 重點 | 數據 | 程式碼 | 來源 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-11 | [S2M-Trek](https://arxiv.org/abs/2606.01332) | HUST / HIT | 輪足四足背上無圍欄運多顆自由滾動球：Per-Frame Deep Sets 先在每個歷史幀內做排列不變池化再讀時間，最後蒸餾成觸覺接觸圖策略 | 模擬五球階段 5 個 seed 皆 100% 無掉落 | [GitHub](https://github.com/Drgon-li/S2M-Trek) | CoRL 2026 |
| 2026-10 | [RAIWAY](https://arxiv.org/abs/2610.33172) | KAIST | 20 吋大輪雙足輪機器人；在模擬中把多接觸事件蒸餾成潛變量，部署時只用本體感測推估，不需接觸感測 | 實機通過陡坡、碎石、釘面、岩地，與最高 15 cm 階高的戶外階梯 | 未公開 | RA-L 2026 |

更早的 1 篇見 [topics/wheel-legged.md](../topics/wheel-legged.md)。
