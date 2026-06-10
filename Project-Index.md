# Cool Workflow Project Index

Generated from the repository code by `npm run sync:project-index`; snapshot last
reconciled on 2026-06-10.

## Snapshot

- Package: `cool-workflow`
- Version: `0.1.53`
- Source modules: `36`
- Workflow apps: `6`
- Docs: `46`
- Smoke tests: `45`
- Releases: `53`
- Repository: https://github.com/coo1white/cool-workflow

> Note: the per-module listing below the snapshot may lag the live tree. Run
> `npm run sync:project-index` in the repo for the authoritative module list.

## Architecture

```text
workflow app -> runner -> dispatch -> isolated workers
    -> results -> feedback/candidates -> verifier gate
    -> commit/checkpoint -> report/trust audit

multi-agent host -> topology -> blackboard/coordinator
    -> fanout/fanin -> candidate score/select

capability handler -> register -> dispatch -> CLI / MCP / Workbench
topology registry   -> register -> list / validate / apply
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
| [topology.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/topology.ts) | Defines and applies official topologies + `registerTopology()` open registry. |
| [multi-agent-host.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/multi-agent-host.ts) | Provides the preferred host loop for run, status, step, blackboard, score, and select. |

### Extensibility (v0.1.53)

| Module | Responsibility |
| --- | --- |
| [capability-dispatcher.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/capability-dispatcher.ts) | Thin Map-based dispatch pipe: `registerCapabilityHandler()`, `dispatchCapability()`, `resolveCliPath()`, `resolveMcpTool()`. |
| [capability-registry.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/capability-registry.ts) | Single source of truth for all 182 capabilities + bridge exports for dynamic dispatch. |

### User and host surfaces

| Module | Responsibility |
| --- | --- |
| [cli.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/cli.ts) | Routes human CLI commands to runtime, app, topology, multi-agent, and operator flows. Dynamic dispatch fallback in all 27 nested switch defaults. |
| [mcp-server.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/mcp-server.ts) | Exposes JSON-RPC/MCP tool parity for agent hosts. Dynamic dispatch fallback in switch default. |
| [operator-ux.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/operator-ux.ts) | Formats status, reports, graph, worker, candidate, feedback, commit, and trust summaries. |
| [workflow-app-framework.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/workflow-app-framework.ts) | Validates app manifests and loads app entrypoints. |
| [workflow-api.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/workflow-api.ts) | Provides the fluent workflow, phase, task, artifact, and input API. |
| [daemon.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/daemon.ts) | Runs scheduled tasks through the desktop scheduler daemon. |
| [scheduler.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/scheduler.ts) | Creates, stores, computes, and runs schedules. |
| [triggers.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/triggers.ts) | Bridges routine triggers to explicit workflow events. |
| [version.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/version.ts) | Defines current package and state schema versions. |

### Other Source Modules

- [state-migrations.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/state-migrations.ts)
- [capability-core.ts](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/src/capability-core.ts)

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

- [auditable workflow control-plane](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/agent-framework.md)
- [CANDIDATE-SCORING(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/candidate-scoring.7.md)
- [Canonical Workflow Apps](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/canonical-workflow-apps.7.md)
- [Capability & Topology Registry](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/capability-topology-registry.7.md)
- [Coordinator / Blackboard](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/coordinator-blackboard.7.md)
- [Dogfood One Real Repo](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/dogfood-one-real-repo.7.md)
- [End-to-End Golden Path](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/end-to-end-golden-path.7.md)
- [ERROR-FEEDBACK(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/error-feedback.7.md)
- [Getting Started](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/getting-started.md)
- [Cool Workflow Docs](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/index.md)
- [MCP App Surface](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/mcp-app-surface.7.md)
- [Multi-Agent CLI + MCP Surface](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/multi-agent-cli-mcp-surface.7.md)
- [Multi-Agent Runtime Core](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/multi-agent-runtime-core.7.md)
- [Multi-Agent Topologies](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/multi-agent-topologies.7.md)
- [Operator UX](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/operator-ux.7.md)
- [PIPELINE-RUNNER(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/pipeline-runner.7.md)
- [Cool Workflow Project Index](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/project-index.md)
- [Release And Migration Discipline](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/release-and-migration.7.md)
- [Routines](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/routines.md)
- [SANDBOX-PROFILES(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/sandbox-profiles.7.md)
- [Scheduled Tasks](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/scheduled-tasks.md)
- [Security / Trust Hardening](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/security-trust-hardening.7.md)
- [STATE-NODE(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/state-node.7.md)
- [Unix-Inspired Workflow Principles](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/unix-principles.md)
- [VERIFIER-GATED-COMMIT(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/verifier-gated-commit.7.md)
- [WORKER-ISOLATION(7)](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/worker-isolation.7.md)
- [Workflow App framework](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/workflow-app-framework.7.md)

## Test Surface

Smoke tests mirror the public contracts. The high-signal suites are:

- [candidate-scoring-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/candidate-scoring-smoke.js)
- [canonical-workflow-apps-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/canonical-workflow-apps-smoke.js)
- [coordinator-blackboard-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/coordinator-blackboard-smoke.js)
- [dogfood-release-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/dogfood-release-smoke.js)
- [end-to-end-golden-path-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/end-to-end-golden-path-smoke.js)
- [error-feedback-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/error-feedback-smoke.js)
- [mcp-app-surface-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/mcp-app-surface-smoke.js)
- [multi-agent-cli-mcp-surface-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/multi-agent-cli-mcp-surface-smoke.js)
- [multi-agent-runtime-core-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/multi-agent-runtime-core-smoke.js)
- [multi-agent-topologies-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/multi-agent-topologies-smoke.js)
- [operator-ux-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/operator-ux-smoke.js)
- [pipeline-runner-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/pipeline-runner-smoke.js)
- [run-fixture-compat-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/run-fixture-compat-smoke.js)
- [sandbox-profile-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/sandbox-profile-smoke.js)
- [security-trust-hardening-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/security-trust-hardening-smoke.js)
- [state-node-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/state-node-smoke.js)
- [verifier-gated-commit-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/verifier-gated-commit-smoke.js)
- [worker-isolation-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/worker-isolation-smoke.js)
- [workflow-app-framework-smoke.js](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/test/workflow-app-framework-smoke.js)

## Sync Targets

- Repository docs: [docs/project-index.md](https://github.com/coo1white/cool-workflow/blob/main/plugins/cool-workflow/docs/project-index.md)
- Obsidian: `/Users/lukebai/Documents/Nick/Cool Workflow/CW Project Index.md`
- GitHub Wiki: `/Users/lukebai/Documents/cool-workflow.wiki/Project-Index.md`

## Maintenance

Run this after changing source modules, workflow app manifests, public docs, or smoke test coverage:

```bash
cd plugins/cool-workflow
npm run sync:project-index
```

Then review the Obsidian page and GitHub Wiki working tree before publishing wiki changes.
