# verify:p0-p2-risks

- Workflow: Architecture Review
- Run: architecture-review-20261017T150614Z-e637ea
- Phase: Verify
- Kind: agent

## Inputs

- Repository: /home/nick/cool-workflow.wiki
- Question: does this problem have high issue
- Invariants: 

## Task

Re-open evidence for every candidate P0/P1/P2 risk found so far, judged against does this problem have high issue. Confirm real risks, downgrade unsupported concerns, and list exact file paths, commands, logs, or unknowns. The cw:result evidence array must cite durable locators.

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
