# BALLAD

**B-ALL Allelic imbalance and Dosage**: karyotype, chromosome gains and losses, loss of heterozygosity (LOH) and tumor
fraction for B-cell acute lymphoblastic leukemia (B-ALL) from bulk RNA-seq. No matched normal, no variant calling and no
phasing needed.

> **New here?** Go to **[Quick Start](Quick-Start)**: with Docker installed, one command takes an indexed hg38 RNA-seq
> BAM to a karyotype, a genome plot and a tumor fraction.

## What BALLAD gives you

For each sample:

| | |
|---|---|
| **Karyotype** | estimated chromosome number and ploidy group (near-haploid, low / high hypodiploid, diploid, low / high hyperdiploid, ...) |
| **Events** | whole-chromosome gains (+1, +2) and losses, copy-neutral LOH (CN-LOH) and partial-chromosome changes, with coordinates |
| **Tumor fraction** | the blast share of the sample's RNA, with a 95% bootstrap interval |
| **Plots** | a genome plot of expression and B-allele fraction with the called events labelled, and a tumor-fraction plot |
| **Flags** | possible doubled hypodiploid, ambiguous ploidy, LOH to confirm, partial-chromosome events |

It also writes numbat's expression-only calls as a cross-check, and the allele counts in RNAseqCNV's format so RNAseqCNV
can run on the same data.

## How it works

Expression alone (as in RNAseqCNV or numbat's bulk mode) sees a gain as more RNA from a chromosome. It cannot see
copy-neutral LOH, and it cannot tell a balanced double gain (2+2 copies) from an unbalanced one (3+1). A doubled
hypodiploid can then look like a hyperdiploid. BALLAD adds allele information:

1. **Allele counts at known SNPs.** Reads are counted at 5.4 million 1000 Genomes SNPs (allele frequency ≥ 1%) that
   fall inside genes. Counting at fixed known sites instead of calling variants keeps the sites where one allele is
   lost, which is the LOH signal, and is fast.
2. **Allelic imbalance without genotypes.** Every site with reads, at any depth, counts as hom-ref, het or hom-alt,
   weighted by its 1000 Genomes allele frequency. Small bins of sites give a likelihood curve for the imbalance θ
   (BAF = 0.5 ± θ). Low-depth hets that show only one allele are not thrown away, so LOH stays visible.
3. **Expression.** numbat's expression model fits the sample against 44 diploid B-ALL reference samples (from RNAseqCNV),
   giving a log2 ratio per gene.
4. **Joint segmentation and states.** Allelic imbalance and expression are segmented together. Each segment gets a copy
   state, the copies of the two parental alleles (neutral 1+1, gain 2+1, loss 1+0, CN-LOH 2+0, gain + LOH 3+0,
   balanced double gain 2+2, double gain 3+1), while a single tumor fraction and expression baseline are fitted across the genome.
5. **Tumor fraction.** Fitted on segments ≥ 5 Mb, with a 95% interval from 200 bootstrap resamples of segments.

Step-by-step flowchart: [Usage, How it works](Usage#how-it-works).

## Wiki pages

| Page | What it covers |
|---|---|
| [Installation](Installation) | Docker, Singularity / Apptainer on HPC, running from source |
| [Quick Start](Quick-Start) | your first run, step by step |
| [Usage](Usage) | inputs (BAM, or VCF + gene counts), options, several samples |
| [Singularity](Singularity) | pulling and running on HPC clusters, SLURM jobs |
| [Output](Output) | every output file and column |
| [Interpreting Results](Interpreting-Results) | karyotype, tumor fraction, LOH, flags, limits |
| [Advanced](Advanced) | caller settings, rerunning the caller, an in-house expression reference, building the image |
| [FAQ](FAQ) | common questions and error messages |

## Requirements at a glance

- Input: an **indexed RNA-seq BAM aligned to hg38** (GRCh38). For archived samples without a BAM: a HaplotypeCaller VCF
  plus HTSeq gene counts.
- Docker (Linux, macOS or Windows) or Apptainer / Singularity (HPC). The image is `linux/amd64`, about 4 GB on disk.
- The hg38 reference FASTA is **not needed** for the default run. It is used only with `--pileup bcftools`.
- About 10 minutes per BAM with 8 cores.

## Status

BALLAD is new and not yet validated on a cohort. Check its calls against cytogenetics before relying on them (see
[Interpreting Results](Interpreting-Results#7-limits)).

## Citation

A manuscript is in preparation. Until then, please cite this repository (https://github.com/vyellapa/BALLAD) and the
software and data listed under [Third-party software and data](#third-party-software-and-data).

## Contact

Questions, bugs and feature requests: [GitHub Issues](https://github.com/vyellapa/BALLAD/issues).

## License

BALLAD is MIT-licensed.

## Third-party software and data

BALLAD builds on the following; please cite them when you use it. The container includes them.

| Used for | Software / data | Reference | License |
|---|---|---|---|
| B-ALL diploid expression reference, gene weights | RNAseqCNV | Bařinka J, et al. Leukemia 2022 | MIT |
| expression model (bulk mode) | numbat, hahmmr | Gao T, et al. Nat Biotechnol 2023 | MIT |
| allele counting | cellsnp-lite | Huang X, Huang Y. Bioinformatics 2021 | Apache-2.0 |
| reads and variants | samtools, htslib, bcftools | Danecek P, et al. GigaScience 2021 | MIT (samtools, htslib), GPL (bcftools) |
| gene counting | GenomicAlignments, Rsamtools, rtracklayer (Bioconductor) | Lawrence M, et al. PLoS Comput Biol 2013 | Artistic-2.0 |
| gene annotation | Ensembl release 102 | Yates AD, et al. Nucleic Acids Res 2020 | open |
| SNP sites and allele frequencies | 1000 Genomes Project phase 3, hg38 | 1000 Genomes Project Consortium, Nature 2015 | open |
| tumor-fraction bootstrap, event-distance prior | adapted from HAPLOID (PURPLE event distance) | Priestley P, et al. Nature 2019 (PURPLE) | MIT (HAPLOID) |
