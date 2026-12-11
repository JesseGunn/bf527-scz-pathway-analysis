# AI Usage Statement

**Tool:** Claude Code (Claude Sonnet 5.5, Anthropic), used interactively in this project folder.

## What the AI did

1. **Edited the earlier analyses (analysis 1 and 2).**
   - Limited all dot plots and chord plots to the top 10 pathways.
   - Relabelled data sources by name (e.g. "motifbreakR") instead of S4/S5/S25.
   - Explained why the motifbreakR chord plots showed no fold-enrichment colour.
2. **Reorganised files** into `FinalAnalysis Project/` with `analysis 1`, `analysis 2` and `analysis 3` subfolders, and fixed the relative paths to the supplement workbook.
3. **Wrote `SCZ_pathway_analysis.Rmd` and rendered it to HTML (analysis 3),** following `instructions.txt`.
   - Read supplement Tables S25–S28.
   - Found that the workbook has no SNP-to-gene mapping. Looked up GRCh38 coordinates from rsIDs through the Ensembl REST API (cached in `snp_coordinates_GRCh38.csv`).
   - Assigned each SNP to its nearest protein-coding gene using TxDb.Hsapiens.UCSC.hg38.knownGene (`snp_to_gene_table.csv`). Merging SNPs within 500 kb gave 86 loci for S25, matching the paper.
   - Ran GO BP and Reactome enrichment with clusterProfiler/ReactomePA (BH p < 0.05; background is all protein-coding genes).
   - Because the 6 CARMA genes are too few to test, annotated them with foreground terms (`carma_gene_table.csv`).
   - Made the dot plot, network plot, enrichment map, heatmap and circlize chord plots, and enlarged the chord-plot text on request.
4. **Made a 3-slide presentation** (overview, enrichment, CARMA genes) with speaker notes, as a private Claude artifact.
5. **Made a workflow figure** (`figures/workflow.png` and `.pdf`) showing the steps of the analysis.

## Limitations to be aware of

- Nearest-gene assignment is a heuristic. Some SNPs are far from the assigned gene (e.g. the EPHA7 SNP is about 801 kb away), so gene-level results are uncertain.
- The CARMA terms are annotations of the foreground, not a CARMA-only enrichment test.
- S26 coordinates come from an older genome build, so GRCh38 positions were looked up from rsIDs instead.
- The AI did not check the published slides in a browser.
- The AI wrote the code and the text. The student should run the code, check the figures and numbers, and understand the methods before submitting.
