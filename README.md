Continue the MDBGTW functional documentation using Prompt 2 in
MDBGTW_Functional_Documentation_Copilot_Prompt_Pack.md.

Read these files under docs/mdbgtw-spec-control/:
- DOCUMENTATION_CONTRACT.md
- STATE.md
- The latest relevant BATCH_LOG.md entries

First reconcile unfinished tasks from the previous batch against
the actual files. Complete missing work without repeating completed
work.

Then execute the next queued batch from STATE.md. Preserve existing
documents, registers and IDs. Inspect source only; do not change
application code or execute applications, jobs or integrations.

Update the business documentation, evidence and coverage records.

CONTEXT MANAGEMENT:
Work in manageable batches and save checkpoints regularly.
If context is becoming constrained, stop at a safe checkpoint
before attempting further analysis. Do not rush or summarise
unreviewed logic to finish within the remaining context.

Save and verify:
- All completed documentation and register updates.
- Accurate reviewed, partial and unreviewed statuses.
- Exact unfinished files, symbols, ranges and branches.
- Relevant behaviour/evidence IDs and unresolved questions.
- The next action and remaining batch scope.

Update STATE.md and BATCH_LOG.md so a fresh chat can resume
without access to this conversation.

Then stop and provide a ready-to-paste NEW CHAT RESUME message
that identifies the saved checkpoint and instructs the next chat
to read the contract/state, reconcile partial work and continue
Prompt 2 without restarting discovery.

Apply the same checkpoint requirements at the end of every batch,
even when context remains available.

If saved progress is missing or inconsistent, use Prompt 6 to recover.
