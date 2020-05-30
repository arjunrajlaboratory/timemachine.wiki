This repository contains scripts for counting Rewind (aka time machine) barcodes and designing RNA FISH probes targeting the barcodes. The expected input are fastq files (single-end reads). The output from step one is a table containing the barcodes identified in the fastq files and their counts as well as some record keeping files. Step two combines barcodes with similar sequences and sums together their counts. Finally, step three designs RNA FISH probes targeting the most abundant barcodes for use in Rewind. 

# Create basic organization structure.

We typically run step one on the PMACS HPC to parallelize barcode detection/counting for multiple samples. To upload your data to PMACS you can use the rsync terminal command or an FTP program such as Cyberduck or Filezilla (see file transfer instructions [here](https://hpcwiki.pmacs.upenn.edu/wiki/index.php/HPC:Login) for examples). 

Whether running locally or on PMACS, this pipeline assumes a specific organization structure (based on RajLabSeqTools), diagrammed below. In addition, for members of the Raj lab, note the following: 1) projects go into the arjunrajlab folder, 2) every project has its own repo folder, 3) projects may contain multiple experiments, 4) every sequencing run should be listed as its own experiment. These steps will prevent accidental overwriting of data.

Log into PMACS and create the basic organization structure for your project.

```
# Log into PMACS with your username and password. Enter an interactive node.
$ ssh USERNAME@consign.pmacs.upenn.edu. 
$ bsub -Is bash. 

# You will begin in /home/USERNAME. Navigate to /project/arjunrajlab/.  
$ cd ../../project/arjunrajlab/. 

# Create the basic organization structure for your project.  
$ mkdir PROJECT/. 
$ mkdir PROJECT/repo. 
$ mkdir PROJECT/repo/SubmissionScripts.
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

# Step One
Step one can be run using python 2.7 (not tested using python 3). In addition, it requires the following python packages: 
* Biopython (https://biopython.org/)
* regex (not the standard python 2 regex, https://pypi.org/project/regex/ or https://anaconda.org/conda-forge/regex)
* numpy (https://numpy.org/)

Step two requires installation of Starcode (https://github.com/gui11aume/starcode).

***
