# Scenario 5: Claude Code for Continuous Integration

**Framing:** Claude Code runs automated code review, test generation, PR feedback in CI/CD. Needs prompts that give actionable feedback with minimal false positives.

**Primary domains:** Claude Code Configuration & Workflows · Prompt Engineering & Structured Output

## Checklist: Running Claude Code in CI (Domain 3)
- [ ] `-p` / `--print` flag → non-interactive mode; without it, pipelines hang waiting for input
- [ ] `--output-format json` + `--json-schema` → machine-parseable structured findings for auto-posting inline PR comments
- [ ] CLAUDE.md provides project context to CI-invoked Claude Code (testing standards, fixture conventions, review criteria)
- [ ] Session isolation: the *same* session that generated code is a worse reviewer of its own output than an independent instance (retains generation-time reasoning, less likely to self-question)
- [ ] Include prior review findings when re-running after new commits — instruct Claude to report only new/unaddressed issues to avoid duplicate comments
- [ ] Provide existing test files in context for test generation, to avoid duplicate test suggestions

## Checklist: Precision & false-positive reduction (Domain 4)
- [ ] Explicit categorical criteria ("flag only when the comment contradicts actual code behavior") beats vague instructions ("be conservative", "only report high-confidence findings")
- [ ] Vague confidence-based filtering doesn't fix a precision problem — specific criteria do
- [ ] High-false-positive categories should be temporarily disabled rather than left corroding trust in the accurate categories
- [ ] Explicit severity criteria with concrete code examples per level → consistent classification

## Checklist: Multi-pass & multi-instance review (Domain 4)
- [ ] Large multi-file reviews in a single pass → attention dilution, inconsistent depth, contradictory findings across files
- [ ] Fix: split into per-file local-analysis passes + a separate cross-file integration pass
- [ ] Independent second-instance review (no access to the generator's reasoning trace) catches more than self-review instructions or extended thinking on the same instance

## Checklist: Batch vs. real-time (Domain 4)
- [ ] Message Batches API: 50% cost savings, up to 24h window, **no latency SLA**, no multi-turn tool calling mid-request
- [ ] Batch-appropriate: overnight/weekly reports (latency-tolerant). NOT appropriate: blocking pre-merge checks
- [ ] `custom_id` correlates request/response and identifies which specific documents to resubmit on failure

## Common wrong-answer patterns
- "Add `< /dev/null`" or invented flags (`--batch`, `CLAUDE_HEADLESS`) instead of the real `-p` flag
- "Be conservative" / "high-confidence only" prompt tweaks as the fix for false positives — doesn't work, needs explicit criteria
- Switching *all* workflows to Batch API for cost savings without checking latency tolerance
- Bigger model/context window as the fix for attention dilution across many files — it's a decomposition problem, not a capacity problem

## Self-test
1. Your CI job hangs. What flag is missing and why?
2. A 14-file PR review gives inconsistent depth and contradicts itself across files. What's the structural fix?
3. Your manager wants to move both pre-merge checks and nightly reports to the Batch API for cost savings. What do you push back on?
