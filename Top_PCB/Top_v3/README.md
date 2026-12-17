# Top v3 紧凑候选

本版按原版铜图重排，之前的新增换层孔和大环形耳片已经移除。

- 四个 M2 耳孔中心仍在 Ø30 mm 分度圆上，成品孔 Ø2.20 mm，耳宽 3.20 mm，铜环外径 Ø2.80 mm。
- 主圆铜区直径约 Ø21.34 mm，四个耳片从圆边直接伸出。没有连续大外环。
- `RECOVERED_NET_001` 从左下侧半孔沿底层就近接入原 001 叉指。
- `RECOVERED_NET_004` 从左上侧半孔沿顶层就近接入原 004 铜区。
- 没有为这两根引线新增换层孔。保留原板已有的一个 Ø0.29972 mm 层间孔。
- 主体半径 9 mm 内两个电极面积变化均为 0。
- 新工程已导入 EasyEDA Pro 工程 `CoinFT_Top_v3`，工程 UUID `797de39d7b46072d3e81f54cf7d0d7af91698e8903bdaa2f1b0addbf6e5f96d6`。现场保存返回 `saved:true`，Gerber ZIP 校验通过。
- 现场 DRC 返回 5 项。包括原有 0.30 mm 小孔尺寸规则、出口到板框及两个出口的 0.15 mm 级边界间距。生产前需在 JLC 工艺规则下确认出口位置。

原版与本版同尺度对照见 [原版与新版同尺度.png](原版与新版同尺度.png)，制造文件见 [CoinFT_Top_v3_Gerber_review.zip](CoinFT_Top_v3_Gerber_review.zip)，现场回读见 [live.json](live.json)，DRC 见 [DRC.json](DRC.json)。
