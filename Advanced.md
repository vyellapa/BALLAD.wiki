# Advanced

## A shell inside the container

```bash
docker run --rm -it --platform linux/amd64 --user "$(id -u):$(id -g)" \
  -v "$PWD/results:/out" vyellapa/ballad:0.1.3 bash
```

The code is in `/opt/ballad` (`ballad.py`, `R/`), the built-in resources in `/opt/ballad/resources`. With Singularity:
`singularity exec --cleanenv ballad_0.1.3.sif bash`.

## Rerunning the caller with other settings

The caller (`R/call_arms.R`) reads the finished sample folder, so it can be rerun in seconds without counting again.
Rerun the plot afterwards so it shows the new calls:

```bash
docker run --rm --platform linux/amd64 --user "$(id -u):$(id -g)" -v "$PWD/results:/out" \
  vyellapa/ballad:0.1.3 bash -c '
    Rscript /opt/ballad/R/call_arms.R --sample S1 --sample_dir /out/S1 --boot 500 > /out/S1/logs/calls.log 2>&1 &&
    Rscript /opt/ballad/R/plot_genome.R --sample S1 --sample_dir /out/S1 >> /out/S1/logs/plot.log 2>&1'
```

For a sample run from a VCF, add `--allele_source vcf` to `call_arms.R`. The new results overwrite the `calls_*`,
`blast_fraction_*` and plot files; copy the folder first to keep both.

| Option | Default | Meaning |
|---|---|---|
| `--boot` | 200 | bootstrap resamples for the tumor-fraction interval (0 = off) |
| `--ball_prior` | TRUE | charge the balanced double gain (2+2, tetrasomy 21) as one event, like a single gain; FALSE charges it as two |
| `--penalty` | `events` | state prior: `events` charges `--state_penalty` per copy changed; `flat` charges once per non-neutral state |
| `--state_penalty` | 3 | cost per copy changed; higher = fewer, stronger calls |
| `--seg_penalty` | 20 | segmentation penalty; higher = fewer breakpoints |
| `--min_bins` | 3 | shortest segment, in allele bins |
| `--min_call_bins`, `--min_call_mb` | 5, 3 | shorter non-neutral segments are reported as focal and not counted |
| `--fit_min_mb` | 5 | shortest segment used to fit the tumor fraction |
| `--p_min` | 0.05 | lowest tumor fraction considered |
| `--expr_sd` | 0.15 | systematic sd of segment expression; lower = expression weighs more |
| `--theta_sd` | 0.02 | floor on the allelic-imbalance error of a segment |
| `--both_weight`, `--both_sd` | 1, 0.03 | weight and sd of the both-allele term (`--both_weight 0` turns it off) |
| `--bin_snps` | 20 | expected heterozygous sites per allele bin |
| `--ambiguity` | 10 | score gap under which `ploidy_ambiguous` is flagged |
| `--doubled_flag` | 5 | whole-chromosome LOH count for `possible_doubled_hypodiploid` |

The defaults have not been calibrated on a cohort. If you change them, use the same settings for every sample you
compare.

## Allele counting with bcftools

`--pileup bcftools` counts alleles with `bcftools mpileup` (mapping quality ≥ 20, base quality ≥ 20, no BAQ) instead of
cellsnp-lite. It needs the hg38 FASTA (`--ref`, with its `.fai`). cellsnp-lite has no base-quality filter and counts
overlapping mates twice, so it reports slightly more reads per site; the calls are built to tolerate either. Use one
counter for a whole cohort. bcftools also handles BAMs whose chromosomes are named `1`, `2`, ... instead of `chr1`,
`chr2`, ....

## An in-house expression reference

The built-in expression reference is RNAseqCNV's 44 diploid B-ALL samples. Gene counts made by a different pipeline
(aligner, gene model, strandedness handling) fit it less well, which mainly affects calls that rest on expression
alone (balanced double gains). A reference of karyotypically normal samples from your own pipeline removes that
difference. Building it needs the source install ([Installation](Installation#from-source-conda)), plus the R packages
`org.Hs.eg.db` and `AnnotationDbi` and a copy of the RNAseqCNV source (for its gene weights):

```bash
ls /path/to/normal_karyotype/*.HTSeq > normals.txt      # HTSeq counts, one file per line; 20 or more samples
Rscript R/build_reference.R --rnaseqcnv_dir /path/to/RNAseqCNV --standard_counts normals.txt --out_dir my_reference
```

This writes `my_reference/ball_reference.rds` (plus `genes.tsv` and `ens_to_symbol.tsv`). Use it in place of the
built-in one by mounting it over it:

```bash
docker run --rm --platform linux/amd64 --user "$(id -u):$(id -g)" \
  -v "$PWD/results:/out" -v /path/to/bams:/data:ro \
  -v "$PWD/my_reference/ball_reference.rds:/opt/ballad/resources/ball_reference.rds:ro" \
  vyellapa/ballad:0.1.3 run --bam /data/S1.bam --outdir /out --threads 8
```

or, for source installs, copy it into `resources/`. The reference stores each sample's column under its file name (the
name without `.HTSeq`), so keep a reference built from patient samples private.

## Rebuilding the SNP site lists

`resources/sites/` holds the 1000 Genomes hg38 biallelic SNPs with allele frequency ≥ 1% inside genes. To rebuild them
(e.g. from another panel), set `panel_dir`, `panel_pattern`, `gtf` and `rnaseqcnv_dir` in `config.json` and run
`./ballad.py prepare --threads 8` from a source install. It rebuilds the expression reference too
(`--standard-counts normals.txt` for an in-house one).

## Building the image yourself

From the repository root:

```bash
git clone https://github.com/vyellapa/BALLAD.git && cd BALLAD
docker build --platform linux/amd64 -f container/Dockerfile -t ballad:dev .
```

The build installs the tools from conda-forge and bioconda (`container/environment.yml`), copies `ballad.py`, `R/` and
`resources/`, and joins the per-chromosome site lists into `all.sites.vcf.gz`. See the
[container guide](https://github.com/vyellapa/BALLAD/blob/main/container/README.md).

## In-silico dilution

`validation/sim_admix.R` (in the repository, not in the image) dilutes a finished sample with normal cells of the same
person, to check how far down the tumor fraction and the calls hold on your data:

```bash
Rscript validation/sim_admix.R results/S1 dilutions/S1_p0.5 0.5 1 <het_rate_h> <theta0> <expr_baseline>
Rscript R/call_arms.R --sample S1_p0.5 --sample_dir dilutions/S1_p0.5
```

The arguments are the source and new sample folders, the share of the original sample kept, a random seed, and three
values from the source's `calls_summary.tsv`. The expected tumor fraction of the diluted sample is the source's
`blast_fraction` times the share kept. The model assumes normal cells express at the reference level and share the
tumor's germline genotype.
