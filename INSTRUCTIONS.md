# GbotQ1 · Queue Manager — Instructions

## Prerequisites
- Git, a browser, and (optional) a local Ollama daemon at `http://127.0.0.1:11434` (see `SOP-OllamaDefault.md`).

## Play it
Open `PLAY.html` in a browser. It works offline and walks you through each step below. Progress is kept in your browser only.

## Run it
1. **Read lanes** — Collect every active lane with owner, start time and last heartbeat.
2. **Rank the queue** — Order open work by priority, then by age; cap active lanes at 4–6.
3. **Find tails** — Mark any lane with no heartbeat for 15+ minutes as a backed-up tail.
4. **Propose a work-steal** — Suggest moving a tail to an idle worker; record the proposal, never execute it.
5. **Post the board** — Publish a Queue & Tail Board: running, queued, tails, steals.

## Guardrails
- Write-forward: every run appends; nothing is overwritten or deleted.
- Any external act (posting, sending, publishing) needs explicit owner approval.
- Run a secret scan before every commit.
