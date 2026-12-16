# MS-Exposome

**[Download for Windows x64 · 下载软件](https://github.com/Wenyuan-Su/MS-Exposome/releases/latest)**　|　[中文手册](docs/Manual-zh.md)　|　[English guide](docs/Manual-en.md)　|　[CLI](docs/CLI.md)　|　[Citations](CITATION.md)

**v1.0** · [MS-Exposome-v1.0-Windows-x64.zip](https://github.com/Wenyuan-Su/MS-Exposome/releases/download/v1.0/MS-Exposome-v1.0-Windows-x64.zip) · [SHA-256 校验文件](https://github.com/Wenyuan-Su/MS-Exposome/releases/download/v1.0/MS-Exposome-v1.0-Windows-x64.zip.sha256)

MS-Exposome is a bilingual Windows application for chemical exposome research. Its desktop interface and command line share projects, analysis methods and results across six GC–MS and LC–HRMS workflows.

MS-Exposome 是一款面向化学暴露组研究的中英文 Windows 软件。桌面界面和命令行共用项目、分析方法和结果，支持从质谱预测、疑似筛查到分子网络注释的六项分析。

![MS-Exposome project overview showing six workflows](docs/images/overview-en.png)

[查看中文界面](docs/images/overview-zh.png)

## 快速开始

1. 打开 [Releases](https://github.com/Wenyuan-Su/MS-Exposome/releases/latest)，在 **Assets** 下下载文件名含 `Windows-x64` 的 ZIP。GitHub 自动生成的 `Source code (zip)` 只包含本站文档。
2. 在 Windows 10 或 11 的 64 位系统上，将 ZIP **全部解压**到新的可写目录，例如 `D:\MS-Exposome`。解压后的程序、运行环境和缓存合计至少需要 3 GiB，原始数据和外部工具另计。
3. 双击 `MS-Exposome.exe` 启动中文界面。首次启动会自动建立独立的 Python 3.11 环境。打开「工具与环境设置」，按需配置分析组件。
4. 初次体验可新建项目，进入「结构类似物检索」，点击「加载示例」，用默认的 GNPS2 示例查看镜像谱和原子排名。[查看手册中的操作说明](docs/Manual-zh.md#section-9)

**GC–EI 谱图预测**　v1.0 的 Windows x64 压缩包已包含 [NEIMS](https://github.com/brain-research/deep-molecular-massspec#quickstart-guide-for-making-model-predictions) 的 CPU 后端和预训练权重。完整解压后，程序默认从 `models/neims/massspec_weights/` 读取权重，无需另行下载或导入。运行环境要求见[安装与外部组件](docs/Manual-zh.md#section-1)。

## Quick start

1. Open the [latest release](https://github.com/Wenyuan-Su/MS-Exposome/releases/latest). Under **Assets**, choose the ZIP with `Windows-x64` in its name. GitHub's automatic source archives contain the documentation only.
2. On 64-bit Windows 10 or 11 with .NET Framework 4.x, extract the entire ZIP to a new writable folder. Allow at least 3 GiB for the extracted kit, environment and cache, plus space for tools and data.
3. Launch `MS-Exposome-EN.exe`. The first launch creates a private Python 3.11 environment. Open **Tools and Environment** to configure the components for your workflow.
4. For a first run, try the [built-in analogue example](docs/Manual-en.md#section-9). Load the example and run the default GNPS2 workflow to view the mirror plot and atom rankings.

**GC–EI spectrum prediction** uses the NEIMS CPU backend and pretrained weights included in the v1.0 Windows x64 ZIP. After extraction, the application loads the weights from `models/neims/massspec_weights/` by default. No separate download or import is needed. See [installation requirements](docs/Manual-en.md#section-1).

## Workflows · 分析模块

| Workflow | 输出 | Example output |
| --- | --- | --- |
| [GC–EI](docs/Manual-en.md#section-3) | [预测 EI 谱图](docs/Manual-zh.md#section-3) | Predicted spectra in MSP format |
| [GC retention index](docs/Manual-en.md#section-4) | [保留指数和联合谱库](docs/Manual-zh.md#section-4) | RI table and combined MSP library |
| [LC–HRMS](docs/Manual-en.md#section-5) | [疑似命中和候选结构](docs/Manual-zh.md#section-5) | Suspect hits, formula and structure candidates |
| [GNPS](docs/Manual-en.md#section-6) | [分子网络输入文件](docs/Manual-zh.md#section-6) | Feature table and MS/MS spectra |
| [ChemWalker](docs/Manual-en.md#section-8) | [网络注释传播结果](docs/Manual-zh.md#section-8) | Candidate rankings before and after propagation |
| [ModiFinder](docs/Manual-en.md#section-9) | [类似物修饰位点](docs/Manual-zh.md#section-9) | Mirror spectrum and ranked modification sites |

## Documentation and citation · 文档与引用

- [Methods and input formats](docs/ALGORITHMS.md) · [Command-line examples](docs/CLI.md) · [GC examples](docs/gc-example.md)
- [Study examples](docs/study-example.md) · [MZmine export](docs/mzmine.md) · [Network inputs](docs/network-files.md)
- 离线手册随软件提供。Open `Manual-zh.html` or `Manual-en.html` in the extracted folder.

研究中使用本软件时，请注明 MS-Exposome 版本及所用组件，并引用[相关算法和数据来源](CITATION.md)。候选排名和预测谱图需结合其他证据解读。

Report the MS-Exposome release and the versions of the tools used. See [CITATION.md](CITATION.md) for references and third-party terms. Predictions and candidate rankings alone cannot establish compound identity.
