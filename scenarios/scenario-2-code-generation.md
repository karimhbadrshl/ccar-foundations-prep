# Scenario 2: Code Generation with Claude Code

**Framing:** Team uses Claude Code for generation, refactoring, debugging, docs. Needs custom slash commands, CLAUDE.md config, and clear judgment on plan mode vs. direct execution.

**Primary domains:** Claude Code Configuration & Workflows · Context Management & Reliability

## Checklist: CLAUDE.md hierarchy & modularity (Domain 3)
- [ ] Hierarchy: user-level (`~/.claude/CLAUDE.md`, personal, not shared via VCS) → project-level (`.claude/CLAUDE.md` or root) → directory-level
- [ ] A teammate not receiving team instructions is usually a hierarchy bug: instructions living in *their* user-level file instead of project-level
- [ ] `@import` syntax keeps CLAUDE.md modular — pull in only the standards files relevant to a given package
- [ ] `.claude/rules/` as an alternative to one monolithic CLAUDE.md, for topic-specific files (testing.md, api-conventions.md, deployment.md)
- [ ] `/memory` command verifies which memory files are actually loaded — use it to diagnose "works on my machine" config drift

## Checklist: Commands, skills, path-scoped rules (Domain 3)
- [ ] Project-scoped commands → `.claude/commands/` (version-controlled, team-wide). Personal → `~/.claude/commands/`
- [ ] Skills in `.claude/skills/` support frontmatter: `context: fork` (isolate verbose/exploratory output from main convo), `allowed-tools` (restrict tool access during skill run), `argument-hint`
- [ ] Path-specific rules (`.claude/rules/*.md` with YAML `paths:` glob patterns) beat directory-level CLAUDE.md when a convention spans many directories (e.g. `**/*.test.tsx` for tests scattered throughout the repo)

## Checklist: Plan mode vs. direct execution (Domain 3)
- [ ] Plan mode: large-scale/multi-file changes, multiple valid architectural approaches, exploration before commitment
- [ ] Direct execution: single-file, well-scoped, clear stack trace/fix
- [ ] Use the Explore subagent for verbose discovery phases so main context doesn't fill with exploration noise
- [ ] It's fine to combine: plan mode to investigate, direct execution to implement the agreed plan

## Checklist: Iterative refinement (Domain 3)
- [ ] Concrete input/output examples > prose descriptions when transformations are being interpreted inconsistently
- [ ] Test-driven iteration: write tests first, iterate against failures
- [ ] Interview pattern: have Claude ask clarifying questions before implementing in unfamiliar domains
- [ ] Interacting issues → one detailed message; independent issues → sequential fixes

## Common wrong-answer patterns
- "Start in direct execution, switch to plan mode if it gets complex" — wrong when complexity is *already* known upfront (microservice restructuring, 45+ files)
- Consolidating all conventions into one root CLAUDE.md relying on "Claude will infer the right section" — unreliable vs. explicit path-scoped rules
- Skills as the mechanism for "automatic, deterministic" convention application — skills require invocation; rules/glob-scoping are deterministic

## Self-test
1. A new teammate isn't getting the team's testing conventions applied. Where do you look first?
2. Conventions differ by file type but files are scattered everywhere (not confined to a directory). What's the right mechanism?
3. You're asked to migrate a library across 45 files with genuine tradeoffs in approach. Plan mode or direct execution — and why?
