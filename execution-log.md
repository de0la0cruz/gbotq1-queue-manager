

### 2026-12-03T16:44:52-05:00 — run.exe play 
- app: gbotq1-queue-manager | model: qwen2.5:7b-instruct | host: http://127.0.0.1:11434 | status: OK | secs: 19.9

> 1. Open `PLAY.html` in a browser.
> 2. Proceed through the following steps in sequence:
>     1. **Read lanes** — Collect every active lane with owner, start time and last heartbeat.
>     2. **Rank the queue** — Order open work by priority, then by age; cap active lanes at 4–6.
>     3. **Find tails** — Mark any lane with no heartbeat for 15+ minutes as a backed-up tail.
>     4. **Propose a work-steal** — Suggest moving a tail to an idle worker; record the proposal, never execute it.
>     5. **Post the board** — Publish a Queue & Tail Board: running, queued, tails, steals.
> 3. Verify each step by reading back the relevant documentation:
>     - After reading lanes, verify the collected information.
>     - After ranking the queue, verify the order and capping.
>     - After finding tails, verify the markings.
>     - After proposing a work-steal, verify the recorded proposal.
>     - After posting the board, verify the published information.
> 4. Log the sequence and verify by checking the `PLAY.html` session in the browser.
> 5. Forward the log and documentation for review.
> 
> **Gates and Stop-Conditions:**
> - Progress is kept in your browser only.
> - No external acts (posting, sending, publishing) are performed without explicit owner approval.
> - A secret scan must be conducted before any commit is made.
> 
> **Read-Back Evidence:**
> - Verify that all steps have been followed as documented.
> - Ensure that the `PLAY.html` session accurately reflects the sequence of actions.
> - Confirm that the documentation is consistent with the sequence of actions performed.
