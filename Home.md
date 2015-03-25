## Methodological details
* The are a couple of subtleties related to handling of nearest genes:
  
  * The DEPICT locus specifies the nearest genes.  Merged loci do contain as many nearest genes as SNPs that were merged.  Consequently the number of nearest gene can be different to overall number of (merged) loci.
  * Nearest genes are always listed in the locus file, but only included into the DEPICT analysis if there are no genes in the given associated loci.