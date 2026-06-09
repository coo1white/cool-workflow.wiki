# Capability and Topology Registry (v0.1.53)

CW v0.1.53 introduces two open registries that let agents extend CW at runtime
without manual wiring in 4+ files. New capabilities self-register and auto-work
across CLI, MCP, and Workbench. New topologies self-register and auto-appear
in `topology list`, `topology validate`, and `topology apply`.

BSD discipline: **mechanism** (Map / pipe) separate from **policy** (entries).
Fail-closed on unknown ids.

## Capability Registry

### Interface

```typescript
interface CapabilityHandler {
  descriptor: CapabilityDescriptor;
  run(args: Record<string, unknown>, ctx: CapabilityContext): unknown | Promise<unknown>;
}

interface CapabilityContext {
  runner: CoolWorkflowRunner;
  cwd: string;
}
```

### Adding a new capability

```typescript
import { registerCapabilityHandler } from "./capability-registry";

registerCapabilityHandler({
  descriptor: {
    capability: "my.new.tool",
    summary: "Does something.",
    entry: "myNewTool",
    surface: "both",
    cli: { path: ["my", "new-tool"], jsonMode: "default" },
    mcp: { tool: "cw_my_new_tool" }
  },
  run: async (args, ctx) => ctx.runner.listWorkflows()
});
```

### Dispatch flow

```
CLI: cw my new-tool --json
     -> resolveCliPath(["my", "new-tool"]) -> "my.new.tool"
     -> dispatchCapability("my.new.tool", args, ctx)
     -> handler.run(args, ctx)

MCP: cw_my_new_tool
     -> resolveMcpTool("cw_my_new_tool") -> "my.new.tool"
     -> dispatchCapability("my.new.tool", args, ctx)
     -> handler.run(args, ctx)
```

### Architecture

- 182 built-in capabilities continue through hardcoded switch cases
- Dynamic dispatch is a **fallback** — activates only for unknown commands/tools
- Both CLI (27 nested switch defaults) and MCP (callTool default) try the
  registry before throwing "Unknown command/tool"
- `registerCapabilityHandler()` uses last-write-wins dedup by capability id

## Topology Registry

### Interface

```typescript
interface MultiAgentTopologyDefinition {
  schemaVersion: 1;
  id: string;              // open string (was "map-reduce" | "debate" | "judge-panel")
  title: string;
  summary: string;
  roles: TopologyRoleSpec[];
  groups: Array<{ id: string; title: string; roleIds: string[] }>;
  blackboardTopics: Array<{ id: string; title: string; description: string }>;
  phases: TopologyPhaseSpec[];
  fanoutStrategy: string;
  faninStrategy: string;
  requiredEvidence: string[];
  coordinatorDecisions: CoordinatorDecisionKind[];
  candidateExpectations: string[];
  verifierGates: string[];
}

interface TopologyRoleSpec {
  id: string;
  title: string;
  responsibilities: string[];
  count?: number;         // NEW: materialize N instances
  requiredEvidence: string[];
  expectedArtifacts: string[];
  faninObligations: string[];
}
```

### Adding a new topology

```typescript
import { registerTopology } from "./topology";

registerTopology({
  schemaVersion: 1,
  id: "swarm",
  title: "Swarm",
  summary: "Parallel swarm agents with consensus voting.",
  roles: [
    { id: "swarm-agent", title: "Swarm Agent",
      responsibilities: ["Produce shard result with evidence."],
      requiredEvidence: ["swarm output artifact"],
      expectedArtifacts: ["swarm result"],
      faninObligations: ["indexed swarm artifact"],
      count: 5 }
  ],
  groups: [{ id: "swarm", title: "Swarm Group", roleIds: ["swarm-agent"] }],
  blackboardTopics: [
    { id: "swarm-outputs", title: "Swarm Outputs", description: "..." }
  ],
  phases: [
    { id: "execute", title: "Execute", roleIds: ["swarm-agent"],
      fanout: true, fanin: false,
      requiredEvidence: ["swarm output artifact"],
      coordinatorDecisionKinds: ["artifact-index"] },
    { id: "consensus", title: "Consensus", roleIds: ["synthesizer"],
      fanout: false, fanin: true,
      requiredEvidence: ["all swarm evidence"],
      coordinatorDecisionKinds: ["candidate-synthesis"] }
  ],
  fanoutStrategy: "one membership per swarm agent role",
  faninStrategy: "consensus requires all swarm agent evidence",
  requiredEvidence: ["swarm output artifact", "consensus synthesis"],
  coordinatorDecisions: ["artifact-index", "candidate-synthesis"],
  candidateExpectations: ["Synthesis cites swarm agent provenance."],
  verifierGates: ["Swarm fanin must be ready before commit."]
});
```

### Data-driven role expansion

Before v0.1.53, `materializedRoles()` hardcoded:

```
if (role.id === "mapper") { ... expand N times ... }
else if (role.id === "judge") { ... expand N times ... }
else { single instance }
```

Now it checks `role.count`:

- `role.count > 1`: creates `role-1`, `role-2`, ..., `role-N`
- `role.count` undefined or 1: single role instance
- Backward compat: `mapperCount`/`judgeCount` overrides still work for official topologies

## Key Design Decisions

1. **Mechanism is a Map.** No lazy loading, no dependency injection, no DI container. A `Map<string, T>` with `register()` and `get()`.

2. **Policy is declaration at import time.** What exists is what was registered when modules loaded. No runtime config file that can silently change behavior.

3. **Fail closed.** Unknown capability id → `CapabilityError("not-found")`. Unknown topology id → validation error `"unknown-topology"`. Never silent fallback.

4. **Backward compat.** All existing 182 capabilities and 3 official topologies work unchanged. Dynamic dispatch is additive, not replacement.

5. **Single import surface.** `capability-registry.ts` re-exports all dispatcher primitives. Consumers import from one place.

## See Also

- [[Home]]
- [[Architecture Principles]] (principle 6: mechanism vs policy)
- [[Multi-Agent Topologies]]
- [[CLI MCP Parity]]
- [[Roadmap]]
- Repo doc: `docs/capability-topology-registry.7.md`
