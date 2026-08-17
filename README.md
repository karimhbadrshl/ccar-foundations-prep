# CCAR-F Study Plan — Claude Certified Architect (Foundations)

Prep notes for the CCAR-F exam, organized by **exam scenario** rather than by domain or calendar week — the exam itself draws 4 of 6 scenarios at random, so studying scenario-by-scenario maps directly to how the exam is structured.

## Exam at a glance
- 60 items, 120 minutes, 4 scenarios (drawn from a bank of 6)
- Passing score: 720 / 1000
- Domains: Agentic Architecture & Orchestration (27%) · Tool Design & MCP Integration (18%) · Claude Code Configuration & Workflows (20%) · Prompt Engineering & Structured Output (20%) · Context Management & Reliability (15%)

## Reference material
- `ClaudeCertifiedArchitect_FoundationsExamGuide.pdf` — official exam guide (add manually via GitHub's Upload files UI; too large to push reliably via the MCP connector)

## Scenarios
| # | Scenario | Primary Domains |
|---|----------|------------------|
| 1 | [Customer Support Resolution Agent](scenarios/scenario-1-customer-support.md) | Agentic Architecture, Tool Design/MCP, Context Management |
| 2 | [Code Generation with Claude Code](scenarios/scenario-2-code-generation.md) | Claude Code Config, Context Management |
| 3 | [Multi-Agent Research System](scenarios/scenario-3-multi-agent-research.md) | Agentic Architecture, Tool Design/MCP, Context Management |
| 4 | [Developer Productivity with Claude](scenarios/scenario-4-developer-productivity.md) | Tool Design/MCP, Claude Code Config, Agentic Architecture |
| 5 | [Claude Code for CI/CD](scenarios/scenario-5-ci-cd.md) | Claude Code Config, Prompt Engineering |
| 6 | [Structured Data Extraction](scenarios/scenario-6-structured-extraction.md) | Prompt Engineering, Context Management |

## How to use this repo
Each scenario file contains:
- The scenario framing (as written in the exam guide)
- Task statements it draws on, with the core "knowledge of" and "skills in" points condensed to check-off bullets
- Common anti-patterns the exam tests for (i.e. the plausible-but-wrong answer choices)
- A short self-test at the end

Work through scenarios in any order. Track progress by checking off boxes directly in each file and committing.
