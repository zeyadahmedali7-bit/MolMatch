# 💊 MolMatch: Explainable Drug–Drug Interaction Prediction with Siamese GNNs

Predicts whether two drugs interact, using only their molecular structure. Each drug is
turned into a molecular graph (atoms = nodes, bonds = edges) and passed through a shared
**Siamese Graph Isomorphism Network (GIN)**. The two drug embeddings are then combined to
predict the interaction. Atom-level **explainability (XAI)** maps show which parts of a
molecule drive each prediction.

University deep learning project (Topic 3) by **Zeyad Gebril, Mohand Mostafa and Youssef Hasabo**.

## Highlights

- Two benchmark datasets: **DrugBank** and **TWOSIDES** (from Microsoft's DSN-DDI research archive)
- Full data quality, integrity and **data-leakage** checks before modelling
- Molecular graph construction from SMILES with RDKit, plus atom feature engineering
- Three model versions (Siamese GIN V1 → V2 → V3), trained on both datasets
- Negative-sample leakage sensitivity analysis
- Comparison with published baselines (SSI-DDI, GMPNN-CS)
- Occlusion-based atom importance maps, plus a biological plausibility discussion

## Files

| File | What it is |
|---|---|
| `bonus_reviewed.ipynb` | **Main notebook**: the full pipeline with all outputs and figures saved |
| `bonus_original.ipynb` | The original notebook, before review edits |
| `twosides_v3.pt` | Trained TWOSIDES V3 checkpoint |
| `slides/DDI_Defense.pdf` | Final presentation (35 slides), also as `.pptx` |
| `requirements.txt` | Python dependencies |

You can read the notebook on GitHub without running anything, because all outputs are saved.

## Data

The dataset is **not included** (about 790 MB). To re-run the notebook:

1. Download the [official DSN-DDI archive](https://github.com/microsoft/Drug-Interaction-Research/raw/DSN-DDI-for-DDI-Prediction/DSN-DDI-dataset.zip)
2. Extract `drugbank/`, `twosides/` and optionally `inductive_data/` into a `dataset/` folder next to the notebook

Source paper: Li et al., *DSN-DDI*, Briefings in Bioinformatics, https://doi.org/10.1093/bib/bbac597

## Run it

```bash
python3.10 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
jupyter notebook bonus_reviewed.ipynb
```

Apple Silicon (MPS) or CUDA is recommended. CPU works but is much slower.

## Limitations

- The baseline comparison uses a pooled binary Fold 0 split (64/16/20), not exactly the published
  60/20/20 three-fold protocol, so the numbers are indicative rather than a matched benchmark.
- The biological validation is partial: some pathway evidence was found, but not for every relation label.

## Tech stack

PyTorch · PyTorch Geometric · RDKit · scikit-learn · pandas · Matplotlib / Seaborn

## License

[MIT](LICENSE)
