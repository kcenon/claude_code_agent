# AD-SDLC Documentation Index

> Central documentation index for **AD-SDLC** (`claude_code_agent`).
> Return to the [Repository Overview](../README.md).

---

## Getting Started

| Document                                    | Description                                 |
| ------------------------------------------- | ------------------------------------------- |
| [Installation Guide](installation.md)       | System prerequisites and installation steps |
| [Quickstart Guide](quickstart.md)           | First pipeline walkthrough                  |
| [Init Guide](init.md)                       | Project scaffolding and initialization flow |
| [CLI Reference](cli.md)                     | Command summaries and options               |
| [Headless Execution](headless-execution.md) | Non-interactive CI/automation execution     |
| [Use Cases](use-cases.md)                   | End-to-end workflow scenarios               |
| [FAQ](faq.md)                               | Frequently asked questions                  |

---

## Architecture & Specifications

| Document                                                                                                  | Description                                      |
| --------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| [Architecture Directory](architecture/README.md)                                                          | Architecture docs overview                       |
| [System Architecture](system-architecture.md) ([KR](system-architecture.kr.md))                           | Three-tier pipeline design and runtime structure |
| [Architecture Overview](architecture/overview.md)                                                         | High-level system view                           |
| [Dual-Layer Design](architecture/dual-layer-design.md)                                                    | Control plane vs. execution layer                |
| [Agent Communication](architecture/agent-communication.md)                                                | Scratchpad-based inter-agent messaging           |
| [Data Flow](architecture/data-flow.md)                                                                    | Artifact data flow across pipeline stages        |
| [Capability Matrix](architecture/capability-matrix.md)                                                    | Supported modes and policy defaults              |
| [Runtime Inventory](architecture/runtime-inventory.md)                                                    | Agent and stage-slot counts from source          |
| [Verification Coverage](architecture/verification-coverage.md)                                            | Stage verifier coverage matrix                   |
| [PRD-001](PRD-001-agent-driven-sdlc.md) ([KR](PRD-001-agent-driven-sdlc.kr.md), [PRD Dir](prd/README.md)) | Product Requirements Document                    |
| [SRS-001](SRS-001-agent-driven-sdlc.md) ([KR](SRS-001-agent-driven-sdlc.kr.md), [SRS Dir](srs/README.md)) | Software Requirements Specification              |
| [SDS-001](SDS-001-agent-driven-sdlc.md) ([KR](SDS-001-agent-driven-sdlc.kr.md), [SDS Dir](sds/README.md)) | Software Design Specification                    |
| [ADR Index](adr/README.md) ([Template](adr/template.md))                                                  | Architecture Decision Records and ADR template   |

---

## Guides & Deployment

| Document                                                                                                    | Description                                       |
| ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| [Guides Index](guides/README.md) ([KR](guides/README.kr.md))                                                | Operational guides overview (EN / KR)             |
| [Agent Customization](guides/agent-customization.md)                                                        | Customizing pipeline agents                       |
| [Approval Policy](guides/approval-policy.md)                                                                | Checkpoint and merge approval gates               |
| [Artifact Manifests](guides/artifact-manifests.md)                                                          | Generated artifact manifests and schemas          |
| [Delivery Metrics](guides/delivery-metrics.md)                                                              | Session telemetry and metric reporting            |
| [Enhancement Mode](guides/enhancement-mode.md)                                                              | Incremental updates on existing repos             |
| [Package Entry Points](guides/package-entry-points.md)                                                      | Programmatic TypeScript entry points              |
| [Verification Policy](guides/verification-policy.md)                                                        | Advisory vs. delivery V&V profiles                |
| [Testing Guide](guides/testing.md)                                                                          | Test suites and local test workflows              |
| [Troubleshooting](guides/troubleshooting.md)                                                                | Common diagnostics and fixes                      |
| [Usage Scenarios](guides/usage-scenarios.md) ([KR](guides/usage-scenarios.kr.md))                           | Mode-by-mode execution scenarios                  |
| [Deployment Directory](deployment/README.md) ([Guide](guides/deployment.md), [KR](guides/deployment.kr.md)) | Production deployment checklists and verification |

---

## Agents & Pipeline Stages

| Document                                                                                  | Description                                |
| ----------------------------------------------------------------------------------------- | ------------------------------------------ |
| [Agent Reference Index](reference/agents/README.md) ([KR](reference/agents/ko/README.md)) | Canonical agent catalog and links          |
| [Analysis Orchestrator](analysis-orchestrator.md)                                         | Coordinates enhancement analysis stages    |
| [Document Reader](document-reader.md)                                                     | Parses existing PRD/SRS/SDS files          |
| [Codebase Analyzer](codebase-analyzer.md)                                                 | Analyzes source modules and structure      |
| [Collector](collector.md)                                                                 | Gathers requirements and user inputs       |
| [SRS Writer](srs-writer.md)                                                               | Derives SRS features and use cases         |
| [SDP Writer](sdp-writer.md)                                                               | Authors Software Development Plan          |
| [Architecture Generator](architecture-generator.md)                                       | Produces architecture views from specs     |
| [Component Generator](component-generator.md)                                             | Generates component breakdown and issues   |
| [Tech Decision Writer](tech-decision-writer.md)                                           | Documents architecture trade-offs and ADRs |
| [Threat Model Writer](threat-model-writer.md)                                             | Performs STRIDE security threat modeling   |
| [SVP Writer](svp-writer.md)                                                               | Authors Software Verification Plan         |
| [GitHub Repo Setup](github-repo-setup.md)                                                 | Bootstraps target GitHub repositories      |
| [Issue Generator](issue-generator.md)                                                     | Converts SDS components to tracked issues  |
| [Controller](controller.md)                                                               | Dispatches worker tasks and dependencies   |
| [Worker](worker.md)                                                                       | Implements changes and unit tests          |
| [PR Reviewer](pr-reviewer.md)                                                             | Reviews pull requests and runs gates       |
| [Regression Tester](regression-tester.md)                                                 | Runs regression analysis on edits          |
| [State Manager](state-manager.md)                                                         | Manages persisted session checkpoints      |

---

## Configuration, Operations & Security

| Document                                                                                                     | Description                                  |
| ------------------------------------------------------------------------------------------------------------ | -------------------------------------------- |
| [Configuration Guide](config.md) ([Runtime](configuration/RUNTIME_WORKFLOW.md), [MCP](configuration/mcp.md)) | Workflow, runtime policy, and MCP config     |
| [Scratchpad Backends](scratchpad-backends.md)                                                                | File, memory, and SQLite scratchpad backends |
| [Monitoring Module](monitoring.md)                                                                           | Budget, cache, alert, and model monitoring   |
| [Observability](observability.md)                                                                            | OpenTelemetry tracing and instrumentation    |
| [Logging Transports](logging-transports.md)                                                                  | Structured log transports and rotation       |
| [Kibana Dashboards](kibana-dashboards.md)                                                                    | Log analytics dashboard templates            |
| [Telemetry](telemetry.md)                                                                                    | Opt-in local usage analytics                 |
| [Error Handling](error-handling.md)                                                                          | Error taxonomy and recovery patterns         |
| [Security](security.md)                                                                                      | Security controls and sandboxing             |
| [Secret Management](secret-management.md)                                                                    | Secret redaction and credential hygiene      |
| [Canonical Agent Assets](agent-assets.md)                                                                    | Installed agent/command asset management     |
| [Document Audit](doc-audit.md)                                                                               | Built-in PRD/SRS/SDS audit workflow          |
| [Document Frontmatter](reference/document-frontmatter.md)                                                    | YAML frontmatter metadata schema             |
| [Document Status Definitions](DOCUMENT_STATUS_DEFINITIONS.md)                                                | Lifecycle states across spec docs            |
| [Document Update Protocol](DOCUMENT_UPDATE_PROTOCOL.md)                                                      | Rules for cascading doc updates              |
| [Claude Config Reference](claude-config-reference.md)                                                        | Integration with `kcenon/claude-config`      |

---

## Reference Series & API

| Document                                                                                    | Description                        |
| ------------------------------------------------------------------------------------------- | ---------------------------------- |
| [Reference Index](reference/README.md) ([KR](reference/README.kr.md))                       | Reference series table of contents |
| [00. Overview](reference/00_overview.md) ([KR](reference/00_overview.kr.md))                | Architecture and SDK overview      |
| [01. Agent SDK](reference/01_agent_sdk.md) ([KR](reference/01_agent_sdk.kr.md))             | Claude Agent SDK integration       |
| [09. API Reference](reference/09_api_reference.md) ([KR](reference/09_api_reference.kr.md)) | Reference API guide                |
| [Generated API Docs](api/README.md)                                                         | TypeDoc-generated API reference    |
