trimal 1.5.1-r1

Purpose:
  TAFFISH wrapper for trimAl 1.5.1, a command-line suite for automated
  multiple-sequence-alignment trimming, conversion, and alignment statistics.

Usage:
  taf-trimal [TRIMAL_ARGS...]
  taf-trimal -- [TRIMAL_ARGS...]
  taf-trimal -in alignment.fasta -out alignment.trimmed.fasta -automated1
  taf-trimal readal -in alignment.fasta -out alignment.phy -phylip
  taf-trimal statal -in alignment.fasta -sgt

Wrapper options:
  -h, --help       Show this TAFFISH help.
  -v, --version    Show the TAFFISH package version.
  --compile        Print generated shell code instead of running it.
  --               Pass following option-leading arguments to the default
                   upstream command, trimal.

Default upstream command:
  trimal

  Examples:
    taf-trimal -- -h
    taf-trimal -- --version
    taf-trimal -in alignment.fasta -out trimmed.fasta -gappyout
    taf-trimal -in alignment.fasta -out trimmed.fasta -automated1

Command mode:
  This app keeps TAFFISH command mode enabled. If the first argument is not an
  option, TAFFISH runs that executable inside the same trimAl container.

  Examples:
    taf-trimal trimal --version
    taf-trimal readal -h
    taf-trimal statal -h

Common workflows:
  Automatic trimming:
    taf-trimal -in alignment.fasta -out alignment.trimmed.fasta -automated1

  Gap-based trimming with an HTML report:
    taf-trimal \
      -in alignment.fasta \
      -out alignment.gappyout.fasta \
      -gappyout \
      -htmlout alignment.gappyout.html

  Alignment conversion:
    taf-trimal readal -in alignment.fasta -out alignment.phy -phylip

  Gap score statistics:
    taf-trimal statal -in alignment.fasta -sgt > gap-score-distribution.tsv

  Back-translation:
    taf-trimal \
      -in protein_alignment.fasta \
      -backtrans cds_sequences.fasta \
      -out cds_alignment.trimmed.fasta \
      -automated1

Packaged commands:
  trimal, readal, statal, bash, sh.

Inputs:
  trimAl accepts common MSA formats including FASTA, CLUSTAL, NEXUS, PHYLIP,
  and NBRF/PIR. Back-translation requires a protein alignment plus matching CDS
  sequences. readal converts or inspects alignment formats. statal prints gap,
  similarity, consistency, and identity statistics.

Outputs:
  trimAl writes trimmed alignments to stdout or -out. It can write HTML reports
  with -htmlout and column mapping with -colnumbering. readal writes converted
  alignments. statal writes text statistics to stdout.

Platform:
  Native container builds: linux/amd64 and linux/arm64. Runtime is offline and
  does not download databases or models.

Boundaries:
  This app exposes the compiled upstream command suite. It is not an alignment
  generation workflow, phylogenetic tree workflow, or model-selection pipeline.
  The upstream repository also contains research/maintenance Python scripts;
  they are not exposed as supported runtime commands because they are not part
  of the upstream Makefile install surface and require extra Python packages.

  Smoke tests validate versions, help, automated and gap-based trimming, HTML
  output, readal conversion, statal statistics, and back-translation on upstream
  example data. They do not validate every possible option combination or the
  scientific suitability of a trimming method for a given study.
