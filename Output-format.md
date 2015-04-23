#### Gene prioritization file
In the gene prioritization results file there will be one row for each gene in the associated loci. Column descriptions:

| Column name   | Description|
| ------------- |:-------------:|
| Locus      | right-aligned |
| col 2 is      | centered      |
| zebra stripes | are neat      |

		Locus
			The rsID of the associated locus. Merged loci will be referred to by a list of rsIDs.
		Nr of genes in locus
			The number of genes within the associated locus.
		Chromosome and postion
			Chromosome and boundaries of the associated locus (HG19/GRCh37 genome build).
		Ensembl Gene ID
			http://www.ensembl.org">Ensembl database</a> gene identifier.
		Gene symbol
			Hugo gene symbol.
		Nominal P value
			The nominal gene prioritization P value. This P value is not adjusted for number of genes in associated loci.
		Gene closest to lead SNP
			Indication whether gene is the closet gene to the best-associated SNP from the associated locus (Yes, <span class="code">1</span>; No, <span class="code">0</span>).
		Gene bio-type
			Type of gene
		Top cis eQTL SNP (Westra et al. Nature Genetics 2014)
			SNPs that are eQTLs for the gene in whole blood (<a href="http://www.nature.com/ng/journal/v45/n10/full/ng.2756.html">Westra et al. Nature Genetics 2014</a>)
		False discovery rate
			The estimated false discovery rate of the gene

### In the <strong>reconstituted gene set enrichment results</strong> file there will be one row for each gene set. Column descriptions:
		Locus
			The rsID of the associated locus. Merged loci will be referred to by a list of rsIDs.
		Original gene set ID
			Identifier of the predefined gene set.
		Original gene set description
			Description of of the predefined gene set.
		Nominal <em>P</em> value
			Nominal enrichment <em>P</em>value of the reconsituted gene set (Null hypothesis: Genes in associated loci do not enriched for the reconsituted gene set).
		False discovery rate
			Estimated false discovery rate of the enrichment <em>P</em> value for the reconsituted gene set.

### In the tissue/cell type enrichment results file there will be one row for tissue or cell type annotation. Column descriptions:
		MeSH term
			<a href="http://www.nlm.nih.gov/mesh/">Medical Subject Heading </a>term for the tissue or cell type annotation.
		MeSH first level term
			Description of the tissue or cell type annotation.
		MeSH second level term
			More general description of the tissue or cell type annotation.
		Nominal <em>P</em> value
			Nominal enrichment <em>P</em>value of tissue/cell type annotation (Null hypothesis: Genes in associated are not highly expressed in the given tissue or cell type).
		False discovery rate
			Estimated false discovery rate of the enrichment <em>P</em> value for the tissue or cell type.
