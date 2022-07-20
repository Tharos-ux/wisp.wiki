he next lines will describe interfaces you can call, with their parameters.

# Interface : WISP with wisp.py

It will iterate through your unknown genomes and create separate reports for each one, and build databases and models if they don't exist.
You can enforce database creation through this interface.

```bash
wisp.py [-b] [-t number]
```

**Optional arguments :**

+ -t, --multithreading > you can imput an int to define the number of parallel processes you want to spawn (recommanded : your number of cores)
+ -b, --build > tells WISP to build a full database instead of doing a prediction

# Interface : generating parameters file with parameters_init.py

You are free to change those parameters to better fit your current classification requirements.
Code and comments are self explanatory enough, so see this snippet of code for documentation.

```python
    sparkle: str = "small"
    # dict to be converted in .json file to create our parameters set
    params_job: dict = {
        # subreads size and max. of reads in sample
        'window_size': 10000,
        'sampling_objective': 500,
        # params for your database here [kmer_size, subsampling_depth, pattern]
        'domain_ref': [5, 50, [1, 1, 1, 1, 1]],
        'phylum_ref': [5, 100, [1, 1, 1, 1, 1]],
        'group_ref': [4, 100, [1, 1, 1, 1]],
        'order_ref': [4, 100, [1, 1, 1, 1]],
        'family_ref': [4, 100, [1, 1, 1, 1]],
        'merged_ref': [4, 50, [1, 1, 1, 1]],
        # params for your sample here [kmer_size, pattern]
        'domain_sample': [5, [1, 1, 1, 1, 1]],
        'phylum_sample': [5, [1, 1, 1, 1, 1]],
        'group_sample': [4, [1, 1, 1, 1]],
        'order_sample': [4, [1, 1, 1, 1]],
        'family_sample': [4, [1, 1, 1, 1]],
        'merged_sample': [4, [1, 1, 1, 1]],
        # 'input' : location of reference genomes
        'input_train': f"genomes/train_{sparkle}/",
        # 'input_unk' : location of unk genomes
        'input_unk': f"genomes/unk_{sparkle}/",
        # 'output' : output for database
        'database_output': "data/",
        'reports_output': f"output/{sparkle}/",
        # parameters for exploration and algorithm
        'threshold': 0.10,
        'nb_boosts': 10,
        'tree_depth': 10,
        # parameters regarding results
        'test_mode': 'min_set',  # 'no_test', 'min_set', 'verbose'
        # parameter for read selection, significance for softprob
        'reads_th': 0.1,
        'selection_mode': 'delta_mean',  # 'min_max','delta_mean','delta_sum'
        # force rebuilding full model, when you re-use a database but you changed model parameters
        'force_model_rebuild': True,  # never set true in multithread mode
        # tells the software if should consider both orientations or assume it is 3' -> 5' and computes canonical kmers
        'single_way': True,
        'targeted_level': 'family',  # domain, phylum, group, order, family
        'levels_list': ['domain', 'phylum', 'group', 'order', 'family'],
        'abundance_threshold': 0.25,
        # to fetch WISP genomes from refseq
        'email': 'XXXXXXXXXXXXXXX@XXXXXXX.XX',
        'annotate_path': 'genomes/to_annotate',
        'accession_numbers': 'genomes/assembly_summary.txt',
        # name for database
        'db_name': sparkle,
        'prefix_job': sparkle,
        'log_file': f'LOG_wisp_{sparkle}'
    }
```

You can modify the raw .json file, or update the dict contained in script *wisp_lib/parameters_init.py* and re-generate the file with :

```bash
wisp_lib/parameters_init.py filename
```

**Optional arguments :**

+ -t, --multithreading > you can imput an int to define the number of parallel processes you want to spawn (recommanded : your number of cores)