Protein quantification based on isotope labeling


## Usage

`philosopher labelquant [flags]`


## Flags

`--annot`

Annotation file with custom names for the TMT channels. See below how to format your annotation file.

`--bestpsm`

Select the best PSMs for protein quantification

`--dir`

Folder path containing the raw files.

`--level`

MS level for the quantification (default 2)

`--plex`

Number of channels.

`--minprob`

Only use PSMs with a minimun probability score (default 0.7)

`--purity`

Precursor ion purity threshold (default 0.5).

`--removelow`

Ignore the lower % of PSMs based on their summed abundances. 0 Means no removal, entry value must be decimal

`--tol`

M/Z tolerance in PPM (default "10").

`--uniqueonly`

Report quantification based on only unique peptides.


## Example

A 10-plex TMT analysis:

`philosopher labelquant  --plex 10 --dir mz/`


## FAQ

_How to format my annotation file ?_

The annotation file is a simple text (.txt) file named _annotation.txt_. Each line must contain only 2 words,
the first one is the TMT label and the second one the custom name you want to use. Do not add headers to the file.

_example_
```
126 control1
127N control2
127C control3
128N treatment_1
128C treatment_1
129N treatment_2
129C treatment_2
130N treatment_3
130C treatment_3
131N pool_1
```