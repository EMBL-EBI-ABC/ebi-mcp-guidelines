# EMBL-EBI MCP Guidelines

Shared guidelines for building **Model Context Protocol (MCP)** servers at EMBL-EBI. They help teams make their data and tools available to AI applications using consistent names, formats and security practices.

This repository is **public from day one** for external visibility. It is maintained by the *Common Guidelines on MCPs* working group at EMBL-EBI.

## Status

| | |
|---|---|
| **Current document** | [`GUIDELINES.md`](./GUIDELINES.md) |
| **Version** | v0.9 — release candidate for review |
| **Last revised** | 4 December 2026 |
| **Pinned MCP revision** | [`2026-07-28`](https://modelcontextprotocol.io/specification/2026-07-28) (current stable) |
| **Roadmap** | v0.5 working draft (M3) → v0.9 release candidate (M4) → **v1.0** published (M5) |

The working group has reviewed and merged all five topic PRs. The release candidate records the agreed guidance on the reference stack and benchmarking, tool design, response formats, identifiers, registration and federation. See the [v0.9 release notes](./CHANGELOG.md#v09-release-candidate).

Before v1.0, ITS/Security review is still needed on the proposed security baseline, accounting and abuse controls, shared gateway arrangements, and the identity provider and integration route. The working group also has follow-up work on the reference implementation and two-resource benchmark pilot.

For a first read, start with the [scope](./GUIDELINES.md#1-purpose-and-scope), [decisions and outstanding work](./GUIDELINES.md#11-decisions-and-outstanding-work) and [checklist](./GUIDELINES.md#12-conformance-checklist). If upgrading an older MCP implementation, read [§2.4 Migrating from an earlier revision](./GUIDELINES.md#24-migrating-from-an-earlier-revision).

## What this covers

The guidelines cover server identity and deployment, reference implementations, testing and benchmarking, tool names and design, input and output formats, errors, versioning, discovery and registration, security, rate limits, and identifiers shared across resources. See [§3.4](./GUIDELINES.md#34-implementation) for the reference approach and [§3.5](./GUIDELINES.md#35-testing-and-benchmarking-deliverable-d3) for the benchmark method.

What it does **not** cover: building or hosting servers for other teams, changing the MCP protocol upstream, or delivering a cross-resource agent product. These are out of scope or proposed follow-on work.

## How to contribute

- **Comment on the draft:** open an issue, or a pull-request suggestion against `GUIDELINES.md`.
- **Add a server:** this draft uses the [BioContextAI Registry](https://github.com/biocontext-ai/registry) for public entries. The working group also maintains an internal inventory of current and planned servers, starting with the M1 survey responses.
- All written outputs use **British English**.

## Project

- **Co-sponsors:** Fergal Martin, Henning Hermjakob
- **Coordinator:** Alexey Sokolov
- **Portfolio:** EMBL-EBI AI Pilots
- Fortnightly working-group meetings; monthly updates to sponsors and the AI Pilots portfolio.

## Licence

To be confirmed by the working group — an OSI-approved open-source licence (the guidance itself will likely sit under CC BY 4.0, with any code under Apache-2.0).
