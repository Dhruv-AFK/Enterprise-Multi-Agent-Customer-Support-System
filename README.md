
<div align="center">

# Enterprise Multi-Agent Customer Support System

### AI-Powered Customer Support using LangGraph, FastAPI, AWS Bedrock, Pinecone RAG & Human-in-the-Loop Workflows

![Python](https://img.shields.io/badge/Python-3.12+-blue?logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi)
![LangGraph](https://img.shields.io/badge/LangGraph-Multi--Agent-1C3C3C)
![AWS Bedrock](https://img.shields.io/badge/AWS-Bedrock-FF9900?logo=amazonaws)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql)
![Pinecone](https://img.shields.io/badge/Pinecone-Vector%20Database-00BFA5)

</div>

---

## Overview

The **Enterprise Multi-Agent Customer Support System** is an AI-powered customer support platform designed to automate customer queries using specialized AI agents.

Instead of depending on a single LLM to handle every task, this project uses **LangGraph Multi-Agent Orchestration** to coordinate specialized agents responsible for order management, policy retrieval, customer memory, and refund processing.

The system combines Large Language Models, Retrieval-Augmented Generation (RAG), persistent memory, and human-in-the-loop approval to deliver intelligent and context-aware customer support.

### Key Highlights

- Multi-agent architecture using LangGraph.
- Supervisor-based intelligent task routing.
- Retrieval-Augmented Generation using Pinecone.
- AWS Bedrock integration with Amazon Nova Lite.
- Semantic memory using Amazon Titan Embeddings.
- PostgreSQL-based persistent conversation history.
- Human-in-the-loop refund approval.
- NVIDIA NeMo Guardrails for input protection.
- Persistent LangGraph workflow checkpoints.
- FastAPI backend and interactive support dashboard.
- Structured agent execution events and observability.

---

# Architecture

## 1. High-Level System Architecture

The application follows a modular architecture in which the frontend communicates with FastAPI, and the backend delegates customer requests to specialized AI agents through LangGraph.

![System Architecture](docs/Enterprise%20Multi-Agent%20Support%20Architecture.png.png)

### Architecture Layers

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | HTML, CSS, JavaScript | Customer support chat interface |
| API Layer | FastAPI | Handles HTTP requests and responses |
| Orchestration | LangGraph | Controls agent execution and routing |
| LLM | AWS Bedrock - Nova Lite | Language understanding and generation |
| Embeddings | Amazon Titan Embeddings V2 | Text embedding generation |
| Vector Database | Pinecone | Semantic search and retrieval |
| Relational Database | PostgreSQL | Orders, messages, events, and checkpoints |
| Guardrails | NVIDIA NeMo Guardrails | Input validation and safety checks |
| Observability | GlassFlow Rius | Agent execution monitoring |

---

## 2. End-to-End Workflow

The following diagram illustrates how a customer request travels through the system.

```mermaid
flowchart TD
    A["Customer"] --> B["Support Chat Interface"]
    B --> C["FastAPI Backend"]
    C --> D["Input Validation & Guardrails"]

    D -->|Unsafe Request| X["Reject Request"]
    D -->|Valid Request| E["LangGraph Workflow"]

    E --> F["Supervisor Agent"]
    F --> G{"Identify Intent"}

    G -->|Order Query| H["Order Agent"]
    G -->|Policy Query| I["Policy Agent"]
    G -->|Refund Request| H
    G -->|Memory Query| J["Memory Retrieval"]

    H <--> K[("PostgreSQL")]
    I --> L["Titan Embeddings"]
    L <--> M[("Pinecone Vector DB")]
    J <--> N[("Customer Memory")]

    H --> O["Answer Agent"]
    I --> O
    J --> O

    H -->|Refund Requires Approval| P["Approval Agent"]
    P --> Q["Human Approval"]
    Q -->|Approve / Reject| R["Resume LangGraph Workflow"]
    R --> K
    R --> O

    O --> S["Amazon Nova Lite"]
    S --> T["Final Response"]
    T --> B
```

### Workflow Explanation

1. The customer submits a query through the support dashboard.
2. FastAPI receives and validates the request.
3. Guardrails inspect the input for potentially unsafe instructions.
4. The Supervisor Agent analyzes the request and identifies its intent.
5. LangGraph routes the request to the appropriate specialized agent.
6. The selected agent retrieves the required information from PostgreSQL or Pinecone.
7. The Answer Agent generates a contextual response using AWS Bedrock.
8. If a refund requires approval, the workflow pauses until a human reviewer makes a decision.
9. The final response is returned to the customer.

---

## 3. Multi-Agent Architecture

Each agent has a specific responsibility.

### Supervisor Agent
- Understands customer intent.
- Classifies incoming requests.
- Extracts order IDs.
- Determines which agent should handle the request.
- Retrieves relevant conversation context and memory.

### Order Agent
- Retrieves customer order information.
- Checks order status and delivery details.
- Retrieves order amounts and refund status.
- Provides verified order information to the workflow.

### Policy Agent
- Handles company policy-related questions.
- Generates embeddings using Amazon Titan.
- Retrieves relevant policy documents from Pinecone.
- Provides context for accurate, policy-grounded responses.

### Approval Agent
- Handles refund approval workflows.
- Creates or reuses pending refund requests.
- Pauses execution using LangGraph interrupts.
- Waits for human approval or rejection.
- Resumes the saved workflow after the decision.

### Answer Agent
- Combines information from specialized agents.
- Uses retrieved context and conversation history.
- Generates customer-facing responses using Amazon Nova Lite.

---

# 4. Retrieval-Augmented Generation (RAG)

The system uses RAG to answer company policy questions using relevant documents rather than relying entirely on the LLM's internal knowledge.

### RAG Pipeline

![Company Policy RAG Pipeline Diagram](docs/Company%20Policy%20RAG%20Pipeline%20Diagram.png)

```mermaid
flowchart TD
    A["Company Policy Documents"] --> B["Text Processing"]
    B --> C["Amazon Titan Embeddings V2"]
    C --> D[("Pinecone Vector Database")]

    E["Customer Question"] --> F["Query Embedding"]
    F --> G["Similarity Search"]
    D --> G

    G --> H["Relevant Policy Documents"]
    H --> I["Policy Agent"]
    I --> J["Amazon Nova Lite"]
    J --> K["Grounded Response"]
```

### RAG Process

1. Company policy documents are loaded into the application.
2. Amazon Titan converts the documents into vector embeddings.
3. Embeddings are stored in Pinecone.
4. When a customer asks a policy question, the query is embedded.
5. Pinecone retrieves semantically relevant documents.
6. The retrieved context is passed to the Policy Agent.
7. AWS Bedrock generates a response grounded in the retrieved information.

**Pinecone namespaces:**

- `company-policy` — stores policy document embeddings.
- `customer-memory` — stores semantic customer memory.

---

# 5. Human-in-the-Loop Refund Workflow

Refund processing is treated as a sensitive operation.

The system requires a human decision before completing the demonstration refund workflow.

```mermaid
sequenceDiagram
    participant C as Customer
    participant API as FastAPI
    participant G as LangGraph
    participant DB as PostgreSQL
    participant H as Human Reviewer

    C->>API: Request Refund
    API->>G: Validated Request
    G->>DB: Retrieve Order Details
    G->>G: Check Refund Policy
    G->>DB: Create Pending Request
    G-->>API: Pause Workflow
    API-->>C: Awaiting Approval

    H->>API: Approve or Reject
    API->>G: Resume Workflow
    G->>DB: Save Approval Decision
    G->>DB: Update Refund State
    G-->>API: Workflow Completed
    API-->>C: Final Response
```

### Why Human-in-the-Loop?

- Prevents automatic execution of sensitive decisions.
- Allows human verification before refund processing.
- Maintains an auditable approval record.
- Supports workflow interruption and resumption.
- Uses PostgreSQL-backed LangGraph checkpoints.

**Note:** Refund actions update the project's demonstration database. They do not initiate real financial transactions or communicate with a payment gateway.

---

# 6. Conversation Memory

The application supports persistent conversation history and semantic memory.

### Memory Architecture

- Conversation messages are stored in PostgreSQL.
- Explicit customer facts are extracted from conversations.
- Amazon Titan converts extracted facts into embeddings.
- Pinecone stores semantic memory vectors.
- Memory retrieval is filtered using the conversation thread ID.
- LangGraph checkpoints preserve workflow state.

Example:

```text
Customer: My favorite programming language is Python.

Customer: What is my favorite programming language?

AI: You previously mentioned that your favorite
programming language is Python.
```

---

# 7. Guardrails and Security

The application uses multiple layers of input protection.

### Deterministic Validation
Checks for potentially unsafe patterns, including:
- Prompt injection attempts.
- Instruction override requests.
- Attempts to reveal secrets.
- Approval bypass attempts.
- Cross-customer data access requests.

### NVIDIA NeMo Guardrails
Provides an additional model-assisted layer for identifying potentially unsafe inputs.

These controls help reduce unsafe requests but do not replace authentication, authorization, tenant isolation, or production security controls.

---

# Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Python |
| Backend Framework | FastAPI |
| Agent Orchestration | LangGraph |
| LLM Framework | LangChain |
| Large Language Model | Amazon Nova Lite |
| AI Model Provider | AWS Bedrock |
| Embedding Model | Amazon Titan Embeddings V2 |
| Vector Database | Pinecone |
| Relational Database | PostgreSQL |
| Workflow Persistence | LangGraph PostgreSQL Checkpointer |
| AI Guardrails | NVIDIA NeMo Guardrails |
| Observability | GlassFlow Rius |
| Frontend | HTML, CSS, JavaScript |
| Server | Uvicorn |
| Containerization | Docker |

---

# Project Structure

```text
Enterprise-Multi-Agent-Customer-Support-System/
│
├── app/
│   ├── agents/
│   │   └── workflow.py
│   │
│   ├── services/
│   │   ├── aws_client.py
│   │   ├── facts.py
│   │   ├── guardrails.py
│   │   ├── llm.py
│   │   └── memory.py
│   │
│   ├── static/
│   │   ├── app.js
│   │   └── style.css
│   │
│   ├── templates/
│   │   └── index.html
│   │
│   ├── config.py
│   ├── db.py
│   └── main.py
│
├── data/
│   ├── orders.json
│   └── policies.json
│
├── docs/
│   ├── Enterprise_Multi_Agent_Customer_Support_Doc.md
│   ├── Enterprise_Multi_Agent_Implementation_Order.md
│   └── Enterprise Multi-Agent Support Architecture.png
│
├── rails/
│   ├── config.yml
│   └── rails.co
│
├── Dockerfile
├── requirements.txt
├── README.md
├── project_structure.py
└── test.py
```

---

# Getting Started

## Prerequisites

Make sure you have:

- Python 3.12 (recommended; check dependency compatibility).
- Git.
- PostgreSQL.
- AWS account with Amazon Bedrock access.
- Pinecone account and API key.

## 1. Clone the Repository

```bash
git clone https://github.com/entbappy/Enterprise-Multi-Agent-Customer-Support-System.git

cd Enterprise-Multi-Agent-Customer-Support-System
```

## 2. Create a Virtual Environment

**Windows:**

```powershell
python -m venv .venv

.\.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
python3 -m venv .venv

source .venv/bin/activate
```

## 3. Install Dependencies

```bash
python -m pip install --upgrade pip

pip install -r requirements.txt
```

## 4. Configure Environment Variables

Create a `.env` file in the project root.

```env
# PostgreSQL
DATABASE_URL=postgresql://username:password@localhost:5432/customer_support

# AWS Bedrock
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
AWS_SESSION_TOKEN=
AWS_REGION=us-east-1

BEDROCK_CHAT_MODEL=amazon.nova-lite-v1:0
BEDROCK_EMBED_MODEL=amazon.titan-embed-text-v2:0

# Pinecone
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_INDEX=enterprise-multi-agent
PINECONE_CLOUD=aws
PINECONE_REGION=us-east-1

# Optional Observability
RIUS_API_KEY=
RIUS_SERVICE_NAME=enterprise-multi-agent
RIUS_CAPTURE_CONTENT=false

# Guardrails
ENABLE_NEMO=true
```

**Important:** Never commit your `.env` file, AWS credentials, database passwords, or Pinecone API key to GitHub.

The Pinecone index should use 1024-dimensional vectors with cosine similarity.

## 5. Run the Application

Run this command from the project root:

```bash
python -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Open your browser:

| Service | URL |
|---|---|
| Customer Support Dashboard | http://localhost:8000 |
| API Documentation | http://localhost:8000/docs |
| ReDoc | http://localhost:8000/redoc |
| Health Check | http://localhost:8000/api/health |

The application initializes PostgreSQL, Bedrock embeddings, Pinecone, and workflow persistence during startup. Configure these services before launching it.

---

# API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Customer support dashboard |
| POST | `/api/chat` | Submit customer query |
| POST | `/api/approve` | Approve or reject refund |
| GET | `/api/health` | Application health |
| GET | `/api/knowledge` | Retrieve policy documents |
| GET | `/api/orders` | Retrieve order records |
| GET | `/api/history/{thread_id}` | Conversation history |
| GET | `/api/memory/{thread_id}` | Customer memory |
| GET | `/api/events/{thread_id}` | Agent execution events |
| GET | `/api/refund-requests/{thread_id}` | Refund request history |

## Example Chat Request

```http
POST /api/chat
Content-Type: application/json
```

```json
{
  "question": "Where is order ORD-1002?",
  "thread_id": "customer-session-001"
}
```

## Example Refund Approval

```http
POST /api/approve
Content-Type: application/json
```

```json
{
  "thread_id": "customer-session-001",
  "approved": true
}
```

---

# Example Customer Queries

Try the following queries in the support dashboard:

| Scenario | Example |
|---|---|
| Order Tracking | Where is order ORD-1002? |
| Refund Request | Can I get a refund for ORD-1010? |
| Policy Question | What is your return policy? |
| Damaged Item | What happens if my product arrives damaged? |
| Store Memory | My favorite programming language is Python. |
| Retrieve Memory | What is my favorite programming language? |

---

# Database Design

PostgreSQL stores transactional data, conversations, and persistent workflow state.

| Table | Responsibility |
|---|---|
| `orders` | Customer order information |
| `messages` | Conversation history |
| `events` | Agent execution events |
| `refund_requests` | Refund approval records |
| `memory_facts` | Extracted customer facts |
| `knowledge_documents` | Policy document records |
| LangGraph checkpoint tables | Persistent graph state |

### Vector Database

Pinecone stores semantic embeddings in separate namespaces:

- `company-policy`
- `customer-memory`

---

# Observability

The system records structured events to help understand the execution of the multi-agent workflow.

Events can include:

- Supervisor routing.
- Order retrieval.
- Policy retrieval.
- Memory operations.
- Refund approval decisions.
- Guardrail rejections.
- Workflow errors.
- Response generation.

Use:

```http
GET /api/events/{thread_id}
```

The optional GlassFlow Rius integration can provide additional observability when configured.

---

# Testing

The repository includes a manual Bedrock smoke test:

```bash
python test.py
```

This requires valid AWS credentials and Bedrock model access.

You can also test the API:

```bash
curl http://localhost:8000/api/health
```

```bash
curl -X POST http://localhost:8000/api/chat \
-H "Content-Type: application/json" \
-d '{"question":"Where is ORD-1002?"}'
```

---

# Troubleshooting

| Error | Possible Solution |
|---|---|
| `ModuleNotFoundError: No module named app` | Run Uvicorn from the repository root. |
| PostgreSQL connection error | Verify database URL, hostname, port, and database availability. |
| AWS `UnrecognizedClientException` | Check AWS credentials, session token, and region. |
| Bedrock access denied | Verify model access and IAM permissions. |
| Pinecone authentication error | Check your Pinecone API key. |
| Pinecone dimension mismatch | Verify the index uses 1024 dimensions. |
| Startup failure | Inspect the first underlying exception; external services are initialized during startup. |

---

# Production Readiness

This project is a prototype and requires additional hardening before public production deployment.

Recommended improvements:

- Add authentication and role-based authorization.
- Implement customer and tenant isolation.
- Secure refund approval endpoints.
- Add API rate limiting.
- Configure HTTPS and secure secret management.
- Add automated unit and integration tests.
- Integrate a real order-management service.
- Add secure payment-provider integration.
- Improve audit logging and monitoring.

**Current limitation:** The project uses synthetic order data and demonstration refund updates. It does not execute real payment or refund transactions.

---

# Future Enhancements

- [ ] Authentication and role-based access control.
- [ ] Real order-management integration.
- [ ] Payment gateway integration.
- [ ] Automated agent evaluation.
- [ ] Advanced agent observability.
- [ ] Production deployment.
- [ ] Automated testing and CI/CD.
- [ ] Improved policy document ingestion.

---

# Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push the branch.
5. Create a Pull Request.

Please do not commit credentials, secrets, or private customer information.

---

# License

This project is distributed under the MIT License. See the `LICENSE` file for details.

---

<div align="center">

### Built with LangGraph, FastAPI, AWS Bedrock & Pinecone

**Enterprise Multi-Agent Customer Support System**

</div>
