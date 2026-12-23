# Usability Findings — SWYNEX Task 04: Run Usability Evaluation

## Context & Scope
* **Project:** Simulated fintech onboarding prototype (`Consent` → `Inputs` → `Error_State` recovery loop)
* **Baseline:** Task 03 accessible mobile prototype (`390 × 844` baseline) using synthetic data (`practice-data.csv`, 24 records; `data-dictionary.csv`, 5 fields: `persona_id`, `goal`, `barrier`, `task`, `success_metric`)
* **Method:** Simulated scenario walkthroughs (`T01–T03`) plus visual/interaction review of Figma Flow 1 and screen recording evidence.

## Scenario Results & Documented Fixes

### Issue 1 — Consent Checkbox Toggle Feedback (`T01` / Consent Screen)
* **Scenario:** User taps the agreement checkbox on `Practice Data Consent` before clicking `Continue`.
* **Observed Friction:** In the initial prototype recording (`00:00–00:08`), clicking the checkbox did not visually toggle to a checked (`✓`) state, making it unclear whether consent was registered.
* **Severity:** Medium
* **Fix Documented:** Wire the checkbox component instance inside the `Consent` frame with `On click → Change to` (Checked variant) so users receive immediate visual confirmation before proceeding.

### Issue 2 — Missing Explicit Recovery / Valid Path From Error State (`T02` / `T03`)
* **Scenario:** User submits an empty required field (`Barrier`) or an invalid value (`1234-BANK-CARD` in `Persona_id`) and lands on `Check Details` (`Error_State`).
* **Observed Friction:** While inline red borders and clear text warnings explain the errors, the primary bottom button still reads `Proceed` and needs a clear recovery route back to `Inputs` (or a valid confirmation state) so users know how to recover.
* **Severity:** High
* **Fix Documented:** Keep the `← Back` wire returning to `Inputs`, update/clarify the recovery CTA label (e.g., `Edit Details` / `Review & Fix`), and add a clean valid confirmation reference for `T01`.

### Issue 3 — Responsive Frame Size Alignment (`T01`–`T03`)
* **Scenario:** User navigates from `Inputs` to `Error_State`.
* **Observed Friction:** `Error_State` initially used a slightly different frame size (`440 × 956`) compared to the other mobile frames, creating visual jump risk across screens.
* **Severity:** Low
* **Fix Documented:** Match all three frames to a single mobile baseline width/height (`390 × 844`), apply Vertical Auto Layout (`Shift + A`), and set input rows to `Fill container` width + `Hug contents` height so inline errors expand cleanly without overlap.

## Summary & Hygiene
* All original reference files (`practice-data.csv`, `data-dictionary.csv`) remain untouched.
* No real personal records, passwords, or API keys were used; all inputs are labeled synthetic.