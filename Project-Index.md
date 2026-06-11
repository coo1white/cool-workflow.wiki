# Cool Workflow Project Index

Generated from the current repository code on 2026-06-11 by `npm run sync:project-index`.

## Snapshot

- Package: `cool-workflow`
- Version: `0.1.78`
- Source modules: `58`
- Workflow apps: `6`
- Docs: `46`
- Smoke tests: `69`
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
| [orchestrator.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/orchestrator.ts) | Plans runs, loads workflows, records results, writes reports, and exposes runner commands. |
| [state.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/state.ts) | Persists run checkpoints, JSON state, run paths, and state migration entrypoints. |
| [state-node.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/state-node.ts) | Defines explicit state nodes, pipeline transitions, evidence checks, and node persistence. |
| [pipeline-contract.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/pipeline-contract.ts) | Builds the default pipeline contract used by run state. |
| [pipeline-runner.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/pipeline-runner.ts) | Finds runnable stages and advances/fails pipeline nodes with retry-aware errors. |
| [types.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/types.ts) | Owns the shared workflow, run, app, evidence, worker, candidate, audit, and topology types. |

### Verification and state gates

| Module | Responsibility |
| --- | --- |
| [verifier.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/verifier.ts) | Validates result envelopes, findings, evidence, and run gate completion. |
| [commit.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/commit.ts) | Creates verifier-gated commits and explicit manual checkpoints. |
| [candidate-scoring.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/candidate-scoring.ts) | Registers, scores, ranks, selects, rejects, and summarizes candidate outputs. |
| [error-feedback.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/error-feedback.ts) | Turns failures into persisted feedback records and correction tasks. |
| [trust-audit.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/trust-audit.ts) | Records provenance, sandbox decisions, host attestations, and acceptance rationale. |

### Workers and policy

| Module | Responsibility |
| --- | --- |
| [dispatch.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/dispatch.ts) | Selects runnable tasks and writes dispatch manifests. |
| [worker-isolation.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/worker-isolation.ts) | Allocates worker scopes, writes manifests, records worker outputs, and validates boundaries. |
| [sandbox-profile.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/sandbox-profile.ts) | Resolves named sandbox policy contracts and validates read/write/command/network boundaries. |
| [harness.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/harness.ts) | Renders task files for dispatched work. |

### Multi-agent layer

| Module | Responsibility |
| --- | --- |
| [multi-agent.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/multi-agent.ts) | Persists multi-agent runs, roles, groups, memberships, fanouts, and fanins. |
| [coordinator.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/coordinator.ts) | Owns blackboard topics, messages, context, artifacts, snapshots, and coordinator decisions. |
| [topology.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/topology.ts) | Defines and applies official map-reduce, debate, and judge-panel topologies. |
| [multi-agent-host.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/multi-agent-host.ts) | Provides the preferred host loop for run, status, step, blackboard, score, and select. |

### User and host surfaces

| Module | Responsibility |
| --- | --- |
| [cli.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/cli.ts) | Routes human CLI commands to runtime, app, topology, multi-agent, and operator flows. |
| [mcp-server.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/mcp-server.ts) | Exposes JSON-RPC/MCP tool parity for agent hosts. |
| [operator-ux.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/operator-ux.ts) | Formats status, reports, graph, worker, candidate, feedback, commit, and trust summaries. |
| [workflow-app-framework.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/workflow-app-framework.ts) | Validates app manifests and loads app entrypoints. |
| [workflow-api.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/workflow-api.ts) | Provides the fluent workflow, phase, task, artifact, and input API. |
| [daemon.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/daemon.ts) | Runs scheduled tasks through the desktop scheduler daemon. |
| [scheduler.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/scheduler.ts) | Creates, stores, computes, and runs schedules. |
| [triggers.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/triggers.ts) | Bridges routine triggers to explicit workflow events. |
| [version.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/version.ts) | Defines current package and state schema versions. |

### Other Source Modules

- [agent-config.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/agent-config.ts)
- [capability-core.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/capability-core.ts)
- [capability-dispatcher.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/capability-dispatcher.ts)
- [capability-registry.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/capability-registry.ts)
- [collaboration.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/collaboration.ts)
- [contract-migration.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/contract-migration.ts)
- [drive.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/drive.ts)
- [evidence-grounding.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/evidence-grounding.ts)
- [evidence-reasoning.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/evidence-reasoning.ts)
- [execution-backend.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/execution-backend.ts)
- [multi-agent-eval.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/multi-agent-eval.ts)
- [multi-agent-operator-ux.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/multi-agent-operator-ux.ts)
- [multi-agent-trust.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/multi-agent-trust.ts)
- [node-snapshot.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/node-snapshot.ts)
- [observability.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/observability.ts)
- [reclamation.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/reclamation.ts)
- [result-normalize.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/result-normalize.ts)
- [run-export.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/run-export.ts)
- [run-registry.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/run-registry.ts)
- [run-state-schema.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/run-state-schema.ts)
- [scheduling.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/scheduling.ts)
- [schema-validate.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/schema-validate.ts)
- [state-explosion.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/state-explosion.ts)
- [state-migrations.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/state-migrations.ts)
- [telemetry-attestation.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/telemetry-attestation.ts)
- [telemetry-demo.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/telemetry-demo.ts)
- [telemetry-ledger.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/telemetry-ledger.ts)
- [verifier-registry.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/verifier-registry.ts)
- [workbench-host.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/workbench-host.ts)
- [workbench.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/workbench.ts)

## Workflow Apps

| App | Type | Inputs | Sandbox | Source |
| --- | --- | --- | --- | --- |
| `architecture-review` - Map a repository architecture, assess risks, verify important findings, and synthesize an evidence-backed verdict. | canonical | `repo`, `question`, `invariant`, `focus` | `readonly` | [manifest](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/architecture-review/app.json) / [workflow](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/architecture-review/workflow.js) |
| `end-to-end-golden-path` - Deterministic one-worker workflow app for proving the CW integration chain. | userland | `question` | `readonly` | [manifest](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/end-to-end-golden-path/app.json) / [workflow](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/end-to-end-golden-path/workflow.js) |
| `pr-review-fix-ci` - Review a pull request or branch, inspect CI failures, diagnose actionable issues, optionally patch, verify, and summarize with evidence. | canonical | `repo`, `pr`, `branch`, `base`, `ci`, `mode` | `readonly`, `workspace-write` | [manifest](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/pr-review-fix-ci/app.json) / [workflow](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/pr-review-fix-ci/workflow.js) |
| `release-cut` - Prepare a release with checklist discipline: version checks, changelog, tests, packaging, release notes, and final verification. | canonical | `repo`, `version`, `previousVersion`, `releaseBranch`, `dryRun` | `readonly`, `workspace-write` | [manifest](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/release-cut/app.json) / [workflow](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/release-cut/workflow.js) |
| `research-synthesis` - Split a research question into claims, investigate sources, cross-check evidence, verify claims, and synthesize a concise answer. | canonical | `question`, `source`, `scope`, `freshness` | `readonly`, `locked-down` | [manifest](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/research-synthesis/app.json) / [workflow](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/research-synthesis/workflow.js) |
| `workflow-app-framework-demo` - Small framework app showing inputs, phases, evidence gates, and sandbox profile hints. | example | `question` | `readonly`, `workspace-write` | [manifest](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/workflow-app-framework-demo/app.json) / [workflow](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/apps/workflow-app-framework-demo/workflow.js) |

## Documentation Map

- [Agent Delegation Drive](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/agent-delegation-drive.7.md)
- [Workflow App framework](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/agent-framework.md)
- [CANDIDATE-SCORING(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/candidate-scoring.7.md)
- [Canonical Workflow Apps](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/canonical-workflow-apps.7.md)
- [CAPABILITY-TOPOLOGY-REGISTRY(7) — Cool Workflow Agent-Driven Self-Evolution](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/capability-topology-registry.7.md)
- [CLI ↔ MCP Parity](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/cli-mcp-parity.7.md)
- [Contract Migration Tooling](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/contract-migration-tooling.7.md)
- [Control-Plane Scheduling](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/control-plane-scheduling.7.md)
- [Coordinator / Blackboard](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/coordinator-blackboard.7.md)
- [Dogfood One Real Repo](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/dogfood-one-real-repo.7.md)
- [Durable State & Locking](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/durable-state-and-locking.7.md)
- [End-to-End Golden Path](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/end-to-end-golden-path.7.md)
- [ERROR-FEEDBACK(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/error-feedback.7.md)
- [Evidence Adoption Reasoning Chain](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/evidence-adoption-reasoning-chain.7.md)
- [EXECUTION-BACKENDS(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/execution-backends.7.md)
- [Getting Started](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/getting-started.md)
- [Cool Workflow Docs](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/index.md)
- [MCP App Surface](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/mcp-app-surface.7.md)
- [Multi-Agent CLI + MCP Surface](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/multi-agent-cli-mcp-surface.7.md)
- [Multi-Agent Eval & Replay Harness](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/multi-agent-eval-replay-harness.7.md)
- [Multi-Agent Operator UX](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/multi-agent-operator-ux.7.md)
- [Multi-Agent Runtime Core](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/multi-agent-runtime-core.7.md)
- [Multi-Agent Topologies](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/multi-agent-topologies.7.md)
- [Multi-Agent Trust / Policy / Audit](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/multi-agent-trust-policy-audit.7.md)
- [Node Snapshot / Diff / Replay](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/node-snapshot-diff-replay.7.md)
- [Observability + Cost Accounting](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/observability-cost-accounting.7.md)
- [Operator UX](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/operator-ux.7.md)
- [PIPELINE-RUNNER(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/pipeline-runner.7.md)
- [Cool Workflow Project Index](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/project-index.md)
- [Real Execution Backend Integrations](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/real-execution-backends.7.md)
- [Release And Migration Discipline](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/release-and-migration.7.md)
- [Release Tooling](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/release-tooling.7.md)
- [Routines](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/routines.md)
- [Run Registry / Control Plane](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/run-registry-control-plane.7.md)
- [Run Retention & Provable Reclamation](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/run-retention-reclamation.7.md)
- [SANDBOX-PROFILES(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/sandbox-profiles.7.md)
- [Scheduled Tasks](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/scheduled-tasks.md)
- [Security / Trust Hardening](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/security-trust-hardening.7.md)
- [State Explosion Management](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/state-explosion-management.7.md)
- [STATE-NODE(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/state-node.7.md)
- [Team Collaboration](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/team-collaboration.7.md)
- [Unix-Inspired Workflow Principles](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/unix-principles.md)
- [VERIFIER-GATED-COMMIT(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/verifier-gated-commit.7.md)
- [Web / Desktop Workbench](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/web-desktop-workbench.7.md)
- [WORKER-ISOLATION(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/worker-isolation.7.md)
- [Workflow App framework](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/workflow-app-framework.7.md)

## Test Surface

Smoke tests mirror the public contracts. The high-signal suites are:

- [agent-delegation-drive-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/agent-delegation-drive-smoke.js)
- [artifact-integrity-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/artifact-integrity-smoke.js)
- [backend-registry-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/backend-registry-smoke.js)
- [block-unapproved-tag-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/block-unapproved-tag-smoke.js)
- [candidate-scoring-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/candidate-scoring-smoke.js)
- [canonical-workflow-apps-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/canonical-workflow-apps-smoke.js)
- [claude-p-agent-wrapper-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/claude-p-agent-wrapper-smoke.js)
- [cli-mcp-parity-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/cli-mcp-parity-smoke.js)
- [concurrent-failure-semantics-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/concurrent-failure-semantics-smoke.js)
- [concurrent-workflow-dsl-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/concurrent-workflow-dsl-smoke.js)
- [contract-migration-tooling-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/contract-migration-tooling-smoke.js)
- [control-plane-scheduling-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/control-plane-scheduling-smoke.js)
- [coordinator-blackboard-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/coordinator-blackboard-smoke.js)
- [dogfood-release-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/dogfood-release-smoke.js)
- [durable-atomic-write-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/durable-atomic-write-smoke.js)
- [end-to-end-demo-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/end-to-end-demo-smoke.js)
- [end-to-end-golden-path-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/end-to-end-golden-path-smoke.js)
- [error-feedback-resolution-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/error-feedback-resolution-smoke.js)
- [error-feedback-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/error-feedback-smoke.js)
- [evidence-adoption-reasoning-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/evidence-adoption-reasoning-smoke.js)
- [evidence-content-extraction-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/evidence-content-extraction-smoke.js)
- [execution-backends-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/execution-backends-smoke.js)
- [mcp-app-surface-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/mcp-app-surface-smoke.js)
- [multi-agent-cli-mcp-surface-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/multi-agent-cli-mcp-surface-smoke.js)
- [multi-agent-eval-replay-harness-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/multi-agent-eval-replay-harness-smoke.js)
- [multi-agent-eval-replay-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/multi-agent-eval-replay-smoke.js)
- [multi-agent-operator-ux-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/multi-agent-operator-ux-smoke.js)
- [multi-agent-runtime-core-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/multi-agent-runtime-core-smoke.js)
- [multi-agent-topologies-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/multi-agent-topologies-smoke.js)
- [multi-agent-trust-policy-audit-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/multi-agent-trust-policy-audit-smoke.js)
- [no-false-green-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/no-false-green-smoke.js)
- [node-snapshot-diff-replay-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/node-snapshot-diff-replay-smoke.js)
- [observability-cost-accounting-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/observability-cost-accounting-smoke.js)
- [one-way-boundary-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/one-way-boundary-smoke.js)
- [operator-ux-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/operator-ux-smoke.js)
- [parallel-onramp-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/parallel-onramp-smoke.js)
- [pipeline-auto-advance-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/pipeline-auto-advance-smoke.js)
- [pipeline-runner-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/pipeline-runner-smoke.js)
- [project-index-sync-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/project-index-sync-smoke.js)
- [quickstart-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/quickstart-smoke.js)
- [real-execution-backends-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/real-execution-backends-smoke.js)
- [release-flow-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/release-flow-smoke.js)
- [release-gate-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/release-gate-smoke.js)
- [release-tooling-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/release-tooling-smoke.js)
- [result-normalize-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/result-normalize-smoke.js)
- [robustness-hardening-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/robustness-hardening-smoke.js)
- [run-export-import-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/run-export-import-smoke.js)
- [run-fixture-compat-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/run-fixture-compat-smoke.js)
- [run-registry-control-plane-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/run-registry-control-plane-smoke.js)
- [run-retention-reclamation-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/run-retention-reclamation-smoke.js)
- [sandbox-profile-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/sandbox-profile-smoke.js)
- [schema-validation-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/schema-validation-smoke.js)
- [security-trust-hardening-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/security-trust-hardening-smoke.js)
- [self-audit-hardening-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/self-audit-hardening-smoke.js)
- [state-explosion-management-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/state-explosion-management-smoke.js)
- [state-node-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/state-node-smoke.js)
- [tamper-evidence-demo-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/tamper-evidence-demo-smoke.js)
- [team-collaboration-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/team-collaboration-smoke.js)
- [telemetry-attest-wrap-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/telemetry-attest-wrap-smoke.js)
- [telemetry-attestation-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/telemetry-attestation-smoke.js)
- [telemetry-fail-closed-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/telemetry-fail-closed-smoke.js)
- [telemetry-ledger-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/telemetry-ledger-smoke.js)
- [telemetry-metrics-coverage-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/telemetry-metrics-coverage-smoke.js)
- [token-budget-enforcement-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/token-budget-enforcement-smoke.js)
- [verifier-gated-commit-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/verifier-gated-commit-smoke.js)
- [web-desktop-workbench-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/web-desktop-workbench-smoke.js)
- [worker-isolation-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/worker-isolation-smoke.js)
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
