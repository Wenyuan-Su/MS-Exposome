# GC example structures

In the Windows kit, open `examples/gc/` for the files described below.

The EI spectrum and retention index modules share the three structures in `../ri/compounds.csv`. The single-molecule example uses the first entry. The batch example uses all three entries in file order. Compound names containing commas are quoted in the CSV. `structures.sdf` contains the same three structures.

GC-EI 谱图与保留指数模块使用同一份结构清单 `../ri/compounds.csv`。单分子示例载入第一条记录，批量示例按文件顺序载入三条记录。`structures.sdf` 提供相同结构的 SDF 格式。

| Compound | InChIKey | Predicted RI¹ |
| --- | --- | ---: |
| 5,6-Dihydro-4H-benz[de]anthracene | VFZDNSWGNPSQLY-UHFFFAOYSA-N | 2124.0676 |
| 4-Azafluorene | FWEHZHRUCQRSJP-UHFFFAOYSA-N | 1615.5747 |
| 3H-phenalene-1,2-dione | DRCKWAYESBXMBQ-UHFFFAOYSA-N | 1960.6724 |

¹ Predicted for 5% phenyl methyl siloxane, model column 15. 所有 RI 均为 5% 苯基甲基聚硅氧烷固定相（模型编号 15）的预测值。

## Running the examples / 运行示例

From the Windows kit directory, choose a fresh output folder for each command. 在 Windows 程序目录下运行以下命令，每条命令使用新的结果目录。

```powershell
.\MS-ExposomeCLI.exe run --method examples/methods/gc-ei-single.json --out results/ei-single
.\MS-ExposomeCLI.exe run --method examples/methods/gc-ri-single.json --out results/ri-single
.\MS-ExposomeCLI.exe run --method examples/methods/gc-ei-batch.json --out results/ei-batch
.\MS-ExposomeCLI.exe run --method examples/methods/gc-ri-batch.json --out results/ri-batch
.\MS-ExposomeCLI.exe gc-library-assemble --msp results/ei-batch/ei.msp --ri results/ri-batch/ri.csv --out results/library
```

`expected/ei.msp` and `expected/predicted.sdf` contain NEIMS predictions. `expected/ri.csv` contains the ensemble RI and four individual model predictions. `expected/ei-ri.msp` contains three paired records. All spectra and indices in these files are model outputs.

`expected/ei.msp` 和 `expected/predicted.sdf` 保存 NEIMS 预测谱图，`expected/ri.csv` 保存集成预测 RI 与四个子模型的预测值，`expected/ei-ri.msp` 保存合并后的三条预测谱库记录。
