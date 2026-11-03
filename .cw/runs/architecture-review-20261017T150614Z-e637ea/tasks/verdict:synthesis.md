# verdict:synthesis

- Workflow: Architecture Review
- Run: architecture-review-20261017T150614Z-e637ea
- Phase: Verdict
- Kind: artifact

## Inputs

- Repository: /home/nick/cool-workflow.wiki
- Question: does this problem have high issue
- Invariants: 

## Task

Synthesize the architecture verdict for does this problem have high issue: short answer, architecture map, ranked risks, non-issues, recommended changes, and evidence links. Reconcile against the Prior Findings: every P0/P1/P2 risk the Verify phase confirmed must appear in your ranked risks, either upheld or explicitly downgraded/dismissed with a one-line reason — never silently drop a confirmed finding. The cw:result evidence array must support the final verdict.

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
