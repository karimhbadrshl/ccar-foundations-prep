# Scenario 4: Developer Productivity with Claude

**Framing:** Agent SDK tool helps engineers explore unfamiliar codebases, understand legacy systems, generate boilerplate, automate repetitive tasks. Uses built-in tools (Read, Write, Bash, Grep, Glob) + MCP servers.

**Primary domains:** Tool Design & MCP Integration · Claude Code Configuration & Workflows · Agentic Architecture & Orchestration

## Checklist: Built-in tool selection (Domain 2)
- [ ] `Grep` → content search (function names, error messages, imports) across the codebase
- [ ] `Glob` → file path pattern matching (naming/extension patterns, e.g. `**/*.test.tsx`)
- [ ] `Read` + `Write` for full-file ops; `Edit` for targeted changes via unique-text anchors
- [ ] When `Edit` fails due to non-unique anchor text → fall back to `Read` + `Write`, don't keep retrying `Edit`
- [ ] Build understanding incrementally: `Grep` to find entry points → `Read` to follow imports/trace flow — don't read the whole codebase upfront

## Checklist: MCP server integration (Domain 2)
- [ ] Project-scoped servers → `.mcp.json` (shared, team-wide); personal/experimental → `~/.claude.json`
- [ ] Environment variable expansion (`${GITHUB_TOKEN}`) in `.mcp.json` keeps secrets out of version control
- [ ] All configured MCP servers' tools are available simultaneously once connected
- [ ] Enhance MCP tool descriptions in detail — otherwise the agent may default to built-in tools (e.g. Grep) over a more capable MCP tool
- [ ] Prefer existing community MCP servers (e.g. for Jira) over custom builds for standard integrations; reserve custom servers for team-specific workflows
- [ ] MCP **resources** (not tools) expose content catalogs (issue summaries, schema docs) to cut down on exploratory tool calls

## Checklist: Context management in large codebases (Domain 5)
- [ ] Long sessions degrade — watch for the agent reasoning about "typical patterns" instead of the specific classes it found earlier
- [ ] Scratchpad files persist key findings across context boundaries
- [ ] Delegate verbose exploration to subagents; main agent keeps high-level coordination only
- [ ] Crash recovery: structured state exports (manifests) the coordinator loads on resume
- [ ] `/compact` to reduce context usage mid-session when it fills with exploration noise

## Common wrong-answer patterns
- Treating tool *availability* as the fix when the real issue is tool *distribution* (too many tools degrading selection, not too few)
- Reaching for a custom MCP server when a well-supported community one already covers the integration
- Reading the entire codebase upfront "to be safe" instead of incremental Grep→Read tracing

## Self-test
1. The agent keeps using Grep instead of your custom MCP indexing tool that's actually faster. Why, and what's the fix?
2. A long exploration session starts giving inconsistent answers about a class it already analyzed. What's happening and what's the fix?
3. You need Jira access from Claude Code. Build a custom MCP server or use an existing one — and why?
