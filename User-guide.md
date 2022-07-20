# Installation

:information_source: This section will only cover the bases of usage. If you're familiar with command line, head over [Advanced user]() part.

Depending on if you want (or have) conda, you can follow one or the other procedure. Though, it is recommended to use it, as all prerequisites will be met this way. Otherwise, you need **Python 3.10 or above** with **last version of pip** (`python -m pip install --upgrade pip`) before starting this guide.

## With conda

* Step 1 : clone repository with `git clone git@github.com:Tharos-ux/wisp.git`
* Step 2 : navigate to main `wisp` package with `cd wisp/`
* Step 3 : execute the environment config tool with `bash env.sh`

## Without conda

* Step 1 : clone repository with `git clone git@github.com:Tharos-ux/wisp.git`
* Step 2 : navigate to main `wisp` package with `cd wisp/`
* Step 3 : install dependencies with `python -m pip install -r requirements.txt`

# Basics

## With conda

:information_source: Let's assume `your_parameter_file` is a valid .json file. You may find examples of those inside the `parameters_files` folder. Run below commands with your conda environnement closed!

* To build your database, command is `bash wisp.sh "wisp.py parameters_files/your_parameter_file -b"` 
* To do predictions, command is `bash wisp.sh "wisp.py parameters_files/your_parameter_file"` 

You can use managers such as **slurm** to create background jobs on a cluster (ask your administrator if slurm is configured) ; commands will look like `sbatch wisp.sh "wisp.py parameters_files/your_parameter_file -b"` 

## Without conda

Commands are the same ; though, you need to use solely `python wisp.py parameters_files/your_parameter_file -b` (remove the call to the bash script, keep the Python part) and you're good to go!

# Scripts rundown

Only database creation and prediction won't cover all use-cases ; many other scripts are available. All commands you will see in this list can be used with each of the methods described above : replace the python expression with the new one and you're good to go!

* `utilities.py format_tool path/to/reference/genomes` will rename, accordingly to classification, fresh retrieved genomes which are inside *path/to/reference/genomes*
* `utilities.py aggregate path/to/output` will gather information from all reads of a meta-genomic sample output which is inside *path/to/output* to a single file
* `utilities.py database_features path/to/database output/path/for/figures` will plot features used by XGBoost models from a database folder *path/to/database* as surfaces (outputs will be in *output/path/for/figures*)
* `utilities.py kmers_signatures path/to/reference/genomes output/path/for/figures` will plot kmer signatures variations of a set of genomes situed in *path/to/reference/genomes* and output them to *output/path/for/figures*
* `utilities.py compare_outputs ["path/to/output/1","path/to/output/2", ...] ` will aggregate in a .csv file results from different folders in the list *["path/to/output/1","path/to/output/2", ...]*
* `utilities.py clean_rename path/to/reference/genomes` will suppress conflicting characters from genome names situed in *path/to/reference/genomes*
* `utilities.py summary_to_dl path/to/summary_assembly.txt path/to/reference/genomes` will download a set of genomes described by a file *path/to/summary_assembly.txt* to specified folder *path/to/reference/genomes*
* `utilities.py destroy_sequence path/to/reference/genomes output/path/for/genomes 0.06` will add 6% of random sequencing errors to reference genomes inside *path/to/reference/genomes* and write files to *output/path/for/genomes*
* `utilities.py clean_minion path/to/minion/genomes` will extract sequences from *path/to/minion/genomes* matching length condition and will erase header
* `utilities.py extract_genomes 3 path/to/reference/genomes output/path/for/genomes` will extract all genomes from *path/to/reference/genomes* having at least 3 relatives at family level from reference genomes directory into output path *output/path/for/genomes*
* `wisp_lib/parameters_init.py your_parameter_file` will create a parameters file named *your_parameter_file* with default parameters (you need to edit those according to your own directory set!)
* `wisp.py parameters_files/your_parameter_file -b` will construct the database with parameters defined in parameters file
* `wisp.py parameters_files/your_parameter_file` will bin samples against the database with parameters defined in parameters file