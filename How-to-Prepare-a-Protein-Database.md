Proteomics pipelines and toolkits like Philosopher relies on protein databases to provide correct peptide identifications. Having a well formatted database is a crucial step towards a proper analysis and that is why Philosopher and its tools depends on protein FASTA files following certain criteria. The most important one is a standard formatting, so the tools can correctly identify the nature of the sequences and its features like the organism name, the gene name and its description. Here are some tips on how to prepare a protein database for your experiment, follow one of the options bellow.

## If you do not have a protein sequence database: `--id`

Run Philosopher from the command line to download one from UniProt. 
Please execute the following two commands:

```
philosopher workspace --init
philosopher database --reviewed --contam --id UP000005640
```

This will generate a human UniProt/SwissProt (i.e. reviewed sequences only) database, with common contaminants and decoys added (with a default decoy prefix rev_). If you would like to use the full UniProt, remove the `--reviewed` tag.

For mouse, for example, use UP000000589. To find the proteome ID for other organisms visit [UniProt](https://www.uniprot.org/proteomes/) and search for the Proteome ID


## If you have your own database, without decoys and contaminants: `--custom`

Add decoys and contaminants and reformat it for FragPipe using the following commands:

```
philosopher workspace --init 
philosopher database --custom <file_name> --contam 
```

## If you have your own database, with decoys and contaminants: `--annotate`

Please reformat it for FragPipe using the following commands:

```
philosopher workspace --init 
philosopher database --annotate <file_name> --prefix <prefix>
```

## Header Formatting
If you need to run the `--custom` or the `--annotate` command you might want to besure to have a protein sequence database with the correct formatting. Philosopher understands the following formats:

* [UniProt](https://www.uniprot.org/help/fasta-headers)
* [NCBI](https://blast.ncbi.nlm.nih.gov/Blast.cgi?CMD=Web&PAGE_TYPE=BlastDocs&DOC_TYPE=BlastHelp)
* ENSEMBL
* Generic

Generic means a simple: `>proteinID`


If you are adding you own decoys, they also need to follow a specific formatting; sequences need to be formatted as a whole protein string in FASTA file with a decoy <prefix> (e.g. rev_ or DECOY_) added at the beginning.

Examples of compatible formats: 
* \>rev_tr|J3KNE0|J3KNE0_HUMAN
* \>DECOY_tr|J3KNE0|J3KNE0_HUMAN

Examples of incompatible formats: 
* \>tr_REVERSED|J3KNE0|J3KNE0_HUMAN
* \>tr|fake_J3KNE0|J3KNE0_HUMAN RanBP2-like
* \>tr|J3KNE0_DECOY|J3KNE0_HUMAN