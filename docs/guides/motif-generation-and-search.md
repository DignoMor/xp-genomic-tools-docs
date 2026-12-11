# Motif generation and search

This guide connects **motif-centric** generation with **element-centric** and
**exogenous-sequence-centric** motif search while keeping each operation on its
own CLI surface. Detailed contracts live on the linked API, command, and
[MEME format](../reference/formats/motifs/meme.md) pages — this page stays
task-oriented.

## Choose the right tool

| Task | Owner | Typical entrypoint |
| --- | --- | --- |
| Generate or transform motifs and synthetic sequences | **MotifTools** (motif-centric) | [`pwm_seq`](../reference/cli/motif-tools/pwm-seq.md), [`random_seq`](../reference/cli/motif-tools/random-seq.md), [`dinucleotide_transversion`](../reference/cli/motif-tools/dinucleotide-transversion.md) |
| Score genomic regions with motifs | **GenomicElementTools** (element-centric) | [`motif_search`](../reference/cli/genomic-element-tools/motif-search.md) |
| Score exogenous FASTA collections with motifs | **ExogenousSequenceTools** (exogenous-sequence-centric) | [`motif_search`](../reference/cli/exogenous-sequence-tools/motif-search.md) |

Python equivalents for motif objects and generation live under
[`MemeMotif`](../reference/python/motifs/meme-motif.md) and
[`MotifGeneration`](../reference/python/motifs/motif-generation.md).

## Synthetic teaching assets

These deliberate **synthetic** files are published with the site (not private
test fixtures):

| Asset | Role |
| --- | --- |
| [quickstart-synthetic-motif.meme](../get-started/assets/quickstart-synthetic-motif.meme) | Tiny [MEME](../reference/formats/motifs/meme.md) collection (`QUICKSTART_MOTIF`, width 3) |
| [quickstart-synthetic-regions.bed3](../get-started/assets/quickstart-synthetic-regions.bed3) | Two-region [bed3](../reference/formats/foundation/bed3.md) table for element-centric search |
| [quickstart-synthetic-genome.fa](../get-started/assets/quickstart-synthetic-genome.fa) | Matching reference [FASTA](../reference/formats/elements/fasta.md) |

## 1. Generate sequences from a motif (MotifTools)

Sample PWM draws with a fixed seed so outputs are reproducible:

```bash
MotifTools pwm_seq \
  --motif_file assets/quickstart-synthetic-motif.meme \
  --motif_name QUICKSTART_MOTIF \
  --num_sequences 2 \
  --seed 0 \
  --output pwm-sequences.fasta
```

Release **0.5.0a2** reproduces:

```text
>pwm_QUICKSTART_MOTIF_0
GCG
>pwm_QUICKSTART_MOTIF_1
ACG
```

For a deterministic full-width transversion target from the same PWM, use
[`MotifTools dinucleotide_transversion`](../reference/cli/motif-tools/dinucleotide-transversion.md).
Worked even-width, odd-width, tied-column, warning, and mutagenesis-composition
examples live on that command page. The target transverts every consensus
position relative to the source PWM, not necessarily relative to an observed
allele. Required matrix-header `nsites` and `E` stay in force.

The CLI `--warn_score_cutoff` (default `0`) is a heuristic score threshold, not
a p-value. A warning on stderr does not change FASTA bytes or exit status and
does not prove motif knockout. The check scores only the source motif on the
isolated target; evaluate other motifs or insertion boundaries separately if
required. Callers reverse-complement the generated FASTA for minus-strand hits
before ordinary-offset mutagenesis. The generation library function does not
take a cutoff.

For uniform random sequences (optionally with motif exclusions), use
[`MotifTools random_seq`](../reference/cli/motif-tools/random-seq.md) as shown in
the [CLI quickstart](../get-started/cli-quickstart.md).

**Determinism.** `--seed` controls an isolated generator; `0` is valid. Identical
inputs and seed reproduce FASTA bytes for a given release.

**Failures.** Invalid MEME input, unknown motif names, nonpositive counts, and
output-path conflicts fail before partial files are written. Random generation
with active motif exclusions can exhaust its attempt budget and raise
`SequenceGenerationExhaustedError` (see the command reference).

## 2. Search an exogenous FASTA collection

After generation, score the collection with the exogenous-sequence tool:

```bash
ExogenousSequenceTools motif_search \
  --fasta pwm-sequences.fasta \
  --motif_file assets/quickstart-synthetic-motif.meme \
  --output_header es_scores
```

This writes `es_scores.QUICKSTART_MOTIF.npy`, a `(N, L)` track aligned to input
sequence order (`N=2`, `L=3` for the example above). Interpretation details and
dtype rules are on the
[motif track output format](../reference/formats/cli/exogenous-sequence-tools/motif-outputs.md).

### Compare native scores with FIMO

Use `motif.meme` from the [`fimo_scan` example](../reference/cli/exogenous-sequence-tools/fimo-scan.md#example).
It defines the width-three motif `M1` with consensus `ACG`, eight source
sites, and background frequencies of `0.25` for each base. Save this
equal-length collection as `compare.fa`.

```fasta
>candidate_A
AACGT
>candidate_B
TTACG
```

Run both scanners on the same FASTA records and motif probabilities.
`--estimate_background_freq false` and `--background motif_file` select the
same uniform background. The loop runs forward-only and then both-strand
scans with both commands.

```sh
for both in false true; do
  ExogenousSequenceTools motif_search --fasta compare.fa --motif_file motif.meme \
    --output_header "native_$both" --estimate_background_freq false --reverse_complement "$both"
  ExogenousSequenceTools fimo_scan --fasta compare.fa --motif_file motif.meme \
    --output_header "fimo_$both" --background motif_file --motif_pseudocount 0.1 \
    --reverse_complement "$both"
done
```

Native `motif_search` converts probabilities to counts using `nsites`, adds
one count per base at each motif position, and normalizes by `nsites + 4`
for this DNA motif. It sums base-10 log-odds across the window. `fimo_scan`
passes the original probabilities to FIMO and stores the log-odds scores
FIMO prints. FIMO weights its pseudocount of `0.1` by the base frequencies.
Its streamed text mode disables q-value calculation.
[FIMO command reference](https://meme-suite.org/meme/doc/fimo.html?man_type=cmd)

Native both-strand mode keeps the higher score at each start. Take the
position-wise maximum of the two FIMO score tracks to compare that same
summary. Compare complete windows. For this example, starts three and four
contain native padding values and FIMO `NaN` values.

```python
import numpy as np

native_forward = np.load("native_false.M1.npy")
native_both = np.load("native_true.M1.npy")
fimo_forward = np.load("fimo_false.M1.plus.score.npy")
fimo_plus = np.load("fimo_true.M1.plus.score.npy")
fimo_minus = np.load("fimo_true.M1.minus.score.npy")
fimo_both = np.maximum(fimo_plus, fimo_minus)

for scores in (native_forward, fimo_forward, native_both, fimo_both):
    print(np.round(scores[0, :3], 4))
```

Both scanners align row zero to `candidate_A`. In this output, the rows
follow the order of the arrays printed above. With FIMO 5.5.7, both-strand
scanning raises the score at start two, where the window `CGT` matches
`ACG` on the minus strand.

```text
[-0.1013  1.0273 -0.6655]
[-1.1185  4.4216 -3.8885]
[-0.1013  1.0273  1.0273]
[-1.1185  4.4216  4.4216]
```

### Compare an exact minus track with a reverse-complemented PWM

To get FIMO's exact minus scores and p-values, scan the original motif with
`--reverse_complement true` and load `fimo_true.M1.minus.score.npy` and
`fimo_true.M1.minus.pvalue.npy` from the previous example. Both arrays
index the `CGT` window in `candidate_A` at `[0, 2]`.

To scan a reverse-complemented PWM forward, copy `motif.meme` to
`motif-rc.meme` and rename the motif to `M1_RC`. Reverse the position order
and exchange the values in the `A` and `T` columns and in the `C` and `G`
columns. Keep the matrix header and the `ACGT` column order. Replace the
original matrix rows with the resulting values.

```text
0.1 0.7 0.1 0.1
0.1 0.1 0.7 0.1
0.1 0.1 0.1 0.7
```

Save these asymmetric frequencies as `asymmetric.bg`.

```text
A 0.40
C 0.10
G 0.20
T 0.30
```

```sh
ExogenousSequenceTools fimo_scan --fasta compare.fa --motif_file motif.meme \
  --output_header fimo_asymmetric --background asymmetric.bg --motif_pseudocount 0.1 \
  --reverse_complement true
ExogenousSequenceTools fimo_scan --fasta compare.fa --motif_file motif-rc.meme \
  --output_header fimo_asymmetric_rc --background asymmetric.bg --motif_pseudocount 0.1 \
  --reverse_complement false
```

The transformed PWM's plus files still use the original FASTA starts. In
FIMO 5.5.7, `fimo_asymmetric.M1.minus.score.npy[0, 2]` is `5.40506` and
`fimo_asymmetric_rc.M1_RC.plus.score.npy[0, 2]` is `5.79808`. FIMO averages
the frequencies of complementary bases in both-strand mode. The forward-only
scan uses the asymmetric background for the supplied PWM.
[FIMO background model options](https://meme-suite.org/meme/doc/fimo.html?man_type=cmd)

## 3. Search genomic regions instead

When sequences come from the reference genome, use the element-centric command on
the same synthetic inputs as the [Python quickstart](../get-started/python-quickstart.md):

```bash
GenomicElementTools motif_search \
  --fasta_path assets/quickstart-synthetic-genome.fa \
  --region_file_path assets/quickstart-synthetic-regions.bed3 \
  --region_file_type bed3 \
  --motif_file assets/quickstart-synthetic-motif.meme \
  --output_header ge_scores
```

Output tracks follow region row order with shape `(num_regions, region_length)`
for homogeneous regions (`(2, 4)` here). Use these tracks directly or feed them
into downstream element-centric steps such as
[`select_tss_relative_track`](../reference/cli/genomic-element-tools/select-tss-relative-track.md)
(see the [TSS-relative mutagenesis guide](tss-relative-mutagenesis.md)).

**Do not cross wires.** MotifTools generates sequences; it does not score region
or exogenous collections. Each `motif_search` command validates MEME input,
sequence readability, and compatible track lengths before writing `.npy` outputs.

## Next steps

- [Genomic elements workflow](genomic-elements.md) for load/inspect/export before motif scoring
- [MotifTools CLI reference](../reference/cli/motif-tools/index.md)
- [MEME format contract](../reference/formats/motifs/meme.md)
