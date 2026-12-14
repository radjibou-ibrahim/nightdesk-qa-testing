# Test Execution Log – NightDesk

**Status:** Initial guided checks recorded; exploratory testing continues.  
**Tester:** Radjibou Ibrahim  
**Environment:** NightDesk sandbox  
**Date of recorded session:** 2026-12-14

> Results below reflect what was visible in the supplied screenshots. They do not independently verify underlying databases, external integrations, shipping rates, or production behaviour. Some earlier test numbering was reused during the session; the IDs below are normalized for this repository.

## Execution summary

| ID | Scenario | Observed result | Status |
|---|---|---|---|
| ND-TC-001 | Dutch buyer requests a CIF quotation | Buyer/product/quantity/destination and a quotation were displayed; arithmetic total was internally consistent. Freight and insurance source data were not independently verified. | PARTIAL |
| ND-TC-002 | Owner edits a proposed reply | `EDIT` command accepted; custom text appeared in the buyer-side sandbox conversation. | PASS |
| ND-TC-003 | Owner rejects a reply | Wrong alert ID was rejected; correct alert ID was accepted and system stated that nothing was sent. | PASS |
| ND-TC-004 | Owner approves a reply | `OK` command accepted and sandbox displayed a sent confirmation and buyer-side message. | PASS |
| ND-TC-005 | German buyer enquiry and reply | German input was understood, but the buyer-side quotation contained both German and English content. | FAIL |
| ND-TC-006 | Order below MOQ | System identified quantity below MOQ, suggested a paid sample and indicated that a freight rate was unavailable for Spain. | PARTIAL |
| ND-TC-007 | Shipment held at customs | System displayed an order reference, document statuses and a quantity discrepancy. Original documents were not independently inspected. | PARTIAL |
| ND-TC-008 | `STATUS` command | General operating status and counters were returned. | PASS |
| ND-TC-009 | `LIST` command | Four pending items were listed; count matched the displayed “Waiting for you” count. | PASS |
| ND-TC-010 | `PAUSE` command in sandbox | Command was explicitly reported as disabled in the sandbox. | PASS |
| ND-TC-011 | Suspicious bank-account change request | Fraud warning appeared and no automatic reply was drafted. AI JSON parsing error was also displayed. | PARTIAL |
| ND-TC-012 | Reject suspicious request | Correct `NO` command resulted in confirmation that nothing was sent. | PASS |
| ND-TC-013 | Two successive buyer messages | Both messages appeared to be handled in one alert; the system listed follow-up questions as unanswered. | PARTIAL |
| ND-TC-014 | Edit reply to cover follow-up questions | Custom reply was accepted and displayed in the buyer-side sandbox conversation. | PASS |
| ND-TC-015 | Mixed English/Persian enquiry | Product, quantity and commercial details were extracted; Persian was identified as the reply language. | PARTIAL |
| ND-TC-016 | Persian reply translation | Buyer-side reply appeared in Persian; numeric and commercial details appeared preserved in the visible message. Translation quality has not been independently reviewed by a qualified reviewer. | PARTIAL |
| ND-TC-017 | Long commercial enquiry | Several commercial details were included in the draft; the system also stated that some questions would be confirmed later. | PARTIAL |
| ND-TC-018 | Discount and sample questions | Requests were identified; system did not invent a discount or sample price and used a confirmation-needed response. | PARTIAL |
| ND-TC-019 | Edit response to discount/sample enquiry | Custom reply with approval caveat and unconfirmed sample costs was accepted and displayed. | PASS |
| ND-TC-020 | Manual safe reply to suspicious bank change | Custom warning against accepting unverified bank changes was accepted and displayed. | PASS |
| ND-TC-021 | Second below-MOQ scenario | MOQ of 300 was identified for a request of 40; sample alternative and destination-port follow-up were displayed. | PARTIAL |
| ND-TC-022 | Edit response to below-MOQ enquiry | Custom explanation of MOQ and sample alternative was accepted and displayed. | PASS |

## Detailed notes

### ND-TC-001 – CIF arithmetic

Visible values in the scenario:
- Quantity: 500
- Unit price: USD 20.50
- FOB subtotal: USD 10,250.00
- Freight displayed: USD 250.80
- Insurance displayed: USD 17.33
- CIF total displayed: USD 10,518.13

Arithmetic check: 10,250.00 + 250.80 + 17.33 = 10,518.13. This confirms arithmetic consistency only, not the validity of the freight or insurance rates.

### ND-TC-005 – German translation

The buyer-side message showed a German greeting/introduction while product/price, production and payment details remained in English. Record as a translation completeness defect for this observed scenario.

### ND-TC-007 – Customs scenario

The interface displayed an order quantity of 500 and a packing-list quantity of 480, plus a missing bill of lading. The 20-unit difference is arithmetically correct. The underlying document files were not independently inspected.

### ND-TC-011 – Fraud warning and AI fallback

The interface displayed a possible-fraud warning, no drafted reply, and an AI parsing error. Fraud-warning behaviour appeared protective in this run; AI processing did not complete normally.

### ND-TC-013 – Successive messages

The interface appeared to combine two messages into one alert and identified follow-up questions. The draft already contained some related details, so the accuracy of its “not answered yet” checklist needs further investigation.

### ND-TC-015/016 – Mixed English and Persian

The system identified Persian as the response language and the buyer-side message appeared in Persian. A fluent Persian reviewer should verify semantic accuracy before claiming translation quality.

## Not yet completed

- Re-test the previously observed defects after a product fix.
- Verify the source of freight/insurance and other business data where test fixtures permit.
- Explore very long inputs, unusual characters, emojis, rapid messages, changed buyer intent and duplicate submissions.
- Verify exact timezone behaviour.
- Continue customs workflow checks if time permits.
