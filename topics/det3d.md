# 3D 偵測與分割（點雲骨幹、3D 偵測、語意／實例分割）

## 在解決的問題

- 點雲骨幹：在大場景上兼顧準確與速度，並靠自監督或 2D 基礎模型蒸餾減少 3D 標註。
- 開放詞彙 3D 偵測與實例分割：3D 標註少，靠 2D 基礎模型（CLIP、SAM）的結果提升到 3D。
- 物件位姿與形狀：從點雲或單張影像估計物件 6D／9D 位姿。

## 最新論文

| 日期 | 論文 | 機構 | 重點 | 數據 | 程式碼 | 來源 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12 | [Group-Splat](https://arxiv.org/abs/2612.41358) | 未確認 | 3DGS 實例分割：多視角 2D pseudo-label 的實例 ID 互相矛盾時，高斯特徵難收斂；改以沿射線一致的量化高斯特徵，緩解 α-blending 下同一像素混合多個實例的問題 | | 未公開 | AAAI 2027 |
| 2026-12 | [Splat in Place (SIP)](https://arxiv.org/abs/2612.32879) | 未確認 | 點雲分割導向的 3DGS 重建：每點初始化一個高斯並保留身分，重建時就建立點與高斯對應，再用高斯支撐範圍做鄰域聚合 | | 未公開 | ICLR 2027 |
| 2026-12 | [AMGF3D](https://arxiv.org/abs/2612.32854) | 未確認 | 室內 RGB-D 3D 偵測的選擇式融合：依局部 3D 脈絡逐體素加權多尺度影像特徵，並以門控調節投影影像證據，降低深度不連續與對齊誤差的影響 | | 未公開 | BMVC 2026 |
| 2026-12 | [CrossSeg3D](https://arxiv.org/abs/2612.10305) · [專案頁](https://enzezhu2001.github.io/CrossSeg3D) | 未確認 | 跨機體的線上 3D 實例分割：把實例演化寫成非線性時空狀態估計，處理不同感測器造成的尺度差異與物件移動造成的記憶錯位，室內外通用 | | 未公開 | AAAI 2027 |
| 2026-10 | [F2G-Pose](https://arxiv.org/abs/2610.31623) · [專案頁](https://jrryzh.github.io/F2G-Pose/) | Fudan Univ. / Shanghai Innovation Institute | 凍結 RADIO 基礎特徵抬升到局部點雲，單次 feed-forward 同時預測類別層級位姿、尺寸與補全形狀 | SOPE、ROPE 達 SOTA（作者自報）；位姿推論 28 FPS | [GitHub](https://github.com/jrryzh/F2G-Pose) | NeurIPS 2026 |
| 2026-09 | [Co-3DGT](https://arxiv.org/abs/2608.19973) | UESTC / SUTD / Hainan | 開放詞彙 3D 偵測在物件發現階段做共同蒸餾，訓練階段用雙重引導降低不準的框與語意的影響 |  | [GitHub](https://github.com/shangboyuan/Co-3DGT) | ECCV 2026 |
