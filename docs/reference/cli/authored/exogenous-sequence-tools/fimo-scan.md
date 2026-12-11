# `ExogenousSequenceTools fimo_scan`

## Availability

Requires a build of `ExogenousSequenceTools` that includes `fimo_scan` and a
separate MEME Suite FIMO executable. Tested with FIMO 5.5.7.

## Purpose

Export FIMO scores and p-values at each valid motif window, including
nonsignificant windows and p-values of 1. The command streams FIMO's text results
with a p-value threshold of 1. FIMO's `--text` mode disables q-value calculation.
[FIMO command reference](https://meme-suite.org/meme/doc/fimo.html?man_type=cmd)

## Inputs

Provide a FASTA file with `--fasta`, a [DNA MEME motif file](../../formats/motifs/meme.md)
with `--motif_file`, and an output path prefix with `--output_header`.

## Types

The input and output arguments are paths. `--reverse_complement` accepts a
boolean. `--motif_pseudocount` accepts a finite, nonnegative number.

## Shapes

Each NumPy array has shape `(N, L)` for `N` FASTA records of length `L`.

## Dtypes

Score and p-value tracks contain floating-point values. A valid window contains
only A, C, G, and T in either case. Windows containing any other letter, including
U, and positions beyond the last complete motif window contain `NaN` in both
tracks. A record with no valid windows has an all-`NaN` row.

## Defaults

The command finds `fimo` on `PATH` and reports its version. The default
`--background motif_file` selects the frequencies declared in the motif file.
The default `--motif_pseudocount` is `0.1`.

## Choices

Use `--binary /path/to/fimo` to select an executable. The default
`--reverse_complement false` scans the supplied motif forward. Set
`--reverse_complement true` to scan both strands and save each strand separately.
Native [`motif_search`](motif-search.md) keeps the higher of its two strand scores
at each start in both-strand mode.

Use `--background uniform` to assign each DNA base frequency `0.25`, or pass
a path, such as `--background sample.bg`. Supply a MEME Suite background model
with frequencies for uppercase `A`, `C`, `G`, and `T`. FIMO uses the single-base
frequencies from the file.
[MEME Suite background model format](https://meme-suite.org/meme/doc/bfile-format.html)

Use `--motif_pseudocount` to change the pseudocount that FIMO applies to the
original MEME probabilities. FIMO weights the pseudocount for each base by
that base's background frequency.
[FIMO scoring options](https://meme-suite.org/meme/doc/fimo.html)

## Constraints

Use FASTA records with unique IDs and a common sequence length. The first
whitespace-delimited part of each header is the record ID. Use MEME DNA motifs
with unique IDs that contain no path separators. When the motif file omits
background frequencies, supply `--background uniform` or a background file.

## Outputs

For output prefix `run` and motif `M1`, the forward tracks are
`run.M1.plus.score.npy` and `run.M1.plus.pvalue.npy`. Both-strand mode also
writes `run.M1.minus.score.npy` and `run.M1.minus.pvalue.npy`. The version-1
`run.manifest.json` records FIMO's version and invocation, input background,
pseudocount, strands, sequence IDs, motif IDs and widths, verified window
counts, and track filenames relative to the manifest.
The background `source` is `motif_file`, `uniform`, or `file`.
`input_frequencies` records the selected frequencies before FIMO applies its
scoring rules.

## Ordering

Rows follow FASTA input order. On both strands, column `i` identifies the
zero-based left edge of the same window on the original FASTA sequence,
including for coordinate-like FASTA IDs. Manifest motif entries follow the
MEME file order.

## Side effects

The command runs FIMO and stages the tracks and manifest after it verifies the
scan output. The directory containing the output prefix must exist.

## Failures

Missing required flags trigger an argparse error. A missing or failing FIMO
executable or malformed, duplicate, or unexpected hits cause the command to
fail before publishing new files. The command checks each reported matched
sequence against the FASTA window in the hit's strand orientation. The check
also applies to hits at windows containing U, which are discarded. A missing
result at any expected valid window on either requested strand also fails the
run. Output paths must differ from the input paths, including the selected
background file.

## Example

Save the following as `candidate.fa` and `motif.meme`, respectively.

```fasta
>candidate_A
AACGT
>candidate_B
AANGT
```

```text
MEME version 4

ALPHABET=ACGT

strands: + -

Background letter frequencies
A 0.25 C 0.25 G 0.25 T 0.25

MOTIF M1
letter-probability matrix: alength= 4 w= 3 nsites= 8 E= 1e-4
0.7 0.1 0.1 0.1
0.1 0.7 0.1 0.1
0.1 0.1 0.7 0.1
```

```sh
ExogenousSequenceTools fimo_scan --fasta candidate.fa --motif_file motif.meme --output_header run
ExogenousSequenceTools fimo_scan --fasta candidate.fa --motif_file motif.meme \
  --output_header run_both --reverse_complement true
```

To select a uniform background and a different pseudocount, add
`--background uniform --motif_pseudocount 0.5`.

The motif has width three, so row zero contains scores and p-values at
columns zero, one, and two. Index `[0, 2]` selects the original `CGT` window on
both strands. With FIMO 5.5.7 and these settings, its plus p-value is `1.0` and
its minus p-value is `0.0156`. All tracks contain `NaN` at columns three and
four. Every complete window in `candidate_B` overlaps `N`, so row one is all
`NaN`. The manifest records three expected and observed windows per strand.

```python
import json
from pathlib import Path

import numpy as np

manifest_path = Path("run_both.manifest.json")
manifest = json.loads(manifest_path.read_text())
motif = manifest["motifs"][0]
minus = motif["tracks"]["minus"]
score = np.load(manifest_path.parent / minus["score"])
pvalue = np.load(manifest_path.parent / minus["pvalue"])
print(manifest["sequence_ids_in_row_order"])  # ['candidate_A', 'candidate_B']
print(motif["expected_windows_per_strand"], minus["observed_windows"])  # 3 3
print(score[0, 2], pvalue[0, 2])  # 4.4216 0.0156
print(np.isnan(pvalue[1]).all())  # True
```

Run the original motif in both-strand mode and load its minus files to get
FIMO's exact minus scores and p-values. You can also supply a
reverse-complemented PWM and run a forward-only scan. That workflow writes
plus tracks for the supplied PWM at the original FASTA starts. With an
asymmetric background, the two workflows can produce different scores.
See the [worked native and FIMO comparison](../../../guides/motif-generation-and-search.md#compare-native-scores-with-fimo).
