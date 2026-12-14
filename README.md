# NightDesk – QA Testing Project

QA portfolio project for **NightDesk**, an AI-assisted workflow for handling exporters' buyer enquiries. This repository documents manual functional checks, exploratory testing, multilingual response validation, business-rule checks, fraud-warning behaviour and observed defects.

> **Project status:** Exploratory testing in progress. This repository records observations made in the supplied sandbox; it is not a certification of product security or production readiness.

## Scope
- Buyer enquiry intake and alert creation
- Price calculations and quotation content
- Owner commands: `OK`, `NO`, `EDIT`, `LIST`, `STATUS`
- Minimum order quantity (MOQ) handling
- Multilingual input and generated replies
- Fraud-related bank-account change requests
- Customs/document discrepancy presentation
- AI-unavailable and fallback behaviour
- Exploratory edge cases and regression checks

## Repository structure
| Path | Purpose |
|---|---|
| `docs/test-plan.md` | Objectives, scope, approach, risks and exit criteria |
| `test-cases/test-execution-log.md` | Observed scenarios and current results |
| `test-cases/exploratory-charter.md` | Exploratory missions to continue |
| `bug-reports/README.md` | Defect register and reporting rules |
| `bug-reports/bug-report-template.md` | Reusable defect template |
| `docs/qa-test-summary-report.md` | Interim summary; update after testing |
| `portfolio/case-study.md` | Portfolio case study draft |
| `test-evidence/README.md` | Evidence naming and privacy rules |

## Test approach
Testing is performed manually in the vendor-provided sandbox. Findings are classified as:
- **PASS** – observed behaviour matched the stated expectation.
- **FAIL** – observed behaviour did not match the stated expectation.
- **PARTIAL** – only part of the scenario was verified or the result was mixed.
- **BLOCKED / NOT RUN** – the check could not be completed.

A screenshot or reproducible evidence should support each defect. Distinguish confirmed defects from observations that still need investigation.

## Important limitations and privacy
- The sandbox owner stated that it uses a separate database and fictitious demo data, with no WhatsApp or business-system connection.
- Messages entered in the sandbox are processed by Google Gemini. Do not enter personal, customer, financial or confidential information.
- Do not publish the private sandbox URL, access token, credentials or confidential implementation details.
- Publish screenshots and product details only within the scope approved by the project owner. Redact private URLs and tokens.
- Test results are based on the observed sandbox session and may change as the product is updated.

## Current status
The initial guided checks covered owner commands, quotation editing/approval/rejection, MOQ handling, multilingual scenarios, fraud warnings, status/list commands and customs-document discrepancy presentation. Further exploratory testing is planned.

See [the execution log](test-cases/test-execution-log.md), [exploratory charter](test-cases/exploratory-charter.md) and [interim summary](docs/qa-test-summary-report.md).

## Author
**Radjibou Ibrahim** – QA Tester | Functional & Exploratory Testing
