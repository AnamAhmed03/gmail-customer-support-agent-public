# Architecture — Gmail Customer Support Agent

## Overview

The agent monitors a Gmail inbox, triages incoming emails, and drafts replies grounded exclusively in company knowledge documents stored in Google Drive. It operates on a strict human-in-the-loop principle: drafts are created in Gmail but never sent autonomously.

## Pipeline

1. **Knowledge ingestion** — PDF and Word documents are fetched from a configured Google Drive folder, parsed to plain text, and cached locally by file hash to avoid redundant processing.
2. **Inbox polling** — Gmail is searched for threads matching `newer_than:24h -label:Agent-Processed`. Threads that already contain drafts are skipped to avoid interfering with human work in progress.
3. **Triage classification** — Each unread message is classified as `CUSTOMER_QUERY` or `SKIP` (newsletters, receipts, system notifications).
4. **Draft generation** — For customer queries, a reply is generated using only the knowledge base text. If the answer is not found, the thread is flagged for human handling.
5. **Label state** — Gmail labels track processing state: `Agent-Processed`, `Agent-Drafted`, `Agent-Skipped`, `Needs-Human`.

## Edge Case Handling

### Missing Documentation
If the knowledge base does not contain information relevant to a customer query, the agent outputs `ANSWER_NOT_FOUND` and does not create a draft. The thread is labeled `Needs-Human` for manual response.

### Angry or Urgent Escalations
The drafting prompt instructs a respectful, professional tone regardless of customer sentiment. Threads are not auto-escalated based on tone alone; escalation depends on whether the knowledge base can answer the question. If it cannot, the `Needs-Human` label ensures a person reviews it.

### Multi-Turn Threads
Once a thread carries `Agent-Processed`, it is excluded from future polling. If a customer replies to a draft that was already sent by a human, the thread remains processed. Future versions may add a `Reopened` workflow for continued conversations.

### Rate Limits
LLM and Gmail API errors are retried with exponential backoff (up to 3 attempts). If all retries fail, the thread is skipped without applying `Agent-Processed` so it can be retried on the next run.

### Knowledge Parse Failures
If a single PDF or Word file fails to parse, it is logged and the remaining documents are used. If all documents fail, every query in that run is flagged `Needs-Human`.

## Security & Permissions

- **OAuth scopes:** Gmail modify (read + draft + labels) and Drive readonly only. No delete scope, no Drive write scope.
- **Credential storage:** Environment variables or encrypted secrets (e.g., GitHub Secrets). Never committed to version control.
- **Logging:** Structured logs contain thread IDs and outcome categories only. No email bodies, customer names, or PII.
- **Ephemeral execution:** GitHub Actions runners are temporary; no email content persists after the run completes.

## Limitations (v1)

- English-language emails only
- No attachment parsing (customer-sent images or PDFs are not processed)
- Knowledge base limited to a single Google Drive folder
- Draft-only execution — human must click Send
- No real-time processing; runs on an hourly schedule (or on-demand trigger)