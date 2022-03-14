Welcome to the Twist_DNA_Solid wiki!

### Example of how to run the pipeline in Uppsala  
`git clone https://github.com/genomic-medicine-sweden/Twist_DNA_Solid.git .`  
`git checkout v0.1.1-alpha`  
`cd Twist_DNA_Solid`  
`python3.9 -m venv ~/Snakemake/venv/`  
`source ~/Snakemake/venv/bin/activate`  
`pip install -r requirements.txt`  
`pip install hydra_genetics`   

#Generate sample and unit files (modify tumor content values in samles.tsv after creation)
`hydra-genetics create-input-files -d path/dir1 -d path/dir2`

#Run the pipeline   
`module add snakemake singularity slurm-drmaa`  
`snakemake --notemp --profile slurm -s workflow/Snakefile -j 100 --restart-times 2 \`  
`--use-singularity --singularity-args "-e --cleanenv -B /projects -B /data -B /beegfs-storage"`

### Modification needed if not run in Uppsala
`Modify file paths in config/config.yaml`  
`Make your own profile`  
`Modify start command`  

### Key components of the pipeline
* [workflow/Snakefile](https://github.com/genomic-medicine-sweden/Twist_DNA_Solid/blob/develop/workflow/Snakefile) - Imports selected modules from [hydra-genetics](https://github.com/hydra-genetics)  
* [workflow/rules/common.smk](https://github.com/genomic-medicine-sweden/Twist_DNA_Solid/blob/develop/workflow/rules/common.smk) - Specifies the output files that we want to keep
* [workflow/rules/results_files.smk](https://github.com/genomic-medicine-sweden/Twist_DNA_Solid/blob/develop/workflow/rules/result_files.smk) - Rules that copy output files (specified in common.smk) from the output of the pipeline to the results folder structure of your choice
* [config/config.yaml](https://github.com/genomic-medicine-sweden/Twist_DNA_Solid/blob/develop/config/config.yaml) - Specification of where all the prerequisite files are, of containers and of pipeline specific parameters.
* [config/resources.yaml](https://github.com/genomic-medicine-sweden/Twist_DNA_Solid/blob/develop/config/resources.yaml) - Specification of default resources used on the cluster and rules using non-standard values (i.e. extra cores or time)
* [slurm/config.yaml](https://github.com/genomic-medicine-sweden/Twist_DNA_Solid/blob/develop/slurm/config.yaml) - Slurm profile
