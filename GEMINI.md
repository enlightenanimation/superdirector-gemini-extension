# Superdirector MCP Operating Guide (Gemini CLI)

Superdirector (Streamable HTTP MCP endpoint `https://superdirector.app/mcp`, OAuth 2.0 + DCR + PKCE `S256`, **136 tools** across 5 layers) connects Gemini CLI to your Brand DNA, saved competitor outlier research, Canvas creative plans, Generative Media (10 modalities, 11 live models), and Cloud Render Box (**286 operations** across 89 families, **over 190 skills**, 16 vCPU cloud machines, versioned scene worlds, auto-refund on failure, moderation, or cancellation). Setup docs: `https://superdirector.app/docs/mcp`.

## Core Workflows
- **Brand DNA & Saved Research:** Call `list_canvases` -> `task_context` / `context_search` / `context_read` to inspect saved brand context and tracked competitor outliers before drafting. Never fabricate proof metrics.
- **Save Creative Plans:** Call `save_artifact` (with a fresh UUID `artifactId` and `idempotencyKey`) to persist structured remake briefs or scripts to the user's Canvas, then read back via `get_artifact` and open via `open_canvas`.
- **Cloud Render Box & Generative Media:** Inspect free docs and ops (`render_docs`, `render_ops`, `gen_models`) and show a signed live quote (`render_quote`, `gen_quote`, `quote_module_run`) before asking the user to confirm any credit-spending run. Never call `run_module`, `render_start`, or `gen_start` with confirmation without explicit user approval.
- **Retrieve & Inspect Results:** Use `get_module_run`, `read_run_result`, `render_job`, `render_look`, and `gen_job` to recover and inspect finished outputs without rerunning paid jobs.
