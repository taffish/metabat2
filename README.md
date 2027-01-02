# MetaBAT 2

MetaBAT 2 groups assembled metagenomic contigs into genome bins, optionally using read coverage data.

MetaBAT is developed by the [MetaBAT project](https://bitbucket.org/berkeleylab/metabat). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `metabat2` · `2.18-r3`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/metabat2/2.18-r3/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/metabat2) and [GHCR](https://github.com/taffish/metabat2/pkgs/container/metabat2).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**MetaBAT2** uses upstream source `2.18-25-g8eb9602`. The binaries report `2.17.91-g8eb9602` because of upstream version metadata. Select a program after the TAFFISH launcher.

- **Binning** includes `metabat2`, its `metabat` entry point, the older `metabat1` and the convenience script `runMetaBat.sh`.
- **Depth and overlap summaries** include `jgi_summarize_bam_contig_depths`, `contigOverlaps`, `aggregateBinDepths.pl` and `aggregateContigOverlapsByBin.pl`.
- **File preparation** includes `merge_abundances.py` and `filter_sam_by_min_len.py`.

Read alignment is separate. No reference database is required.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install metabat2 2.18-r3
```

## Quick Start

Use an assembly FASTA (`assembly.fa`), its matching depth table (`depth.txt`) and a writable `bins/` directory.

```sh
taf-metabat2-v2.18-r3 metabat2  --inFile assembly.fa  --abdFile depth.txt  --outFile bins/bin  --numThreads 8
```

Look in `bins/` for bin FASTA files whose names start with `bin`.

## Usage

### Basic Usage

Show TAFFISH wrapper help and version:

```sh
taf-metabat2 --help
taf-metabat2 --version
```

Show upstream MetaBAT2 help:

```sh
taf-metabat2 -- -h
taf-metabat2 metabat2 -h
```

Run MetaBAT2 from an assembly and depth file:

```sh
taf-metabat2 metabat2 \
  --inFile assembly.fa \
  --abdFile depth.txt \
  --outFile bins/bin \
  --numThreads 8
```

Generate a depth file from coordinate-sorted BAM files:

```sh
taf-metabat2 jgi_summarize_bam_contig_depths \
  --referenceFasta assembly.fa \
  --outputDepth depth.txt \
  sample1.sorted.bam sample2.sorted.bam
```

Run the upstream convenience wrapper:

```sh
taf-metabat2 runMetaBat.sh \
  --numThreads 8 \
  assembly.fa \
  sample1.sorted.bam sample2.sorted.bam
```

Run MetaBAT1 if needed:

```sh
taf-metabat2 metabat1 -i assembly.fa -a depth.txt -o bins1/bin
```

### Command Mode

The default command is `metabat2`. Because command mode is enabled, the first
non-option argument is treated as a command inside the same container.

Recommended patterns:

```sh
taf-metabat2 -- -h
taf-metabat2 metabat2 -h
taf-metabat2 runMetaBat.sh ...
taf-metabat2 jgi_summarize_bam_contig_depths ...
```

For upstream helpers, prefer `taf-metabat2 helper-command ...`. Use `--` mainly
for option-leading arguments to the default `metabat2` command.

Current TAFFISH automatic command mode reconstructs the container command as a
shell command line. Prefer paths without whitespace. If a path contains spaces,
pass literal single quotes as part of that argument so it remains one path:

```sh
taf-metabat2 metabat2 \
  --inFile "'data/assembly input.fa'" \
  --abdFile "'data/depth input.txt'" \
  --outFile "'results/binned output/bin'"
```

The inner single quotes are intentional. This exact form passed a real
depth-generation and binning regression through the generated wrapper; ordinary
shell quoting without the embedded quotes is insufficient.

### TAFFISH help

```sh
taf-metabat2-v2.18-r3 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/metabat2/2.18-r3/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

Core inputs:

- assembly FASTA or gzipped FASTA
- optional depth table produced by `jgi_summarize_bam_contig_depths`
- optional coordinate-sorted and indexed BAM files for `runMetaBat.sh`

Core outputs:

- bin FASTA files from `metabat2`
- depth table from `jgi_summarize_bam_contig_depths`
- optional label-only bin assignments when using MetaBAT options such as `-l`
- helper summaries from scripts such as `aggregateBinDepths.pl`

BAM sorting and indexing are user responsibilities. This app does not align
reads, sort BAMs, index BAMs, assess bin quality, or run CheckM/GTDB-Tk.

## Technical Details

Release: [v2.18-r3](https://github.com/taffish/metabat2/tree/v2.18-r3) · [Package manifest](https://github.com/taffish/metabat2/blob/93c6e05d26864a4d2f8f0a7754c1563cb9023f68/taffish.toml) · Image: `ghcr.io/taffish/metabat2:2.18-r3`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for MetaBAT2, a metagenome binning toolkit for reconstructing
metagenome-assembled genomes from assembled contigs and optional read-mapping
coverage information.

</details>

<details>
<summary>Package Identity</summary>

- name: `metabat2`
- command: `taf-metabat2`
- version: `2.18-r3`
- kind: `tool`
- image: `ghcr.io/taffish/metabat2:2.18-r3`
- upstream project: MetaBAT
- upstream source: Bitbucket commit `8eb96023ef627d1955c05e3aca348c84b8757914`
- upstream distribution label: `2.18-25-g8eb9602`
- runtime banner: `2.17.91-g8eb9602`
- default upstream command: `metabat2`
- app license: Apache-2.0
- upstream license: BSD-3-Clause-LBNL

</details>

<details>
<summary>Version Notes</summary>

The TAFFISH package version intentionally stays simple: `2.18-r3`.

MetaBAT's current official Docker distribution is based on a post-`v2.18`
commit and labels that build as `2.18-25-g8eb9602`. MetaBAT still keeps `2.17`
in its internal `VERSION` file. This TAFFISH source build records the
reproducible runtime banner `2.17.91-g8eb9602`, representing the exact commit at
91 commits after `v2.17`; it avoids the official Docker build's dirty and
timestamp-dependent banner. This version mismatch originates in upstream
metadata, not in the TAFFISH wrapper. The exact source commit and runtime banner
are recorded in `taffish.toml`, image provenance files, README, help, release
notes, and smoke tests.

The two upstream commits after the prior TAFFISH source snapshot update only
MetaBAT's README with current issue-tracker and wiki locations; compiled source,
CMake files, scripts, and tests are unchanged. The official Docker tag is
published for `linux/amd64`; TAFFISH builds the checksum-pinned source for both
native `linux/amd64` and `linux/arm64` and removes upstream host-specific CPU
tuning. Bioconda still provides the older `2.18_23_gc869c52` build, so it is not
used as a source for this release.

The image is built from the checksum-pinned Bitbucket source zip rather than
from the official Docker image. The upstream CMake file adds `-mtune=native` for
Release builds; TAFFISH removes that native CPU tuning during the container
build so the published image is not tied to the build host CPU.

</details>

<details>
<summary>Installation notes and alternatives</summary>

Install from the public TAFFISH Hub index:

```sh
taf update
taf install metabat2
```

Install the exact release:

```sh
taf install metabat2 2.18-r3
```

To test a local source checkout instead:

```sh
taf install --from .
```

</details>

<details>
<summary>Packaged Runtime</summary>

The image includes:

- `metabat2`
- `metabat` symlink to `metabat2`
- `metabat1`
- `runMetaBat.sh`
- `jgi_summarize_bam_contig_depths`
- `contigOverlaps`
- helper scripts: `aggregateBinDepths.pl`, `aggregateContigOverlapsByBin.pl`,
  `merge_abundances.py`, `filter_sam_by_min_len.py`,
  `merge_depths-DEPRECATED.pl`
- Bash, Perl, Python 3, HTSlib runtime, OpenMP runtime, and compression/runtime
  libraries needed for FASTA/BAM/depth workflows

No external database is required. The main external resources are the user's own
assembly FASTA and BAM/depth inputs.

</details>

<details>
<summary>Boundaries</summary>

This app does not bundle large datasets or databases because MetaBAT2 does not
require a reference database for its core binning workflow. It does not perform
read alignment, BAM sort/index, dereplication, taxonomy assignment, bin quality
estimation, or MAG reporting. Those steps should be handled by separate tools or
flows.

The smoke test uses upstream tiny fixture FASTA/BAM files and does not access
the network.

</details>

<details>
<summary>Smoke Coverage</summary>

Smoke tests are offline and self-contained. They check:

- exact runtime banner for `metabat2`, `metabat`, `metabat1`,
  `jgi_summarize_bam_contig_depths`, and `contigOverlaps`
- helper script usage for `runMetaBat.sh`, Perl helpers, and Python helpers
- depth generation from a tiny BAM
- direct `metabat2` binning from a tiny assembly and depth table
- `runMetaBat.sh` wrapper path
- helper summarization with `aggregateBinDepths.pl`

Smoke is not a scientific benchmark and does not judge MAG completeness,
contamination, taxonomy, or downstream quality.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: BSD-3-Clause-LBNL.

### Citation

Kang et al. MetaBAT, an efficient tool for accurately reconstructing single
genomes from complex microbial communities. PeerJ 3:e1165 (2015).
DOI: <https://doi.org/10.7717/peerj.1165>

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
