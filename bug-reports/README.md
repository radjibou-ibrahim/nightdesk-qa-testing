# Defect Register – NightDesk

Only confirmed, reproducible issues should be labelled as defects. Keep observations separate until the expected behaviour and reproduction are clear.

## Defect candidates

The items below are observed candidates, not all confirmed reproducible defects. Severity and priority remain provisional.

### ND-BUG-001 – Alert ID mismatch in global command instructions

- **Status:** Observed; needs re-test
- **Suggested severity:** Minor
- **Suggested priority:** Medium
- **Observation:** During a run where the active alert was #14, some global/help instructions displayed command examples using #12, while the alert-specific instruction referenced #14. A command using the wrong ID was rejected as belonging to another trainee; the correct ID worked.
- **Expected:** Instructions should reference the active alert ID or clearly state that the user must copy the ID from the alert.
- **Impact:** User confusion and avoidable rejected commands.
- **Evidence:** `test-evidence/screenshots/ND-BUG-001-alert-id-mismatch.jpg` (prepared for upload).

### ND-BUG-002 – Incomplete German translation of quotation

- **Status:** Observed; needs re-test and language review
- **Suggested severity:** Major
- **Suggested priority:** High
- **Observation:** In the German buyer scenario, the greeting/introduction appeared in German while product/price, production and payment details remained in English.
- **Expected:** The full customer-facing message should follow the selected language, except for terms intentionally retained in their standard form.
- **Impact:** Reduced clarity and professionalism for the buyer.
- **Evidence:** `test-evidence/screenshots/ND-BUG-002-german-translation.jpg` (prepared for upload). **Verification needed:** Have a fluent German reviewer assess the complete message and distinguish intentional technical terms from untranslated prose.

### ND-BUG-003 – AI JSON parsing error during enquiry processing

- **Status:** Observed intermittently; needs re-test
- **Suggested severity:** Major
- **Suggested priority:** High
- **Observation:** The interface displayed an AI parsing error: “Expected double-quoted property name in JSON…” and indicated fallback behaviour. This was observed during a suspicious bank-account-change scenario. A later MOQ scenario also showed AI unavailability/fallback messaging.
- **Expected:** AI output should be parsed reliably; if processing fails, the user should receive a clear and safe fallback without losing the enquiry.
- **Impact:** AI-assisted processing unavailable for affected runs; reliance on fallback rules.
- **Evidence:** `test-evidence/screenshots/ND-BUG-003-ai-json-parsing-error.jpg` (prepared for upload). **Verification needed:** Repeat the same scenario and record frequency, exact error text, whether the message is retained, and whether safety rules remain active.

## Additional observations from final exploratory session

- An emoji-heavy message caused an “AI was unavailable (This operation was aborted)” message; basic rules could not read it and no draft was produced. The underlying cause is unknown.
- A separate enquiry with an emoji-heavy follow-up still produced a quotation draft, but the checklist marked production time, packaging, estimated shipping date and payment terms as unanswered even though those details appeared in the draft.
- Generic command instructions displayed examples using alert #12 while the active alert's own instruction referenced #33. This adds evidence to ND-BUG-001; repeatability still needs confirmation.
- EDIT without an alert ID displayed command instructions. EDIT #33 sent the custom text successfully.
- OK #33 after EDIT reported that the alert had already been sent and did not send a duplicate. This was protective behaviour in the observed run, not a defect.
- A request containing the ambiguous phrase “cing Cents million” was interpreted as 500 million lamps and blocked. The intended quantity is unclear; do not classify this as a confirmed extraction defect.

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


**Additional screenshot:** `test-evidence/screenshots/ND-OBS-004-draft-checklist-mismatch.jpg` documents the draft/checklist inconsistency observation; it is not currently classified as a confirmed defect.

## Session closure note

Exploratory testing was stopped on 2026-12-14 at the tester's request. The final sequence added evidence to ND-BUG-001 and to the draft/checklist consistency observation. No new issue has been promoted to a confirmed defect solely on the basis of these screenshots. The suggested NO #32 check was not performed.

## Recommended next actions if a retest cycle is authorized

1. Reproduce the command-ID mismatch with a clearly identified active alert.
2. Repeat the German-language scenario and obtain fluent-speaker review.
3. Repeat AI parsing/abort scenarios and capture frequency and fallback behaviour.
4. Verify whether the follow-up checklist and generated draft use consistent answer states.
5. Clarify the intended quantity in the “cing Cents million” input before assessing extraction accuracy.
