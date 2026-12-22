# Rust-Bioinformatics

Find Rust implementations of familiar bioinformatics tools, see which parts they cover, and identify candidates for new ports.

**22 December 2026** · 17 domains · 89 reference tools · 90 comparisons

[Browse the TSV](catalog.tsv) · [Explore possible ports](OPPORTUNITIES.md) · [Review the inclusion rules](#review-method)

## Quick answers

- **Do I need a separate Rust version of Salmon?** [Salmon 2](https://github.com/COMBINE-lab/salmon) is the upstream Rust rewrite.
- **Does deepTools use Rust for plotting?** The [4.0 release notes](https://deeptools.readthedocs.io/en/latest/content/changelog.html) identify five data-processing commands. Check plotting commands separately.
- **Can I swap rMATS for Langur?** Both examine splicing, but the evidence models differ. A workflow that needs rMATS event counts should treat this as a method change.

## Browse by domain

Domain | Comparisons | Unresolved
---|---:|---:
[Read QC and preprocessing](#read-qc-and-preprocessing) | 8 | 1
[Alignment and sequence search](#alignment-and-sequence-search) | 6 | 2
[Formats and genomic intervals](#formats-and-genomic-intervals) | 5 | 0
[RNA quantification and splicing](#rna-quantification-and-splicing) | 11 | 3
[Differential expression and enrichment](#differential-expression-and-enrichment) | 5 | 1
[Chromatin and methylation](#chromatin-and-methylation) | 8 | 3
[Single-cell RNA and chromatin](#single-cell-rna-and-chromatin) | 16 | 1
[Spatial and three-dimensional genomics](#spatial-and-three-dimensional-genomics) | 3 | 1
[Variants and population genetics](#variants-and-population-genetics) | 7 | 2
[Assembly and pangenomes](#assembly-and-pangenomes) | 2 | 0
[Metagenomics and sequence sketches](#metagenomics-and-sequence-sketches) | 2 | 0
[Phylogenetics and molecular evolution](#phylogenetics-and-molecular-evolution) | 2 | 0
[Functional screens](#functional-screens) | 2 | 1
[RNA kinetics and translation](#rna-kinetics-and-translation) | 5 | 5
[Proteomics and mass spectrometry](#proteomics-and-mass-spectrometry) | 3 | 0
[Structural biology](#structural-biology) | 2 | 1
[Workflow execution](#workflow-execution) | 3 | 2

## Reading the labels

Relationship | Meaning
---|---
Official | Upstream adopted Rust for the suite or named components.
Native | A Rust-based project listed in its own right.
Port | An independent project explicitly targets the reference method or tool. Compatibility varies.
Partial | Selected functions or numerical kernels have been ported.
Alternative | A different implementation covers a related task. Algorithms, APIs and outputs can differ.
Binding | Rust calls an existing foreign-language implementation.
Reported | A project is described by a source, but the implementation repository needs confirmation.
Unresolved | No clear implementation was established in this search. The search link invites further review.

## Read QC and preprocessing

Reference | Relationship | Rust project or lead | Scope and checks
---|---|---|---
[FastQC](https://github.com/s-andrews/FastQC) | Port | [FastQC-Rust](https://github.com/ewels/FastQC-Rust) | Compare per-module metrics and pass thresholds.
[fastp](https://github.com/OpenGene/fastp) | Port | [fasterp](https://docs.rs/crate/fasterp/latest/source/README.md) | FASTQ filtering and trimming. Check paired reads and reports.
[Trim Galore](https://github.com/FelixKrueger/TrimGalore) | Official | [Trim Galore v2](https://github.com/FelixKrueger/TrimGalore) | Rust rewrite of the trimming workflow.
[Cutadapt](https://github.com/marcelm/cutadapt) | Alternative | [Trim Galore](https://github.com/FelixKrueger/TrimGalore) | Adapter trimming only. Cutadapt option coverage differs.
[MultiQC](https://github.com/MultiQC/MultiQC) | Unresolved | [Search again](https://github.com/search?type=repositories&q=%22MultiQC%22%20language%3ARust) | Report aggregation across modules and plugins.
[UMI-tools](https://github.com/CGATOxford/UMI-tools) | Reported | [Bio-Babel](https://biobabel.stanford.edu/) | Migration project. Verify command coverage before use.
[Picard MarkDuplicates](https://github.com/broadinstitute/picard) | Port | [turbo-picard](https://github.com/dnncha/turbo-picard) | Duplicate marking only. Check optical duplicates.
[SeqKit](https://github.com/shenwei356/seqkit) | Alternative | [Rasusa](https://github.com/mbhall88/rasusa) | Subsampling reads and alignments.

## Alignment and sequence search

Reference | Relationship | Rust project or lead | Scope and checks
---|---|---|---
[STAR](https://github.com/alexdobin/STAR) | Port | [rustar-aligner](https://github.com/scverse/rustar-aligner) | Spliced mapping. Check junctions and multimappers.
[HISAT2](https://github.com/DaehwanKimLab/hisat2) | Unresolved | [Search again](https://github.com/search?type=repositories&q=%22HISAT2%22%20language%3ARust) | Graph-aware splice alignment and index support.
[Bowtie 2](https://github.com/BenLangmead/bowtie2) | Unresolved | [Search again](https://github.com/search?type=repositories&q=%22Bowtie%202%22%20language%3ARust) | An early port was indexed. Core aligner coverage needs confirmation.
[BWA-MEM](https://github.com/lh3/bwa) | Port | [bwa-mem4](https://github.com/IPNP-BIPN/bwa-mem4) | Short-read mapping. Verify supplementary records.
[minimap2](https://github.com/lh3/minimap2) | Port | [minimap2-pure-rs](https://github.com/henriksson-lab/minimap2-pure-rs) | Independent reimplementation targeting v2.31.
[BLAST+](https://blast.ncbi.nlm.nih.gov/Blast.cgi) | Port | [blast-rs](https://github.com/henriksson-lab/blast-rs) | Hit sets can differ. Review per-mode results.

## Formats and genomic intervals

Reference | Relationship | Rust project or lead | Scope and checks
---|---|---|---
[HTSlib](https://github.com/samtools/htslib) | Binding | [rust-htslib](https://github.com/rust-bio/rust-htslib) | Calls the C library through Rust bindings.
[HTSlib](https://github.com/samtools/htslib) | Alternative | [noodles](https://docs.rs/noodles/) | Rust readers and writers for alignment and variant formats.
[SAMtools](https://github.com/samtools/samtools) | Partial | [RustQC](https://seqeralabs.github.io/RustQC/getting-started/introduction/) | flagstat, idxstats and stats reporting.
[BCFtools](https://github.com/samtools/bcftools) | Alternative | [noodles-bcf](https://docs.rs/noodles-bcf/) | BCF parsing library only. Filtering and calling need separate logic.
[BEDTools](https://github.com/arq5x/bedtools2) | Alternative | [granges](https://docs.rs/granges/) | Interval operations. Test strand and overlap conventions.

## RNA quantification and splicing

Reference | Relationship | Rust project or lead | Scope and checks
---|---|---|---
[Salmon](https://github.com/COMBINE-lab/salmon) | Official | [Salmon 2](https://github.com/COMBINE-lab/salmon) | Rust rewrite of indexing and transcript quantification.
[kallisto](https://github.com/pachterlab/kallisto) | Alternative | [Salmon 2](https://github.com/COMBINE-lab/salmon) | Transcript abundance estimation with different inference.
[RSEM](https://github.com/deweylab/RSEM) | Alternative | [Salmon 2](https://github.com/COMBINE-lab/salmon) | Transcript quantification. Model and outputs differ.
[featureCounts](https://subread.sourceforge.net/) | Port | [rust-featurecounts](https://github.com/necoli1822/rust-featurecounts) | Check strandedness, paired fragments and ambiguous overlaps.
[RSeQC](https://rseqc.sourceforge.net/) | Partial | [RustQC](https://seqeralabs.github.io/RustQC/getting-started/introduction/) | Selected RNA QC metrics in a shared BAM scan.
[Qualimap](https://qualimap.conesalab.org/) | Partial | [RustQC](https://seqeralabs.github.io/RustQC/getting-started/introduction/) | Gene-body coverage profiling.
[preseq](https://github.com/smithlabcode/preseq) | Partial | [RustQC](https://seqeralabs.github.io/RustQC/getting-started/introduction/) | Library complexity extrapolation.
[StringTie](https://github.com/gpertea/stringtie) | Unresolved | [Search again](https://github.com/search?type=repositories&q=%22StringTie%22%20language%3ARust) | Transcript assembly from alignments.
[rMATS-turbo](https://github.com/Xinglab/rmats-turbo) | Alternative | [Langur](https://crates.io/crates/langur-core) | BAM-free differential splicing with a different evidence model.
[LeafCutter](https://github.com/davidaknowles/leafcutter) | Unresolved | [Search again](https://github.com/search?type=repositories&q=%22LeafCutter%22%20language%3ARust) | Intron clustering and differential excision.
[DEXSeq](https://github.com/Huber-group-EMBL/DEXSeq) | Unresolved | [Search again](https://github.com/search?type=repositories&q=%22DEXSeq%22%20language%3ARust) | Differential exon usage with interaction models.

## Differential expression and enrichment

Reference | Relationship | Rust project or lead | Scope and checks
---|---|---|---
[DESeq2](https://bioconductor.org/packages/DESeq2/) | Port | [rust_deseq2](https://github.com/necoli1822/rust_deseq2) | Check dispersion trends, filtering and outlier handling.
[edgeR](https://bioconductor.org/packages/edgeR/) | Partial | [edge-rs](https://docs.rs/edge-rs/) | Selected expression models. Verify the requested test.
[limma](https://bioconductor.org/packages/limma/) | Port | [limma-rust](https://github.com/sinmojito/limma-rust) | Linear models. Check contrasts and moderation.
[GSEA](https://www.gsea-msigdb.org/gsea/) | Alternative | [GSEApy](https://github.com/zqfang/GSEApy) | Python interface with Rust computation. Match permutation settings.
[clusterProfiler](https://github.com/YuLab-SMU/clusterProfiler) | Unresolved | [Search again](https://github.com/search?type=repositories&q=%22clusterProfiler%22%20language%3ARust) | Broad enrichment API, annotation mapping and result objects.

## Chromatin and methylation

Reference | Relationship | Rust project or lead | Scope and checks
---|---|---|---
[deepTools](https://github.com/deeptools/deepTools) | Official | [deepTools 4](https://deeptools.readthedocs.io/en/latest/content/changelog.html) | Rust cores for bamCoverage, bamCompare, computeMatrix, alignmentSieve and multiBamSummary.
[MACS3](https://github.com/macs3-project/MACS) | Port | [macs3-rust](https://github.com/mobashirrahman/macs3-rust) | Targets 3.0.5. Check ordering in filterdup and randsample. callvar retains C code.
[Bismark](https://github.com/FelixKrueger/Bismark) | Official | [Bismark](https://github.com/FelixKrueger/Bismark) | Rust suite for bisulfite analysis. Check external aligner requirements.
[HOMER](https://homer.ucsd.edu/homer/) | Alternative | [lightmotif](https://github.com/althonos/lightmotif) | PWM scanning only. Discovery and enrichment require separate methods.
[ChIPseeker](https://github.com/YuLab-SMU/ChIPseeker) | Unresolved | [Search again](https://github.com/search?type=repositories&q=%22ChIPseeker%22%20language%3ARust) | Peak annotation, transcript selection and TSS distances.
[Genrich](https://github.com/jsh58/Genrich) | Alternative | [macs3-rust](https://github.com/mobashirrahman/macs3-rust) | Peak calling with a different statistical model.
[TOBIAS](https://github.com/loosolab/TOBIAS) | Unresolved | [Search again](https://github.com/search?type=repositories&q=%22TOBIAS%22%20language%3ARust) | Tn5 bias correction, footprint scores and differential binding.
[chromVAR](https://github.com/GreenleafLab/chromVAR) | Unresolved | [Search again](https://github.com/search?type=repositories&q=%22chromVAR%22%20language%3ARust) | Matched backgrounds and bias-corrected motif deviations.

## Single-cell RNA and chromatin

Reference | Relationship | Rust project or lead | Scope and checks
---|---|---|---
[Cell Ranger](https://github.com/10XGenomics/cellranger) | Official | [Cell Ranger source](https://github.com/10XGenomics/cellranger) | Mixed-language pipeline with Rust components.
[alevin-fry](https://github.com/COMBINE-lab/alevin-fry) | Native | [alevin-fry](https://github.com/COMBINE-lab/alevin-fry) | Single-cell preprocessing and quantification.
[Seurat](https://github.com/satijalab/seurat) | Partial | [seurust](https://nebili.r-universe.dev/seurust/doc/manual.html) | Selected single-cell operations from R.
[Scanpy](https://github.com/scverse/scanpy) | Alternative | [SingleRust](https://github.com/SingleRust/SingleRust) | Single-cell analysis framework with its own API.
[AnnData](https://github.com/scverse/anndata) | Alternative | [AnnData-Memory](https://github.com/SingleRust/Anndata-Memory) | In-memory data structure. Verify backed-array needs.
[Harmony](https://github.com/immunogenomics/harmony) | Port | [harmony-rs](https://github.com/NebilI/harmony-rs) | Batch integration. Check seeds and convergence.
[DoubletFinder](https://github.com/chris-mcginnis-ucsf/DoubletFinder) | Port | [doubletrs](https://cran.r-project.org/package=doubletrs) | R package with Rust implementation of the method.
[scDblFinder](https://github.com/plger/scDblFinder) | Partial | [scbix](https://pypi.org/project/scbix/) | Doublet detection via an AnnData API.
[Scrublet](https://github.com/swolock/scrublet) | Alternative | [scbix](https://pypi.org/project/scbix/) | Different doublet detection method.
[SoupX](https://github.com/constantAmateur/SoupX) | Unresolved | [Search again](https://github.com/search?type=repositories&q=%22SoupX%22%20language%3ARust) | Estimate contamination and correct sparse counts.
[velocyto](https://github.com/velocyto-team/velocyto.py) | Port | [velocyto-rs](https://github.com/zqfang/velocyto-rs) | Spliced and unspliced counting. Check ambiguous assignments.
[scVelo](https://github.com/theislab/scvelo) | Port | [scvelo-rs](https://github.com/ilaykav/scvelo-rs) | RNA velocity. Compare fitted parameters per mode.
[SnapATAC2](https://github.com/scverse/SnapATAC2) | Native | [SnapATAC2](https://pypi.org/project/snapatac2/) | Rust core with Python interface.
[Signac](https://github.com/stuart-lab/signac) | Alternative | [SnapATAC2](https://pypi.org/project/snapatac2/) | Single-cell accessibility workflows with different objects.
[ArchR](https://github.com/GreenleafLab/ArchR) | Alternative | [SnapATAC2](https://pypi.org/project/snapatac2/) | Accessibility analysis. Arrow file workflows differ.
[sinto](https://github.com/timoast/sinto) | Alternative | [fragtk](https://crates.io/crates/fragtk) | Fragment operations and region-by-cell matrices.

## Spatial and three-dimensional genomics

Reference | Relationship | Rust project or lead | Scope and checks
---|---|---|---
[Baysor](https://github.com/kharchenkolab/Baysor) | Alternative | [Proseg](https://github.com/dcjones/proseg) | Probabilistic segmentation of spatial transcript coordinates.
[scHiCluster](https://github.com/zhoujt1994/scHiCluster) | Partial | [rust-scHiCluster](https://github.com/omicverse/rust-scHiCluster) | Selected imputation kernels.
[Cooler](https://github.com/open2c/cooler) | Unresolved | [Search again](https://github.com/search?type=repositories&q=%22Cooler%22%20language%3ARust) | Contact matrix storage, balancing and retrieval.

## Variants and population genetics

Reference | Relationship | Rust project or lead | Scope and checks
---|---|---|---
[GATK](https://github.com/broadinstitute/gatk) | Partial | [gatk-rs](https://github.com/synapticfour/gatk-rs) | Research implementation of selected germline calling steps.
[Ensembl VEP](https://github.com/Ensembl/ensembl-vep) | Port | [vep-rs](https://www.biorxiv.org/content/10.64898/2026.09.22.753614v1) | Research report. Match transcript caches and consequence rules.
[Sniffles2](https://github.com/fritzsedlazeck/Sniffles) | Alternative | [Sawfish](https://github.com/PacificBiosciences/sawfish) | Structural variant calling for HiFi data.
[CNVkit](https://github.com/etal/cnvkit) | Unresolved | [Search again](https://github.com/search?type=repositories&q=%22CNVkit%22%20language%3ARust) | Coverage normalization, segmentation and copy number inference.
[PLINK](https://www.cog-genomics.org/plink/2.0/) | Alternative | [Binx](https://github.com/alex-sandercock/Binx) | Selected association and population analyses.
[REGENIE](https://github.com/rgcgithub/regenie) | Unresolved | [Search again](https://github.com/search?type=repositories&q=%22REGENIE%22%20language%3ARust) | Whole-genome regression and association testing.
[SnpEff](https://github.com/pcingola/SnpEff) | Alternative | [fastVEP](https://github.com/Huang-lab/fastVEP) | Variant effect annotation with VEP conventions.

## Assembly and pangenomes

Reference | Relationship | Rust project or lead | Scope and checks
---|---|---|---
[hifiasm](https://github.com/chhylp123/hifiasm) | Alternative | [rust-mdbg](https://github.com/ekimb/rust-mdbg) | Long-read assembly using minimizer-space graphs. Phasing differs.
[ODGI](https://github.com/pangenome/odgi) | Alternative | [GFASort](https://github.com/pangenome/gfasort) | Graph node ordering for GFA graphs.

## Metagenomics and sequence sketches

Reference | Relationship | Rust project or lead | Scope and checks
---|---|---|---
[Kraken 2](https://github.com/DerrickWood/kraken2) | Port | [kraken2-pure-rs](https://github.com/henriksson-lab/kraken2-pure-rs) | Taxonomic read classification. Check database compatibility.
[Mash](https://github.com/marbl/Mash) | Alternative | [sourmash](https://github.com/sourmash-bio/sourmash) | Sequence sketch comparisons with a Rust core. Sketch formats differ.

## Phylogenetics and molecular evolution

Reference | Relationship | Rust project or lead | Scope and checks
---|---|---|---
[IQ-TREE](https://github.com/iqtree/iqtree2) | Alternative | [rust-phylo](https://github.com/acg-team/rust-phylo) | Likelihood primitives. Model selection and support estimation differ.
[MAFFT](https://mafft.cbrc.jp/alignment/software/) | Alternative | [rust-phylo](https://github.com/acg-team/rust-phylo) | Multiple sequence alignment under different criteria.

## Functional screens

Reference | Relationship | Rust project or lead | Scope and checks
---|---|---|---
[MAGeCK](https://sourceforge.net/projects/mageck/) | Alternative | [crispr_screen](https://github.com/noamteyssier/crispr_screen) | Screen analysis. Verify ranking and model choices separately.
[Mixscape](https://satijalab.org/seurat/articles/mixscape_vignette) | Unresolved | [Search again](https://github.com/search?type=repositories&q=%22Mixscape%22%20language%3ARust) | Perturbation classification in single-cell screens.

## RNA kinetics and translation

Reference | Relationship | Rust project or lead | Scope and checks
---|---|---|---
[SLAM-DUNK](https://github.com/t-neumann/slamdunk) | Unresolved | [Search again](https://github.com/search?type=repositories&q=%22SLAM-DUNK%22%20language%3ARust) | Conversion-aware read filtering and counting.
[grandR](https://grandr.erhard-lab.de/) | Unresolved | [Search again](https://github.com/search?type=repositories&q=%22grandR%22%20language%3ARust) | New-to-total ratio inference and kinetic modeling.
[riboWaltz](https://github.com/LabTranslationalArchitectomics/riboWaltz) | Unresolved | [Search again](https://github.com/search?type=repositories&q=%22riboWaltz%22%20language%3ARust) | Read-length-specific P-site offset estimation.
[RiboCode](https://github.com/xryanglab/RiboCode) | Unresolved | [Search again](https://github.com/search?type=repositories&q=%22RiboCode%22%20language%3ARust) | Translated ORF detection using periodicity.
[ribotricer](https://github.com/smithlabcode/ribotricer) | Unresolved | [Search again](https://github.com/search?type=repositories&q=%22ribotricer%22%20language%3ARust) | Frame periodicity and ORF scoring.

## Proteomics and mass spectrometry

Reference | Relationship | Rust project or lead | Scope and checks
---|---|---|---
[MaxQuant](https://www.maxquant.org/) | Alternative | [Sage](https://github.com/lazear/sage) | Proteomics database search. Quantification pipelines differ.
[ProteoWizard](https://github.com/ProteoWizard/pwiz) | Alternative | [mzdata](https://github.com/mobiusklein/mzdata) | Mass spectrometry data I/O. Check vendor format support.
[XCMS](https://github.com/sneumann/xcms) | Alternative | [Chromascope](https://github.com/chromascope-ms/chromascope) | LC–MS peak integration and batch quantification.

## Structural biology

Reference | Relationship | Rust project or lead | Scope and checks
---|---|---|---
[Foldseek](https://github.com/steineggerlab/foldseek) | Alternative | [Folddisco](https://github.com/steineggerlab/folddisco) | Discontinuous structural motif search rather than global alignment.
[ViennaRNA](https://github.com/ViennaRNA/ViennaRNA) | Unresolved | [Search again](https://github.com/search?type=repositories&q=%22ViennaRNA%22%20language%3ARust) | RNA folding and thermodynamic partition functions.

## Workflow execution

Reference | Relationship | Rust project or lead | Scope and checks
---|---|---|---
[Cromwell](https://github.com/broadinstitute/cromwell) | Alternative | [Sprocket](https://github.com/stjude-rust-labs/sprocket) | WDL workflow execution. Verify language versions and backends.
[Nextflow](https://github.com/nextflow-io/nextflow) | Unresolved | [Search again](https://github.com/search?type=repositories&q=%22Nextflow%22%20language%3ARust) | DSL2 workflow execution and process caching.
[Snakemake](https://github.com/snakemake/snakemake) | Unresolved | [Search again](https://github.com/search?type=repositories&q=%22Snakemake%22%20language%3ARust) | Rule-based workflow execution and environment management.

## Review method

This is a curated discovery survey. It samples common tools across domains, with deeper coverage of sequencing and single-cell workflows. A row is a comparison, so HTSlib appears twice to distinguish bindings from independent file I/O.

We searched public repositories, package registries, documentation and research reports using tool names, Rust, port, rewrite and related task terms. Discovery sources included [Are we bio yet?](https://arewebioyet.github.io/), [Bio-Babel](https://biobabel.stanford.edu/) and [omics-rust](https://github.com/omics-rust). Each named candidate links to its evidence. For unresolved rows the upstream link defines the target and the search link reruns a narrow GitHub query. Neither establishes absence.

The labels describe project relationships. They do not measure maintenance, speed, correctness or production readiness. No independent benchmarks were run for this snapshot. For a migration, pin versions, compare outputs on representative inputs and document discrepancies before measuring performance.

## Contributing

Submit a pull request updating both the table and [catalog.tsv](catalog.tsv). Include the upstream tool, Rust project URL, covered functionality and review date. Use one row per comparison, keep empty candidate fields for unresolved entries and cite tests for compatibility claims. Reports of renamed, archived or overlooked projects are welcome.
