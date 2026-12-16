# GNPS result inputs and ChemWalker propagation / GNPS 结果文件与网络重排

**Load Example / 加载示例** opens the [study example](study-example.md) from task `b726d469e05f4262ab18fd6b6fe1e2b9`. Other datasets can be imported as individual files, a GNPS results directory, or a ZIP archive. Spectra and network edges must come from the same job. Candidate retrieval requires a local database.

| Desktop input / 桌面输入 | Download or source / 下载来源 | Interpretation / 用途 |
| --- | --- | --- |
| MS/MS Spectra | [spec/](https://gnps.ucsd.edu/ProteoSAFe/DownloadResultFile?task=b726d469e05f4262ab18fd6b6fe1e2b9&block=main&file=spec/) | Representative MGF with unique SCANS or FEATURE_ID, precursor m/z and measured fragment peaks. 也可选同一次任务的代表谱。 |
| Network Edge Table or GraphML | [networking_pairs_results_file_filtered/](https://gnps.ucsd.edu/ProteoSAFe/DownloadResultFile?task=b726d469e05f4262ab18fd6b6fe1e2b9&block=main&file=networking_pairs_results_file_filtered/) | Spectral edge endpoints and cosine weights. Self-loops represent isolated features. GraphML 可选，离子身份边不参加传播。 |
| Node and Component Table (optional) | [clusterinfo_summary/](https://gnps.ucsd.edu/ProteoSAFe/DownloadResultFile?task=b726d469e05f4262ab18fd6b6fe1e2b9&block=main&file=clusterinfo_summary/) | Preserves source component IDs. 目标模式可按边关系确定完整连通分量，无需手填分量号。 |
| Verified Seed Structures | [DB_result/](https://gnps.ucsd.edu/ProteoSAFe/DownloadResultFile?task=b726d469e05f4262ab18fd6b6fe1e2b9&block=main&file=DB_result/) | Review the library hit and structure before adding the matching node ID with InChI or SMILES to a seed table. 谱库匹配结果只是核验证据，不能直接当作种子表。 |
| MetFrag Candidate Database | Local MetFrag LocalCSV | The local candidate database is supplied separately. Provide Identifier, SMILES, InChI, MolecularFormula and MonoisotopicMass. 桌面默认从网络分支工具设置读取，不依赖 patRoon。 |

The links refer to the example job. For other jobs, the task ID in each link must match the corresponding GNPS submission. Access and availability depend on the originating GNPS service. The distributed study example does not require a download or GNPS login.

**Rerank All Nodes** processes nodes connected by non-self spectral edges in the supplied input. The scope preview displays the input component and networked-node counts and the number of nodes selected. The study example contains only component 6164. Supply the full GNPS network to cover all of its components. Isolated entries are listed in node-summary.csv. **Rerank a Target Node** follows the complete connected component of one target ID and focuses the result viewer on that target. An isolated target can return MetFrag evidence without propagation. Assume a missing adduct only with explicit permission and compatible ion-mode evidence.

ChemWalker reranks independently generated MetFrag candidates using spectral edges and structural similarity. In a component with usable verified structures, those structures supply the restart points. Without verified structures the walk can start from each participating node’s first eligible candidate. The restart basis is recorded with the rankings. Candidate initialization supplies a starting hypothesis. If candidate-bearing nodes cannot be linked, reranking may be unavailable. The separate MetFrag-only mode disables the walk.

~~~powershell
.\MS-ExposomeCLI.exe run --method examples/methods/network.json --out results/component-6164
.\MS-ExposomeCLI.exe run --method examples/methods/network-seedless.json --out results/seedless
.\MS-ExposomeCLI.exe network import --source my-gnps --database structures.csv --scope node --id 88874 --out results/target
~~~

在结果页比较 network-rankings.tsv 中的 MetFrag 名次、ChemWalker 名次和变化。正值表示名次上升。node-summary.csv 列出各节点的状态、评分候选数和重排数。node-policy.csv 记录加合物来源与排除原因，import.json 记录输入规模、处理范围和结果统计。可用核验种子作为重启点，也可留空种子表，按每个节点的首个合格候选初始化 ChemWalker。若源目录自动识别种子表，用 `--omit-source-field seeds` 明确排除。仅运行碎片匹配时用 `--metfrag-only`。无可用谱或候选、无可用候选连接都会影响覆盖，请检查节点记录。

每个网络节点的评分上限可独立设置。候选过多时，按理论与实测前体 m/z 的绝对误差选入，误差并列时按候选标识排序。节点表记录 database_matches 和 candidates_submitted，未提交的种子节点相应列留空。

The per-node candidate scoring limit is independent of the LC suspect workflow. Excess matches are selected by absolute precursor m/z error with identifier as the tie breaker. The node table includes database_matches and candidates_submitted. Seed-only nodes have no query counts.
