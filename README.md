# Adamantyl Drug Discovery - MSc Thesis + Cheminformatics

[![Python](https://img.shields.io/badge/Python-3.10-blue)]()
[![RDKit](https://img.shields.io/badge/RDKit-Cheminformatics-green)]()
[![Streamlit](https://img.shields.io/badge/Streamlit-Live_App-red)]()

Predicting drug-likeness and cation stability of 2,4,8-trisubstituted adamantyl derivatives using DFT + Machine Learning.

**Author:** Fathima Shibinas  | MSc Chemistry

## 🚀 Live Demo
**[👉 Click Here To Open Drug Screener App](https://drugscreenerpy-8xyccmxcdp82b4xiqcthok.streamlit.app/)**

---

## Part 1: Drug Screener (Streamlit + RDKit)

Screens molecules for Lipinski drug-likeness and auto-saves results to Excel.

**Key Finding:** 2,4,8-trisubstituted adamantyl derivatives:
- **F3:** Drug-Like (MW 180.21, LogP 3.11)
- **(CH3)3:** Drug-Like (MW 178.32, LogP 4.00)
- **I3:** NOT Drug-Like (MW 513.93 > 500) - despite strongest hyperconjugation

**Features:** Search by Name / SMILES, MW + LogP + Structure, Lipinski Filter, Excel Auto-Save

---

## Part 2: ML Prediction of Cation Stability (Scikit-learn)

Built ML model on MSc thesis data (HOMO-LUMO, NBO, EDA, MESP).

- Linear Regression R² = 0.19 (failed - non-linear effect)
- Random Forest R² = 0.82 (after adding polarizability)
- Feature Importance: Pz Occupancy (0.33) > Atomic Number (0.28) > Polarizability (0.22) > Electronegativity (0.17)

**Conclusion:** Cieplak hyperconjugation (Pz occupancy) drives stability, confirmed by ML.

---

## MSc Thesis

**2,4,8-Trisubstituted Adamantyl Cation: F, Cl, Br, I, CH3**
Studied via DFT, NBO E(2), EDA, MESP, HOMO-LUMO Gap.
- CH3 (5.80 eV) and F (5.64 eV) most kinetically stable.
- I showed strongest orbital donation (EDA -799 kcal/mol).


---

## 🚀 Part 3: Molecular Docking (NEW - CB-Dock2)

**Target:** Influenza M2 Proton Channel (PDB: 6BKK)
**Reference Drug:** Amantadine

### Results - My MSc Molecules vs Flu

| Molecule | Vina Score | Rank |
|---|---|---|
| F3-Adamantyl | -8.6 kcal/mol | 1st - BEST |
| Cl3-Adamantyl | -7.5 kcal/mol | 2nd - Tie |
| CH3-Adamantyl | -7.5 kcal/mol | 2nd - Tie |
| Amantadine | -7.0 kcal/mol | 4th |
| Br3-Adamantyl | -6.8 kcal/mol | 5th |
| I3-Adamantyl | -4.9 kcal/mol | 6th |

**Trend: F3 > Cl3 = CH3 > Amantadine > Br3 > I3**

### Key Finding
F3 derivative binds 1.6 kcal/mol STRONGER than commercial Amantadine. Small substituents fit M2 channel perfectly. Bulky halogens (Br, I) suffer steric hindrance. DFT stability matches docking affinity.

### Other Docking
- Curcumin vs COX-2 (4PH9): -9.0 kcal/mol
- Ibuprofen vs COX-2: -7.4 kcal/mol
- Paracetamol vs COX-2: -6.4 kcal/mol
  
## Tech Stack
Python, RDKit, Streamlit, Pandas, Scikit-learn, Matplotlib, CB-Dock2, AutoDock Vina, PyMOL, RCSB PDB, Gaussian (DFT)
