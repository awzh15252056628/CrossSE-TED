# CrossSE-TED publication-associated release v2026.08.03

Release date: **2026-08-03**  
## 2026-12-23 Hippeastrum expression data correction

The read count matrix now has one column per sample, in the same order as the FPKM matrix. The CPM matrix was recalculated from the corrected counts. Both files match [Figshare version 5](https://doi.org/10.6084/m9.figshare.35151058.v5). The FPKM values are unchanged.

The expression index, matrix inventory, Supplementary Table S6 and checksums now refer to the corrected files.

## Unified reporting scope

- RNA-seq catalog: **1,097 unique runs, 46 exact NCBI ScientificName labels, and 82 BioProjects**.
- Expression-query collection: **10 taxa, 30 downloadable matrices, and 239 unique sample columns**.
- Gene-level differential-expression collection: **24 adjacent-stage contrasts from six taxa**.
- Five manuscript figures in SVG, PDF, 600-dpi PNG, and 600-dpi TIFF formats.
- Supplementary Tables S1-S7, including the 239-column coverage table, the 30-matrix checksum manifest, and the catalog audit.

## Reconciliation changes

- Removed 114 records belonging to ncRNA-Seq, miRNA-Seq, or FL-cDNA from the manuscript-associated catalog; the source archive outside this repository remains unchanged.
- Added the four core expression projects previously absent from the catalog: PRJNA862291, PRJEB72619, PRJNA347903, and PRJNA980588.
- Excluded the three PRJNA972435 records labeled only as `plant metagenome` because the actual plant species could not be verified from public metadata.
- Excluded the *Picea abies* exon-feature DEG payload and its feature-level counts from the publication-associated gene-level DEG scope.
- Unified the DEG rule as `padj < 0.05` and `|log2FoldChange| >= 1` in the manuscript, supplementary files, and website.
- Removed the extended local-only scope from public-facing descriptions so that all release surfaces use the publication-associated query scope.
- Replaced the original image-based Figure 1 with a reproducible schematic limited to the ten manuscript-associated query taxa and the implemented data-to-service architecture.
- Removed the unsupported core-TF-composition panel from Figure 2; the revised figure reports only expression-specificity classes supported by available stage-level matrices.
- Removed the obsolete differential-expression Figure 5 from the manuscript gallery and moved its numerical content to Supplementary Table S5.
- Renumbered the PsbO/OEE1 microsynteny and Ka/Ks figure from Figure 6 to Figure 5.
- Rebuilt checksums and validation rules around the unified manuscript, supplementary-material, and website scope.

## Orthogroup-definition patch

- The website now labels the seven-reference set as **504 operational one-to-one orthogroups**. It is reconstructed directly from the archived `Orthogroups.tsv` table by retaining only rows with exactly one non-empty member in each of the seven species columns; it is not described as an OrthoFinder-generated single-copy set.
- The Orthologs module now exposes the 504 membership table, archived source table, reproducible filtering script, source SHA-256 checksums, and set-comparison audit summary.
- The website explicitly distinguishes the **2,885** target-three operational subset (exactly one member in the *L. chinense* reference, *C. mollissima*, and *V. vinifera* columns; other four species unconstrained) from the **4,059** CULA–*Picea* pairwise operational subset.
- The CULA–*Picea* resource is identified as orthology-only and is not presented as evidence that *Picea abies* feature-level DEG results enter the primary 24-contrast scope.

Coexpression relationships are associative and must not be interpreted as experimentally validated regulatory interactions.

## Date synchronization

- Website release date: **2026-08-03**.
- Manuscript access date: **2026-08-03**.
- Supplementary-material date: **2026-08-03**.
- Supplementary Table S4 stage mappings are documented without unverified independent-review fields.
