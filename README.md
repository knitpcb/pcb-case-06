# PCB 06 · TIDA-010004

[**Download the engineering kit · 下载参考工程**](https://github.com/knitpcb/pcb-case-06/raw/refs/heads/main/PCB-06-TIDA-010004-AD.zip)

Original Altium project and a placement proposal. Extract the ZIP and open **compare.html** locally. Select a designator, switch sides or click a measurement row. No network connection is required.

完整解压后，打开 **compare.html**，可离线检索位号、切换板面、点选测量数据。用 Altium Designer 打开项目时请保留目录结构。

## Two motor drivers. Which capacitors moved with U4?  
**U4 翻面，旁边的两颗电容跟过去了吗？**

The two DRV8847SPWT drivers start on top. U3 remains there. U4, C9 and C10 are among **17 parts** placed on the back. In this design, the VM supply pin is on the PCB net `PVDD`.

| Part | Nominal value | Original origin distance to U4 | Proposed origin distance | Original pad distance to U4.12 |
|---|---:|---:|---:|---:|
| C9 | 22 µF | 7.018 mm | 4.442 mm | 3.856 mm |
| C10 | 100 nF | 5.025 mm | 6.193 mm | 2.062 mm |

1. Highlight U4.12 in the original PCB. Both capacitors have pad 1 on PVDD and pad 2 on GND.
2. Compare footprint origins within each placement table. For the rightmost column, measure only the original centers of U4.12 and C9.1 or C10.1.
3. After routing, inspect the supply path from each pad and the return to ground. These distances alone tell us neither loop area nor decoupling performance.

两颗 DRV8847SPWT 原来都在顶面。候选表里 U3 留在顶面，U4、C9、C10 和另外 14 件在底面。芯片的 VM 供电脚在这块板上的网络名为 `PVDD`。

1. 在原板高亮 U4.12，C9、C10 的 1 脚都在 PVDD，2 脚均接地。
2. 表中间两列量同一张位置表内的封装原点距离。最后一列只量原板 U4 的 12 脚到对应电容 1 脚的焊盘中心距。
3. 以 C10 为例，原板两种距离分别是 5.025 和 2.062 mm。要判断回路面积和去耦效果，还需核对实际供电铜箔、换层和地回流。

[TI reference design](https://www.ti.com/tool/TIDA-010004) · [DRV8847 datasheet, sections 5 and 9](https://www.ti.com/lit/ds/symlink/drv8847.pdf) · [C9 CL31X226KAHN3NE](https://www.ocean-components.kr/datasheet/93-CL31X226KAHN3NE.pdf) · [C10 CC0402ZRY5V8BB104](https://www.digikey.com/en/products/detail/yageo/CC0402ZRY5V8BB104/2103113)

## Contents · 文件说明

- `01-altium/` contains the original PrjPcb, PcbDoc and supplied schematics.
- `02-placement/` contains the recorded candidate positions, layout preview and check report. The run used cluster placement, seed 1 and effort 0.8. Only placement was exported. There is **no routed candidate PcbDoc**. No missing parts or violations in the provided report is a placement result only.
- `audit/` contains original and candidate coordinates, source references, fixed parts, original pads and the calculations. Distances use one coordinate system at a time. Side codes are T for top and B for bottom.

`01-altium` 为原始 AD 工程。`02-placement` 提供本次候选布局的坐标、预览和核查报告，种子为 1，effort 为 0.8。流程没有输出候选 PcbDoc。报告中的零违规、零漏放仅限该次布局检查。`audit` 含两份位置表、源位号、固定件、原板焊盘和复算结果。

Nine J references were fixed by prefix for this run. The placement CSV and pad export have a small Y-origin difference (about 0.013 mm). Never subtract an origin in one from a pad in the other.

此次按前缀固定了 9 个 J 位号。位置表与原板焊盘表的 Y 原点约差 0.013 mm，切勿混表相减。

## Verify · 复核

Run `python verify.py` with Python 3.8+ next to the downloaded ZIP and its SHA256SUMS.txt, or run the copy inside the extracted kit. No additional packages are required. It checks file hashes, project document references and the supplied data exports. The viewer plots footprint origins from above. It omits tracks, pads and component bodies.

用 Python 3.8 以上版本运行 `python verify.py`，即可校验文件摘要、项目文档引用和导出表计算。对照页始终以顶面俯视显示原点。焊盘、实体、布线、装配和设计规则请在工程里另行复核。

Source materials retain their original notices and terms. Machine-local paths and unavailable project links have been cleaned where applicable. External libraries, templates and output jobs may be absent. Review a working copy before making changes or manufacturing.

原始资料保留原有权利声明和使用条款。公开副本整理了本机路径和无效工程引用，可能不含外部库、模板或输出任务。请在副本上操作，投产前由工程师复核。

[Knit](https://knitpcb.com)
