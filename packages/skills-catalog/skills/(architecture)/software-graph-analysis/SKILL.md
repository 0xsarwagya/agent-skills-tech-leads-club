---
name: software-graph-analysis
description: Uses Ontoly Software Graph evidence to answer architecture, dependency, route, service ownership, configuration, and impact-analysis questions before source search. Use when the user asks "explain this repository", "trace this route", "what depends on this", "what breaks if this changes", "where is this environment variable used", or "build/query the Software Graph". Do NOT use for generic architecture theory without repository analysis or code edits.
metadata:
  version: "1.0.0"
  author: 0xsarwagya
license: CC-BY-4.0
---

# Software Graph Analysis

Use this skill when repository understanding should come from a deterministic Software Graph before broad file search.

Ontoly is the source of truth for software structure in this workflow. The agent should use Ontoly's graph, query engine, and MCP capabilities to collect evidence, then inspect files only when the graph is missing, stale, or insufficient.

## When to Use

Use this skill when the user asks to:

- Explain repository architecture or module ownership.
- Trace a route, request lifecycle, controller, service, or function path.
- Find dependencies, consumers, callers, callees, packages, modules, services, routes, configuration, or environment variables.
- Estimate impact before changing or removing a symbol.
- Review graph quality, trust, coverage, diagnostics, or unresolved relationships.
- Compare evidence-backed architecture facts across repositories.

Do not use this skill for:

- Generic architecture teaching that does not require repository evidence.
- Editing code, generating SDKs, or changing compiler behavior.
- Guessing answers when the graph has no supporting evidence.

## Core Workflow

1. Verify an Ontoly graph exists for the repository.
2. If the graph is missing or stale, ask permission when needed and run:

   ```bash
   ontoly build .
   ```

3. Check graph trust, diagnostics, coverage, graph hash, and build timestamp.
4. Prefer Ontoly MCP or CLI graph queries before searching files.
5. Answer with graph evidence: node IDs, node kinds, relationships, source locations, diagnostics, confidence, and graph hash when available.
6. Search repository files only to clarify missing graph evidence or validate a graph diagnostic.
7. Clearly separate measured graph facts from inferred observations.

## Capability Map

Map user intent to Ontoly capabilities or equivalent CLI/query operations:

| User intent | Preferred capability |
| --- | --- |
| Explain repository | ArchitectureSummary |
| Trace route or request flow | TraceExecution |
| Find dependencies | FindDependencies |
| Impact analysis | ImpactAnalysis |
| Find service owner | FindResponsibleFunction or related ownership query |
| Configuration audit | FindConfigurationUsage |
| Authentication flow | FindAuthenticationFlow |
| Authorization review | FindAuthorization |
| Framework overview | FrameworkReport |
| Dead code review | FindDeadCode |

If a named capability is unavailable, use the closest deterministic graph query and state the fallback.

## Evidence Rules

Every substantive answer must include:

- The graph artifact used, such as `SoftwareGraph.json`, MCP server output, or Ontoly CLI output.
- Node identifiers and relationship names when available.
- Source locations when available.
- Confidence derived from graph evidence.
- Diagnostics that weaken the answer.
- Any fallback file inspection performed after graph evidence was insufficient.

Never present a guess as an Ontoly finding.

## Common Tasks

### Architecture Summary

1. Query workspace, package, module, route, service, configuration, and framework nodes.
2. Identify high-degree dependency hubs and largest connected components.
3. Check diagnostics for broken imports, unresolved symbols, graph validation warnings, and framework coverage gaps.
4. Summarize architecture from measured graph evidence.

### Impact Analysis

1. Locate the target node by exact ID or deterministic lookup.
2. Expand incoming and outgoing relationships.
3. Include direct consumers first, then transitive consumers if the user asks for blast radius.
4. Separate certain impact from possible impact when relationship confidence differs.
5. Mention unresolved references that may hide additional impact.

### Route or Request Trace

1. Locate the route node by method and path.
2. Follow handler, controller, service, repository, database, configuration, and authorization relationships where present.
3. Stop when the graph has no supported relationship.
4. Report the chain in order and include missing links as diagnostics.

### Dependency Review

1. Start at package, module, service, or class level depending on the user's scope.
2. Prefer semantic relationships such as `DEPENDS_ON`, `INJECTS`, `IMPORTS`, `CALLS`, `READS`, and `WRITES`.
3. Identify cycles, high fan-in, high fan-out, unresolved imports, and unexpected cross-boundary edges.
4. Recommend graph-backed follow-up checks rather than broad speculative refactors.

## Examples

### Example 1: Explain a Repository

User says:

```text
Explain this repository.
```

Agent action:

- Verify or build the Ontoly graph.
- Query architecture summary, package graph, framework report, diagnostics, and statistics.
- Answer with measured packages, modules, services, routes, configuration nodes, major hubs, graph hash, and confidence.

### Example 2: Trace a Login Route

User says:

```text
Trace POST /login.
```

Agent action:

- Find the route node for `POST /login`.
- Walk handler/controller/service/repository/database/configuration relationships.
- Return the trace and call out missing or low-confidence edges.

### Example 3: Impact Analysis

User says:

```text
What breaks if I remove UserRepository?
```

Agent action:

- Resolve `UserRepository`.
- Query direct consumers and transitive consumers.
- Include relationship provenance and diagnostics before suggesting a code search fallback.

## Troubleshooting

If `ontoly build .` fails:

- Report the exact command, exit code, and diagnostic summary.
- Do not fabricate graph facts.
- Use source inspection only as a fallback and label it as non-graph evidence.

If the MCP server is unavailable:

- Use the Ontoly CLI or persisted graph JSON if present.
- State that MCP was unavailable and list the replacement query source.

If multiple nodes match:

- Ask the user to disambiguate or present the candidates with IDs, kinds, and locations.
- Do not silently choose the first result unless the user's wording uniquely identifies it.

If graph confidence is low:

- Explain which diagnostics or missing relationships reduce confidence.
- Prefer a partial answer with evidence over a complete answer without evidence.
