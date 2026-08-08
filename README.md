# MediSense AI — Infant Malnutrition Risk-Flagging Baseline

## Project Purpose

MediSense AI is a mobile-first, offline-capable clinical decision-support tool designed to help
Community Health Extension Workers (CHEWs) and nurses in Nigerian primary health centers detect
early signs of acute malnutrition in children aged **6–59 months**.

The system is a **decision-support tool only**. It does not diagnose, prescribe treatment, or
replace the judgment of a qualified healthcare professional. All outputs are referral or
monitoring guidance.

## MVP Scope

- **Input:** age (months), sex, weight (kg), height/length (cm), Mid-Upper Arm Circumference —
  MUAC (cm), bilateral pitting oedema (yes/no)
- **Output:** Risk category (Normal / Moderate Acute Malnutrition / Severe Acute Malnutrition),
  referral guidance, and a flag indicating whether manual clinical review is required
- **Current baseline uses only MUAC and oedema.** Weight-for-height Z-score (WHZ) is **not**
  implemented in this version — it is a planned future enhancement.
- Supported age range: **6–59 months** (WHO MUAC-screening standard). Ages outside this range
  are flagged "Not Applicable."

## Folder Structure

```
MediSense_AI_Baseline_RuleEngine/
├── Hafsat_Week5_MediSenseAI_Notebook.ipynb   # Rule engine implementation + test cases
├── Hafsat_Week5_MediSenseAI.docx             # Full Week 5 submission document
└── README.md                                  # This file
```

## Installation

Requirements:
- Python 3.9+
- pandas

```bash
pip install pandas
```

No other external dependencies are required — the rule engine uses only Python's standard
library plus pandas for displaying results in tabular form.

## Running the Project

1. Open `Hafsat_Week5_MediSenseAI_Notebook.ipynb` in Jupyter Notebook, JupyterLab, or VS Code.
2. Run all cells in order.
3. The final cells will display a results table (`results_df`) showing the classification output
   for all 18 test cases.

## Data / Knowledge Source

This baseline does not use a trained ML model, so there is no training dataset. Instead, it
implements clinical threshold rules from the **WHO Child Growth Standards** (MUAC-for-age and
weight-for-height reference tables, 0–59 months), publicly available at
https://www.who.int/tools/child-growth-standards.

**Known limitation:** these are global reference standards, not Nigeria-specific data. The
baseline has not yet been validated against a real, labelled clinical dataset.

## Baseline Method

A deterministic rule-based decision engine, applied in this order:

1. **Validity checks** — age range, oedema status present, plausible measurement values
2. **Oedema override** — oedema present → automatically classified Severe
3. **MUAC classification** — MUAC < 11.5cm = Severe; 11.5–12.4cm = Moderate; ≥12.5cm = Normal
4. **Boundary safety flag** — MUAC within 0.1cm of a threshold → flagged for mandatory manual review

## Evaluation Results

18 test cases were run covering normal, boundary (immediately below/at/above both thresholds),
missing-value, invalid, and unsupported-scope inputs.

- **Test pass rate:** 18/18 (100%)
- **Boundary handling:** all 6 near-threshold cases correctly classified and flagged
- **Missing-data handling:** all missing-value cases correctly blocked rather than guessed
- **Invalid-input handling:** all invalid cases correctly rejected or flagged
- **Safety override:** oedema case correctly overrode an otherwise-Normal MUAC reading

Since this is a rule engine rather than a trained statistical model, traditional ML metrics
(precision/recall/F1) are not yet applicable. Once a labelled clinical dataset is available,
planned metrics include: sensitivity/recall for SAM detection, false-negative rate for SAM, and
expert agreement rate against a clinician's manual classification.

See the notebook and the full submission document for the complete test case table.

## Known Limitations

- Not yet validated against real, labelled clinical data
- Does not implement weight-for-height Z-score (WHZ) — MUAC + oedema only
- No unit-conversion logic — implausible values are flagged, not auto-corrected
- Sex is validated for data quality but not currently used in classification logic
- Not yet reviewed by a qualified healthcare professional

## Safety & Professional-Use Disclaimer

**This tool is a decision-support aid only. It does not diagnose or prescribe treatment.**
All classification thresholds and referral guidance in this repository must be reviewed and
approved by a **qualified pediatrician or licensed clinical nutrition specialist** before any
use in a real screening context. A trained healthcare worker must confirm every classification
before acting on it.
