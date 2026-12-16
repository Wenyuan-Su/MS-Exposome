# MS-Exposome

[**下载 Windows x64 版 v1.0**](https://github.com/Wenyuan-Su/MS-Exposome/releases/download/v1.0/MS-Exposome-v1.0-Windows-x64.zip) · [中文使用手册](docs/Manual-zh.md) · [视频教程（英文）](https://github.com/Wenyuan-Su/MS-Exposome/releases/download/v1.0/MS-Exposome-Tutorial.mp4) · [版本说明](https://github.com/Wenyuan-Su/MS-Exposome/releases/tag/v1.0) · [English](README.md)

MS-Exposome v1.0 用于高分辨质谱（HRMS）分析中未知化合物的结构注释。软件将六个功能模块整合为两条互补的分析流程。

- **Compound-to-MS（从化合物结构到质谱）** 面向 GC–EI HRMS 分析。两个模块以相同的化合物结构为输入，分别预测电子电离（EI）质谱图和气相色谱保留指数。
- **MS-to-Compound（从质谱到化合物结构）** 面向 LC–ESI HRMS 分析。疑似筛查、分子网络构建、网络注释传播和结构类似物检索四个模块为候选结构评估和潜在修饰位点推断提供互补证据。

各模块均可通过[图形界面](docs/images/overview-zh.png)独立运行，无需编程。图形界面保存的方法文件也可在命令行中调用，用于批量处理和分析复现。

## Compound-to-MS · GC–EI HRMS

在气相色谱–电子电离高分辨质谱分析中，预测 EI 谱图和保留指数可将缺少实验参考谱图的化合物纳入谱库。两个模块均支持以 SMILES 字符串输入单个分子结构，或通过 CSV、SDF 文件批量导入结构。

### [EI 质谱图预测](docs/Manual-zh.md#section-3)

RDKit 根据分子结构计算分子指纹。基于神经网络的电子电离质谱预测模型（NEIMS）以分子指纹为输入，预测各整数质荷比（*m/z*）处的离子相对强度。

### [保留指数预测](docs/Manual-zh.md#section-4)

Matyushin 和 Buryak 开发的多模态模型根据分子结构和选定的色谱柱固定相预测保留指数（RI）。软件通过化合物标识符将同一化合物的预测 RI 与 EI 谱图配对，生成 MSP 格式的定制谱库。

![三个示例化合物的预测保留指数及 EI 谱图，选中条目下方显示对应的分子结构与谱图](docs/images/gc-result-zh.png)

*[三个示例化合物](docs/gc-example.md)的 EI 谱图和保留指数预测结果。表格下方显示选中化合物的分子结构及预测 EI 谱图。*

## MS-to-Compound · LC–ESI HRMS

在液相色谱–电喷雾电离高分辨质谱分析中，疑似筛查以预先建立的化合物名单为检索范围。分子网络和结构类似物分析可进一步考察名单以外的相关化合物。

### [疑似筛查](docs/Manual-zh.md#section-5)

基于 patRoon 的分析流程支持采用 OpenMS、XCMS 等算法进行特征提取、对齐与分组。将实测前体离子的精确质量与疑似名单进行匹配，筛选出感兴趣的特征。GenForm 或 SIRIUS 可进一步推断候选分子式。对于具有串联质谱（MS/MS）数据的特征，可通过谱库匹配、MetFrag 或 CSI:FingerID 进行候选结构注释。

### [分子网络构建（GNPS）](docs/Manual-zh.md#section-6)

MZmine 处理质心化的 mzML 文件，生成包含全部对齐特征的定量表，并将可用的代表性 MS/MS 谱图导出为 MGF 文件。两个文件通过唯一的特征标识符关联，使每张谱图均可追溯至对应的定量信息。文件提交至 GNPS 平台后，由该平台构建分子网络。

### [网络注释传播（ChemWalker）](docs/Manual-zh.md#section-8)

网络注释模块针对每个符合条件的节点独立运行 MetFrag 检索，根据理论碎片与实测碎片离子的匹配情况对候选结构进行初步排序。ChemWalker 结合相连节点间的谱图相似性和候选化合物间的结构相似性，通过随机游走对候选结构重新排序。结构经核验的节点可作为种子，使结构信息沿网络传播至同一连通分量内直接或间接相连的节点。

无可用核验种子时，算法以各参与节点的首个合格候选结构初始化随机游走。[分子网络示例](docs/study-example.md)保留了 MetFrag 原始排名，可与有、无核验种子时的 ChemWalker 重排结果分别对照。

### [结构类似物检索（ModiFinder）](docs/Manual-zh.md#section-9)

ModiFinder 将未知类似物的 MS/MS 谱图与结构已知的参考化合物谱图对齐。碎片离子可按相同的 *m/z* 直接匹配，也可根据前体离子的质量差进行位移匹配。将匹配碎片映射到参考化合物的分子结构后，可按潜在修饰位点的得分对各原子排序。

该方法可用于分析候选数据库尚未收录的结构类似物。[谷胱甘肽与 S-己基谷胱甘肽示例](docs/images/gnps2-result-zh.png)展示了谱图对齐结果及参考结构上各潜在修饰位点的排名。

## Windows 发行包

[v1.0 压缩包](https://github.com/Wenyuan-Su/MS-Exposome/releases/download/v1.0/MS-Exposome-v1.0-Windows-x64.zip)（1.08 GiB）包含桌面程序、命令行工具、NEIMS CPU 后端与预训练权重、RI 模型、示例数据、源码和离线手册。[SHA-256 校验文件](https://github.com/Wenyuan-Su/MS-Exposome/releases/download/v1.0/MS-Exposome-v1.0-Windows-x64.zip.sha256)可用于核对下载完整性。GitHub 自动生成的 Source code 压缩包仅包含仓库文档。

| 项目 | 运行要求与配置 |
| --- | --- |
| 操作系统 | 64 位 Windows 10 或 11，.NET Framework 4.x |
| 磁盘空间 | 解压后的程序、基础运行环境和缓存合计至少需要 3 GiB。压缩包、可选工具和分析数据所需空间另计。 |
| 安装方式 | ZIP 文件需完整解压至可写目录。首次启动时，程序使用随包组件创建独立的 Python 3.11 环境。 |
| 启动程序 | 中文界面 `MS-Exposome.exe`，英文界面 `MS-Exposome-EN.exe`，命令行 `MS-ExposomeCLI.exe` |
| EI 谱图预测 | 需要支持 AVX 的 x64 处理器和 Microsoft Visual C++ x64 运行库，无需 GPU 或另行下载权重。 |
| 其他组件 | 各模块所需的[外部工具](docs/Manual-zh.md#section-1)由「工具与环境设置」统一管理。 |

## 分析复现与引用

以下 PowerShell 命令在软件解压目录中运行三个化合物的 EI 谱图预测示例。每次运行需指定新的输出目录。

```powershell
.\MS-ExposomeCLI.exe run --method examples/methods/gc-ei-batch.json --out results/ei-batch
```

输出文件 `results/ei-batch/ei.msp` 可与包内参考文件 `examples/gc/expected/ei.msp` 对照。参考文件中三条谱图的峰数依次为 103、71 和 81。

复现分析所需的信息包括[软件版本](https://github.com/Wenyuan-Su/MS-Exposome/releases/tag/v1.0)、方法文件、组件与数据库版本及采集条件。相关论文、数据来源及第三方使用条款见 [CITATION.md](CITATION.md)。预测谱图、保留指数及候选结构排名可为结构注释提供依据。化合物身份的确认还需独立证据。

[算法与输入格式](docs/ALGORITHMS.md) · [命令行参考](docs/CLI.md) · [MZmine 导出](docs/mzmine.md) · [分子网络输入文件](docs/network-files.md)
