# Installation

## Using conda

* Step 1 : clone repository with `git clone git@github.com:Tharos-ux/wisp.git`
* Step 2 : navigate to main `wisp` package with `cd wisp/`
* Step 3 : execute the environment config tool with `bash env.sh`

You may then use WISP through `wisp.sh` or `wisp_pipeline.sh`. It is useful for clusters.

Usage :
```bash
# PIPELINE
sbatch --cpus-per-task=8 --mem=80G wisp_pipeline.sh job_name
# through bash (outside conda env)
bash wisp_pipeline.sh job_name
# note : job name must be shared between parameters file name, and input folders (see script, arg $1 is used everywhere)

# STEP-BY-STEP (for more advanced user ; check documentation inside each class as it will cover more)
# through slurm
sbatch --cpus-per-task=8 --mem=80G wisp.sh "/path/to/your/conda/env" "wisp.py parameters_files/your_parameter_file [-b]"
# through bash (outside conda env)
bash wisp.sh "/path/to/your/conda/env" "wisp.py parameters_files/your_parameter_file [-b]"
# -b is a optional parameter. It commands to build the database. Omitting it will put WISP in prediction mode.
```

## Without conda

* Step 1 : clone repository with `git clone git@github.com:Tharos-ux/wisp.git`
* Step 2 : navigate to main `wisp` package with `cd wisp/`
* Step 3 : install dependancies with `python -m pip install -r requirements.txt`

You may then use WISP through `wisp.py`

Usage :
```bash
# CREATE PARAMETERS FILE
python wisp_lib/parameters_init.py your_parameter_file
# [Optional] You may edit it with
nano parameters_files/your_parameter_file.json

# CREATE MANDATORY DIRECTORIES
mkdir -p genomes/train_genomes
mkdir -p genomes/unk_genomes
mkdir -p data
mkdir -p output/job_name
# Put your reference genomes and samples to predict in resp. first and second folder you've just created
# WARNING : names must be consistent with the ones inside your parameters file !

# DOWNLOAD REFERENCE GENOMES
python utilities.py summary_to_dl summary_file.txt your/output/folder
# ... OR NAME THEM IF YOU DOWNLOADED THEM WITH BATCH.ENTREZ
python utilities.py format_tool path/to/genomes

# BUILD DB
python wisp.py parameters_files/your_parameter_file -b

# DO PREDICTIONS
python wisp.py parameters_files/your_parameter_file
```
