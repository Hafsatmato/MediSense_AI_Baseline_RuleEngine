# MediSense AI — Infant Malnutrition Risk-Flagging Baseline

## Project Purpose

MediSense AI is a mobile-first, offline-capable clinical decision-support tool designed to help
Community Health Extension Workers (CHEWs) and nurses in Nigerian primary health centers detect
early signs of acute malnutrition in children aged **6–59 months**.

The system is a **decision-support tool only**. It does not diagnose, prescribe treatment, or
replace the judgment of a qualified healthcare professional. All outputs are referral or
monitoring guidance.

## MVP Scope

**Fields required for the current classification:** `age_months`, `muac_cm`, `oedema`
**Fields collected for future/context use, never block classification:** `sex`, `weight_kg`, `height_cm`

This distinction was corrected in Week 6 after mentor review identified that the data dictionary
listed `sex` as required while the code never enforced it, and that implausible weight/height
could be handled in ways that suggested they mattered to classification when they do not.

- **Output:** Risk category (Normal / MAM / SAM), referral guidance, an `outcome_type`
  (`Classified` / `Re_Measure_Required` / `Clinical_Review_Required` / `Unsupported_By_MVP`),
  a `manual_review` flag, and a `context_notes` list for informational-only issues with
  sex/weight/height.
- **Uses only MUAC and oedema** for classification. Weight-for-height Z-score (WHZ) is
  intentionally **not implemented** — kept out of scope per mentor guidance until the current
  baseline is fully validated.
- Supported age range: **6–59 months**. Ages outside this range return `Unsupported_By_MVP`.

## Folder Structure

```
MediSense_AI_Baseline_RuleEngine/
├── Hafsat_Week5_MediSenseAI_Notebook.ipynb   # Baseline (v1): 19 test cases
├── Hafsat_Week5_MediSenseAI.docx             # Week 5 tested-baseline document
├── Hafsat_Week6_MediSenseAI_Notebook.ipynb   # Corrected engine (v3): 46 test cases
├── Hafsat_Week6_MediSenseAI.docx             # Week 6 robustness & consistency document
└── README.md                                  # This file
```

## Installation

```bash
pip install pandas
```

## Running the Project

Run `Hafsat_Week6_MediSenseAI_Notebook.ipynb` in Jupyter/JupyterLab/VS Code — it contains the
current, corrected engine (v3) and the full 46-case test suite in one place.

## Version History

- **v1 (Week 5):** Deterministic MUAC + oedema rule engine, 19 test cases
- **v2 (Week 6 draft, superseded):** Made `sex` strictly required — this was a **mistake**,
  identified and reversed after mentor review
- **v3 (Week 6, current):** Corrects the required/context field inconsistency, replaces one
  generic manual-review flag with three explicit outcome types, reframes the ±0.1cm boundary
  rule as a system-design safeguard rather than a clinical standard, and expands testing to
  46 cases

## Three Levels of Validation

This is the distinction the project must now maintain explicitly, per mentor guidance:

- **Level 1 — Logic validation (current status: done for this baseline).** Does the code
  implement the intended thresholds and safety rules correctly? The 46-case test suite
  demonstrates that it does. **This is evidence of correct implementation, not of clinical
  accuracy.**
- **Level 2 — Expert validation (current status: not yet done — the next milestone).** Does a
  qualified pediatrician or licensed clinical nutrition specialist agree with the
  classifications, escalation logic, and wording? A review package has been prepared (see
  `Hafsat_Week6_MediSenseAI.docx`, Section 7) but has not yet been reviewed by anyone.
- **Level 3 — Real-world validation (current status: not started).** How well does the tool
  agree with qualified clinical assessment on real, appropriately governed, representative
  cases? Requires clinical, ethical, and data-governance arrangements not yet in place.

**Do not interpret the 46/46 test pass rate as clinical accuracy. It is Level 1 evidence only.**

## Documented Manual-Review / Outcome Triggers

| Trigger | Outcome Type |
|---|---|
| Required field unparseable/wrong type | `Re_Measure_Required` |
| MUAC plausible only as a mm-instead-of-cm entry | `Re_Measure_Required` |
| MUAC numerically implausible (negative, zero, >25cm) | `Re_Measure_Required` |
| Required field missing | `Clinical_Review_Required` |
| Age outside 6–59 months | `Unsupported_By_MVP` |
| MUAC within ±0.1cm of a threshold | `Classified` + `manual_review=True` |
| Oedema present | `Classified` (Severe, safety override) |
| Invalid/missing sex, weight, or height | `Classified` + `context_notes` entry (never blocks) |

## The ±0.1cm Boundary Rule — A System-Design Safeguard, Not a Clinical Standard

MUAC tapes are read by eye in the field, often under time pressure. A ±0.1cm reading error is
realistic and could change a classification. Rather than silently trusting a borderline reading,
the system flags it for human double-checking. **This margin has not been clinically validated**
and is a placeholder pending Level 2 expert review, which should confirm whether 0.1cm is
appropriate, whether a wider margin is preferable, or whether a different rule should replace it.

## Known Limitations

- Not yet validated against real, labelled clinical data (Level 3)
- Not yet reviewed by a qualified healthcare professional (Level 2)
- Does not implement weight-for-height Z-score (WHZ) — MUAC + oedema only, intentionally
- No unit-conversion logic — a likely mm-instead-of-cm entry is flagged, not auto-corrected
- The ±0.1cm boundary margin is an unvalidated design choice, not a clinical standard

## Next Development Step

Obtain Level 2 expert review using the clinical-validator package in
`Hafsat_Week6_MediSenseAI.docx` (Section 7). Do not add machine learning, new features, or WHZ
until this baseline has been reviewed and any resulting feedback incorporated.

## Safety & Professional-Use Disclaimer

**This tool is a decision-support aid only. It does not diagnose or prescribe treatment.**
All classification thresholds, the boundary safeguard, and referral guidance in this repository
must be reviewed and approved by a **qualified pediatrician or licensed clinical nutrition
specialist** before any use in a real screening context. A trained healthcare worker must
confirm every classification before acting on it.
