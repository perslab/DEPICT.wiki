#### Gene prioritization results
In the gene prioritization results file there will be one row for each gene in the associated loci. Column descriptions:

| Column name   | Description|
| ------------- |:-------------:|
| Locus      | The rsID of the associated locus. Merged loci will be referred to by a list of rsIDs |
| Nr of genes in locus |   The number of genes within the associated locus.  |
| Chromosome and postion |  Chromosome and boundaries of the associated locus (HG19/GRCh37 genome build)    |
| Ensembl Gene ID |  [Ensembl](http://www.ensembl.org") database gene identifier    |
| Gene symbol |  Hugo gene symbol   |
| Nominal P value |  The nominal gene prioritization P value. This P value is not adjusted for number of genes in associated loci    |
| Gene closest to lead SNP | Indication whether gene is the closet gene to the best-associated SNP from the associated locus (Yes, 1; No, 0)    |
|Top cis eQTL SNP (Westra et al. Nature Genetics 2014)  |   SNPs that are eQTLs for the gene in whole blood ([Westra et al. Nature Genetics 2014](http://www.nature.com/ng/journal/v45/n10/full/ng.2756.html))   |
| False discovery rate |   The estimated false discovery rate of the gene  |

#### Gene set enrichment results
In the reconstituted gene set enrichment results file there will be one row for each gene set. Column descriptions:
| Column name   | Description|
| ------------- |:-------------:|
| Original gene set ID |   The rsID of the associated locus. Merged loci will be referred to by a list of rsIDs   |
| Original gene set description |    Description of of the predefined gene set  |
| Nominal <em>P</em> value |   Nominal enrichment <em>P</em>value of the reconsituted gene set (Null hypothesis: Genes in associated loci do not enriched for the reconsituted gene set)  |
| False discovery rate |   Estimated false discovery rate of the enrichment <em>P</em> value for the reconsituted gene set   |

#### Tissue enrichment results
In the tissue/cell type enrichment results file there will be one row for tissue or cell type annotation. Column descriptions:
| Column name   | Description|
| ------------- |:-------------:|
| MeSH term |   (Medical Subject Heading)[http://www.nlm.nih.gov/mesh/] term for the tissue or cell type annotation |
| MeSH first level term |  Description of the tissue or cell type annotation   |
| MeSH second level term |  More general description of the tissue or cell type annotation    |
| Nominal P value |  Nominal enrichment P value of tissue/cell type annotation (Null hypothesis: Genes in associated are not highly expressed in the given tissue or cell type)  |
| False discovery rate |   Estimated false discovery rate of the enrichment <em>P</em> value for the tissue or cell type   |