## Syntax

Parser-derived invocation for `ExogenousSequenceTools fimo_scan`:

```text
ExogenousSequenceTools fimo_scan [-h] --fasta FASTA --motif_file MOTIF_FILE --output_header OUTPUT_HEADER [--binary BINARY] [--reverse_complement REVERSE_COMPLEMENT] [--background BACKGROUND] [--motif_pseudocount MOTIF_PSEUDOCOUNT]
```

### Options

| Flags | Required | Type | Choices | Default | Repeatable | Parser help |
| --- | --- | --- | --- | --- | --- | --- |
| `--fasta` | yes | `inapplicable` | inapplicable | `none` | no | Path to the sequence fasta file. |
| `--motif_file` | yes | `inapplicable` | inapplicable | `none` | no | Path to the DNA MEME motif file. |
| `--output_header` | yes | `inapplicable` | inapplicable | `none` | no | Path prefix for output tracks. |
| `--binary` | no | `inapplicable` | inapplicable | `none` | no | Path to the FIMO executable (default: fimo on PATH). |
| `--reverse_complement` | no | `str2bool` | inapplicable | `False` | no | Scan both strands with true, or forward only with false (default: false). |
| `--background` | no | `inapplicable` | inapplicable | `motif_file` | no | Select motif_file (default), uniform, or a MEME background file path. |
| `--motif_pseudocount` | no | `float` | inapplicable | `0.1` | no | Finite nonnegative motif pseudocount passed to FIMO (default: 0.1). |
