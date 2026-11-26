# Interpreting Results

## 1. Karyotype

`est_chromosomes` is 46 plus the copy change of every **whole-chromosome** event: a gain adds 1, a balanced double gain
(2+2 copies, e.g. tetrasomy 21) adds 2, a loss subtracts 1, and CN-LOH adds nothing. A chromosome counts as whole when
one call covers at least 80% of each arm; partial changes are listed in `calls_arms.tsv` and flagged
`partial_chromosome_events`, and do not change the count.

- **Autosomes only.** Sex chromosomes are assumed to be 2 copies. Check chrX separately (e.g. with RNAseqCNV, which can
  use `rnaseqcnv_snv.tsv`).
- `ploidy_group` follows the usual B-ALL ranges (near-haploid 24-30, low hypodiploid 31-39, high hypodiploid 40-43,
  near-diploid 44-45, diploid 46, low hyperdiploid 47-50, high hyperdiploid 51-67, near-triploid 68-79).
- `gains` lists one entry per extra copy: `+21,+21` is tetrasomy 21.

## 2. Tumor fraction

`blast_fraction` is the share of the sample's **RNA** that comes from blasts, fitted jointly across every segment of
at least 5 Mb. It is not a cell count: blasts and normal marrow cells may make different amounts of RNA. Compare it
with flow cytometry or morphology as a trend, not one to one.

**Interval.** `blast_fraction_lo` to `blast_fraction_hi` is a 95% bootstrap interval over segments: how much the
estimate depends on which events drive it. `<sample>_blast_fraction.png` shows the tumor fraction each event implies on
its own (`p_implied` in `calls_segments.tsv`). Clonal events line up on one value; an event far from the others is
subclonal, germline (see LOH below) or wrongly called.

**No events.** A diploid sample with no copy-number change or LOH has nothing to fit the tumor fraction to, so the
estimate and its interval carry no information. The same applies when the only event is a CN-LOH that may be germline.

**Low tumor fraction.** Allelic imbalance and expression changes shrink with the tumor fraction, so single gains are
missed first and the karyotype then underestimates the changes. Read a low tumor fraction with a diploid
karyotype as "not enough signal", not as "diploid blasts".

## 3. LOH

`whole_chrom_loh` and `loh_regions` list segments where one parental copy is missing (CN-LOH 2+0, loss 1+0, gain + LOH
3+0). Expression alone cannot see CN-LOH; the allele data can.

**CN-LOH can be germline.** A long run of homozygosity inherited from the parents looks the same as somatic CN-LOH in
tumor-only RNA. Every sample with LOH is flagged `LOH_regions_present`. Confirm with remission or germline DNA. A
germline run of homozygosity says nothing about the tumor fraction: its `p_implied` does not agree with the gains.

The **both-allele rate** (`both_ratio` vs `both_ratio_exp`) is a second view of the same reads: in LOH at high tumor
fraction, fewer sites show both alleles than expected.

## 4. Ploidy: hyperdiploid vs doubled hypodiploid

Expression measures RNA relative to the sample's own average, so it cannot fix the absolute copy number. A doubled
hypodiploid (a near-haploid or low-hypodiploid clone that has doubled its genome) looks hyperdiploid or diploid by
expression. The allele data separate them: in a doubled hypodiploid, the chromosomes that were single copy before
doubling show LOH (2+0), and gained chromosomes in a true hyperdiploid keep both alleles (2+1, 2+2).

- `possible_doubled_hypodiploid` is set when 5 or more whole chromosomes show LOH.
- `alt_mean_cn` and `alt_score_gap` give the best solution with a different average copy number and how much worse it
  fits. `ploidy_ambiguous` is set when the gap is under 10.

Doubled hypodiploidy changes risk assignment. Confirm with cytogenetics, DNA index or SNP array.

## 5. Focal events

Segments shorter than 5 bins or 3 Mb are reported in `focal` (and as `focal imbalance` or `focal expression change` in
`calls_segments.tsv`) but not counted. In RNA these are mostly **allele-specific expression**: imprinted genes (e.g. the
11p15.5 cluster), the protocadherin cluster at 5q31, and genes whose expression differs between the sample's and the
reference's counting pipelines. RNA-seq cannot resolve focal deletions such as *IKZF1* or *CDKN2A* reliably; use a DNA
assay for those.

## 6. Flags

| Flag | Meaning | What to do |
|---|---|---|
| `possible_doubled_hypodiploid(n ...)` | 5 or more whole chromosomes with LOH at 2 or more copies | see section 4; confirm by cytogenetics or DNA index |
| `ploidy_ambiguous(...)` | a solution with another average copy number fits almost as well | report both readings; confirm the ploidy |
| `LOH_regions_present` | LOH somewhere in the genome | confirm somatic vs germline with remission DNA |
| `partial_chromosome_events(chroms)` | a chromosome's main call covers less than 80% of an arm | check the arm table and the plot; may be a structural change |
| `differs_from_numbat(n)` | numbat's expression-only chromosome count differs | usually expected (CN-LOH, 2+2 gains); look at the plot |
| `vcf_input` | allele counts came from a VCF | LOH can be missed or shortened; use the BAM when available |
| `low_allele_data(n het sites)` (in `summary.tsv`) | fewer than 5,000 heterozygous sites | low depth or a small library; allele-based calls are weak |

## 7. Limits

- BALLAD is new and has not been validated on a cohort, in particular not on hypodiploid, near-haploid or
  doubled-hypodiploid samples. Check its calls against cytogenetics before relying on them.
- Autosomes only; focal events are not called.
- The expression reference is 44 diploid B-ALL samples counted with RNAseqCNV's pipeline. Samples counted very
  differently (other aligners or gene models) fit it less well; an in-house reference helps
  ([Advanced](Advanced#an-in-house-expression-reference)).
- No matched normal: germline copy-number changes and runs of homozygosity look like tumor events.

## 8. A checklist for each sample

1. Open `<sample>_genome.png`. Do the expression and allele panels visibly support each labelled event?
2. Read `flags` in `calls_summary.tsv`, especially `possible_doubled_hypodiploid` and `ploidy_ambiguous`.
3. Check the tumor fraction interval, and whether the events line up in `<sample>_blast_fraction.png`.
4. For LOH, decide somatic vs germline (remission DNA).
5. Compare the karyotype with cytogenetics, FISH or SNP array when available.
