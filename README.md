# Recruitment ATS Pro

Technical case study for a multilingual recruitment intelligence workflow built and delivered for Odoo 18.

> The production source, customer configuration, candidate records, CVs, embeddings, and deployment details are private. This repository documents the system through sanitized evidence only.

![Recruitment ATS Pro candidate workspace](assets/ats-candidate-workspace.png)

## The problem

Recruiters need to process CVs in different document formats and languages, compare candidates consistently, preserve the evidence behind a score, and continue working inside the recruitment system they already use. A disconnected model or notebook does not solve that operational problem.

## What I built

- PDF, DOCX, multi-file, and ZIP ingestion with persistent batch progress.
- OCR-assisted document ingestion for CVs that do not contain reliable embedded text.
- Structured extraction of contact details and searchable candidate information.
- Local multilingual semantic matching between candidates and job requirements.
- Candidate-to-job and job-to-candidate ranking with inspectable CV evidence.
- Comparison, shortlisting, notes, exports, and recruiter-controlled decisions.
- Native hand-off into Odoo Recruitment without replacing its standard workflow.
- Background extraction, indexing, and scoring with operational monitoring.
- English and French interface support.

## Technical implementation

| Layer | Implementation | Why it matters |
|---|---|---|
| Document ingestion | PDF/DOCX parsing, OCR fallback, ZIP and batch handling | Converts inconsistent files into a reliable processing flow |
| Text preparation | Cleaning, normalization, section-aware extraction | Keeps matching inputs consistent and searchable |
| Representation | Local multilingual SentenceTransformers embeddings | Supports French and English matching without sending CVs to an external AI API |
| Retrieval | Normalized vectors and FAISS similarity search | Makes semantic retrieval fast across candidate and job collections |
| Decision support | Semantic similarity, structured requirements, scoring rules, and evidence | Gives recruiters a useful ranking without automating the hiring decision |
| Workflow execution | OCA `queue_job`, bounded recovery, progress and failure states | Moves expensive processing out of interactive requests |
| Business integration | Odoo 18 models, views, roles, stages, and `hr.applicant` hand-off | Places the result inside the operational recruitment workflow |
| Analytics | Pipeline, stage-conversion, workload, and action views; Power BI reporting | Turns recruitment activity into measurable operational indicators |
| Privacy | Local model execution and customer-controlled storage | Keeps CV text, vectors, scores, and decisions within the customer's environment |

## Architecture

```mermaid
flowchart LR
    A["PDF, DOCX or ZIP"] --> B["Parsing and OCR fallback"]
    B --> C["Clean structured candidate profile"]
    C --> D["Multilingual embeddings"]
    E["Job requirements"] --> D
    D --> F["FAISS retrieval and scoring"]
    F --> G["Evidence-backed recruiter review"]
    G --> H["Odoo Recruitment workflow"]
    H --> I["Operational and Power BI reporting"]
```

## My contribution

I designed and implemented the data workflow, multilingual matching approach, Odoo integration, asynchronous processing, access roles, recruiter-facing decision views, monitoring, and recruitment analytics. I also translated the technical system into a workflow that HR teams and managers could use without leaving Odoo.

## Product evidence

| Workspace | Candidate evidence | Operational monitoring |
|---|---|---|
| ![Dashboard](assets/ats-dashboard.png) | ![Candidate comparison](assets/ats-comparison.png) | ![Scoring monitor](assets/ats-monitoring.png) |

## Demonstration

[Watch the complete product walkthrough on YouTube](https://www.youtube.com/watch?v=9ACN7SMj7pY)

## Responsible use

The matching score is decision support. Recruiters retain control, inspect original evidence, compare candidates, record notes, and make the final selection. This case study does not contain production data or source code.

## Repository scope

This public repository is portfolio evidence, not a distributable Odoo addon. All rights to the underlying production implementation are reserved.
