# Scenario 1: Customer Support Resolution Agent

**Framing:** Agent SDK–built support agent for returns, billing, account issues. Custom MCP tools: `get_customer`, `lookup_order`, `process_refund`, `escalate_to_human`. Target: 80%+ first-contact resolution, correct escalation calibration.

**Primary domains:** Agentic Architecture & Orchestration · Tool Design & MCP Integration · Context Management & Reliability

## Checklist: Agentic loop & enforcement (Domain 1)
- [ ] Loop continues on `stop_reason: "tool_use"`, ends on `"end_turn"` — never on parsed text or arbitrary iteration caps
- [ ] Programmatic prerequisites (hooks/gates) block `process_refund`/`lookup_order` until `get_customer` returns a verified ID — prompt instructions alone are *not* sufficient for deterministic compliance
- [ ] `PostToolUse` hooks normalize heterogeneous tool output formats (timestamps, status codes) before the model reasons over them
- [ ] Tool-call interception hooks block policy violations (e.g., refund > $500) and redirect to escalation — hooks, not prompts, for guaranteed compliance
- [ ] Multi-concern requests: decompose into distinct items, investigate each with shared context, synthesize one unified response

## Checklist: Tool design (Domain 2)
- [ ] Each tool's description differentiates purpose, input formats, edge cases, and "use this vs. that" boundaries — vague descriptions cause misrouting between similar tools (e.g. `get_customer` vs `lookup_order`)
- [ ] Structured error responses: `errorCategory` (transient/validation/permission/business), `isRetryable` boolean, human-readable description — never a generic "operation failed"
- [ ] Distinguish access failures (retry-worthy) from valid empty results (successful query, no data)

## Checklist: Escalation & context (Domain 5)
- [ ] Escalate immediately on explicit customer request for a human — don't investigate first
- [ ] Escalate on policy gaps/exceptions, not just perceived complexity
- [ ] Never use sentiment analysis or self-reported confidence as an escalation trigger — both are unreliable proxies for actual complexity
- [ ] Multiple customer matches → ask for another identifier, don't guess via heuristics
- [ ] Persist transactional facts (amounts, dates, order #s) in a dedicated "case facts" block, not folded into summarized history

## Common wrong-answer patterns to watch for
- "Add a system prompt instruction" as the fix for a *hard compliance* requirement (financial ops, identity verification) → wrong, needs a programmatic gate
- "Confidence score threshold" or "sentiment-based" escalation → both are anti-patterns the exam flags explicitly
- "Consolidate tools" or "add a routing classifier" as a *first* fix for a tool-selection problem that's really just a description-quality issue

## Self-test
1. Agent skips `get_customer` 12% of the time. What's the fix, and why isn't a system-prompt rule enough?
2. Two tools have near-identical descriptions and get confused. What's the lowest-effort fix?
3. First-contact resolution is 55% because the agent over-escalates simple cases and under-escalates policy-exception cases. What's the root cause and fix?
