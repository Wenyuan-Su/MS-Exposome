# MS-Exposome command-line reference

Open PowerShell in the Windows kit. The console launcher uses a dedicated Python environment. Choose a new folder for each output.

~~~powershell
.\MS-ExposomeCLI.exe --install
.\MS-ExposomeCLI.exe --doctor
.\MS-ExposomeCLI.exe --settings
.\MS-ExposomeCLI.exe --tool jdk8
.\MS-ExposomeCLI.exe --tool patroon
.\MS-ExposomeCLI.exe --tool mzmine
.\MS-ExposomeCLI.exe --tool network
.\MS-ExposomeCLI.exe --tool modifinder
.\MS-ExposomeCLI.exe account mzmine status
.\MS-ExposomeCLI.exe account sirius status
~~~

## Run the six workflows

~~~powershell
.\MS-ExposomeCLI.exe run --method examples/methods/gc-ei-single.json --out results/ei-single
.\MS-ExposomeCLI.exe run --method examples/methods/gc-ei-batch.json --out results/ei-batch
.\MS-ExposomeCLI.exe run --method examples/methods/gc-ri-single.json --out results/ri-single
.\MS-ExposomeCLI.exe run --method examples/methods/gc-ri-batch.json --out results/ri-batch
.\MS-ExposomeCLI.exe gc-library-assemble --msp results/ei-batch/ei.msp --ri results/ri-batch/ri.csv --out results/ei-ri
.\MS-ExposomeCLI.exe run --method examples/methods/patroon.json --out results/patroon
.\MS-ExposomeCLI.exe run --method examples/methods/mzmine.json --out results/fbmn
.\MS-ExposomeCLI.exe run --method examples/methods/network.json --out results/rerank
.\MS-ExposomeCLI.exe run --method examples/methods/analogue.json --out results/analogue
.\MS-ExposomeCLI.exe run --method examples/methods/analogue-glutathione-positive.json --out results/glutathione-positive
.\MS-ExposomeCLI.exe run --method examples/methods/analogue-glutathione-negative.json --out results/glutathione-negative
~~~

The MZmine method uses both full study acquisitions included in `examples/study/mzmine`. The network method uses the five-node component 6164 in `examples/study/chemwalker-6164`, independently retrieves MetFrag candidates and focuses on node 88874. The supplied candidate database subset is specific to this component. For short installation checks use `mzmine-install-check.json` and `network-install-check.json`. See [GNPS result downloads](Manual-en.md#gnps-result-download).

Use the desktop's **Save Method** button to export a method. Schema `ms-exposome.method/1` stores a list of public analysis commands as tokens. Path prefixes `${kit}`, `${out}`, `${method}` and `${project}` resolve relative paths. Use --project to point to an external input directory when a method uses `${project}`.

For command help use `.\MS-ExposomeCLI.exe COMMAND --help`. The installed console command is `ms-exposome`. Python users can invoke `python -m ms_exposome` from the active environment. For the standalone R example, use `Rscript examples/patroon/run_demo.R results/r-demo 3 genform` with the patRoon 3.1.0 Rscript. For LC, --max-targets 0 runs all eligible features and --top-most 3 retains up to three candidates per feature.

## LC annotation and ChemWalker examples

```powershell
.\MS-ExposomeCLI.exe patroon-run --demo --scope suspects --compound-method metfrag --metfrag-element-ranges C1-50H0-100 --max-candidates 100 --top-most 3 --out results/lc-metfrag
.\MS-ExposomeCLI.exe run --method examples/methods/patroon-sirius-csi.json --allow-sirius-web --out results/csi-pubchem
.\MS-ExposomeCLI.exe run --method examples/methods/network-seedless.json --out results/network-seedless
```

The default LC scope, `suspects`, selects eligible suspect hits with MS/MS. Set `--scope all-ms2` to include other eligible features with MS/MS. MetFrag molecular formula bounds are inclusive and check hydrogen. Omitted elements are unrestricted by that filter. GenForm, SIRIUS and the network workflow have independent settings.

The SIRIUS example requires a compatible local client, access to the structure service and authorization to submit spectra. It selects `--sirius-element-ranges C1-50H0-100N0-10O0-20` and `--sirius-structure-databases PUBCHEM`. A SIRIUS range defines the complete allowed alphabet. Leave it blank to retain the engine defaults. Omit the database option for the default search, choose a named database such as BIO or PUBCHEM, or specify a comma-separated list of searchable IDs from the local SIRIUS installation. Custom structures must be registered in SIRIUS. The MetFrag CSV is used only by MetFrag.

The seedless method deliberately excludes the verified seed input bundled with component 6164 using `--omit-source-field seeds`. It retains spectral edges and reruns the candidate search. When supplying individual files, simply omit `--seeds`. For fragmentation scores alone, add `--metfrag-only`. This explicitly disables the walk. `--no-seeds` is its historical alias and should not be used to request a seedless walk.

The desktop writes UTF-8 run logs. LC summaries distinguish selected features, submitted MetFrag queries and features with scored candidates. Network summaries distinguish input graph size, selected nodes and usable results. Preserve the original settings and input files when interpreting a run.

## GNPS2 ModiFinder parameters

```powershell
.\MS-ExposomeCLI.exe analogue --demo --out results/gnps2-example
.\MS-ExposomeCLI.exe analogue --gnps-input examples/analogue/gnps2-glutathione.json --ppm 5 --ionization positive --scoring combined --out results/alternative
```

Use `--max-bond-breaks 1|2|3`, `--ionization auto|positive|negative`, `--scoring shifted|combined` and `--ppm N`. Two-column text imports take `--reference-precursor` and `--target-precursor`. A saved `analogue-input.json` from a previous run can be supplied to `--gnps-input`.

For LC MetFrag, `--max-candidates 50 --top-most 5` scores up to 50 structures for each eligible feature and retains up to five ranked results. On exceeding the scoring limit the closest precursor m/z matches enter scoring, with a stable candidate ID resolving ties. The independent network import option `--max-candidates` limits structures scored per node. Its default is 1000.

The GC single-structure and batch methods use the [three-compound example](gc-example.md) for both EI and RI prediction. Use the two batch results to create a three-record EI and RI library.
