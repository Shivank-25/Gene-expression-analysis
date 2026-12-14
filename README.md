# Gene Expression Analysis Using Python

## Question
Which genes change activity when human airway smooth muscle cells are treated with dexamethasone, an anti-inflammatory steroid?

## Data
- RNA-seq counts from study GSE52778 (GEO)
- 4 cell lines, each untreated and treated (8 samples)
- Copy used: [bioconnector/workshops](https://github.com/bioconnector/workshops) teaching repository (`airway_scaledcounts.csv`), with gene names from `annotables_grch38.csv`

## Methods
1. Removed genes with fewer than 10 total reads (38,694 to 19,271 genes)
2. Normalized to log2 counts per million for plots
3. PCA to compare samples
4. Differential expression with PyDESeq2 (design `~celltype + dex`)
5. Volcano plot and heatmap

## Results
- PC1 separated treated from untreated samples
- 814 significant genes (adjusted p < 0.05 and at least a 2-fold change): 429 up, 385 down
- Examples: DUSP1, ZBTB16 and KLF15 increased; VCAM1 decreased

![Volcano plot](volcano.png)
![Heatmap](heatmap.png)

## Limitations
- Only 8 samples from 4 cell lines
- Cultured cells, so results may not reflect what happens in patients
- Counts come from a teaching copy that has not been compared with the GEO files
- Gene activity (RNA) does not show protein levels

## Tools
Python, pandas, NumPy, scikit-learn, PyDESeq2, matplotlib, seaborn, Google Colab

## Note
Built as a guided learning project with help from an AI assistant.
