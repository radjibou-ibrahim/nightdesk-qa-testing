# NightDesk – Interim QA Test Summary Report

**Tester:** Radjibou Ibrahim  
**Test date:** 2026-12-14  
**Environment:** Vendor-provided sandbox  
**Report status:** Interim – exploratory testing continues

## 1. Executive summary

A guided manual test session exercised selected NightDesk workflows, including quotation generation, owner commands, MOQ handling, multilingual enquiries, fraud warnings, status/list commands and customs-document discrepancy presentation.

Several workflows behaved as expected in the observed runs. Issues were also observed in German translation completeness, command-ID guidance and intermittent AI parsing/fallback behaviour. These findings require re-testing before final severity and release recommendations are assigned.

## 2. Scope exercised

- Quotation and CIF/FOB display
- `OK`, `NO`, `EDIT`, `LIST`, `STATUS` and sandbox-disabled `PAUSE`
- MOQ and sample handling
- German and Persian/mixed-language scenarios
- Suspicious bank-account change request
- Customs document discrepancy presentation
- AI-unavailable fallback

## 3. Results

The execution log contains 22 normalized scenario records. Results include PASS, PARTIAL and FAIL; they should not be summarized as a single pass rate because several scenarios contain multiple assertions and some were only partially verified.

Observed strengths:
- Owner approval, rejection and custom editing worked in the tested examples.
- The system identified the below-MOQ quantity in the tested scenarios.
- A suspicious bank-account change request triggered a warning and no automatic reply was drafted in the observed run.
- LIST and STATUS commands returned information.
- Persian was selected as the reply language in the mixed-language scenario.

## 4. Defect candidates

1. **ND-BUG-001 – Alert ID mismatch in global command instructions.** Instructions displayed an ID that did not match the active alert in one observed run.
2. **ND-BUG-002 – Incomplete German translation.** Parts of a customer-facing quotation remained in English in the German scenario.
3. **ND-BUG-003 – AI JSON parsing error.** An AI parsing error and fallback behaviour were displayed in at least one observed scenario; intermittent recurrence needs confirmation.

See [Defect Register](../bug-reports/README.md).

## 5. Observations requiring clarification

- Whether a displayed FOB total for a below-MOQ quantity is indicative, an exception or a sample-related amount.
- Whether status counters represent different categories.
- Whether similar buyer alerts are separate workflow events or duplicates.
- Why the unanswered-question checklist may repeat details already present in a draft.
- Whether displayed deadlines use the same timezone as alert timestamps.

## 6. Limitations

- Testing was performed through the sandbox UI; no source code, server logs or database records were inspected.
- Freight, insurance, customs and document data were not independently verified against source records.
- Translation quality requires review by fluent speakers.
- The sandbox owner's statements about isolation and integrations were not independently audited.
- No penetration, load, stress or formal security testing was performed.

## 7. Recommendations

- Re-test the three defect candidates and record reproducibility.
- Review language consistency for complete customer-facing messages.
- Ensure command guidance always reflects the active alert ID.
- Improve resilience and user-facing messaging when AI parsing fails.
- Clarify the meaning of status counters and the treatment of below-MOQ quotations.
- Continue exploratory testing using the charters in this repository.

## 8. Conclusion

The session provides useful initial evidence of NightDesk's main workflows, but it is not a full product audit. A final QA conclusion should be issued only after exploratory testing, defect re-testing, and clarification of the open observations.
