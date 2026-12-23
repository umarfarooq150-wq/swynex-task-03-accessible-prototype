# SWYNEX Technologies - Task 03: Prototype Accessible Screens

## Overview

Interactive low/mid-fidelity prototype for a simulated fintech onboarding flow (`390 × 844` mobile baseline), built with readable contrast, clear focus/keyboard flow, and synthetic-only practice data.

## Inputs & Reference Files

* `practice-data.csv` (untouched input: 24 synthetic records)

* `data-dictionary.csv` (untouched schema: `persona_id`, `goal`, `barrier`, `task`, `success_metric`)

* `validation-template-task03.csv` (validation cases `T01–T03` with expected results, observed results, status, and evidence notes)

## Tools & Setup

* **Design / Prototyping:** Figma (view-only prototype link: `[https://www.figma.com/proto/jwfuMUe0GJmqUCFZBlPe82/desing-by-yumna?node-id=739-1430&t=S3S6evAcz2wQRzqE-1]`

* **Accessibility Checks:** Contrast verification + keyboard navigation flow (`Tab`, `Shift+Tab`, `Enter`, `Esc`)

* **Workflow:** Original inputs kept untouched; working prototype and validation log stored separately in this repository.

## Key Accessibility & Flow Decisions

* **Readable Contrast:** Maintained clear text/control contrast and distinct active vs. error states.

* **Keyboard Flow:** Logical tab order across `Consent` → `Inputs` (`persona_id`, `goal`, `barrier`, `task`, `success_metric`) → `Error_State` (recovery flow).

* **Explicit Validation:** Missing or invalid inputs (such as blank required fields or `1234-BANK-CARD`) surface visible inline errors rather than silently replacing values.

* **Responsive Setup:** Consistent mobile frame sizing with Auto Layout and vertical stacking to prevent text overlap.

## Assumptions & Limitations

* Fictional practice case only; no real user research, production systems, or live accounts were used.

* Interactive prototype behavior reflects simulated flows and manual/screenshot/video evidence rather than automated end-to-end backend testing.

## Verification Checklist

* \[ \] View-only Figma prototype link opens in an incognito window

* \[ \] Contrast, keyboard-flow, and `T01–T03` screenshots/video attached

* \[ \] No passwords, API keys, or real personal/customer records included