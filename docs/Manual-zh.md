# MS-Exposome v1.0 使用手册

[中文项目首页](../README.zh-CN.md) · [English guide](Manual-en.md)

**GC–HRMS  /  LC–HRMS** · 化学暴露组分析桌面程序与命令行

![项目工作台的六个分析模块。](images/overview-zh.png)

*项目工作台的六个分析模块。*

| 分析模块 | 输入 | 输出 |
| --- | --- | --- |
| [GC–EI 质谱图预测](#section-3) | 单个 SMILES 或结构表 | EI 谱图（MSP） |
| [GC 保留指数预测](#section-4) | 结构、柱类型，可选 EI 谱库 | 预测 RI 表，可合并为 MSP 谱库 |
| [LC–HRMS 疑似筛查](#section-5) | 样本清单、疑似名单，可选空白与数据库 | 特征、疑似命中及所选算法的分子式与结构证据 |
| [分子网络（GNPS）](#section-6) | 质心 mzML，可选样本信息 | GNPS 定量表和 MS/MS 谱图（MGF） |
| [网络注释传播（ChemWalker）](#section-8) | GNPS 谱、谱相似性边、候选库，可选核验种子 | 按节点对照 MetFrag 与 ChemWalker 排名 |
| [类似物检索（ModiFinder）](#section-9) | 已知结构及一对 MS/MS 谱图 | 修饰位点预测、原子排名、对齐镜像谱 |

## 目录

1. [安装与外部组件](#section-1)
2. [项目、方法与结果](#section-2)
3. [GC–EI 质谱图预测](#section-3)
4. [GC 保留指数与 MSP 谱库](#section-4)
5. [LC–HRMS 疑似筛查](#section-5)
6. [分子网络构建（GNPS）](#section-6)
7. [GNPS 作业下载与输入字段](#gnps-result-download)
8. [网络注释传播（ChemWalker）](#section-8)
9. [结构类似物检索（ModiFinder）](#section-9)
10. [代码运行与复现](#section-10)

<a name="section-1"></a>

## 安装与外部组件

在 64 位 Windows 上完整解压发行包到可写目录。中文版使用 `MS-Exposome.exe`，英文版使用 `MS-Exposome-EN.exe`，脚本使用 `MS-ExposomeCLI.exe`。请勿直接在 ZIP 浏览窗口启动。保留既有项目，更新时使用新的解压目录。

首次启动从包内组件建立独立的 Python 3.11 环境。无需预装 Python、R 或 Anaconda。各分析模块所需的外部引擎在「工具与环境设置」按需安装或选择。磁盘空间需同时容纳压缩包、解压目录、独立运行环境、所选外部工具及分析结果。

| 模块 | 所需组件与首次使用 |
| --- | --- |
| GC–EI | 需要支持 AVX 的 x64 CPU 和 Microsoft VC++ x64 运行库。Windows v1.0 包含 NEIMS CPU 后端与预训练权重，无需另行下载或使用 GPU。 |
| GC RI | 安装或选择 64 位 Java 8。模型文件位于 models/ri，RI 页会核对 Java 主版本。 |
| LC–HRMS | 配置 patRoon 3.1.0 配套 Rscript 和外部算法。默认示例使用 OpenMS、GenForm、MetFrag 和本地 PubChemLite。 |
| GNPS | 安装或选择 MZmine 4.9.14，并用个人账户在官方窗口登录。建网任务由用户在 GNPS 网站提交。 |
| ChemWalker | 配置网络分支使用的 MetFrag、相应 Java 和候选数据库。论文示例含本分量的候选库子集。 |
| ModiFinder | 默认的 GNPS2 流程使用随桌面程序安装的 RDKit，可离线运行。仅在使用原生 Python ModiFinder 1.5.6 的旧版 MGF 方法时，才需要在工具设置中安装独立后端。 |

~~~powershell
.\MS-ExposomeCLI.exe --install
.\MS-ExposomeCLI.exe --doctor
.\MS-ExposomeCLI.exe --settings
~~~

MZmine 和 SIRIUS 使用各自的官方登录窗口，凭据由各工具管理。若本机 SIRIUS 项目服务拒绝访问，请在官方窗口检查登录状态及项目权限后重试。桌面在后台通过命令行运行计算。SIRIUS 提峰和 CSI:FingerID 在线结构注释是不同操作。启用在线计算前请核对本人的服务授权及数据提交范围。

<a name="section-2"></a>

## 项目、方法与结果

新建项目后打开分析页。「加载示例」位于标题说明下方，点击后可修改输入和参数。点击「保存方法」只保存配置，点击主运行按钮才开始计算。载入已保存的方法后可先编辑；多步骤方法保留各步的原始参数。每次计算使用新的结果目录。

「运行记录与结果」先展示主要结果。「显示技术文件」提供参数、日志及可用的 RDS 等复现文件。表格预览会注明显示行数，完整结果保存在文件中。移到另一台电脑时，请检查项目以外的输入路径以及本机工具配置。

<a name="section-3"></a>

## GC–EI 质谱图预测

在「单分子」输入名称和 SMILES，或在「批量结构」选择 CSV/SDF 并指定编号及结构字段。在当前模式点击「加载示例」后预测。批量 CSV 默认列为 compound_id 和 smiles。若启用「跳过无效结构」，请核对排除原因。

输出 ei.msp 包含整数 m/z 的预测 EI 谱。点击化合物即可查看结构与谱图。拖动分隔线调整图高，双击分隔线恢复默认。输入应反映实际分析的化学形态，包括适用的衍生化结构。

~~~powershell
.\MS-ExposomeCLI.exe run --method examples/methods/gc-ei-single.json --out results/ei-single
.\MS-ExposomeCLI.exe run --method examples/methods/gc-ei-batch.json --out results/ei-batch
~~~

![单分子输入。加载示例后可预览结构并预测 EI 谱图。](images/gc-input-zh.png)

*单分子输入。加载示例后可预览结构并预测 EI 谱图。*

![批量输入。示例 CSV 包含三个化合物。](images/gc-batch-zh.png)

*批量输入。示例 CSV 包含三个化合物。*

![实际 EI 预测结果。选择表中任一化合物即可查看其结构和谱图。](images/gc-ei-result-zh.png)

*实际 EI 预测结果。选择表中任一化合物即可查看其结构和谱图。*

<a name="section-4"></a>

## GC 保留指数与 MSP 谱库

单分子和批量方式均可使用。论文柱型为 `5_%_Phenyl_methyl_siloxane`，模型柱编号 15。输出 ri.csv 包含柱型和预测结果。制作谱库时，在本页选择 EI 预测谱图与预测保留指数，再点「生成 MSP 谱库」。使用唯一化合物编号和一致的结构。检查报告中的重复、缺失或冲突条目。

~~~powershell
.\MS-ExposomeCLI.exe run --method examples/methods/gc-ri-single.json --out results/ri-single
.\MS-ExposomeCLI.exe run --method examples/methods/gc-ri-batch.json --out results/ri-batch
.\MS-ExposomeCLI.exe gc-library-assemble --msp results/ei-batch/ei.msp --ri results/ri-batch/ri.csv --out results/library
~~~

![三个结构在 5% 苯基甲基聚硅氧烷柱上的 RI 预测结果。](images/gc-ri-result-zh.png)

*三个结构在 5% 苯基甲基聚硅氧烷柱上的 RI 预测结果。*

| 示例化合物 | 预测 EI 峰数 | 预测 RI（柱型 15） |
| --- | --- | --- |
| 5,6-Dihydro-4H-benz\[de\]anthracene | 103 | 2124.0676 |
| 4-Azafluorene | 71 | 1615.5747 |
| 3H-phenalene-1,2-dione | 81 | 1960.6724 |

![从项目选择 EI 谱图和 RI 结果，生成 MSP 谱库。](images/gc-assembly-zh.png)

*从项目选择 EI 谱图和 RI 结果，生成 MSP 谱库。*

![合并后的 MSP 含三条记录，每条均包含预测 EI 峰和对应的预测 RI。](images/gc-result-zh.png)

*合并后的 MSP 含三条记录，每条均包含预测 EI 峰和对应的预测 RI。*

<a name="section-5"></a>

## LC–HRMS 疑似筛查

加载 patRoon 标准品示例，或指定样本和疑似名单。空白可选。为样本指定分组或导入样本清单。正、负离子分别运行，采集模式应与所选数据一致。可只做疑似筛查，或继续进行分子式及结构注释。

| 阶段 | 选项与适用条件 |
| --- | --- |
| 提峰 | OpenMS, XCMS3, XCMS, enviPick, KPIC2, piek, SAFD, SIRIUS, Bruker DataAnalysis |
| 分组 | OpenMS, XCMS3, XCMS, KPIC2, greedy, SIRIUS |
| 分子式 | 不计算、GenForm、SIRIUS、Bruker DataAnalysis |
| 结构 | 不计算、MetFrag、谱库匹配、SIRIUS / CSI:FingerID |

提峰阈值随算法显示，提峰后强度过滤是独立步骤。默认疑似匹配使用 ±0.002 Da。支持相对容差的质量匹配默认 5 ppm，实际值见运行参数。GenForm 与 MetFrag 单独设置元素约束。SAFD 需要 Julia，Bruker 路径需要对应厂商软件和数据，部分旧版算法需要兼容的 mzXML。

MetFrag 示例默认以本地 PubChemLite 为候选库，提交所选范围内全部合格特征，每个特征保留最多 3 个评分候选，可调。结果依次为特征总表、疑似命中与前体、候选分子式、候选结构和碎片。按 feature_id 与 candidate_id 查阅实测前体和相应碎片证据。

~~~powershell
.\MS-ExposomeCLI.exe run --method examples/methods/patroon.json --out results/suspect-screening
& ".\tools\patroon\R\bin\Rscript.exe" examples/patroon/run_demo.R results/r-demo 3 genform
~~~

R 示例使用配套 patRoon 中的 Rscript。如果工具安装在其他目录，请替换命令中的可执行文件路径。完整输出保存在此处指定的新目录中。

### MetFrag 候选选择、评分与输出

![两个数值均可编辑。第一项控制每个特征进入评分的候选数，第二项控制结果表中保留的候选数。](images/lc-metfrag-limits-zh.png)

*两个数值均可编辑。第一项控制每个特征进入评分的候选数，第二项控制结果表中保留的候选数。*

数据库匹配遵循当前加合物、质量容差和已启用的元素范围。若一个特征命中 120 个候选，评分上限为 50、保留数为 5，程序先按理论前体与实测前体 m/z 的绝对误差选出 50 个，再从已获得评分的候选中保留 MetFrag 得分最高的 5 个。误差相同的候选按稳定的候选标识选择。因此，同分子式异构体可能在碎片评分前被截去。提高评分上限可保留更多此类候选。

查看覆盖表可区分数据库命中数、送入评分数、获得评分数和最终保留数。运行中显示已处理特征数与本次特征总数。无候选的特征也计入已处理数。

~~~powershell
.\MS-ExposomeCLI.exe patroon-run --demo --scope suspects --compound-method metfrag --max-candidates 50 --top-most 5 --out results/lc-50-5
~~~

![实际任务中的 MetFrag 进度。分母是本次提交的特征总数。](images/lc-progress-zh.png)

*实际任务中的 MetFrag 进度。分母是本次提交的特征总数。*

要复现候选限制示例，请从方法目录打开 `patroon-candidate-limits.json`。该示例最多送入 3 个候选并最多输出 2 名。

### 选择要注释的特征

在主设置的“提交注释的特征”中选择范围。默认提交所有命中疑似名单且具有 MS/MS 的合格特征。选择“所有有 MS/MS 的特征”会同时提交未命中疑似名单的合格特征。此选择同时用于分子式和结构注释。每个特征保留的候选数只影响 MetFrag 的输出行数。请在日志和覆盖表中区分疑似命中数、符合所选范围的特征数、提交数和实际获得候选的特征数。

![LC 注释设置示例。CSI:FingerID 使用 PubChem，分子式仅允许列出的四种元素。](images/lc-annotation-zh.png)

*LC 注释设置示例。CSI:FingerID 使用 PubChem，分子式仅允许列出的四种元素。*

| 方法 | 元素范围与数据库 |
| --- | --- |
| GenForm | 选择允许的元素及可选的原子数范围。仅用于 GenForm 分子式计算。 |
| MetFrag | 一个输入框设置候选分子中各元素的含量，如 C1-50H0-100。上下限均包含，含氢数也会检查，未列出的元素不受该筛选限制。留空表示不加元素数量限制。默认数据库为本地 PubChemLite，也可选择兼容的 CSV。 |
| SIRIUS | 选择 SIRIUS 分子式或 CSI:FingerID 时均可填写元素范围。留空使用 SIRIUS 默认元素设置。填写范围即指定完整的允许元素集合，如 C1-50H0-100N0-10O0-20。含氯、硫等候选需要显式列出对应元素。 |
| CSI:FingerID | 结构库可选择 SIRIUS 默认、BIO、PubChem 或其他可检索库。多个数据库 ID 用英文逗号分隔，自定义库须先在当前 SIRIUS 注册。若要检索与 PubChemLite 相同的结构集合，请先按 SIRIUS 要求导入，再选择其 ID。MetFrag 的 CSV 不会自动传给 SIRIUS。 |

保存或载入方法不会发送谱图。运行 SIRIUS 注释前请用本人账户登录并确认数据可提交至其服务。命令行重放方法时，显式加入授权选项。

~~~powershell
.\MS-ExposomeCLI.exe run --method examples/methods/patroon-sirius-csi.json --allow-sirius-web --out results/csi-pubchem
~~~

### R 配置与重放

R 入口使用 settings.json。在每次运行的结果内保留 settings.json、run_patroon.R、配套 R 文件及输入。GenForm、MetFrag 和 SIRIUS 的参数分别保存。SIRIUS 生效的设置另见 sirius_parameters.json。直接用 R 重放 SIRIUS 在线步骤时也需明确传入 --allow-sirius-web。以下示例使用 patRoon 安装中的 Rscript。

~~~powershell
& ./tools/patroon/R/bin/Rscript.exe examples/patroon/run_demo.R results/r-csi 3 none --compound-method=sirius --sirius-element-ranges=C1-50H0-100N0-10O0-20 --sirius-structure-databases=BIO --allow-sirius-web
~~~

<a name="section-6"></a>

## 分子网络构建（GNPS）

「加载示例」选择随包的 M1S01_pos.mzML 和 M1S01_NEG.mzML。使用自己的数据时可选一个或多个质心 mzML 或整个目录；样本元数据 TSV 可选。按需设定极性、噪声、峰高和对齐参数。保留时间范围留空即处理完整采集时间。

「导出 GNPS 文件」通过 MZmine 4.9.14 运行提峰、对齐和导出。定量表保留本方法的全部最终特征，MGF 包含有可用 MS/MS 的代表谱。按极性打开上传文件夹，在 GNPS 网站提交对应的 quantification.csv、features.mgf 和可选元数据。只需要方法文件时选择「仅生成 mzbatch」。

~~~powershell
.\MS-ExposomeCLI.exe run --method examples/methods/mzmine.json --out results/fbmn
.\MS-ExposomeCLI.exe run --method examples/methods/mzmine-install-check.json --out results/fbmn-install-check
~~~

<a name="gnps-result-download"></a>

## GNPS 作业下载与输入字段

以下为论文示例任务的下载入口。任务号为 `b726d469e05f4262ab18fd6b6fe1e2b9`。新任务使用自己的任务号，并检查谱、边和节点 ID 属于同一次作业。使用随包示例无需连接 GNPS。

| 下载入口 | 桌面程序中的用途 |
| --- | --- |
| [`spec/`](https://gnps.ucsd.edu/ProteoSAFe/DownloadResultFile?task=b726d469e05f4262ab18fd6b6fe1e2b9&block=main&file=spec/) | 代表谱 MGF，也可使用同次作业的输入 MGF。 |
| [`networking_pairs_results_file_filtered/`](https://gnps.ucsd.edu/ProteoSAFe/DownloadResultFile?task=b726d469e05f4262ab18fd6b6fe1e2b9&block=main&file=networking_pairs_results_file_filtered/) | 谱相似性边表，也可选带权重的谱相似性 GraphML。 |
| [`clusterinfo_summary/`](https://gnps.ucsd.edu/ProteoSAFe/DownloadResultFile?task=b726d469e05f4262ab18fd6b6fe1e2b9&block=main&file=clusterinfo_summary/) | 节点和分量汇总。网络本身具备所需信息时可留空。 |
| [`DB_result/`](https://gnps.ucsd.edu/ProteoSAFe/DownloadResultFile?task=b726d469e05f4262ab18fd6b6fe1e2b9&block=main&file=DB_result/) | 谱库命中证据。核验节点与结构后写入种子表。MetFrag 的候选数据库另行提供。 |

<a name="section-8"></a>

## 网络注释传播（ChemWalker）

载入示例后，目标为 88874，分量为 6164，共 5 个节点、5 条边，种子为 95957。输入包括谱、边、可选节点表、核验后的种子，以及本分量的候选库。自己的任务可以逐项选择文件，也可导入 GNPS 结果目录或 ZIP。

| 模式 | 作用范围 |
| --- | --- |
| 重排全部节点 | 所有具有谱相似性边的节点。孤立谱单独记录，不参与传播。 |
| 重排指定目标节点 | 输入目标 ID，计算其完整连通分量。完成后首先显示目标节点。 |

网络分支独立运行 MetFrag，不使用 patRoon 候选。示例在 5 ppm 下重新检索四个未知节点，使用分量内全部边和已核验种子进行重排。示例对三个缺失加合物的节点采用有记录的 \[M+H\]+ 假设。对新数据请核对加合物和极性。查看原排名、重排后排名、名次变化及节点状态。

仅将所附 PubChemLite 子集用于复现这个分量。分析其他网络时请选择适合研究范围的完整数据库。

~~~powershell
.\MS-ExposomeCLI.exe run --method examples/methods/network.json --out results/network-6164
.\MS-ExposomeCLI.exe run --method examples/methods/network-install-check.json --out results/network-install-check
~~~

![在此示例中，输入边表仅包含 6164 一个连通分量。输入全网边表后，范围统计随之更新。](images/network-scope-zh.png)

*在此示例中，输入边表仅包含 6164 一个连通分量。输入全网边表后，范围统计随之更新。*

范围与评分方式分别设置。“重排全部节点”覆盖当前输入网络中通过非自环谱相似性边相连的所有节点。“重排指定目标节点”保留目标所在的整个连通分量。输入范围统计显示成网节点数、分量数及所选节点数。单独的 6164 示例不会隐式下载原始全网。

| 计算方式 | 所用证据与结果 |
| --- | --- |
| 有核验种子的 ChemWalker | 在分量中使用可用的核验种子作为随机游走的重启点，重排未知节点的候选。 |
| 无核验种子的 ChemWalker | 清空种子表并启用 ChemWalker。没有可用种子的分量以各节点的第一个合格候选初始化，结合网络谱相似性和候选结构相似性进行重排。初始化候选不是核验结构。有效传播需要可构建候选间连接。 |
| 仅运行 MetFrag | 只计算碎片匹配候选及其名次，不运行 ChemWalker。若需无种子重排，请保持此项关闭。 |

结果保留 MetFrag 原排名、ChemWalker 排名、排名变化及初始化方式。检查 node-summary.csv 和 import.json，区分有候选、完成重排、孤立或跳过的节点。候选排名变化不构成结构确认。

~~~powershell
.\MS-ExposomeCLI.exe run --method examples/methods/network-seedless.json --out results/network-seedless
~~~

网络分支使用单独的每节点评分上限。候选过多时，先按前体质量误差筛选，再运行 MetFrag 与 ChemWalker。node-summary.csv 记录每个节点的数据库命中数、送入评分数、评分结果数及重排数。

<a name="section-9"></a>

## 结构类似物检索（ModiFinder）

选择“加载示例”，或分别填写已知物和修饰类似物的输入。已知物需要 SMILES。修饰类似物的 SMILES 可留空，填入后可对照两个结构的实际连接位点。每侧输入峰表（每行 m/z 和强度）、前体 m/z 和加合物。可粘贴峰表、选择 TXT 或 MGF，也可通过 USI 或 GNPS2 任务的特征编号获取公开谱图。只有获取远程谱图需要联网。

默认参数与 GNPS2 谷胱甘肽案例一致。质量容差为 40 ppm，匹配同时受 0.02 Da 限制。最大断键数可选 1、2、3，默认 2。离子化模式可选根据已知物加合物自动判断、正离子或负离子。评分可选仅位移峰或合并位移与无位移峰，默认仅位移峰。调整参数后重新运行即可比较结果。其他模块的容差保持原设置。

已知物为谷胱甘肽（CCMSLIB00005464443，308.0911），目标为 S-己基谷胱甘肽（CCMSLIB00005464589，392.1850）。网页示例选用 \[M−H\]−，两条库谱的登记加合物均为 \[M+H\]+。程序会提示该差异，并保留用户的选择。需要按正离子测量条件分析时，可将两侧加合物切换为 \[M+H\]+。

镜像谱中参考谱向上、目标谱向下，各自的基峰强度为 100%。红色表示位移匹配，蓝色表示无位移匹配，灰色表示无匹配。网页着色规则也会给邻近峰着色。请用峰对表核实精确匹配，用双方强度均为正的标记筛选有观测信号的峰对。示例的 196 个子结构对应 60 对位移匹配和 90 对无位移匹配，其中两端强度均为正的分别有 11 和 10 对。

图和排名中的原子编号均从 0 开始。示例的前三位为 C7（0.355）、C8（0.323）、S9（0.322）。目标结构的连接位点为 S9，在预测中排第 3。目标结构不参与预测评分。结果目录保留输入、参数、镜像谱、位点图、原子排名和峰对证据。原生 Python ModiFinder 1.5.6 的 MGF 方法仍可通过命令行运行，使用其原有的从 1 开始的编号。

~~~powershell
.\MS-ExposomeCLI.exe analogue --demo --out results/gnps2-example
.\MS-ExposomeCLI.exe analogue --gnps-input examples/analogue/gnps2-glutathione.json --ppm 5 --ionization positive --scoring combined --out results/alternative
~~~

![结构类似物检索（ModiFinder）](images/gnps2-input-zh.png)

![结构类似物检索（ModiFinder）](images/gnps2-result-zh.png)

<a name="section-10"></a>

## 代码运行与复现

在发行包目录打开 PowerShell 执行本手册的命令。命令行与桌面共用方法文件，激活对应环境也可以用 `python -m ms_exposome`。保存项目、方法、输入校验值、数据库版本、模型及柱型、软件版本、GNPS 任务 ID 和种子证据。算法引用和第三方说明见包内 CITATION.md。

### 阅读运行日志

在“运行记录与结果”中选择任务后打开对应日志。桌面写入 UTF-8，外部程序按可读取的原编码转写。若出现 WinError 3，请根据该条记录中的路径核对工具配置及实际文件位置。修正路径后在新目录中重新运行，历史日志原样保留。
