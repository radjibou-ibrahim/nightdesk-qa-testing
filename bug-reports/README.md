# Defect Register – NightDesk

Only confirmed, reproducible issues should be labelled as defects. Keep observations separate until the expected behaviour and reproduction are clear.

## Current defect candidates

### ND-BUG-001 – Alert ID mismatch in global command instructions

- **Status:** Observed; needs re-test
- **Suggested severity:** Minor
- **Suggested priority:** Medium
- **Observation:** During a run where the active alert was #14, some global/help instructions displayed command examples using #12, while the alert-specific instruction referenced #14. A command using the wrong ID was rejected as belonging to another trainee; the correct ID worked.
- **Expected:** Instructions should reference the active alert ID or clearly state that the user must copy the ID from the alert.
- **Impact:** User confusion and avoidable rejected commands.
- **Evidence:** Relevant sandbox screenshots from the 2026-12-14 session. Add approved, redacted images under `test-evidence/screenshots/`.

### ND-BUG-002 – Incomplete German translation of quotation

- **Status:** Observed; needs re-test and language review
- **Suggested severity:** Major
- **Suggested priority:** High
- **Observation:** In the German buyer scenario, the greeting/introduction appeared in German while product/price, production and payment details remained in English.
- **Expected:** The full customer-facing message should follow the selected language, except for terms intentionally retained in their standard form.
- **Impact:** Reduced clarity and professionalism for the buyer.
- **Verification needed:** Have a fluent German reviewer assess the complete message and distinguish intentional technical terms from untranslated prose.

### ND-BUG-003 – AI JSON parsing error during enquiry processing

- **Status:** Observed intermittently; needs re-test
- **Suggested severity:** Major
- **Suggested priority:** High
- **Observation:** The interface displayed an AI parsing error: “Expected double-quoted property name in JSON…” and indicated fallback behaviour. This was observed during a suspicious bank-account-change scenario. A later MOQ scenario also showed AI unavailability/fallback messaging.
- **Expected:** AI output should be parsed reliably; if processing fails, the user should receive a clear and safe fallback without losing the enquiry.
- **Impact:** AI-assisted processing unavailable for affected runs; reliance on fallback rules.
- **Verification needed:** Repeat the same scenario and record frequency, exact error text, whether the message is retained, and whether safety rules remain active.

## Observations – not yet confirmed defects

- A customs draft appeared to contain a time earlier than the displayed alert time; timezone and fixture semantics need confirmation.
- The general status showed “Waiting for you: 4” and “Alerts: 0”; the LIST command returned four pending items. The meaning of the separate counters needs clarification.
- Two similar alerts appeared for the same buyer/product/quantity; they may represent distinct workflow events rather than duplicates.
- A follow-up-question checklist said some questions were unanswered even though related details appeared elsewhere in the draft.
- A below-MOQ quotation displayed a calculated FOB total; clarify whether this is an indicative price, sample price or an exception quote.

## Severity guidance

- **Critical:** broad system failure, data exposure, or severe unsafe financial behaviour.
- **Major:** important workflow or business function fails, or customer-facing information is materially misleading.
- **Minor:** limited impact, confusing display or workaround available.
- **Trivial:** cosmetic issue with negligible user impact.

Severity and priority are provisional until impact and reproducibility are confirmed.
