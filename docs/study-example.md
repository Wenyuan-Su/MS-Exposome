# Study examples / 研究示例

Both examples are under `examples/study/` in the Windows kit. The independent acquisitions and the completed GNPS network are separate analysis inputs. Their feature identifiers must not be joined. The directories contain SHA-256 manifests. Run these commands from the unpacked kit and choose a new output folder for each analysis.

| Workflow | Inputs | Apply the example |
| --- | --- | --- |
| Molecular Networking (GNPS) | Uncropped positive and negative centroided `M1S01_pos.mzML` and `M1S01_NEG.mzML` in `mzmine/` | **Load Example** → **Export GNPS Files** |
| Network Annotation Propagation (ChemWalker) | Complete connected component 6164 from GNPS task `b726d469e05f4262ab18fd6b6fe1e2b9`, in `chemwalker-6164/` | **Load Example** → **Run MetFrag and ChemWalker** |

~~~powershell
.\MS-ExposomeCLI.exe run --method examples/methods/mzmine.json --out results/fbmn
.\MS-ExposomeCLI.exe run --method examples/methods/network.json --out results/component-6164
.\MS-ExposomeCLI.exe run --method examples/methods/network-seedless.json --out results/component-6164-seedless
~~~

MZmine 4.9.14 extracts all final features, then exports representative spectra for features with usable MS/MS. The positive and negative acquisitions produce distinct GNPS upload folders. Full quantification tables can include features without spectra. GNPS job submission is manual.

The propagation example includes the five original spectral blocks, all five component edges, node identifiers, the curated seed structure (95957, OPC1) and a database subset. All 919 database rows in a conservative precursor mass window for the four unknowns are retained from the supplied 570,077-row PubChemLite source. The normal LocalCSV key preparation and standard MetFrag 5 ppm search still apply. This database is specific to these targets. Supply a complete database when using other spectra. The subset does not contain pre-ranked candidates. The provenance file identifies nodes for which [M+H]+ was explicitly assumed. Restart probability is 0.8; the per-query search limit is 1,000.

For the four unknowns 66047, 66126, 88874 and 90475, reference candidate counts are 9, 11, 213 and 5. The results first show 88874. A positive rank change means that the candidate moved up after propagation. Alternative structures can still explain the data.

The second network method omits the supplied seed, searches eligible nodes as unknowns and uses candidate-initialized ChemWalker. The original component-specific database was selected for the four unknowns of the seeded example. Removing the seed does not add database coverage for node 95957. Review the reported candidate and node counts and the restart basis before comparing the two runs.

## 中文

完整 Windows 包提供两份全范围实测 mzML 和一个独立的 GNPS 分量示例。原始文件导出与成网结果导入分别演示，不需要在两组数据之间配对节点。每次运行使用新结果目录。相应文件的 SHA-256 校验值见两个目录的 provenance.json。

在分子网络页面点击“加载示例”，按离子极性分别处理正、负 mzML。定量保留全部最终特征，MGF 输出有可用 MS/MS 的代表谱。在网络注释传播页面加载示例，自动选中分量 6164 所在的目标节点 88874。种子为 95957，五条边及五个谱块均保留。66047、66126 和 90475 的加合物按原示例的显式假设使用 [M+H]+。候选数据库保留四个未知节点宽质量窗内的 919 个结构；运行时重新检索、评分并传播。其他研究数据应使用与其范围相符的独立数据库。

The study files are supplied for distribution with MS-Exposome. The synthetic installation-check datasets retain their separate notices. Upstream database and software notices remain applicable.

第二个网络方法明确忽略所附种子表。它以各节点的首个合格候选初始化，并保留所有输入边。候选库的质量窗原为四个未知节点选取，取消种子后不会自动扩展数据库。请对照节点摘要、参与重排的候选及初始化方式。
