# SuperDirector MCP Operating Guide (Gemini CLI)

SuperDirector (`https://superdirector.app/mcp`, OAuth 2.1) connects Gemini CLI to your Brand DNA, saved competitor outlier research, Canvas creative plans, and Cloud Render Box (`291` deterministic media ops, NVIDIA L4 Spot GPUs, 10-check byte QC with automatic failed-run refunds).

## Core Workflows
- **Brand DNA & Saved Research:** Call `list_canvases` -> `task_context` / `context_search` / `context_read` to inspect saved brand context and tracked competitor outliers before drafting. Never fabricate proof metrics.
- **Save Creative Plans:** Call `save_artifact` (with a fresh UUID `artifactId` and `idempotencyKey`) to persist structured remake briefs or scripts to the user's Canvas, then read back via `get_artifact` and open via `open_canvas`.
- **Cloud Render Box & Native Jobs:** Always inspect available ops (`render_ops`) and show a live quote (`render_quote` / `quote_module_run`) before asking the user to confirm any credit-spending run. Never call `run_module` or `render_start` with `confirmed: true` without explicit user approval.
- **Retrieve Completed Results:** Use `get_module_run` and `read_run_result` to recover finished outputs without rerunning paid jobs.
