# CloudSight AI — Architecture Documentation & Solution Design

**Version:** 1.0  
**Date:** July 2026  
**Status:** Implemented & Verified  
**AI Tool Used:** Antigravity (Google DeepMind) — Assisted with code generation, architecture implementation, testing, and documentation.

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement](#2-problem-statement)
3. [Solution Overview](#3-solution-overview)
4. [System Architecture](#4-system-architecture)
5. [Technology Stack](#5-technology-stack)
6. [Data Flow Architecture](#6-data-flow-architecture)
7. [Analytics Pipeline](#7-analytics-pipeline)
8. [Frontend Architecture](#8-frontend-architecture)
9. [Backend Architecture](#9-backend-architecture)
10. [API Design](#10-api-design)
11. [Recommendation Engine](#11-recommendation-engine)
12. [Forecasting Engine](#12-forecasting-engine)
13. [FinOps Scoring Model](#13-finops-scoring-model)
14. [Security Architecture](#14-security-architecture)
15. [Deployment Architecture](#15-deployment-architecture)
16. [Project Structure](#16-project-structure)
17. [Design Decisions & Tradeoffs](#17-design-decisions--tradeoffs)
18. [Future Roadmap](#18-future-roadmap)
19. [AI Tool Acknowledgment](#19-ai-tool-acknowledgment)

---

## 1. Executive Summary

CloudSight AI is a cloud cost intelligence platform that transforms raw AWS infrastructure data into actionable, explainable FinOps recommendations. The system analyzes EC2 instances, S3 buckets, EBS volumes, and RDS databases through specialized analytics engines, generates a FinOps health score, produces Prophet-powered cost forecasts, and delivers executive PDF reports.

**Key Metrics (Demo Dataset — Before Optimization):**

| Metric | Value |
|--------|-------|
| Resources Analyzed | 63 |
| Recommendations Generated | 65 |
| Monthly Savings Identified | $9,825 |
| Annual Savings Potential | $117,905 |
| FinOps Score | 30/100 (Critical) |
| Prophet Forecast Accuracy | 95% CI |

---

## 2. Problem Statement

Organizations running AWS workloads face:

- **Uncontrolled cloud growth** — Spend increases 20–30% YoY without visibility.
- **Resource waste** — 40–60% of cloud resources are idle or oversized.
- **No forecasting** — Budget planning relies on guesswork.
- **Scattered tooling** — AWS Cost Explorer, CloudWatch, and billing dashboards are disconnected.
- **Non-actionable insights** — Existing tools show data but don't explain what to do.

CloudSight AI addresses these by providing an **explainable, all-in-one FinOps intelligence layer**.

---

## 3. Solution Overview

```mermaid
graph LR
    A["AWS CSV Data<br/>(EC2, S3, EBS, RDS, Costs)"] --> B["Upload & Validation"]
    B --> C["Analytics Pipeline<br/>(Python)"]
    C --> D["7 Specialized Engines"]
    D --> E["Results JSON"]
    E --> F["REST API<br/>(Node.js/Express)"]
    F --> G["Executive Dashboard<br/>(React)"]
    G --> H["Actionable Insights<br/>+ PDF Reports"]
```

**Core Philosophy:**

| Principle | Priority |
|-----------|----------|
| Explainability | > Complexity |
| Business Value | > Technical Novelty |
| Actionable Recommendations | > Raw Metrics |
| Human Approval | > Automation |

---

## 4. System Architecture

### High-Level Architecture Diagram

```mermaid
graph TB
    subgraph "Presentation Tier"
        UI["React + TypeScript<br/>TailwindCSS + ShadCN UI<br/>Recharts + Framer Motion"]
    end

    subgraph "API Tier"
        API["Node.js + Express<br/>OpenAPI 3.0<br/>Zod Validation<br/>Winston Logging"]
        SWAGGER["Swagger UI<br/>/api-docs"]
    end

    subgraph "Analytics Tier"
        PIPELINE["Python Pipeline<br/>Orchestrator"]
        EC2["EC2 Engine"]
        S3E["S3 Engine"]
        EBS["EBS Engine"]
        RDS["RDS Engine"]
        SAV["Savings Engine"]
        SCORE["Score Engine"]
        PROPHET["Prophet Engine<br/>(Meta Prophet)"]
    end

    subgraph "Data Tier"
        CSV["CSV Uploads<br/>(5 files)"]
        JSON["results.json<br/>(Cached)"]
        PDF["PDF Reports<br/>(PDFKit)"]
    end

    UI -->|"HTTP REST"| API
    API --> SWAGGER
    API -->|"child_process<br/>spawn"| PIPELINE
    PIPELINE --> EC2
    PIPELINE --> S3E
    PIPELINE --> EBS
    PIPELINE --> RDS
    EC2 --> SAV
    S3E --> SAV
    EBS --> SAV
    RDS --> SAV
    SAV --> SCORE
    PIPELINE --> PROPHET
    SCORE --> JSON
    PROPHET --> JSON
    CSV --> PIPELINE
    API -->|"Read"| JSON
    API -->|"Generate"| PDF
```

### Component Interaction Model

```mermaid
sequenceDiagram
    actor User
    participant Frontend as React Frontend
    participant Backend as Express Backend
    participant Pipeline as Python Pipeline
    participant Prophet as Prophet Engine

    User->>Frontend: Upload 5 CSV files
    Frontend->>Backend: POST /api/v1/upload (multipart)
    Backend->>Backend: Validate files (Zod + Multer)
    Backend->>Pipeline: spawn('python', ['-m', 'analytics.main'])
    
    Note over Pipeline: Phase 1: Load & Parse CSVs
    Note over Pipeline: Phase 2: Validate schemas
    
    Pipeline->>Pipeline: EC2 Engine → 34 recommendations
    Pipeline->>Pipeline: S3 Engine → 9 recommendations
    Pipeline->>Pipeline: EBS Engine → 15 recommendations
    Pipeline->>Pipeline: RDS Engine → 7 recommendations
    Pipeline->>Pipeline: Savings Engine → aggregate $9,825/mo
    Pipeline->>Pipeline: Score Engine → 30/100 (Critical)
    Pipeline->>Prophet: Monthly cost history (12 points)
    Prophet-->>Pipeline: Forecast + CI + Seasonality
    
    Pipeline-->>Backend: results.json (65.7 KB)
    Backend-->>Frontend: { uploadId, status, resourcesDetected: 63 }
    
    User->>Frontend: Navigate to Dashboard
    Frontend->>Backend: GET /api/v1/dashboard
    Backend-->>Frontend: DashboardResponse JSON
    Frontend-->>User: Render executive insights

    User->>Frontend: Download Report
    Frontend->>Backend: GET /api/v1/report
    Backend->>Backend: Generate PDF (PDFKit)
    Backend-->>Frontend: application/pdf blob
    Frontend-->>User: Download PDF file
```

---

## 5. Technology Stack

### Stack Diagram

```mermaid
graph TB
    subgraph "Frontend Stack"
        REACT["React 19"]
        TS1["TypeScript 5.x"]
        VITE["Vite 8"]
        TW["TailwindCSS v4"]
        SHADCN["ShadCN UI"]
        RC["Recharts"]
        FM["Framer Motion"]
        TQ["TanStack Query"]
        RR["React Router"]
    end

    subgraph "Backend Stack"
        NODE["Node.js 22+"]
        EXPRESS["Express"]
        TS2["TypeScript 5.x"]
        ZOD["Zod"]
        MULTER["Multer"]
        WINSTON["Winston"]
        PDFKIT["PDFKit"]
        OPENAPI["swagger-ui-express"]
    end

    subgraph "Analytics Stack"
        PY["Python 3.11+"]
        PANDAS["Pandas"]
        NUMPY["NumPy"]
        PYDANTIC["Pydantic"]
        PROPHET_LIB["Meta Prophet"]
    end

    subgraph "Data Layer"
        CSV_DATA["CSV Files"]
        JSON_DATA["JSON Cache"]
        PDF_DATA["PDF Reports"]
    end

    REACT --> TS1
    REACT --> TQ
    NODE --> EXPRESS
    PY --> PANDAS
    PANDAS --> PROPHET_LIB
```

### Technology Decision Matrix

| Decision | Chosen | Alternative Considered | Rationale |
|----------|--------|----------------------|-----------|
| **Frontend framework** | React + Vite | Next.js | SPA sufficient for MVP; no SSR needed |
| **UI library** | TailwindCSS + ShadCN | Material UI | Premium design aesthetic; smaller bundle |
| **Charts** | Recharts | Chart.js, D3 | React-native; composable; dark-theme support |
| **State management** | TanStack Query | Redux, Zustand | Server-state focused; auto-caching |
| **Backend runtime** | Node.js + Express | FastAPI, NestJS | Lightweight; quick OpenAPI integration |
| **Validation** | Zod | Joi, class-validator | TypeScript-first; schema inference |
| **Analytics language** | Python | Node.js | Prophet requires Python; Pandas ecosystem |
| **Forecasting** | Meta Prophet | Linear Regression | Trend decomposition; seasonality; confidence intervals |
| **Data persistence** | JSON file cache | PostgreSQL, SQLite | MVP simplicity; zero infrastructure |
| **PDF generation** | PDFKit | Puppeteer, wkhtmltopdf | No headless browser dependency |

---

## 6. Data Flow Architecture

### Upload & Processing Flow

```mermaid
flowchart TD
    A["User uploads 5 CSVs<br/>via drag-and-drop"] --> B{"File Validation<br/>(Multer + Zod)"}
    B -->|"Valid"| C["Save to analytics/data/"]
    B -->|"Invalid"| B_ERR["400 Error<br/>Missing files / Wrong format"]
    C --> D["Spawn Python Pipeline"]
    
    D --> E["Phase 1: Load CSVs<br/>(Pandas read_csv)"]
    E --> F["Phase 2: Schema Validation<br/>(Pydantic models)"]
    F --> G["Phase 3: Engine Execution"]
    
    G --> G1["EC2 Engine<br/>Right-sizing + RI + Idle"]
    G --> G2["S3 Engine<br/>Tiering + Glacier + Archive"]
    G --> G3["EBS Engine<br/>Orphan + Oversized"]
    G --> G4["RDS Engine<br/>Right-sizing + Connections"]
    
    G1 --> H["Phase 4: Savings Engine<br/>Aggregate savings + ROI"]
    G2 --> H
    G3 --> H
    G4 --> H
    
    H --> I["Phase 5: Score Engine<br/>FinOps health 0-100"]
    I --> J["Phase 6: Prophet Engine<br/>Forecast + CI + Seasonality"]
    J --> K["Phase 7: Write results.json"]
    
    K --> L["Backend reads cached JSON"]
    L --> M["Serve via REST endpoints"]
    
    style B_ERR fill:#ef4444,color:#fff
    style K fill:#22c55e,color:#fff
```

### Data Model Flow

```mermaid
erDiagram
    EC2_CSV ||--o{ EC2_RESOURCE : "parsed into"
    S3_CSV ||--o{ S3_RESOURCE : "parsed into"
    EBS_CSV ||--o{ EBS_RESOURCE : "parsed into"
    RDS_CSV ||--o{ RDS_RESOURCE : "parsed into"
    COST_CSV ||--o{ PROPHET_INPUT : "transformed to"

    EC2_RESOURCE ||--o{ RECOMMENDATION : "generates"
    S3_RESOURCE ||--o{ RECOMMENDATION : "generates"
    EBS_RESOURCE ||--o{ RECOMMENDATION : "generates"
    RDS_RESOURCE ||--o{ RECOMMENDATION : "generates"

    RECOMMENDATION }|--|| SAVINGS : "aggregated by"
    EC2_RESOURCE }|--|| SCORE : "scored by"
    S3_RESOURCE }|--|| SCORE : "scored by"
    EBS_RESOURCE }|--|| SCORE : "scored by"
    PROPHET_INPUT }|--|| FORECAST : "forecasted by"

    SAVINGS ||--|| RESULTS_JSON : "written to"
    SCORE ||--|| RESULTS_JSON : "written to"
    FORECAST ||--|| RESULTS_JSON : "written to"
    RECOMMENDATION ||--|| RESULTS_JSON : "written to"

    EC2_RESOURCE {
        string instance_id PK
        string instance_type
        float cpu_avg
        float memory_avg
        int hours_running
        float monthly_cost
    }

    RECOMMENDATION {
        string id PK
        string resource_id FK
        string title
        string risk
        float confidence
        float annual_savings
    }
```

---

## 7. Analytics Pipeline

### Pipeline Execution Order

```mermaid
graph LR
    L["Load CSVs"] --> V["Validate Schemas"]
    V --> EC2["EC2 Engine"]
    V --> S3["S3 Engine"]
    V --> EBS["EBS Engine"]
    V --> RDS["RDS Engine"]
    EC2 --> SAV["Savings Engine"]
    S3 --> SAV
    EBS --> SAV
    RDS --> SAV
    SAV --> SC["Score Engine"]
    V --> PR["Prophet Engine"]
    SC --> OUT["results.json"]
    PR --> OUT
```

### Engine Specifications

| Engine | Input | Output | Rules Applied |
|--------|-------|--------|---------------|
| **EC2 Engine** | EC2 instances | Right-sizing, RI eligibility, idle detection | EC2-001, EC2-002, EC2-003 |
| **S3 Engine** | S3 buckets | Tiering, Glacier, Deep Archive recommendations | S3-001, S3-002, S3-003 |
| **EBS Engine** | EBS volumes | Orphan deletion, volume right-sizing | EBS-001, EBS-002 |
| **RDS Engine** | RDS databases | Instance right-sizing, connection analysis | RDS-001, RDS-002 |
| **Savings Engine** | All recommendations | Monthly/annual totals, ROI, category breakdown | Aggregation |
| **Score Engine** | All resources + recs | FinOps health score (0–100), penalties/rewards | 5 penalty rules, 2 reward rules |
| **Prophet Engine** | Monthly cost CSV | Next month, 3-month, CI, seasonality, narrative | Meta Prophet |

### Engine Independence

Each engine operates independently — if one engine fails, the pipeline continues with graceful degradation. This follows the **SRS REL-001/REL-002** reliability requirements.

---

## 8. Frontend Architecture

### Component Architecture

```mermaid
graph TB
    subgraph "App Shell"
        APP["App.tsx<br/>Router + QueryProvider"]
        SHELL["AppShell.tsx<br/>Sidebar + Main Content"]
        SIDEBAR["Sidebar.tsx<br/>Navigation"]
    end

    subgraph "Pages"
        LANDING["LandingPage<br/>File Upload (DropZone)"]
        DASH["DashboardPage<br/>Executive Overview"]
        RECS["RecommendationsPage<br/>Filterable Cards"]
        RES["ResourcesPage<br/>Paginated Table"]
        FORE["ForecastPage<br/>Prophet Charts"]
        REP["ReportsPage<br/>PDF Download"]
    end

    subgraph "Dashboard Components"
        SUMMARY["SummaryCards<br/>4 KPI tiles"]
        SPEND["SpendTrendChart<br/>Area chart"]
        SAVINGS_CH["SavingsChart<br/>Bar chart"]
        FINOPS["FinOpsScoreCard<br/>Gauge + penalties"]
        RECS_PREV["RecommendationsPreview<br/>Top 5 list"]
    end

    subgraph "Shared Components"
        EMPTY["EmptyState"]
        ERROR["ErrorState"]
        LOADING["LoadingState"]
        HEADER["PageHeader"]
    end

    subgraph "Services Layer"
        API_SVC["api.ts<br/>fetch wrappers"]
        HOOKS["useAnalytics.ts<br/>TanStack Query hooks"]
    end

    APP --> SHELL
    SHELL --> SIDEBAR
    SHELL --> LANDING
    SHELL --> DASH
    SHELL --> RECS
    SHELL --> RES
    SHELL --> FORE
    SHELL --> REP

    DASH --> SUMMARY
    DASH --> SPEND
    DASH --> SAVINGS_CH
    DASH --> FINOPS
    DASH --> RECS_PREV

    LANDING --> API_SVC
    DASH --> HOOKS
    RECS --> HOOKS
    RES --> HOOKS
    FORE --> HOOKS
    REP --> HOOKS
    HOOKS --> API_SVC
```

### State Management Strategy

| Concern | Solution | Config |
|---------|----------|--------|
| Server state | TanStack Query | `staleTime: Infinity` (data is static after upload) |
| UI state | React `useState` | Filters, pagination, tab selection |
| Navigation | React Router v7 | 6 routes + landing |
| Form state | Controlled components | File upload via FormData |

### Design System

- **Typography**: Inter (Google Fonts) — 300/400/500/600/700 weights
- **Color palette**: Zinc-based dark theme (zinc-950 bg, zinc-100 text)
- **Accent colors**: Blue-600 (primary), Emerald-400 (savings), Amber-400 (warnings), Red-400 (errors)
- **Animations**: All transitions ≤ 300ms (Framer Motion spring with bounce: 0.15)
- **Minimum resolution**: 1280px (desktop-first)

---

## 9. Backend Architecture

### Service Architecture

```mermaid
graph TB
    subgraph "HTTP Layer"
        MW1["CORS Middleware"]
        MW2["JSON Parser"]
        MW3["Request Logger"]
        MW4["Error Handler"]
    end

    subgraph "Route Layer"
        R1["POST /upload"]
        R2["GET /dashboard"]
        R3["GET /recommendations"]
        R4["GET /resources"]
        R5["GET /forecast"]
        R6["GET /score"]
        R7["GET /report"]
    end

    subgraph "Controller Layer"
        C1["upload.controller"]
        C2["dashboard.controller"]
        C3["recommendation.controller"]
        C4["resource.controller"]
        C5["forecast.controller"]
        C6["score.controller"]
        C7["report.controller"]
    end

    subgraph "Service Layer"
        S1["upload.service<br/>File processing + Pipeline"]
        S2["dashboard.service"]
        S3["recommendation.service<br/>Filtering + sorting"]
        S4["resource.service<br/>Pagination + type filter"]
        S5["analytics.service<br/>JSON cache reader"]
        S6["report.service<br/>PDFKit generation"]
    end

    subgraph "Data Layer"
        D1["analytics/data/results.json"]
        D2["analytics/data/*.csv"]
        D3["Generated PDF buffer"]
    end

    R1 --> C1 --> S1
    R2 --> C2 --> S2 --> S5
    R3 --> C3 --> S3 --> S5
    R4 --> C4 --> S4 --> S5
    R5 --> C5 --> S5
    R6 --> C6 --> S5
    R7 --> C7 --> S6 --> S5

    S5 --> D1
    S1 --> D2
    S6 --> D3
```

---

## 10. API Design

### Endpoint Map

```mermaid
graph LR
    subgraph "CloudSight AI REST API"
        direction TB
        POST_UPLOAD["POST /api/v1/upload<br/>multipart/form-data"]
        GET_DASH["GET /api/v1/dashboard<br/>application/json"]
        GET_RECS["GET /api/v1/recommendations<br/>?category=&risk=&impact="]
        GET_RES["GET /api/v1/resources<br/>?type=&page=&pageSize="]
        GET_FORE["GET /api/v1/forecast<br/>application/json"]
        GET_SCORE["GET /api/v1/score<br/>application/json"]
        GET_REPORT["GET /api/v1/report<br/>application/pdf"]
        GET_HEALTH["GET /health<br/>application/json"]
    end
```

For detailed request/response schemas, see [API.md](API.md).

---

## 11. Recommendation Engine

### Rule Engine Architecture

```mermaid
flowchart TD
    INPUT["Resource Data"] --> L1["Layer 1: Detection<br/>Threshold-based rules"]
    L1 --> L2["Layer 2: Risk Assessment<br/>LOW / MEDIUM / HIGH / BLOCKED"]
    L2 -->|"BLOCKED"| SKIP["Skip — Resource is healthy"]
    L2 -->|"LOW/MED/HIGH"| L3["Layer 3: Savings Estimation<br/>Monthly + Annual + ROI"]
    L3 --> L4["Layer 4: Explanation<br/>Executive-friendly narrative"]
    L4 --> OUT["Recommendation Object"]

    style SKIP fill:#22c55e,color:#fff
    style OUT fill:#3b82f6,color:#fff
```

### Rule Catalog

| Rule ID | Service | Trigger Condition | Risk | Confidence |
|---------|---------|-------------------|------|------------|
| EC2-001 | EC2 | CPU < 40% AND Memory < 40% | LOW | 0.90 |
| EC2-002 | EC2 | Hours running > 700/month | LOW | 0.85 |
| EC2-003 | EC2 | CPU < 5% AND Memory < 10% | MEDIUM | 0.80 |
| S3-001 | S3 | Last access 30–89 days | LOW | 0.90 |
| S3-002 | S3 | Last access 90–364 days | LOW | 0.85 |
| S3-003 | S3 | Last access ≥ 365 days | LOW | 0.80 |
| EBS-001 | EBS | Unattached + inactive > 30 days | MEDIUM | 0.85 |
| EBS-002 | EBS | Utilization < 50% | MEDIUM | 0.75 |
| RDS-001 | RDS | CPU < 40% AND Memory < 40% | LOW | 0.80 |
| RDS-002 | RDS | Low connection count | MEDIUM | 0.75 |

### Recommendation Categories

```mermaid
pie title Recommendation Distribution (Before Dataset)
    "QUICK_WIN" : 26
    "STRATEGIC" : 25
    "HIGH_IMPACT" : 14
```

---

## 12. Forecasting Engine

### Prophet Integration Architecture

```mermaid
flowchart LR
    A["monthly_cost.csv<br/>(ds, y columns)"] --> B["Pandas DataFrame"]
    B --> C["Prophet Model<br/>Fitting"]
    C --> D["make_future_dataframe<br/>(3 months)"]
    D --> E["predict()"]
    E --> F["Extract:<br/>• yhat (forecast)<br/>• yhat_lower (95% CI)<br/>• yhat_upper (95% CI)"]
    F --> G["Post-processing:<br/>• Growth rate<br/>• Trend direction<br/>• Seasonality flag<br/>• Executive narrative"]
    G --> H["ForecastResult"]
```

### Why Prophet (Not Linear Regression)

| Feature | Meta Prophet | Linear Regression |
|---------|-------------|-------------------|
| Trend decomposition | ✅ Automatic | ❌ Manual |
| Seasonality detection | ✅ Built-in (yearly, weekly) | ❌ Not supported |
| Confidence intervals | ✅ 95% CI | ❌ Requires manual bootstrapping |
| Missing data handling | ✅ Robust | ❌ Breaks model |
| Business interpretability | ✅ Decomposed components | ❌ Single coefficient |
| Executive narratives | ✅ Generated from components | ❌ Not possible |

> **Architectural Decision**: Linear regression is **explicitly prohibited** per project requirements. Meta Prophet is the **only** approved forecasting engine.

---

## 13. FinOps Scoring Model

### Score Calculation

```mermaid
flowchart TD
    BASE["Base Score: 100"] --> P1["Penalty: Idle EC2<br/>-10 pts per violation"]
    BASE --> P2["Penalty: Orphaned EBS<br/>-10 pts per violation"]
    BASE --> P3["Penalty: Missing Lifecycle<br/>-15 pts per violation"]
    BASE --> P4["Penalty: No Savings Plans<br/>-20 pts per violation"]
    BASE --> P5["Penalty: Cold Data in Standard<br/>-15 pts per violation"]
    
    P1 --> TOTAL["Final Score<br/>(clamped 0–100)"]
    P2 --> TOTAL
    P3 --> TOTAL
    P4 --> TOTAL
    P5 --> TOTAL
    
    TOTAL --> CAT{"Category"}
    CAT -->|"90–100"| EX["🟢 Excellent"]
    CAT -->|"70–89"| HE["🔵 Healthy"]
    CAT -->|"50–69"| NI["🟡 Needs Improvement"]
    CAT -->|"30–49"| AR["🟠 At Risk"]
    CAT -->|"0–29"| CR["🔴 Critical"]
```

---

## 14. Security Architecture

### Security Controls

```mermaid
graph TB
    subgraph "Input Validation"
        V1["File type validation<br/>(CSV MIME types only)"]
        V2["File size limits<br/>(10 MB max per file)"]
        V3["Schema validation<br/>(Zod + Pydantic)"]
        V4["Query param sanitization<br/>(Zod enum validation)"]
    end

    subgraph "Processing Security"
        S1["No arbitrary code execution<br/>from CSV data"]
        S2["Sandboxed Python process<br/>(child_process.spawn)"]
        S3["No eval() / exec() on inputs"]
    end

    subgraph "Transport Security"
        T1["CORS restricted<br/>(localhost:5173 only)"]
        T2["No sensitive data in URLs"]
        T3["Structured error responses<br/>(no stack traces in prod)"]
    end
```

| Control | Implementation |
|---------|---------------|
| File validation | Multer MIME filter + Zod schemas |
| Size limits | 10 MB per file |
| Input sanitization | Pydantic models reject malformed data |
| CORS | Restricted to `http://localhost:5173` |
| Error handling | Centralized middleware; no stack trace leaks |
| Code injection | No `eval()` or `exec()` on user inputs |

---

## 15. Deployment Architecture

### MVP Deployment (Current)

```mermaid
graph LR
    subgraph "Developer Machine"
        BROWSER["Browser<br/>localhost:5173"] --> VITE["Vite Dev Server<br/>:5173"]
        VITE --> EXPRESS["Express Server<br/>:3001"]
        EXPRESS --> PYTHON["Python Pipeline<br/>(child_process)"]
        PYTHON --> DISK["Local Filesystem<br/>analytics/data/"]
    end
```

### Future Production Architecture

```mermaid
graph TB
    subgraph "CDN"
        CF["CloudFront"]
    end

    subgraph "Frontend"
        S3_HOST["S3 Static Hosting<br/>React Build"]
    end

    subgraph "API"
        ALB["Application Load Balancer"]
        ECS["ECS Fargate<br/>Express API<br/>(Auto-scaling)"]
    end

    subgraph "Workers"
        SQS["SQS Queue"]
        LAMBDA["Lambda Workers<br/>Analytics Pipeline"]
    end

    subgraph "Data"
        RDS_DB["RDS PostgreSQL"]
        S3_DATA["S3 Data Lake"]
        ELASTICACHE["ElastiCache<br/>Redis"]
    end

    subgraph "AWS Integration"
        CE["Cost Explorer API"]
        CW["CloudWatch"]
        ORG["AWS Organizations"]
    end

    CF --> S3_HOST
    S3_HOST --> ALB
    ALB --> ECS
    ECS --> SQS
    SQS --> LAMBDA
    LAMBDA --> RDS_DB
    LAMBDA --> S3_DATA
    ECS --> ELASTICACHE
    LAMBDA --> CE
    LAMBDA --> CW
    LAMBDA --> ORG
```

---

## 16. Project Structure

```text
CloudSagaAI/
│
├── docs/                          # Project documentation
│   ├── API.md                     # API reference (this project)
│   ├── API-Specification.yaml     # OpenAPI 3.0 contract
│   ├── PRD.md                     # Product requirements
│   ├── SRS.md                     # Software requirements
│   ├── Technical-Architecture.md  # Original architecture spec
│   ├── Data-Dictionary.md         # Data schemas
│   ├── Recommendation-Rules.md    # Engine rule catalog
│   ├── Demo-Script.md             # Demo walkthrough
│   └── ...                        # Additional docs
│
├── analytics/                     # Python analytics tier
│   ├── main.py                    # Pipeline orchestrator
│   ├── engines/                   # 7 specialized engines
│   │   ├── ec2_engine.py
│   │   ├── s3_engine.py
│   │   ├── ebs_engine.py
│   │   ├── rds_engine.py
│   │   ├── savings_engine.py
│   │   ├── score_engine.py
│   │   └── prophet_engine.py
│   ├── models/                    # Pydantic data models
│   ├── services/                  # Report generation
│   ├── data/                      # CSV inputs + results.json
│   └── requirements.txt           # Python dependencies
│
├── backend/                       # Node.js API tier
│   ├── src/
│   │   ├── server.ts              # Entry point
│   │   ├── app.ts                 # Express setup + middleware
│   │   ├── routes/index.ts        # Route definitions
│   │   ├── controllers/           # Request handlers
│   │   ├── services/              # Business logic
│   │   ├── validators/            # Zod schemas
│   │   ├── middleware/            # CORS, error, logging
│   │   ├── types/index.ts         # Shared TypeScript DTOs
│   │   ├── config/                # Environment config
│   │   ├── utils/                 # Helpers
│   │   └── __tests__/             # API contract tests (87/87)
│   ├── package.json
│   └── tsconfig.json
│
├── frontend/                      # React presentation tier
│   ├── src/
│   │   ├── main.tsx               # Entry point
│   │   ├── App.tsx                # Router + providers
│   │   ├── index.css              # Global styles + TailwindCSS
│   │   ├── components/
│   │   │   ├── layout/            # AppShell, Sidebar, PageHeader
│   │   │   ├── dashboard/         # SummaryCards, Charts, ScoreCard
│   │   │   ├── recommendations/   # RecommendationCard
│   │   │   ├── landing/           # DropZone file uploader
│   │   │   └── shared/            # EmptyState, ErrorState, Loading
│   │   ├── pages/                 # 6 page components
│   │   ├── services/api.ts        # API client
│   │   ├── hooks/                 # TanStack Query hooks
│   │   ├── lib/utils.ts           # Formatting helpers
│   │   └── types/                 # Frontend type definitions
│   ├── index.html
│   ├── package.json
│   ├── vite.config.ts
│   └── tailwind.config.ts
│
├── shared/                        # Shared types across tiers
│   └── types.ts
│
├── demo-data/                     # Realistic demo datasets
│   ├── before/                    # Unoptimized infrastructure
│   ├── after/                     # Post-optimization
│   └── README.md
│
└── frontend-integration.md        # Frontend integration contract
```

---

## 17. Design Decisions & Tradeoffs

### ADR-001: JSON File Cache vs Database

**Decision**: Use a JSON file (`results.json`) as the data store instead of PostgreSQL or SQLite.

**Rationale**: The MVP operates in a single-user demo mode. A full database adds infrastructure complexity without benefit. The analytics pipeline writes a single JSON file; the backend reads it synchronously. This approach supports the 48-hour MVP timeline.

**Migration Path**: JSON → SQLite → PostgreSQL (when multi-user support is needed).

---

### ADR-002: Python Child Process vs Embedded Analytics

**Decision**: Run the Python analytics pipeline as a child process (`child_process.spawn`) instead of embedding it via a REST microservice or WASM.

**Rationale**: Prophet requires CPython with compiled C extensions (pystan). It cannot run in WASM or Node.js natively. A child process is the simplest integration that preserves engine independence.

**Tradeoff**: ~30–40s blocking upload time (acceptable for demo).

---

### ADR-003: TanStack Query with `staleTime: Infinity`

**Decision**: Set `staleTime: Infinity` on all data-fetching queries.

**Rationale**: Analytics data is static after upload — it doesn't change until a new upload occurs. Infinite stale time prevents unnecessary re-fetches and keeps the UI instant after initial load.

---

### ADR-004: Desktop-First Responsive Design

**Decision**: Optimize for 1280px+ screens with no mobile breakpoints in MVP.

**Rationale**: CloudSight AI targets FinOps engineers and executives reviewing dashboards on desktop workstations. Mobile optimization would add significant effort for a non-primary use case.

---

## 18. Future Roadmap

```mermaid
gantt
    title CloudSight AI Roadmap
    dateFormat  YYYY-Q
    
    section Phase 1 - MVP
    Analytics Engines       :done, p1a, 2026-Q3, 1w
    Backend API             :done, p1b, 2026-Q3, 1w
    Frontend Dashboard      :done, p1c, 2026-Q3, 1w
    
    section Phase 2 - Enhancement
    Live AWS Integration    :p2a, 2026-Q4, 8w
    Multi-tenant Auth       :p2b, 2026-Q4, 4w
    PostgreSQL Migration    :p2c, 2026-Q4, 3w
    
    section Phase 3 - Scale
    Azure + GCP Support     :p3a, 2027-Q1, 12w
    Background Workers      :p3b, 2027-Q1, 4w
    Real-time Monitoring    :p3c, 2027-Q2, 8w
```

---

## 19. AI Tool Acknowledgment

This project was developed with the assistance of **Antigravity AI** (Google DeepMind's Advanced Agentic Coding assistant). The AI tool was used for:

- **Code generation** — Frontend components, backend controllers, analytics engine scaffolding
- **Architecture implementation** — Translating approved design documents into working code
- **Testing** — API contract test generation and validation (87/87 tests passed)
- **Debugging** — Identifying and resolving infinite render loops, CSS import ordering, and pipeline integration issues
- **Documentation** — API reference, architecture diagrams, and demo data creation
- **UX Polish** — Accessibility improvements (ARIA labels, focus indicators, semantic HTML)

All architectural decisions, business logic, recommendation rules, and project requirements were **human-authored and approved** before AI-assisted implementation began. The AI tool served as an implementation accelerator, not a decision-maker.

---

*Document generated for CloudSight AI v1.0 — July 2026*
