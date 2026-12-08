# Bulk RNA-seq Data Analysis in Bioconductor

Prerequisite: familiarity with R. No Bioconductor experience needed.

## Planned outline (edit to match the final programme)

1. Importing and annotating quantified data
2. Exploratory analysis and quality control
3. Differential expression analysis
4. Gene set enrichment analysis
5. Tidyomics syntax throughout
6. Genomic ranges and annotation packages

## Setup

```r
if (!requireNamespace("BiocManager", quietly = TRUE)) install.packages("BiocManager")
BiocManager::install(c("SummarizedExperiment", "GenomicRanges"))
# TODO: add the final package list
```

Add your slides, Quarto/R Markdown files and data in this folder.
