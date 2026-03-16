# GSE214989 quick start

Dataset: [GSE214989](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE214989)

## What it is

- Title: Spatial transcriptomics profiling of the developing mouse embryo
- Organism: mouse
- Timepoints: E12.5, E13.5, E15.5
- Platform: 10x Visium
- Samples: 3 sections total

GEO supplementary files:

- `GSE214989_counts_embryo_visium.h5`
- `GSE214989_metadata_embryo_visium.csv.gz`
- `GSE214989_RAW.tar` (contains image and spatial files)

Quick facts checked from GEO:

- metadata rows: 8,255 including header
- sections in metadata: `1`, `2`, `3`
- section spot counts:
  - section `1`: 3,546
  - section `2`: 2,312
  - section `3`: 2,397

Metadata columns visible from the preview:

- barcode-like row id
- `nCount_RNA`
- `nFeature_RNA`
- `section`
- `seurat_clusters_harmony`

## Download

From the repo root:

```bash
mkdir -p data/gse214989
curl -L -o data/gse214989/GSE214989_counts_embryo_visium.h5 \
  'https://www.ncbi.nlm.nih.gov/geo/download/?acc=GSE214989&format=file&file=GSE214989_counts_embryo_visium.h5'
curl -L -o data/gse214989/GSE214989_metadata_embryo_visium.csv.gz \
  'https://www.ncbi.nlm.nih.gov/geo/download/?acc=GSE214989&format=file&file=GSE214989_metadata_embryo_visium.csv.gz'
curl -L -o data/gse214989/GSE214989_RAW.tar \
  'https://www.ncbi.nlm.nih.gov/geo/download/?acc=GSE214989&format=file'
```

If you only want the fastest start, download the `h5` and `metadata` first.

## What to look at first

1. Overlay spots on the tissue image for each section.
2. Plot `nCount_RNA` and `nFeature_RNA` on the tissue to see low-quality regions.
3. Color by `seurat_clusters_harmony` to get a first domain map.

## First questions

- Which regions expand or shrink from E12.5 to E15.5?
- Which boundaries become sharper over time?
- Are there image-texture changes that line up with cluster or module changes?
- Do low-count spots cluster in specific tissue regions?

## Suggested first mini-project

Use only three inputs at first:

- section id
- tissue image
- metadata

Make three figures:

1. One panel per section with spots on top of the histology image.
2. One panel per section colored by `nCount_RNA`.
3. One panel per section colored by `seurat_clusters_harmony`.

After that, add gene-level overlays from the `h5` matrix.

## Why this dataset is good for learning

- only 3 timepoints
- standard Visium structure
- includes processed counts and metadata
- embryonic tissue gives strong spatial structure
- simple enough to learn time-course thinking before moving to spatial epigenomics
