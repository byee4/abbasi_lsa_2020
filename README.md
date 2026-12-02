# DDX5 promotes oncogene C3 and FABP1 expressions and drives intestinal inflammation and tumorigenesis

Notebooks for the DDX5 eCLIP peak filtering and annotation in intestinal epithelial cells (IECs) in:

> Abbasi N, Long T, Li Y, Yee BA, Cho BS, Hernandez JE, Ma E, Patel PR, Sahoo D, Sayed IM, Varki N, Das S, Ghosh P, Yeo GW, Huang WJM. *Life Science Alliance* 2020;3(10):e202000772. https://doi.org/10.26508/lsa.202000772

## Contents

Small intestine IEC eCLIP (eCLIP pipeline 0.1.5, paired-end; Fig 5B, Fig S8B, Table S7):

| Notebook | Description |
|---|---|
| `notebooks/eCLIP-0.1.5/create_annotation_commandline.ipynb` | Builds `annotator` commands that annotate IDR peak BED files (and individual-replicate peak files) against GENCODE vM10 (mm10). |
| `notebooks/eCLIP-0.1.5/add_prox_dist_intron_info_to_idr_annotated_peaks.ipynb` | Splits GENCODE vM10 introns into proximal (500 nt from each splice site) and distal parts and adds a `region_w_proxdist` column to the annotated IDR peaks (`*.annotated.bed.proxdist`). |
| `notebooks/eCLIP-0.1.5/plot_annotation.ipynb` | Counts annotated peaks per region (CDS, UTRs, proximal/distal intron, noncoding) and plots them next to a GENCODE vM10 genomic background; also breaks down noncoding peaks by transcript type. |

Colon IEC eCLIP (eCLIP pipeline 0.4.0, single-end; Table S5, Fig S6C):

| Notebook | Description |
|---|---|
| `notebooks/eCLIP-0.4.0/clipper_for_merged_bams.ipynb` | Submits CLIPper (`-s mm10`) on BAMs with replicates merged. |
| `notebooks/eCLIP-0.4.0/filter_and_format_annotated_files.ipynb` | Keeps annotated input-normalized peaks with -log10 P >= 3 and log2 fold change >= 3 and writes them as TSV. |

## Tools

As stated in the paper and the GEO record (GSE124023): eCLIP pipeline (ENCODE), CLIPper, IDR (2.0.2), STAR (2.4.0i), mm10 genome, GENCODE vM10 annotation for peak annotation. Peaks were called with cutoffs of 3 for both -log10 P and log2 fold change over size-matched input. The RNA-seq alignment, featureCounts (GENCODE vM19), DESeq2 and GSEA analyses were done by co-authors and are not included here.

## Notes

- Python 2.7 (kernels `Python 2`, `brian`, `python2-essential`) for all notebooks except `filter_and_format_annotated_files.ipynb` (Python 3.6, `python3-essential`).
- Colon IEC peaks: the paper says peaks were processed with IDR, but no surviving code shows an IDR step for the colon samples. The 201 colon sites (Table S5) are reproduced by the merged-replicate, input-normalized peaks (GEO `DDX5.mAb_IP_Ep.rep0102_merged...normed.compressed.bed`) filtered at -log10 P >= 3 and log2 fold change >= 3.
- The small intestine GEO peak file has 1,278 peaks; the paper reports 1,276.
- Notebook outputs were cleared.
- Paths refer to the original storage on the UCSD TSCC cluster. Input BAMs, peak files and annotation files are not included.

## License

See `LICENSE` (UC Regents, non-commercial academic use).
