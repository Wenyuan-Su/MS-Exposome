# MS-Exposome v1.0 User Guide

[Project home](../README.md) · [中文手册](Manual-zh.md)

**GC–HRMS  /  LC–HRMS** · Desktop and command-line workflows for chemical exposome research

![The six analysis modules in Project Overview.](images/overview-en.png)

*The six analysis modules in Project Overview.*

| Workflow | Inputs | Outputs |
| --- | --- | --- |
| [GC–EI Mass Spectrum Prediction](#section-3) | One SMILES or a structure table | EI spectra (MSP) |
| [GC Retention Index Prediction](#section-4) | Structures, column type and optional EI library | RI table and optional combined MSP library |
| [LC–HRMS Suspect Screening](#section-5) | Sample manifest, suspect list, optional blanks and database | Features, suspect hits and optional formula and structure evidence |
| [Molecular Networking (GNPS)](#section-6) | Centroided mzML and optional sample metadata | GNPS quantification table and MS/MS spectra (MGF) |
| [Network Annotation Propagation (ChemWalker)](#section-8) | GNPS spectra, spectral edges, candidate database and optional verified seeds | MetFrag and ChemWalker candidate ranks by node |
| [Analogue Searching (ModiFinder)](#section-9) | Known structure and paired MS/MS spectra | Predicted sites, atom ranks and aligned mirror spectra |

## Contents

1. [Installation and external tools](#section-1)
2. [Projects, methods and results](#section-2)
3. [GC–EI mass spectrum prediction](#section-3)
4. [GC retention indices and MSP libraries](#section-4)
5. [LC–HRMS suspect screening](#section-5)
6. [Molecular networking (GNPS)](#section-6)
7. [Download results from a GNPS task](#gnps-result-download)
8. [Network annotation propagation (ChemWalker)](#section-8)
9. [Analogue searching (ModiFinder)](#section-9)
10. [Code and reproducibility](#section-10)

<a name="section-1"></a>

## Installation and external tools

Extract the entire distribution to a writable folder on 64-bit Windows. Launch `MS-Exposome-EN.exe` for English, `MS-Exposome.exe` for Chinese, or `MS-ExposomeCLI.exe` for scripts. Open the program from the extracted folder. Use a new extraction folder when updating and retain existing projects.

The launcher creates a private Python 3.11 environment from the included runtime. Python, R and Anaconda do not need to be preinstalled. In Tools and Environment, install or locate the engines needed for your workflows. Allow disk space for the archive, its extracted contents, the private environment, optional tools and study results.

| Workflow | Requirements and first use |
| --- | --- |
| GC–EI | An AVX-capable x64 CPU, Microsoft VC++ x64 runtime, NEIMS weights and the included CPU backend. With the external-checkpoint edition, select an authorized copy of the original weights. No GPU is required. |
| GC RI | Install or select 64-bit Java 8. The model is supplied in models/ri. The RI page checks the Java major version. |
| LC–HRMS | Configure the Rscript supplied with patRoon 3.1.0 and the selected engines. The example uses OpenMS, GenForm, MetFrag and local PubChemLite. |
| GNPS | Install or locate MZmine 4.9.14 and sign in through its official window. Submit network jobs separately on GNPS. |
| ChemWalker | Configure the network MetFrag installation, its Java runtime and a candidate database. A component-specific candidate subset is included for the study example. |
| ModiFinder | The default GNPS2 workflow runs offline with the RDKit runtime included in the desktop installation. Install the separate Python ModiFinder 1.5.6 backend in tool settings only for native MGF methods. |

~~~powershell
.\MS-ExposomeCLI.exe --install
.\MS-ExposomeCLI.exe --doctor
.\MS-ExposomeCLI.exe --settings
~~~

Use the official MZmine and SIRIUS sign-in windows with your own account. The originating tools manage credentials. If the local SIRIUS projects service denies access, review sign-in and project access in the official window before retrying. Computation runs through command-line engines. SIRIUS feature detection and online CSI:FingerID structure annotation are separate operations. Check service access and the permitted data-submission scope before enabling online computation.

<a name="section-2"></a>

## Projects, methods and results

Create a project and open a workflow. Load Example is below the introductory text. Review or change the inputs before running. Save Method stores the configuration. Load Method opens the settings for editing. Multi-step methods retain their individual arguments. Each run requires a new results directory.

Runs and Results displays the primary results first. Show Technical Files gives access to parameters, logs and available RDS files. Preview counts distinguish the displayed rows from the complete output. After moving a project, check paths to external inputs and the local engine configuration.

<a name="section-3"></a>

## GC–EI mass spectrum prediction

Use Single Molecule for a name and SMILES, or Batch Structures for CSV/SDF input and configurable identifier and structure fields. Load the example for the active mode, then predict. The default CSV columns are compound_id and smiles. Review exclusions when Skip Invalid Structures is enabled.

The ei.msp output contains predicted EI spectra at nominal m/z. Select a compound to display its structure and spectrum. Drag the divider to resize the plot or double-click to restore its default height. Supply the chemical form actually analyzed, including derivatization if applicable.

~~~powershell
.\MS-ExposomeCLI.exe run --method examples/methods/gc-ei-single.json --out results/ei-single
.\MS-ExposomeCLI.exe run --method examples/methods/gc-ei-batch.json --out results/ei-batch
~~~

![Single-molecule input with the example structure displayed.](images/gc-input-en.png)

*Single-molecule input with the example structure displayed.*

![Batch input with all three compounds in the example CSV.](images/gc-batch-en.png)

*Batch input with all three compounds in the example CSV.*

![Predicted EI spectra. Select a compound to inspect its structure and spectrum.](images/gc-ei-result-en.png)

*Predicted EI spectra. Select a compound to inspect its structure and spectrum.*

<a name="section-4"></a>

## GC retention indices and MSP libraries

Single-molecule and batch modes are available. The study uses `5_%_Phenyl_methyl_siloxane`, model column 15. The ri.csv output records the column and predictions. On this page, select the predicted EI spectra and retention indices, then choose Create MSP Library. Use unique compound identifiers and consistent structures. Check duplicate, missing or conflicting entries in the assembly report.

~~~powershell
.\MS-ExposomeCLI.exe run --method examples/methods/gc-ri-single.json --out results/ri-single
.\MS-ExposomeCLI.exe run --method examples/methods/gc-ri-batch.json --out results/ri-batch
.\MS-ExposomeCLI.exe gc-library-assemble --msp results/ei-batch/ei.msp --ri results/ri-batch/ri.csv --out results/library
~~~

![RI predictions for the three structures on the 5% phenyl methyl siloxane stationary phase.](images/gc-ri-result-en.png)

*RI predictions for the three structures on the 5% phenyl methyl siloxane stationary phase.*

| Example compound | Predicted EI peaks | Predicted RI (column 15) |
| --- | --- | --- |
| 5,6-Dihydro-4H-benz\[de\]anthracene | 103 | 2124.0676 |
| 4-Azafluorene | 71 | 1615.5747 |
| 3H-phenalene-1,2-dione | 81 | 1960.6724 |

![Select the EI spectra and RI results from the project to create the MSP library.](images/gc-assembly-en.png)

*Select the EI spectra and RI results from the project to create the MSP library.*

![The combined MSP contains three records. Each pairs the EI peaks with the predicted RI of the same structure.](images/gc-result-en.png)

*The combined MSP contains three records. Each pairs the EI peaks with the predicted RI of the same structure.*

<a name="section-5"></a>

## LC–HRMS suspect screening

Load the patRoon reference example or select study samples and a suspect list. Blanks are optional. Assign sample groups or import a sample manifest. Run polarities separately and select the acquisition mode matching the data. Suspect screening can run alone or continue to formula and structure annotation.

| Stage | Options and conditions |
| --- | --- |
| Feature detection | OpenMS, XCMS3, XCMS, enviPick, KPIC2, piek, SAFD, SIRIUS, Bruker DataAnalysis |
| Grouping | OpenMS, XCMS3, XCMS, KPIC2, greedy, SIRIUS |
| Formula | None, GenForm, SIRIUS, Bruker DataAnalysis |
| Structures | None, MetFrag, spectral library matching, SIRIUS / CSI:FingerID |

The feature-detection threshold is algorithm-specific. Post-detection intensity filtering is a separate step. Suspect matching uses ±0.002 Da. Relative mass matching defaults to 5 ppm where supported. Consult the saved settings for effective values. GenForm and MetFrag have separate elemental constraints. SAFD requires Julia, Bruker workflows require compatible vendor data and software, and some legacy methods require compatible mzXML input.

The default local MetFrag candidate database is PubChemLite. The analysis submits all eligible features in the selected scope and retains up to three scored candidates per feature by default. This number is editable.  The results present features, suspect and precursor matches, optional formulas, candidate structures and matched fragments. Follow feature_id and candidate_id to inspect the corresponding precursor and fragment evidence.

~~~powershell
.\MS-ExposomeCLI.exe run --method examples/methods/patroon.json --out results/suspect-screening
& ".\tools\patroon\R\bin\Rscript.exe" examples/patroon/run_demo.R results/r-demo 3 genform
~~~

Use the Rscript distributed with patRoon. Substitute the executable path if the engine is installed elsewhere. The R example writes complete outputs to the new directory specified in the command.

### Selecting, scoring and retaining MetFrag candidates

![Both limits are editable. The first controls how many candidates enter scoring for one feature. The second controls how many scored candidates appear in the output.](images/lc-metfrag-limits-en.png)

*Both limits are editable. The first controls how many candidates enter scoring for one feature. The second controls how many scored candidates appear in the output.*

Database matching uses the specified adduct, mass tolerance and active element bounds. With 120 matches, a scoring limit of 50 and a retention count of 5, the 50 candidates with the smallest absolute precursor m/z error enter MetFrag. The output contains the five highest-scoring available candidates in that set. Ties in mass error are resolved by a stable database identifier. Isomers can be excluded before fragmentation scoring. Increase the scoring limit to include more of them.

The coverage table distinguishes database matches, candidates submitted, scoring results and candidates retained. Live progress counts processed features against the selected total. Features with no candidate count as processed.

~~~powershell
.\MS-ExposomeCLI.exe patroon-run --demo --scope suspects --compound-method metfrag --max-candidates 50 --top-most 5 --out results/lc-50-5
~~~

![Live MetFrag progress for a running job. The denominator is the number of features submitted.](images/lc-progress-en.png)

*Live MetFrag progress for a running job. The denominator is the number of features submitted.*

Open `patroon-candidate-limits.json` from the example methods directory to score up to three candidates and retain up to two per feature.

### Choose the features to annotate

Features to Annotate applies to formula and structure annotation. The default submits every eligible suspect hit with MS/MS. All features with MS/MS also submits eligible features without a suspect match. MetFrag Candidates to Retain per Feature controls its output rows. Use the log and coverage table to distinguish suspect hits, features eligible in the selected scope, submissions and features returning candidates.

![Example LC settings with PubChem selected for CSI:FingerID and four allowed elements for formula identification.](images/lc-annotation-en.png)

*Example LC settings with PubChem selected for CSI:FingerID and four allowed elements for formula identification.*

| Method | Atom limits and databases |
| --- | --- |
| GenForm | Set allowed elements and optional atom count intervals for GenForm formula calculation. |
| MetFrag | Enter inclusive bounds for the candidate formula in one field, e.g. C1-50H0-100. Hydrogen is checked. Unlisted elements are unrestricted by this filter. Leave blank for no atom count filter. The default is local PubChemLite. A compatible CSV may be selected. |
| SIRIUS | Select SIRIUS formulas or CSI:FingerID to set a formula range. Blank uses the SIRIUS defaults. A supplied range defines the full permitted element set, e.g. C1-50H0-100N0-10O0-20. Include chlorine, sulfur or other elements explicitly to allow them. |
| CSI:FingerID | Choose the SIRIUS default, BIO, PubChem or other searchable structure databases. Enter multiple IDs separated by commas. Register any custom database with the current SIRIUS installation first. To search the same structures as PubChemLite, import those structures into SIRIUS and select their database ID. The MetFrag CSV is not automatically used by CSI:FingerID. |

Saving or loading a method sends no spectra. Sign in with your own SIRIUS account and authorize transmission before submitting an annotation job. Supply the authorization flag when replaying a saved method from the CLI.

~~~powershell
.\MS-ExposomeCLI.exe run --method examples/methods/patroon-sirius-csi.json --allow-sirius-web --out results/csi-pubchem
~~~

### R configuration and replay

The R entry point reads settings.json. Keep this file, run_patroon.R, its companion R scripts and the associated inputs together. GenForm, MetFrag and SIRIUS settings are stored separately. See sirius_parameters.json for effective SIRIUS settings. Replaying online steps directly with run_patroon.R also requires --allow-sirius-web. The example below uses the Rscript in the patRoon installation.

~~~powershell
& ./tools/patroon/R/bin/Rscript.exe examples/patroon/run_demo.R results/r-csi 3 none --compound-method=sirius --sirius-element-ranges=C1-50H0-100N0-10O0-20 --sirius-structure-databases=BIO --allow-sirius-web
~~~

<a name="section-6"></a>

## Molecular networking (GNPS)

Load Example selects the included M1S01_pos.mzML and M1S01_NEG.mzML acquisitions. For a study, select centroided mzML files or a folder. Sample metadata in TSV format is optional. Set polarity, noise, feature height and alignment as appropriate. Leave the RT range empty to process the entire acquisition.

Export GNPS Files runs feature detection, alignment and export with MZmine 4.9.14. Quantification retains every final feature. The MGF contains representative spectra where MS/MS is available. Open the upload folder for the chosen polarity and submit quantification.csv, features.mgf and optional metadata on GNPS. Select Generate mzbatch Only to save the processing method without executing it.

~~~powershell
.\MS-ExposomeCLI.exe run --method examples/methods/mzmine.json --out results/fbmn
.\MS-ExposomeCLI.exe run --method examples/methods/mzmine-install-check.json --out results/fbmn-install-check
~~~

<a name="gnps-result-download"></a>

## Download results from a GNPS task

These download entries refer to the study task `b726d469e05f4262ab18fd6b6fe1e2b9`. For another job, use its task ID and verify that the spectra, edges and node identifiers refer to that job. The packaged example works without a GNPS connection.

| Download entry | Desktop input |
| --- | --- |
| [`spec/`](https://gnps.ucsd.edu/ProteoSAFe/DownloadResultFile?task=b726d469e05f4262ab18fd6b6fe1e2b9&block=main&file=spec/) | Representative MS/MS (MGF). The MGF submitted for that same job is also suitable. |
| [`networking_pairs_results_file_filtered/`](https://gnps.ucsd.edu/ProteoSAFe/DownloadResultFile?task=b726d469e05f4262ab18fd6b6fe1e2b9&block=main&file=networking_pairs_results_file_filtered/) | Spectral similarity edge list. A weighted spectral GraphML is also supported. |
| [`clusterinfo_summary/`](https://gnps.ucsd.edu/ProteoSAFe/DownloadResultFile?task=b726d469e05f4262ab18fd6b6fe1e2b9&block=main&file=clusterinfo_summary/) | Node and component summary. Optional when the network supplies sufficient information. |
| [`DB_result/`](https://gnps.ucsd.edu/ProteoSAFe/DownloadResultFile?task=b726d469e05f4262ab18fd6b6fe1e2b9&block=main&file=DB_result/) | Spectral library evidence. Verify node-to-structure assignments before creating the seed table. Provide the MetFrag candidate database separately. |

<a name="section-8"></a>

## Network annotation propagation (ChemWalker)

Load the example to select target 88874 in component 6164, with five nodes, five edges and seed 95957. Inputs include spectra, edges, an optional node table, the verified seed and a component-specific candidate database. For another study, choose the individual inputs or import a GNPS job folder or ZIP.

| Mode | Scope |
| --- | --- |
| Rerank All Nodes | All nodes connected by spectral similarity edges. Isolated spectra are reported separately. |
| Rerank a Target Node | Enter a target ID. The complete connected component is processed and the target results open first. |

This branch runs MetFrag independently of patRoon. The example retrieves candidates at 5 ppm for four unknown nodes and uses all component edges and the verified seed for reranking. Three nodes in the example have a documented \[M+H\]+ assumption. Review adducts and polarity for new data.  Inspect original ranks, propagated ranks, rank changes and node status.

The supplied PubChemLite subset is for reproducing this component. Select a database covering the intended chemical space for a new network.

~~~powershell
.\MS-ExposomeCLI.exe run --method examples/methods/network.json --out results/network-6164
.\MS-ExposomeCLI.exe run --method examples/methods/network-install-check.json --out results/network-install-check
~~~

![The example edge table contains only component 6164. Import the complete network edges to see the full-network counts.](images/network-scope-en.png)

*The example edge table contains only component 6164. Import the complete network edges to see the full-network counts.*

Reranking scope and scoring mode are separate choices. Rerank All Nodes processes the supplied nodes on non-self spectral edges. Rerank a Target Node processes the complete connected component containing the target. The scope summary gives input component, networked node and selected node counts. Loading component 6164 does not download its parent network.

| Calculation | Evidence and interpretation |
| --- | --- |
| ChemWalker with verified seeds | Use available verified seed structures as restart sources in that component and rerank unknown-node candidates. |
| ChemWalker without verified seeds | Leave the seed input empty and run ChemWalker. Components without a usable seed initialize the walk from each node’s first eligible candidate. Spectral and candidate-structure similarities contribute to reranking. These starting candidates are hypotheses. Reranking requires usable links between candidates. |
| MetFrag only | Return fragmentation-based candidate ranks without a random walk. Keep this option disabled for seedless reranking. |

Results retain the original MetFrag ranks, ChemWalker ranks, rank changes and restart basis. Inspect node-summary.csv and import.json for scored, reranked, isolated or skipped nodes. A rank change does not confirm a structure.

~~~powershell
.\MS-ExposomeCLI.exe run --method examples/methods/network-seedless.json --out results/network-seedless
~~~

The network branch uses its own per-node scoring limit. Precursor mass error determines which excess matches enter MetFrag before ChemWalker reranking. The node summary reports matched, submitted, scored and reranked candidate counts.

<a name="section-9"></a>

## Analogue searching (ModiFinder)

Select Load Example or supply the known compound and modified analogue separately. The known compound requires a SMILES. The optional modified SMILES enables a structural check of the attachment site. On each side, enter peaks (m/z and intensity per line), precursor m/z and adduct. Paste a peak list, import TXT or MGF, resolve a USI, or retrieve a feature from a GNPS2 task. Only remote spectrum retrieval requires internet access.

The defaults reproduce the GNPS2 glutathione example. Alignment uses 40 ppm with a 0.02 Da cap. Maximum bond breaks can be 1, 2 or 3 (default 2). Ionization can be automatic from the known adduct, positive or negative. Choose shifted-only scoring (default) or combined shifted and unshifted scoring. Run again after changing a setting. Other workflows retain their own tolerances.

The reference is glutathione (CCMSLIB00005464443, precursor 308.0911) and the target is S-hexyl-glutathione (CCMSLIB00005464589, precursor 392.1850). The web example sets both adducts to \[M−H\]−. The library records identify both as \[M+H\]+. The application displays the discrepancy and preserves the selected settings. Set both adducts to \[M+H\]+ to analyse the spectra using the recorded polarity.

The known spectrum extends up and the modified spectrum extends down. Each is scaled to its own base peak. Red denotes shifted matches, blue unshifted matches and grey unmatched peaks. The web display convention can also colour adjacent peaks. Inspect the pair table for exact assignments and select pairs with positive intensity on both sides for observed-signal counts. The example yields 196 substructures, 60 shifted and 90 unshifted pairs, with 11 and 10 positive-intensity pairs, respectively.

Atom indices start at zero in the reference SMILES order. The example ranks C7 (0.355), C8 (0.323) and S9 (0.322) highest. The modified structure identifies S9 as the attachment site, ranked third by prediction. The modified structure is excluded from scoring. The output contains the input spectra, parameters, figures, atom ranking and peak evidence. Existing Python ModiFinder 1.5.6 MGF methods remain available through the CLI with their original one-based atom labels.

~~~powershell
.\MS-ExposomeCLI.exe analogue --demo --out results/gnps2-example
.\MS-ExposomeCLI.exe analogue --gnps-input examples/analogue/gnps2-glutathione.json --ppm 5 --ionization positive --scoring combined --out results/alternative
~~~

![Analogue searching (ModiFinder)](images/gnps2-input-en.png)

![Analogue searching (ModiFinder)](images/gnps2-result-en.png)

<a name="section-10"></a>

## Code and reproducibility

Run the examples in PowerShell from the kit directory. CLI and desktop share the same saved methods. In the active environment the Python entry point is `python -m ms_exposome`. Preserve the project, analysis method, input checksums, database version, model and stationary phase, software versions, GNPS task ID and seed evidence. See CITATION.md in the kit for citations and third-party notices.

### Reading run logs

Select the run in Runs and Results and open its log. Desktop logs use UTF-8. Native process lines are decoded before display. For WinError 3, check the path shown in that entry against the installed tool location. After correcting the path, submit a new run. Existing log files remain unchanged.
