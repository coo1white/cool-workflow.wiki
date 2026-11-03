# Worker worker-map:web-client-0001

- Run: architecture-review-20261017T150614Z-e637ea
- Task: map:web-client
- Dispatch: dispatch-20261017T150614Z-0002
- Result: /home/nick/cool-workflow.wiki/.cw/runs/architecture-review-20261017T150614Z-e637ea/workers/worker-map:web-client-0001/result.md
- Artifacts: /home/nick/cool-workflow.wiki/.cw/runs/architecture-review-20261017T150614Z-e637ea/workers/worker-map:web-client-0001/artifacts (make it if you need it)
- Logs: /home/nick/cool-workflow.wiki/.cw/runs/architecture-review-20261017T150614Z-e637ea/workers/worker-map:web-client-0001/logs (make it if you need it)
- Sandbox Profile: readonly

## Task

Map web/client/UI boundaries, local state, backend dependencies, build/runtime assumptions, and candidate risks in /home/nick/cool-workflow.wiki as they relate to does this problem have high issue. Focus: the overall architecture. Invariants: . Return exact files and commands that informed the map. If this area is absent from /home/nick/cool-workflow.wiki, say so after one short look (a file listing and one search) and stop there.

## Boundary

- Write the final Markdown result to result.md.
- Keep extra files under artifacts/ or logs/.
- Read paths: /home/nick/cool-workflow.wiki, /home/nick/cool-workflow.wiki/.cw/runs/architecture-review-20261017T150614Z-e637ea/workers/worker-map:web-client-0001.
- Write paths: /home/nick/cool-workflow.wiki/.cw/runs/architecture-review-20261017T150614Z-e637ea/workers/worker-map:web-client-0001/result.md, /home/nick/cool-workflow.wiki/.cw/runs/architecture-review-20261017T150614Z-e637ea/workers/worker-map:web-client-0001/artifacts, /home/nick/cool-workflow.wiki/.cw/runs/architecture-review-20261017T150614Z-e637ea/workers/worker-map:web-client-0001/logs.
- CW enforces result acceptance. The host is responsible for OS/process/network/environment sandbox enforcement.
- Do not mutate state.json, nodes/, feedback/, dispatches/, or commits/ directly.
