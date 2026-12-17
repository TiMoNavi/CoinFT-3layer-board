# Middle PCB 无芯片感应盘

用嘉立创 EDA 专业版打开 [CoinFT_Disc_L4_L3_8Blind_20261109.epro2](CoinFT_Disc_L4_L3_8Blind_20261109.epro2)。这是三层板装配方案中的中间板，该 PCB 自身为四层铜，无板载元器件。

圆盘上、下两个凸条各有 5 个贯穿孔，每排中间的孔为空网，其余 4 个接感应信号。盘内另有 8 个 L4 至 L3 盲孔，8 路感应信号分别经 L3 短线引到外围孔。

| 资料 | 用途 |
| --- | --- |
| [预览图 PNG](预览/blind_route_final_readback.png) · [矢量图 SVG](预览/blind_route_final_readback.svg) | 查看最终回读的盘面、走线和孔位 |
| [Gerber 与钻孔 ZIP](Gerber与钻孔/blind_route_validation.zip) | 原版验证导出，含贯穿孔及 L3 至 L4 盲孔钻孔文件 |
| [八路走线与孔位核验](验证记录/blind_route_final_checks.json) | 查看各路网络、孔位坐标、走线宽度和孔径 |
| [原生 DRC 记录](验证记录/blind_route_final_drc_response.json) | 原版保留 2 条 SH0 铜区未连接记录，未作制造放行 |
| [工程备份记录](验证记录/blind_route_backup_verified.json) | 查看原始工程路径及 SHA-256 |

原始资料位于 `D:\PCB\coinft\Coin FT 拉伸延长版\CoinFT_Disc_routed_v2_工作依据`。验证记录目录同时保留该版本的最终 PCB 回读和原生数据。
