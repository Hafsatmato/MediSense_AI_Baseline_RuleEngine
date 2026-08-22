# MediSense AI — Infant Malnutrition Risk-Flagging Baseline

## Project Purpose

MediSense AI is a mobile-first, offline-capable clinical decision-support tool designed to help
Community Health Extension Workers (CHEWs) and nurses in Nigerian primary health centers detect
early signs of acute malnutrition in children aged **6–59 months**.

The system is a **decision-support tool only**. It does not diagnose, prescribe treatment, or
replace the judgment of a qualified healthcare professional. All outputs are referral or
monitoring guidance.

## Repository Structure

```
MediSense_AI_Baseline_RuleEngine/
├── notebooks/
│   ├── Hafsat_Week5_MediSenseAI_Notebook.ipynb   # v1 baseline (archived - superseded)
│   └── Hafsat_Week6_MediSenseAI_Notebook.ipynb   # v3 CURRENT implementation + 46 test cases
├── docs/
│   ├── Hafsat_Week5_MediSenseAI.docx             # Week 5 tested-baseline document (archived)
│   └── Hafsat_Week6_MediSenseAI.docx             # Week 6 robustness & consistency document (CURRENT)
├── tests/
│   └── results_v3.csv                             # Exported results of the current 46-case suite
├── clinical_validation/
│   ├── clinical_validator_review_package.md       # Package prepared for expert (Level 2) review
│   └── rules_traceability_table.md                # Rule-to-source traceability (see below)
└── README.md                                       # This file - always describes the CURRENT system
```

_(If your repository is currently flat rather than organized into these folders, that
reorganization is the next housekeeping step - see Known Limitations.)_

## MVP Scope — Current Implementation (v3)

**Fields required for the current classification:** `age_months`, `muac_cm`, `oedema`
**Fields collected for future/context use, never block classification:** `sex`, `weight_kg`, `height_cm`

- **Output:** Risk category (Normal / MAM / SAM), referral guidance, an `outcome_type`
  (`Classified` / `Re_Measure_Required` / `Clinical_Review_Required` / `Unsupported_By_MVP`),
  a `manual_review` flag, and a `context_notes` list for informational-only issues with
  sex/weight/height.
- **Uses only MUAC and oedema** for classification. Weight-for-height Z-score (WHZ) is
  intentionally **not implemented** — kept out of scope until the current baseline is fully
  validated.
- Supported age range: **6–59 months**. Ages outside this range return `Unsupported_By_MVP`.
- Oedema accepts flexible real-world entry formats (`True`/`False`, `"yes"`/`"no"`, `1`/`0`).
- A batch-level duplicate patient ID check is available (`check_duplicate_patient_ids()`).

## Installation

```bash
pip install pandas
```

## Running the Project

Run **`notebooks/Hafsat_Week6_MediSenseAI_Notebook.ipynb`** — it contains the current engine (v3)
and the full 46-case test suite in one place. The Week 5 notebook is kept only for historical
reference and should not be treated as the current implementation.

## Documented Manual-Review / Outcome Triggers

| Trigger                                              | Outcome Type                                        |
| ---------------------------------------------------- | --------------------------------------------------- |
| Required field unparseable/wrong type                | `Re_Measure_Required`                               |
| MUAC plausible only as a mm-instead-of-cm entry      | `Re_Measure_Required`                               |
| MUAC numerically implausible (negative, zero, >25cm) | `Re_Measure_Required`                               |
| Required field missing                               | `Clinical_Review_Required`                          |
| Age outside 6–59 months                              | `Unsupported_By_MVP`                                |
| MUAC within ±0.1cm of a threshold                    | `Classified` + `manual_review=True`                 |
| Oedema present                                       | `Classified` (Severe, safety override)              |
| Invalid/missing sex, weight, or height               | `Classified` + `context_notes` entry (never blocks) |

## Rules Traceability Table

| Rule ID | Rule                                     | Source                                                            | System Behaviour                                | Expert Validated? |
| ------- | ---------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------- | ----------------- |
| R01     | MUAC < 11.5 cm                           | WHO MUAC screening standard                                       | Classify as SAM                                 | Pending           |
| R02     | MUAC 11.5–12.4 cm                        | WHO MUAC screening standard                                       | Classify as MAM                                 | Pending           |
| R03     | MUAC ≥ 12.5 cm                           | WHO MUAC screening standard                                       | Classify as Normal                              | Pending           |
| R04     | Bilateral oedema present                 | WHO clinical danger sign                                          | Automatic SAM override                          | Pending           |
| R05     | MUAC within ±0.1cm of R01/R02 boundary   | Project safeguard (NOT a WHO rule)                                | Flag for mandatory manual review                | Pending           |
| R06     | MUAC value in 50–250 range               | Project heuristic (likely mm-as-cm entry)                         | Flag as possible unit error, request re-entry   | Pending           |
| R07     | Age outside 6–59 months                  | Project MVP scope decision                                        | Return Unsupported_By_MVP, non-referral wording | Pending           |
| R08     | Required field missing (age/MUAC/oedema) | Project data-completeness rule                                    | Return Clinical_Review_Required                 | Pending           |
| R09     | sex/weight/height invalid or missing     | Project scope decision (context-only, not used in classification) | Log as context note, never blocks               | Pending           |

A full copy of this table also lives in `clinical_validation/rules_traceability_table.md` for
the expert reviewer to annotate directly.

## Three Levels of Validation

- **Level 1 — Logic validation (current status: done for v3).** Does the code implement the
  intended thresholds and safety rules correctly? The 46-case test suite demonstrates that it
  does. **This is evidence of correct implementation, not of clinical accuracy.**
- **Level 2 — Expert validation (current status: not yet done — the next milestone).** Does a
  qualified pediatrician or licensed clinical nutrition specialist agree with the
  classifications, escalation logic, and wording? A structured review package is prepared in
  `clinical_validation/clinical_validator_review_package.md` but has not yet been reviewed.
- **Level 3 — Real-world validation (current status: not started).** How well does the tool
  agree with qualified clinical assessment on real, appropriately governed, representative
  cases? Requires clinical, ethical, and data-governance arrangements not yet in place.

**Do not interpret the 46/46 test pass rate as clinical accuracy. It is Level 1 evidence only.**

## The ±0.1cm Boundary Rule — A System-Design Safeguard, Not a Clinical Standard

MUAC tapes are read by eye in the field, often under time pressure. A ±0.1cm reading error is
realistic and could change a classification. Rather than silently trusting a borderline reading,
the system flags it for human double-checking. **This margin has not been clinically validated**
and is a placeholder pending Level 2 expert review (see R05 in the traceability table above).
If the reviewing expert recommends a different margin, mandatory repeat measurement, or removing
the rule entirely, the implementation will follow their guidance rather than preserving the
current rule simply because tests currently pass against it.

## Version History

- **v1 (Week 5):** Deterministic MUAC + oedema rule engine, 19 test cases
- **v2 (Week 6 internal draft, superseded):** Briefly made `sex` strictly required — identified
  as a mistake and reversed before submission
- **v3 (Week 6, current):** Corrects the required/context field inconsistency, replaces the
  generic manual-review flag with three explicit outcome types, reframes the ±0.1cm boundary
  rule as a system-design safeguard, and expands testing to 46 cases

## Known Limitations

- Not yet validated against real, labelled clinical data (Level 3)
- Not yet reviewed by a qualified healthcare professional (Level 2)
- Does not implement weight-for-height Z-score (WHZ) — MUAC + oedema only, intentionally
- No unit-conversion logic — a likely mm-instead-of-cm entry is flagged, not auto-corrected
- The ±0.1cm boundary margin is an unvalidated design choice, not a clinical standard
- Repository folder structure (notebooks/docs/tests/clinical_validation) is the target
  organization; older submissions may still need to be physically moved into these folders
- No usability testing has been done yet with actual CHEWs/nurses on fictional cases

## Next Development Step

1. Complete Level 2 expert review using the clinical-validator package, recording what the
   reviewer agreed with, disagreed with, recommended, and what was changed as a result
2. Update the rules traceability table's "Expert Validated?" column based on that review
3. Re-run the 46-case test suite after any clinically recommended rule changes
4. Run a small usability simulation with fictional cases (task completion, misunderstanding of
   outputs, time to complete screening, referral-message clarity)
5. Only after the above: consider a simple interface/demo layer

**Do not add machine learning or new features before Level 2 review is complete.** The rules
engine is appropriate because the MVP is based on explicit, known clinical thresholds - a
statistical model would only be justified by a specific problem transparent rules cannot handle,
not by a desire to make the project sound more sophisticated.

## Safety & Professional-Use Disclaimer

**This tool is a decision-support aid only. It does not diagnose or prescribe treatment.**
All classification thresholds, the boundary safeguard, and referral guidance in this repository
must be reviewed and approved by a **qualified pediatrician or licensed clinical nutrition
specialist** before any use in a real screening context. A trained healthcare worker must
confirm every classification before acting on it.
