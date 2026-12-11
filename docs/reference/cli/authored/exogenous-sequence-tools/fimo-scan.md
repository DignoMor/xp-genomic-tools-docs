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
boolean. `--motif_pseudocount` accepts a finite, nonnegative number.

## Shapes

Each NumPy array has shape `(N, L)` for `N` FASTA records of length `L`.

## Dtypes

Score and p-value tracks contain floating-point values. Positions beyond the
last complete motif window contain `NaN` in both tracks.

## Defaults

The command finds `fimo` on `PATH` and reports its version. The default
`--background motif_file` selects the frequencies declared in the motif file.
The default `--motif_pseudocount` is `0.1`.

## Choices

Use `--binary /path/to/fimo` to select an executable. Use the default
`--reverse_complement false` for a forward scan.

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

Use unambiguous DNA with unique FASTA sequence IDs and a common sequence length.
When the motif file omits background frequencies, supply `--background uniform`
or a background file.

## Outputs

For output prefix `run` and motif `M1`, the forward tracks are
`run.M1.plus.score.npy` and `run.M1.plus.pvalue.npy`. The version-1
`run.manifest.json` records FIMO's version and invocation, input background,
pseudocount, strand, sequence IDs, motif IDs and widths, verified window
counts, and track filenames relative to the manifest.
The background `source` is `motif_file`, `uniform`, or `file`.
`input_frequencies` records the selected frequencies before FIMO applies its
scoring rules.

## Ordering

Rows follow FASTA input order. Column `i` identifies the zero-based left
edge of a window on the input sequence.

## Side effects

The command runs FIMO and stages the tracks and manifest after it verifies the
scan output. The directory containing the output prefix must exist.

## Failures

Missing required flags trigger an argparse error. The command rejects
`--reverse_complement true`. A missing or failing FIMO executable produces an
error before the command publishes output.

## Example

Save the following as `candidate.fa` and `motif.meme`, respectively.

```fasta
>candidate_A
AACGT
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

To select a uniform background and a different pseudocount, add
`--background uniform --motif_pseudocount 0.5`.

The motif has width three, so row zero contains scores and p-values at
columns zero, one, and two. Both tracks contain `NaN` at columns three and
four. In FIMO 5.5.7, `pvalue[0, 2]` is `1.0` for the `CGT` window.

```python
import json
from pathlib import Path

import numpy as np

manifest_path = Path("run.manifest.json")
manifest = json.loads(manifest_path.read_text())
plus = manifest["motifs"][0]["tracks"]["plus"]
score = np.load(manifest_path.parent / plus["score"])
pvalue = np.load(manifest_path.parent / plus["pvalue"])
print(manifest["sequence_ids_in_row_order"][0], score[0, 2], pvalue[0, 2])
```
