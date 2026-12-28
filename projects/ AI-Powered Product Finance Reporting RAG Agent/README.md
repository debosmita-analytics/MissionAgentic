# AI-Powered Product Finance Reporting Agent

A RAG-powered agent, built in **n8n**, that combines internal product sales data with external market research into a monthly financial standing report, then emails it after a human approves it.

> Applied AI project for an e-commerce client business scenario (NovaCart), deployed on n8n Cloud.

## Problem statement

The Product Finance team delivers a monthly analysis that shapes leadership's strategic decisions. Each month the team:

- collects internal product sales and performance data
- reads external industry reports on market conditions and consumer behaviour
- combines both into a report on the company's standing against the market

Done by hand, this cross-referencing is slow and prone to oversight.

**Goal:** generate a Monthly Financial Standing Report by the 1st of every month and send it to the designated stakeholder.

## My contribution

- Designed and built the agentic reporting workflows in n8n
- Developed RAG ingestion pipelines with Google Drive, OpenAI embeddings and Pinecone, with separate namespaces for internal and external data
- Configured retrieval and analysis to produce structured reports on revenue, product performance, market trends and recommendations
- Added source-grounding and missing-data safeguards
- Automated monthly report generation and stakeholder communication

## Architecture

```mermaid
flowchart LR
    D[Internal documents] --> I[(Internal namespace)]
    S[Weekly sales sheet] --> I
    P[External report PDFs] -->|redact emails| E[(External namespace)]
    I --> A[AI agent<br/>two tools + Cohere rerank]
    E --> A
    A --> V{Validate}
    V -->|invalid| X[Exception email]
    V -->|valid| H{Human approval}
    H -->|reject| N[Rejection notice]
    H -->|approve| M[Email stakeholder]
```

## Tools used

| Purpose | Tool |
|---|---|
| Orchestration and scheduling | n8n Cloud, a workflow automation platform |
| Chat model | `openai/gpt-6-luna` through OpenRouter |
| Embeddings | OpenAI `text-embedding-3-large`, 1024 dimensions |
| Vector database | Pinecone: one index, two namespaces |
| Second-stage retrieval | Cohere reranker |
| Sources and delivery | Google Drive, Google Sheets, Gmail |

## How it works

### 1. Data ingestion (nightly, 2 AM)
![Ingestion workflow](docs/images/ingestion-workflow.png)
Workflow Name : RAG_Ingestion_Simple_Novacart

<img width="1812" height="630" alt="ingestion-workflow" src="https://github.com/user-attachments/assets/32b8f31e-b8cf-4981-97cc-45e964976d49" />















- **Internal documents:** downloaded from Google Drive, chunked and stored
- **Weekly sales:** read from a Google Sheet and turned into weekly, monthly and portfolio records
- **External reports:** published industry reports in PDF form; text is extracted, email addresses redacted, then chunked and stored
- Namespaces are cleared before reloading, so duplicates do not pile up

### 2. Chat agent
![Chat agent workflow](docs/images/chat-agent-workflow.png)
Workflow Name :RAG_Query_Simple_Novacart (1)

<img width="1594" height="629" alt="chat-agent-workflow" src="https://github.com/user-attachments/assets/7a474921-54f6-49ed-8a2b-073e7ed7c69e" />






















A request such as *"Generate the report for November 2025 vs October 2025"* goes to an agent with two retrieval tools. It searches each product for both months, then the external research.

Report sections: Executive Summary, Internal Performance, External Market, Comparison, Risks and Opportunities, Recommendations, Sources.

### 3. Report generation and delivery
![Report delivery workflow](docs/images/report-delivery-workflow.png)
Workflow Name : RAG_Automate_ReportGen&Email Delivery_simple_V1

<img width="1669" height="610" alt="report-delivery-workflow" src="https://github.com/user-attachments/assets/28c488b6-9ca1-47d6-98c3-f27ed1632826" />



































- **Trigger:** request form, or schedule on the 1st at 09:00 (Asia/Calcutta)
- **Generate:** the agent returns a fixed JSON structure
- **Validate:** code checks months, sections and sources
- **Approve:** a reviewer approves or rejects the HTML report within 2 days
- **Deliver:** approved reports go to the stakeholder; rejections send a notice

### 4. Error alert
![Error alert workflow](docs/images/error-alert-workflow.png)

<img width="1290" height="540" alt="error-alert-workflow" src="https://github.com/user-attachments/assets/3f41c762-8b99-4582-8f1e-0fd6cd0dfddc" />
















Workflow Name : Error Alert - RAG Report Generator
A separate workflow emails an alert when report generation fails.

## Key design decisions

### Chunking

| Content | Size / overlap | Why |
|---|---|---|
| Internal documents | 3000 / 200 characters | About 750 tokens: holds a complete idea while staying on one topic |
| External PDFs | 500 / 50 characters | Smaller, focused passages for a different kind of document |
| Sales records | One per row or summary | Every record names its product and period |

These are starting values, to be tuned with real queries.

### Retrieval

| Tool | Candidates fetched | Kept after rerank |
|---|---|---|
| Internal finance | 30 | 12 |
| External market | Set in workflow | 5 |

A wide first search protects recall. Reranking then keeps the context small, which limits noise, cost and latency.

## Guardrails

1. **Prompt:** never invent figures, say when data is missing, report margin as unavailable, cite sources
2. **Code:** validation of months, sections and sources; a failed report raises an exception email
3. **Human in the loop:** a reviewer approves before delivery

Email addresses in external documents are also redacted before storage.

## Challenges and fixes

| Challenge | Cause | Fix |
|---|---|---|
| Agent declined the October vs September 2025 report | 500-character chunks cut tables; numbers lost their product names | Larger chunks first, then self-describing records from the sheet |
| Figures attributed to the wrong product | Rows retrieved without labels | Labelled records; flag duplicates and missing weeks |
| Agent searched once or not at all | Weak tool instructions | Clearer descriptions, minimum searches, fixed order |
| Right chunks ranked too low | Vector similarity alone | Fetch wide, then rerank with Cohere |
| Risk of invented figures | Model filling gaps | Prompt rules, sources, validation, human approval |
| External answers weak (open) | Not yet confirmed | Check all PDFs are stored; tune chunk size and result count |

More detail: [Approach, challenges and fixes](docs/APPROACH_AND_CHALLENGES.md)

## Results

| Test question | Result |
|---|---|
| NovaPhone X1 revenue and units, Q3 2025 | Correct |
| NovaCart Essentials, week starting Sep 16, 2025 | Correct |
| Portfolio revenue change, November to December 2025 | Correct |
| Four products ranked by November 2025 revenue | Correct |
| AI and semiconductor trends, 2025â€“2026 | Weak retrieval |

Sales answers were checked against the sheet.

## Limitations and next steps

- Validation checks sources, not whether each number matches the sheet
- Query sales data directly and keep retrieval for documents
- Calculate month-over-month changes in code
- Stop scheduled runs early when the reporting month has no data
- Add a market data API for current numeric indicators
- Build an evaluation set and resolve external retrieval

## Setup

1. Import the workflow JSON files from `workflows/` into n8n.
2. Add credentials for OpenAI, OpenRouter, Pinecone, Cohere, Google Drive, Google Sheets and Gmail.
3. Create a Pinecone index with 1024 dimensions and cosine similarity.
4. Point the Drive and Sheets nodes at your own data and set the recipients.
5. Run ingestion once and test from the chat before enabling the schedule.

Client data and third-party research reports are not included in this repository.

