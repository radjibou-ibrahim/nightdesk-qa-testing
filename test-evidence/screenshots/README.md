# NightDesk screenshot evidence

The following screenshots were captured during the 2026-12-14 sandbox test session and are committed in this directory.

| Filename | Finding | What the screenshot shows |
|---|---|---|
| `id-mismatch.jpg` | ND-BUG-001 – command ID mismatch | Active alert #14 while generic command guidance shows #12; submitting NO 12 is rejected because it belongs to another trainee. |
| `german-translation.jpg` | ND-BUG-002 – German translation candidate | Buyer-side message begins in German but the quotation details remain in English. Treat as observed evidence; language review/retest is still recommended. |
| `ai-json-error.jpg` | ND-BUG-003 – AI parsing/fallback candidate | Suspicious bank-change alert shows no reply drafted and an AI JSON parsing error. |
| `checklist-mismatch.jpg` | Observation – draft/checklist consistency | The alert says details are unanswered although production, packaging, shipping and payment details appear in the draft. |

## Evidence handling

- These screenshots show sandbox UI behaviour only; they do not prove backend causes.
- Keep the original timestamps and avoid cropping away relevant context.
- Do not upload or disclose the private sandbox URL, access token, personal data or confidential information.
- The four image files are committed in this directory; this index maps them to the relevant findings.
