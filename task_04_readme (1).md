# SWYNEX Technologies — Task 04: Run Usability Evaluation

## Overview

Usability evaluation of the simulated fintech onboarding prototype from **Task 03** (`Consent` → `Inputs` → `Error_State`). Covers simulated scenarios (`T01–T03`), documented usability issues, and prioritized fixes.

## Inputs & Deliverables

* `practice-data.csv` — untouched input (24 synthetic records)

* `data-dictionary.csv` — untouched schema (`persona_id`, `goal`, `barrier`, `task`, `success_metric`)

* `usability-findings.md` — simulated scenarios, observed friction, severity, and documented fixes

* `validation-template-task04.csv` — validation log (`T01` normal, `T02` empty/missing, `T03` constraint violation)

* **Task 03 Baseline Repo:** `https://github.com/umarfarooq150-wq/swynex-task-03-accessible-prototype/tree/main`

* **Figma Prototype Link:** `[https://www.figma.com/design/jwfuMUe0GJmqUCFZBlPe82/desing-by-yumna?node-id=739-1430&t=S3S6evAcz2wQRzqE-1]`

## Tools & Steps

1. Reused Task 03 accessible prototype (`390 × 844` baseline) and kept original CSV inputs untouched.

2. Ran three simulated usability scenarios:

   * **T01 (Normal):** `PERSONA-0001` complete flow check

   * **T02 (Empty/Missing):** Blank required field (`Barrier`) error + non-silent handling

   * **T03 (Constraint Violation):** Invalid `Persona_id` (`1234-BANK-CARD`) recovery check

3. Recorded observed friction, severity, and concrete fixes in `usability-findings.md` and `validation-template-task04.csv`.

## Assumptions & Limitations

* Fictional practice case using synthetic data only; no real user research, live accounts, or production systems were used.

* Findings are based on simulated walkthroughs, Figma prototype inspection, and screenshot/video evidence rather than moderated live-user sessions.

## Verification Checklist

* \[ \] Public repo opens in an incognito window

* \[ \] `usability-findings.md`, `validation-template-task04.csv`, and untouched CSVs are present

* \[ \] Evidence screenshots/video references match `T01–T03`

* \[ \] No passwords, API keys, or real personal/customer data included