# Andrey Popov

**Computational genomics · 3D genome organisation · neurodevelopment**

How does the way DNA folds influence which genes a cell uses as it develops? I use chromatin contact maps, epigenomic profiles and single-cell transcriptomics to study that question, and build tools to detect structural variation.

[Current research](#current-research) · [Selected projects](#selected-projects) · [Publications](#selected-publications)

## Current research

### [Linker histone H1X in human neural development](https://github.com/Asirix1/h1x-neurodevelopment)

At KAUST, in the Fischle lab, I study how linker histones behave during human neural development. The project brings together fetal and organoid transcriptomic atlases with RNA-seq from neural organoids to ask where H1X is expressed and which gene programmes differ in an H1X knockout line.

An ongoing analysis found lower expression of many clustered protocadherins at both sampled ages (days 78 and 163). The comparison uses one knockout clone, so it cannot distinguish effects of H1X loss from clone-specific effects.

[Code and processed data](https://github.com/Asirix1/h1x-neurodevelopment) · [Figure-by-figure report](https://github.com/Asirix1/h1x-neurodevelopment/blob/main/docs/REPORT.md)

## Selected projects

| Project | What I worked on |
| --- | --- |
| **CTCF evolution and loop extrusion** | For my NSU and Skoltech theses, I combined comparative Hi-C, CTCF motif orientation and human-cell complementation data to study how CTCF acquired its role in chromatin loop anchoring. [bioRxiv preprint](https://doi.org/10.64898/2026.10.19.760054) |
| **3D genomics of lampbrush chromosomes** | Integrated single-nucleus Hi-C and complementary omics to study how active transcription shapes chromosome folding in oocytes. [Nucleic Acids Research](https://academic.oup.com/nar/article/54/7/gkag316/8653609) |
| **Structural variant detection** | At AIRI, I led the application of a DNA language model to sequencing normalisation for copy-number analysis ([GENOTECTOR](https://github.com/Asirix1/GENOTECTOR)). [tryANGLE](https://github.com/Asirix1/tryANGLE) detects candidate chromosomal translocations in Hi-C contact maps. |
| **Methods and maps for chromatin profiling** | Analysed S1 nuclease Hi-C in human cells and processed Hi-C, ChIP-seq and RNA-seq for an insect cell-line epigenomic atlas. [S1 Hi-C study](https://doi.org/10.1186/s13072-023-00524-4) · [Atlas paper](https://www.nature.com/articles/s41597-025-05721-2) |

## Selected publications

- **Nurislamov, Popov, Semicheva et al. (2026).** [CTCF gradually acquires novel function modalities during bilaterian evolution](https://doi.org/10.64898/2026.10.19.760054). *bioRxiv preprint*, equal contribution.
- **Lagunov et al. (2026).** [The 3D genomics of lampbrush chromosomes highlights the role of active transcription in chromatin organization](https://academic.oup.com/nar/article/54/7/gkag316/8653609). *Nucleic Acids Research*.
- **Lukyanchikova et al. (2025).** [Chromatin landscape, transcriptomic and ChIP-seq profiling of the MSQ43 cell line](https://www.nature.com/articles/s41597-025-05721-2). *Scientific Data*.
- **Gridina, Popov et al. (2023).** [Chromatin conformation capture with S1 nuclease](https://doi.org/10.1186/s13072-023-00524-4). *Epigenetics & Chromatin*.
- **Stepanchuk, Popov et al. (2025).** [Biop-C enables genome-wide detection of balanced and unbalanced rearrangements in preimplantation human embryos](https://www.researchsquare.com/article/rs-8269410/v1). *Research Square preprint*.

**Tools:** Python · R · Scanpy · cooler/cooltools · DESeq2 · PyTorch · SLURM  
**Training:** MSc in Biotechnology, Skoltech · BSc in Biology, Novosibirsk State University
