# Gmail Customer Support Agent - AI-Powered Email Triage & Draft Generation

An AI agent that monitors a business Gmail inbox, identifies genuine customer queries, and drafts professional replies grounded exclusively in company knowledge documents. The agent never sends emails autonomously — every reply is created as a native Gmail draft inside the conversation thread for human review, editing, and sending.

![Gmail Support Agent Demo](images/Screenshot%202026-12-14%20003008.png)

## What It Solves

Support inboxes are flooded with newsletters, receipts, and automated notifications mixed with real customer questions. Fully autonomous AI bots risk hallucinating policies or sending emails without approval. This agent solves both problems with a human-in-the-loop design:

- **Smart triage** separates customer queries from noise
- **Knowledge-grounded drafting** uses only your PDF/Word documents — no hallucinated facts
- **Human-in-the-loop** means drafts appear in Gmail for your review; nothing is sent without your approval
- **Zero infrastructure** — state is tracked via Gmail labels, no database required

## Architecture & Workflow

```mermaid
graph TD
    A[Incoming Gmail Message] --> B{Intent & Urgency Classification}
    B -->|Customer Query| C[Google Drive Knowledge Lookup]
    B -->|Skip| D[Apply Agent-Skipped Label]
    C --> E[Draft / Reply Generation]
    E -->|Answer Found| F[Create Native Gmail Draft]
    E -->|Answer Not Found| G[Flag Needs-Human Label]
    F --> H[Human-in-the-Loop: Review & Send]
    G --> H
    D --> I[Apply Agent-Processed Label]
    H --> I
    C --> I
```

![System Architecture](images/Screenshot%202026-12-14%20003020.png)

## Key Capabilities

- **Email triage & categorization** — distinguishes customer queries from newsletters, receipts, and system notifications
- **Context-aware drafting** — generates replies using only your Google Drive knowledge documents (PDFs and Word files)
- **Priority & SLA flagging** — unanswerable emails are flagged `Needs-Human` for manual escalation
- **Safe draft-first execution** — creates native Gmail drafts in-thread; never sends autonomously
- **Label-based state management** — `Agent-Processed`, `Agent-Drafted`, `Agent-Skipped`, `Needs-Human`; no database required

![Gmail Labels State](images/Screenshot%202026-12-14%20003029.png)

## Tech Stack & Permissions

| Layer | Technology |
|-------|------------|
| Language | Python 3.11 |
| Gmail integration | Gmail API |
| Knowledge source | Google Drive API |
| LLM inference | Groq / OpenAI / Anthropic (provider-agnostic) |
| Document parsing | pdfplumber, python-docx |
| Orchestration | GitHub Actions (hourly cron) |

**Least-privilege OAuth scopes:**
- `https://www.googleapis.com/auth/gmail.modify` — read messages, create drafts, apply labels
- `https://www.googleapis.com/auth/drive.readonly` — read knowledge documents only

No delete scope, no Drive write scope, no full Gmail access.

## Live Example (Synthetic Demo)

**Mock incoming customer email:**

> **Subject:** How do I reset my account password?
> **Body:** I can't log in to my account and I don't see a "Forgot Password" link. Can you help me reset it? I need access urgently for a presentation tomorrow.

**Agent triage output (structured):**

```json
{
  "thread_id": "18abc777",
  "classification": "CUSTOMER_QUERY",
  "priority": "high",
  "matched_document": "account-recovery-sop.pdf",
  "action": "draft_reply",
  "labels_applied": ["Agent-Processed", "Agent-Drafted"]
}
```

**Generated Gmail draft reply:**

> Hi there,
>
> I'm sorry you're having trouble logging in. You can reset your password by visiting our account recovery page at [company.com/account-recovery](https://company.com/account-recovery) and following the prompts.
>
> If you don't receive the reset email within 15 minutes, please reply to this thread and we'll assist you manually.
>
> Best regards,  
> Support Team

## Availability & Services

The packaged AI agent skill is available on **Agensi**: [https://www.agensi.io/skills/gmail-customer-support-agent](https://www.agensi.io/skills/gmail-customer-support-agent)

Custom setup, integration, and brand-tone customization are available for teams. Contact via the Agensi listing or GitHub issues.

---

*This repository is a public architecture and demo showcase. It contains synthetic sample data and documentation only — no proprietary implementation code, secrets, or credentials are included.*
