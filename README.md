# Multiome Midbrain Analysis Pipeline

A bioinformatics pipeline for single-cell multiome (RNA-seq + ATAC-seq) analysis of the human midbrain, processing 20 samples from the ASAP study.

## Repository Structure

```
Multiome_Midbrain/
├── 00_cellranger/       # Stage 0: Cellranger-arc library preparation
│   └── writeLibraryCSV4CellrangerArc.sh
├── 01_archr/            # Stage 1: ArchR ATAC-seq analysis
│   └── archr.r
├── 02_peakcalling/      # Stage 2: Pseudobulk peak calling per cell type
│   ├── 01_removeDuplicateFrom10XscATACBAMperSample.sh
│   ├── 02_removeDuplicateFrom10XscATACBAMperCellType2.sh
│   ├── 03_runCellTypePseudobulkPeakcalling.sh
│   └── 04_runBedtools4CellTypeUniquePeaks.sh
├── 03_aqtl/             # Stage 3: Accessibility QTL analysis
│   └── matrix_eQTL2.r
└── README.md
```

## Pipeline Overview

| Stage | Directory | Description |
|-------|-----------|-------------|
| 0 | `00_cellranger` | Prepares library CSV files and runs cellranger-arc to generate count matrices from FASTQ files |
| 1 | `01_archr` | Runs the ArchR pipeline for ATAC-seq quality control, doublet detection, dimensionality reduction, clustering, and cell type annotation |
| 2 | `02_peakcalling` | Filters reads, removes duplicates, extracts cell-type-specific BAMs, and performs pseudobulk peak calling with MACS2 |
| 3 | `03_aqtl` | Identifies accessibility QTLs (aQTLs) associating SNPs with chromatin accessibility peaks using MatrixEQTL |

## Prerequisites

### Software

- [Cell Ranger ARC](https://support.10xgenomics.com/single-cell-multiome-atac-gex/software/pipelines/latest/what-is-cell-ranger-arc) (10x Genomics multiome preprocessing)
- [R](https://www.r-project.org/) (≥ 4.0)
- [samtools](http://www.htslib.org/)
- [bedtools](https://bedtools.readthedocs.io/)
- [MACS2](https://github.com/macs3-project/MACS)
- [Conda](https://docs.conda.io/) (for environment management)

### R Packages

- [ArchR](https://www.archrproject.com/)
- [MatrixEQTL](https://cran.r-project.org/package=MatrixEQTL)
- [Seurat](https://satijalab.org/seurat/)
- [pheatmap](https://cran.r-project.org/package=pheatmap)
- [ggplot2](https://ggplot2.tidyverse.org/)
- [patchwork](https://patchwork.data-imaginist.com/)
- [VennDiagram](https://cran.r-project.org/package=VennDiagram)

### Reference Genome

- GRCh38 (Human), specifically `refdata-cellranger-arc-GRCh38-2020-A-2.0.0`

### Compute Environment

The shell scripts use the **LSF** (Load Sharing Facility) job scheduler (`bsub`) and require an HPC cluster with at least 64 GB of memory per job.

## Using This Project in VS Code

### Recommended Extensions

Install these VS Code extensions for the best development experience:

| Extension | Marketplace ID | Purpose |
|-----------|---------------|---------|
| R | `REditorSupport.r` | R language support, syntax highlighting, code completion |
| ShellCheck | `timonwong.shellcheck` | Shell script linting and error detection |
| GitHub Copilot | `GitHub.copilot` | AI-powered code suggestions |
| GitHub Copilot Chat | `GitHub.copilot-chat` | Interactive AI assistant for code questions |
| Remote - SSH | `ms-vscode-remote.remote-ssh` | Connect to HPC clusters where the pipeline runs |
| GitLens | `eamodio.gitlens` | Enhanced Git integration |

### Setup Steps

1. **Clone the repository**

   ```bash
   git clone https://github.com/MingmingLu129/Multiome_Midbrain.git
   ```

2. **Open in VS Code**

   ```bash
   cd Multiome_Midbrain
   code .
   ```

3. **Install recommended extensions** — When prompted by VS Code, install the
   recommended extensions listed above, or install them manually from the
   Extensions panel (`Ctrl+Shift+X` / `Cmd+Shift+X`).

4. **Connect to your HPC cluster** — Because this pipeline requires an HPC
   environment with LSF, use the **Remote - SSH** extension to connect VS Code
   to your cluster:
   - Open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`).
   - Select **Remote-SSH: Connect to Host…** and enter your cluster's SSH
     address.
   - Once connected, open the cloned repository on the remote machine.

5. **Activate the Conda environment** — Open the integrated terminal
   (`Ctrl+`` / `Cmd+``) and activate the environment used by the scripts:

   ```bash
   conda activate ArchR
   ```

### Using GitHub Copilot Agent in VS Code

GitHub Copilot provides an AI coding agent directly in VS Code that can help
you understand, modify, and extend this pipeline.

1. **Open Copilot Chat** — Click the Copilot icon in the Activity Bar or press
   `Ctrl+Shift+I` (`Cmd+Shift+I` on macOS) to open the chat panel.

2. **Ask questions about the code** — Highlight any section of a script and ask
   Copilot to explain it. For example, select a block in `archr.r` and type:
   ```
   Explain what this code does.
   ```

3. **Use Agent Mode** — Switch to *Agent* mode at the top of the Copilot Chat
   panel to let Copilot autonomously make multi-step edits across files. You
   can ask it to:
   - Adapt file paths for your local environment.
   - Add new analysis steps to `archr.r`.
   - Modify peak-calling parameters in the shell scripts.
   - Generate new R or shell scripts following the patterns in this repository.

4. **Inline suggestions** — As you edit R or shell scripts, Copilot
   automatically suggests completions. Press `Tab` to accept a suggestion.

5. **Use `@workspace`** — In the chat panel, prefix your prompt with
   `@workspace` to give Copilot context about the entire repository. For
   example:
   ```
   @workspace How does the peak calling step use the cell type annotations from ArchR?
   ```

### Editing and Running Scripts

- **Shell scripts** — Edit the `.sh` files and submit them to your LSF cluster
  from the VS Code integrated terminal:
  ```bash
  bsub < 02_peakcalling/03_runCellTypePseudobulkPeakcalling.sh
  ```

- **R scripts** — Open `.r` files and run code interactively by selecting lines
  and pressing `Ctrl+Enter` (`Cmd+Enter` on macOS) with the R extension
  installed, or run the full script:
  ```bash
  Rscript 01_archr/archr.r
  ```

## Usage

> **Note:** Before running any script, update the hard-coded file paths to
> match your local data and output directories.

### Stage 0 — Cellranger-Arc

```bash
bash 00_cellranger/writeLibraryCSV4CellrangerArc.sh \
  <fastqDir> <outputDir> <sampleSheet> <lsfDir>
```

### Stage 1 — ArchR Analysis

```bash
Rscript 01_archr/archr.r
```

### Stage 2 — Peak Calling

Run the scripts in order:

```bash
bash 02_peakcalling/01_removeDuplicateFrom10XscATACBAMperSample.sh
bash 02_peakcalling/02_removeDuplicateFrom10XscATACBAMperCellType2.sh
bash 02_peakcalling/03_runCellTypePseudobulkPeakcalling.sh
bash 02_peakcalling/04_runBedtools4CellTypeUniquePeaks.sh
```

### Stage 3 — aQTL Analysis

```bash
Rscript 03_aqtl/matrix_eQTL2.r \
  <snp.txt> <expression.txt> <cov.txt> <output.txt> \
  <geneloc.txt> <snploc.txt> <cellType> <chr> <outDir>
```

## License

This project is for research purposes. Please contact the repository owner for
usage terms.
