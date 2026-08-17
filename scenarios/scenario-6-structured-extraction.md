# Scenario 6: Structured Data Extraction

**Framing:** Extract info from unstructured documents, validate against JSON schemas, maintain accuracy, handle edge cases, integrate downstream.

**Primary domains:** Prompt Engineering & Structured Output · Context Management & Reliability

## Checklist: Enforcing structured output (Domain 4)
- [ ] `tool_use` + JSON schema → most reliable path to schema-compliant output; eliminates *syntax* errors, not *semantic* ones (e.g. line items not summing to total)
- [ ] `tool_choice`: `"auto"` (model may return plain text) vs `"any"` (must call a tool, model picks which) vs forced `{"type":"tool","name":"..."}` (must call this specific tool)
- [ ] Nullable/optional fields for info that may not exist in the source — prevents the model from fabricating values to satisfy a required field
- [ ] Enum design: `"other"` + detail string for extensible categories; `"unclear"` for genuinely ambiguous cases

## Checklist: Few-shot for consistency (Domain 4)
- [ ] Few-shot examples are the go-to when detailed prose instructions alone produce inconsistent formatting
- [ ] 2-4 targeted examples for ambiguous cases, showing *why* one interpretation was chosen over plausible alternatives — this is what lets the model generalize to novel cases, not just memorize the given ones
- [ ] Use varied-format examples (inline citations vs. bibliography, table vs. narrative) to handle structural diversity in source docs

## Checklist: Validation, retry, feedback loops (Domain 4)
- [ ] Retry-with-error-feedback: include the doc, the failed extraction, and the specific validation error in the retry prompt
- [ ] Retries fix *format/structural* errors — they do **not** fix missing information that simply isn't in the source document
- [ ] `detected_pattern` fields on findings enable systematic analysis of what triggers false positives / dismissals
- [ ] Self-correction pattern: extract `calculated_total` alongside `stated_total`, flag discrepancies; add `conflict_detected` booleans for inconsistent source data

## Checklist: Batch processing at scale (Domain 4)
- [ ] Same Batch API tradeoffs as Scenario 5: 50% cost savings, up to 24h, no SLA, no mid-request tool calling
- [ ] `custom_id` to identify and resubmit only failed documents (e.g. those needing chunking due to context overflow)
- [ ] Prompt-refine on a sample set *before* scaling to the full batch, to reduce iterative resubmission costs

## Checklist: Human review & context reliability (Domain 5)
- [ ] Aggregate accuracy (e.g. "97% overall") can mask poor performance on specific document types/fields — validate by segment, not just in aggregate
- [ ] Stratified random sampling of *high-confidence* extractions to catch novel error patterns that wouldn't otherwise surface
- [ ] Field-level confidence scores, calibrated against labeled validation sets, drive review routing — not a single overall document-level confidence number
- [ ] "Lost in the middle": place key info at the beginning/end of long aggregated inputs; use explicit section headers for detailed results

## Common wrong-answer patterns
- Treating a retry loop as a fix for information that's genuinely absent from the source — retries can't invent data
- Trusting one aggregate accuracy number as sufficient validation before automating away human review
- Required (non-nullable) fields for data that may legitimately be missing — invites fabrication

## Self-test
1. Extraction schema validation keeps failing on a specific field. When is a retry the right fix, and when is it not?
2. You have 97% aggregate extraction accuracy. Why might that number alone be misleading, and what should you check next?
3. A required field is sometimes absent from source documents, and the model is filling it with plausible-but-wrong values. What's the schema-level fix?
