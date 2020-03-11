Peptide-spectrum matching using the [Comet](http://comet-ms.sourceforge.net/) database search engine.


## Version
Comet release 201901 rev. 1


## Usage

`philosopher comet [flags] [files]`


## Flags


`--noindex`

Skip raw file indexing.

`--print`

Print the default parameter file to the local directory.

`--param`

Points the location of the parameter file for the analysis.


## Example

Execute Comet using the parameter file _param.txt_, and using 2 converted raw files _sample1_ and _sample2_. Comet will analyze them one at a time using the specified parameters.

`philosopher comet --param comet.params sample1.mzml sample2.mzml`
