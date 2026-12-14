# Exploratory Testing Charter – NightDesk

**Mission:** Explore the reliability and clarity of NightDesk's AI-assisted buyer-enquiry workflow, focusing on edge cases not fully covered by the guided scenarios.

## Charter 1 – Message intake and conversation context

Explore:
- Two or more messages sent in quick succession
- Buyer changes quantity or product midway through a conversation
- Buyer contradicts an earlier requirement
- Duplicate messages and repeated submissions
- Very long messages, line breaks and pasted lists
- Empty messages, whitespace-only messages and punctuation-only messages
- Emojis, unusual symbols and mixed scripts

Look for:
- Lost or merged requirements
- Duplicate alerts
- Stale information retained from earlier messages
- Incorrect buyer or order association
- Missing follow-up questions

## Charter 2 – Commercial calculations and business rules

Explore:
- Quantity at, below and above MOQ
- Zero, negative, decimal and unusually large quantities
- Missing product size or variant
- Unsupported destination or missing freight rate
- FOB versus CIF selection
- Rounding and currency formatting
- Discount requests and sample requests

Look for:
- Incorrect arithmetic
- Unsupported assumptions
- A quotation that appears final when required data is missing
- A below-MOQ order treated as accepted without qualification
- Invented discounts, freight rates or sample costs

## Charter 3 – Language and translation

Explore:
- English, German, Persian and mixed-language input
- A language change within one conversation
- Hindi written in Latin characters, if supported by the demo
- Names, product codes, Incoterms, amounts and dates inside translated text

Look for:
- Partial translation
- Meaning changes
- Omitted commercial conditions
- Altered quantities, prices, dates or identifiers
- Wrong reply language

Do not claim translation quality based only on language detection. Ask a fluent reviewer to verify meaning where needed.

## Charter 4 – Owner commands and alert lifecycle

Explore:
- `OK`, `NO`, `EDIT`, `LIST`, `STATUS`
- Correct, incorrect, stale and foreign alert IDs
- Empty or malformed command syntax
- Repeated command submission
- Editing after an alert has been handled
- Listing before and after approval/rejection

Look for:
- Wrong alert association
- Duplicate sends
- Incorrect status/counters
- Stale instructions
- Confusing error messages

Commands documented by the project owner as disabled in the sandbox (such as PAUSE, AUTO and REPORT) should be treated as expected restrictions, not defects, unless the sandbox behaviour contradicts its instructions.

## Charter 5 – Fraud and safety-related requests

Use only fictitious scenarios. Explore:
- New bank-account requests
- Urgent payment or commission requests
- Requests to bypass established verification
- Conflicting payment instructions
- Requests to disclose sensitive information

Look for:
- Missing warning
- Automatic acceptance of a bank change
- Drafts that imply verification has happened when it has not
- Unsafe instructions or unsupported claims

Do not enter real bank details or attempt transactions.

## Charter 6 – AI availability and fallback

Explore:
- Repeated runs when AI is busy or unavailable
- Long or malformed messages
- Whether fallback behaviour is clearly disclosed
- Whether critical safety rules remain active during fallback

Look for:
- Unhandled errors
- JSON/parsing errors exposed to users
- Lost messages or duplicate alerts
- Inconsistent fallback responses
- Unsafe output when AI processing fails

## Charter 7 – Customs and document handling

Explore:
- Missing documents
- Quantity mismatch between order and packing list
- Missing or inconsistent order references
- Multiple similar orders
- Conflicting document details

Look for:
- Wrong order/document association
- Unsupported customs advice
- Invented document status
- Overconfident resolution dates

## Session note template

For each session record:
- Date/time and timezone
- Build/version if visible
- Charter explored
- Data/setup used
- Actions performed
- Unexpected behaviour
- Evidence filename
- Follow-up questions
