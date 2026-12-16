# Mulligan_Connor_FinalTerm

## Project Overview

This project analyzes gene expression data from 801 samples across five cancer 
types (BRCA, COAD, KIRC, LUAD, and PRAD). The data set contains 20,531 gene 
expression features. The analysis includes summary statistics, data 
visualization, principal component analysis (PCA), expression categorization, 
and k-nearest neighbors (k-NN) classification using raw and filtered features.
Two k-NN models were compared to see the effect of reducing the number of 
features from over 20,000 genes to just the 50 most variable genes would 
imrpove classification accuracy. 

## Software and Package Requirements 

This project requires R and Pandoc, which is included in RStudio. 
The packages ggplot2, caret, class, patchwork, rmarkdown, and knitr are 
required. These packages can be installed with this command: 
```r
install.packages(c("ggplot2", "caret", "class", "patchwork", "rmarkdown",
                                                             "knitr"))
```       

## File Organization
``` text
Mulligan_Connor_FinalTerm/
|---- analysis.Rmd
|---- analysis.html
|---- README.md
|---- Mulligan_Connor_FinalTerm.Rproj
|---- .gitignore
|---- data/
|   |---- data.csv (excluded from GitHub)
|   |---- labels.csv
|---- figures/
|   |---- top_two_variable_genes.pdf
|   |---- pca_cancer_types.pdf
|   |---- variable_gene_by_cancer.pdf
|   |---- knn_pca_comparison.pdf
|---- results/
    |---- cancer_sample_counts.csv
    |---- high_expression_samples.csv
    |---- expression_category_counts.csv
    |---- knn_raw_vs_filtered_metrics.csv
    |---- knn_raw_vs_filtered_confusion.csv
    |---- sessionInfo.txt
```
analysis.Rmd contains the code and written interpretations.
analysis.html contains the knitted report.
data/ contains the input datasets.

## Data Setup
The original dataset was provided as a part of the final project assignment 
in the TCGA-PANCAN-HiSeq-801x20531 folder. Due to the file size limit on GitHub,
the data.csv file is excluded from the respository and in the .gitignore.
To reproduce this analysis, download this repository, obtain the 
TCGA-PANCAN-HiSeq-801x20531 dataset that was provided for this final project, 
and copy data.csv into the data/ folder in this respository. The labels.csv
file is not too big of a file for GitHub and is included in data/. 

## Running the Analysis
Open Mulligan_Connor_FinalTerm.Rproj in RStudio. Ensure all required packages
are installed and the datasets are present in data/ folder. Open analysis.Rmd
and Knit to generate the analysis.html report. It can be run in a fresh R
session and generate the figures/ and results/ folders if they do not exist. 
The figures and results files will be generated when the document is knitted. 
For reproducibility, set.seed(42) was used when splitting the training and 
testing data before each k-NN classification. results/sessionInfo.txt provides
more information about the R version and packages used. 

## Acknowledgements
The dataset and assignment instructions were provided as part of the course 
final project. Course lectures and tutorials, particularly Tutorial 13, were 
referenced throughout this analysis.

Thank you to Neil and Professor Mishra for all of the teaching, encouragement, 
patience, and opportunities to grow in my computing skills this semester. I
really appreciate everything you have done for me and my learning. 

ChatGPT (OpenAI) was used to assist with writing and debugging R code, 
explaining some R functions, interpreting results, and preparing project 
documentation.
