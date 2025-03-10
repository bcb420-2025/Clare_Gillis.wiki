# g:Profiler

### 1 g:Profiler in general

Reads in a list of genes in a file and performs a gene-set enrichment analysis using a hypergeometric test.

Note: you can limit the number of terms returned from GO (this is helpful for just getting the most important terms and reducing computation). Called **highlighting driver terms**

You can select which databases to search against (ex. specific sections of GO, Reactome, etc)

Results are given with Term Name, Term ID, PADJ, -log10(Padj) and colour coded columns noting whether each gene in the set is present in the term. There is a separate table for each database. 

Save results in the GEM (generic enrichment map) format. This contains:
* Name of each gene-set
* Description of each gene-set
* Significance of the overlap (pvalue)
* Significance of the overlap (adjusted pvalue/qvalue)
* Phenotype
* Genes included in each gene-set

You can also download results with original datasources included

**Make sure to note which version of g:Profiler you're using because the datasets and Ensembl change over time**

### 2 g:Profiler in R