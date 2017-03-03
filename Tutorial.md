Follow these steps to obtain the scores for the residue pairs and then the highest scored set can be used for DEER/EPR experiments on the protein of your interest.

## Extract all compatible pairs
<li> This script is a little heavy and may take long depending on the size of the dataset
<li> Generates a file named compatiblePairs.txt
<li> Requires the input file as input
```ipython <sourceCodePath>/generatePairs.py <path-to-input-file>```

## To do the rest of the analysis, use the wrapper script, run 
<li> Make sure you have the compatiblePairs.txt already generated and in the current folder
<li> Requires the input file as input
```source <sourceCodePath>/run <path-to-input-file>```

## Clean your directory 
<li> After running the program, you can clean your directory of temporary file using the following this script, but it may erase certain log files that you could want to look at later
```source <sourceCodePath>/clean```
