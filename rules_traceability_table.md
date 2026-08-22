# MediSense AI — Rules Traceability Table

This table maps every classification and safety rule in the current baseline (v3) to its source,
its exact system behaviour, and its expert validation status. It should be updated whenever a
rule changes or after any Level 2 expert review.

| Rule ID | Rule | Source | System Behaviour | Expert Validated? |
|---|---|---|---|---|
| R01 | MUAC < 11.5 cm | WHO MUAC screening standard | Classify as Severe Acute Malnutrition (SAM) | Pending |
| R02 | MUAC 11.5–12.4 cm | WHO MUAC screening standard | Classify as Moderate Acute Malnutrition (MAM) | Pending |
| R03 | MUAC ≥ 12.5 cm | WHO MUAC screening standard | Classify as Normal | Pending |
| R04 | Bilateral oedema present | WHO clinical danger sign | Automatic SAM override, regardless of MUAC | Pending |
| R05 | MUAC within ±0.1cm of the 11.5 or 12.5 threshold | Project safeguard (NOT a WHO rule - unvalidated) | Flag for mandatory manual review, in addition to classification | Pending |
| R06 | MUAC value between 50–250 (implausible in cm) | Project heuristic (likely mm-as-cm data-entry error) | Flag as possible unit error, request re-entry in cm | Pending |
| R07 | Age outside 6–59 months | Project MVP scope decision | Return `Unsupported_By_MVP`; wording explicitly avoids referral language | Pending |
| R08 | Required field (age/MUAC/oedema) missing | Project data-completeness rule | Return `Clinical_Review_Required` | Pending |
| R09 | Required field (age/MUAC/oedema) malformed/wrong type | Project data-quality rule | Return `Re_Measure_Required` | Pending |
| R10 | `sex`, `weight_kg`, or `height_cm` invalid, missing, or implausible | Project scope decision — these fields are collected for future use but not used in current classification | Logged as a `context_notes` entry only; never blocks or changes the outcome | Pending |
| R11 | MUAC numerically implausible (negative, zero, or >25cm, excluding the R06 unit-error range) | Project plausibility check | Return `Re_Measure_Required` | Pending |

## Notes for the Reviewer

- Rules **R01–R04** originate from WHO clinical standards and represent the core classification
  logic. These are the highest-priority rules for expert confirmation.
- Rules **R05, R06, R09, R10, R11** are **engineering/system-design decisions**, not clinical
  standards. They exist to make the system fail safely and consistently, but their exact
  parameters (e.g. the 0.1cm margin in R05, the 50–250 range in R06) have not been clinically
  validated and may need adjustment based on expert feedback.
- Rules **R07, R08** define the system's scope boundaries and are primarily project-management
  decisions, but the reviewer's input on whether 6–59 months is the right supported range (R07)
  is still valuable.
- Once a rule is reviewed, update the **Expert Validated?** column with one of:
  `Confirmed`, `Confirmed with changes` (describe the change), or `Rejected` (describe the
  recommended alternative and update the engine accordingly), plus the reviewer's name and date.
