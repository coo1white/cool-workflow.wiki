# Cool Workflow Project Index

Generated from the current repository code on 2026-08-25 by `npm run sync:project-index`.

## Snapshot

- Package: `cool-workflow`
- Version: `0.2.6`
- Source modules: `153`
- Workflow apps: `8`
- Docs: `59`
- Smoke tests: `260`
- Repository: https://github.com/coo1white/cool-workflow

## Architecture

```text
workflow app -> runner -> dispatch -> isolated workers
    -> results -> feedback/candidates -> verifier gate
    -> commit/checkpoint -> report/trust audit

multi-agent host -> topology -> blackboard/coordinator
    -> fanout/fanin -> candidate score/select
```

## Source Map

### Core runtime

| Module | Responsibility |
| --- | --- |
| [shell/orchestrator.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/orchestrator.ts) | Plans runs, loads workflows, records results, writes reports, and exposes runner commands (a thin facade over the shell functions below). |
| [shell/run-store.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/run-store.ts) | Persists run checkpoints, JSON state, run paths, and state migration entrypoints. |
| [core/state/state-node.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/state/state-node.ts) | Defines explicit state nodes, pipeline transitions, evidence checks, and node persistence. |
| [core/pipeline/contract.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/pipeline/contract.ts) | Builds the default pipeline contract used by run state. |
| [core/pipeline/runner.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/pipeline/runner.ts) | Finds runnable stages and advances/fails pipeline nodes with retry-aware errors. |
| [core/state/types.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/state/types.ts) | Owns the shared run/state types: WorkflowRun and everything it carries, StateNode, and the pipeline contract shape. |

### Verification and state gates

| Module | Responsibility |
| --- | --- |
| [shell/verifier.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/verifier.ts) | Validates result envelopes, findings, evidence, and run gate completion. |
| [shell/commit.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/commit.ts) | Creates verifier-gated commits and explicit manual checkpoints. |
| [core/multi-agent/candidate-scoring.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/multi-agent/candidate-scoring.ts) | Registers, scores, ranks, selects, rejects, and summarizes candidate outputs. |
| [core/pipeline/error-feedback.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/pipeline/error-feedback.ts) | Turns failures into persisted feedback records and correction tasks. |
| [shell/trust-audit.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/trust-audit.ts) | Records provenance, sandbox decisions, host attestations, and acceptance rationale. |

### Workers and policy

| Module | Responsibility |
| --- | --- |
| [shell/dispatch.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/dispatch.ts) | Selects runnable tasks and writes dispatch manifests. |
| [shell/worker-isolation.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/worker-isolation.ts) | Allocates worker scopes, writes manifests, records worker outputs, and validates boundaries. |
| [shell/sandbox-profile.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/sandbox-profile.ts) | Resolves named sandbox policy contracts and validates read/write/command/network boundaries. |
| [shell/harness.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/harness.ts) | Renders task files for dispatched work. |

### Multi-agent layer

| Module | Responsibility |
| --- | --- |
| [core/multi-agent/runtime.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/multi-agent/runtime.ts) | Persists multi-agent runs, roles, groups, memberships, fanouts, and fanins. |
| [core/multi-agent/coordinator.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/multi-agent/coordinator.ts) | Owns blackboard topics, messages, context, artifacts, snapshots, and coordinator decisions. |
| [core/multi-agent/topology.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/multi-agent/topology.ts) | Defines and applies official map-reduce, debate, and judge-panel topologies. |
| [shell/multi-agent-host.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/multi-agent-host.ts) | Provides the preferred host loop for run, status, step, blackboard, score, and select. |

### User and host surfaces

| Module | Responsibility |
| --- | --- |
| [cli.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/cli.ts) | Routes human CLI commands to runtime, app, topology, multi-agent, and operator flows. |
| [mcp-server.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/mcp-server.ts) | Exposes JSON-RPC/MCP tool parity for agent hosts. |
| [shell/operator-ux.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/operator-ux.ts) | Formats status, reports, graph, worker, candidate, feedback, commit, and trust summaries. |
| [shell/workflow-app-loader.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/workflow-app-loader.ts) | Validates app manifests and loads app entrypoints. |
| [core/workflow-apps/app-schema.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/workflow-apps/app-schema.ts) | Provides the fluent workflow, phase, task, artifact, and input API. |
| [shell/scheduler-io.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/scheduler-io.ts) | Runs wall-clock schedules, the desktop scheduler daemon tick, and routine triggers. |
| [core/version.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/version.ts) | Defines current package and state schema versions. |

### Other Source Modules

- [cli/dispatch.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/cli/dispatch.ts)
- [cli/entry.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/cli/entry.ts)
- [cli/global-flags.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/cli/global-flags.ts)
- [cli/io.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/cli/io.ts)
- [cli/parseargv.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/cli/parseargv.ts)
- [core/capability-data.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/capability-data.ts)
- [core/capability-table.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/capability-table.ts)
- [core/format/completion.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/format/completion.ts)
- [core/format/help.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/format/help.ts)
- [core/format/recovery-hint.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/format/recovery-hint.ts)
- [core/format/safe-json.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/format/safe-json.ts)
- [core/format/state-explosion-text.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/format/state-explosion-text.ts)
- [core/hash.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/hash.ts)
- [core/multi-agent/collaboration.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/multi-agent/collaboration.ts)
- [core/multi-agent/eval-replay.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/multi-agent/eval-replay.ts)
- [core/multi-agent/trust-policy.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/multi-agent/trust-policy.ts)
- [core/pipeline/commit-gate.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/pipeline/commit-gate.ts)
- [core/pipeline/dispatch.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/pipeline/dispatch.ts)
- [core/pipeline/drive-decide.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/pipeline/drive-decide.ts)
- [core/pipeline/loop-expansion.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/pipeline/loop-expansion.ts)
- [core/pipeline/result-normalize.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/pipeline/result-normalize.ts)
- [core/state/contract-migration.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/state/contract-migration.ts)
- [core/state/migrations.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/state/migrations.ts)
- [core/state/node-projection.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/state/node-projection.ts)
- [core/state/node-snapshot.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/state/node-snapshot.ts)
- [core/state/run-paths.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/state/run-paths.ts)
- [core/state/schema-validate.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/state/schema-validate.ts)
- [core/state/schema.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/state/schema.ts)
- [core/state/state-explosion/digest.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/state/state-explosion/digest.ts)
- [core/state/state-explosion/graph.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/state/state-explosion/graph.ts)
- [core/state/state-explosion/helpers.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/state/state-explosion/helpers.ts)
- [core/state/state-explosion/report.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/state/state-explosion/report.ts)
- [core/state/state-explosion/size.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/state/state-explosion/size.ts)
- [core/state/validation.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/state/validation.ts)
- [core/trust/evidence-grounding.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/trust/evidence-grounding.ts)
- [core/trust/ledger.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/trust/ledger.ts)
- [core/trust/telemetry-attestation.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/trust/telemetry-attestation.ts)
- [core/trust/telemetry-ledger.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/trust/telemetry-ledger.ts)
- [core/types.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/types.ts)
- [core/types/boundary.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/types/boundary.ts)
- [core/types/execution-backend.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/types/execution-backend.ts)
- [core/types/observability.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/types/observability.ts)
- [core/util/cli-args.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/util/cli-args.ts)
- [core/util/collate.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/util/collate.ts)
- [core/util/numeric-flag.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/core/util/numeric-flag.ts)
- [mcp/dispatch.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/mcp/dispatch.ts)
- [mcp/server.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/mcp/server.ts)
- [mcp/tool-process.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/mcp/tool-process.ts)
- [shell/agent-config.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/agent-config.ts)
- [shell/app-run-cli.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/app-run-cli.ts)
- [shell/audit-cli.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/audit-cli.ts)
- [shell/audit-provenance.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/audit-provenance.ts)
- [shell/candidate-scoring-io.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/candidate-scoring-io.ts)
- [shell/collaboration-io.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/collaboration-io.ts)
- [shell/commit-summary.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/commit-summary.ts)
- [shell/coordinator-io.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/coordinator-io.ts)
- [shell/demo-cli.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/demo-cli.ts)
- [shell/doctor.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/doctor.ts)
- [shell/drive.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/drive.ts)
- [shell/error-feedback-io.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/error-feedback-io.ts)
- [shell/eval-io.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/eval-io.ts)
- [shell/eval-text.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/eval-text.ts)
- [shell/evidence-reasoning.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/evidence-reasoning.ts)
- [shell/exec-backend-cli.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/exec-backend-cli.ts)
- [shell/execution-backend/agent.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/execution-backend/agent.ts)
- [shell/execution-backend/ci.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/execution-backend/ci.ts)
- [shell/execution-backend/container.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/execution-backend/container.ts)
- [shell/execution-backend/envelopes.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/execution-backend/envelopes.ts)
- [shell/execution-backend/local.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/execution-backend/local.ts)
- [shell/execution-backend/probes.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/execution-backend/probes.ts)
- [shell/execution-backend/registry.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/execution-backend/registry.ts)
- [shell/execution-backend/remote.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/execution-backend/remote.ts)
- [shell/execution-backend/types.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/execution-backend/types.ts)
- [shell/feedback-cli.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/feedback-cli.ts)
- [shell/feedback-operations.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/feedback-operations.ts)
- [shell/fs-atomic.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/fs-atomic.ts)
- [shell/ledger-cli.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/ledger-cli.ts)
- [shell/ledger-io.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/ledger-io.ts)
- [shell/man-cli.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/man-cli.ts)
- [shell/metrics-cli.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/metrics-cli.ts)
- [shell/multi-agent-cli.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/multi-agent-cli.ts)
- [shell/multi-agent-io.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/multi-agent-io.ts)
- [shell/multi-agent-operator-ux.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/multi-agent-operator-ux.ts)
- [shell/node-store.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/node-store.ts)
- [shell/observability-format.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/observability-format.ts)
- [shell/observability-intake.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/observability-intake.ts)
- [shell/observability.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/observability.ts)
- [shell/onramp.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/onramp.ts)
- [shell/operator-ux-text.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/operator-ux-text.ts)
- [shell/perf-trace.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/perf-trace.ts)
- [shell/pipeline-cli.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/pipeline-cli.ts)
- [shell/pipeline.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/pipeline.ts)
- [shell/reclamation-io.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/reclamation-io.ts)
- [shell/registry-cli.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/registry-cli.ts)
- [shell/remote-source.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/remote-source.ts)
- [shell/report-cli.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/report-cli.ts)
- [shell/report-view-cli.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/report-view-cli.ts)
- [shell/report.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/report.ts)
- [shell/reporter.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/reporter.ts)
- [shell/run-export-cli.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/run-export-cli.ts)
- [shell/run-export.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/run-export.ts)
- [shell/run-registry-io.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/run-registry-io.ts)
- [shell/scheduling-io.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/scheduling-io.ts)
- [shell/state-cli.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/state-cli.ts)
- [shell/state-explosion-cli.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/state-explosion-cli.ts)
- [shell/telemetry-cli.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/telemetry-cli.ts)
- [shell/telemetry-demo.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/telemetry-demo.ts)
- [shell/telemetry-ledger-io.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/telemetry-ledger-io.ts)
- [shell/term.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/term.ts)
- [shell/topology-io.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/topology-io.ts)
- [shell/trust-policy-io.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/trust-policy-io.ts)
- [shell/workbench-host.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/workbench-host.ts)
- [shell/workbench-text.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/workbench-text.ts)
- [shell/workbench.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/workbench.ts)
- [shell/worker-cli.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/shell/worker-cli.ts)
- [wiring/capability-table/basics.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/wiring/capability-table/basics.ts)
- [wiring/capability-table/exec-backend.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/wiring/capability-table/exec-backend.ts)
- [wiring/capability-table/index.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/wiring/capability-table/index.ts)
- [wiring/capability-table/multi-agent.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/wiring/capability-table/multi-agent.ts)
- [wiring/capability-table/parity.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/wiring/capability-table/parity.ts)
- [wiring/capability-table/pipeline.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/wiring/capability-table/pipeline.ts)
- [wiring/capability-table/registry-core.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/wiring/capability-table/registry-core.ts)
- [wiring/capability-table/reporting.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/wiring/capability-table/reporting.ts)
- [wiring/capability-table/scheduling-registry.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/wiring/capability-table/scheduling-registry.ts)
- [wiring/capability-table/state.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/wiring/capability-table/state.ts)
- [wiring/capability-table/trust-ledger.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/wiring/capability-table/trust-ledger.ts)
- [wiring/capability-table/workflow-apps.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/wiring/capability-table/workflow-apps.ts)

## Workflow Apps

| App | Type | Inputs | Sandbox | Source |
| --- | --- | --- | --- | --- |
| `architecture-review` - Map a repository architecture, assess risks, verify important findings, and synthesize an evidence-backed verdict. | canonical | `repo`, `question`, `invariant`, `focus` | `readonly` | [manifest](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/architecture-review/app.json) / [workflow](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/architecture-review/workflow.js) |
| `architecture-review-fast` - Run a shorter architecture review with parallel map and assess phases for faster first results. | canonical | `repo`, `question`, `invariant`, `focus`, `sourceContext`, `sourceContextDigest` | `readonly` | [manifest](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/architecture-review-fast/app.json) / [workflow](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/architecture-review-fast/workflow.js) |
| `end-to-end-golden-path` - Deterministic one-worker workflow app for proving the CW integration chain. | userland | `question` | `readonly` | [manifest](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/end-to-end-golden-path/app.json) / [workflow](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/end-to-end-golden-path/workflow.js) |
| `pdca-blackboard-loop` - Three agents use one blackboard to plan, build, check, and choose the next step. | example | `goal`, `repo`, `acceptance` | `readonly`, `workspace-write` | [manifest](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/pdca-blackboard-loop/app.json) / [workflow](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/pdca-blackboard-loop/workflow.js) |
| `pr-review-fix-ci` - Review a pull request or branch, inspect CI failures, diagnose actionable issues, optionally patch, verify, and summarize with evidence. | canonical | `repo`, `pr`, `branch`, `base`, `ci`, `mode` | `readonly`, `workspace-write` | [manifest](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/pr-review-fix-ci/app.json) / [workflow](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/pr-review-fix-ci/workflow.js) |
| `release-cut` - Prepare a release with checklist discipline: version checks, changelog, tests, packaging, release notes, and final verification. | canonical | `repo`, `version`, `previousVersion`, `releaseBranch`, `dryRun` | `readonly`, `workspace-write` | [manifest](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/release-cut/app.json) / [workflow](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/release-cut/workflow.js) |
| `research-synthesis` - Split a research question into claims, investigate sources, cross-check evidence, verify claims, and synthesize a concise answer. | canonical | `question`, `source`, `scope`, `freshness` | `readonly`, `locked-down` | [manifest](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/research-synthesis/app.json) / [workflow](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/research-synthesis/workflow.js) |
| `workflow-app-framework-demo` - Small framework app showing inputs, phases, evidence gates, and sandbox profile hints. | example | `question` | `readonly`, `workspace-write` | [manifest](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/workflow-app-framework-demo/app.json) / [workflow](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/workflow-app-framework-demo/workflow.js) |

## Documentation Map

- [Agent Delegation Drive](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/agent-delegation-drive.7.md)
- [CANDIDATE-SCORING(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/candidate-scoring.7.md)
- [Canonical Workflow Apps](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/canonical-workflow-apps.7.md)
- [CAPABILITY-TOPOLOGY-REGISTRY(7) — Cool Workflow Agent-Driven Self-Evolution](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/capability-topology-registry.7.md)
- [CLI ↔ MCP Parity](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/cli-mcp-parity.7.md)
- [Contract Migration Tooling](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/contract-migration-tooling.7.md)
- [Control-Plane Scheduling](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/control-plane-scheduling.7.md)
- [Coordinator / Blackboard](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/coordinator-blackboard.7.md)
- [Cross-Agent Handoff Ledger](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/cross-agent-ledger.7.md)
- [DEMO(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/demo.7.md)
- [DOCTOR(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/doctor.7.md)
- [Dogfood One Real Repo](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/dogfood-one-real-repo.7.md)
- [Durable State & Locking](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/durable-state-and-locking.7.md)
- [End-to-End Golden Path](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/end-to-end-golden-path.7.md)
- [ERROR-FEEDBACK(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/error-feedback.7.md)
- [Evidence Adoption Reasoning Chain](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/evidence-adoption-reasoning-chain.7.md)
- [EXECUTION-BACKENDS(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/execution-backends.7.md)
- [FIX(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/fix.7.md)
- [Getting Started](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/getting-started.md)
- [Handoff ledger — shared-repo setup (T2a)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/handoff-setup.md)
- [Cool Workflow Docs](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/index.md)
- [INIT(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/init.7.md)
- [MCP App Surface](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/mcp-app-surface.7.md)
- [Multi-Agent CLI + MCP Surface](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/multi-agent-cli-mcp-surface.7.md)
- [Multi-Agent Eval & Replay Harness](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/multi-agent-eval-replay-harness.7.md)
- [Multi-Agent Operator UX](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/multi-agent-operator-ux.7.md)
- [Multi-Agent Runtime Core](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/multi-agent-runtime-core.7.md)
- [Multi-Agent Topologies](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/multi-agent-topologies.7.md)
- [Multi-Agent Trust / Policy / Audit](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/multi-agent-trust-policy-audit.7.md)
- [Multi-Vendor Agent Standards](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/multi-vendor-agent-standards.7.md)
- [Node Snapshot / Diff / Replay](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/node-snapshot-diff-replay.7.md)
- [Observability + Cost Accounting](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/observability-cost-accounting.7.md)
- [Operator UX](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/operator-ux.7.md)
- [PIPELINE-RUNNER(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/pipeline-runner.7.md)
- [PIPELINE-VERBS(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/pipeline-verbs.7.md)
- [Cool Workflow Project Index](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/project-index.md)
- [Real Execution Backend Integrations](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/real-execution-backends.7.md)
- [Release And Migration Discipline](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/release-and-migration.7.md)
- [Cool Workflow Release History](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/release-history.md)
- [Release Tooling](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/release-tooling.7.md)
- [Remote-Source Review (`--link`)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/remote-source-review.7.md)
- [Verifiable Report Bundle](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/report-verifiable-bundle.7.md)
- [ROUTINE(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/routine.7.md)
- [Run Registry / Control Plane](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/run-registry-control-plane.7.md)
- [Run Retention & Provable Reclamation](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/run-retention-reclamation.7.md)
- [SANDBOX-PROFILES(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/sandbox-profiles.7.md)
- [Security / Trust Hardening](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/security-trust-hardening.7.md)
- [Source Context Profiles](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/source-context-profiles.7.md)
- [State Explosion Management](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/state-explosion-management.7.md)
- [STATE-NODE(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/state-node.7.md)
- [Team Collaboration](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/team-collaboration.7.md)
- [Trust Audit Anchor](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/trust-audit-anchor.7.md)
- [Trust Model & Limitations](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/trust-model.md)
- [Unix-Inspired Workflow Principles](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/unix-principles.md)
- [Vendor Manifest Loadability](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/vendor-manifest-loadability.7.md)
- [VERIFIER-GATED-COMMIT(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/verifier-gated-commit.7.md)
- [Web / Desktop Workbench](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/web-desktop-workbench.7.md)
- [WORKER-ISOLATION(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/worker-isolation.7.md)
- [Workflow App framework](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/workflow-app-framework.7.md)

## Test Surface

Smoke tests mirror the public contracts. The high-signal suites are:

- [agent-auto-detect-gemini-native-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/agent-auto-detect-gemini-native-smoke.js)
- [agent-backend-concurrent-user-env-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/agent-backend-concurrent-user-env-smoke.js)
- [agent-backend-sandbox-deny-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/agent-backend-sandbox-deny-smoke.js)
- [agent-backend-user-env-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/agent-backend-user-env-smoke.js)
- [agent-config-atomic-write-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/agent-config-atomic-write-smoke.js)
- [agent-delegation-drive-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/agent-delegation-drive-smoke.js)
- [agent-stream-gate-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/agent-stream-gate-smoke.js)
- [append-run-node-no-realloc-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/append-run-node-no-realloc-smoke.js)
- [architecture-review-fast-automation-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/architecture-review-fast-automation-smoke.js)
- [architecture-review-fast-phase-cache-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/architecture-review-fast-phase-cache-smoke.js)
- [architecture-review-fast-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/architecture-review-fast-smoke.js)
- [architecture-review-question-aware-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/architecture-review-question-aware-smoke.js)
- [artifact-integrity-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/artifact-integrity-smoke.js)
- [audit-verify-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/audit-verify-smoke.js)
- [backend-registry-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/backend-registry-smoke.js)
- [batch-delegate-error-flush-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/batch-delegate-error-flush-smoke.js)
- [batch-output-overflow-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/batch-output-overflow-smoke.js)
- [bench-run-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/bench-run-smoke.js)
- [blackboard-state-explosion-management-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/blackboard-state-explosion-management-smoke.js)
- [block-unapproved-tag-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/block-unapproved-tag-smoke.js)
- [budget-scaling-loop-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/budget-scaling-loop-smoke.js)
- [bump-version-idempotent-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/bump-version-idempotent-smoke.js)
- [candidate-scoring-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/candidate-scoring-smoke.js)
- [canonical-workflow-apps-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/canonical-workflow-apps-smoke.js)
- [citation-check-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/citation-check-smoke.js)
- [claude-p-agent-wrapper-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/claude-p-agent-wrapper-smoke.js)
- [cli-arg-parsing-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/cli-arg-parsing-smoke.js)
- [cli-command-surface-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/cli-command-surface-smoke.js)
- [cli-epipe-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/cli-epipe-smoke.js)
- [cli-format-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/cli-format-smoke.js)
- [cli-handler-clones-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/cli-handler-clones-smoke.js)
- [cli-handler-eval-node-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/cli-handler-eval-node-smoke.js)
- [cli-handler-maintenance-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/cli-handler-maintenance-smoke.js)
- [cli-handler-workbench-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/cli-handler-workbench-smoke.js)
- [cli-io-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/cli-io-smoke.js)
- [cli-jsonmode-parity-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/cli-jsonmode-parity-smoke.js)
- [cli-mcp-parity-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/cli-mcp-parity-smoke.js)
- [cli-progress-summary-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/cli-progress-summary-smoke.js)
- [cli-recoverable-errors-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/cli-recoverable-errors-smoke.js)
- [cli-render-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/cli-render-smoke.js)
- [clones-gc-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/clones-gc-smoke.js)
- [codex-agent-wrapper-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/codex-agent-wrapper-smoke.js)
- [collaboration-ops-unit-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/collaboration-ops-unit-smoke.js)
- [commit-snapshot-slim-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/commit-snapshot-slim-smoke.js)
- [concurrency-default-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/concurrency-default-smoke.js)
- [concurrent-failure-semantics-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/concurrent-failure-semantics-smoke.js)
- [concurrent-subworkflow-cache-nesting-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/concurrent-subworkflow-cache-nesting-smoke.js)
- [concurrent-subworkflow-no-wasted-spawn-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/concurrent-subworkflow-no-wasted-spawn-smoke.js)
- [concurrent-subworkflow-only-batch-sigkill-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/concurrent-subworkflow-only-batch-sigkill-smoke.js)
- [concurrent-workflow-dsl-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/concurrent-workflow-dsl-smoke.js)
- [container-backend-sandbox-deny-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/container-backend-sandbox-deny-smoke.js)
- [context-profile-snapshot-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/context-profile-snapshot-smoke.js)
- [contract-migration-tooling-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/contract-migration-tooling-smoke.js)
- [control-plane-scheduling-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/control-plane-scheduling-smoke.js)
- [coordinator-blackboard-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/coordinator-blackboard-smoke.js)
- [coordinator-messages-jsonl-atomic-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/coordinator-messages-jsonl-atomic-smoke.js)
- [coordinator-messages-jsonl-dirty-append-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/coordinator-messages-jsonl-dirty-append-smoke.js)
- [coordinator-topology-persist-dirty-tracking-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/coordinator-topology-persist-dirty-tracking-smoke.js)
- [cw-help-per-command-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/cw-help-per-command-smoke.js)
- [dead-export-removal-guard-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/dead-export-removal-guard-smoke.js)
- [deepseek-agent-wrapper-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/deepseek-agent-wrapper-smoke.js)
- [deferred-checkpoint-batching-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/deferred-checkpoint-batching-smoke.js)
- [demo-bundle-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/demo-bundle-smoke.js)
- [det-ids-b-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/det-ids-b-smoke.js)
- [dispatch-legacy-burndown-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/dispatch-legacy-burndown-smoke.js)
- [doctor-audit-integrity-repair-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/doctor-audit-integrity-repair-smoke.js)
- [doctor-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/doctor-smoke.js)
- [dogfood-architecture-review-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/dogfood-architecture-review-smoke.js)
- [dogfood-release-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/dogfood-release-smoke.js)
- [drive-async-real-signal-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/drive-async-real-signal-smoke.js)
- [drive-concurrency-flag-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/drive-concurrency-flag-smoke.js)
- [drive-concurrent-round-sigkill-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/drive-concurrent-round-sigkill-smoke.js)
- [drive-exhaustion-blocked-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/drive-exhaustion-blocked-smoke.js)
- [drive-round-cache-serial-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/drive-round-cache-serial-smoke.js)
- [drive-run-mutex-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/drive-run-mutex-smoke.js)
- [durable-atomic-write-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/durable-atomic-write-smoke.js)
- [end-to-end-demo-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/end-to-end-demo-smoke.js)
- [end-to-end-golden-path-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/end-to-end-golden-path-smoke.js)
- [endpoint-concurrent-round-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/endpoint-concurrent-round-smoke.js)
- [enforcement-labels-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/enforcement-labels-smoke.js)
- [error-feedback-resolution-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/error-feedback-resolution-smoke.js)
- [error-feedback-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/error-feedback-smoke.js)
- [eval-replay-stale-cache-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/eval-replay-stale-cache-smoke.js)
- [evidence-adoption-reasoning-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/evidence-adoption-reasoning-smoke.js)
- [evidence-content-extraction-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/evidence-content-extraction-smoke.js)
- [exec-child-termination-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/exec-child-termination-smoke.js)
- [exec-vendor-reap-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/exec-vendor-reap-smoke.js)
- [execution-backend-agent-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/execution-backend-agent-smoke.js)
- [execution-backend-ci-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/execution-backend-ci-smoke.js)
- [execution-backends-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/execution-backends-smoke.js)
- [feedback-ops-unit-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/feedback-ops-unit-smoke.js)
- [freebsd-audit-fixes-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/freebsd-audit-fixes-smoke.js)
- [fs-atomic-lock-steal-race-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/fs-atomic-lock-steal-race-smoke.js)
- [gc-reclamation-state-lock-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/gc-reclamation-state-lock-smoke.js)
- [gemini-agent-wrapper-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/gemini-agent-wrapper-smoke.js)
- [gemini-opencode-agent-wrapper-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/gemini-opencode-agent-wrapper-smoke.js)
- [h7-custom-profile-persist-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/h7-custom-profile-persist-smoke.js)
- [headline-commands-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/headline-commands-smoke.js)
- [http-delegate-child-multibyte-stdin-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/http-delegate-child-multibyte-stdin-smoke.js)
- [incremental-resume-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/incremental-resume-smoke.js)
- [lang-policy-check-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/lang-policy-check-smoke.js)
- [ledger-apply-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/ledger-apply-smoke.js)
- [ledger-resolution-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/ledger-resolution-smoke.js)
- [ledger-verify-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/ledger-verify-smoke.js)
- [loop-bounded-expansion-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/loop-bounded-expansion-smoke.js)
- [man-run-registry-traversal-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/man-run-registry-traversal-smoke.js)
- [manifest-vendor-registry-failclosed-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/manifest-vendor-registry-failclosed-smoke.js)
- [mcp-app-surface-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/mcp-app-surface-smoke.js)
- [mcp-control-process-responsiveness-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/mcp-control-process-responsiveness-smoke.js)
- [mcp-ping-and-arg-coercion-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/mcp-ping-and-arg-coercion-smoke.js)
- [mcp-protocol-version-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/mcp-protocol-version-smoke.js)
- [mcp-queue-epipe-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/mcp-queue-epipe-smoke.js)
- [mcp-surface-registry-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/mcp-surface-registry-smoke.js)
- [mcp-tool-authority-policy-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/mcp-tool-authority-policy-smoke.js)
- [mcp-tool-call-coverage-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/mcp-tool-call-coverage-smoke.js)
- [mcp-tool-call-error-isresult-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/mcp-tool-call-error-isresult-smoke.js)
- [mcp-tool-process-lifecycle-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/mcp-tool-process-lifecycle-smoke.js)
- [mcp-tool-shutdown-containment-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/mcp-tool-shutdown-containment-smoke.js)
- [mcp-untrusted-content-advisory-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/mcp-untrusted-content-advisory-smoke.js)
- [metrics-summary-limit-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/metrics-summary-limit-smoke.js)
- [missing-artifact-gate-live-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/missing-artifact-gate-live-smoke.js)
- [multi-agent-cli-mcp-surface-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/multi-agent-cli-mcp-surface-smoke.js)
- [multi-agent-eval-determinism-regression-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/multi-agent-eval-determinism-regression-smoke.js)
- [multi-agent-eval-replay-harness-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/multi-agent-eval-replay-harness-smoke.js)
- [multi-agent-eval-replay-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/multi-agent-eval-replay-smoke.js)
- [multi-agent-operator-ux-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/multi-agent-operator-ux-smoke.js)
- [multi-agent-runtime-core-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/multi-agent-runtime-core-smoke.js)
- [multi-agent-state-lock-concurrency-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/multi-agent-state-lock-concurrency-smoke.js)
- [multi-agent-topologies-debate-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/multi-agent-topologies-debate-smoke.js)
- [multi-agent-topologies-judge-panel-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/multi-agent-topologies-judge-panel-smoke.js)
- [multi-agent-topologies-map-reduce-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/multi-agent-topologies-map-reduce-smoke.js)
- [multi-agent-trust-policy-audit-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/multi-agent-trust-policy-audit-smoke.js)
- [no-false-green-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/no-false-green-smoke.js)
- [node-snapshot-diff-replay-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/node-snapshot-diff-replay-smoke.js)
- [npm-global-install-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/npm-global-install-smoke.js)
- [npm-trusted-publish-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/npm-trusted-publish-smoke.js)
- [numeric-flag-parsing-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/numeric-flag-parsing-smoke.js)
- [observability-cost-accounting-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/observability-cost-accounting-smoke.js)
- [one-way-boundary-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/one-way-boundary-smoke.js)
- [onramp-baseref-failclosed-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/onramp-baseref-failclosed-smoke.js)
- [onramp-check-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/onramp-check-smoke.js)
- [opencode-agent-wrapper-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/opencode-agent-wrapper-smoke.js)
- [operator-ux-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/operator-ux-smoke.js)
- [orphan-runs-gc-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/orphan-runs-gc-smoke.js)
- [parallel-onramp-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/parallel-onramp-smoke.js)
- [parity-cli-reachability-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/parity-cli-reachability-smoke.js)
- [parity-doc-sync-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/parity-doc-sync-smoke.js)
- [parse-guard-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/parse-guard-smoke.js)
- [parse-hardening-round2-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/parse-hardening-round2-smoke.js)
- [path-containment-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/path-containment-smoke.js)
- [pdca-blackboard-loop-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/pdca-blackboard-loop-smoke.js)
- [pii-redaction-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/pii-redaction-smoke.js)
- [pipeline-auto-advance-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/pipeline-auto-advance-smoke.js)
- [pipeline-runner-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/pipeline-runner-smoke.js)
- [project-index-sync-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/project-index-sync-smoke.js)
- [purity-gate-dynamic-import-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/purity-gate-dynamic-import-smoke.js)
- [quickstart-bundle-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/quickstart-bundle-smoke.js)
- [quickstart-check-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/quickstart-check-smoke.js)
- [quickstart-corpus-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/quickstart-corpus-smoke.js)
- [quickstart-no-agent-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/quickstart-no-agent-smoke.js)
- [quickstart-readme-path-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/quickstart-readme-path-smoke.js)
- [quickstart-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/quickstart-smoke.js)
- [readme-sync-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/readme-sync-smoke.js)
- [readme-trust-claim-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/readme-trust-claim-smoke.js)
- [real-execution-backends-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/real-execution-backends-smoke.js)
- [registry-corrupt-fail-closed-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/registry-corrupt-fail-closed-smoke.js)
- [registry-corrupt-state-distinct-error-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/registry-corrupt-state-distinct-error-smoke.js)
- [registry-refresh-no-double-scan-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/registry-refresh-no-double-scan-smoke.js)
- [release-check-skip-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/release-check-skip-smoke.js)
- [release-flow-cut-hardening-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/release-flow-cut-hardening-smoke.js)
- [release-flow-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/release-flow-smoke.js)
- [release-gate-detached-head-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/release-gate-detached-head-smoke.js)
- [release-gate-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/release-gate-smoke.js)
- [release-oneclick-resume-repush-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/release-oneclick-resume-repush-smoke.js)
- [release-oneclick-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/release-oneclick-smoke.js)
- [release-pipeline-hygiene-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/release-pipeline-hygiene-smoke.js)
- [release-tooling-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/release-tooling-smoke.js)
- [remote-link-archive-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/remote-link-archive-smoke.js)
- [remote-link-git-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/remote-link-git-smoke.js)
- [report-bundle-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/report-bundle-smoke.js)
- [report-pubkey-pin-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/report-pubkey-pin-smoke.js)
- [report-verify-bundle-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/report-verify-bundle-smoke.js)
- [result-normalize-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/result-normalize-smoke.js)
- [robustness-failclosed-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/robustness-failclosed-smoke.js)
- [robustness-hardening-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/robustness-hardening-smoke.js)
- [run-all-agent-env-hermetic-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/run-all-agent-env-hermetic-smoke.js)
- [run-all-json-summary-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/run-all-json-summary-smoke.js)
- [run-archive-intake-limits-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/run-archive-intake-limits-smoke.js)
- [run-export-cross-machine-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/run-export-cross-machine-smoke.js)
- [run-export-import-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/run-export-import-smoke.js)
- [run-export-restore-rerun-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/run-export-restore-rerun-smoke.js)
- [run-export-restore-resume-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/run-export-restore-resume-smoke.js)
- [run-fixture-compat-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/run-fixture-compat-smoke.js)
- [run-import-canonical-table-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/run-import-canonical-table-smoke.js)
- [run-import-path-traversal-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/run-import-path-traversal-smoke.js)
- [run-import-tamper-failclosed-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/run-import-tamper-failclosed-smoke.js)
- [run-inspect-archive-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/run-inspect-archive-smoke.js)
- [run-paths-shell-boundary-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/run-paths-shell-boundary-smoke.js)
- [run-registry-control-plane-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/run-registry-control-plane-smoke.js)
- [run-restore-failclosed-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/run-restore-failclosed-smoke.js)
- [run-resume-drive-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/run-resume-drive-smoke.js)
- [run-retention-reclamation-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/run-retention-reclamation-smoke.js)
- [run-state-lock-concurrency-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/run-state-lock-concurrency-smoke.js)
- [sample-determinism-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/sample-determinism-smoke.js)
- [sandbox-env-batch-hardening-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/sandbox-env-batch-hardening-smoke.js)
- [sandbox-profile-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/sandbox-profile-smoke.js)
- [sched-input-bounds-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/sched-input-bounds-smoke.js)
- [sched-policy-validation-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/sched-policy-validation-smoke.js)
- [schedule-routine-daemon-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/schedule-routine-daemon-smoke.js)
- [scheduling-routine-lock-concurrency-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/scheduling-routine-lock-concurrency-smoke.js)
- [schema-validation-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/schema-validation-smoke.js)
- [schema-version-definition-guard-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/schema-version-definition-guard-smoke.js)
- [security-trust-hardening-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/security-trust-hardening-smoke.js)
- [self-audit-hardening-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/self-audit-hardening-smoke.js)
- [shell-backend-structural-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/shell-backend-structural-smoke.js)
- [sigint-sigterm-drive-loop-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/sigint-sigterm-drive-loop-smoke.js)
- [smoke-duration-scheduling-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/smoke-duration-scheduling-smoke.js)
- [source-context-batch-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/source-context-batch-smoke.js)
- [source-context-external-repo-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/source-context-external-repo-smoke.js)
- [source-context-glob-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/source-context-glob-smoke.js)
- [source-context-onramp-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/source-context-onramp-smoke.js)
- [source-context-profile-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/source-context-profile-smoke.js)
- [state-node-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/state-node-smoke.js)
- [status-run-flag-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/status-run-flag-smoke.js)
- [sub-workflow-nesting-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/sub-workflow-nesting-smoke.js)
- [summary-show-no-checkpoint-write-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/summary-show-no-checkpoint-write-smoke.js)
- [surface-explicit-cwd-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/surface-explicit-cwd-smoke.js)
- [tamper-evidence-demo-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/tamper-evidence-demo-smoke.js)
- [team-collaboration-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/team-collaboration-smoke.js)
- [telemetry-attest-wrap-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/telemetry-attest-wrap-smoke.js)
- [telemetry-attestation-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/telemetry-attestation-smoke.js)
- [telemetry-fail-closed-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/telemetry-fail-closed-smoke.js)
- [telemetry-ledger-append-lock-concurrency-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/telemetry-ledger-append-lock-concurrency-smoke.js)
- [telemetry-ledger-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/telemetry-ledger-smoke.js)
- [telemetry-metrics-coverage-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/telemetry-metrics-coverage-smoke.js)
- [telemetry-verify-signatures-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/telemetry-verify-signatures-smoke.js)
- [token-budget-enforcement-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/token-budget-enforcement-smoke.js)
- [trust-audit-anchor-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/trust-audit-anchor-smoke.js)
- [trust-audit-append-lock-concurrency-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/trust-audit-append-lock-concurrency-smoke.js)
- [trust-audit-append-tail-cache-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/trust-audit-append-tail-cache-smoke.js)
- [trust-audit-ensure-create-no-truncate-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/trust-audit-ensure-create-no-truncate-smoke.js)
- [trust-audit-summary-durable-write-skip-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/trust-audit-summary-durable-write-skip-smoke.js)
- [trust-audit-torn-tail-append-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/trust-audit-torn-tail-append-smoke.js)
- [vendor-manifest-load-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/vendor-manifest-load-smoke.js)
- [vendor-preflight-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/vendor-preflight-smoke.js)
- [verdict-prior-findings-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/verdict-prior-findings-smoke.js)
- [verdict-signing-workflow-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/verdict-signing-workflow-smoke.js)
- [verifier-gated-commit-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/verifier-gated-commit-smoke.js)
- [verify-audit-cites-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/verify-audit-cites-smoke.js)
- [verify-bump-reproduction-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/verify-bump-reproduction-smoke.js)
- [verify-import-audit-chain-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/verify-import-audit-chain-smoke.js)
- [web-desktop-workbench-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/web-desktop-workbench-smoke.js)
- [wiring-lazy-shell-imports-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/wiring-lazy-shell-imports-smoke.js)
- [workbench-load-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/workbench-load-smoke.js)
- [workbench-port-range-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/workbench-port-range-smoke.js)
- [worker-accept-path-architecture-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/worker-accept-path-architecture-smoke.js)
- [worker-isolation-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/worker-isolation-smoke.js)
- [worker-off-target-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/worker-off-target-smoke.js)
- [worker-retry-count-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/worker-retry-count-smoke.js)
- [workflow-app-framework-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/workflow-app-framework-smoke.js)

## Sync Targets

- Repository docs: [docs/project-index.md](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/project-index.md)
- Obsidian vault (optional): set `CW_OBSIDIAN_VAULT` to your local vault path.
- GitHub Wiki: the `cool-workflow.wiki` working tree (override with `CW_GITHUB_WIKI_DIR`).

## Maintenance

Run this after changing source modules, workflow app manifests, public docs, or smoke test coverage:

```bash
cd plugins/cool-workflow
npm run sync:project-index
```

Then review the Obsidian page and GitHub Wiki working tree before publishing wiki changes.
