# Analytical methods and input requirements

## GC

The reference method uses the original NEIMS EI model with a private CPU runtime and the Matyushin–Buryak RI model. EI masses are nominal. The RI example uses `5_%_Phenyl_methyl_siloxane`, model index 15. DB-5 is a different model category. Input the measured chemical form, including derivatization where applicable. Select EI or RI individually when only one model is appropriate. The RI output table identifies its column and the trained model DOI.

## LC suspect screening

| Stage | Options in the interface | Input and interpretation |
| --- | --- | --- |
| Feature finding | openms, xcms3, xcms, envipick, kpic2, piek, safd, sirius, bruker | The primary example uses centroided mzML. Legacy enviPick/KPIC2 routes need their compatible mzXML input. SAFD requires Julia with its upstream packages. Bruker requires supported vendor data, its own DataAnalysis installation and matching centroid data. |
| Grouping | openms, xcms3, xcms, kpic2, greedy, sirius | The SIRIUS route accepts analysis files directly and performs its own extraction and grouping. Pair it with SIRIUS feature finding. Match other choices to their supported data types and engines. |
| Suspect screening | patRoon screenSuspects | Positive and negative data are separate analyses. The target mass window is **±0.002 Da**, fixed across m/z. RT in the suspect input is in seconds; the evidence table records RT in minutes. Keep suspect hits when MS/MS is unavailable. |
| Formula | none, genform, sirius, bruker | GenForm uses the selected element set and optional atom-count intervals, e.g. C1-50H0-100. A bracketed maximum such as C[50] represents 0 to 50 atoms. SIRIUS requires a matching local interface. Bruker requires the vendor software. |
| Structure annotation | none, metfrag, library, sirius | MetFrag scores database candidates against fragments. Spectral library matching requires a reference MSP. SIRIUS/CSI:FingerID calls an external service and requires user authorization. |

The example uses an OpenMS noise threshold of 10,000 and a separate post-detection minimum feature intensity of 10,000. `--baseline-intensity` changes the finder threshold. `--min-feature-height` changes the subsequent filter and accepts 0 to turn it off. A legacy `--min-intensity` sets the starting value of both unless either is individually specified. Bruker uses its instrument method. Use the appropriate finder for the input format. The common relative tolerance (`--mass-ppm`, default 5 ppm) applies to relative settings exposed by OpenMS, centWave, enviPick, XCMS3 grouping, GenForm and SIRIUS annotation. XCMS3 PeakDensity grouping uses a 0.002 Da minimum bin width and the relative tolerance. Greedy, traditional XCMS and KPIC2 use a 0.002 Da grouping window. These settings are separate from the instrument isolation width or an algorithm's profile/binning constants. The MetFrag database and fragment tolerances are independently adjustable and default to 5 ppm. The desktop common tolerance sets their starting values. The CLI uses `--db-ppm` and `--fragment-ppm` for explicit overrides. The default absolute MetFrag fragment tolerance is 0 Da. `summary.json` records the effective settings. GenForm and MetFrag element filters are independent.

The patRoon MetFrag stage submits all eligible features by default and retains the top N scored candidates per aligned feature group, with N = 3 by default. The editable scoring limit (default 100 per feature) selects the candidates with the smallest absolute precursor m/z error in the eligible mass window. Equal errors are resolved by stable candidate identifier. MetFrag ranks the selected structures and the output retains up to the requested number of available scores. The coverage table distinguishes matched, submitted, scored and retained candidates. Keep N separate from the number of targets, and from all network settings. Associate each matched fragment with a single feature and candidate using both identifiers. A fragment can support more than one candidate. Reconstructed theoretical quantities are labeled; unsupported values remain empty.

The desktop sample-manifest editor accepts multiple sample groups and optional blanks. Select one or more files in the list, enter the replicate group and apply the change. If blank runs are provided, the generated manifest associates each sample group with the blank group. To use several independent blank groups, import a manifest with a `blank` group reference for each row. The LC candidate database defaults to patRoon's local PubChemLite. A custom database affects only that analysis. The run summary distinguishes suspect-hit records, distinct matched features, submitted features, scored features and the reasons an annotation is missing.

## Optional method examples

Use the following as method variations on a compatible dataset. The public primary example is not a substitute for vendor data, an MSP library, a valid subscription, or a supported acquisition method. In PowerShell from the kit directory, start with `MS-ExposomeCLI.exe patroon-run --samples samples.csv --suspects suspects.csv --polarity positive --ms2-mode isolated --out NEW_DIRECTORY` and add one or more options below before running. Use selected sample and blank data appropriate for the method. Every independent run requires a new output directory.

| Example | Additional CLI arguments |
| --- | --- |
| OpenMS with GenForm and MetFrag | `--finder openms --grouper openms --formula-method genform --compound-method metfrag --top-most 3` |
| XCMS3 / traditional xcms | `--finder xcms3 --grouper xcms3` or `--finder xcms --grouper xcms` |
| Native peak finding and grouping | `--finder piek --grouper greedy` |
| enviPick on compatible data | `--finder envipick --grouper openms` |
| KPIC2 on compatible data | `--finder kpic2 --grouper kpic2` |
| Experimental SAFD | `--finder safd --grouper greedy` |
| Bruker with vendor data | `--finder bruker --grouper openms --formula-method bruker` and provide the vendor path in the sample manifest raw column |
| SIRIUS feature finding/grouping only | `--finder sirius --grouper sirius --compound-method none` |
| SIRIUS formulas and CSI:FingerID | `--formula-method sirius --compound-method sirius --allow-sirius-web`; confirm the permitted use of the submitted data |
| Experimental library matching | `--compound-method library --library reference.msp` |
| Elemental constraints | `--formula-method genform --elements CHNOPS --compound-method metfrag --metfrag-element-ranges C1-50H0-100N0-10O0-10` |
| One candidate per group | `--top-most 1` |

The native supported combinations and file requirements are documented in the [patRoon handbook](https://rickhelmus.github.io/patRoon/handbook_bd/). Install missing optional components before selecting their algorithms.

## GNPS and network annotation

The complete MZmine final feature list and the spectrum-containing subset have different coverage. Preserve all feature rows. Export usable representative MS/MS spectra to MGF. GNPS performs network construction when a user submits the exported data. Retrieve spectral edges and spectra from the same job. GNPS identifiers are meaningful within that job.

Network annotation runs a separate MetFrag search per eligible spectrum and retains the original ranks. ChemWalker uses available verified seeds as restart sources in each eligible component. Without usable seeds it initializes from the first eligible candidate of each participating node. Structural and spectral similarity weights then contribute to the random walk. Starting candidates do not constitute confirmed identities. An isolated feature, incompatible adduct, missing spectrum or insufficient usable candidate links can preclude a reranked result. The MetFrag-only option disables the random walk. Review the per-node coverage and restart basis. See [network inputs and scope](network-files.md).

For LC annotation, MetFrag counts are inclusive on the candidate molecular formula, including hydrogen. Unlisted elements are unrestricted by this filter. SIRIUS `--sirius-element-ranges` defines a complete allowed alphabet (e.g. C1-50H0-100N0-10O0-20). Blank retains the SIRIUS defaults. CSI:FingerID structure databases are independently selected from the SIRIUS catalog, including registered searchable custom database IDs. Do not pass a local MetFrag CSV in place of a SIRIUS ID. See [CLI and example methods](CLI.md).

## ModiFinder analogue searching

The defaults reproduce the GNPS2 glutathione example. Alignment uses 40 ppm with a 0.02 Da cap. Maximum bond breaks can be 1, 2 or 3 (default 2). Ionization can be automatic from the known adduct, positive or negative. Choose shifted-only scoring (default) or combined shifted and unshifted scoring. Run again after changing a setting. Other workflows retain their own tolerances. The known spectrum extends up and the modified spectrum extends down. Each is scaled to its own base peak. Red denotes shifted matches, blue unshifted matches and grey unmatched peaks. The web display convention can also colour adjacent peaks. Inspect the pair table for exact assignments and select pairs with positive intensity on both sides for observed-signal counts. The example yields 196 substructures, 60 shifted and 90 unshifted pairs, with 11 and 10 positive-intensity pairs, respectively. See the [GNPS2 implementation](https://apps.gnps2.org/modifinder) and [ModiFinder paper](https://doi.org/10.1021/jasms.4c00061).
