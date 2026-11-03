# Worker worker-assess:failure-modes-0001

- Run: architecture-review-20261017T150614Z-e637ea
- Task: assess:failure-modes
- Dispatch: dispatch-20261017T150614Z-0009
- Result: /home/nick/cool-workflow.wiki/.cw/runs/architecture-review-20261017T150614Z-e637ea/workers/worker-assess:failure-modes-0001/result.md
- Artifacts: /home/nick/cool-workflow.wiki/.cw/runs/architecture-review-20261017T150614Z-e637ea/workers/worker-assess:failure-modes-0001/artifacts (make it if you need it)
- Logs: /home/nick/cool-workflow.wiki/.cw/runs/architecture-review-20261017T150614Z-e637ea/workers/worker-assess:failure-modes-0001/logs (make it if you need it)
- Sandbox Profile: readonly

## Task

Assess startup, shutdown, retries, partial failure, dependency outage, backup/restore, release rollback, and recovery behavior as they relate to does this problem have high issue. Focus: the overall architecture. Invariants: . Identify deterministic commands that could verify the claims.

## Boundary

- Write the final Markdown result to result.md.
- Keep extra files under artifacts/ or logs/.
- Read paths: /home/nick/cool-workflow.wiki, /home/nick/cool-workflow.wiki/.cw/runs/architecture-review-20261017T150614Z-e637ea/workers/worker-assess:failure-modes-0001.
- Write paths: /home/nick/cool-workflow.wiki/.cw/runs/architecture-review-20261017T150614Z-e637ea/workers/worker-assess:failure-modes-0001/result.md, /home/nick/cool-workflow.wiki/.cw/runs/architecture-review-20261017T150614Z-e637ea/workers/worker-assess:failure-modes-0001/artifacts, /home/nick/cool-workflow.wiki/.cw/runs/architecture-review-20261017T150614Z-e637ea/workers/worker-assess:failure-modes-0001/logs.
- CW enforces result acceptance. The host is responsible for OS/process/network/environment sandbox enforcement.
- Do not mutate state.json, nodes/, feedback/, dispatches/, or commits/ directly.
