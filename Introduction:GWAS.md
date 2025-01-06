# Genome Wide Association Studies

## A brief Introduction
Genome-wide association studies (GWAS) seek to uncover links between genetic variations and observable traits (phenotypes) by comparing allele frequencies across individuals with similar ancestral backgrounds but different traits. The main steps in a typical GWAS include genotyping, imputing missing genetic data, performing quality control checks, correcting for population structure, estimating heritability, conducting association analyses, annotating significant findings, and presenting and interpreting the results.

## Quality Control in GWAS
Quality control is a crucial step in genome-wide association studies (GWAS) to ensure the accuracy and validity of findings. It involves addressing data issues such as missing genotypes, low-quality variants, and population outliers while applying stringent filters based on key metrics. For example, minor allele frequency (MAF) thresholds are used to exclude rare variants that may lack statistical power, while Hardy-Weinberg equilibrium (HWE) testing ensures that genotype frequencies align with expectations in the control population, highlighting potential genotyping errors. Additionally, linkage disequilibrium (LD) is considered to prevent redundancy from highly correlated variants. These quality control measures help minimize false-positive and false-negative results, ensuring that subsequent analyses are performed on reliable and biologically meaningful data. This rigor is essential for uncovering true genetic associations and understanding the genetic architecture of complex traits.

### Filtering by marker call rate
To filter the data on the basis of marker call rate, run the following command using plink/plink2:

``` plink2 --bfile input_file --geno 0.02 --out output_file --cow --make-bed```


### Filtering by sample call rate

```plink2 --bfile input_file --geno 0.02 --out output_file --cow --make-bed```

### Filtering on the basis of MAF

```plink2 --bfile input_file --maf 0.05 --out output_file --cow --make-bed```

### FIltering on the basis of HWE

```plink2 --bfile input_file --hwe 1e-6 --out output_file --cow --make-bed```

### Filtering by LD

```
plink2 --bfile input_file --indep-pairwise 1500 150 0.7 --cow --out output_file_ld --make-bed

##For generating LD report of pruned SNPs
plink --bfile input_file --ld-snp-list pruned_ld_list --r2 --cow --out ld_report

## Extracting the LD pruned SNPs
plink2 --bfile input_file --extract output_file_ld.prune.in --out ld_pruned_snps --cow --make-bed

```

# Links to the example headings above

Link to the sample section: [Link Text](#sample-section).

Link to the helpful section: [Link Text](#thisll--be-a-helpful-section-about-the-greek-letter-Θ).

Link to the first non-unique section: [Link Text](#this-heading-is-not-unique-in-the-file).

Link to the second non-unique section: [Link Text](#this-heading-is-not-unique-in-the-file-1).