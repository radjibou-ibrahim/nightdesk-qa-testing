# NightDesk – QA Testing Case Study

**Role:** QA Tester – Manual, Functional and Exploratory Testing  
**Product:** NightDesk – AI-assisted exporter enquiry workflow  
**Status:** Exploratory test session completed; findings documented

## Project overview

NightDesk is presented as an AI-assisted workflow that helps exporters handle buyer enquiries, prepare quotations and review suggested replies. The sandbox provides simulated buyer and owner interactions.

## My contribution

I conducted manual checks of selected workflows, including:
- Buyer enquiry interpretation and quotation presentation
- Owner approval, rejection and custom editing
- MOQ validation and sample alternatives
- German and Persian/mixed-language scenarios
- Fraud warnings for bank-account change requests
- Status and pending-alert commands
- Customs-related order/document discrepancy presentation
- AI fallback behaviour and emoji-heavy inputs
- Large-quantity interpretation and duplicate-send protection

I recorded observed results, identified defect candidates and prepared reproducible documentation.

## Key findings

- Owner commands worked in the tested approval, rejection and edit examples.
- The tested fraud scenario displayed a warning and did not draft an automatic reply.
- A German quotation contained a mixture of German and English text.
- Global command instructions displayed an alert ID that did not match the active alert in one observed run.
- AI parsing/availability fallback behaviour was observed and requires repeat testing.
- An emoji-heavy message produced an AI-aborted fallback in one run, while a separate emoji-heavy follow-up accompanied a generated draft.
- A follow-up checklist marked details as unanswered even though those details appeared in the draft.
- EDIT #33 sent custom text successfully; subsequent OK #33 reported that the alert had already been sent and prevented a duplicate send.
- A very large quantity phrase was interpreted as 500 million and blocked; the intended quantity was ambiguous.

## Deliverables

- Test plan
- Test execution log
- Exploratory test charters
- Defect register and bug report template
- Consolidated exploratory QA test summary

## Tools and methods

- Manual functional testing
- Exploratory testing
- Test scenario design
- Defect reporting
- Screenshot-based evidence review

## Important note

This case study summarizes the exploratory session completed on 2026-12-14. It remains subject to any future authorized retesting and product-owner clarification. Findings are based on the supplied sandbox and observed UI behaviour. It does not claim production testing, source-code review, penetration testing or independent verification of backend data. Publish this case study only within the scope authorized by the project owner.
