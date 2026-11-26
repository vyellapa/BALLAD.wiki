# Quick Start

From one BAM to a karyotype and genome plot in four steps. You need Docker and the image installed
([Installation](Installation)). On an HPC cluster with Singularity / Apptainer, follow **[Singularity](Singularity)**
instead.

## 1. Check your BAM

BALLAD needs a BAM that is:

- bulk **RNA-seq** from a B-ALL sample (bone marrow or blood);
- aligned to **hg38** / GRCh38 (any aligner, e.g. STAR or DRAGEN), with `chr`-prefixed chromosome names (`chr1`,
  `chr2`, ...);
- **indexed** (a `.bam.bai` or `.bai` file next to it; create one with `samtools index sample.bam`).

BALLAD checks the genome build from the BAM header before it starts and refuses a BAM from another build (e.g. hg19).

## 2. Make an output folder

```bash
mkdir -p results
```

Everything BALLAD writes goes to `results/<sample>/`.

## 3. Run

Replace `/path/to/bams` with the folder that holds your BAM, and `S1.bam` with its file name:

```bash
docker run --rm --platform linux/amd64 --user "$(id -u):$(id -g)" \
  -v "$PWD/results:/out" \
  -v /path/to/bams:/data:ro \
  vyellapa/ballad:0.1.0 run --bam /data/S1.bam --outdir /out --threads 8
```

What the parts mean:

| Part | Meaning |
|---|---|
| `-v "$PWD/results:/out"` | your output folder appears inside the container as `/out` |
| `-v /path/to/bams:/data:ro` | your BAM folder appears as `/data` (read-only) |
| `--bam /data/S1.bam` | the BAM, given by its path **inside** the container |
| `--outdir /out` | write results to the mounted output folder |
| `--threads 8` | cores to use |
| `--user "$(id -u):$(id -g)"` | output files are owned by you, not by root |

On Windows (PowerShell) use `-v ${PWD}/results:/out` and leave out `--user`.

The sample name is the BAM file name without `.bam` (here `S1`); set another with `--sample NAME`.

**Already have HTSeq gene counts** for the sample? Add `--counts` and BALLAD uses them instead of counting genes from the
BAM:

```bash
  vyellapa/ballad:0.1.0 run --bam /data/S1.bam --counts /data/S1.HTSeq --outdir /out --threads 8
```

**No BAM** (archived samples)? A HaplotypeCaller VCF and HTSeq gene counts are enough; see
[Usage](Usage#no-bam-vcf--gene-counts).

**How long:** about 10 minutes per BAM with 8 cores; about 1 minute from a VCF and gene counts. Emulation on
Apple Silicon is slower.

## 4. Look at the results

```
results/
└── S1/
    ├── calls_summary.tsv        <- start here: chromosome number, ploidy group, gains, losses, LOH, tumor fraction, flags
    ├── S1_genome.png            <- expression and B-allele fraction across the genome, events labelled
    ├── calls_segments.tsv       <- every segment: allelic imbalance, expression, copy state, call
    ├── calls_arms.tsv           <- one row per chromosome arm
    ├── S1_blast_fraction.png    <- how well each event agrees with the fitted tumor fraction
    ├── summary.tsv, karyotype.tsv   <- numbat's expression-only cross-check
    └── ...                      <- allele counts, gene counts, logs (see Output)
```

The run also prints both summaries to the console when it finishes.

`S1_genome.png` has two panels:

1. **Expression (log2 ratio)** against the diploid B-ALL reference: faint dots are single genes, coloured dots are
   25-gene bins, lines are segments. A gain raises it; a loss lowers it.
2. **Allele fraction (BAF)**: faint dots are single SNPs with at least 10 reads; coloured dots are bins drawn at
   0.5 ± their allelic imbalance. A split away from 0.5 means the two parental copies are unequal.

Segments are coloured by their call (gain red, balanced double gain amber, loss blue, LOH green, neutral grey) and each
whole-chromosome event is labelled with its copy change (+1, +2, −1, CN-LOH). The subtitle gives the chromosome
number, the ploidy group and the tumor fraction with its 95% interval.

Next: what the numbers mean, in **[Interpreting Results](Interpreting-Results)**; several samples, VCF input and more
options in **[Usage](Usage)**.
