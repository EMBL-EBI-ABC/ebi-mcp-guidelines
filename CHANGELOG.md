# Release notes

## v0.9 Release candidate

4 December 2026

The release candidate consolidates five merged topic PRs for review against the MCP `2026-07-28` specification.

- [Reference stack and benchmarking (PR #1)](https://github.com/EMBL-EBI-ABC/ebi-mcp-guidelines/pull/1) introduced the Python/FastMCP reference approach and a benchmark method covering protocol, service and agent-task results. Reference maintenance and the two-resource pilot remain follow-up work.
- [Security and identity (PR #2)](https://github.com/EMBL-EBI-ABC/ebi-mcp-guidelines/pull/2) sets out a proposed baseline for access control, accounting, rate limiting and abuse protection. ITS/Security review of these controls, the shared gateway and the identity arrangements is pending before v1.0.
- [Tool naming and granularity (PR #3)](https://github.com/EMBL-EBI-ABC/ebi-mcp-guidelines/pull/3) recommends the `Institute_Service_Tool` naming pattern, using benchmarks to refine tool boundaries, and a `get_instructions` tool.
- [Return envelopes and CURIEs (PR #4)](https://github.com/EMBL-EBI-ABC/ebi-mcp-guidelines/pull/4) defines shared response conventions, including provenance and pagination, and recommends Identifiers.org prefixes with documented fallbacks.
- [Federation (PR #5)](https://github.com/EMBL-EBI-ABC/ebi-mcp-guidelines/pull/5) recommends registering servers with the EBI aggregator (LiteLLM) once available. Section 8 also recommends BioContextAI for public registration and permits publication in the official MCP Registry.

## v0.4 — Reference stack and benchmarking

This release records the working group's agreed direction on reference implementations and benchmarking, following [PR #1](https://github.com/EMBL-EBI-ABC/ebi-mcp-guidelines/pull/1).

- Establishes **Python with FastMCP** as the reference approach, while retaining support for other languages, frameworks and SDKs.
- Adds a shared benchmarking method covering **protocol conformance, service performance and scientific agent-task effectiveness**.
- Defines reporting measures for verified task success, completeness, time, efficiency and service impact, with reproducible run conditions and explicit handling of failures and timeouts.
- Records the proposed **Karenina trial** and reuse of existing Prometheus/Grafana monitoring.
- Extends the conformance checklist with reference implementation and benchmarking recommendations.
- Clarifies remaining work on reference maintenance, compatibility checks and the two-resource benchmark pilot.
- Includes changes made since v0.3 to clarify protocol requirements, align the conformance checklist and improve readability.

The guidelines remain a **draft for review**. Detailed benchmark arrangements and acceptance thresholds still require agreement. The pinned MCP specification revision remains `2026-07-28`.

[Full comparison with v0.3](https://github.com/EMBL-EBI-ABC/ebi-mcp-guidelines/compare/v0.3...2f1157f679e95e5a83a88dfe2ec240f3d90292f5)
