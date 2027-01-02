# trimAl

trimAl trims multiple sequence alignments, converts alignment formats and reports summary statistics.

trimAl is developed by the [trimAl project](https://trimal.readthedocs.io). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `trimal` · `1.5.1-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/trimal/1.5.1-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/trimal) and [GHCR](https://github.com/taffish/trimal/pkgs/container/trimal).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

trimAl 1.5.1 provides three offline commands. Name `trimal` for alignment trimming, `readal` for format inspection and conversion or `statal` for alignment statistics. The upstream research scripts are outside the supported command set.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install trimal 1.5.1-r1
```

## Quick Start

Supply `alignment.fasta` and a new output path.

```sh
taf-trimal-v1.5.1-r1  -in alignment.fasta  -out alignment.trimmed.fasta  -automated1
```

Compare `alignment.trimmed.fasta` with the original alignment.

## Usage

Show TAFFISH wrapper help:

```sh
taf-trimal --help
```

Show upstream trimAl help or version:

```sh
taf-trimal -- -h
taf-trimal -- --version
```

Trim an alignment with the automatic heuristic:

```sh
taf-trimal \
  -in alignment.fasta \
  -out alignment.trimmed.fasta \
  -automated1
```

Use gap-based trimming and write an HTML summary:

```sh
taf-trimal \
  -in alignment.fasta \
  -out alignment.gappyout.fasta \
  -gappyout \
  -htmlout alignment.gappyout.html
```

Convert an alignment with `readal`:

```sh
taf-trimal readal \
  -in alignment.fasta \
  -out alignment.phy \
  -phylip
```

Compute alignment statistics with `statal`:

```sh
taf-trimal statal \
  -in alignment.fasta \
  -sgt \
  > gap-score-distribution.tsv
```

Back-translate a trimmed amino-acid alignment to coding DNA:

```sh
taf-trimal \
  -in protein_alignment.fasta \
  -backtrans cds_sequences.fasta \
  -out cds_alignment.trimmed.fasta \
  -automated1
```

### TAFFISH help

```sh
taf-trimal-v1.5.1-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/trimal/1.5.1-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

`trimal` accepts common MSA formats including FASTA, CLUSTAL, NEXUS, PHYLIP, and NBRF/PIR. It can write trimmed alignments to stdout or `-out`, generate HTML reports with `-htmlout`, produce column-number mapping with `-colnumbering`, compare sets of alignments with `-compareset`, and back-translate protein alignments with `-backtrans`.

Common trimming modes include:

- `-automated1`
- `-gappyout`
- `-strict`
- `-strictplus`
- `-nogaps`
- `-noallgaps`
- manual thresholds such as `-gt`, `-st`, `-ct`, and `-cons`
- manual column or sequence removal with `-selectcols` and `-selectseqs`

The image keeps the upstream example dataset and documentation under:

```text
/opt/trimal/share/doc/trimal/
```

## Technical Details

Release: [v1.5.1-r1](https://github.com/taffish/trimal/tree/v1.5.1-r1) · [Package manifest](https://github.com/taffish/trimal/blob/f557c5cf48301d692689088c350a5b02d7260a5f/taffish.toml) · Image: `ghcr.io/taffish/trimal:1.5.1-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [trimAl](https://github.com/inab/trimal) 1.5.1, a command-line suite for automated trimming, conversion, and summary statistics of multiple sequence alignments used in phylogenetic analyses.

Package identity:

- App: `trimal`
- Command: `taf-trimal`
- Kind: `tool`
- TAFFISH release: `1.5.1-r1`
- Container image: `ghcr.io/taffish/trimal:1.5.1-r1`
- Upstream: `inab/trimal` tag `v1.5.1`
- Runtime version banner: `trimAl/readAl/statAl v1.5.rev1 build[2025-11-25]`
- Native platforms: `linux/amd64`, `linux/arm64`

</details>

<details>
<summary>Packaged Commands</summary>

The image builds the upstream `v1.5.1` source release and installs:

- `trimal`: default command for trimming multiple sequence alignments.
- `readal`: alignment format conversion and inspection helper.
- `statal`: alignment statistics helper built by upstream `make`.

TAFFISH command mode is enabled, so helper commands are called as `taf-trimal readal ...` or `taf-trimal statal ...`. For upstream trimAl options beginning with `-`, pass them directly to `taf-trimal` or use `taf-trimal -- ...` when you need to avoid wrapper option parsing.

The upstream repository also contains research/maintenance Python scripts under `scripts/`. This app does not expose those scripts as supported runtime commands because they are not installed by the upstream Makefile and several require extra Python/Biopython/NumPy or Python 2 compatibility. The packaged command surface is the compiled `trimal`, `readal`, and `statal` suite.

</details>

<details>
<summary>Platform</summary>

This app is built from source on Debian 12 and declares native `linux/amd64` and `linux/arm64` container builds. It does not require network access at runtime and does not download databases or models.

</details>

<details>
<summary>Boundaries</summary>

This is a tool app, not a TAFFISH flow. It exposes the upstream compiled command suite and does not run alignment generation, phylogenetic tree inference, model selection, or downstream visualization outside trimAl's own `-htmlout` report.

Smoke tests check version banners, help surfaces, dynamic-library linkage, automated and gap-based trimming, HTML report creation, `readal` conversion, `statal` statistics, and back-translation using upstream example data. They do not validate all possible parameter combinations or scientific suitability of a trimming strategy for a particular study.

</details>

<details>
<summary>Metadata</summary>

- Upstream repository: <https://github.com/inab/trimal>
- Upstream documentation: <https://trimal.readthedocs.io>
- Upstream release: <https://github.com/inab/trimal/releases/tag/v1.5.1>
- Upstream license: GPL-3.0-or-later
- Citation: Capella-Gutierrez S, Silla-Martinez JM, Gabaldon T. 2009. `trimAl: a tool for automated alignment trimming in large-scale phylogenetic analyses.`
- DOI: `10.1093/bioinformatics/btp348`
- PMID: `19505945`

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: GPL-3.0-or-later.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
