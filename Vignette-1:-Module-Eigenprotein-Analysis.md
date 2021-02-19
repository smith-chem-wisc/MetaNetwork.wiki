# Data processing
## Load and run the sample files
1. Start MetaNetwork and load ProstateCancerDataUpload.csv, ProstateCancerGroups.csv, and the human uniprot database from the vignette folder. Press the submit button and wait for the workload to finish. 
2. After the WGCNA workflow has finished, click on the "Step 2: GO Enrichment Analysis" tab and load the ResultsWGCNA.xlsx file. Select H. sapiens from the organism drop-down menu, and then click the submit button. 

# Eigenprotein analysis
When analyzing results from MetaNetwork, it helps to first look at the module eigenproteins to identify patterns of up- or downregulated modules across experimental groups or biological replicates. MetaNetwork produces three plots that are useful for this task. 

## 1. EigenproteinsBySample
Navigate to Results>EigenproteinsBySample. In this folder, there is a pdf file containing a plot of the module eigenproteins for each sample. This is useful in identifying modules that are dysregulated in one experimental condition, and well-regulated in another. For example, opening the MEmagenta.pdf file that is produced using the data from the vignette folder, we see that in the healthy tissues, the module eigenprotein is a fairly consistent, positive value, whereas the tumor tissues have a module eigenprotein that is anything but consistent. We can conclude that the decrease in magenta module expression is important in cancer. Approaching the results in this way can help identify important modules that may not show statistically significant increases or decreases in the mean module eigenprotein. 

## 2. Comparing mean module eigenproteins
We can plot the mean module eigenproteins and compare the mean module eigenproteins by using the data in the EigenproteinsWide.csv or Eigenproteins_by_sample.csv file. Both of these files contain the same data, but formatted slightly differently. The rows of the EigenproteinsWide.csv file are the samples, and the columns contain the module eigenprotein for each sample, a file format that is useful for plotting using Excel. The Eigenproteins_by_sample.csv file contains the same data in a "[tidy](https://cran.r-project.org/web/packages/tidyr/vignettes/tidy-data.html)" format, most commonly used with R-based plotting libraries, such as ggplot2. 

Plotting the mean module eigenproteins and applying significance tests (a detailed discussion of significance testing used can be found in the paper describing MetaNetwork) shows several modules with statistically significant differences in the mean module eigenproteins. Of these modules, the magenta module shows a significant decrease in the module eigenprotein between the tumor and non-adjacent tissue from the prostates diagnosed with aggressive cancer. 

Module eigenprotein analysis can identify changes in pathway regulation. Vignette 2 will demonstrate how to determine what biological pathway is represented by a module using gene ontology enrichment analysis. 
