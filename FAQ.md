# FAQ

## Input

**Which BAMs work?** Bulk RNA-seq of B-ALL (bone marrow or blood) aligned to hg38 / GRCh38 by any aligner, indexed.
BALLAD checks the length of chr1 in the BAM header and stops if it is not hg38.

**Can I start from FASTQ?** Not yet. Align to hg38 first (e.g. with STAR), sort and index, then run BALLAD on the BAM.

**My BAM is aligned to hg19/GRCh37.** It is not supported. Realign to hg38.

**My BAM uses `1` instead of `chr1`.** Use `--pileup bcftools` with an hg38 FASTA named the same way (`--ref`).

**CRAM?** Convert first: `samtools view -b -T ref.fa -o sample.bam sample.cram && samtools index sample.bam`.

**I have no BAM, only the variant calls and gene counts.** Use `--vcf` with `--counts` ([Usage](Usage#no-bam-vcf--gene-counts)).
LOH can be missed or shortened, because a VCF lists only variant sites.

**Do I need the reference FASTA?** No, unless you use `--pileup bcftools`.

**Do I need a matched normal?** No. Without one, germline copy-number changes and runs of homozygosity look like tumor
events (see [Interpreting Results](Interpreting-Results#3-loh)).

**Single-cell RNA-seq?** No. BALLAD is for bulk RNA-seq. For single cells, use numbat directly.

**Sex chromosomes?** Not analysed; chr1-22 only.

**Which gene counts does `--counts` take?** HTSeq-style: two tab-separated columns, Ensembl gene ID (version suffix
allowed) and count. Lines starting with `__` are ignored.

**Are BALLAD's gene counts the same as MD-ALL's?** Not exactly. Both use Ensembl 102, mapping quality ≥ 10, unique
reads and keep duplicates, but MD-ALL's pipeline runs htseq-count in intersection-strict mode, unstranded, while
BALLAD counts in union mode and stranded when the library is stranded. To use MD-ALL's counts exactly, pass its
`.HTSeq` file with `--counts` ([Usage](Usage#bam-recommended)).

## Errors

**`chr1 length ..., expected 248956422 (hg38/GRCh38)`**: the BAM (or `--ref`) is not hg38.

**`the following arguments are required: --outdir`**: add `--outdir /out` (Docker / Singularity) after `run`.

**`run needs --bam (or --vcf as a fallback)`**: give the input after `run`.

**`--vcf input needs --counts`**: gene counts are made from a BAM; with a VCF, give HTSeq counts too.

**`.fai missing`**: `--pileup bcftools` needs the FASTA index: `samtools faidx hg38.fa`.

**`Permission denied` writing results**: add `--user "$(id -u):$(id -g)"` (Linux / macOS), and check that the output
folder exists and is yours.

**`no space left on device` (Docker Desktop)**: increase Docker's disk under *Settings > Resources*, or free space with
`docker system prune`.

**A step failed**: the console names the failing command; the details are in `results/<sample>/logs/` (`count.log`,
`cellsnp.chr*.log`, `numbat.log`, `calls.log`, `plot.log`).

## Runtime and resources

**How long does a sample take?** About 10 minutes per BAM with 8 cores; about 1 minute from a VCF and gene counts.
Docker on Apple Silicon is slower (emulation).

**How much disk?** The image is about 4 GB. Each sample's folder is small (tens of MB, mostly the allele counts).

**Can I run many samples at once?** Yes: one container per sample, or one HPC job per sample
([Singularity](Singularity#4-as-a-slurm-job)).

## Results

**BALLAD's chromosome count differs from numbat's (`differs_from_numbat`).** Usually expected. numbat's cross-check uses
expression only, so it misses CN-LOH and can read a balanced double gain or a doubled hypodiploid wrongly. Report the
`calls_summary.tsv` result and look at the plot.

**How does BALLAD compare with RNAseqCNV?** Both use expression against the same diploid B-ALL reference. RNAseqCNV adds
a variant allele-frequency density per chromosome and calls arms with a random forest; BALLAD counts alleles at known
SNPs without genotyping, segments allele and expression data jointly, and fits copy states and a tumor fraction. It
writes `rnaseqcnv_snv.tsv` so RNAseqCNV can run on the same counts.

**The tumor fraction is 1.00.** The fit is capped at 1. Read it as "about 0.95 or more" and use the interval.

**No LOH was found. Does that mean there is none?** Only at a reasonable tumor fraction and with BAM input. At low tumor
fraction, or with `--vcf` input, absence of LOH is not a negative result.

**Is any patient data in the container?** No. The image holds public reference data only: 1000 Genomes site lists,
Ensembl 102 annotation and RNAseqCNV's published diploid B-ALL reference counts (columns relabelled `ref_01` to
`ref_44`).

## Still stuck?

Open a [GitHub issue](https://github.com/vyellapa/BALLAD/issues) with the command you ran, the error message and the
relevant log from `results/<sample>/logs/`. Do not attach patient data or sample identifiers.
