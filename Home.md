# MYCOTOOLS 
Mycotools facilitates automating large-scale comparative genomics through a
standardized back-end database and software platform for acquiring, interfacing, and analyzing
genome data. 

<br />

## Mycotools database
Mycotools automatically generates/updates a local database of
publicly available annotated genomes, and/or includes locally generated
genome data. Genome data is curated into a systematic `gff3` standard, and stored in a central database with taxonomic and
source metadata. The central database comprises a parsable, primary tab-delimited Mycotools database
(MTDB) metadata file. This enables swift data acquisition, and a singular, scalable file input for
analysis.

<br />

## Mycotools software
The Mycotools software suite includes software for interfacing with the
Mycotools database and modules that serve as building blocks for
conducting and automating/pipelining comparative genomic analysis.

<br />

## Coding contributions
Each standalone script is written with a `cli` function, designed to
handle running the script from the command line, as well as `main` function(s),
which are importable python modules. This enables Mycotools
to be a pipelining-friendly software suite, both from a command line and
python scripting standpoint.

Code edits should focus on stabilizing existing features and simplifying/decerasing the code base.
I try to implement code aligned with principles of the [functional
programming paradigm](https://docs.python.org/3/howto/functional.html) and
modifications should act in accord with this paradigm, i.e. sparing
implementation of new classes, limited necessary abstraction, no hidden state
changes, and function-based flow.


Konkel, Z., Slot, J. C. Mycotools: An Automated and Scalable Platform for
Comparative Genomics. bioRxiv 2023.09.08.556886; doi: https://doi.org/10.1101/2023.09.08.556886

<img align="right" src="https://gitlab.com/xonq/mycotools/-/raw/master/misc/ablogo.png">

<br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br />
