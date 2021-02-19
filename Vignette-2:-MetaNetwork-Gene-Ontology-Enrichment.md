## Uncovering the biological role of modules

_Previous vignette summary_ We ran the WGCNA workflow in MetaNetwork and identified that the expression of the magenta module eigenprotein is significantly decreased in the aggressive tumor samples when compared to non-adjacent, healthy tissue. We also ran the GO Enrichment workflow. We will be using the AllezEnrichment.xlsx file for this vignette. 

To identify the biological role of modules, gene ontology enrichment analysis can be applied. We will look at the top 10 GO terms and identify the biological role of the magenta module. 

Open the AllezEnrichment.xlsx workbook and find the sheet labelled "magenta." The GO terms for the magenta module are found in this sheet. Highlight the contents of the whole sheet by holding ctrl + a and apply a filter to this sheet by going to Home > Sort&Filter > Filter. Sort by descending z.score. Examine the first 10 rows of GO terms in the second column. Immediately, we see terms for keratin filaments and biological structures that require keratin filaments, such as hemidesmosomes and intermediate filaments. 

Next, we can individually look at the top 10 GO terms for each of the GO term domains: molecular function (MF), cellular component (CC), and biological process (BP). Looking at the enriched terms from these three components will give us a better idea of the subcellular localization and biological role of the proteins in the magenta module. Filter the Ontology column so that only the CC terms are showing. The top 10 most enriched terms again are cytoskeleton related terms. Filter again so that BP terms are the only terms showing. Biological process terms can give us an idea of what biology the proteins in the magenta module are doing. Here, we see the top 10 most enriched proteins are related to epidermis development, keratinization, muscle contraction, and hemidesmosome assembly. Finally, we filter so that MF terms are showing. These are generally the least informative terms because they describe what the gene does functionally, so terms like co-enzyme binding, ion binding, heat shock protein binding, etc. are all very common attributes of the proteome. Indeed, only three MF terms are in the top 50 most enriched GO terms. 

Taking all this information together, we can form an initial idea of what proteins might by inside the magenta module. Based on the GO terms, we would expect to see keratin and other structural proteins that make up intermediate filaments. 

Open up the ResultsWGCNA.xlsx sheet and look at the sheet labelled "magenta." We can again apply a filter, this time sorting by protein name, and start looking for the keratin proteins. We find 6 keratin proteins in this module, keratin-1, -5, -7, -10, -14, and -17. While the biological role significance of this finding is outside the scope of this tutorial, there is an extended discussion about keratin protein expression in prostate cancer in the paper describing MetaNetwork. 


