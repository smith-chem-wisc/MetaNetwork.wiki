# Data processing
## Load and run the sample files

Open and start MetaNetwork according to the instructions in the [README](https://github.com/smith-chem-wisc/MetaNetwork/blob/master/README.md). Then, upload the files from the [Vignette Data folder](https://github.com/smith-chem-wisc/MetaNetwork/tree/master/Vignette%20Data) to MetaNetwork containing data from a prostate cancer data set. We will be analyzing this data using WGCNA to identify molecular signatures that differentiate Aggressive Tumors from other tissue types. 

Enter "hsapiens" into the "Input species..." text box and click "Submit job." MetaNetwork will begin running, and you should see messages appearing in the R console. Click on the WGCNA Diagnostics tab. Once MetaNetwork is done running (it should take less than ten minutes), the plots will appear. 

# WGCNA Diagnostics
This tab contains many quality control plots. A brief explanation of each follows. Select each of these plots from the drop-down menu to view it. 

## Protein Dendrogram 
Shows how the proteins (each leaf of the dendrogram) are clustered according to the topological overlap. The colored bar indicates the module membership of each protein. 
![image](https://user-images.githubusercontent.com/64652734/114435630-fea54180-9b89-11eb-953b-0139abe0e2cd.png)


## Module Correlation Dendrogram 
Clustering of the module eigenproteins according to the correlation. Useful for identifying related modules. 
![image](https://user-images.githubusercontent.com/64652734/114435656-0664e600-9b8a-11eb-9fae-1932330f9ec8.png)
## Module Adjacency Heatmap, Module Correlation Heatmap
Heatmap of the inter-module correlation between eigenprotein, either using adjacency or correlation as the metric. Adjacency ranges from 0 to 1, with 1 being highly related and 0 being analogous to anti-correlated. The correlation heatmap uses Pearson correlation as the metric to assess module eigenprotein relationship. +1 indicates high correlatin and -1 indicates anti-correlation. 
![image](https://user-images.githubusercontent.com/64652734/114435693-1086e480-9b8a-11eb-98e2-e8cf0595beed.png)
![image](https://user-images.githubusercontent.com/64652734/114435715-18df1f80-9b8a-11eb-9d0d-d7d17500199a.png)

## Module Eigenprotein Heatmap
This is a plot of the module samples versus the module eigenprotein of each module, with the heatmap coloration corresponding to the z-score of the module eigenprotein value for a particular sample. 
![image](https://user-images.githubusercontent.com/64652734/114435751-2399b480-9b8a-11eb-935b-6d8578997c90.png)

## Scale Free Topology Plots
This is a key quality control plot. To estimate the power, ß, to be used in the adjacency calculation, each power from 1 to the user-defined maximum is input into a scale-free topology model. The R^2 of the model fit is plotted versus the power in the Scale Independence plot. 
The red line is the user-generated threshold of a "successful" model fit. Mean Connectivity plots the mean connectivity of the nodes in the network versus the proposed power. In a scale free topology network, this plot should look like the graph of an inverse power function. 

## TOM Plot
This plot is a useful indictaor of inter- versus intra-module interactions. The TOM Plot is a heatmap with dissimilarity topological overlap as the value controlling color. Light colors indicate high topological overlap, and dark colors indicate low topological overlap. The protein dendrograms along the x- and y-axis are the same dendrogram seen in the Protein Dendrogram plot. 
![image](https://user-images.githubusercontent.com/64652734/114435824-3d3afc00-9b8a-11eb-931c-ed239c4ac744.png)

## Sample clustering
Sample clustering based on the intensity values is useful for detecting outlier samples. In this dataset, we see no obvious outliers. 
![image](https://user-images.githubusercontent.com/64652734/114435928-5fcd1500-9b8a-11eb-8064-413361fcd53c.png)

# Module Eigenprotein Analysis
MetaNetwork plots the mean module eigenprotein for analysis in the Module Eigenprotein Analysis tab. Here, we can identify general trends in the module eigenprotein expression across sample conditions. Statistical analysis for analyzing differences in mean module eigenprotein expression will be a feature of a future update. MetaNetwork allows users to select a boxplot, violin plot, or density plot for assessing differences in module means. Using either the violin or density plot is useful for assessing distribution of module eigenproteins for many (usually >50) samples.  

Select the Boxplot option for MEbrown. We see that in the aggressive tumor condition, this module's eigenprotein appears to be much lower in the Aggressive Tumor and Indolent Tumor samples than in the Aggressive Normal or Indolent Normal samples. We can use the g:Profiler enrichment tab to identify the biological role of this module. 

![image](https://user-images.githubusercontent.com/64652734/114435873-517ef900-9b8a-11eb-9125-5558fd378f6b.png)

# g:Profiler Enrichment

This tab includes the g:Profiler-style functional annotation enrichment Manhattan plots. The y-axis contains the -log10 transformed adjusted p-value, while the y axis contains a variety of functional enrichment databases. Placing the cursor in the plot area will reveal a bar with controls. Clicking on a bubble will highlight specific ones, while hovering will reveal the information associated with it without selecting. Examine a few of the highly significant terms from each of the enrichment databases. 
![image](https://user-images.githubusercontent.com/64652734/114436170-a1f65680-9b8a-11eb-9b1d-9b070d220e7f.png)

# Data Analysis
The Data Analysis tab contains tabular results of the plots. The following content describes the contents of the available tabular data.

## g:Profiler Enrichment Results
Tabular format of g:Profiler Manhattan plots. Choose the brown module from the dropdown menu on the left, sort by ascending p_value by clicking on the arrows, then examine the term_name column. It appears that the brown module is highly enriched in terms related to the cytoskeleton and the extracellular space. 

## Module Membership Results
Select the brown module from the dropdown menu then examine the table. This page looks like the data submitted to MetaNetwork, with additional columns for kME, ModuleColors, Gene, and Protein. The kME is the correlation coefficient with the module eigenprotein. A protein with a high kME has a strong correlation with the module eigenprotein. Recall that the brown module eigenprotein has lower expression in the tumor samples than the normal samples. A protein with a high correlation to the brown module eigenprotein will behave like the brown module eigenprotein and have a similarly decreased expression in the same samples. 

## Prop. Variance Explained
This table shows the module and its corresponding proportion of the variance in the protein expression explained by the module eigenprotein. A higher proportion of variance explained indicates a better "fit" of the module eigenprotein. Notice that most of the modules range from 0.45 to 0.60, with one exception. At 0.09, grey has a considerably lower proporation of variance explained than the other modules. This is because the grey module is the "garbage collector" module. Proteins are placed in this module only if they cannot be clustered anywhere else based on their topological overlap. 

## Module eigenprotein values
This table contains the module eigenprotein value for each of the samples. It is useful for creating plots in other data visualization tools like Excel or R. 

# Download
Clicking on the download tab will load the a button called "Download MetaNetwork Results." This button allows the user to download all the plots and data generated during MetaNetwork's workflow. 

# Putting it all together
The brown module eigenprotein appears to be downregulated in both types of tumor tissues. Furthermore, it appears to be enriched in functional annotation terms related to the extracellular matrix and the cytoskeleton. This makes sense in the context of cancer, as cancer cells are both histologically easy to differentiate from healthy cells due to their morphological changes. 

MetaNetwork produces an overwhelming amount of output, and it is often difficult to parse this much information. We recommend the following protocol for analyzing MetaNetwork results: 
1) Check the WGCNA Diagnostics, specifically the Sample Clustering, Scale Free Topology and the Module Correlation Heatmap plots. Make sure that there are no sample outliers and that your data meets the scale-free topology criterion. Look at the Module Correlation Heatmap plots and try to identify groups of modules that seem to be highly correlated.  
2) Use the Module Eigenprotein Analysis tab to identify interesting differences in mean module eigenprotein values between samples. 
3) Use the g:Profiler enrichment tools (both the plot and the table) to identify the biological role of modules that appear interesting. 

We also recommend using appropriate statistics to identify significant differences in the mean module eigenproteins using the data downloaded from MetaNetwork. This can streamline the identification of important modules. For example, in the figure below, we identified the three modules from this data set that have statistically significant differences between conditions. 
![image](https://user-images.githubusercontent.com/64652734/114436600-23e67f80-9b8b-11eb-89bb-91e4cc61bf14.png)

We identify the biological role of each of these modules in MetaNetwork's accompanying paper. 
