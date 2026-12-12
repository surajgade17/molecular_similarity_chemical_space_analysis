# Molecular Similarity & Chemical Space Explorer
### Fingerprints, Tanimoto Similarity, Butina Clustering, Scaffolds and PCA
 
An RDKit-based cheminformatics pipeline that converts molecules to fingerprints, measures pairwise structural similarity, clusters the dataset, analyses Murcko scaffolds, and maps chemical space in 2D. 
 
---
 
## Results at a Glance
 
| Metric | Value |
|---|---|
| Input records | 201 |
| Valid / invalid | 201 / 0 |
| Duplicates excluded | 0 |
| Unique structures analysed | 201 |
| Primary fingerprint | Morgan (ECFP-like), radius 2, 2048 bits |
| Secondary fingerprint | MACCS keys |
| Similarity metric | Tanimoto coefficient |
| Butina clusters (cutoff 0.65) | 180 |
| Singleton clusters | 169 |
| Largest cluster | 11 molecules |
| Most common Murcko scaffold | Benzene (`c1ccccc1`), 157 molecules |
| Acyclic molecules | 14 |
| Distinct scaffolds | 27 |
| PCA variance explained (PC1+PC2) | 14.5% |
 
**Pairwise Morgan Tanimoto similarity (20,100 pairs):** mean 0.153, median 0.121, max 0.733. Only 27 pairs reach the 0.65 clustering cutoff, so the set is structurally diverse overall, apart from groups of closely related substituted benzenes.
 
**Example query (Aspirin):** nearest neighbours are benzoic acid (Morgan 0.357), benzamide (0.290), and 4-methyl-, 4-fluoro- and 4-bromo-benzoic acid (0.281 each).
 
---
 
## Pipeline
 
1. **Load** `Molecule_Dataset_200plus.csv`
2. **Validate and canonicalize** SMILES; log invalid entries; check duplicates
3. **Fingerprint** each molecule (Morgan r=2, 2048 bits; MACCS)
4. **Similarity**: full Morgan Tanimoto matrix and ranked query search
5. **Cluster** with the Butina algorithm (similarity cutoff 0.65)
6. **Scaffold analysis** with Bemis–Murcko scaffolds
7. **Chemical space map**: PCA projection of descriptors/fingerprints to 2D
8. **Export** tables and figures
 
---
 
## Repository Contents
 
```
results/
├── README.md
├── run_summary.json                      # run parameters and headline numbers
├── invalid_smiles_log.csv                # failed structures (none this run)
├── fingerprint_summary.csv               # on-bit counts, MW, LogP, TPSA per molecule
├── morgan_tanimoto_similarity_matrix.csv # 201 x 201 pairwise similarity
├── query_similarity_results.csv          # ranked neighbours of the query molecule
├── butina_cluster_assignments.csv        # cluster ID per molecule
├── molecule_scaffold_assignments.csv     # Murcko scaffold per molecule
├── scaffold_frequency_summary.csv        # scaffold counts
├── chemical_space_pca_coordinates.csv    # PC1/PC2 per molecule
└── figures/
    ├── 01_morgan_similarity_heatmap.png
    ├── 02_similarity_distribution.png
    ├── 03_query_nearest_neighbours.png
    ├── 04_chemical_space_pca.png
    ├── 05_butina_cluster_sizes.png
    └── 06_scaffold_frequencies.png
```
 
## Figures
 
| Figure | Shows |
|---|---|
| `01_morgan_similarity_heatmap.png` | Pairwise Tanimoto similarity heatmap |
| `02_similarity_distribution.png` | Distribution of pairwise similarities |
| `03_query_nearest_neighbours.png` | Structures most similar to the query |
| `04_chemical_space_pca.png` | 2D PCA map of the dataset |
| `05_butina_cluster_sizes.png` | Cluster size distribution |
| `06_scaffold_frequencies.png` | Most frequent Murcko scaffolds |
 
---
 
## Reproducing
 
```bash
pip install rdkit pandas numpy scikit-learn matplotlib seaborn
```
 
Run the project notebook/script (Google Colab or Kaggle) with the Project 01 dataset in the working directory. Parameters: Morgan radius 2, 2048 bits, Butina cutoff 0.65.
 
---
 
## Limitations
 
- Similarity is **fingerprint-dependent** and is not a bioactivity prediction.
- Structures were parsed and canonicalized, but **full chemical standardization** (salt stripping, tautomers, neutralization) was not performed.
- PCA is a 2D projection explaining only 14.5% of variance, so it may distort pairwise distances.
- Most of the 201 molecules are generated demo structures dominated by benzene scaffolds, so cluster and scaffold statistics reflect this dataset, not real drug libraries.
 
## Next Steps
 
- Add full standardization (e.g., RDKit `MolStandardize`)
- Compare other fingerprints (atom-pair, topological torsion, FCFP)
- Try t-SNE/UMAP alongside PCA
- Apply to a real library (e.g., ChEMBL EGFR actives)
 
---
 
## Author
 
**Suraj Gade**
MSc Chemistry (Organic), Sanjivani University
LinkedIn: [linkedin.com/in/surajgade](https://linkedin.com/in/surajgade) · Email: gadesuraj1712@gmail.com
 

 
