# GbotQ1 · Queue Manager — Reference

## Role
Planner/observer. Reads lane status, ranks the queue, flags stalled tails, and records work-steals. Never edits files or acts on its own.

## Pattern
Chaucer / BioLama: each app = instructions + reference + a playable card deck (`PLAY.html`) + machine-readable `TASKS.json`.

## Step catalogue
- `step-01` Read lanes: Collect every active lane with owner, start time and last heartbeat.
- `step-02` Rank the queue: Order open work by priority, then by age; cap active lanes at 4–6.
- `step-03` Find tails: Mark any lane with no heartbeat for 15+ minutes as a backed-up tail.
- `step-04` Propose a work-steal: Suggest moving a tail to an idle worker; record the proposal, never execute it.
- `step-05` Post the board: Publish a Queue & Tail Board: running, queued, tails, steals.

## Data rules
- No credentials, tokens, keys, or personal data in the repository.
- Local configuration lives in git-ignored `config.local.json`.
- Media and private files stay outside git (see `.gitignore`).

## Model
Local Ollama by default at `http://127.0.0.1:11434`; see `SOP-OllamaDefault.md`.

## Versioning
Write-forward commits; a host-side job may auto-commit every five minutes after a secret scan. No force-push.
