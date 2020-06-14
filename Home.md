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
Step one uses python 2.7 (not tested using python 3) and requires the following python packages: 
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
If using our original Rewind vector and primers for library prep, then your sequencing templates will all contain the same sequence of DNA used for PCR priming. Unfortunately, on Illumina instruments, if all sequencing templates contain the same nucleotides at the same positions, this can create errors during sequencing or fail the run entirely. To mitigate this issue, each primer contains a different number of extra bases to stagger the primer region during sequencing (see [timeMachineVectorPrimers.csv](https://github.com/arjunrajlaboratory/timemachine/blob/master/timeMachineVectorPrimers.csv))

Based on which primers were used, we recommend specifying the number of "stagger" bases expected for each sample in a stagger file (see *** for an example). Otherwise, the default is to assume 0 stagger bases which may lead to reads containing true barcodes being filtered out and not counted in step 1. Upload your staggerfile into your EXPERIMENT directory (e.g. /project/arjunrajlab/PROJECT/repo/EXPERIMENT/)

## Run allExtractBarcodes.py
If not already activated, load a virtual environment for Python.
```
# Load virtual environment for Python 2.
$ bsub -Is bash
$ virtualenv $HOME/my-python-2.7.9 --system-site-packages
$ source $HOME/my-python-2.7.9/bin/activate
```

Run allExtractBarcodes.py. This will extract barcodes from the FASTQ files resulting in several tables with the extracted barcodes and counts for either reads or UMIs. Note the following command line options:

"-r", "--includeReads": If specified, output additional tables with barcodes and only read counts or UMI counts. Otherwise outputs only one table with both counts. Ben recommends including this flag. 

"--check_vector": Option to check vector sequence before or on both sides of the barcode sequence. Default = "both". Choices = ["both", "before"]. IMPORTANT! If your sequencing run had ≥ 150 cycles, you probably want to specify "both". Otherwise, if your sequencing run had <150 cycles, you want to specify "before" and a length parameter below.   

"-l", "--length": If --check_vector before is specified, input the number of barcode bases you expect your reads to cover. This can be calculated as: Number of cycles - 28 - maximum stagger length. Ben typically subtracts a few extra bases to trim the last few base calls which may be of lower quality. For a 75 cycle read, Ben specifies a length of 40.

"-Q", "--minPhred": Reads with 5 or more bases below this phred score in the primer binding site will not be count. Default = "14".

"-e", "--excludedReads": If specified, output txt.gz files containing reads excluded from the UMI and count files.

Command for running allExtractBarcodes.py on example data. 
```
$ python <path to allExtractBarcodes.py> exampleData/ --staggerFile TM5staggerList.csv -r --check_vector both -e
```


You can check the .stdout file for the number of sequences reads with and without a detected barcode. If barcodes were not detected in a large number of reads, consider adjusting the parameters above. Also, consider manually checking the most abundant barcodes sequences (highest counts) for alignment to the [LentiEFS_GFP_M20_A2 vector](https://github.com/arjunrajlaboratory/timemachine/blob/master/lentiefs_gfp_m20_0mismatch_a2.fasta) in case there was an error in cloning/sequencing.
# Step Two
## Set up
To reduce the number of spurious barcodes we recommend collapsing barcodes with highly similar sequences using the software Starcode (PMID: ,https://github.com/gui11aume/starcode).

Empirically, 

Download and compile [Starcode](https://github.com/gui11aume/starcode) then upload the software to your PMACS account. 

If not already, enter an interactive node on PMACS and start your python virtual environment as described above. 

Add Starcode to your PATH. The example command below includes the path to Ben's installation of starcode after the ":". Replace it with the path to your installation of starcode. 
```
$ PATH=$PATH:/home/bemert/code/starcode/
```

Run allSubmitStarcode.py. This will ***. Note the following command line options:

"-d", "--distance": Specify the edit distance for collapsing barcode sequences. Default = 8.

"--check_vector": Option to check vector sequence before or on both sides of the barcode sequence. Default = "both". Choices = ["both", "before"]. IMPORTANT! If your sequencing run had ≥ 150 cycles, you probably want to specify "both". Otherwise, if your sequencing run had <150 cycles, you want to specify "before" and a length parameter below.

"-c", "--countType": Specify whether to collapse the barcode read counts table or the barcode UMI counts table. Default = "Reads". Choices = ["Reads", "UMIs"].

"-r", "--clusterRatio": Starcode will only collapse similar barcodes if the ratio of their counts is greater than this specified value. The default is 5 

Command for running allSubmitStarcode.py on example data. 
```
$ python barcodeAnalysisScripts/stepTwoRunStarcode/allSubmitStarcode.py exampleData/ -d 8 --check_vector both -c UMIs
```