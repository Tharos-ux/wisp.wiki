# WISP : Bacterial families identification from long reads, machine learning with XGBoost

This wiki aims to describe program structure in order to keep it maintainable. It will focus upon the python files and their core functions rather than bash scripts, usage or biological data treatment.

:warning: Important note : All dependencies are listed in the `requirements.txt` file.

## Classes organization

### Support tools : package `python_tools`

The five classes inside this folder contains support functions that are not specific to WISP.

+ `my_checker`is about checking types and comparing them to function signature. Usage of the two decorators is described inside the class.
+ `my_coros` contains the co-routine method ; this class aims to gather multi-threading tools
+ `my_fasta` is about loading and processing .fna/.fastq/.fasta files. It uses the `biopython` package, however this class is badly optimized as of now.
+ `my_logs` contains the logging facilities for this project.
+ `my_maths` contains mathematical tools. It is currently unused, but stays as a placeholder for future expansions.

To help figuring out package origin, all functions inside this folder are prefixed by `my_`.

