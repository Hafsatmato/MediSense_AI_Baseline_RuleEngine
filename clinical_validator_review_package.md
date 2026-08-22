# MediSense AI — Clinical Validator Review Package

**Purpose:** This package is for a qualified pediatrician or licensed clinical nutrition
specialist to review the MediSense AI baseline decision-support logic (Level 2 validation).
It is not a request for general feedback ("is this okay?") — it asks specific, structured
questions so the reviewer's agreement, disagreement, and recommendations can be documented and
acted on.

---

## 1. System Overview (for the reviewer)

- **Purpose:** Decision-support tool for Community Health Extension Workers (CHEWs) and nurses
  screening children aged 6–59 months for acute malnutrition risk
- **What it does:** Takes MUAC (Mid-Upper Arm Circumference) and bilateral oedema status, applies
  WHO-based thresholds, and returns a risk category plus referral guidance
- **What it explicitly does NOT do:** Diagnose, prescribe treatment, replace clinical judgment,
  or use weight-for-height Z-score (WHZ is intentionally out of scope for this version)
- **Intended deployment context:** Primary health centers and rural outreach clinics, often with
  limited connectivity and time pressure during screening

## 2. Classification Rules Under Review

| Rule ID | Rule | Current System Behaviour |
|---|---|---|
| R01 | MUAC < 11.5 cm | Classified as Severe Acute Malnutrition (SAM) |
| R02 | MUAC 11.5–12.4 cm | Classified as Moderate Acute Malnutrition (MAM) |
| R03 | MUAC ≥ 12.5 cm | Classified as Normal |
| R04 | Bilateral oedema present | Automatic SAM override, regardless of MUAC |
| R05 | MUAC within ±0.1cm of the 11.5 or 12.5 threshold | Flagged for mandatory manual review (in addition to its classification) |
| R06 | MUAC value between 50–250 (implausible in cm) | Flagged as a likely mm-instead-of-cm entry error |

## 3. Referral Wording Under Review

| Outcome | Current Wording |
|---|---|
| SAM (via MUAC) | "MUAC below severe threshold - refer urgently to a qualified healthcare facility for assessment." |
| SAM (via oedema) | "Bilateral oedema present - refer urgently to a qualified healthcare facility for assessment." |
| MAM | "MUAC in moderate range - refer to a healthcare worker for follow-up assessment within 2 weeks." |
| Normal | "MUAC in normal range - continue routine growth monitoring at next scheduled visit." |
| Unsupported by MVP (age out of range) | "This child's age is outside the range this tool currently supports (6-59 months). This is NOT a malnutrition referral - please use the standard age-appropriate growth monitoring protocol for this child instead." |

## 4. Structured Questions for the Reviewer

Please answer each question directly. Space is provided for agreement/disagreement and
recommendations.

**Q1. Are the MUAC thresholds (R01–R03) appropriate for this population and context?**
- [ ] Agree as-is
- [ ] Disagree — recommended change: _______________________
- Comments:

**Q2. Is the oedema override rule (R04) clinically appropriate as an automatic override, with no exceptions?**
- [ ] Agree as-is
- [ ] Disagree — recommended change: _______________________
- Comments:

**Q3. Is the ±0.1cm boundary margin (R05) appropriate? Should it be wider, narrower, replaced with mandatory repeat measurement, or removed?**
- [ ] 0.1cm is appropriate
- [ ] Recommend a different margin: _______________________
- [ ] Recommend mandatory repeat measurement instead of/in addition to flagging
- [ ] Recommend removing this rule
- Comments:

**Q4. Is the referral wording (Section 3) clear and clinically appropriate for a CHEW/nurse to act on without misinterpretation?**
- [ ] Agree as-is
- [ ] Disagree — recommended change: _______________________
- Comments:

**Q5. Are the distinctions among `Re_Measure_Required`, `Clinical_Review_Required`, and `Unsupported_By_MVP` clinically sensible, or do any of these need to be merged, split, or renamed?**
- [ ] Agree as-is
- [ ] Disagree — recommended change: _______________________
- Comments:

**Q6. Are there any assumptions about frontline workflow (e.g. how/when MUAC is measured, who performs the screening, what happens after a referral) that seem unrealistic or unsafe?**
- Comments:

**Q7. Is excluding weight-for-height Z-score (WHZ) from this version acceptable for now, or does its absence create a safety gap that should be prioritized sooner?**
- [ ] Acceptable to exclude for now
- [ ] Should be prioritized sooner — reason: _______________________
- Comments:

**Q8. Any other risks, gaps, or recommendations not covered by the questions above?**
- Comments:

## 5. Record of Reviewer Response (to be completed after review)

| Item | Reviewer's Position | Action Taken |
|---|---|---|
| Q1 - MUAC thresholds | _pending review_ | _pending_ |
| Q2 - Oedema override | _pending review_ | _pending_ |
| Q3 - Boundary margin | _pending review_ | _pending_ |
| Q4 - Referral wording | _pending review_ | _pending_ |
| Q5 - Outcome categories | _pending review_ | _pending_ |
| Q6 - Workflow assumptions | _pending review_ | _pending_ |
| Q7 - WHZ exclusion | _pending review_ | _pending_ |
| Q8 - Other | _pending review_ | _pending_ |

**Reviewer name and credentials:** _____________________________
**Date of review:** _____________________________
**Follow-up review scheduled?** _____________________________

*This table should be updated with the reviewer's actual responses once Level 2 validation
takes place, and the corresponding rows in the rules traceability table
(`rules_traceability_table.md`) should have their "Expert Validated?" column updated accordingly.*
