### Gene prioritization results
In the gene prioritization results file there is one row for each gene in the associated loci.

| Column name   | Description|
|:-------------:|:-------------:|
| Locus      | The rsID of the associated locus. Merged loci will be referred to by a list of rsIDs |
| Nr of genes in locus |   The number of genes within the associated locus  |
| Chromosome and position |  Chromosome and boundaries of the associated locus (HG19/GRCh37 genome build)    |
| Ensembl Gene ID |  [Ensembl database](http://www.ensembl.org) gene identifier    |
| Gene symbol |  [HGNC](http://www.genenames.org/) gene symbol   |
| Nominal P value |  The nominal gene prioritization P value    |
| Gene closest to lead SNP | Indication whether the gene is the gene nearest to the associated SNP    |
|Top cis eQTL SNP (Westra et al. Nature Genetics 2014)  |   SNPs that are eQTLs for the gene in whole blood ([Westra, Nature Genetics 2014](http://www.nature.com/ng/journal/v45/n10/full/ng.2756.html))   |
| False discovery rate |  The estimated false discovery rate for the gene  |

### Gene set enrichment results
In the reconstituted gene set enrichment results file there is one row for each gene set.

| Column name   | Description|
|:-------------:|:-------------:|
| Original gene set ID | Identifier of the predefined gene set     |
| Original gene set description |    Description of of the predefined gene set  |
| Nominal P value |   Nominal enrichment P value of the reconstituted gene set (null hypothesis: Genes in associated loci do not enrich for the reconstituted gene set)  |
| False discovery rate |   Estimated false discovery rate for the reconstituted gene set   |
|   Reconstituted gene set Z score gene ...   |  Top genes for the reconstituted gene set overlapping with associated loci.  The Z score denotes the strength of association between the given gene and the reconstituted gene set |

### Tissue enrichment results
In the tissue/cell type enrichment results file there is one row for tissue or cell type annotation.

| Column name   | Description|
|:-------------:|:-------------:|
| MeSH term |   (Medical Subject Heading)[http://www.nlm.nih.gov/mesh/] term for the tissue or cell type annotation |
| Name | Name of the tissue or cell type | 
| MeSH first level term |  Description of the tissue or cell type annotation   |
| MeSH second level term |  More general description of the tissue or cell type annotation    |
| Nominal P value |  Nominal enrichment P value of tissue/cell type annotation (null hypothesis: Genes in associated are not highly expressed in the given tissue or cell type)  |
| False discovery rate |   Estimated false discovery rate for the tissue or cell type   |
|   Tissue-specific expression Z score gene ...   |  Genes highly expressed in tissue/cell type and overlapping with associated loci.  The Z score denotes the level of tissue specific expression |