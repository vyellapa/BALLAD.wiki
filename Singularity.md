# Singularity / Apptainer

For HPC clusters, where Docker is usually not available. Apptainer is the new name of Singularity; every command
below works with either: use `singularity` or `apptainer`, whichever your cluster provides.

## 1. Pull the image (once)

The image becomes a single `.sif` file. Put it on a project or scratch filesystem.

```bash
module load singularity             # or: module load apptainer (the module name depends on your cluster)
cd /path/to/project
singularity pull ballad_0.1.1.sif docker://vyellapa/ballad:0.1.1
singularity run --cleanenv ballad_0.1.1.sif check
```

`check` should list the tool versions and end with `panel sites: 5424868`.

If the pull fails with *no space left on device*, the cache or temporary folder (in your home or `/tmp` by default) is
too small. Point them at scratch space and pull again:

```bash
export SINGULARITY_CACHEDIR=/scratch/$USER/sif_cache SINGULARITY_TMPDIR=/scratch/$USER/sif_tmp
export APPTAINER_CACHEDIR=$SINGULARITY_CACHEDIR APPTAINER_TMPDIR=$SINGULARITY_TMPDIR
mkdir -p "$SINGULARITY_CACHEDIR" "$SINGULARITY_TMPDIR"
```

## 2. Run a BAM

```bash
mkdir -p results
singularity run --cleanenv --no-home \
  --bind "$PWD/results":/out \
  --bind /path/to/bams:/data:ro \
  ballad_0.1.1.sif run --bam /data/S1.bam --outdir /out --threads 8
```

This runs every step: gene counts, allele counts at the 1000 Genomes sites, the expression model, the allele +
expression caller and the plots.

| Part | Meaning |
|---|---|
| `--cleanenv` | do not pass your shell's environment (conda, modules, `PYTHONPATH`, `R_LIBS`...) into the container |
| `--no-home` | do not mount your home directory, so personal R or Python packages there cannot interfere |
| `--bind "$PWD/results":/out` | results are written to `results/` (must exist and be writable) |
| `--bind /path/to/bams:/data:ro` | your BAM folder, read-only, seen inside as `/data` |
| `run --bam /data/S1.bam` | the BAM's path **inside** the container |
| `--outdir /out` | write results to the bound output folder |
| `--threads 8` | cores to use |

**Variations** (only the part after `ballad_0.1.1.sif` changes):

```bash
ballad_0.1.1.sif run --bam /data/S1.bam --counts /data/S1.HTSeq --outdir /out --threads 8      # your own HTSeq counts
ballad_0.1.1.sif run --vcf /data/S1.HaplotypeCaller.vcf --counts /data/S1.HTSeq \
  --sample S1 --outdir /out                                                                 # no BAM (see Usage)
ballad_0.1.1.sif run --bam /data/S1.bam --steps numbat --outdir /out                           # redo the calls only
```

To use `--pileup bcftools`, also bind the folder with the hg38 FASTA and its `.fai`
(`--bind /path/to/hg38_dir:/ref:ro`) and add `--ref /ref/hg38.fa`.

## 3. Results

```
results/
└── S1/
    ├── calls_summary.tsv          chromosome number, ploidy group, gains, losses, LOH, tumor fraction (95% interval), flags
    ├── calls_segments.tsv         every segment: allelic imbalance, expression, copy state, call, implied tumor fraction
    ├── calls_arms.tsv             one row per chromosome arm
    ├── S1_genome.png              expression and B-allele fraction across the genome, events labelled
    ├── S1_blast_fraction.png      per-event tumor fraction against the joint fit
    ├── summary.tsv, karyotype.tsv numbat's expression-only cross-check
    ├── gene_counts.tsv, allele_counts.tsv.gz, rnaseqcnv_snv.tsv
    ├── numbat/, cellsnp/
    └── logs/
```

Column descriptions: [Output](Output). What the numbers mean: [Interpreting Results](Interpreting-Results).

## 4. As a SLURM job

One sample per array task:

```bash
#!/bin/bash
#SBATCH --job-name=ballad
#SBATCH --cpus-per-task=8
#SBATCH --mem=16G
#SBATCH --time=02:00:00
set -euo pipefail
module load singularity             # or apptainer
BAM=$(sed -n "${SLURM_ARRAY_TASK_ID}p" bams.txt)            # one BAM path per line
S=$(basename "$BAM" .bam)
OUT=/scratch/$USER/ballad_results; mkdir -p "$OUT"
singularity run --cleanenv --no-home \
  --bind "$OUT":/out --bind "$(dirname "$BAM")":/data:ro \
  /path/to/project/ballad_0.1.1.sif run --bam "/data/$S.bam" --outdir /out --threads "$SLURM_CPUS_PER_TASK"
```

```bash
ls /path/to/bams/*.bam > bams.txt
sbatch --array=1-$(wc -l < bams.txt) ballad.sbatch
```

Each sample writes only to its own `results/<sample>/` folder, so array tasks can share one output folder. Combine the
summaries afterwards:

```bash
cd /scratch/$USER/ballad_results
f=(*/calls_summary.tsv); { head -1 "${f[0]}"; for x in "${f[@]}"; do tail -n +2 "$x"; done; } > all_calls_summary.tsv
```

The memory and time limits are starting points; adjust them to your data.

## Troubleshooting

| Message | Fix |
|---|---|
| `the following arguments are required: --outdir` | add `--outdir /out` after `run` |
| `Permission denied` under `/out` | the folder bound to `/out` is missing or not writable; create it with `mkdir -p` |
| `No such file` for the BAM | the path after `--bam` must be the path inside the container (`/data/...`), and its folder must be bound |
| `chr1 length ..., expected 248956422 (hg38/GRCh38)` | the BAM is not aligned to hg38 (see [FAQ](FAQ)) |
| Python or R import errors | add `--cleanenv --no-home` (host packages leaking in) |
| `no space left on device` during pull | see step 1 |
