# CoinFT 主控 CY8C4149AZI-S593 引脚定义

本页记录原 CoinFT 的 48 脚定义及原脚方案。90° 短线版下盘九线的改脚、MSC 分配和固件逻辑通道见[短线版九线引脚与固件映射](../Chip_PCB/PCB布线设计资料/短线版九线引脚与固件映射.md)。

U1 属于英飞凌 PSoC™ 4100S Max 系列，采用 TQFP-48，塑封体 7 × 7 mm，引脚间距 0.50 mm。此料号为 48 MHz Arm Cortex-M0+，含 384 KB Flash、32 KB SRAM、38 个 GPIO 和两个第五代 CAPSENSE™ MSC 感测模块，工业温度范围为 −40 至 +85 °C。[英飞凌器件页](https://www.infineon.com/part/CY8C4149AZI-S593) · [订购表，第 47 页](CoinFT_PSoC4100SMax_official.pdf#page=47) · [封装尺寸，第 51 页](CoinFT_PSoC4100SMax_official.pdf#page=51)

## 48 脚对照

脚号和端口取自英飞凌数据手册 002-30372 Rev. *F 表 1 的 48-TQFP 栏。用途取自 CoinFT 原板，表中“空闲”表示原板未分配该 GPIO。其他可选外设功能见手册第 16 页起。[厂商引脚表，第 14–15 页](CoinFT_PSoC4100SMax_official.pdf#page=14) · [复用功能表](CoinFT_PSoC4100SMax_official.pdf#page=16) · [原板逐脚连接工作簿](../Chip_PCB/原板到芯片板_逐脚连接表.xlsx)

| U1 脚号 | 厂商端口 | CoinFT 用途 | U1 脚号 | 厂商端口 | CoinFT 用途 |
| ---: | --- | --- | ---: | --- | --- |
| 1 | P1.7 | 空闲 | 25 | P4.3 | 空闲 |
| 2 | P2.0 | S测试点 | 26 | P7.0 | MSC1_CMOD·C8 |
| 3 | P2.1 | 空闲 | 27 | P7.1 | MSC1_CMOD·C9 |
| 4 | P2.2 | 空闲 | 28 | P0.0 | LU2 |
| 5 | P2.3 | 空闲 | 29 | P0.1 | LU1 |
| 6 | P2.4 | UART_RX | 30 | P0.2 | LD2 |
| 7 | P2.5 | UART_TX | 31 | P0.3 | LD1 |
| 8 | P2.6 | 空闲 | 32 | P0.4 | 空闲 |
| 9 | P2.7 | 空闲 | 33 | P0.5 | 空闲 |
| 10 | VSSD | GND | 34 | P0.6 | 空闲 |
| 11 | NC | 留空 | 35 | P0.7 | 空闲 |
| 12 | P3.0 | RD2 | 36 | XRES | 复位测试点 |
| 13 | P3.1 | RD1 | 37 | VCCD | 稳压输出·C5 |
| 14 | P3.2 | SWDIO | 38 | VSSD | GND |
| 15 | 表1未列 | 留空 | 39 | VDDD | +5V |
| 16 | P3.3 | SWCLK | 40 | VDDA | FB1后模拟电源 |
| 17 | P3.4 | RU2 | 41 | VSSA | GND |
| 18 | P3.5 | RU1 | 42 | P1.0 | 空闲 |
| 19 | P3.6 | SH0 | 43 | P1.1 | 空闲 |
| 20 | P3.7 | SH1 | 44 | P1.2 | 空闲 |
| 21 | VDDD | +5V | 45 | P1.3 | 空闲 |
| 22 | P4.0 | MSC0_CMOD·C6 | 46 | P1.4 | 空闲 |
| 23 | P4.1 | MSC0_CMOD·C7 | 47 | P1.5 | 空闲 |
| 24 | P4.2 | 空闲 | 48 | P1.6 | 空闲 |

11 脚由厂商在第 15 页注 1 明定为 NC。15 脚在该版手册表 1 中未列出，项目原理图标为 DNC，原板焊盘未分配网络。复刻时两脚均留空。[项目原理图](../Chip_PCB/原版资料/coinft原理图.pdf) · [原板焊盘网络表](../Chip_PCB/原版资料/CoinFT_Main_pad_net_map.csv)

## 三层板原脚方案接线

- 下盘北排 J5 的 1 至 5 脚依次为 LU1、LU2、SH0、RU2、RU1，对应 U1 的 29、28、19、17、18 脚。南排 J4 的 1 至 4 脚依次为 LD2、LD1、RD1、RD2，对应 U1 的 30、31、13、12 脚。[V3 九个焊点及坐标](../Chip_PCB/Middle_V3焊点/九焊点坐标与引脚.csv)
- SH0 从 U1.19 通到下盘护环与屏蔽铜。SH1 从 U1.20 经飞线去上盘，上盘另有一根系统地线。四颗 CMOD 位于芯片板，C6 至 C9 各为 2.2 nF，每颗单独从表中对应脚接地。[芯片板电路与接口](../Chip_PCB/芯片板_原版电路与接口复刻.md)
- 原板以 +5 V 供两处 VDDD，经 FB1 供 VDDA。37 脚 VCCD 是片内稳压输出，C5 为 100 nF 对地。[厂商供电说明，第 24–25 页](CoinFT_PSoC4100SMax_official.pdf#page=24)
- UART 方向以 U1 为准，6 脚接主机 TX，7 脚接主机 RX。烧录触点 D、C、R 分别接 14、16、36 脚；S 接 2 脚 P2.0，其在原夹具中的具体用途待确认。[芯片板接口定义](../Chip_PCB/芯片板_原版电路与接口复刻.md)
