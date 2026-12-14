# NightDesk – Exploratory QA Test Summary Report

**Tester:** Radjibou Ibrahim  
**Test date:** 2026-12-14  
**Environment:** Vendor-provided sandbox  
**Report status:** Exploratory session closed – findings remain subject to retest

## 1. Executive summary

A guided and exploratory manual test session exercised quotation generation, owner commands, MOQ handling, multilingual enquiries, fraud warnings, status/list commands, customs discrepancy presentation, emoji-heavy inputs and very large quantity handling. The tester ended the exploratory session on 2026-12-14.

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

The execution log contains 28 normalized scenario records (22 initial records plus 6 additional exploratory scenarios). Results include PASS, PARTIAL and FAIL; they should not be summarized as a single pass rate because several scenarios contain multiple assertions and some were only partially verified.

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

## 8. Final exploratory conclusion

The exploratory session is closed. The observed runs provide evidence that selected quotation, EDIT, duplicate-send protection, owner command and fraud-warning behaviours work in the tested examples. Candidate issues remain around command-ID guidance, German translation completeness, AI parsing/availability and consistency between generated drafts and follow-up checklists.

This report summarizes tested sandbox UI behaviour; it is not a full product audit or production release sign-off. Existing defect candidates have not all been independently reproduced during this final session. No severity or priority is confirmed. The suggested NO #32 check was not performed. Remediation verification requires a new authorized test cycle.


## 9. Additional exploratory results

- An emoji-heavy message produced an AI-aborted/unavailable fallback in one run; no reply was drafted.
- A separate enquiry with an emoji-heavy follow-up produced a quotation draft, but its checklist marked several details as unanswered although they appeared in the draft.
- EDIT without an alert ID displayed command guidance; EDIT #33 successfully sent custom text to the buyer-side sandbox.
- OK #33 after EDIT reported that the alert had already been sent and prevented a second send.
- “cing Cents million” was interpreted as 500 million and blocked as an unrealistically large order. The intended quantity remains ambiguous.

See the execution log for ND-TC-023 to ND-TC-028 and the defect register for open candidates.
