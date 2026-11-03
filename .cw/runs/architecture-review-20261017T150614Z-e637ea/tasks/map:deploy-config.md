# map:deploy-config

- Workflow: Architecture Review
- Run: architecture-review-20261017T150614Z-e637ea
- Phase: Map
- Kind: agent

## Inputs

- Repository: /home/nick/cool-workflow.wiki
- Question: does this problem have high issue
- Invariants: 

## Task

Map deployment, CI, package scripts, Docker or compose files, reverse proxies, environment config, supervision, and operational assumptions in /home/nick/cool-workflow.wiki as they relate to does this problem have high issue. Focus: the overall architecture. Invariants: . Return concrete files and release or runtime risks. If this area is absent from /home/nick/cool-workflow.wiki, say so after one short look (a file listing and one search) and stop there.

## Output Contract

- Return a concise Markdown summary.
- Include concrete evidence paths and line numbers when applicable.
- Separate real, conditional, non-issue, and unknown findings when reviewing risk.
- For verification or verdict tasks, include a `cw:result` JSON fence with `findings` and `evidence`.
- Do not edit files unless the parent agent session explicitly assigned implementation work.

```cw:result
{
  "summary": "one sentence",
  "findings": [
    { "id": "finding-id", "classification": "real|conditional|non-issue|unknown", "severity": "P0|P1|P2|P3|none", "evidence": ["file-or-url:line"] }
  ],
  "evidence": ["file-or-url:line"]
}
```
