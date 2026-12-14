# NightDesk – QA Testing Case Study

**Role:** QA Tester – Manual, Functional and Exploratory Testing  
**Product:** NightDesk – AI-assisted exporter enquiry workflow  
**Status:** In progress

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
- AI fallback behaviour

I recorded observed results, identified defect candidates and prepared reproducible documentation.

## Key findings

- Owner commands worked in the tested approval, rejection and edit examples.
- The tested fraud scenario displayed a warning and did not draft an automatic reply.
- A German quotation contained a mixture of German and English text.
- Global command instructions displayed an alert ID that did not match the active alert in one observed run.
- An AI JSON parsing error and fallback behaviour were observed and require repeat testing.

## Deliverables

- Test plan
- Test execution log
- Exploratory test charters
- Defect register and bug report template
- Interim QA test summary

## Tools and methods

- Manual functional testing
- Exploratory testing
- Test scenario design
- Defect reporting
- Screenshot-based evidence review

## Important note

This case study is a work in progress. Findings are based on the supplied sandbox and observed UI behaviour. It does not claim production testing, source-code review, penetration testing or independent verification of backend data. Publish this case study only within the scope authorized by the project owner.
