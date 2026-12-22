# PCB 06 · TIDA-010004

## Human vs. Knit  ·  人工与 Knit 布局对比

**人工只用一面，Knit 用了两面，飞线更短吗？**  
本次允许双面放置。人工底面 0 个位号，Knit 底面 17 个，包括 U1 和 U4。24 对可比焊盘的直线合计仍增加了 5.84%。若生产要求单面贴装，应先设约束。

**Same motor board. One side by hand, two with Knit.**  
Both sides were permitted. The original used only the top. Knit moved 17 placements underneath, including U1 and U4. Total distance for 24 top-side pairs rose 5.84%. Specify any assembly-side limit first.

[**Download interactive comparison · 下载离线对照页**](https://github.com/knitpcb/pcb-case-06/raw/refs/heads/main/layout-comparison.html)　|　[**Pad pairs · 逐对数据**](./pairs.csv)　|　[**Groups · 分组结果**](./groups.csv)

Open the downloaded HTML locally. It includes both sides, matched 3D illustrations and all 24 eligible pairs. Click a row to locate both pads.  
下载 HTML 后本地打开。点击数据行，可同步查看两版的焊盘位置。模型按工程坐标重建，器件外形为示意。

| TIDA-010004 | Engineer 人工 | Knit |
|---|---:|---:|
| Top / back · 正面 / 背面位号 | 96 / 0 | 79 / 17 |
| Closer pairs · 较近的对数 | 13 | 11 |
| Selected gaps · 直线距离合计 | 156.82 mm | 165.98 mm |
| Placement time · 布局用时 | Unrecorded 未记录 | 136.8 s |

- **Scope** — 96 designators, 9 fixed. Both board sides were allowed. The fixed set was selected by the reference-prefix rule for this example. One proposal, seed 1, effort 0.8. The kit provides an original Altium project and a proposed placement, without a second routed PcbDoc.
- **Measure** — 24 of 34 named nets with exactly two pads on two different components. Both components must be on top in both layouts. Rotate the pad offsets around each component origin and translate to the new position. Add the direct XY distances between pad centers. Change relative to manual is **+5.84%**. This does not measure copper length or electrical quality.
- **范围**　共 96 个位号，固定 9 个。本次允许双面放置，按位号前缀确定固定件。 单次运行，种子 1，effort 0.8。原板有 AD 工程，Knit 侧提供候选位置数据。没有第二份已布线的 PcbDoc，也没有人工实测用时。
- **复算**　34 条有名网络各连接两个不同器件上的两个焊盘。只保留两版均在顶面的 24 对。以封装原点为基准，按转角和位移还原焊盘中心，逐对量取平面直线距离后求和。Knit 相对人工变化 **+5.84%**。不据此推断实际走线长度或电气性能。

<details>
<summary>Recalculate from the same AD kit · 用同一份工程包复算</summary>

Download [compare_layout.py](./compare_layout.py) and the original ZIP below into the same directory. Python 3.9+ with the standard library is sufficient.  
将脚本和下方原始 ZIP 放在同一目录运行。在 recalculated 文件夹可查看各网的两端坐标、分组、换面位号及排除项。

~~~sh
python compare_layout.py
~~~

In pairs.csv, h and k denote original and proposed XY coordinates in millimeters. Delta is Knit minus manual. Positive values indicate longer gaps. The supplementary all-net-spans.csv instead adds X and Y spans of component origins on each named, multi-component net.  
pairs.csv 中 h 与 k 对应两版的焊盘坐标，单位为毫米。差值等于 Knit 减人工。另附的 all-net-spans.csv 统计全部跨器件有名网络的器件原点横纵跨度之和，独立于片中指标。

</details>

## Original engineering kit · 原始参考工程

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
