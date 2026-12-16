# MS-Exposome

**Mass spectrometry workflows for chemical exposome research**

[**Download v1.0 for Windows x64**](https://github.com/Wenyuan-Su/MS-Exposome/releases/download/v1.0/MS-Exposome-v1.0-Windows-x64.zip) · [Release notes](https://github.com/Wenyuan-Su/MS-Exposome/releases/tag/v1.0) · [Video tutorial](https://github.com/Wenyuan-Su/MS-Exposome/releases/download/v1.0/MS-Exposome-Tutorial.mp4) · [User guide](docs/Manual-en.md) · [中文说明](README.zh-CN.md)

MS-Exposome brings GC–MS library generation and LC–HRMS suspect screening into one Windows application. Starting from molecular structures, you can predict electron ionization (EI) spectra and retention indices and combine them in an MSP library. Starting from LC–HRMS data, you can screen a suspect list, inspect fragment evidence, and compare candidate rankings across a molecular network.

The desktop application and command-line interface share the same analysis methods. You can configure a workflow interactively, save its settings, and rerun it from PowerShell.

![Predicted EI spectrum and molecular structure for the first compound in the three-compound example](docs/images/gc-ei-result-en.png)

*The included GC example produces three predicted spectra. Selecting a row displays the compound structure and its spectrum at nominal m/z.*

## Getting started

1. **Download the [Windows ZIP](https://github.com/Wenyuan-Su/MS-Exposome/releases/download/v1.0/MS-Exposome-v1.0-Windows-x64.zip)** (1.08 GiB). A [SHA-256 checksum](https://github.com/Wenyuan-Su/MS-Exposome/releases/download/v1.0/MS-Exposome-v1.0-Windows-x64.zip.sha256) is available for verification. GitHub’s automatic source archives contain the documentation only.
2. **Extract the entire archive** to a new writable folder, such as `D:\MS-Exposome`. Keep the directory structure intact.
3. **Start the application.** Open `MS-Exposome-EN.exe` for English or `MS-Exposome.exe` for Chinese. The first launch creates a dedicated Python 3.11 environment from the bundled packages.
4. **Create a project** and choose a workflow. Open **Tools and Environment** to install or locate any [additional components](docs/Manual-en.md#section-1) required for that workflow.

**System requirements**

Windows 10 or 11 (64-bit), .NET Framework 4.x, and at least 3 GiB for the extracted files, base environment, and cache. Allow additional space for the ZIP, optional tools, and study data. You do not need to install Python or Anaconda separately.

### Try the three-compound GC example

The Windows release includes the NEIMS CPU backend and pretrained weights. EI prediction requires an AVX-capable x64 processor and the Microsoft Visual C++ x64 runtime. It runs without a GPU or a separate model download.

In **GC–EI Mass Spectrum Prediction**, select **Batch Structures**, choose **Load Example**, and run the prediction. Alternatively, open PowerShell in the extracted folder and run the same example with a fresh output directory.

```powershell
.\MS-ExposomeCLI.exe run --method examples/methods/gc-ei-batch.json --out results/ei-batch
```

Open `results/ei-batch/ei.msp` and compare it with `examples/gc/expected/ei.msp`. The reference file contains three records with 103, 71, and 81 peaks, respectively. To add retention indices, follow the [GC library example](docs/gc-example.md).

## Workflows

| Workflow | Starting material | Results |
| --- | --- | --- |
| [GC–EI spectrum prediction](docs/Manual-en.md#section-3) | A SMILES string or a CSV/SDF structure collection | Predicted EI spectra in MSP format |
| [GC retention index prediction](docs/Manual-en.md#section-4) | Structures and a stationary phase | Predicted indices and an optional combined EI–RI library |
| [LC–HRMS suspect screening](docs/Manual-en.md#section-5) | Sample manifest, suspect list, optional blanks and databases | Feature tables, suspect matches, molecular formulas, and candidate structures |
| [Molecular networking with GNPS](docs/Manual-en.md#section-6) | Centroided mzML files and optional sample metadata | A quantitative feature table and MS/MS spectra for submission to GNPS |
| [Network annotation with ChemWalker](docs/Manual-en.md#section-8) | Spectra, network edges, a candidate database, and optional verified seeds | MetFrag and ChemWalker rankings for each node |
| [Analogue analysis with ModiFinder](docs/Manual-en.md#section-9) | A reference structure and two MS/MS spectra | Aligned spectra and ranked candidate modification sites |

The [study examples](docs/study-example.md) illustrate two independent tasks. One exports positive- and negative-ion acquisitions for GNPS. The other uses a five-node network to compare candidate rankings with and without a verified seed.

## Documentation

- **Desktop** · [User guide](docs/Manual-en.md) · [Project overview](docs/images/overview-en.png) · [English video tutorial, MP4](https://github.com/Wenyuan-Su/MS-Exposome/releases/download/v1.0/MS-Exposome-Tutorial.mp4)
- **Methods** · [Algorithms and input formats](docs/ALGORITHMS.md) · [MZmine export](docs/mzmine.md) · [Network files](docs/network-files.md)
- **Automation** · [Command-line reference](docs/CLI.md) · [Reproducibility](docs/Manual-en.md#section-10)
- **Offline** · Open `Manual-en.html` or `Manual-zh.html` in the extracted folder. The Windows archive also includes the Python, R, and launcher source files.

## Citation and reproducibility

When reporting an analysis, cite [MS-Exposome v1.0 for Windows x64](https://github.com/Wenyuan-Su/MS-Exposome/releases/tag/v1.0) and the methods and datasets you used. Record the method file, component versions, database releases, and relevant instrument settings. [CITATION.md](CITATION.md) lists the original publications, data sources, and third-party terms.

Predicted spectra, retention indices, and candidate rankings support annotation. Compound identification requires independent evidence.
