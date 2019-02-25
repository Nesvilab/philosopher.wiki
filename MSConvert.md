Convert mass spec data file formats


## Usage

`philosopher msconvert [flags] [files]`


## Flags

`--format`

mzML, mzXML, mz5, mgf, text, ms1, cms1, ms2, cms2.

`--intenconding`

Intensity default binary encoding (default "64")

`--mzenconding`

MZ default binary encoding (default "64")

`--noindex`

do not write index

`--zlib`

use zlib compression for binary data


## Example

`philosopher pipeline --config philosopher.yaml folder1/ folder2/ folder3`


## FAQ

_Can I convert .raw files ?_

No, this only provides you with post-conversion file formats.

_Why I can't see this command when running the Windows version ?_

MSconvert is not available for the Philosopher Windows format due to system dependencies that cannot be attended.
