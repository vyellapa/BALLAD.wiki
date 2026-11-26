# Installation

BALLAD is distributed as a container, so there is nothing to compile and no reference data to download separately.
Pick the route that matches where you will run it.

| Where you run | Use | Image |
|---|---|---|
| Laptop or workstation (Linux, macOS, Windows) | [Docker](#docker) | `vyellapa/ballad:0.1.2` |
| HPC cluster | [Singularity / Apptainer](Singularity) | `vyellapa/ballad:0.1.2` |
| Development, or no containers | [From source](#from-source-conda) | |

The image contains everything except the hg38 FASTA, which the default run does not need: the tools (Python, R,
numbat, cellsnp-lite, samtools, bcftools), the diploid B-ALL expression reference, the Ensembl 102 gene annotation and
the 1000 Genomes SNP site lists. `vyellapa/ballad:latest` points at the newest version; use a version tag such as
`0.1.2` in pipelines so results stay reproducible.

## Docker

1. Install Docker: [Docker Desktop](https://docs.docker.com/get-docker/) on macOS and Windows, or Docker Engine on Linux.
2. **macOS and Windows:** in Docker Desktop, *Settings > Resources*, give Docker:
   - **disk:** at least 10 GB free (the image unpacks to about 4 GB, and updating it needs room for a second copy);
   - **CPUs and memory:** as many as you can spare.
3. **Apple Silicon (M1-M4) Macs:** the image is `linux/amd64`. Docker runs it through emulation (turn on *Use Rosetta
   for x86_64/amd64 emulation* under *Settings > General*). It works, but more slowly than on an Intel/AMD machine.
4. Download the image (once):

   ```bash
   docker pull --platform linux/amd64 vyellapa/ballad:0.1.2
   ```

5. Check that it works:

   ```bash
   docker run --rm --platform linux/amd64 vyellapa/ballad:0.1.2 check
   ```

   You should see the tool versions and the built-in resources:

   ```
   ballad image
   Python 3.12.16
   R version 4.4.3 (2025-02-28) -- "Trophy Case"
   numbat             1.5.2
   hahmmr             1.0.0
   GenomicAlignments  1.42.0
   ...
   cellsnp-lite cellsnp-lite 1.2.3 (htslib 1.21)
   samtools 1.21
   bcftools 1.21
   resources: ball_reference.rds ens_to_symbol.tsv exons_ensembl102.rds genes.tsv genes_merged.bed sites
   panel sites: 5424868
   ```

Next: **[Quick Start](Quick-Start)**.

## Apptainer / Singularity (HPC)

Most clusters do not allow Docker but provide Singularity (now also called Apptainer). Convert the image once into a
single `.sif` file (put it on a project or scratch filesystem):

```bash
module load singularity        # or apptainer; the module name depends on your cluster
singularity pull ballad_0.1.2.sif docker://vyellapa/ballad:0.1.2
singularity run --cleanenv ballad_0.1.2.sif check
```

Running it, SLURM jobs and troubleshooting: **[Singularity](Singularity)**.

## From source (conda)

For development, or to run without containers:

```bash
git clone https://github.com/vyellapa/BALLAD.git
cd BALLAD
conda env create -n ballad -f container/environment.yml     # conda-forge + bioconda only
conda activate ballad
```

`resources/` in the repository already holds the expression reference, the gene annotation and the per-chromosome
SNP site lists. The combined site list (`resources/sites/all.sites.vcf.gz`, too large for GitHub) is built from them on
the first run, in about a minute. Then edit `config.json`: set `fasta` if you will use `--pileup bcftools`, and leave
the other paths as they are unless you rebuild the resources ([Advanced](Advanced#an-in-house-expression-reference)).
Runs use `./ballad.py run ...` with the same options as the container (see [Usage](Usage)).

## Updating

```bash
docker pull --platform linux/amd64 vyellapa/ballad:<new version>                          # Docker
singularity pull ballad_<new version>.sif docker://vyellapa/ballad:<new version>     # Singularity / Apptainer
```

Use a new output folder to keep results from different versions apart.
