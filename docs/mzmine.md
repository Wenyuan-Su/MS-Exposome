# MZmine 特征提取与 GNPS FBMN 文件

安装并在工具与账户中配置 MZmine 4.9.14。首次使用时用本人的 MZmine 账户在官方窗口完成登录。MS-Exposome 在后台调用官方命令行。用户可继续使用已安装的 MZmine，无需在桌面之外再次设置分析参数。程序不会向 GNPS 自动上传。

1. 在项目中进入“分子网络构建（GNPS）”，加载示例或选择一个或多个质心 mzML。不同极性的文件按扫描元数据分开处理。单文件内混合极性需先拆分。DDA 代表谱需要有效前体记录。DIA 或全离子数据需先有可靠的碎片归属。
2. 核对噪声、最少连续扫描数、最低峰高、峰宽和对齐条件。默认处理完整 RT 范围。可输入起止分钟数。建峰、MS/MS 配对与质量对齐默认 5 ppm。全部最终对齐特征进入定量表。可选择以 filename 开头的 GNPS 样本元数据 TSV。
3. 点击“导出 GNPS 文件”。若需要先查看参数，点击“仅生成 mzbatch”。生成的方法可在 MZmine 4.9.14 载入 Batch mode。
4. 打开每个极性的 gnps-input 目录。将 features.mgf 用作谱图、quantification.csv 用作峰面积表，sample_metadata.tsv 可作为样本元数据。原生完整行表在上一级的 all_features.csv，feature_spectra.tsv 标识各行是否有代表谱，manifest.json 列出文件校验值。只有 MS1 的结果另存于 quantification-only 目录，无法用其建立 MS/MS 网络。

在安装包根目录的 MS-Exposome 命令行运行以下示例。

~~~powershell
.\MS-ExposomeCLI.exe run --method examples/methods/mzmine.json --out runs/study-fbmn
ms-exposome mzmine defaults
ms-exposome mzmine batch --mzml-dir examples/mzmine/toy --metadata examples/mzmine/sample-metadata.tsv --execute --out runs/fbmn
ms-exposome mzmine batch --mzml-dir examples/mzmine/toy --config examples/mzmine/rt-crop-4.9.14.json --execute --out runs/rt-selection
~~~

桌面加载的示例为完整的 M1S01_pos.mzML 和 M1S01_NEG.mzML。正离子记录包括 30,925 个特征与 3,952 张谱，负离子记录包括 19,446 个特征与 3,090 张谱，数据校验值见 examples/study/mzmine/provenance.json。另有两份可用于快速检查安装的合成 mzML 文件，各有 120 次 MS1 扫描，其中一份还含四次 MS/MS 扫描，分别覆盖两个前体。完整方法检出 3 个特征并导出 2 条代表谱。裁剪示例演示 0–0.65 min 和色谱阈值 0.25，检出 1 个带谱的特征。若仅传入 Toy_B，则保留定量信息。实际研究需根据色谱和仪器调整峰高阈值。为选择具体输入，可将 --mzml-dir 替换为 --mzml file1.mzML file2.mzML。

方法来自原生批次所记录的色谱轨迹提取、平滑、局部极小值拆峰和 Join aligner。高级用户可编辑 JSON 配置，或用 --gui-batch 读取受支持的 4.9.14 原生批次结构。程序重新绑定本次输入和输出，禁用在线提交，记录支持的过滤与默认容差调整。向导文件 .mzmwizard 不能充当可执行 mzbatch。

[官方数据交换说明](https://mzmine.github.io/mzmine_documentation/latest/module_docs/io/data-exchange-with-other-software.html)
