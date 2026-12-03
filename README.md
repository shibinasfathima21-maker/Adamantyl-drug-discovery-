# Adamantyl Drug Discovery - MSc Thesis + Cheminformatics

## Project 1: FSKP Drug Screener (Streamlit + RDKit)
Screens molecules for Lipinski drug-likeness and auto-saves results to Excel.

**Key Finding:** 2,4,8-trisubstituted adamantyl derivatives:
- F3: Drug-Like (MW 180.21, LogP 3.11)
- (CH3)3: Drug-Like (MW 178.32, LogP 4.00)
- I3: NOT Drug-Like (MW 513.93 > 500) - despite strongest hyperconjugation

## Project 2: ML Prediction of Cation Stability (Scikit-learn)
Built ML model on MSc thesis data (HOMO-LUMO, NBO, EDA, MESP).

- Linear Regression R2 = 0.19 (failed - non-linear effect)
- Random Forest R2 = 0.82 (after adding polarizability)
- Feature Importance: Pz Occupancy (0.33) > Atomic Number (0.28) > Polarizability (0.22) > Electronegativity (0.17)

**Conclusion:** Cieplak hyperconjugation (Pz occupancy) drives stability, confirmed by ML.

## MSc Thesis
2,4,8-Trisubstituted Adamantyl Cation: F, Cl, Br, I, CH3
Studied via DFT, NBO E(2), EDA, MESP, HOMO-LUMO Gap.
CH3 (5.80 eV) and F (5.64 eV) most kinetically stable.
I showed strongest orbital donation (EDA -799 kcal/mol).

## Tech Stack
Python, RDKit, Streamlit, Pandas, Scikit-learn, Matplotlib
