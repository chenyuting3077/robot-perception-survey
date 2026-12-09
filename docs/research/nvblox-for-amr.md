# nvblox 在這台 AMR 上除了現有用法還能怎麼用

調查日期 2026-12-09。範圍：Isaac ROS nvblox（`isaac_ros_nvblox`）與 nvblox 函式庫（`nvidia-isaac/nvblox`）。
只採一手來源（官方文件、原始碼、論文）。凡是「推測」都標明並附驗證方式；查不到或互相矛盾的集中在最後一節。

來源代號對照見文末「出處」。程式碼引用的路徑，除非另註，都是 `isaac_ros_nvblox` 的 `release-5.1` 分支；函式庫是 `nvidia-isaac/nvblox` 的 `public` 分支（commit `5bd2d73`，即 release-5.1 釘住的那一版 [S2]）。

## 0. 結論摘要

1. 目前最新是 Isaac ROS 5.1.0（文件記 2026-11-16 [S1]，GitHub release 頁標 18 Nov [S3]），函式庫 v0.0.10（2026-04-16 [S4]）。本地 fork 是 release-4.4。
2. release-4.4 → 5.1 的實質差異（我 diff 兩個分支的原始碼）：拿掉 NITROS（改吃一般 `sensor_msgs/Image`）、新增 `unobserved_esdf_policy` 與 `add_negative_truncation_band_sites`、新增 `~/esdf_service_pointcloud`、啟動時先建好 ROS 介面再初始化 mapper。沒有新的 mapping_type。LiDAR 動態偵測與 motion compensation 在函式庫 v0.0.9（2026-01）就有，4.4 之前的 ROS 層是否已暴露見第 1 節。
3. 5.1 文件與 quickstart 以 ROS 2 Lyrical、JetPack 7.2 為目標 [S1][S5]；我們是 Jazzy。5.1 能否在 Jazzy 上 build，一手來源查不到（第 7 節）。
4. ESDF 是 nvblox 最被我們浪費的輸出：目前只經 `static_map_slice` 進 Nav2 的 `NvbloxCostmapLayer`，且設成 `convert_to_binary_costmap: True`，原始碼裡這個模式只保留「距離 ≤ 0 = 致命、其他 = 自由」，公尺距離整個丟掉。MPPI 的 `ObstaclesCritic` 也不直接吃 ESDF，而是從 costmap 的膨脹值反推距離（見第 2 節）。
5. 3D ESDF 在 ROS 節點裡是「二選一」：`esdf_mode: 3d` 時不發 2D slice（`nvblox_node.cpp` 只在 2D 分支呼叫 `sliceAndPublishEsdf`），3D 只能經 `get_esdf_and_gradient` 服務或 nvblox_torch / C++ API 取得。所以現有 Nav2 nvblox_layer 不能直接切到 3D。要處理桌面懸空障礙，先調 `esdf_slice_max_height`（現為 0.4 m）是零成本的第一步。
6. #112 的 TSDF 沒變 free（amr-g7-plus-thor #112，B1 run），我從原始碼找到 5 個可能機制，其中最值得先驗證的是：`inverse_square_tsdf_distance_penalty` 加權在新表面比舊 voxel 遠超過截斷距離（20 cm）時只給 0.1 倍權重，加上 `max_weight=5`，粗估要幾秒才翻成 free（推測，第 3.4 節）。
7. 2D LiDAR 不能直接進 nvblox：節點只訂 `sensor_msgs/PointCloud2`，LiDAR 模型是球面投影的 range image，官方範例與參數都針對 3D LiDAR（VLP16、Ouster OS1、Hesai XT32）；沒有 `LaserScan` 介面。
8. 人員／動態：`people_segmentation`、`people_detection`、`dynamic` 三種模式存在，但沒有任何一手來源說它會輸出行人速度或追蹤；對「跟人走」（#32）沒有直接幫助，價值在於行人不會在靜態 TSDF 留下殘影。
9. 官方 nvblox_torch 已有 RADIO 特徵 voxel 層（`add_feature_frame`、`FeatureLayer`），這是跟 C-RADIO 結合最直接的官方做法；ROS 層 5.1 的原始碼裡沒有任何特徵整合。官方自己說這很吃記憶體（範例 >10 GB GPU）。
10. 建議先試（第 6 節）：(A) 錄 `static_map_slice` + 最小離距當安全指標與學習式模型的特權標註；(B) 把 `esdf_slice_max_height` 拉到車高、`convert_to_binary_costmap` 改 False 做 A/B；(C) 在 sim 重播 #112 的 run，掃 weighting/decay/離牆判斷找出主因。

## 1. 版本與功能盤點

### 1.1 版本

| 項目 | 內容 | 出處 |
|---|---|---|
| 最新 Isaac ROS | 5.1.0，文件更新表 2026-11-16；GitHub release 頁 18 Nov，標 latest | [S1][S3] |
| 近期 release | 4.4.0（2026-04-30）、4.5.0（07 Jul）、4.6.0（19 Aug）、5.0.0（22 Sep）、5.1.0（18 Nov）；release 頁只有 merge commit 標題，沒有 release notes | [S3]，4.4 日期見 release-4.4 `README.md` |
| 5.1 平台 | Jetson Thor（T5000、T4000）與 Orin，JetPack 7.2；x86 需 CUDA 13.2+、驅動 595+、Ubuntu 24.04；ROS 2 Lyrical | [S1] |
| nvblox 函式庫 | v0.0.10（2026-04-16）；v0.0.9（2026-01-27）；v0.0.8（2025-06-17）；v0.0.7（2024-12-05） | [S4] `release-notes.md`、`CHANGELOG.md` |
| 本地 fork 的函式庫版本 | release-4.4 釘住 `3f42b210`，release-5.1 釘住 `5bd2d73`（submodule gitlink） | [S2] `git ls-tree HEAD nvblox_ros/nvblox_core` |

### 1.2 release-4.4 → release-5.1 實際差異（我 diff 原始碼得到）

| 變更 | 位置 | 對我們的意義 |
|---|---|---|
| 移除 NITROS 依賴，改訂 `sensor_msgs/Image`（`acceptable_buffer_backends = "any"`） | `nvblox_ros/package.xml`、`nvblox_node.cpp`（4.4 有 `isaac_ros_managed_nitros` 等 5 個依賴，5.1 無） | 相機端不再需要 NITROS 型別；但 4.4 的 realsense_splitter、multi_realsense 流程有沒有跟著改，我只看到檔案有差異，沒逐行比 |
| 新增 `unobserved_esdf_policy`（`ignore`/`free`/`occupied`）與 `add_negative_truncation_band_sites` | `nvblox_base.yaml`、`mapper_initialization.cpp`；函式庫 `esdf_integrator_params.h` | 控制「沒觀測到的 voxel」在 ESDF 裡算什麼，見 2.4 與 #112 |
| 新增 `~/esdf_service_pointcloud` 發布者 | `nvblox_node.cpp` | 3D ESDF 服務結果的視覺化 |
| ROS 介面（發布者、訂閱、服務）先建立，再初始化 mapper | `nvblox_node.cpp` 註解 | 啟動時不掉訊息 |
| Nav2 `NvbloxCostmapLayer` 訂閱 QoS 寫法改為 `rclcpp::QoS(1)` | `nvblox_nav2/src/nvblox_costmap_layer.cpp` | 無行為差異 |
| 沒有新的 `mapping_type` 值 | `nvblox_base.yaml` 的 mapping_type 註解兩版相同 | 5.1 沒有新模式 |

函式庫端 4.4 → 5.1（`3f42b210` → `5bd2d73`）我沒有逐 commit 比，只引用 `CHANGELOG.md` 的 v0.0.9、v0.0.10 條目：LiDAR 成為一等感測器、LiDAR 動態偵測與 motion compensation、鏡頭畸變參數、外部自訂感測器型別、`FlatMeshIntegrator`、`unobserved_esdf_policy`、NvbloxRenderer（Vulkan 視覺化）、color/feature 整合器改指數濾波、「free space voxel 初始化為 free」選項 [S4]。哪幾項已在 4.4 的函式庫版本內，沒確認。

### 1.3 功能與模式一覽

| 功能 | 怎麼開／介面 | 一手出處 |
|---|---|---|
| `static_tsdf`（預設） | `mapping_type: static_tsdf` | [S5] 參數頁 |
| `static_occupancy` | `mapping_type: static_occupancy` | [S5] |
| `dynamic`（Dynablox 式動態偵測） | `mapping_type: dynamic`；啟動 `mode:=dynamic`；靠「高信心 free space」層，物體進入 free space 即標動態，不分類別；需要準確位姿，比里程計漂移慢的物體偵測不到 | [S5][S6][S7]；範例 `nvblox_dynamics.yaml` |
| people segmentation | `mode:=people_segmentation`；PeopleSemSegNet（Jetson 建議 ShuffleSeg 版）；人獨立成一個佔據層，佔據機率向 0.5 衰減 | [S6][S7] |
| people detection | `mode:=people_detection`；PeopleNet 框 | [S7] |
| `human_with_static_tsdf` / `human_with_static_occupancy` | 給 `nvblox_human_node` | [S5]（只列名稱，細節沒找到） |
| 多相機 | `num_cameras`；`multi_realsense_emitter_synchronizer`、`realsense_splitter`；2024-05-30 起；函式庫 v0.0.7 說明「Jetson AGX Orin 上最多 4 台 RealSense」 | [S1][S4][S5] |
| 3D LiDAR | `use_lidar`，訂 `sensor_msgs/PointCloud2`，用 `lidar_width/height/vertical_fov` 做球面投影；v0.0.9 起 LiDAR 有動態偵測與 motion compensation（`use_lidar_motion_compensation`） | [S4][S5]；函式庫 `docs/pages/core_library_sensors.rst` |
| 2D ESDF／3D ESDF | `esdf_mode: 2d｜3d`（單一選擇） | [S5]；`mapper.h` 的 `EsdfMode` |
| 2D slice 發布 | `~/static_map_slice` 等，`nvblox_msgs/DistanceMapSlice` | `nvblox_node.cpp`、`nvblox_msgs/msg/DistanceMapSlice.msg` |
| 3D ESDF + 梯度 | 服務 `~/get_esdf_and_gradient`，`nvblox_msgs/srv/EsdfAndGradients` | 同上 |
| Mesh | `~/mesh`（RViz 外掛）、`~/save_ply` 服務、`MeshSerialized` 訊息 | `nvblox_node.cpp`、[S1] |
| 地圖存／讀 | 服務 `~/save_map`、`~/load_map`（`nvblox_msgs/srv/FilePath`）；`after_shutdown_map_save_path`；函式庫 `saveLayerCake`/`loadMap`；nvblox_torch `save_map`/`load_from_file` | `nvblox_node.cpp`；[S5]；`mapper.h`；`nvblox_torch/mapper.py` |
| 衰減與清除 | `decay_tsdf_rate_hz`、`tsdf_decay_factor`、`tsdf_decayed_weight_threshold`、`tsdf_set_free_distance_on_decayed`、`decay_integrator_deallocate_decayed_blocks`；`map_clearing_radius_m`、`clear_map_outside_radius_rate_hz`；服務 `get_esdf_and_gradient` 還可帶 `aabbs_to_clear`、`spheres_to_clear` | `tsdf_decay_integrator_params.h`；`nvblox_node.cpp`；`EsdfAndGradients.srv` |
| 深度特徵層（RADIO） | 只在 nvblox_torch：`Mapper.add_feature_frame`、`update_feature_mesh`、`QueryType.FEATURE` | `release-notes.md` v0.0.8；`torch_examples_deep_features.rst`；`nvblox_torch/mapper.py` |
| 語意層 | ROS 層有 `SemanticLabelsStamped.msg`（只含 header + `string labels`）與 `semantic_label_conversion` 套件；沒找到把語意整合進 voxel 的說明 | `nvblox_msgs/msg/`；[S1] 套件列表 |
| Python/PyTorch 介面 | `pip install` 的 `nvblox_torch`，可零複製查 TSDF/ESDF/ESDF 梯度/佔據/色彩/特徵；官方列出的限制：沒有動態模式、沒有增量視覺化、特徵重建極吃記憶體 | `limitations.rst`；`mapper.py` 的 `QueryType` |

我們目前已用：`static_tsdf`、單一 `esdf_mode: 2d` slice 進 Nav2、`save_map`/`load_map` 分次建圖、多相機（1–4 台）、`save_map` 給 scene graph 當反證。沒用：dynamic、people、LiDAR（`use_lidar: false`）、3D ESDF、occupancy、service 取 ESDF、梯度、特徵層。（依據：任務描述與 `nvblox_base.yaml`、`LOCAL_MODS.md`。）

我們本地 fork 的實際參數（`nvblox_base.yaml` + `nvblox_realsense_common.yaml`/`nvblox_realsense.yaml`；specialization 是否套用到實機請用 `ros2 param get` 確認）：voxel 5 cm、`projective_integrator_max_integration_distance_m` 基底 5.0 但 realsense_common 覆寫為 3.0、`tsdf_decay_factor` 基底 0.95 但 realsense_common 覆寫為 0.8、`esdf_integrator_min_weight` 基底 0.1 但覆寫為 0.4、`esdf_slice_min/max/height` = 0.04/0.4/0.1 m、`invalid_depth_decay_factor: -1`（停用）、`tsdf_set_free_distance_on_decayed: false`、`decay_integrator_deallocate_decayed_blocks: true`、`map_clearing_radius_m: 7.0`。

## 2. ESDF 能丟到哪裡（本次重點）

### 2.1 nvblox 實際暴露的 ESDF 介面

來源是 `isaac_ros_nvblox` release-5.1 的 `nvblox_ros/src/lib/nvblox_node.cpp`（`advertiseTopics`、`advertiseServices`）與 `nvblox_msgs`：

| 介面 | 型別 | 說明 |
|---|---|---|
| `~/static_map_slice` | `nvblox_msgs/DistanceMapSlice` | 2D ESDF slice，float32 公尺距離、row-major，`resolution`、`origin`（左上角）、`unknown_value`；未觀測格值為 `distance_map_unknown_value_optimistic`（預設 +1000） |
| `~/pessimistic_static_map_slice` | 同上 | 未觀測格值為 −1000（`distance_map_unknown_value_pessimistic`）；`output_pessimistic_distance_map` 預設 true |
| `~/dynamic_map_slice`、`~/combined_map_slice` | 同上 | 只在 `dynamic`／people 模式存在；combined = 靜態 + 動態 |
| `~/static_esdf_pointcloud`（及 dynamic、combined、pessimistic 版） | `sensor_msgs/PointCloud2` | slice 的點雲版，主要給 RViz |
| `~/static_occupancy_grid`（及 dynamic、combined） | `nav_msgs/OccupancyGrid` | 把 slice 轉成佔據格 |
| `~/get_esdf_and_gradient` | 服務 `nvblox_msgs/srv/EsdfAndGradients` | 要求：`update_esdf`、`visualize_esdf`、`use_aabb`、`frame_id`（必須等於 nvblox 的 `global_frame`）、`aabb_min_m`、`aabb_size_m`，另可帶要清除的 AABB／球。回應：`origin_m`、`voxel_size_m`、`esdf_and_gradients`（`Float32MultiArray`）、`success`。節點在 2D 模式收到此請求會 `RCLCPP_FATAL` 並 `exit(1)` |
| `~/save_map`、`~/load_map`、`~/save_ply` | 服務 `nvblox_msgs/srv/FilePath` | 整個 layer cake（TSDF 等）存檔；`save_ply` 存 mesh |
| nvblox_torch `Mapper.query_layer(QueryType.ESDF / ESDF_GRAD, points)`、`query_differentiable_layer` | Python/GPU tensor | 任意 3D 點的 ESDF 與梯度；範例 `trajectory_optimization_example.py` 用梯度做 `cost.backward()` |
| C++ `Mapper`/`EsdfIntegrator`/`EsdfSlicer` | C++ | `sliceLayerToDistanceImage` 等；函式庫文件 `core_library_interface.rst` |

重要行為（原始碼）：

- **2D 與 3D 互斥。** `processEsdf()` 只在 `esdf_mode == k2D` 時呼叫 `sliceAndPublishEsdf`；`esdf_mode: 3d` 時上表所有 slice／pointcloud／occupancy_grid 都不發，現有 Nav2 `nvblox_layer` 會收不到資料。
- **slice 怎麼來。** 2D 模式下，slice 取 `[esdf_slice_min_height, esdf_slice_max_height]` 內障礙的距離，輸出在 `esdf_slice_height`（文件的參數描述 [S5]；我們設 0.04 / 0.4 / 0.1 m）。
- **Nav2 `NvbloxCostmapLayer` 怎麼用它。** `updateCosts` 把 slice 距離轉成 cost：`distance <= 0` → LETHAL；`convert_to_binary_costmap: True` → 其餘一律 FREE_SPACE；`False` → 以 `inflation_distance`（0.5 m）與 `max_obstacle_distance`（1.0 m）內插到最大 252；未知格 → NO_INFORMATION；最後 `updateWithMax`。我們的 `nav_ndt.yaml` 與 `carter_nav2.yaml` 都是 `True`，膨脹由 Nav2 的 `InflationLayer` 另外做。
- **MPPI 的 ObstaclesCritic 吃 cost 不吃距離。** Nav2 `obstacles_critic.cpp` 的 `distanceToObstacle()` 用 `InflationLayer` 的 `cost_scaling_factor` 與內切半徑，從 costmap cost 反推距離 [S8]。所以 ESDF 的連續距離目前沒有任何下游直接用到。
- 我們實機設定（`nav_ndt.yaml`，`origin/main`）：MPPI `motion_model: Omni`、critics 含 `TwirlingCritic`、`SwerveSteeringCritic`；footprint 矩形 ±0.287 × ±0.232 m；local 與 global costmap 都疊 `nvblox_layer` + `vanjee_layer`（疑似 2D LiDAR 的 ObstacleLayer，沒細讀）+ `denoise_layer` + `inflation_layer`；global 規劃器 `SmacPlanner2D`。（`SwerveSteeringCritic` 不在我檢查的 Nav2 `mppi_critics` 清單裡，可能是自訂或較新版本，沒確認。）

### 2.2 消費者對照表

「證據」欄：強 = 官方文件／原始碼直接寫了；中 = 相關一手來源有類似做法但不是這個組合；弱 = 我的推論，沒有一手來源做過。「工作量」是我的粗估（推測）。

| # | 消費者 | nvblox 要用哪個介面 | 消費者需要什麼 | 已有的一手證據 | 工作量 | 推測與驗證方式 |
|---|---|---|---|---|---|---|
| 1 | Nav2 costmap `nvblox_layer`（現用） | `static_map_slice` | cost 值 | 強：原始碼 `NvbloxCostmapLayer` | 已完成 | 現況 |
| 2 | 同一個 layer 改非二值（`convert_to_binary_costmap: False`，調 `inflation_distance`、`max_obstacle_distance`） | 同上 | 連續 cost 梯度 | 強：參數存在於原始碼；沒有官方說明比較好 | 低（改設定） | 推測：離障礙越近 cost 越高，MPPI 與 Smac 的軌跡離障礙更遠、較少貼邊。驗證：同一組 bag 或 sim 路線 A/B，比最小離距（見第 5 列）、MPPI 失敗率、抵達時間 |
| 3 | MPPI critic 直接吃 ESDF（自訂 critic 訂 `DistanceMapSlice`，在 footprint 取樣點查距離，可算梯度） | `static_map_slice` | `nav2_mppi_controller` 的 critic 外掛介面；重點是 slice 的座標系與 costmap 對齊 | 中：Nav2 現有 `ObstaclesCritic` 只看 costmap [S8]；cuRobo 明確寫「nvblox 世界表示可搭配 MPC（MPPI）做動態避障」並以 nvblox_torch 查 signed distance [S9]，但那是機械手臂 | 中 | 推測：swerve 全向可側移，連續距離 critic 比「膨脹 cost 反推距離」更準，貼牆通過窄口時較不抖。驗證：窄門／走廊 sim 路線，比較 cmd_vel 抖動（angular jerk）、最小離距分布、逾時率 |
| 4 | Smac Hybrid／2D 規劃器 | 只能透過 costmap（#1、#2） | `nav2_costmap_2d` | 強：Smac README 說規劃器吃 costmap、用 footprint 做 collision check [S8] | 無額外工作 | 規劃器不能直接吃 ESDF；若要 ESDF 代價必須走 #2。我們用 `SmacPlanner2D`，其 footprint 檢查細節沒讀 |
| 5 | swerve 矩形 footprint 的碰撞檢查／最小離距計算 | 2D：`static_map_slice` 在 footprint 取樣點查；3D：`get_esdf_and_gradient` 服務或 nvblox_torch `query_layer` | 取樣點 + 查距離（距離 < 0 或 < 邊界 = 碰撞） | 中：nvblox_torch 與 cuRobo 以 ESDF 做碰撞查詢 [S9]；`standoff.py` 已有 `footprint_samples` 取樣函式（repo 檔案） | 低（2D）；中（3D） | 推測：用 ESDF 距離判斷比 costmap 的 253/254 閾值更細。驗證：對 bag 中已發生的近撞事件，比較 ESDF 最小離距與 costmap 判定的一致性 |
| 6 | 速度限制（靠近障礙減速） | `static_map_slice`（或 3D 服務） | 一個節點：沿目前速度方向查前方 ESDF，依距離縮放 `cmd_vel` 上限 | 弱：Nav2 Collision Monitor 的資料來源只有 `LaserScan`、`PointCloud2`、`Range`，沒有距離圖 [S8]；`static_esdf_pointcloud` 是整張 slice 的點雲（視覺化用），不適合直接當 collision monitor 輸入，這點是我讀程式的判斷，沒實測 | 中 | 推測：ESDF 能提供「前方 1 m 內最小距離」這種連續量，比 polygon 閾值平順。驗證：同路線比較 polygon 式 Collision Monitor 與 ESDF 縮放，看停車次數、通過時間；Thor 上量這個節點的延遲 |
| 7 | standoff／停靠點挑選（`amr_runtime/amr_webapp/standoff.py`，目前吃 Nav2 costmap uint8，以 253/254 判斷） | `static_map_slice` | 把 `Costmap(cost, resolution, origin)` 換成距離圖：footprint 取樣點的最小距離 ≥ 邊界，且可選距離最大者 | 弱：沒有官方例子；是我對 `standoff.py` 結構的推論 | 低 | 推測：直接用公尺離距可以選出「離牆最遠的可行 standoff 角度」，不是只能二選一。驗證：用 #80 的既有停靠測試集，比較新舊選出的 pose 最小離距與成功率 |
| 8 | 卡住時的脫困方向 | 2D slice 做有限差分，或 3D 服務的梯度 | 梯度方向 = 遠離最近障礙 | 中：nvblox_torch 軌跡最佳化範例用 ESDF 梯度把軌跡推離碰撞 [S10]；服務回傳梯度 | 低–中 | 推測：沿梯度後退／側移比固定後退更少卡死。驗證：在 sim 製造貼牆卡住的初始狀態，比較固定 backup 與梯度脫困的成功率與耗時 |
| 9 | 探索／frontier | `static_map_slice` vs `pessimistic_static_map_slice` 的差（未知格 +1000 vs −1000），或 occupancy_grid | frontier = 自由格鄰接未知格 | 弱：官方有兩種未知值，但沒找到官方探索範例 | 中 | 注意：導航模式下 nvblox 約 8 秒、3 m 外就忘掉（第 3.4 節），只有 `mapping_mode:=True`（衰減與清除關閉）時才適合。驗證：在 mapping_mode 建圖，檢查未知格鄰接線是否落在真正未探索區 |
| 10 | scene graph 的 free-space 檢查（#112） | 現用：`save_map` 的 TSDF；替代：`get_esdf_and_gradient`（3D 模式）取 node AABB 內的距離 | 判斷 node 舊位置是否變空 | 強：#112 自己量測；中：服務的 AABB 與清除形狀參數可用 | 中 | 推測：換成 ESDF 解決不了 #112，因為 ESDF 由同一份 TSDF 算出，貼牆格的距離仍小於 `FREE_M`；`unobserved_esdf_policy: free` 只改未觀測格。真正要動的是 3.4 節的機制。驗證見 3.4 |
| 11 | 學習式導航的策略輸入 | `static_map_slice` 切成自車中心的 N×N 距離圖（float32，解析度 5 cm） | 固定大小、自車座標、已知單位的幾何通道 | 弱：我查不到任何一手來源讓學習式導航策略直接吃 nvblox ESDF；X-Mobility 與 COMPASS 的搜尋結果沒有提到 ESDF 輸入（第 7 節） | 中 | 推測：距離圖比二值 costmap 資訊多、也比原始深度穩定，適合影子模式的特徵。驗證：錄 slice + 人類／Nav2 動作，離線訓練小模型預測 `cmd_vel`，比較「有／無 ESDF 通道」的動作誤差 |
| 12 | 學習式導航的獎勵／標註（模擬或離線） | nvblox_torch `query_layer`/`query_differentiable_layer`，或錄下的 slice | 沿軌跡的最小離距、近撞事件、可微碰撞代價 | 中：nvblox_torch 的可微 ESDF 查詢是官方功能 [S10]；cuRobo 以它做碰撞代價 [S9] | 中 | 推測：離線把每段實機軌跡對重建地圖算最小離距，當「安全」標籤。驗證：人工挑 20 段近撞與 20 段安全段落，看標籤能否分開 |
| 13 | world model 的特權資訊／幾何監督 | 完整建圖（`mapping_mode:=True`）的 TSDF／ESDF，或錄下的逐幀 slice | 與影像時間對齊的鳥瞰距離圖作為預測目標 | 弱：本 repo 另有 world-model 調查（`world-models-for-amr-navigation.md` 等），沒有一手來源用 nvblox 當監督；我沒有在其他論文確認 | 中 | 推測：slice 是「現成的、與 base_link 對齊的 2.5D 幾何標籤」。驗證：用 slice 當輔助預測頭，看下游規劃誤差是否下降 |
| 14 | bag 中的安全指標與回歸測試 | 錄 `static_map_slice`（與 `/cmd_vel`、TF） | 每個時間點的最小離距、侵入 footprint 的次數 | 強：topic 與訊息格式；函式庫另有 `fuser` 與 rosbag data loader（`fuser_node.cpp`、`rosbag_data_loader.cpp`），可離線重播 | 低 | 資料量估算（推測）：若 slice 約 200×200 格 × 4 byte ≈ 160 KB／筆，10 Hz 約 1.6 MB/s，實際尺寸取決於已配置的區塊範圍，需錄一段量。驗證：錄 60 秒看 bag 大小 |
| 15 | 3D 避障（桌面懸空、橫桿） | 先調 `esdf_slice_max_height`；進階：3D ESDF 服務 | slice 高度帶要涵蓋車高 | 強：參數描述寫明「障礙在 [min,max] 內才算入 2D slice」[S5]；tutorial 說「slice 高度要依相機安裝高度調」[S7] | 低（調參） | 現況 0.04–0.4 m，桌面（常見約 0.7 m）不在範圍內（桌面高度是我的常識，不是量測）。注意：RealSense 視野向前，近處桌面下緣看不到。驗證：在桌子旁錄 bag，對比 `max_height` 0.4 與車高時桌面是否出現在 slice |

### 2.3 3D ESDF 的取捨（swerve、懸空障礙、MPPI）

- 事實：3D ESDF 與 2D slice 在 ROS 節點裡互斥，3D 模式只能用服務或 API 取（見 2.1）。一個 mapper 只有一種 `EsdfMode`（`mapper.h`）。
- 事實：官方的 3D ESDF 計時在 Thor 約 1.0 ms（Replica/Redwood，5 cm voxel，每次 ESDF 更新 [S1]）；沒有 2D vs 3D 的對比數字（第 7 節）。
- 推測：先用 `esdf_slice_max_height` 把 2D slice 的高度帶拉到車高，就能涵蓋大多數懸空障礙，不必換 3D。3D 的價值是「查詢任意 footprint 立體取樣」，但 Nav2 本身是 2D costmap，用不到。驗證：#15。
- 推測：swerve 全向底盤的 MPPI critic 用 ESDF 距離的價值在於側移方向也有連續代價；但目前沒有一手證據證明比膨脹 cost 好（#3）。

### 2.4 `unobserved_esdf_policy`（5.1 新增）

函式庫 v0.0.10：`kIgnore`（預設，維持舊行為）、`kFree`、`kOccupied`；`kFree` 時可再開 `add_negative_truncation_band_sites` 以消除觀測／未觀測交界的 ESDF 不連續 [S4]。ROS 預設 `"ignore"`。對規劃的影響（推測）：`free` 會讓未知區也算可通行，`occupied` 會讓未知區當障礙；導航模式下記憶只留幾秒，使用前需先決定 Nav2 要怎麼看未知區。驗證：在 sim 切三種值，看未知區附近規劃行為。

## 3. 其他功能對這台 AMR 的價值

### 3.1 人員與動態物體（含跟人走 #32）

事實：
- people_segmentation：PeopleSemSegNet 切出人，人獨立成佔據層，佔據機率向 0.5 衰減；離開視野後最終變成未知 [S6]。
- people_detection：PeopleNet 框 [S7]。
- dynamic：任何會動的物體，不分類別；需要準確位姿 [S6]。
- 單相機與多 RealSense 都有 people／dynamics 範例（`realsense_dynamics_example.rviz`、`multi_realsense_people_*_example.rviz` 等）。
- 官方延遲：dynamics 在 Thor 約 0.8–1.4 ms／次（不含 segmentation 網路）[S1]；segmentation／detection 網路另跑 TensorRT，官方文件沒給 Thor 的數字（第 7 節）。
- 文件沒有任何一處說 nvblox 輸出行人的速度或追蹤 ID。nvblox 的輸出只有佔據／距離圖與 mesh。
- `#32`（本 repo 的跟人走 spec）決定「不使用 nvblox」，用 YOLO + ByteTrack。

推測與驗證：
- 價值一：行人不會在靜態 TSDF 與 costmap 留下殘影（走過的人在 costmap 變成幽靈障礙），Nav2 對行人的反應「更乾淨」而不是「更聰明」。驗證：在人流走廊錄 bag，比較 static 模式與 dynamic 模式下 costmap 的殘影格數與重規劃次數。
- 價值二：對 #32 沒有直接幫助（沒有追蹤）。可能的間接用途：把 `combined_map_slice` 當 follow 的「停止型障礙」來源，目標人本身需另外排除；沒有一手來源做過。驗證：follow 時目標人是否被當成前方障礙把車停住。
- 成本：Thor 上同時有 vLLM 與 C-RADIOv4，額外的 segmentation 網路與動態層會增加 GPU 競爭；沒有官方數字，需自己量（第 5 節實驗 C）。
- 風險：dynamic 模式依賴位姿準確；我們定位是 NDT 的 map→odom，odom 漂移與 NDT 跳變都會讓靜態物被誤判成動態（推測，依 [S6] 對位姿的要求推論）。

### 3.2 LiDAR 與多相機

2D LiDAR：
- 事實：節點只訂 `sensor_msgs/PointCloud2`（`nvblox_node.cpp` 的 `pointcloud_sub_`）；LiDAR 模型是以 `lidar_width × lidar_height` 與垂直 FOV 做球面投影的 range image（函式庫 `core_library_sensors.rst`）；官方範例是 Ouster OS1（`tutorial_os1`）、參數註解提到 VLP16、Hesai PandarXT32；原始碼與文件搜尋 `LaserScan`、「2D lidar」都沒有命中。
- 推測：2D 掃描只有一圈，`lidar_height = 1` 時垂直投影公式裡的 `N_α − 1` 會是 0，行為未定義；官方沒支援。驗證：想硬試的話，把 `LaserScan` 轉成 1 排 `PointCloud2`、設 `lidar_height: 1`，看 `lidar_image` 是否正常；不建議投入，因為我們 2D LiDAR 已經進 Nav2 的 `vanjee_layer`。
- 另一個可行方向（推測）：用 LiDAR 當 nvblox 之外的幾何真值，離線比對 nvblox 的 ESDF slice（第 3.6 節的標註用途）。

多相機：
- 事實：`num_cameras` 與 `multi_realsense_emitter_synchronizer`、`realsense_splitter`；函式庫 v0.0.7 說 Orin 上最多 4 台 [S4]；我們的 fork 已經不用 realsense_splitter（`LOCAL_MODS.md`）。
- 價值：已在用，沒有新增。

### 3.3 3D ESDF、mesh

見第 2 節。mesh：事實上 `~/mesh` 供 RViz，`~/save_ply` 存 PLY；`FlatMeshIntegrator`（v0.0.10）加快 mesh 更新 [S4]。對 AMR 的價值（推測）：給 scene graph／web 介面畫 3D 場景、離線重建比對，沒有導航價值。Thor 上 mesh 約 0.8–1.4 ms／次 [S1]。

### 3.4 #112：物體搬走後 TSDF 沒變 free 的可能機制

先講我讀到的，再講沒驗證的：

已確認的行為（原始碼）：
1. 離牆小於門檻的格子不可能讀成 free。#112 內部量測也這樣說（FREE_M = 0.1，離牆 10 cm 內不會讀成 free）。TSDF 以截斷距離 4 voxel = 20 cm 為上限，表面附近的值天生小。
2. `projective_tsdf_integrator_impl.cuh` 的更新規則：
   - 深度 ≤ 0（無效像素）直接略過；只有 `invalid_depth_decay_factor >= 0` 才會把該 voxel 權重乘上該係數。我們 `nvblox_base.yaml` 設 `-1`，等於停用（RealSense 在反光、細物邊緣、遠處的洞不會把舊 voxel 清掉）。
   - voxel 在新表面「後方」超過截斷距離的不更新（`voxel_to_surface_distance < -truncation`）。
   - 融合是加權平均，權重上限 `projective_integrator_max_weight = 5`。
   - 函式庫另有 `projective_dynamic_tsdf_integrator_discrepancy_threshold_m`：已有權重的 voxel 若與新深度差超過門檻就整個歸零（直接針對「物體被搬走」設計），預設 −1（停用）。我在 5.1 的 ROS 原始碼裡搜尋，只有 `invalid_depth_decay_factor` 被暴露成 ROS 參數，這個 discrepancy 參數沒有（`mapper_initialization.cpp`）。要用必須改 ROS 層或改走 nvblox_torch／C++。
3. 距離（最大整合距離）：`projective_integrator_max_integration_distance_m`，我們的 realsense_common 覆寫為 3.0 m。超過 3 m 的舊物位置根本不會被新幀整合，只能靠衰減消失。
4. 衰減：每 `decay_tsdf_rate_hz`（5 Hz）把「不在最後一幀視野內的區塊」的權重乘以 `tsdf_decay_factor`；權重低於 `tsdf_decayed_weight_threshold`（0.001）的區塊被回收（`decay_integrator_deallocate_decayed_blocks: true`）；`tsdf_set_free_distance_on_decayed: false`，所以衰減完的格子是「未觀測」，不是「free」。（`nvblox_node.cpp` 的 `decayTsdf()` 呼叫 `decayTsdfExcludeLastView`。）

計算（推測，以我們 fork 的參數代入，沒量測）：
- 以上面確認的設定（realsense_common 覆寫 `tsdf_decay_factor: 0.8`、`esdf_integrator_min_weight: 0.4`、5 Hz、權重上限 5）：不在視野內的 voxel 權重從 5 衰減到 < 0.4 約 12 次 tick（約 2.4 s），到 < 0.001 約 39 次（約 8 s）。ESDF 只用權重 ≥ 0.4 的 voxel，所以「約 3 秒就忘掉」與 SCENE_GRAPH.md 的說法吻合。
- 以 `inverse_square_tsdf_distance_penalty` 加權（`nvblox_base.yaml` 設定）：當新表面離舊 voxel 超過 20 cm（舊物搬走、後面是遠牆時就是這種情況），`computeTsdfDistancePenalty` 回傳 0.1，權重變成 `0.1 / z²`。在 z = 2 m、已有權重 5 的 voxel，每一幀只把距離往目標移動約 0.5%（0.025 / 5.025）；從約 0 到 `FREE_M` = 0.1（目標 +0.2）約需 140 幀，30 fps 下約 4–5 s；z = 3 m 約需 310 幀、10 s 以上。dynamics 範例把 weighting 設成 `constant`（`nvblox_dynamics.yaml`）。

候選機制（全部是推測；#112 自己的假設是「cell 含總是讀成表面的格子」，內部量測已部分證實為貼牆）：

| 機制 | 依據 | 驗證方式 |
|---|---|---|
| A. 距離懲罰加權讓 voxel 翻成 free 很慢 | 上面計算 | 在 sim 重播 B1 run，把 `projective_integrator_weighting_mode` 改 `constant` 或把 `max_weight` 降到 1–2，看 gone 偵測率 |
| B. 舊物位置超過 3 m 沒被整合，只能等衰減變成未知而非 free | 參數與衰減規則 | 統計 #112 的 9 個物體舊位置到相機距離；與「是否讀成 free」做對照 |
| C. RealSense 無效深度像素不清除舊 voxel（`invalid_depth_decay_factor: -1`） | 整合器規則 | 設 0.8（dynamics 範例值），比較偵測率與誤報（A2 對照組） |
| D. 沒啟用函式庫已有的「差異即歸零」 | `projective_dynamic_tsdf_integrator_discrepancy_threshold_m` | 需要小改 ROS 參數宣告後在 sim 測；風險是靜態場景雜訊造成誤清除 |
| E. 貼牆物體舊格子距離 < `FREE_M`，與 #112 已量到的現象一致 | #112 內部量測 | 只判斷離其他表面 > `FREE_M` 的格子（#112 已列為待試） |
| F. dynamic 模式的高信心 free space 層（`min_duration_since_occupied_for_freespace_ms` 等）專門處理「曾佔據、現在空」 | [S6]；`nvblox_dynamics.yaml` | 開 `mapping_type: dynamic` 重跑 B1，看 `dynamic_*` 輸出是否在舊位置標出變化；注意它的輸出是佔據層，不是「這格 free」的直接布林 |

### 3.5 長期地圖（存／讀、多次建圖、與 NDT 對齊）

事實：
- 服務 `~/save_map`、`~/load_map` 以 layer cake 存讀整張地圖；`after_shutdown_map_save_path` 關閉時存（我們因 #62 改用 `save_nvblox_occupancy_map.py`，見 `LOCAL_MODS.md`）。
- 建圖用 `mapping_mode:=True`（`nvblox.launch.py` 把 `map_clearing_radius_m` 設 −1、`decay_tsdf_rate_hz` 設 0，即不清除不衰減）。
- 函式庫的圖是在 nvblox 自己的 `global_frame` 下，不含對 NDT map 的對齊資訊；`LOCAL_MODS.md` 的做法是「每次從同一個實體位置開機」。

推測與驗證：
- 這種對齊仰賴開機位置一致，NDT 的 map→odom 若與 nvblox 的 odom 起點不同就會錯位。更穩的做法（推測）：存圖時一併存當時的 map→odom TF，載入時套用。驗證：同一張圖在兩個不同起點重載，疊 NDT 的 2D 地圖看偏移量。
- 長期地圖的價值對導航有限（NDT 已經負責全域），但對 scene graph 與學習式模型標註（3.6）有用：離線建出完整 TSDF 當幾何真值。

### 3.6 學習式導航、world model、自動標註

- 事實：官方沒有把 nvblox 輸出餵給學習式策略的範例；搜尋 X-Mobility／COMPASS 沒有命中 ESDF 輸入（第 7 節）。官方有的是：nvblox_torch 的零複製 GPU 查詢與可微 ESDF（軌跡最佳化範例）[S10]、cuRobo 以 nvblox 做碰撞世界與 MPPI 反應式控制 [S9]。
- 影子模式用途（推測）：
  1. 輸入通道：自車中心的距離圖裁切（第 2.2 表 #11）。
  2. 標註：沿實機軌跡的最小離距與近撞事件（#12），不需人工。
  3. 特權資訊：訓練時用建圖模式的完整 TSDF／ESDF 當地面真值，部署時不用（#13）；這與 nvblox 無關的做法相比的優勢是現成、同座標系。
  驗證都在第 2.2 表對應列。
- 限制：nvblox 為導航設計，導航模式下只保留近處幾秒；要當標註來源必須在錄資料時另開 `mapping_mode:=True`，或離線用 `fuser` 重播 bag 建圖（`fuser_node.cpp`、`rosbag_data_loader.cpp` 存在，但我沒有實測可用於我們的 bag 格式）。

### 3.7 與 C-RADIO 特徵結合做 3D 語意地圖（簡列，C-RADIO 端另有筆記）

| 做法 | 性質 | 出處 |
|---|---|---|
| nvblox_torch `RadioFeatureExtractor` + `Mapper.add_feature_frame(feature_frame, pose, intrinsics)`，特徵存在 `FeatureLayer`，可出特徵 mesh；特徵須 float16 contiguous；範例用的是 AM-RADIO；官方註明範例 >10 GB GPU 記憶體 | 官方 | `release-notes.md` v0.0.8；`torch_examples_deep_features.rst` |
| 官方限制：特徵重建「特別吃記憶體」，這是「在 3D voxel 存長特徵」的根本限制；nvblox_torch 尚不支援動態模式 | 官方 | `limitations.rst` |
| ROS 層（isaac_ros_nvblox 5.1）沒有特徵整合：`nvblox_ros` 原始碼搜尋 `feature` 無命中 | 我的搜尋結果 | `nvblox_ros/src`、`include` |
| AMR repo 的自製 scene graph（C-RADIOv4 特徵進節點、nvblox 只做反證） | AMR repo | `amr-g7-plus-thor@a03814e:docs/SCENE_GRAPH.md` |
| 第三方（Khronos、Clio 等） | AMR repo 已有調查，這裡不重複 | `docs/SCENE_GRAPH.md` 與 `amr-g7-plus-thor@a03814e:docs/research/clio.md` |

推測：以 5 cm voxel、C-RADIOv4 SO400M 的特徵維度（沒查官方維度數字）逐 voxel 存特徵，記憶體會比 Thor 上已有 vLLM + C-RADIO 的剩餘預算大很多；現有的「特徵存在節點上」的做法比較省。驗證：用 nvblox_torch 在小場景（一張桌子）跑特徵重建，量 GPU 記憶體，外推到整個辦公室。

## 4. Jetson Thor／Orin 的官方效能數字

來源：isaac_ros_nvblox 文件與 README 的「Performance」表 [S1]；Replica／Redwood 資料集、5 cm voxel、每個函式每次呼叫的時間。表中 Thor 與 Orin 數字：

| 函式 | Replica：AGX Thor | Replica：AGX Orin | Redwood：AGX Thor | Redwood：AGX Orin |
|---|---|---|---|---|
| TSDF | 0.4 ms | 0.8 ms | 0.2 ms | 0.5 ms |
| Color | 0.8 ms | 1.1 ms | 0.6 ms | 0.8 ms |
| Meshing | 1.4 ms | 2.3 ms | 0.8 ms | 0.9 ms |
| ESDF | 1.0 ms | 1.7 ms | 1.0 ms | 1.5 ms |
| Dynamics | 1.4 ms | 2.0 ms | 0.8 ms | 1.2 ms |

其他官方數字：
- 相機需求：最低 30 Hz、jitter ±2 ms、雙目之間偏移 ±100 µs [S1]。
- 函式庫 v0.0.7：Orin 上 1 cm voxel、8 m³ 工作空間、深度整合 30 Hz；最多 4 台 RealSense（Orin）[S4]。
- nvblox 論文：表面重建最多 177×、距離場計算最多 31× 的加速（相對於「現有技術」，我只讀到摘要）[S11]。
- 官方沒有給：整體 GPU 使用率、記憶體用量（`limitations.rst` 只說記憶體隨體積成長、隨解析度立方成長）、各模式（people、dynamic、3D ESDF、LiDAR）在 Thor 上的整體成本、多相機在 Thor 上的數字（第 7 節）。唯一的記憶體數字是深度特徵範例 >10 GB GPU（nvblox_torch，非 ROS 路徑）。

## 5. 比較表

證據強度：強 = 官方文件／原始碼直接說；中 = 部分直接、部分推論；弱 = 主要是我的推測。成本是相對於現狀的增量（推測，除非有出處）。

| 功能 | 目前是否已用 | 對 AMR 的價值（推測居多） | 成本 | 證據強度 |
|---|---|---|---|---|
| static_tsdf + 2D ESDF → Nav2 costmap | 已用 | 基礎避障 | Thor 每次 ESDF 約 1 ms [S1] | 強 |
| 非二值 costmap（`convert_to_binary_costmap: False`） | 否 | 軌跡離障礙更遠、較少貼邊 | 幾乎零（改設定） | 強（存在）／弱（效益） |
| 拉高 `esdf_slice_max_height` | 否（0.4 m） | 看到桌面懸空障礙 | 零 | 強（參數語意）／弱（效益） |
| 3D ESDF（`esdf_mode: 3d`） | 否 | 立體 footprint 檢查；但與現有 Nav2 layer 互斥 | 官方 ESDF 同量級（約 1 ms）；但要新消費者 | 強（介面）／弱（效益） |
| ESDF 梯度（服務／nvblox_torch） | 否 | 脫困方向、可微代價 | 低–中 | 中 |
| 自訂 MPPI critic 吃 ESDF | 否 | swerve 側移的連續代價 | 中（寫外掛） | 中（cuRobo 先例）／弱（效益） |
| ESDF 當學習式策略輸入／標註／特權資訊 | 否 | 影子模式的特徵與自動標註 | 中（錄 slice、訓練） | 弱 |
| bag 內最小離距當安全指標 | 否 | 無人工的近撞偵測與回歸測試 | 低 | 強（topic）／中（做法） |
| dynamic 模式 | 否 | 減少行人／搬動物體殘影；可能改善 #112 | 官方 dynamics 約 1–1.4 ms [S1]；依賴位姿 | 中 |
| people_segmentation／people_detection | 否 | 行人不進靜態圖；對 #32 無直接幫助 | 另跑 TensorRT 網路，Thor 數字查不到 | 中（功能）／弱（效益） |
| 3D LiDAR 整合 | 否（無 3D LiDAR） | 本機是 2D LiDAR，不適用 | — | 強（只支援 3D） |
| 多相機 | 已用 | — | 官方 Orin 最多 4 台 | 強 |
| `save_map`／`load_map` 分次建圖 | 已用 | 長期地圖 | 低 | 強 |
| 與 NDT 地圖對齊（存 map→odom） | 否 | 避免錯位 | 低 | 弱 |
| 函式庫的 discrepancy 清除（#112 機制 D） | 否（ROS 未暴露） | 直接處理「物體搬走」 | 中（改 ROS 參數宣告） | 中（原始碼）／弱（效益） |
| `unobserved_esdf_policy`（5.1） | 否 | 控制未知區在 ESDF 的意義 | 低；需 5.1 | 強（存在）／弱（效益） |
| nvblox_torch RADIO 特徵層 | 否 | 3D 語意地圖 | 高：>10 GB GPU 的官方範例 | 強（存在）／弱（Thor 可行性） |
| mesh／ply | 有（RViz） | 視覺化 | 約 1 ms | 強 |

## 6. 建議先試的項目與最小驗證實驗

### 試 1：錄 ESDF slice，離線算最小離距與近撞標籤

為什麼先做：成本最低、為學習式模型影子模式收資料直接有用（第 2.2 表 #12、#14），且不改任何執行時行為。
最小實驗：
1. 在現有流程多錄 `/nvblox_node/static_map_slice`（以及 `/cmd_vel`、TF、現有影像）60–120 秒，量 bag 大小。
2. 離線：對每個時間點用 `standoff.py` 的 `footprint_samples` 取樣 footprint，查 slice，輸出最小離距的時間序列。
3. 成功標準：人工標出的 10 次近撞／貼牆通過，最小離距 < 某一閾值（閾值由資料決定）且能與 10 段安全通過分開；若分不開，表示 slice 解析度或高度帶不足，再看是否要試 2。

### 試 2：切換非二值 costmap 並拉高 slice 高度帶

最小實驗（sim 或 bag 重播，兩個變因分開跑）：
1. A：`convert_to_binary_costmap: False`，其餘不變。B：`esdf_slice_max_height` 從 0.4 改到車高（先用實測車高；我沒有數字）。
2. 同一組路線（窄門、貼牆、桌邊）各跑 5 次，指標：最小離距分布、MPPI 失敗或 recovery 次數、抵達時間、`cmd_vel` 角加加速度。
3. 風險：非二值 + Nav2 的 InflationLayer 疊加會讓 cost 偏高，可能讓窄門過不去；需配合調 `inflation_radius`。

### 試 3：在 sim 重播 #112 的 B1 run，掃 weighting／invalid depth／dynamic

最小實驗：
1. 用 #112 已有的資料（`datasets/s106/b1/keyframes.pkl` 與對應 nvblox 重放；若沒有原始 bag，需要重錄）。
2. 單變因：(a) `projective_integrator_weighting_mode: constant`；(b) `max_weight` 降為 2；(c) `projective_tsdf_integrator_invalid_depth_decay_factor: 0.8`；(d) `mapping_type: dynamic`。
3. 指標：gone 偵測 9 個中抓到幾個、A2 靜態對照組的誤報數（#112 已說放寬門檻會讓誤報比抓到更快增加，所以誤報是主要看的）。
4. 先確認 specialization 的覆寫是否真的套用：`ros2 param get /nvblox_node static_mapper.tsdf_decay_factor`（預期 0.8）。

不建議現在投入：2D LiDAR 進 nvblox、ROS 層的 RADIO 特徵層、people segmentation（與 #32 不相干，Thor GPU 資源已緊）。

## 7. 查不到或一手來源互相矛盾

1. 5.1 是否支援 ROS 2 Jazzy：文件與 quickstart 全部寫 Lyrical（`ros-lyrical-isaac-ros-nvblox`）[S1][S5]；更新表寫過「2025-10-24 ROS 2 Jazzy support」，但那是更早版本的敘述；release-5.1 的原始碼裡我沒找到 Jazzy 的相容性聲明。要升級前須自行試 build。
2. 5.1 發布日期兩個一手來源不同：文件更新表 2026-11-16，GitHub release 頁 18 Nov [S1][S3]（可能是 tag 與發布的時間差，沒驗證）。
3. `projective_tsdf_integrator_invalid_depth_decay_factor` 預設值矛盾：官方參數頁寫預設 0.8 [S5]；函式庫原始碼的預設是 −1.0（停用）（`projective_integrator_params.h`），我們的 `nvblox_base.yaml` 也是 −1.0；`nvblox_dynamics.yaml` 才設 0.8。以原始碼為準。
4. 官方參數頁另有幾個預設值與 yaml 不同（例如 `free_region_occupancy_probability` 頁面寫 0.3，`nvblox_base.yaml` 寫 0.45；`occupied_region_occupancy_probability` 頁面 0.7，yaml 0.55）：可能是文件頁列的是函式庫預設、yaml 是範例覆寫，沒有再核對。
5. release notes：Isaac ROS 5.x 的 release 頁只有 merge commit 標題，沒有功能說明 [S3]；4.5、4.6、5.0 之間的差異我沒有逐一比對，只 diff 了 4.4 與 5.1 兩個端點。函式庫 4.4 釘的 commit（`3f42b210`）與 v0.0.9／v0.0.10 的對應也沒逐 commit 查證。
6. 沒有官方數字：整體 GPU 使用率與記憶體用量（ROS 路徑）；people segmentation／detection 網路在 Thor 上的耗時；LiDAR、多相機、3D ESDF 在 Thor 上的整體成本；2D 與 3D ESDF 的對比。（官方只給每個函式的 ms 表。）
7. 沒有一手來源：學習式導航策略（X-Mobility、COMPASS 等）直接吃 nvblox ESDF（搜尋結果沒有提到，僅是搜尋摘要，我沒有讀 X-Mobility 或 COMPASS 全文）；以 nvblox 當 world model 訓練的幾何監督；基於 nvblox ESDF 的 frontier 探索。
8. `docs/technical_details` 轉述動態偵測來自 Dynablox（Schmid et al., RA-L 2023）；我沒有讀該論文原文，動態偵測的演算法細節只引到 [S6]。
9. 2D LiDAR 是否能硬接：只能說官方沒有支援、原始碼沒有 `LaserScan` 介面；「1 排 PointCloud2 會怎樣」是我從投影公式推出的，沒實測。
10. `SwerveSteeringCritic` 不在我檢查的 Nav2 MPPI critic 清單內，來源不明（可能是自訂或較新的 Nav2 版本）；`vanjee_layer` 的實際內容沒讀。
11. cuRobo 與 nvblox 的關係只讀了 cuRobo 的 v0.7.6 文件頁（機械手臂用途）[S9]；另有一篇 2026 年 cuRoboV2 論文（arXiv 2603.05493）自稱其距離場比 nvblox 快、不需要 TSDF/ESDF 解析度相同，我只見到搜尋摘要，沒讀原文，不採用其數字。
12. nvblox 的 `people_*` 與 `human_with_*` mapping_type 在參數頁只列名稱，沒有行為說明；`nvblox_human_node` 的細節沒查到。

## 出處

- [S1] Isaac ROS Nvblox 文件首頁（功能、更新表、效能表、平台）：https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_nvblox/index.html
- [S2] isaac_ros_nvblox 原始碼：https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_nvblox ，我 clone 了 `release-4.4` 與 `release-5.1` 分支做 diff；檔案路徑如 `nvblox_ros/src/lib/nvblox_node.cpp`、`nvblox_msgs/srv/EsdfAndGradients.srv`、`nvblox_msgs/msg/DistanceMapSlice.msg`、`nvblox_nav2/src/nvblox_costmap_layer.cpp`、`nvblox_examples/nvblox_examples_bringup/config/nvblox/nvblox_base.yaml` 與 `specializations/`
- [S3] GitHub releases：https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_nvblox/releases
- [S4] nvblox 函式庫：https://github.com/nvidia-isaac/nvblox （`public` 分支，commit 5bd2d73，2026-10-23）；`release-notes.md`、`CHANGELOG.md`、`docs/pages/*.rst`、`nvblox/include/nvblox/integrators/**`（`projective_integrator_params.h`、`tsdf_decay_integrator_params.h`、`esdf_integrator_params.h`、`internal/cuda/impl/projective_tsdf_integrator_impl.cuh`、`internal/impl/weighting_function_impl.h`）、`nvblox/include/nvblox/mapper/mapper.h`、`nvblox_torch/nvblox_torch/mapper.py`
- [S5] Isaac ROS Nvblox 參數頁：https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_nvblox/isaac_ros_nvblox/api/parameters.html
- [S6] Nvblox 技術細節頁：https://nvidia-isaac-ros.github.io/concepts/scene_reconstruction/nvblox/technical_details.html
- [S7] RealSense 教學（people segmentation／detection／dynamic）：https://nvidia-isaac-ros.github.io/concepts/scene_reconstruction/nvblox/tutorials/tutorial_realsense.html
- [S8] Nav2 原始碼：https://github.com/ros-navigation/navigation2 （`nav2_mppi_controller/src/critics/obstacles_critic.cpp`、`nav2_collision_monitor/README.md`、`nav2_smac_planner/README.md`，`main` 分支，2026-12-09 讀取）
- [S9] cuRobo「Using with Depth Camera」：https://nvlabs.github.io/curobo/v0.7.6/get_started/2d_nvblox_demo.html
- [S10] nvblox_torch 軌跡最佳化範例：函式庫 `docs/pages/torch_examples_gradients.rst`（同 [S4]）
- [S11] nvblox 論文：https://arxiv.org/abs/2311.00626 （只讀摘要）
- 本 repo（`origin/main`，唯讀）：`amr_runtime/amr_ws/src/nvblox_examples_bringup/{LOCAL_MODS.md, config/nvblox/nvblox_base.yaml, config/nvblox/specializations/*.yaml, config/navigation/carter_nav2.yaml, launch/perception/nvblox.launch.py}`、`amr_runtime/amr_ws/src/amr_nav/param/nav_ndt.yaml`、`amr_runtime/amr_webapp/standoff.py`、`docs/SCENE_GRAPH.md`；GitHub issue #112（`chenyuting3077/amr-g7-plus-thor`）與 #32
