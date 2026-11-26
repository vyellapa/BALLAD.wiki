# Output

Everything for a sample goes to `<outdir>/<sample>/`:

```
<sample>/
├── calls_summary.tsv            main result, one row
├── calls_segments.tsv           one row per segment
├── calls_arms.tsv               one row per chromosome arm
├── <sample>_genome.png          genome plot
├── <sample>_blast_fraction.png  tumor-fraction plot
├── blast_fraction_profile.tsv   fit score over tumor fraction
├── blast_fraction_boot.tsv      bootstrap resamples
├── summary.tsv                  numbat's expression-only summary (cross-check)
├── karyotype.tsv                numbat's expression-only call per chromosome (cross-check)
├── gene_counts.tsv              gene counts from the BAM (absent with --counts)
├── allele_counts.tsv.gz         allele counts at the 1000 Genomes sites
├── rnaseqcnv_snv.tsv            the same counts in RNAseqCNV's format
├── numbat/                      numbat's gene table and segments
├── cellsnp/                     cellsnp-lite's raw output (BAM input)
└── logs/                        one log per step
```

The tumor fraction is written `blast_fraction` in the tables: the fitted share of blasts.

## `calls_summary.tsv`

One row: the result for the sample.

**Karyotype and events**

| Column | Meaning |
|---|---|
| `sample` | sample name |
| `est_chromosomes` | estimated chromosome number: 46 + the copy change of every whole-chromosome event (gain +1, balanced double gain +2, loss −1, CN-LOH 0); autosomes only |
| `ploidy_group` | `near-haploid (24-30)`, `low hypodiploid (31-39)`, `high hypodiploid (40-43)`, `near-diploid hypodiploid (44-45)`, `diploid (46)`, `low hyperdiploid (47-50)`, `high hyperdiploid (51-67)`, `near-triploid (68-79)` (or `<24`, `>79`) |
| `gains` | whole-chromosome gains, one entry per extra copy (`+21,+21` = two extra copies of chromosome 21) |
| `losses` | whole-chromosome losses |
| `whole_chrom_loh` | chromosomes with LOH along their whole length (CN-LOH, or LOH with a gain or loss) |
| `loh_regions` | LOH that covers part of a chromosome: `chrom:start-end Mb(type)` |
| `focal` | short changes (< 5 bins or < 3 Mb), listed for review and not counted (see [Interpreting Results](Interpreting-Results#5-focal-events)) |

A chromosome counts as whole when one call covers at least 80% of each of its arms.

**Tumor fraction**

| Column | Meaning |
|---|---|
| `blast_fraction` | tumor fraction: the blast share of the sample's RNA (0.05-1) |
| `blast_fraction_lo`, `blast_fraction_hi` | 95% interval from 200 bootstrap resamples of segments |
| `fit_segments` | segments used for the fit (≥ 5 Mb and ≥ 5 bins) |

**Model parameters** (useful for QC and comparing samples)

| Column | Meaning |
|---|---|
| `het_rate_h` | fitted share of the expected heterozygous sites (from 1000 Genomes frequencies) that behave as heterozygous; not meaningful with VCF input |
| `overdispersion_kappa` | how much noisier the allele counts are than binomial; the allele evidence is divided by it |
| `theta0` | allelic imbalance of balanced regions (about 0.05 in RNA, from allele-specific expression) |
| `both_allele_phi` | overdispersion of the both-allele rate |
| `expr_baseline` | fitted expression log2 ratio of a diploid region |
| `alt_mean_cn`, `alt_score_gap` | the best solution with a different average copy number, and how much worse it fits (higher = clearer) |

**Flags and notes**

| Column | Meaning |
|---|---|
| `flags` | semicolon-separated; see [Interpreting Results](Interpreting-Results#6-flags) |
| `note` | reminders that apply to every sample |

## `calls_segments.tsv`

One row per segment from the joint segmentation:

| Column | Meaning |
|---|---|
| `CHROM`, `start`, `end` | location (hg38) |
| `bins`, `n_genes` | allele bins (about 20 expected heterozygous sites each) and genes in the segment |
| `theta`, `theta_lo`, `theta_hi` | allelic imbalance (BAF = 0.5 ± theta) with its support interval |
| `theta_exp` | allelic imbalance expected for the called state at the fitted tumor fraction |
| `log2r`, `log2r_exp` | expression log2 ratio (baseline-corrected), observed and expected |
| `c`, `minor` | total and minor-allele copies of the called state |
| `call` | copies of the two parental alleles in brackets: `neutral` (1+1), `gain` (2+1), `loss` (1+0), `CN-LOH` (2+0), `gain+LOH` (3+0), `balanced double gain` (2+2), `double gain` (3+1); short segments are `focal imbalance` or `focal expression change` |
| `both_ratio`, `both_ratio_exp` | share of sites showing both alleles, observed and expected (relative to balanced segments); low values mean LOH |
| `p_implied`, `p_implied_lo`, `p_implied_hi` | the tumor fraction this segment implies on its own, with a 1-SE range |
| `p_source` | where `p_implied` comes from: `BAF`, or `expression` for balanced double gains |

## `calls_arms.tsv`

One row per chromosome arm (acrocentric short arms are left out):

| Column | Meaning |
|---|---|
| `CHROM`, `arm`, `start`, `end`, `bins`, `n_genes` | location and size |
| `theta`, `theta_se` | allelic imbalance of the arm, with its standard error |
| `log2r` | baseline-corrected expression log2 ratio |
| `call`, `call_frac` | the call covering most of the arm, and the fraction of the arm it covers |
| `c`, `minor` | copies of that call |
| `events` | other calls inside the arm, with coordinates |
| `numbat_call` | numbat's expression-only call for the chromosome |

## Plots

- **`<sample>_genome.png`**: expression log2 ratio and B-allele fraction across chromosomes 1-22, segments coloured by
  call and whole-chromosome events labelled with their copy change. See [Quick Start](Quick-Start#4-look-at-the-results).
- **`<sample>_blast_fraction.png`**: left, the tumor fraction each called segment implies on its own, against the
  joint fit and its bootstrap interval (clonal events line up); right, the fit score over tumor fraction.

## Tumor-fraction tables

| File | Columns |
|---|---|
| `blast_fraction_profile.tsv` | `p`, `d_score`: how much worse the best fit at each tumor fraction is than the overall best (0 at the estimate) |
| `blast_fraction_boot.tsv` | `resample`, `p`, `mean_cn`, `segments_left_out` (chromosome and count of each fitted segment the resample left out) |

## numbat's expression-only cross-check

| File | Content |
|---|---|
| `summary.tsv` | `est_chromosomes`, `ploidy_group`, `gains`, `losses`, `cn_loh`, `het_sites`, `reference`, `mode`, `flags`, `note` |
| `karyotype.tsv` | per autosome: `call` (`neu`, `amp`, `bamp`, `del`, `bdel`, `loh`), `call_frac`, `events`, expression ratio `phi`, sites with ≥ 10 reads, both-allele rate (`both_allele_ratio`, `both_allele_norm`), `copy_change` |
| `numbat/bulk_exp_only.tsv.gz` | numbat's per-gene table (expression `logFC`, segment, state); read by the caller and the plot |
| `numbat/segments_exp_only.tsv` | numbat's segments with their state and expression |

These come from expression alone. They cannot see CN-LOH or tell a balanced double gain from an unbalanced one, so
they can disagree with `calls_summary.tsv` (flag `differs_from_numbat`). Report the `calls_*` results.

## Counts

| File | Columns |
|---|---|
| `allele_counts.tsv.gz` | `CHROM`, `POS`, `REF`, `ALT`, `AF` (1000 Genomes allele frequency), `REF_N`, `ALT_N`, `DP` (= REF_N + ALT_N), `OTH` (reads with another base) |
| `rnaseqcnv_snv.tsv` | `chr`, `start`, `depth`, `maf`: sites with alternate reads, RNAseqCNV's custom SNV table, so RNAseqCNV can use the same counts |
| `gene_counts.tsv` | HTSeq format: Ensembl gene ID and count |
