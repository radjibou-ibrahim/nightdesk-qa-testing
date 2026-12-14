# Test Plan – NightDesk

## 1. Document information

- Project: NightDesk
- Test type: Manual functional and exploratory testing
- Environment: Vendor-provided sandbox
- Status: Exploratory session closed; open findings require retest
- Tester: Radjibou Ibrahim
- Last updated: 2026-12-14

## 2. Objective

Assess selected user-facing workflows and identify defects or usability risks in NightDesk's handling of buyer enquiries, quotations, owner approvals, multilingual messages, business rules, fraud warnings, and operational commands.

## 3. Product context

NightDesk is presented as an AI-assisted enquiry-handling workflow for exporters. The sandbox owner stated that the test environment uses fictitious data, a separate database, and has no live WhatsApp connection or connection to business systems. Messages typed into the sandbox are processed by Google Gemini.

These statements are based on written confirmation from the project contact and have not been independently audited.

## 4. In scope

- Buyer message intake and alert creation
- Extraction of product, quantity, destination and Incoterm
- Arithmetic checks on displayed quotations
- Owner approval, rejection and editing commands
- Pending-alert listing and general status display
- MOQ validation and sample alternatives
- Translation and mixed-language handling
- Fraud-warning behaviour for bank-account change requests
- Customs document discrepancy presentation
- AI-unavailable / fallback behaviour
- Usability and consistency of instructions and alert identifiers

## 5. Out of scope

- Live WhatsApp delivery
- Real customer, exporter, CRM, payment or trade-portal integrations
- Penetration testing, infrastructure security assessment or source-code review
- Verification of real freight, insurance, customs or shipping data
- Load, stress and performance testing unless separately authorized
- Testing with personal, confidential or real financial information

## 6. Test approach

1. Understand the scenario and its business rules.
2. Record preconditions and the exact steps.
3. Execute one scenario at a time.
4. Compare actual behaviour with an explicit expected result.
5. Capture evidence without exposing access tokens or sensitive information.
6. Classify the result as PASS, FAIL, PARTIAL or BLOCKED.
7. Record defects separately from unconfirmed observations.
8. Re-test fixes only when a new build or confirmation is available.

## 7. Entry criteria

- Sandbox access is available.
- The tester has received permission to test the sandbox.
- Only fictitious data is used.
- The test scenario and expected outcome are sufficiently clear.

## 8. Exit criteria

The exploratory test cycle was closed on 2026-12-14. The following exit criteria were addressed:
- Planned scenarios have a recorded result or a documented reason they were not run.
- Defect candidates and unconfirmed observations are documented separately with available screenshot evidence. Reproducibility remains to be confirmed for open candidates.
- Unconfirmed observations are clearly labelled.
- An interim or final summary is prepared.
- Outstanding risks and limitations are communicated.

## 9. Risks and precautions

- AI responses may vary between runs.
- AI processing may be unavailable and trigger fallback rules.
- A plausible response is not proof that underlying business data is correct.
- Time-zone differences may affect displayed deadlines and timestamps.
- Public screenshots may expose a private sandbox URL or access token.
- No personal or confidential content should be submitted because messages are processed by Gemini.

## 10. Deliverables

- Test execution log
- Exploratory testing notes
- Defect reports
- Evidence screenshots, where publication is permitted
- QA test summary report
- Portfolio case study, subject to the project owner's permission and confidentiality requirements
