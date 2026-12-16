# MS-Exposome

**面向化学暴露组研究的质谱分析软件**

[**下载 Windows x64 版 v1.0**](https://github.com/Wenyuan-Su/MS-Exposome/releases/download/v1.0/MS-Exposome-v1.0-Windows-x64.zip) · [版本说明](https://github.com/Wenyuan-Su/MS-Exposome/releases/tag/v1.0) · [视频教程（英文）](https://github.com/Wenyuan-Su/MS-Exposome/releases/download/v1.0/MS-Exposome-Tutorial.mp4) · [中文手册](docs/Manual-zh.md) · [English](README.md)

MS-Exposome 将 GC–MS 谱库构建和 LC–HRMS 疑似筛查集成到一个 Windows 工作台中。输入分子结构后，可以预测电子电离（EI）谱图和保留指数，生成 MSP 谱库。对于 LC–HRMS 数据，可以筛查疑似名单，核对碎片证据，比较分子网络中各节点的候选结构排名。

桌面界面和命令行共用分析方法。你可以先在界面上配置流程，再保存方法文件，在 PowerShell 中重复运行。

![三个示例化合物的 EI 预测结果，选中第一行后显示分子结构和谱图](docs/images/gc-ei-result-zh.png)

*GC 示例包含三个化合物。选中任意一行，即可查看该化合物的分子结构和预测 EI 谱图。*

## 安装与启动

1. 下载 [Windows 压缩包](https://github.com/Wenyuan-Su/MS-Exposome/releases/download/v1.0/MS-Exposome-v1.0-Windows-x64.zip)（1.08 GiB）。可使用 [SHA-256 校验文件](https://github.com/Wenyuan-Su/MS-Exposome/releases/download/v1.0/MS-Exposome-v1.0-Windows-x64.zip.sha256)检查完整性。GitHub 自动生成的 Source code 压缩包只包含仓库文档。
2. 将整个 ZIP 解压到新建的可写文件夹，例如 `D:\MS-Exposome`，保持目录结构完整。
3. 双击 `MS-Exposome.exe` 启动中文界面，或双击 `MS-Exposome-EN.exe` 启动英文界面。首次运行会使用随包组件创建独立的 Python 3.11 环境。
4. 新建项目并选择分析模块。在「工具与环境设置」中按需安装或指定各模块的[外部组件](docs/Manual-zh.md#section-1)。

**系统要求**

64 位 Windows 10 或 11、.NET Framework 4.x。解压后的程序、基础运行环境和缓存合计至少需要 3 GiB 磁盘空间。压缩包、可选工具和研究数据另计。无需预装 Python 或 Anaconda。

### 运行三个化合物的 GC 示例

Windows 版已包含 NEIMS CPU 后端和预训练权重。EI 谱图预测需要支持 AVX 的 x64 处理器及 Microsoft Visual C++ x64 运行库，无需 GPU 或额外下载权重。

在「GC–EI 质谱图预测」中切换到「批量结构」，点击「加载示例」后运行预测。也可以在解压目录打开 PowerShell，指定新的输出目录，执行相同的分析。

```powershell
.\MS-ExposomeCLI.exe run --method examples/methods/gc-ei-batch.json --out results/ei-batch
```

打开 `results/ei-batch/ei.msp`，与包内参考文件 `examples/gc/expected/ei.msp` 对照。参考文件中的三条谱图依次包含 103、71 和 81 个峰。如需合并保留指数，参见 [GC 谱库示例](docs/gc-example.md)。

## 六个分析模块

| 分析模块 | 主要输入 | 主要输出 |
| --- | --- | --- |
| [GC–EI 谱图预测](docs/Manual-zh.md#section-3) | 单个 SMILES 或 CSV、SDF 结构文件 | MSP 格式的预测 EI 谱图 |
| [GC 保留指数预测](docs/Manual-zh.md#section-4) | 分子结构、固定相 | 保留指数表，可合并为 EI–RI 谱库 |
| [LC–HRMS 疑似筛查](docs/Manual-zh.md#section-5) | 样本清单、疑似名单，可选空白和数据库 | 特征表、疑似命中、分子式和候选结构 |
| [分子网络构建（GNPS）](docs/Manual-zh.md#section-6) | 质心化 mzML，可选样本信息 | 供 GNPS 建网使用的特征定量表和 MS/MS 谱图 |
| [网络注释传播（ChemWalker）](docs/Manual-zh.md#section-8) | 谱图、网络边、候选数据库，可选核验种子 | 各节点的 MetFrag 和 ChemWalker 排名 |
| [结构类似物检索（ModiFinder）](docs/Manual-zh.md#section-9) | 参考结构及一对 MS/MS 谱图 | 对齐的镜像谱和候选修饰位点排名 |

[研究示例](docs/study-example.md)包含两个独立任务。一个演示如何导出正、负离子模式的 GNPS 输入文件，另一个在含五个节点的网络中比较有无核验种子时的候选排名。

## 文档与引用

- [中文使用手册](docs/Manual-zh.md) · [工作台截图](docs/images/overview-zh.png) · [命令行参考](docs/CLI.md)
- [算法与输入格式](docs/ALGORITHMS.md) · [MZmine 导出](docs/mzmine.md) · [分子网络文件](docs/network-files.md)
- 解压后可离线打开 `Manual-zh.html` 或 `Manual-en.html`。软件包中也提供了 Python、R 和启动器源码。

发表研究结果时，请引用 [MS-Exposome v1.0](https://github.com/Wenyuan-Su/MS-Exposome/releases/tag/v1.0) 以及实际使用的方法和数据集，记录方法文件、组件版本、数据库版本和仪器参数。论文、数据来源及第三方使用条款详见 [CITATION.md](CITATION.md)。

预测谱图、保留指数和候选排名可为化合物注释提供依据。确认化合物身份还需要独立证据。
