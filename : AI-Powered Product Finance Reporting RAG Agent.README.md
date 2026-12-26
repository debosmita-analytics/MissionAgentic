# NovaCart Product Finance Reporting Agent

An agentic RAG system built in **n8n** that drafts a monthly financial standing report for an e-commerce business. It combines internal sales data with external industry research, validates the result, and emails it after a human approves it.

> Built and deployed for an e-commerce client (NovaCart).

## The problem

The client's Product Finance team prepared a monthly report for leadership by collecting internal sales figures, reading external market reports and cross-referencing the two by hand. This was slow and easy to get wrong.

## What it does

- Ingests internal documents, a weekly sales Google Sheet and external PDFs into Pinecone every night
- Answers questions and writes reports through a chat interface
- Generates a report on the 1st of each month, or on request for any two months in the form
- Checks the report's structure and sourcing before anyone sees it
- Waits for a reviewer to approve it before emailing stakeholders
- Sends an alert email when the report workflow fails

## Architecture

```mermaid
flowchart LR
    subgraph Sources
        D[Internal documents<br/>Google Drive]
        S[Weekly sales<br/>Google Sheet]
        P[External reports<br/>PDFs]
    end
    subgraph Pinecone
        I[(internal namespace)]
        E[(external namespace)]
    end
    D -->|chunk 3000/200| I
    S -->|row and summary records| I
    P -->|redact emails, chunk 500/50| E
    I --> A[AI Agent<br/>two retrieval tools + Cohere rerank]
    E --> A
    A --> V{Validate}
    V -->|invalid| X[Exception email]
    V -->|valid| H{Human approval}
    H -->|reject| N[Rejection notice]
    H -->|approve| M[Email stakeholders]
```

## Tech stack

| Layer | Choice |
|---|---|
| Orchestration | n8n |
| LLM | `openai/gpt-6-luna` through OpenRouter |
| Embeddings | OpenAI `text-embedding-3-large`, 1024 dimensions |
| Vector database | Pinecone, one index, two namespaces |
| Reranker | Cohere |
| Integrations | Google Drive, Google Sheets, Gmail |

## Workflows

### 1. Ingestion (nightly, 2 AM)
![Ingestion workflow](docs/images/ingestion-workflow.png)

The sales sheet is turned into three kinds of self-describing records: one per product per week, one per product per month, and one per month for the whole portfolio. Totals are computed in code, not by the model.

### 2. Chat agent
![Chat agent workflow](docs/images/chat-agent-workflow.png)

An agent with two retrieval tools. It searches internal data per product and per month, then searches external research.

### 3. Report generation and delivery
![Report delivery workflow](docs/images/report-delivery-workflow.png)

Form or schedule trigger, structured JSON output, validation in code, HTML email, human approval, delivery.

### 4. Error alert
![Error alert workflow](docs/images/error-alert-workflow.png)

## Deployment

Runs on n8n Cloud. Ingestion is scheduled nightly and report generation monthly, with human approval before delivery and a separate error alert workflow.

## Retrieval settings

| Tool | Candidates fetched | Kept after rerank |
|---|---|---|
| Internal finance | 30 | 12 |
| External market | set in workflow | 5 |

## Guardrails

- Never invent figures; say when data is unavailable
- Margin is reported as unavailable because the data has no cost figures
- Every product row and figure needs a source
- Email addresses in external PDFs are redacted before embedding
- Nothing reaches stakeholders without approval

## Testing

I asked questions whose answers I could check against the sales sheet: a quarterly total, a single week, a month-over-month change and a product ranking. All four matched. A question on external market trends showed weak retrieval, which is the main open item.

## Known limitations

- Validation checks structure and sourcing, not whether each number matches the sheet
- External retrieval is weak, and coverage of all external PDFs still needs verification
- The model calculates month-over-month changes; this belongs in code
- The namespace is cleared before reloading, so a failed run can leave it incomplete
- Only email addresses are redacted, and only in external files
- No automated evaluation set yet

## Roadmap

1. Compare every reported figure with the sheet before approval
2. Query sales data directly (SQL or sheet lookup) and keep RAG for documents
3. Build an evaluation set for retrieval and answer accuracy
4. Stop scheduled runs early when the reporting month has no data

More detail: [Approach, challenges and fixes](docs/APPROACH_AND_CHALLENGES.md)

## Setup

1. Import the workflow JSON files from `workflows/` into n8n.
2. Add credentials for OpenAI, OpenRouter, Pinecone, Cohere, Google Drive, Google Sheets and Gmail.
3. Create a Pinecone index with 1024 dimensions and cosine similarity.
4. Point the Drive and Sheets nodes at your own folders and sheet, and set the email recipients.
5. Run ingestion once, then test from the chat before turning on the schedule.

Client data and third-party research reports are not included in this repository.

