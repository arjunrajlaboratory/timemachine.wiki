This repository contains scripts for counting Rewind (aka time machine) barcodes and designing RNA FISH probes targeting these barcodes. The input for this pipeline are fastq files (single-end reads). The output from step one is a table containing the barcodes identified in the fastq files and their counts (as well as some record keeping files). Step two then combines barcodes with similar sequences and sums together their counts. Finally, step three designs RNA FISH probes targeting the most abundant barcodes for use in Rewind. 

# Create organization structure.

This pipeline assumes a specific organization structure (based on RajLabSeqTools), diagrammed below. In addition, for members of the Raj lab running this pipeline on PMACS, note the following: 1) projects go into the arjunrajlab folder, 2) every project has its own repo folder, 3) projects may contain multiple experiments, 4) every sequencing run should be listed as its own experiment. These steps will prevent accidental overwriting of data.

[[https://github.com/arjunrajlaboratory/timemachine/blob/master/imagesForWiki/pmacs_organization.jpg]]

The blue rectangles represent directories that you need to create. The red rectangles are directories created by running this pipeline.  

For members of the Rajlab, log into PMACS and create the basic organization structure for your project.

```
# Log into PMACS with your username and password. Enter an interactive node.
$ ssh USERNAME@consign.pmacs.upenn.edu. 
$ bsub -Is bash. 

# You will begin in /home/USERNAME. Navigate to /project/arjunrajlab/.  
$ cd /project/arjunrajlab/. 

# Create the basic organization structure for your project.  
$ mkdir PROJECT/. 
$ mkdir PROJECT/repo. 
$ mkdir PROJECT/repo/SubmissionScripts.
$ mkdir PROJECT/repo/Experiment name/raw.
```
# Step Zero
When downloading your sequencing data from BaseSpace, you may find that the fastq files from separate lanes of the same demultiplexed sample are located in separate directories. i.e.
Basespace generated this:

[[https://github.com/arjunrajlaboratory/timemachine/blob/master/imagesForWiki/basespace_default_organization.jpg]]

However, this pipeline expects a file structure that looks like this:  

[[https://github.com/arjunrajlaboratory/timemachine/blob/master/imagesForWiki/fastq_organization.jpg]]

To reorganize your fastq files, run the script reorganizeBaseSpaceOutput.py. This can be run locally or on PMACS, and requires the Using the example data, this would look something like the following: 
```
# -n, --names: Option to specify one or more sample names. If specified, will use this name to find directories containing FASTQ files from each lane and move these files to new directory 'name'.

$ python stepZeroReorganizeBasespaceFiles/reorganizeBaseSpaceOutput.py PATH_TO_TIME_MACHINE_DIRECTORY/example_data/*** 
```
Now copy all sample directories into PROJECT/repo/Experiment name/raw/ as diagrammed above.
 
# Step One
## Set up
Step uses python 2.7 (not tested using python 3) and requires the following python packages: 
* Biopython (https://biopython.org/)
* regex (not the standard python 2 regex, https://pypi.org/project/regex/ or https://anaconda.org/conda-forge/regex)
* numpy (https://numpy.org/)

On PMACS, you may use a python virtual environment (https://hpcwiki.pmacs.upenn.edu/index.php/HPC:Python) or conda (https://docs.conda.io/en/latest/miniconda.html) to install these python packages. To create a python virtual environment and add the python executable to your PATH, run the following:
```
# If not already, enter interactive node
$ bsub -Is bash
# You can load any version of python 2.7 available on PMACS. Below loads version 2.7.9. To see available modules type module avail 
$ module load python/2.7.9
$ virtualenv $HOME/my-python-2.7.9 --system-site-packages #This will create a directory called my-python-2.7.9 in your home directory. 
$ source $HOME/my-python-2.7.9/bin/activate
```
You can now install python packages using pip. 
```
$ pip install regex #needed for stepOne
$ pip install pandas #needed for stepThree
$ pip install python-Levenshtein  #needed for stepThree

#If running on PMACS, biopython and numpy should already be installed. Otherwise,
$ pip install numpy
$ pip install biopython
```
## Create the stagger file
If using our original Rewind vector and primers for library prep, then your sequencing templates will all contain the same sequence of DNA used for PCR priming. Unfortunately, on Illumina instruments, if all sequencing templates contain the same nucleotides at the same positions, this can create errors during sequencing or fail the run entirely. To mitigate this issue, each primer contains a different number of extra bases to stagger the primer region during sequencing (see ***)




At the beginning of each sequencing read is the portion of the Rewind vector used for priming during library preparation. Since 
The separate primers used for barcode library preparation include a variable number of extra bases that stagger the reads during sequencing
## Run allExtractBarcodes.py

# Step Two
Step two requires installation of Starcode (https://github.com/gui11aume/starcode).


