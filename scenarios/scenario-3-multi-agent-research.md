# Scenario 3: Multi-Agent Research System

**Framing:** Coordinator delegates to subagents (web search, document analysis, synthesis, report generation) to produce comprehensive, cited reports.

**Primary domains:** Agentic Architecture & Orchestration · Tool Design & MCP Integration · Context Management & Reliability

## Checklist: Coordinator-subagent orchestration (Domain 1)
- [ ] Hub-and-spoke: coordinator routes ALL inter-subagent communication for observability/error-handling/control — subagents don't talk to each other directly
- [ ] Subagents have **isolated context** — they do not automatically inherit the coordinator's conversation history; findings must be explicitly included in each subagent's prompt
- [ ] Coordinator dynamically selects which subagents to invoke based on query complexity, rather than always running the full pipeline
- [ ] Watch for **overly narrow task decomposition** — e.g. splitting "impact of AI on creative industries" into only visual-arts subtasks silently drops music/writing/film. This is a root-cause pattern the exam tests directly.
- [ ] Iterative refinement: coordinator evaluates synthesis for gaps, re-delegates to search/analysis with targeted queries, re-invokes synthesis

## Checklist: Subagent spawning & context passing (Domain 1)
- [ ] `Task` tool spawns subagents; coordinator's `allowedTools` must include `"Task"`
- [ ] Parallel subagents = multiple `Task` calls emitted in a **single** coordinator response, not sequential turns
- [ ] Structured data separates content from metadata (source URL, doc name, page #) to preserve attribution through handoffs
- [ ] Coordinator prompts specify goals/quality criteria, not procedural steps — preserves subagent adaptability

## Checklist: Tool distribution (Domain 2)
- [ ] Too many tools per agent (e.g. 18 vs. 4-5) degrades selection reliability — scope tools tightly to each subagent's role
- [ ] Synthesis agent shouldn't get full web-search tools "just in case" — that's over-provisioning / cross-specialization misuse
- [ ] For high-frequency simple needs (e.g. quick fact verification), give a scoped tool (`verify_fact`) rather than routing every check through the coordinator — but complex verification still goes through the coordinator

## Checklist: Error propagation & provenance (Domain 5)
- [ ] Structured error context on failure: failure type, attempted query, partial results, alternatives — never a generic "search unavailable"
- [ ] Distinguish access failures (timeout, needs retry decision) from valid empty results (successful query, nothing found)
- [ ] Local recovery within subagents for transient errors; propagate only what can't be resolved locally, with partial results attached
- [ ] Conflicting source data → annotate both values with attribution, don't arbitrarily pick one; structure the report to separate well-established vs. contested findings
- [ ] Require publication/collection dates in structured subagent outputs to avoid mistaking temporal differences for contradictions

## Common wrong-answer patterns
- Blaming downstream agents (synthesis, doc analysis) when logs show the *coordinator's decomposition* was the actual root cause
- "Give the synthesis agent all web tools" to reduce round-trip latency — violates least-privilege / separation of concerns
- Silently suppressing a subagent error as an empty-but-successful result, or killing the whole pipeline on one subagent failure — both are anti-patterns

## Self-test
1. All subagents "succeed" but the final report has a major topical gap. Where do you look first, and why not the synthesis agent?
2. A search subagent times out. What should the coordinator receive, and what should it do with partial results?
3. Two credible sources give conflicting statistics. How should synthesis handle this?
