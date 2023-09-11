Previously, our pipeline collapsed barcodes with similar sequences using starcode for each sample separately. This led to issues where the same barcode could be collapsed differently in different samples, appearing as distinct barcodes and affecting the interpretation of barcode overlap.

We have since updated Step Two to enable collapsing barcodes across all of the samples being compared, resulting in more accurate results for measuring barcode overlap. This is done with a conversion step in R which enables the output of Step One of our DNA barcode-seq pipeline to be plugged into Step Three of our 10X barcode-seq pipeline.

Download and compile starcode and upload the software to your PMACs account as described above. If not already, enter an interactive node on PMACS and start your Python virtual environment as described above. Add starcode to your PATH. The example command below includes the path to a user's installation of starcode after the ":". Replace it with the path to your installation of starcode.

```
$ PATH=$PATH:/home/username/code/starcode/
```

The following steps can be run locally if desired, what is covered here is running it on PMACS. Navigate to your experimentDirectory as shown below. Move the folders within the allSampleBarcodeCollapsingSteps directory into a new directory named SubmissionScripts in your experimentDirectory.

```
$ cd /project/arjunrajlab/projectDirectory/experimentDirectory/
$ mkdir SubmissionScripts
```

In your experimentDirectory, make a new directory called Analysis. Navigate to Analysis as shown below. In Analysis, make a new directory called stepTwo and stepThree. The downstream steps will expect both directories to be present before being able to run.

```
$ cd /project/arjunrajlab/projectDirectory/experimentDirectory/
$ mkdir Analysis
$ cd Analysis
$ mkdir stepTwo
$ mkdir stepThree
```

This script was designed to run in R version 3.6.3. You will need the following packages for this script: stringdist (0.9.6.3), gridExtra (2.3), tidyverse (2.0.0), spgs (1.0-3). The full session info is available in the file R_3.6.3_sessionInfo.txt in the allSampleBarcodeCollapsingSteps directory for troubleshooting. Some may already be installed on PMACS. To check, load an interactive R session and run the following code for each package.

```
$ module load R/3.6.3
$ R
$ library(“packageName”)
```

If loading any of the packages fails, install the package but running the following code.

```
$ install.packages(“packageName”)
```

If you need to install a specific version of a package, you can run the following code using the remotes package.

```
$ install.packages("remotes")
$ require(remotes)
$ install_version("packageName", version = "versionNum")
```

You will only need to check the installed packages once. If you have already done so, you can load R version 3.6.3 and directly move into the conversion step by navigating to where you put the gDNA_BCSeq_PipelineConversion.R script as below. Before you run the script, open it and make sure you update the homeDirectory and outputDirectory variables for your own file paths.

```
$ module load R/3.6.3
$ cd /project/arjunrajlab/projectDirectory/experimentDirectory/SubmissionScripts/stepTwo
$ bsub -n 16 -M 250000 -R "span[hosts=1] rusage [mem=250000]" -o ./output.o -e ./output.e Rscript gDNA_BCSeq_PipelineConversion.R
```

![](https://github.com/arjunrajlaboratory/timemachine/blob/master/imagesForWiki/stepTwoSampleOutput.png)

If run correctly, in /project/arjunrajlab/projectDirectory/experimentDirectory/Analysis/stepTwo/ you should have the following files. There is a pdf showing the distribution of Levenshtein distances between 3 random samplings of 1000 barcodes from your samples. The next step will collapse barcodes with a maximum Levenshtein distance of 8, so the bump you may see near 0 should disappear after running starcode. 

Additionally, Step Three will run starcode on different lengths of the 150bp barcodes: 30bp, 40bp, and 50bp. Choosing what length to use for downstream analysis will involve running your own version of the code after running starcode to make the Levenshtein distance distributions to ensure you are sufficiently collapsing similar barcodes but not over collapsing distinct barcodes (i.e., choose the longest barcode length you can where the bump near 0 disappears).  

Step Three was designed to run in Python version 2.7.9. You will need the following packages for this script: subprocess (3.5.3), numpy (1.15.2), and pandas (0.23.4). Some may already be installed on PMACS. To check, run the following code and check the list of installed packages.

```
$ module load python/2.7.9
$ pip list
```

If you need to install a package you are missing, you can run the following code and specify the package name and version number.

```
$ pip install packageName==versionNum
```

You will only need to check the installed packages once. If you have already done so, you can load Python version 2.7.9 and navigate to where you put the stepThree.sh script and run it as below. Before you run the script, open it and make sure you update the inputDirectory, outputDirectory, and PATH variables for your own file paths.

```
$ module load python/2.7.9
$ cd /project/arjunrajlab/projectDirectory/experimentDirectory/SubmissionScripts/stepThree
$ bsub -n 16 -M 300000 -R "span[hosts=1] rusage [mem=300000]" -o ./output.o < stepThree.sh
```

![](https://github.com/arjunrajlaboratory/timemachine/blob/master/imagesForWiki/stepThreeSampleOutput.png)

If run correctly, in /project/arjunrajlab/projectDirectory/experimentDirectory/Analysis/stepThree/ you should have the following files. The file named stepThreeStarcodeShavedReads.txt has the collapsed barcodes for each barcode length as well as the original barcodes and is usually what we input into R for downstream analyses.