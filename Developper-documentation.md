# Classes organization

## Support tools : package `wisp_tools`

The five classes inside this folder contains support functions that are not specific to WISP.

* `my_checker` is about checking types and comparing them to function signature. Usage of the two decorators is described inside the class.
* `my_coros` contains the co-routine method ; this class aims to gather multi-threading tools.
* `my_fasta` is about loading and processing .fna/.fastq/.fasta files. It uses the `biopython` package, however this class is badly optimized as of now.
* `my_logs` contains the logging facilities for this project.
* `my_maths` contains mathematical tools. It is currently unused, but stays as a placeholder for future expansions.

To help figuring out package origin, all functions inside this folder are prefixed by `my_`.

## Plotting facilities : package `wisp_view`

All representation facilities are condensed inside this package.

* `mass_analysis` contains functions to compare multiple outputs.
* `plotters` is about plotting models and databases (model interpretation).
* `tex_report` contains tools to create a LaTeX report.
* `tree_rendering` creates trees with graphviz engine ; disabled as of now, as graphviz does not run on the cluster I had access to.
* `visualisation_tool` is about plotting results of predictions and validation of models (output interpretation)

## Encoding kmers and manipulating data : package `wisp_lib`

Those support functions, however, are specific to WISP.

* `data_manipulation` contains all functions to create, edit, and check existence of files used by WISP.
* `kmers_coders` contains all function that encode, decode kmers, split subreads.
* `parameters_init` is about creating a parameter file.

## Other stuff : main `wisp` package

### WISP core utilities

* `build_softprob` contains methods to build models.
* `predictors` does prediction stuff and maths on it.
* `sample_class` contains database creation utilities.
* `utilities` is a call script for most of the support functions.
* `wisp_build` is a loop to build databases and models.
* `wisp_predict` is a loop to predict samples.
* `wisp` is a thread manager (interface we call) for prediction and build.

### Other files

* `_version` and `versioneer` handles version managment to track program current version and displaying it in reports and such.
* `setup` and `MANIFEST` are about creating the package (future PyPi distribution intended).
* `Dockerfile` is an attempt to create a Docker env.
* `processing` is about testing leave-one-out (see [report](https://github.com/Tharos-ux/wisp/blob/master/preview/Bacterial_families_identification_from_long_reads___machine_learning_with_XGBoost_.pdf)).
* `wisp_pipeline` is about executing full pipeline over a set of files.
* `env` is about creating conda environment and directories.