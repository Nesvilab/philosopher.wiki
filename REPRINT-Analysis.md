Philosopher can generate reports tailored for the [REPRINT](https://reprint-apms.org/) AP-MS analysis. In order to do that, you can follow the [Simple data analysis](Simple-Data-Analysis) tutorial and add the following changes.

1. The folder names should reflect the nature of the sample. Experiment names should be written as `GENE_CONDITION`, and controls should be just named `CONTROL`. If there are replciatres, an underscore followed by the replicate number can also be added (e.g. `HDAC8_1`, `HDAC8_2`, `CONTROL_1`, `CONTROL_2`).

2. When executing the report command, add the following flag: `--reprint`. A new text file called `reprint.tsv` will be created and can be used as input for your Reprint analysis.
