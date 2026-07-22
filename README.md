# Bank Complaint Triage & Routing API

A FastAPI backend that ingests customer complaints, auto-classifies them into RBI Integrated Ombudsman Scheme categories, routes them to the correct department, assigns a priority, and tracks SLA turnaround — the kind of workflow every Indian bank/NBFC grievance cell needs.

Built entirely with free/open tools — no paid API keys required.

## Problem it solves

Banks receive complaints across branch, call center, net banking, and mobile app channels. RBI mandates a resolution turnaround (typically 30 days, tighter internally for fraud). Manually reading and routing each complaint to the right department is slow and error-prone at volume. This API automates classification + routing + SLA tracking so the grievance cell can focus on resolution, not triage.

## Architecture

```
Customer complaint (text)
        │
        ▼
POST /complaints  ──►  TF-IDF + Logistic Regression classifier
        │                 (app/ml.py)
        │
        ├─► category (6 RBI-style buckets)
        ├─► routed_department
        ├─► priority (HIGH/MEDIUM/LOW — fraud & low-confidence auto-escalate)
        └─► sla_due_date (per-category RBI turnaround norm)
        │
        ▼
   SQLite (SQLAlchemy ORM)
        │
        ▼
GET /complaints, /complaints/{id}, /stats  ◄── grievance cell dashboard reads
```

**Categories:** ATM/Debit Card, Credit Card, Loans, Mobile/Internet Banking, Account Services, Fraud/Unauthorized Transaction.

## Tech stack

| Layer | Tool | Why |
|---|---|---|
| API | FastAPI | async, auto validation, auto docs |
| ML | scikit-learn (TF-IDF + Logistic Regression) | free, local, explainable — no external API cost or latency |
| DB | SQLite + SQLAlchemy | zero-config, free, swappable for Postgres later |
| Testing | pytest + FastAPI TestClient | |

## Setup

```bash
git clone <your-repo-url>
cd bank-complaint-triage-api
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt

# generate synthetic training data + train the classifier
python data/generate_data.py
python train_model.py

# run the API
uvicorn app.main:app --reload
```

Open `http://127.0.0.1:8000/docs` for interactive Swagger docs.

## Example requests

**Create a complaint**
```bash
curl -X POST http://127.0.0.1:8000/complaints \
  -H "Content-Type: application/json" \
  -d '{
    "customer_id": "CUST1001",
    "channel": "Mobile App",
    "complaint_text": "Someone used my UPI ID to transfer Rs 15000 without my consent"
  }'
```

Response:
```json
{
  "id": 1,
  "category": "FRAUD_UNAUTHORIZED_TXN",
  "confidence": 0.7322,
  "routed_department": "Fraud Risk Management",
  "priority": "HIGH",
  "sla_due_date": "2026-07-25T04:51:49",
  "status": "OPEN"
}
```

**Check aggregate stats**
```bash
curl http://127.0.0.1:8000/stats
```

**Filter open, high-priority complaints**
```bash
curl "http://127.0.0.1:8000/complaints?status=OPEN&priority=HIGH"
```

## Testing

```bash
pytest tests/ -v
```

## Data note

Training data is **synthetically generated** (`data/generate_data.py`) using templates modeled on real RBI complaint categories — this avoids any privacy/licensing issue while keeping the schema and category taxonomy realistic. In production this would be swapped for a real labeled complaint dataset (e.g., anonymized SCORES portal data).

## Possible extensions

- Swap SQLite → PostgreSQL for production
- Replace TF-IDF+LogReg with a fine-tuned transformer (DistilBERT) for better generalization on real-world complaint phrasing
- Add JWT auth (`Depends`) for department-level access control
- Add a `/complaints/{id}/escalate` endpoint + email/Slack webhook on SLA breach
- Streamlit/React dashboard on top of `/stats`
- Containerize + deploy free on Render/Railway/Fly.io

## License

MIT
