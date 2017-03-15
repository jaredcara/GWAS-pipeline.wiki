***Welcome to the GWAS-pipeline wiki!*** 

**Input:** 
* PLINK .bed, .bim, .fam format files (examples in /home/wheelerlab2/comp383/plink_test_data/) 

**Output:**  
1. Quality control plots/reports  
2. Filtered PLINK .bed, .bim, .fam format files ready for GWAS   
3. Filtered .vcf files ready for imputation  

**Goal:** 
* Build a quality control pipeline that prepares genome-wide genotype data for downstream GWAS and other applications 
* Document the process with step-by-step instructions 

**Useful Background** 
* Read the papers in this GitHub repo: https://github.com/WheelerLab/GWAS_QC/tree/master/review_articles 
* Angela Andaleon’s steps: https://github.com/aandaleon/px_yri_chol 
   * These steps are hardcoded for a particular dataset, we want to generalize and automate (as much as possible) 

**Pipeline Outline** 
* Most steps can be run in PLINK and results plotted with Python modules like matplotlib. We have previously used R in my lab to make plots, I would like you to use Python instead. 
* Build a Python script with system calls to other tools to run the pipeline. 
* Consider using a jupyter notebook to make testing plotting functions easier 
1. [Sex check](https://www.cog-genomics.org/plink2/basic_stats#check_sex)  
1. SNP call rate: plot histogram & filter 
1. Person call rate: plot histogram & filter 
1. Calculate Hardy-Weinberg statistics & filter SNPs 
1. LD prune for relationship check & heterozygosity calculation 
6. Relationship check: plot IBD stats & filter relateds (See table [here] (https://github.com/WheelerLab/GWAS_QC/blob/master/example_pipelines/QC%20Analysis%20-%20Cox%20Lab%20Projects.pdf) for IBD info) 
7. Heterozygosity check: plot & filter outliers 
8. Principal component analysis (PCA) to determine genetic ancestry  
   * check genome build (NCBI36/hg18 or GRCh37/hg19 or newer?) 
   * automate the merge with HapMap3 genotypes (/home/wheelerlab2/Data/HAPMAP3_hg1*/) 
   * run smartpca to get principal components (see documentation in /home/wheelerlab2/EIG-6.1.4/EIGENSTRAT/README) 
   * plot and choose threshold for filtering people (probably can’t automate) 
   * rerun smartpca with filtered set (no HapMap3) 
9. Plate effects analysis (if data is available) 
10. Prepare for imputation  
   * make QC’d .bed, .bim, .fam files  
   * use [HRC or 1000G Imputation prep tool] (http://www.well.ox.ac.uk/~wrayner/tools/#Checking)
      * Checks: strand, alleles, position, Ref/Alt assignments and frequency differences. In addition to the reference file v4 and above require the plink .bim and (from the plink --freq command) .frq files.
      * Produces: set of plink commands to update or remove SNPs (see below and changes to V4.2.2) based on the checks
      * Removes: A/T & G/C SNPs if MAF > 0.4, SNPs with differing alleles, SNPs with > 0.2 allele frequency difference (can be removed/changed in V4.2.2) 
as well as a file (FreqPlot) of cohort allele frequency vs reference panel allele frequency
   * make .vcf.gz files for upload to Michigan Imputation Server 

**Focus**  
Alexa: PLINK, filtering  
Jared:  PLINK  
Andrew:  argparse, file handling  
Rishi:  plotting  
  
Week | Alexa (plink/PCA) | Jared (plink) | Andrew (wrapper) | Rishi (matplotlib)
--------|--------|--------|--------|--------
March 6 | Spring Break | Spring Break | Spring Break | Spring Break
March 13 (Initial Group Presentation Mar 15) | Continue research on background information, add to Powerpoint | Gather information, add to powerpoint | Create powerpoint, research background information | Add to powerpoint, research
March 20 (Repo Check #2 Mar 22) | Begin doing research on PCA and implementing code | Begin doing research on PLINK and implementing code | Plan out a way to create a code wrapper by learning the file types and argparse | Begin doing research on how to plot using python
March 27 (Group Presentation Mar 29) | Have test code ready to present on for one task | Have test code ready to present on for one task | Have test code ready to present on for one task | Have test code ready to present on for one task
April 3 (Repo Check #3 Apr 5) | Begin testing code with others | Begin testing code with others | Begin testing code with others | Begin testing code with others
April 10 (Group Presentation Apr 12) | Finish up code | Finish up code | Finish up code | Finish up code
April 17 | Implement code with others and troubleshoot | Implement code with others and troubleshoot | Implement code with others and troubleshoot | Implement code with others and troubleshoot
April 24 (Repo Check #4 Apr 26) | Finishing touches and ensure everything works properly | Finishing touches and ensure everything works properly | Finishing touches and ensure everything works properly | Finishing touches and ensure everything works properly
May 5 | Final Presentations | Final Presentations | Final Presentations | Final Presentations

genotypes.bed (binary ﬁle - can’t be viewed by a text editor, genotype information)  
genotypes.fam (plain text, ﬁrst six columns of a .ped ﬁle)  
genotypes.bim (plain text, extended MAP ﬁle: two extra cols = allele names)  

**BIM files**
The fields in a MAP file are:  
*Chromosome  
*Marker ID  
*Genetic distance  
*Physical position  
*Allele 1  
*Allele 2  

**FAM files**  
The fields in a FAM file are:    
*Family ID  
*Sample ID  
*Paternal ID  
*Maternal ID  
*Sex (1=male; 2=female; other=unknown)  
*Affection (0=unknown; 1=unaffected; 2=affected)  
