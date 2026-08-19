
# WGBS_genomask

`WGBS_genomask` : a python package that reduces technical artifacts driven by personal genetic  variation in **Whole Genome Bisulfite Sequencing** (WGBS).
## why 'genomask'?

* DNA methylation is often measured via bisulfite treatment: unmethylated cytosines become bisulfite-converted (C>T), whereas 5'-methylcytosine sites remain 'C'.
- personal genetic variation complicates these measurements:
	- a loss-of-cytosine C>T polymorphism may be misinterpreted as an unmethylated-C>T.
	- other SNPs and indels can change local alignment or destroy/create cytosines.
	- methylation state is strongly dependent on local sequence context: CpG-methylation is pervasive whereas CpH- is rare and deposited by separate mechanisms, resulting in unknown impacts of CG>CH or CH>CG changes.

left unaddressed, donor-specific genetic variation thus creates downstream artifacts in methylation analyses. 

## pipeline

* **inputs:**
	* genotypes (.vcf, .bcf)
	* DNAm data (.allc as frontline, .h5ad, BSSeq-compatible .h5)
	* additional exclusion regions (optional .bed; e.g., ENCODE exclude list, RepeatMasker)
* **key parameters:**
	* variant classes to exclude (loss-of-C, C>T, CH<-->CG, indels)
	* sample name
* **outputs:**
	* .bed of suggested sites to exclude (step 2)
	* DNAm, geno-masked (same as format in)



```mermaid
%%{init: {'theme':'base','fontFamily':'Helvetica, Arial, sans-serif','themeVariables':{''fontSize':'14px'}}}%%
flowchart LR
    vcf["donor variants<br/>(.vcf / .bcf)"] --> s1["(1) normalize"]
    s1 --> s2["(2) build exclude list"]
    s2 --> s3["(3) apply mask"]
    wgbs["WGBS input<br/>(.allc.gz, .h5ad, MCmat)"] --> s3
    exclude["custom exclude list<br/>(.bed)"] -.-> s3
    s3 --> out["masked WGBS<br/>(same format)"]

    classDef input fill:#c4dadd,stroke:#627f98,color:#293837
    classDef build fill:#ece3d5,stroke:#d9ba8d,color:#293837
    classDef apply fill:#d5dfdd,stroke:#637372,color:#293837
    classDef output fill:#f4fbf4,stroke:#637372,color:#293837
    classDef neutral fill:#f7f6f3,stroke:#9aa3a1,color:#293837
    class vcf,wgbs input
    class s1,s2 build
    class s3 apply
    class out output
    class exclude neutral
```


detailed documentation in the [user guide](documentation/user_guide.md), including masking rules and detailed workflow

## quick start

clone the repository and create the conda environment:

```bash
# clone & create via conda 
git clone https://github.com/chooliu/WGBS_genomask.git
cd WGBS_genomask
conda env create -f envs/WGBS_genomask.yaml
conda activate WGBS_genomask
pip install -e ".[h5ad,h5mcmat]" # optional formats

# alternative, via uv 
uv sync
uv sync --extra h5ad --extra h5mcmat
```

### 1. normalize genotypes

```bash
python scripts/step1_normalize_vcf.py \
    --vcf cohort.bcf \
    --ref hg38.fa \
    --donor ABC \
    --outdir results/vcf/ABC
```

### 2. build donor exclude list

```bash
python scripts/step2_make_blacklist.py \
    --donor ABC \
    --snp-vcf results/vcf/ABC/ABC.snps.vcf.gz \
    --indel-vcf results/vcf/ABC/ABC.indels.vcf.gz \
    --ref hg38.fa \
    --outdir results/blacklists/ABC
```

### 3. apply mask

```bash
python scripts/step3_apply_mask.py \
    --input data/ABC.allc.tsv.gz \
    --beds results/blacklists/ABC/ABC.blacklist.bed \
    --outdir results/masked
```


## open questions

this procedure was developed in the context of between-group differentially methylated region detection in human cohorts, where genomasking appeared to mitigate both false positive and false negative calls. (an even coarser version of this is common to many illumina array pipelines e.g., masking any reference database MAF>0.05, across the entire cohort)

however, this post-hoc procedure may miss issues like alignment bias upstream of these variants and doesn't quantify cytosines present in a sample (but not in the reference genome). furthermore, the best practices for best studying the DNAm-genetics associations themselves are unclear. 
## citation 

if you find `WGBS_genomask` useful, please cite:

> Eyring KW & Liu C, et al. (2026). Single-cell profiling of DNA
> methylation in autism spectrum disorder prefrontal cortex reveals distinct
> regulatory and aging signatures. *Cell Genomics* 6(7), 101278.
> [doi:10.1016/j.xgen.2026.101278](https://doi.org/10.1016/j.xgen.2026.101278)
