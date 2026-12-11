# `ExogenousSequenceTools fimo_scan`

## Availability

Requires a build of `ExogenousSequenceTools` that includes `fimo_scan` and a
separate MEME Suite FIMO executable. Tested with FIMO 5.5.7.

## Purpose

Export FIMO scores and p-values at each valid forward motif window, including
nonsignificant windows. FIMO text mode uses a p-value threshold of 1 and omits
q-values.

## Inputs

Provide a FASTA file with `--fasta`, a [DNA MEME motif file](../../formats/motifs/meme.md)
with `--motif_file`, and an output path prefix with `--output_header`.

## Types

The input and output arguments are paths. `--reverse_complement` accepts a
boolean.

## Shapes

Each NumPy array has shape `(N, L)` for `N` FASTA records of length `L`.

## Dtypes

Score and p-value tracks contain floating-point values. A valid window contains
only A, C, G, and T in either case. Windows containing any other letter, including
U, and positions beyond the last complete motif window contain `NaN` in both
tracks. A record with no valid windows has an all-`NaN` row.

## Defaults

The command finds `fimo` on `PATH` and reports its version. It supplies FIMO with
the original MEME probabilities, motif-file background, and a motif pseudocount
of `0.1`.

## Choices

Use `--binary /path/to/fimo` to select an executable. Use the default
`--reverse_complement false` for a forward scan.

## Constraints

Use FASTA records with unique IDs and a common sequence length. The first
whitespace-delimited part of each header is the record ID. Use MEME DNA
motifs with unique IDs, a background frequency declaration, and motif IDs
without path separators.

## Outputs

For output prefix `run` and motif `M1`, the forward tracks are
`run.M1.plus.score.npy` and `run.M1.plus.pvalue.npy`. The version-1
`run.manifest.json` records FIMO's version and invocation, input background,
pseudocount, strand, sequence IDs, motif IDs and widths, verified window
counts, and track filenames relative to the manifest.

## Ordering

Rows follow FASTA input order. Column `i` identifies the zero-based left
edge of a window on the input sequence, including for coordinate-like FASTA
IDs. Manifest motif entries follow the MEME file order.

## Side effects

The command runs FIMO and stages the tracks and manifest after it verifies the
scan output. The directory containing the output prefix must exist.

## Failures

Missing required flags trigger an argparse error. The command rejects
`--reverse_complement true`. A missing or failing FIMO executable or
incomplete, malformed, duplicate, or unexpected hits cause the command
to fail before publishing new files.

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
```

The motif has width three, so row zero contains scores and p-values at
columns zero, one, and two. Both tracks contain `NaN` at columns three and
four. In FIMO 5.5.7, `pvalue[0, 2]` is `1.0` for the `CGT` window.
Every complete window in `candidate_B` overlaps `N`, so row one is all `NaN`
in both tracks. The manifest records three expected and three observed windows.

```python
import json
from pathlib import Path

import numpy as np

manifest_path = Path("run.manifest.json")
manifest = json.loads(manifest_path.read_text())
motif = manifest["motifs"][0]
plus = motif["tracks"]["plus"]
score = np.load(manifest_path.parent / plus["score"])
pvalue = np.load(manifest_path.parent / plus["pvalue"])
print(manifest["sequence_ids_in_row_order"])  # ['candidate_A', 'candidate_B']
print(motif["expected_windows_per_strand"], plus["observed_windows"])  # 3 3
print(score[0, 2], pvalue[0, 2])
print(np.isnan(pvalue[1]).all())  # True
```
