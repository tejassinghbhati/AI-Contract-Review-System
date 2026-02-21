# Contract Review System

> **B2B SaaS platform for legal teams to review contracts, extract clauses, identify risks, and manage approval workflows with AI assistance.**

---

## 📋 **Table of Contents**

- [Architecture Overview](#architecture-overview)
- [Key Technical Decisions](#key-technical-decisions)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Setup Instructions](#setup-instructions)
- [Running Tests](#running-tests)
- [API Documentation](#api-documentation)
- [AI Usage & Oversight](#ai-usage--oversight)
- [Known Limitations](#known-limitations)
- [Extension Paths](#extension-paths)

---

## 🏗️ **Architecture Overview**

### Layered Architecture (Strict Separation)

```
┌─────────────────────────────────────────────────────────┐
│                     HTTP Requests                        │
└──────────────────────┬──────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────┐
│  ROUTES (Flask Blueprints)                               │
│  - HTTP request/response handling                        │
│  - Input validation with Pydantic                        │
│  - No business logic or SQL                              │
└──────────────────────┬──────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────┐
│  SERVICES (Business Logic Layer)                         │
│  - Contract lifecycle management                         │
│  - AI clause extraction & risk analysis                  │
│  - Approval workflow with rules                          │
│  - State machine enforcement                             │
│  - No HTTP or SQL                                        │
└──────────────────────┬──────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────┐
│  REPOSITORIES (Data Access Layer)                        │
│  - All SQL queries isolated here                         │
│  - CRUD + specialized queries                            │
│  - No business logic                                     │
└──────────────────────┬──────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────┐
│  MODELS (Domain Entities)                                │
│  - Contract, Clause, RiskFlag                            │
│  - State machine validation                              │
│  - Invariant enforcement                                 │
└──────────────────────┬──────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────┐
│  DATABASE (PostgreSQL)                                   │
│  - Constraints enforce rules                             │
│  - Triggers auto-update timestamps                       │
│  - CASCADE deletes maintain integrity                    │
└──────────────────────────────────────────────────────────┘
```

**Benefits:**
- **Clear boundaries:** Each layer has single responsibility
- **Testable:** Layers can be tested independently
- **Maintainable:** Changes localized to appropriate layer
- **Predictable:** Data flows in one direction

---

## 🎯 **Key Technical Decisions**

### 1. **State Machine for Contract Lifecycle**

**Problem:** Prevent invalid contract states (e.g., DRAFT → APPROVED without review).

**Solution:** Enforce state transitions at domain model level.

```python
VALID_TRANSITIONS = {
    ContractState.DRAFT: [ContractState.UNDER_REVIEW],
    ContractState.UNDER_REVIEW: [ContractState.FLAGGED, ContractState.APPROVED, ContractState.REJECTED],
    ContractState.FLAGGED: [ContractState.UNDER_REVIEW, ContractState.REJECTED],
    ContractState.APPROVED: [],  # Terminal
    ContractState.REJECTED: [],  # Terminal
}

# Usage
contract.transition_to(ContractState.APPROVED)  # ✅ Validates transition
contract.state = ContractState.APPROVED  # ❌ Not allowed (no setter)
```

**Impact:** Impossible to bypass validation - state is always consistent.

---

### 2. **AI with Mandatory Human Oversight**

**Problem:** AI makes mistakes - blindly trusting outputs is dangerous.

**Solution:** Mark ALL AI-generated content and require human review.

```python
# AI-extracted clause
clause = Clause(
    content="Payment terms: Net 30 days",
    clause_type=ClauseType.PAYMENT_TERMS,
    generated_by_ai=True,   # ← MANDATORY marker
    reviewed=False,          # ← Starts unreviewed
    confidence_score=0.85    # ← Transparency
)

# Business rule enforced at model level
if clause.generated_by_ai and clause.confidence_score is None:
    raise ValueError("AI clauses MUST have confidence score")
```

**Impact:**
- Every AI output is traceable
- Confidence scores provide transparency
- Humans have final say

---

### 3. **Critical Risks Block Approval**

**Problem:** Contracts with serious legal issues shouldn't be approved.

**Solution:** Service layer enforces hard stop on critical risks.

```python
def approve_contract(self, contract_id: int) -> Contract:
    # BUSINESS RULE: Check for critical risks
    if self.risk_repo.has_critical_risks(contract_id):
        raise ApprovalBlockedError("Critical risks must be resolved first")
    
    # Proceed with approval
    contract.transition_to(ContractState.APPROVED)
    return self.contract_repo.update(contract)
```

**Impact:** No way to approve dangerous contracts - safety enforced.

---

### 4. **Repository Pattern (SQL Isolation)**

**Problem:** SQL scattered across codebase is hard to maintain.

**Solution:** ALL SQL queries in repository layer.

```python
# ✅ CORRECT - SQL in repository
class ContractRepository:
    def find_by_state(self, state: ContractState):
        sql = "SELECT * FROM contracts WHERE state = %s"
        # ... execute query

# ❌ WRONG - SQL in service
class ContractService:
    def get_drafts(self):
        sql = "SELECT * FROM contracts WHERE state = 'draft'"  # ❌ NO!
```

**Impact:**
- Easy to test (mock repositories)
- Query optimization in one place
- Database changes don't ripple through codebase

---

### 5. **Pydantic for Input Validation**

**Problem:** Invalid API inputs cause cryptic errors.

**Solution:** Validate at API boundary with Pydantic.

```python
class ContractCreateRequest(BaseModel):
    title: str = Field(..., min_length=1, max_length=200)
    content: str = Field(..., min_length=10)

# Automatic validation
@route('/contracts', methods=['POST'])
def create_contract():
    data = ContractCreateRequest(**request.json)  # ← Validates or raises
    # ... proceed with valid data
```

**Impact:**
- Type safety at API boundaries
- Clear error messages
- Self-documenting API

---

## 🛠️ **Technology Stack**

### Backend
- **Language:** Python 3.10+
- **Framework:** Flask (REST API)
- **Database:** PostgreSQL 12+
- **ORM:** None (raw SQL in repositories)
- **Validation:** Pydantic v2
- **AI:** Anthropic Claude API
- **Testing:** pytest

### Frontend
- **Framework:** React 18
- **Build Tool:** Vite
- **Styling:** CSS (responsive design)
- **HTTP Client:** Axios

### Infrastructure
- **Containerization:** Docker + Docker Compose
- **Database Driver:** psycopg2

---

## 📁 **Project Structure**

```
contract-reviewer/
├── backend/
│   ├── app/
│   │   ├── models/          # Domain entities (Contract, Clause, RiskFlag)
│   │   ├── repositories/    # Dataaccess (ALL SQL here)
│   │   ├── services/        # Business logic (AI, workflows)
│   │   ├── schemas/         # Pydantic request/response models
│   │   ├── routes/          # Flask blueprints (HTTP only)
│   │   ├── config.py        # Settings with Pydantic
│   │   ├── database.py      # Connection pooling
│   │   └── __init__.py      # Flask app factory
│   ├── tests/               # pytest test suite
│   ├── migrations/          # SQL schema files
│   ├── requirements.txt     # Python dependencies
│   └── run.py               # Application entry point
├── frontend/                # React application (TODO)
├── docker-compose.yml       # Local development environment
├── .env.example             # Environment variables template
└── README.md                # This file
```

---

## 🚀 **Setup Instructions**

### Prerequisites

- Python 3.10+
- PostgreSQL 12+
- (Optional) Docker & Docker Compose

### Option 1: Docker Compose (Recommended)

```bash
# 1. Clone repository
git clone <repo-url>
cd contract-reviewer

# 2. Copy environment file
cp .env.example .env

# 3. Add your Anthropic API key to .env
# ANTHROPIC_API_KEY=your_key_here

# 4. Start all services
docker-compose up

# Backend: http://localhost:5000
# Frontend: http://localhost:5173
# Database: localhost:5432
```

### Option 2: Manual Setup

#### Backend

```bash
# 1. Create virtual environment
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Setup PostgreSQL
createdb contract_review
psql contract_review < migrations/init_schema.sql

# 4. Configure environment
cp ../.env.example ../.env
# Edit .env with your database credentials and API key

# 5. Run application
python run.py

# API available at: http://localhost:5000
```

#### Database Setup

```sql
-- Create database
CREATE DATABASE contract_review;

-- Run migrations
\i backend/migrations/init_schema.sql
```

---

## 🧪 **Running Tests**

### Backend Tests

```bash
cd backend

# Run all tests
pytest

# Run with coverage
pytest --cov=app --cov-report=html

# Run specific test file
pytest tests/test_models.py

# Run specific test
pytest tests/test_models.py::TestContractModel::test_transition_from_draft_to_under_review_succeeds
```

### Test Database

Tests require a separate test database:

```sql
CREATE DATABASE contract_review_test;
```

Tests automatically use `contract_review_test` and reset state between runs.

---

## 📚 **API Documentation**

### Base URL: `http://localhost:5000/api`

### Contracts

#### Create Contract
```http
POST /contracts
Content-Type: application/json

{
  "title": "Software License Agreement",
  "content": "This Agreement is entered into..."
}

Response: 201 Created
{
  "id": 1,
  "title": "Software License Agreement",
  "state": "draft",
  ...
}
```

#### List Contracts
```http
GET /contracts?state=under_review&limit=10

Response: 200 OK
{
  "contracts": [...],
  "total": 5
}
```

#### Get Contract
```http
GET /contracts/{id}

Response: 200 OK
{
  "id": 1,
  "title": "...",
  ...
}
```

#### Update Contract
```http
PUT /contracts/{id}
Content-Type: application/json

{
  "title": "Updated Title",
  "content": "Updated content..."
}
```

#### Submit for Review
```http
POST /contracts/{id}/submit-review

Response: 200 OK
{
  "id": 1,
  "state": "under_review",
  ...
}
```

#### Approve Contract
```http
POST /contracts/{id}/approve

Response: 200 OK (if no critical risks)
Response: 400 Bad Request (if critical risks exist)
{
  "error": "Cannot approve: 2 CRITICAL risks must be resolved",
  "blocked": true
}
```

#### Reject Contract
```http
POST /contracts/{id}/reject
```

### Clauses

#### Extract Clauses (AI)
```http
POST /clauses/contract/{id}/extract

Response: 200 OK
{
  "extracted_count": 5,
  "clauses": [
    {
      "id": 1,
      "content": "Payment terms: Net 30 days",
      "clause_type": "payment_terms",
      "generated_by_ai": true,
      "reviewed": false,
      "confidence_score": 0.92
    },
    ...
  ]
}
```

#### Get Contract Clauses
```http
GET /clauses/contract/{id}
```

#### Mark Clause Reviewed
```http
POST /clauses/{id}/review
```

### Risks

#### Analyze Risks (AI)
```http
POST /risks/contract/{id}/analyze

Response: 200 OK
{
  "identified_count": 3,
  "critical_count": 1,
  "high_count": 1,
  "medium_count": 1,
  "low_count": 0,
  "blocks_approval": true,
  "risks": [...]
}
```

#### Get Contract Risks
```http
GET /risks/contract/{id}
```

---

## 🤖 **AI Usage & Oversight**

### Clause Extraction

**How it works:**
1. User uploads contract
2. User triggers "Extract Clauses"
3. System sends contract text to Claude API
4. Claude identifies and classifies clauses
5. System stores with `generated_by_ai=True` and `reviewed=False`
6. **Human must review before trusting**

**Prompt Strategy:**
- Specific clause type taxonomy
- Requests confidence scores
- JSON output for parsing
- Temperature=0 for consistency

**Sample Prompt:**
```
Extract key clauses from this contract. For each clause:
1. Classify into: payment_terms, termination, liability, ...
2. Extract exact text
3. Assign confidence (0.0-1.0)

Return JSON:
{
  "clauses": [
    {"type": "payment_terms", "content": "...", "confidence": 0.95},
     ...
  ]
}

Contract: <text>
```

### Risk Analysis

**How it works:**
1. User triggers "Analyze Risks"
2. System sends contract to Claude API
3. Claude identifies legal risks with severity
4. System stores risks with `generated_by_ai=True`
5. **CRITICAL risks automatically block approval**

**Risk Severity Levels:**
- **CRITICAL:** Showstoppers (blocks approval)
- **HIGH:** Significant legal exposure
- **MEDIUM:** Should be addressed
- **LOW:** Minor concerns

**Business Rule:** Contracts with CRITICAL risks **cannot** be approved until risks are resolved or downgraded.

### AI Transparency

All AI outputs include:
- `generated_by_ai` flag
- `confidence_score` (for clauses)
- Visible badges in UI
- Separate review workflow

**No silent AI decisions** - humans always have final say.

---

## ⚠️ **Known Limitations**

1. **AI Accuracy**
   - AI extraction/analysis requires human verification
   - Not 100% accurate - false positives/negatives exist
   - Confidence scores are estimates

2. **Text Input Only**
   - No PDF parsing
   - No OCR support
   - Must paste text manually

3. **Basic Authentication**
   - Uses hardcoded user ID (TODO)
   - No real auth system (not production-ready)

4. **No Real-Time Updates**
   - Requires page refresh
   - No WebSockets

5. **Single Tenant**
   - No multi-organization support
   - All users see all contracts

---

## 🔮 **Extension Paths**

### Near-Term Enhancements

1. **PDF Support**
   - Upload PDF files
   - Extract text with OCR
   - Preserve formatting

2. **Authentication & Authorization**
   - User registration/login
   - Role-based access (admin, reviewer, viewer)
   - API key auth for integrations

3. **Clause Comparison**
   - Compare clauses across contracts
   - Identify standard vs. custom language
   - Flag deviations from templates

4. **Advanced AI Features**
   - Suggest clause improvements
   - Generate risk mitigation language
   - Auto-categorize contracts

### Long-Term Vision

1. **Multi-Tenant SaaS**
   - Organization isolation
   - Team collaboration
   - Usage-based billing

2. **Integrations**
   - DocuSign (e-signatures)
   - Salesforce (CRM sync)
   - Slack (notifications)

3. **Analytics Dashboard**
   - Contract velocity metrics
   - Risk trends over time
   - Clause library analytics

4. **Template Library**
   - Pre-approved clause templates
   - One-click insertion
   - Version control

5. **Audit Trail**
   - Full history of changes
   - Who reviewed what and when
   - Compliance reporting

---

## 👤 **Author**

Built for job application assessment demonstrating:
- Clean architecture
- Domain-driven design
- Test-driven development
- AI integration best practices
- Production-ready code quality

---

## 📄 **License**

Assessment project - not for production use.

---

## 🆘 **Troubleshooting**

### Database Connection Failed
```
Check:
- PostgreSQL is running
- Credentials in .env are correct
- Database exists: createdb contract_review
```

### AI Features Not Working
```
Check:
- ANTHROPIC_API_KEY set in .env
- API key is valid
- AI_CLAUSE_EXTRACTION_ENABLED=True
```

### Tests Failing
```
Check:
- Test database exists: createdb contract_review_test
- Test database schema initialized
```

---

**Questions?** Check `IMPLEMENTATION_STATUS.md` for architecture details.
#   A I - C o n t r a c t - R e v i e w - S y s t e m  
 