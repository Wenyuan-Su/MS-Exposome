# MS-Exposome

[**Download v1.0 for Windows x64**](https://github.com/Wenyuan-Su/MS-Exposome/releases/download/v1.0/MS-Exposome-v1.0-Windows-x64.zip) · [User guide](docs/Manual-en.md) · [Video tutorial](https://github.com/Wenyuan-Su/MS-Exposome/releases/download/v1.0/MS-Exposome-Tutorial.mp4) · [Release notes](https://github.com/Wenyuan-Su/MS-Exposome/releases/tag/v1.0) · [中文说明](README.zh-CN.md)

MS-Exposome v1.0 was developed to facilitate the structural annotation of unknown compounds in high-resolution mass spectrometry (HRMS) studies. The software provides six modules for GC–EI HRMS and LC–ESI HRMS analysis.

- **GC–EI HRMS** · Two modules independently predict electron ionization (EI) mass spectra and gas chromatographic retention indices. The results can be combined in a custom spectral library.
- **LC–ESI HRMS** · Four modules support suspect screening, molecular networking, network annotation propagation, and analogue searching.

Each module can be run independently from the project overview without programming. Methods saved in the desktop application can also be run from the command line for batch processing and reproducible analysis.

![MS-Exposome project overview with the six GC and LC modules and access to example projects](docs/images/overview-en.png)

## GC–EI HRMS

Predicted EI spectra extend GC–MS library coverage to compounds that lack experimental reference spectra. Retention indices provide complementary chromatographic evidence for candidate evaluation. Both modules accept a single SMILES string or multiple structures in CSV or SDF format.

### [EI mass spectrum prediction](docs/Manual-en.md#section-3)

This module predicts an EI mass spectrum from a chemical structure (*Compound-to-MS*). RDKit calculates a molecular fingerprint for each input structure. The neural electron ionization mass spectrometry (NEIMS) model uses this fingerprint to predict relative ion intensities at nominal *m/z* values.

### [Retention index prediction](docs/Manual-en.md#section-4)

The multimodal model developed by Matyushin and Buryak estimates the retention index (RI) from the molecular structure and the selected stationary phase. MS-Exposome pairs the predicted RI and EI spectrum by compound identifier to construct a custom library in MSP format.

![Predicted EI spectra and retention indices for three compounds, with the structure and spectrum of the selected compound](docs/images/gc-result-en.png)

*The [three-compound library](docs/gc-example.md) lists predicted retention indices and peak counts. The selected structure and its predicted EI spectrum appear below the table.*

## LC–ESI HRMS

For liquid chromatography with electrospray ionization (LC–ESI), suspect screening evaluates a predefined list of compounds. Molecular networking and analogue analysis extend the search to structurally related compounds beyond that list.

### [Suspect screening](docs/Manual-en.md#section-5)

The patRoon workflow supports feature detection, alignment, and grouping with algorithms including OpenMS and XCMS. Matching measured precursor masses against a suspect list identifies features of interest. GenForm or SIRIUS can assign candidate molecular formulas.

For features with tandem mass spectra (MS/MS), candidate chemical structures can be inferred from the observed spectra (*MS-to-Compound*). MS-Exposome supports spectral library matching and candidate evaluation with MetFrag or CSI:FingerID.

![Suspect screening settings with OpenMS for feature detection and alignment, SIRIUS for molecular formulas, and CSI:FingerID for structure annotation](docs/images/lc-annotation-en.png)

*In this example, only suspect hits with MS/MS spectra proceed to molecular formula assignment with SIRIUS and structure annotation with CSI:FingerID.*

### [Molecular networking with GNPS](docs/Manual-en.md#section-6)

MZmine processes centroided mzML files and exports a quantification table of all aligned features and an MGF file of representative MS/MS spectra. Shared feature identifiers link each spectrum to its quantitative measurements. Network construction takes place on the GNPS platform after submission of the exported files.

### [Network annotation propagation with ChemWalker](docs/Manual-en.md#section-8)

The network module runs an independent MetFrag search for each eligible spectrum. MetFrag ranks candidate structures by comparing predicted fragments with observed fragment ions. ChemWalker uses a random walk to rerank these structures based on two measures of similarity. Spectral similarity relates connected nodes, while structural similarity relates their candidate molecules. Verified structures can serve as seeds, allowing evidence to propagate beyond immediate neighbors within a connected component.

In the absence of verified seeds, the first eligible candidate at each participating node initializes the random walk. The [network example](docs/study-example.md) compares the original MetFrag rankings with ChemWalker rankings obtained with and without a verified seed.

![Candidate rankings for node 88874 with the original MetFrag rank, the ChemWalker rank, and the change in rank highlighted](docs/images/chemwalker-rankings-en.png)

*At node 88874, candidate 14637316 tied for 24th in the MetFrag ranking. With one verified seed, ChemWalker ranked it first among 213 candidates.*

### [Analogue searching with ModiFinder](docs/Manual-en.md#section-9)

ModiFinder compares the MS/MS spectrum of an unknown analogue with that of a structurally related reference compound. Fragment ions are matched at the same *m/z* or after adjustment for the precursor mass difference. Mapping the matched fragments onto the reference structure yields an atom-level ranking of potential modification sites.

This approach supports the investigation of analogues absent from the candidate database.

![ModiFinder scores potential modification sites on glutathione and displays the aligned MS/MS spectra in a mirror plot](docs/images/gnps2-result-en.png)

*The [GNPS2 example](docs/Manual-en.md#section-9) compares glutathione (upper spectrum) with S-hexylglutathione (lower spectrum). Red and blue peaks indicate shifted and unshifted matches, respectively.*

## Windows distribution

The [v1.0 archive](https://github.com/Wenyuan-Su/MS-Exposome/releases/download/v1.0/MS-Exposome-v1.0-Windows-x64.zip) (1.08 GiB) includes the desktop application, command-line interface, NEIMS CPU backend and pretrained weights, RI models, example datasets, source files, and offline manuals. A [SHA-256 checksum](https://github.com/Wenyuan-Su/MS-Exposome/releases/download/v1.0/MS-Exposome-v1.0-Windows-x64.zip.sha256) is available for verification. GitHub’s automatic source archives contain only the repository documentation.

| Component | Requirements and configuration |
| --- | --- |
| Operating system | 64-bit Windows 10 or 11 with .NET Framework 4.x |
| Storage | At least 3 GiB for the extracted application, base environment, and cache. The ZIP, optional tools, and analysis data require additional space. |
| Installation | The entire ZIP must be extracted to a writable folder. The first launch creates a dedicated Python 3.11 environment from the bundled packages. |
| Launchers | `MS-Exposome-EN.exe` (English), `MS-Exposome.exe` (Chinese), and `MS-ExposomeCLI.exe` (command line) |
| EI prediction | An AVX-capable x64 processor and the Microsoft Visual C++ x64 runtime. No GPU or additional model download is required. |
| Other components | **Tools and Environment** manages the [external tools required by each module](docs/Manual-en.md#section-1). |

## Reproducibility and citation

The following PowerShell command runs the three-compound EI prediction method from the extracted application directory. Each run requires a new output directory.

```powershell
.\MS-ExposomeCLI.exe run --method examples/methods/gc-ei-batch.json --out results/ei-batch
```

The output file `results/ei-batch/ei.msp` corresponds to the reference file `examples/gc/expected/ei.msp`, which contains three spectra with 103, 71, and 81 peaks, respectively.

Reproduction of an analysis requires the [software version](https://github.com/Wenyuan-Su/MS-Exposome/releases/tag/v1.0), saved method, component and database versions, and acquisition conditions. [CITATION.md](CITATION.md) lists the original publications, data sources, and third-party terms. Predicted spectra, retention indices, and candidate rankings provide evidence for annotation. Confirmation of compound identity requires independent evidence.

[Algorithms and input formats](docs/ALGORITHMS.md) · [Command-line reference](docs/CLI.md) · [MZmine export](docs/mzmine.md) · [Network inputs](docs/network-files.md)
