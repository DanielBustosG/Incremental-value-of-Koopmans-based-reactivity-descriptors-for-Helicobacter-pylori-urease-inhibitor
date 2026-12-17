# Incremental value of Koopmans-based reactivity descriptors for *Helicobacter pylori* urease inhibitor classification under scaffold-based validation

Data, code and results accompanying the manuscript by Natalia Morales, Javier Farías-Abarca, Elizabeth Valdés-Muñoz, Camila Flores-Morales, Manuel I. Osorio, Osvaldo Yáñez and Daniel Bustos.

## Summary

Conceptual density functional theory (CDFT) reactivity descriptors are often added to physicochemical descriptor sets in QSAR models, but their incremental performance is difficult to assess when compound sets and validation procedures differ. This study compares three descriptor blocks on the same 387 standardized *H. pylori* urease inhibitor structures:

- **Physicochemical:** 287 Chemistry Development Kit (CDK) descriptors
- **Reactivity:** 19 Koopmans-based CDFT descriptors calculated at B3LYP-D3/6-31G
- **Combined:** the union of both blocks

Seven classifiers, three feature-selection regimes, six activity definitions and two chemical-family conditions were evaluated over 10 repeats under three partitioning protocols (random split of the 600 records, random split of the 387 unique structures, and Bemis–Murcko scaffold split), yielding 22,680 fitted models with fixed hyperparameters.

Main findings:

- Physicochemical descriptors exceeded reactivity descriptors by a median 0.18–0.24 Matthews correlation coefficient (MCC) units across 2,520 matched configurations per protocol.
- Adding the reactivity block gave a median ΔMCC of 0.000 in each protocol; the mean increment was +0.002 ± 0.002 under random splitting of unique structures and −0.012 ± 0.005 under scaffold splitting.
- The reactivity block received 5.1 ± 0.6% of total SHAP attribution in combined models, while Boruta most frequently retained the HOMO–LUMO gap and related quantities.
- Scaffold splitting reduced mean MCC by 27% for the physicochemical block and 39% for the reactivity block.
- The chemical-family attribute added little to the physicochemical block after deduplication, although it retained a modest association with performance for the reactivity block.

Under the tested calculations and validation protocols, CDFT descriptors did not improve classification beyond the physicochemical block.

## Repository structure

```
data/
  raw/          immutable inputs (CDK descriptors, CDFT descriptors, IC50 table,
                original R benchmark results); see data/raw/README.md
  processed/    datasets and intermediate results written by the pipeline
docs/
  protocol.md          analysis protocol, fixed before the analysis was run
  data_dictionary.md   description of every data and result file
  manuscript_tables.md main-text tables as markdown
results/
  tables/       main-text (T*) and Supporting Information (SI_*) tables,
                plus Tables_and_SI_data.xlsx
  figures/      Figures 1–6 (PNG and PDF)
scripts/        numbered analysis steps (01–10) and figure scripts (fig*.py)
src/ureasecdft/ shared configuration, modeling, checks and plotting style
```

## Reproducing the results

```bash
pip install -r requirements.txt
bash scripts/run_all.sh
```

`run_all.sh` runs the steps in order: dataset construction and deduplication (01), CDFT equation audit and exploratory analysis (02), the factorial benchmark (03), reconciliation of the original R results (04), statistics (05), SHAP and feature-selection stability (06), ROC curves (07), tables (08–09) and figures. Step 03 is the expensive one (22,680 model fits, about one hour on 10 cores). Step 01 verifies the SHA-256 digest of every raw input before reading it.

## Notes for reuse

- The Koopmans-based reactivity descriptors are not uniformly physical: part of the set has positive frontier orbital energies (gas-phase anionic microspecies with a basis set without diffuse functions). See `data/raw/README.md` and `results/tables/SI_T5_frontier_orbital_diagnostics.csv`.
- The 600 records collapse to 387 unique standardized structures and 86 Bemis–Murcko scaffolds. Splits that ignore this place close analogues in both training and test partitions.
- Compounds with no detectable inhibition are treated as right-censored at IC50 = 1 mM; this is a modeling decision, not a measured value.

## Related work

The urease inhibitor compilation builds on: *Int. J. Mol. Sci.* **2024**, 25, 4303. https://doi.org/10.3390/ijms25084303

## Citation

If you use this repository, please cite the associated article (full reference to be added upon publication).

## Contact

Daniel Bustos (dbustos@ucm.cl) and Osvaldo Yáñez (oyanez@udla.cl)
