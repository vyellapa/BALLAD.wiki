# Usage

All examples use Docker. For Singularity / Apptainer, see [Singularity](Singularity). The pattern is always:

```bash
docker run --rm --platform linux/amd64 --user "$(id -u):$(id -g)" \
  -v "$PWD/results:/out" -v /path/to/data:/data:ro \
  vyellapa/ballad:0.1.3 COMMAND [options]
```

Paths after the image name are paths **inside** the container (`/data/...`, `/out/...`).

## How it works

```mermaid
flowchart LR
  A[RNA-seq BAM, hg38] --> B[gene counts<br/>Ensembl 102, strandedness detected]
  A --> C[allele counts at 5.4 M<br/>1000 Genomes SNPs in genes]
  B --> D[expression log2 ratio per gene<br/>numbat, 44 diploid B-ALL references]
  C --> E[allelic imbalance per bin<br/>genotype-free, no phasing]
  D --> F[joint segmentation<br/>expression + allelic imbalance]
  E --> F
  F --> G[copy state per segment<br/>tumor fraction, expression baseline<br/>bootstrap interval]
  G --> H[karyotype, LOH, flags,<br/>tables and plots]
  D --> I[numbat expression-only<br/>cross-check]
```

The steps are named `count` (gene counts), `pileup` (allele counts) and `numbat` (expression model, the caller and the
plots).

## Commands

| Command | What it does |
|---|---|
| `run` | the whole analysis for one sample |
| `check` | verify the installation and list the built-in resources (no data needed) |
| `--help`, `run --help` | list the commands and options |
| `bash` | a shell inside the container ([Advanced](Advanced)) |

## `run` options

| Option | Meaning |
|---|---|
| `--bam FILE` | RNA-seq BAM, hg38, indexed |
| `--outdir DIR` | output folder (required; `/out` in the container); results go to `DIR/<sample>/` |
| `--sample NAME` | sample name (default: the BAM or VCF file name without its extension) |
| `--threads N` | cores (default 4) |
| `--counts FILE` | HTSeq gene counts (Ensembl gene IDs) instead of counting genes from the BAM |
| `--vcf FILE` | no BAM: allele counts from a VCF's `FORMAT/AD` ([below](#no-bam-vcf--gene-counts)) |
| `--pileup cellsnp\|bcftools` | allele counter (default `cellsnp`, cellsnp-lite); `bcftools` needs `--ref` |
| `--ref FILE` | the hg38 FASTA the BAM was aligned to, with its `.fai` ([below](#the-reference-fasta)) |
| `--steps LIST` | run only some steps, e.g. `--steps numbat` ([below](#rerunning)) |

## Inputs

### BAM (recommended)

```bash
... vyellapa/ballad:0.1.3 run --bam /data/S1.bam --outdir /out --threads 8
```

Gene counts are made from the BAM: Ensembl 102 genes, htseq-count union mode, library strandedness detected
automatically, uniquely mapped reads with mapping quality ≥ 10, duplicates kept (as htseq-count), one count per
fragment (read 1) for paired-end data. Alleles are counted at the 1000 Genomes sites, skipping duplicates, secondary
and unmapped reads, and reads with mapping quality below 20.

**HTSeq counts from your own pipeline:** add `--counts /data/S1.HTSeq` (two columns: Ensembl gene ID and count; the
`__no_feature`-style lines at the end are ignored). Gene counts made the same way as the expression reference's
fit it best; see [Advanced](Advanced#an-in-house-expression-reference).

**Coming from MD-ALL / RNAseqCNV:** MD-ALL's preprocessing pipeline counts with
`htseq-count -m intersection-strict -s no -a 10` (Ensembl 102) on a STAR BAM. BALLAD's own counts differ in mode (union)
and strandedness (stranded libraries are counted stranded), so per-gene counts differ somewhat. If you already have
that pipeline's `.HTSeq` file, pass it with `--counts` to use exactly those counts (the plain or the `DUX4patched` file;
the DUX4 patch does not affect copy number). How counts become expression also differs: RNAseqCNV uses a DESeq2
variance-stabilised ratio to the reference median and per-arm weighted medians; BALLAD fits the sample as a mixture of
the reference samples (numbat) and segments the per-gene log ratio together with the allele data.

### No BAM: VCF + gene counts

For archived samples where only the variant calls and gene counts were kept:

```bash
... vyellapa/ballad:0.1.3 run --vcf /data/S1.HaplotypeCaller.vcf --counts /data/S1.HTSeq --sample S1 --outdir /out
```

Allele counts are taken from the VCF's `FORMAT/AD` at the 1000 Genomes sites. A VCF lists only variant sites, so
sites where the tumor kept just the reference allele are missing: LOH can be missed or shortened. The result is
flagged `vcf_input`. Use a BAM when you have one.

Give `--sample`, or the name will be the file name without `.vcf` (e.g. `S1.HaplotypeCaller`).

### The reference FASTA

The default allele counter (cellsnp-lite) and gene counting do not read the FASTA, so most runs do not need it. Mount
it only to use `--pileup bcftools`, or to have the FASTA's build checked as well as the BAM's:

```bash
docker run --rm --platform linux/amd64 --user "$(id -u):$(id -g)" \
  -v "$PWD/results:/out" -v /path/to/bams:/data:ro -v /path/to/hg38_dir:/ref:ro \
  vyellapa/ballad:0.1.3 run --bam /data/S1.bam --ref /ref/hg38.fa --pileup bcftools --outdir /out --threads 8
```

The FASTA needs its `.fai` index next to it (`samtools faidx hg38.fa`).

## Several samples

`run` takes one sample. Loop over the BAMs; each sample gets its own folder under `results/`:

```bash
for bam in /path/to/bams/*.bam; do
  docker run --rm --platform linux/amd64 --user "$(id -u):$(id -g)" \
    -v "$PWD/results:/out" -v /path/to/bams:/data:ro \
    vyellapa/ballad:0.1.3 run --bam "/data/$(basename "$bam")" --outdir /out --threads 8 \
    > "results/$(basename "$bam" .bam).console.log" 2>&1
done
```

Combine the summaries afterwards:

```bash
cd results
f=(*/calls_summary.tsv); { head -1 "${f[0]}"; for x in "${f[@]}"; do tail -n +2 "$x"; done; } > all_calls_summary.tsv
```

On a cluster, run one sample per job ([Singularity](Singularity#4-as-a-slurm-job)).

## Rerunning

Each `run` redoes every step and overwrites that sample's folder. To redo only some steps, use `--steps`, keeping the
same `--bam` (or `--vcf`), `--sample` and `--outdir`:

| `--steps` | Redoes | Use |
|---|---|---|
| `numbat` | expression model, caller, plots | from the existing gene and allele counts (about 1 minute) |
| `pileup,numbat` | allele counts onwards | e.g. after switching to `--pileup bcftools` |
| `count` | gene counts only | |

To rerun only the caller with different settings, see [Advanced](Advanced#rerunning-the-caller-with-other-settings).

## Logs

Each step writes a log to `results/<sample>/logs/` (`count.log`, `cellsnp.chr*.log`, `numbat.log`, `calls.log`,
`plot.log`). If a run fails, the console names the command that failed, and the matching log has the details.
