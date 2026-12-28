# 3D 場景重建（feed-forward、SfM、3DGS／NeRF）

## 在解決的問題

- feed-forward 重建：不跑 SfM 優化，一次前向得到相機與幾何；挑戰在大規模與串流輸入。
- 傳統 SfM 的速度與穩健度：全域最佳化、位姿圖初始化。
- 3D 表示：3DGS 取代 NeRF，可即時渲染；表面品質與無位姿輸入仍在改進。
- 動態場景：同時重建幾何、運動與相機。

## 最新論文

| 日期 | 論文 | 機構 | 重點 | 數據 | 程式碼 | 來源 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12 | [AMPS](https://arxiv.org/abs/2612.40857) · [專案頁](https://humansensinglab.github.io/amps/) | 未確認 | 不再全場景只用單一種 splatting 圖元：訓練中依局部幾何與外觀（高光、深度、可見度、邊緣）在高斯、Beta、三角形圖元間自適應重新分配，單次 rasterization 渲染所有圖元 | 室內外場景上持平或優於現有方法（作者自報） | 未公開 | 3DV 2027 |
| 2026-12 | [DMap](https://arxiv.org/abs/2612.35478) | 未確認 | 從凍結的多視角基礎模型潛在特徵取得稠密對應，並以規則 2D 像素網格上的視角圖做高效稠密 bundle adjustment，補回直接回歸丟失的次像素幾何約束 | | 未公開 | ICLR 2027 |
| 2026-12 | [SensitiveSplat](https://arxiv.org/abs/2612.21270) · [專案頁](https://badrinaths.github.io/SensitiveSplat/) | 未確認 | feed-forward 3DGS 的高斯數隨輸入視角數增加而冗餘：以渲染敏感度分數挑出低貢獻高斯做剪枝，加自蒸餾保持品質，不需逐場景優化即可連續調整圖元預算 | 多資料集與剪枝比例下 PSNR 最多高出前作 3 dB，渲染快 2.4 倍（作者自報） | 未公開 | AAAI 2027 |
| 2026-11 | [WildAnySplat](https://arxiv.org/abs/2611.31023) · [專案頁](https://wildanysplat.github.io/) | Huawei Noah's Ark Lab | 師生框架：教師看乾淨影像、學生看含遮擋物與光照變化的野外影像，學出一致的 feed-forward 3DGS 表示 | | 未公開 | SIGGRAPH Asia 2026 |
| 2026-11 | [MoGe-4D](https://arxiv.org/abs/2611.32198) · [專案頁](https://microsoft.github.io/MoGe-4D) | USTC / Microsoft Research / UCAS / Tsinghua | feed-forward 以成對的 allocentric、egocentric 動態點圖查詢統一幾何與運動，context encoder 快取全域特徵、輕量 query encoder 解碼稠密點圖 | | 未公開 | arXiv |
| 2026-11 | [Anchor3R](https://arxiv.org/abs/2606.05035) | UCAS / Horizon Robotics / HKUST | 以當前幀為座標中心預測視窗相對位姿與局部幾何，重疊預測組成相對位姿圖，做線上更新與含回環的運動平均 | 只用 48 幀訓練，可處理超過 10,000 幀串流且 GPU 記憶體有界 | [GitHub](https://github.com/polar-explorer/Anchor3R) | CoRL 2026 |
| 2026-10 | [ACE-Zero + PGO](https://arxiv.org/abs/2610.35501) · [專案頁](https://eldentse.github.io/visual_localization_pgo_public/) | dConstruct Robotics / NUS | 在 ACE-Zero 上加 pose graph optimization，由預測的 scene coordinate 取相對位姿，並以對極與光流一致性估信心來抑制錯誤修正 |  | 未公開 | CVPR 2026 |
| 2026-09 | [FILT3R](https://arxiv.org/abs/2603.18493) | KAIST | 串流重建的狀態更新改用 token 空間的 Kalman 式增益，免訓練即可外掛，改善長序列穩定度 |  | [GitHub](https://github.com/jinotter3/FILT3R) | ECCV 2026 |
| 2026-09 | [OVGGT](https://arxiv.org/abs/2603.05959) · [專案頁](https://vaisr.github.io/OVGGT/) | NTU / NTUST | 壓縮 KV cache 並保護座標關鍵 token，免訓練把串流 VGGT 的記憶體與計算量壓到固定額度 |  | [GitHub](https://github.com/VAISR/OVGGT) | ECCV 2026 |
| 2026-04 | [Feed-forward 3D scene modeling survey](https://arxiv.org/abs/2604.14025) · [專案頁](https://ff3d-survey.github.io) | Zhejiang / NTU / Monash / ETH / Tübingen | feed-forward 3D 重建綜述，涵蓋 Point3R、IncVGGT、ZipMap 等串流／增量版本 |  | [GitHub](https://github.com/ziplab/Awesome-Feed-Forward-3D) | arXiv |
| 2026-02 | [LongStream](https://arxiv.org/abs/2602.13172) · [專案頁](https://3dagentworld.github.io/longstream/) | Horizon Robotics / CSU / ZJU | 快取一致訓練加定期刷新，抑制超長序列的注意力偏差，達到公里級公制尺度串流重建 | 18 FPS | [GitHub](https://github.com/3DAgentWorld/LongStream) | CVPR 2026 |
| 2026-02 | [VGG-T³](https://arxiv.org/abs/2602.23361) · [專案頁](https://research.nvidia.com/labs/dvl/projects/vgg-ttt) | NVIDIA / Toronto | 大規模離線 feed-forward 重建 |  | [GitHub](https://github.com/nv-dvl/vgg-ttt) | CVPR 2026 |
| 2026-01 | [V-DPM](https://arxiv.org/abs/2601.09499) | Oxford VGG | 把 VGGT 延伸到動態點雲圖，同時恢復動態深度與每個點的 3D 運動 |  | [GitHub](https://github.com/eldar/vdpm) | arXiv |
| 2025-11 | [AMB3R](https://arxiv.org/abs/2511.20343) · [專案頁](https://hengyiwang.github.io/projects/amber) | UCL | feed-forward 公制尺度重建 + 稀疏體素後端，不微調即可延伸到 VO／SLAM |  | [GitHub](https://github.com/HengyiWang/amb3r) | CVPR 2026 |
