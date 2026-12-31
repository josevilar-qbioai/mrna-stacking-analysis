# Nearest-Neighbor Stacking ΔG Profiles for mRNA Codon Optimization

Reproducible analysis code and data for the paper:

> **Nearest-Neighbor Stacking Free Energy Profiles as a Complementary Dimension for mRNA Codon Optimization**
>
> Jose Antonio Vilar Sanchez (2026)
>
> DOI: [10.5281/zenodo.20228979](https://doi.org/10.5281/zenodo.20228979)

## Overview

This repository demonstrates that nearest-neighbor stacking free energy (ΔG) profiles constitute a complementary optimization dimension for therapeutic mRNA design, independent of secondary structure MFE and superior to GC3 at local resolution.

### Key findings

- **Vaccine ΔG shift:** BNT162b2 and mRNA-1273 show ΔΔG = −0.30 to −0.36 kcal/mol vs. native spike
- **Complementarity:** the stacking axis is a dimension of its own. At nucleotide resolution (RNAplfold, 13 sequences, moving-block bootstrap, random effects): r = −0.345 [−0.378, −0.312], 13/13 CIs exclude zero, and **78.3 % of the ΔG variance is explained by neither local GC nor base pairing**. *(An earlier R² = 0.144, computed on 120 nt windows at 75 % overlap without controlling for composition, was superseded in September 2026: at that scale the mean ΔG is 89–99 % GC, so it measured composition rather than complementarity.)*
- **Expression link:** ΔG vs. CSC at codon level: r = −0.501
- **Universality:** 9/9 human genes maintain ΔG(AT) > ΔG(native) > ΔG(GC), mean effect −0.416 kcal/mol
- **Local resolution:** Intra-gene residual beyond GC3: r = −0.378 (p = 6.8×10⁻³⁰), ΔR² = +5.0%

### Proof-of-concept optimizer

A dual optimizer (ΔG stacking + MFE via ViennaRNA) with two modes — greedy and beam search — was tested on the SARS-CoV-2 spike protein. The reference it starts from, `data/S2P_AT_backtrans.fasta`, is **not** the wild-type viral sequence: it carries K986P and V987P, so it is the stabilised **S-2P** antigen used by both vaccines, and its codon usage is an AT-maximal back-translation (GC3 2.0 % against 26.7 % in the real viral CDS). The protein is the right one — the optimizer preserves it — but the old filename (`..._native_backtranslated.fasta`) said "native" and it is not:

| Sequence | Mean ΔG | MFE/nt | GC% |
|----------|---------|--------|-----|
| S-2P, AT-max back-translation | −1.738 | −0.117 | 30.1% |
| **Beam search (ΔG+MFE)** | **−2.434** | **−0.364** | **63.9%** |
| Greedy (ΔG only) | −2.436 | −0.349 | 63.9% |
| BNT162b2 (Pfizer) | −2.292 | −0.268 | 56.8% |
| mRNA-1273 (Moderna) | −2.392 | −0.313 | 62.0% |

Figures recomputed with Turner parameters (September 2026); the earlier table used SantaLucia, hence the different scale.

Both modes outperform both commercial vaccines on both thermodynamic axes simultaneously. The beam search integrates MFE into the codon selection (via RNAfold checkpoints every 10 codons), gaining significant MFE improvement (−0.370 vs −0.345) over greedy with negligible ΔG trade-off. The optimizer code is not included in this repository (patent P202630522).

## Repository structure

```
mrna-stacking-analysis/
├── core/
│   └── energy.py              # Nearest-neighbor ΔG engine (SantaLucia + Turner)
├── notebooks/
│   ├── 01_vaccine_profiles.ipynb       # Fig 1: BNT162b2 vs mRNA-1273 vs native
│   ├── 02_structure_vs_stacking.ipynb  # Fig 2: MFE complementarity
│   ├── 03_expression_correlation.ipynb # Fig 3: ΔG–CSC codon-level link
│   └── 04_multigene_and_residual.ipynb # Fig 4–5: 9-gene validation + residual
├── data/
│   ├── *.fasta                # Vaccine and native spike sequences
│   └── *.csv                  # Pre-computed analysis results
├── figures/                   # Publication-quality figures (PNG)
├── references.bib             # Bibliography
├── environment.yml            # Conda environment
├── LICENSE                    # MIT
└── CITATION.cff               # Citation metadata
```

## Quick start

```bash
# Clone and set up environment
git clone https://github.com/josevilar-qbioai/mrna-stacking-analysis.git
cd mrna-stacking-analysis
conda env create -f environment.yml
conda activate mrna-stacking

# Run notebooks
jupyter notebook notebooks/
```

## Shared engine

The thermodynamic engine (`core/energy.py`) ships both nearest-neighbor parameter sets: SantaLucia (1998), measured on DNA duplexes, and Turner/Xia (1998/2004), measured on RNA. **Since September 2026 the default is Turner**, because the substrate here is mRNA. The same code powers [EnergyFingerprint](https://github.com/josevilar-qbioai/energyfingerprint) for missense variant classification (patent P202630522, OEPM 2026).

### Parametrization and the figures in this repository

The figures and CSVs committed here were produced with **SantaLucia**, as in v1 of the preprint; `core/energy.py` now defaults to **Turner**. Re-running the notebooks therefore gives ΔG values on a different scale from the committed figures — the conclusions do not change, the absolute numbers do. The Turner figures are the ones reported in P-L2 v2.0. To reproduce the committed figures exactly, pass `STACKING_SANTALUCIA` explicitly:

```python
from core.energy import stacking_profile, STACKING_SANTALUCIA
profile = stacking_profile(sequence, STACKING_SANTALUCIA)
```

## Requirements

- Python ≥ 3.10
- NumPy, Pandas, SciPy, Matplotlib
- ViennaRNA 2.7+ (for notebook 02, secondary structure analysis)

See `environment.yml` for the complete specification.

## Citation

If you use this code or data, please cite:

```bibtex
@misc{vilar2026mrna,
  author = {Vilar Sanchez, Jose Antonio},
  title = {Nearest-Neighbor Stacking Free Energy Profiles as a Complementary
           Dimension for mRNA Codon Optimization},
  year = {2026},
  publisher = {GitHub},
  url = {https://github.com/josevilar-qbioai/mrna-stacking-analysis}
}
```

## Related work

- [EnergyFingerprint](https://github.com/josevilar-qbioai/energyfingerprint) — Variant classification using thermodynamic mRNA profiles (DOI: [10.5281/zenodo.19831154](https://doi.org/10.5281/zenodo.19831154))
- SantaLucia (1998) — [doi:10.1073/pnas.95.4.1460](https://doi.org/10.1073/pnas.95.4.1460)
- LinearDesign (Zhang et al. 2023) — [doi:10.1038/s41586-023-06127-z](https://doi.org/10.1038/s41586-023-06127-z)

## Patent notice

The nearest-neighbor stacking thermodynamic profiling method used in this work is protected under Spanish Patent Application **P202630522** ("Método de huella termodinámica del mRNA", OEPM 2026). The code in this repository is released under the MIT License for academic and research purposes. Commercial use of the patented method may require a license from the patent holder.

## License

MIT License. See [LICENSE](LICENSE).

## Author

**Jose Antonio Vilar Sanchez**
- ORCID: [0009-0008-1057-4223](https://orcid.org/0009-0008-1057-4223)
- GitHub: [@josevilar-qbioai](https://github.com/josevilar-qbioai)
- Contact: info@qmetrika.xyz
