# 🏥 Automated Prescription Audit System

An advanced healthcare-focused DBMS project that automatically audits medical prescriptions using rule-based clinical validation. The system detects unsafe dosages, drug interactions, contraindications, missing patient details, and non-compliance with clinical guidelines while generating compliance scores and improvement suggestions in real time.

---

# 🚀 Live Demo

🔗 https://frontend-zxra8c5w4ip3f6k5gvjasp.streamlit.app/

---

# ✨ Features

## 🩺 Prescription Validation

- Validates prescriptions against clinical guidelines
- Detects incomplete or missing patient information
- Verifies dosage limits and treatment rules
- Identifies invalid or unsafe prescriptions

---

## ⚠️ Drug Safety Checks

- Detects drug-drug interactions
- Identifies contraindications
- Flags unsafe medication combinations
- Performs safety-focused validation

---

## 📊 Compliance Scoring

- Calculates weighted compliance scores
- Categorizes prescriptions into:
  - Pass
  - Warning
  - Fail
- Generates audit summaries and recommendations

---

## 🧠 Rule-Based Audit Engine

- Completeness checks
- Legibility validation
- Appropriateness analysis
- Safety verification
- Guideline-based validation

---

## 📈 Analytics & Reporting

- Doctor performance tracking
- Violation analysis
- Audit summaries
- Compliance trends
- Quality metrics dashboard

---

# 🎨 System Highlights

- Modular backend architecture
- Real-time prescription auditing
- REST API-based communication
- MongoDB aggregation pipelines
- Trigger-based improvement generation
- Optimized indexing for fast queries
- Role-based access control

---

# 🛠️ Tech Stack

- Python
- Flask
- MongoDB
- Streamlit
- JWT Authentication
- MongoDB Aggregation Pipelines

---

# ⚙️ System Workflow

1. Doctor submits prescription
2. Prescription stored in MongoDB
3. Audit engine validates prescription
4. Clinical rules are applied
5. Violations are detected
6. Compliance score is calculated
7. Suggestions are generated
8. Results are displayed to doctor

---

# 🧪 Example Scenario

## Input

```text
Paracetamol 1000mg, 4 times daily
```

## Issue Detected

```text
Exceeds maximum safe dosage limit
```

## System Output

- High severity violation detected
- Compliance score reduced
- Suggestion generated to reduce dosage

---

# 📊 Compliance Scoring System

| Parameter | Weight |
|---|---|
| Completeness | 25% |
| Legibility | 15% |
| Appropriateness | 30% |
| Safety | 30% |

---

## Status Classification

| Score | Status |
|---|---|
| ≥ 70 | Pass |
| 40–70 | Warning |
| < 40 | Fail |

---

# 🗂️ Database Collections

- users
- prescriptions
- audits
- violations
- improvements
- clinical_guidelines
- quality_metrics

---

# 📡 API Modules

- Authentication APIs
- Prescription APIs
- Audit APIs
- Violation APIs
- Improvement APIs
- Reports APIs
- Clinical Guideline APIs
- Quality Metrics APIs

---

# 📂 Project Structure

```text
backend/
│
├── app.py
├── auth.py
├── prescriptions.py
├── audits.py
├── violations.py
├── improvements.py
├── quality_metrics.py
├── reports.py
├── guidelines.py
├── audit_engine.py
├── db.py
├── schemas.py
├── seed.py
├── utils.py
└── requirements.txt
```

---

# ⚡ Advanced DBMS Concepts Used

- ER Modeling
- Normalization (3NF)
- Aggregation Pipelines
- Schema Validation
- Indexing
- Query Optimization
- Triggers
- Stored Procedures
- Views
- Foreign Key Relationships
- Constraint Handling

---

# 📈 Performance Optimizations

Implemented indexes for:
- doctor_id
- prescription_id
- audit_date
- category
- severity
- period-based analytics

This improves filtering, aggregation, and dashboard performance.

---

# 🔮 Future Improvements

- OCR support for handwritten prescriptions
- AI-powered recommendation system
- Multi-hospital integration
- Real-time notifications
- Advanced analytics dashboard
- EHR integration

---

# 📚 What We Learned

- Designing scalable DBMS architectures
- MongoDB schema modeling
- REST API development using Flask
- Aggregation pipelines and analytics
- Query optimization and indexing
- Trigger-based automation
- Healthcare-focused rule validation systems
- Role-based authentication and authorization

---

# 👨‍💻 Authors

- Kartik Lolla
- Linga Aravind
- Meghana Merla
