<p align="center"><img src="assets/chromatin-banner.svg" alt="Chromatin in 3D. Illustrative contact map." width="900"></p>

<h1 align="center">Hi, I’m Andrey Popov 👋</h1>

<p align="center"><strong>Computational genomics · 3D genome organisation · neurodevelopment</strong></p>

<p align="center">I bring together 3D genomics, epigenomics and transcriptomics to ask:</p>

<h2 align="center">How is chromatin architecture linked to gene regulation?</h2>

<p align="center">
  <a href="#research">Research</a> ·
  <a href="#selected-publications">Publications</a> ·
  <a href="#methods--tools">Methods &amp; tools</a>
</p>

## Research

Genome folding brings some regulatory elements close to the genes they control. I study how these contacts relate to gene expression and how changes in gene expression help cells acquire distinct identities. I also use contact maps to detect DNA rearrangements: when a segment moves, its pattern of contacts can change.

### 🧬 01 · How does chromatin fold, and how is its folding linked to epigenetic regulation and transcription?

<img src="assets/folding.svg" alt="Schematic of chromatin loops at convergent CTCF sites" width="900">

**CTCF evolution and loop extrusion.** I combined comparative Hi-C, CTCF motif orientation and human-cell complementation data to trace how CTCF acquired its role in anchoring chromatin loops. [bioRxiv preprint](https://doi.org/10.64898/2026.10.19.760054)

**Lampbrush chromosomes.** I integrated single-nucleus Hi-C with complementary omics data to study how active transcription shapes chromosome folding in oocytes. [Nucleic Acids Research](https://academic.oup.com/nar/article/54/7/gkag316/8653609)

### 🌱 02 · How does gene regulation shape cell identity during development?

<img src="assets/cell-fates.svg" alt="Schematic of a progenitor branching into three cell states" width="900">

**Current work at KAUST.** In the Fischle lab, I study the role of linker histones in human neural development.

**Chromatin profiling.** I analysed S1 nuclease Hi-C in human cells and processed Hi-C, ChIP-seq and RNA-seq for an insect cell-line epigenomic atlas. [S1 Hi-C study](https://doi.org/10.1186/s13072-023-00524-4) · [Atlas paper](https://www.nature.com/articles/s41597-025-05721-2)

### 🔎 03 · How do structural variants reshape the genome, and how can we detect them in chromatin contact maps?

<img src="assets/rearrangements.svg" alt="Reference and rearranged contact maps showing an off-diagonal signal" width="900">

**[GENOTECTOR](https://github.com/Asirix1/GENOTECTOR)** applies a DNA language model to sequencing normalisation for copy-number analysis. I led this work at AIRI.

**[tryANGLE](https://github.com/Asirix1/tryANGLE)** detects candidate chromosomal translocations in Hi-C contact maps.

<sub>Illustrations are conceptual sketches, not experimental data.</sub>

## Selected publications

- **Nurislamov, Popov, Semicheva et al. (2026).** [CTCF gradually acquires novel function modalities during bilaterian evolution](https://doi.org/10.64898/2026.10.19.760054). *bioRxiv preprint*, equal contribution.
- **Lagunov et al. (2026).** [The 3D genomics of lampbrush chromosomes highlights the role of active transcription in chromatin organization](https://academic.oup.com/nar/article/54/7/gkag316/8653609). *Nucleic Acids Research*.
- **Lukyanchikova et al. (2025).** [Chromatin landscape, transcriptomic and ChIP-seq profiling of the MSQ43 cell line](https://www.nature.com/articles/s41597-025-05721-2). *Scientific Data*.
- **Gridina, Popov et al. (2023).** [Chromatin conformation capture with S1 nuclease](https://doi.org/10.1186/s13072-023-00524-4). *Epigenetics & Chromatin*.
- **Stepanchuk, Popov et al. (2025).** [Biop-C enables genome-wide detection of balanced and unbalanced rearrangements in preimplantation human embryos](https://www.researchsquare.com/article/rs-8269410/v1). *Research Square preprint*.

## Methods & Tools

- **3D genomics & transcriptomics:** cooler/cooltools · Juicer · Scanpy · SCENIC+ · DESeq2
- **Programming & machine learning:** Python · R · PyTorch
- **High-performance computing:** SLURM · PBS

---

**Training:** MSc in Biotechnology, Skoltech · BSc in Biology, Novosibirsk State University
