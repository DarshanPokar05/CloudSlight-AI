# CloudSight AI — API Reference

> **Base URL**: `http://localhost:3001/api/v1`  
> **Swagger UI**: `http://localhost:3001/api-docs`  
> **Content-Type**: `application/json` (responses) | `multipart/form-data` (upload)

---

## Table of Contents

| # | Endpoint | Method | Description |
|---|----------|--------|-------------|
| 1 | [`/upload`](#1-upload-datasets) | `POST` | Upload infrastructure CSV datasets |
| 2 | [`/dashboard`](#2-dashboard) | `GET` | Executive dashboard metrics |
| 3 | [`/recommendations`](#3-recommendations) | `GET` | Optimization recommendations |
| 4 | [`/resources`](#4-resources) | `GET` | Resource inventory explorer |
| 5 | [`/forecast`](#5-forecast) | `GET` | Prophet-based cost forecast |
| 6 | [`/score`](#6-finops-score) | `GET` | FinOps Cloud Efficiency Score |
| 7 | [`/report`](#7-executive-report) | `GET` | Download executive PDF report |
| 8 | [`/health`](#8-health-check) | `GET` | Server health check |

---

## Authentication

No authentication is required for the MVP. All endpoints are publicly accessible.

---

## 1. Upload Datasets

Upload 5 CSV files containing AWS infrastructure data. This triggers the full analytics pipeline (EC2, S3, EBS, RDS engines → Savings Engine → Score Engine → Prophet Engine).

```
POST /api/v1/upload
Content-Type: multipart/form-data
```

### Request Body (multipart/form-data)

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `ec2` | `file` | ✅ | EC2 instances CSV |
| `s3` | `file` | ✅ | S3 buckets CSV |
| `ebs` | `file` | ✅ | EBS volumes CSV |
| `rds` | `file` | ✅ | RDS databases CSV |
| `monthlyCost` | `file` | ✅ | Historical monthly costs CSV |

### File Constraints

- **Max size**: 10 MB per file
- **MIME types**: `text/csv`, `application/csv`, `text/plain`, `application/vnd.ms-excel`, `application/octet-stream`

### CSV Schemas

#### ec2.csv

| Column | Type | Required | Example |
|--------|------|----------|---------|
| `instance_id` | string | ✅ | `i-0a1b2c3d4e5f60001` |
| `instance_name` | string | ✅ | `web-prod-01` |
| `instance_type` | string | ✅ | `m5.2xlarge` |
| `region` | string | ✅ | `us-east-1` |
| `cpu_avg` | number | ✅ | `12.3` |
| `memory_avg` | number | ✅ | `18.7` |
| `hours_running` | integer | ✅ | `720` |
| `monthly_cost` | number | ✅ | `284.16` |
| `environment` | string | ❌ | `production` |

#### s3.csv

| Column | Type | Required | Example |
|--------|------|----------|---------|
| `bucket_name` | string | ✅ | `prod-user-uploads` |
| `region` | string | ✅ | `us-east-1` |
| `size_tb` | number | ✅ | `4.2` |
| `object_count` | integer | ✅ | `2850000` |
| `last_access_days` | integer | ✅ | `2` |
| `storage_class` | string | ✅ | `STANDARD` |
| `monthly_cost` | number | ✅ | `96.60` |

#### ebs.csv

| Column | Type | Required | Example |
|--------|------|----------|---------|
| `volume_id` | string | ✅ | `vol-0a1b2c3d4e5f0001` |
| `attached` | boolean | ✅ | `true` |
| `instance_id` | string | ❌ | `i-0a1b2c3d4e5f60001` |
| `size_gb` | integer | ✅ | `500` |
| `utilization_percentage` | number | ✅ | `22.4` |
| `last_access_days` | integer | ✅ | `0` |
| `monthly_cost` | number | ✅ | `40.00` |

#### rds.csv

| Column | Type | Required | Example |
|--------|------|----------|---------|
| `db_id` | string | ✅ | `db-prod-primary` |
| `instance_class` | string | ✅ | `db.r5.4xlarge` |
| `engine` | string | ✅ | `PostgreSQL` |
| `cpu_avg` | number | ✅ | `28.4` |
| `memory_avg` | number | ✅ | `35.2` |
| `connections_avg` | integer | ✅ | `185` |
| `monthly_cost` | number | ✅ | `2920.32` |

#### monthly_cost.csv (Prophet format)

| Column | Type | Required | Example |
|--------|------|----------|---------|
| `ds` | date (YYYY-MM-DD) | ✅ | `2026-01-01` |
| `y` | number | ✅ | `20850` |

> **Note**: Minimum 2 data points required. Recommended: 12+ months for reliable Prophet forecasting.

### Response — `200 OK`

```json
{
  "uploadId": "upload_1719945600000",
  "status": "completed",
  "resourcesDetected": 63
}
```

### Response — `400 Bad Request`

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Upload validation failed",
    "details": {
      "errors": [
        "Missing required files: ebs, rds",
        "s3: Invalid file type 'image/png'. Expected CSV."
      ]
    }
  }
}
```

### cURL Example

```bash
curl -X POST http://localhost:3001/api/v1/upload \
  -F "ec2=@demo-data/before/ec2.csv" \
  -F "s3=@demo-data/before/s3.csv" \
  -F "ebs=@demo-data/before/ebs.csv" \
  -F "rds=@demo-data/before/rds.csv" \
  -F "monthlyCost=@demo-data/before/monthly_cost.csv"
```

### JavaScript (fetch)

```javascript
const formData = new FormData();
formData.append('ec2', ec2File);
formData.append('s3', s3File);
formData.append('ebs', ebsFile);
formData.append('rds', rdsFile);
formData.append('monthlyCost', costFile);

const response = await fetch('/api/v1/upload', {
  method: 'POST',
  body: formData,
});
```

> **Processing Time**: The pipeline takes ~30–40 seconds (Prophet forecasting is the bottleneck). The response is returned after full completion.

---

## 2. Dashboard

Returns executive-level summary metrics for the overview page.

```
GET /api/v1/dashboard
```

### Response — `200 OK`

```json
{
  "monthlySpend": 27539.46,
  "potentialSavings": 9825.43,
  "savingsPercentage": 35.68,
  "finOpsScore": 30,
  "forecastedSpend": 26457.26
}
```

### TypeScript Interface

```typescript
interface DashboardResponse {
  monthlySpend: number;       // Current total monthly spend ($)
  potentialSavings: number;   // Monthly savings if all recommendations are implemented ($)
  savingsPercentage: number;  // Savings as % of current spend
  finOpsScore: number;        // 0–100 health score
  forecastedSpend: number;    // Prophet's next month prediction ($)
}
```

---

## 3. Recommendations

Returns optimization recommendations generated by EC2, S3, EBS, and RDS engines.

```
GET /api/v1/recommendations
GET /api/v1/recommendations?category=EC2
GET /api/v1/recommendations?risk=HIGH
GET /api/v1/recommendations?category=S3&risk=LOW
```

### Query Parameters

| Param | Type | Values | Default |
|-------|------|--------|---------|
| `category` | string | `EC2`, `S3`, `EBS`, `RDS` | All |
| `risk` | string | `LOW`, `MEDIUM`, `HIGH` | All |
| `impact` | string | `LOW`, `MEDIUM`, `HIGH` | All |

### Response — `200 OK`

```json
[
  {
    "id": "EC2-RS-001",
    "resourceId": "i-0a1b2c3d4e5f60001",
    "resourceType": "EC2",
    "title": "Rightsize web-prod-01 from m5.2xlarge to m5.large",
    "reason": "Average CPU utilization is 12.3% and memory is 18.7%, well below the 40% threshold. This instance is significantly over-provisioned.",
    "risk": "LOW",
    "confidence": 0.9,
    "monthlySavings": 213.12,
    "annualSavings": 2557.44,
    "implementationSteps": [
      "Schedule a maintenance window during low-traffic hours.",
      "Stop the instance and change instance type to m5.large.",
      "Start the instance and verify application health.",
      "Monitor performance metrics for 48 hours."
    ],
    "executiveExplanation": "web-prod-01 is running at 12% CPU and 19% memory on a m5.2xlarge...",
    "category": "QUICK_WIN",
    "ruleId": "EC2-001"
  }
]
```

### TypeScript Interface

```typescript
interface Recommendation {
  id: string;                    // Unique ID (e.g., "EC2-RS-001")
  resourceId: string;            // AWS resource ID
  resourceType: string;          // "EC2" | "S3" | "EBS" | "RDS"
  title: string;                 // Human-readable action title
  reason: string;                // Detailed justification
  risk: 'LOW' | 'MEDIUM' | 'HIGH';
  confidence: number;            // 0.0–1.0
  monthlySavings: number;        // Estimated monthly savings ($)
  annualSavings: number;         // Estimated annual savings ($)
  implementationSteps: string[]; // Ordered steps to execute
  executiveExplanation?: string; // C-suite friendly summary
  category?: string;             // "QUICK_WIN" | "HIGH_IMPACT" | "STRATEGIC"
  ruleId?: string;               // Engine rule ID (e.g., "EC2-001")
}
```

### Rule IDs Reference

| Rule | Service | Description |
|------|---------|-------------|
| `EC2-001` | EC2 | Right-sizing (CPU/memory < 40%) |
| `EC2-002` | EC2 | Reserved Instance eligible (700+ hours) |
| `EC2-003` | EC2 | Idle instance termination (CPU < 5%, memory < 10%) |
| `S3-001` | S3 | Intelligent Tiering (30–89 days since access) |
| `S3-002` | S3 | Glacier migration (90–364 days since access) |
| `S3-003` | S3 | Deep Archive migration (365+ days since access) |
| `EBS-001` | EBS | Orphaned volume deletion (unattached 30+ days) |
| `EBS-002` | EBS | Volume right-sizing (utilization < 50%) |
| `RDS-001` | RDS | Instance right-sizing (CPU/memory < 40%) |
| `RDS-002` | RDS | Connection-based analysis |

---

## 4. Resources

Returns paginated infrastructure resource inventory with filtering.

```
GET /api/v1/resources
GET /api/v1/resources?type=EC2
GET /api/v1/resources?type=S3&page=2&pageSize=10
```

### Query Parameters

| Param | Type | Values | Default |
|-------|------|--------|---------|
| `type` | string | `EC2`, `S3`, `EBS`, `RDS` | All |
| `page` | integer | 1+ | `1` |
| `pageSize` | integer | 1–100 | `20` |

### Response — `200 OK`

```json
{
  "total": 63,
  "page": 1,
  "pageSize": 20,
  "items": [
    {
      "id": "i-0a1b2c3d4e5f60001",
      "type": "EC2",
      "name": "web-prod-01",
      "utilization": 12.3,
      "monthlyCost": 284.16,
      "status": "running",
      "region": "us-east-1",
      "details": {
        "instance_type": "m5.2xlarge",
        "cpu_avg": 12.3,
        "memory_avg": 18.7,
        "hours_running": 720,
        "environment": "production"
      }
    },
    {
      "id": "prod-user-uploads",
      "type": "S3",
      "name": "prod-user-uploads",
      "utilization": 100,
      "monthlyCost": 96.6,
      "status": "active",
      "region": "us-east-1",
      "details": {
        "size_tb": 4.2,
        "object_count": 2850000,
        "storage_class": "STANDARD",
        "last_access_days": 2
      }
    }
  ]
}
```

### TypeScript Interface

```typescript
interface Resource {
  id: string;
  type: string;            // "EC2" | "S3" | "EBS" | "RDS"
  name?: string;
  utilization: number;     // 0–100 (%)
  monthlyCost: number;
  status: string;          // "running" | "active" | "attached" | "detached"
  region?: string;
  details?: Record<string, unknown>;
}

interface ResourceCollection {
  total: number;
  page: number;
  pageSize: number;
  items: Resource[];
}
```

---

## 5. Forecast

Returns Meta Prophet-powered cost forecasting with confidence intervals, seasonality detection, and executive summary.

```
GET /api/v1/forecast
```

> **Important**: Meta Prophet is the **only** approved forecasting engine. No linear regression or manual extrapolation.

### Response — `200 OK`

```json
{
  "model": "Prophet",
  "nextMonth": 26457.26,
  "threeMonthForecast": [26457.26, 18659.33, 20539.39],
  "growthRate": 10.75,
  "confidenceInterval": {
    "lower": 25378.13,
    "upper": 27417.83
  },
  "seasonalityDetected": true,
  "executiveSummary": "Cloud spending is projected to reach $26,457 next month, reflecting significant growth of 10.8%. The three-month forecast averages $21,885/month (range: $25,378–$27,418). Seasonal patterns have been detected in historical spending, suggesting cyclical cost variations that should be factored into budgeting. The overall trend is upward, indicating growing infrastructure needs. Consider proactive optimization to manage cost trajectory."
}
```

### TypeScript Interface

```typescript
interface ForecastResponse {
  model: string;              // Always "Prophet"
  nextMonth: number;          // Next month predicted spend ($)
  threeMonthForecast: number[]; // [month1, month2, month3] predictions ($)
  growthRate: number;         // Growth rate (%)
  confidenceInterval: {
    lower: number;            // 95% CI lower bound ($)
    upper: number;            // 95% CI upper bound ($)
  };
  seasonalityDetected: boolean;
  executiveSummary: string;   // AI-generated executive narrative
}
```

---

## 6. FinOps Score

Returns the FinOps Cloud Efficiency Score (0–100) with category breakdown, penalties, rewards, and actionable recommendations.

```
GET /api/v1/score
```

### Response — `200 OK`

```json
{
  "score": 30,
  "category": "Critical",
  "breakdown": {
    "compute": 90,
    "storage": 60,
    "reservedCapacity": 80
  },
  "penalties": [
    {
      "condition": "Idle EC2 Instances",
      "points": -10,
      "details": "9 instance(s) with CPU < 5% and memory < 10%"
    },
    {
      "condition": "Orphaned EBS Volumes",
      "points": -10,
      "details": "4 unattached volume(s) inactive > 30 days"
    },
    {
      "condition": "Missing Lifecycle Policies",
      "points": -15,
      "details": "6 bucket(s) with cold data in STANDARD class"
    },
    {
      "condition": "No Savings Plans",
      "points": -20,
      "details": "19 instance(s) running 700+ hrs without commitments"
    },
    {
      "condition": "Cold Data in Standard Storage",
      "points": -15,
      "details": "3 bucket(s) with warming data still in STANDARD"
    }
  ],
  "rewards": [],
  "recommendations": [
    "Terminate or rightsize 9 idle EC2 instance(s) to improve efficiency.",
    "Delete 4 orphaned EBS volume(s) to reduce storage waste.",
    "Add lifecycle policies to 6 S3 bucket(s) with inactive data.",
    "Purchase Savings Plans for 19 long-running instance(s).",
    "Enable Intelligent Tiering on 3 bucket(s) with cooling access patterns."
  ]
}
```

### Score Categories

| Score Range | Category | Color |
|-------------|----------|-------|
| 90–100 | Excellent | 🟢 Green |
| 70–89 | Healthy | 🔵 Blue |
| 50–69 | Needs Improvement | 🟡 Yellow |
| 30–49 | At Risk | 🟠 Orange |
| 0–29 | Critical | 🔴 Red |

### TypeScript Interface

```typescript
interface ScoreResponse {
  score: number;            // 0–100
  category: string;         // "Excellent" | "Healthy" | "Needs Improvement" | "At Risk" | "Critical"
  breakdown: {
    compute: number;        // Sub-score for compute optimization
    storage: number;        // Sub-score for storage optimization
    reservedCapacity: number; // Sub-score for commitment coverage
  };
  penalties: Array<{
    condition: string;
    points: number;         // Negative number
    details: string;
  }>;
  rewards: Array<{
    condition: string;
    points: number;         // Positive number
    details: string;
  }>;
  recommendations: string[];
}
```

---

## 7. Executive Report

Downloads a comprehensive executive PDF report containing all analytics results.

```
GET /api/v1/report
```

### Response — `200 OK`

```
Content-Type: application/pdf
Content-Disposition: attachment; filename="cloudsight-report-2026-07-03.pdf"
```

Returns a binary PDF file. Handle as a blob in the frontend:

```typescript
const response = await fetch('/api/v1/report');
const blob = await response.blob();
const url = URL.createObjectURL(blob);
const a = document.createElement('a');
a.href = url;
a.download = 'CloudSight-AI-Report.pdf';
a.click();
URL.revokeObjectURL(url);
```

> **Processing Time**: PDF generation takes ~5–10 seconds on first request.

---

## 8. Health Check

Server health check endpoint (not under `/api/v1`).

```
GET /health
```

### Response — `200 OK`

```json
{
  "status": "healthy",
  "timestamp": "2026-07-03T05:30:00.000Z",
  "uptime": 3600
}
```

---

## Error Handling

All errors follow a consistent format:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable description",
    "details": {}
  }
}
```

### Error Codes

| HTTP Status | Code | Description |
|-------------|------|-------------|
| `400` | `VALIDATION_ERROR` | Invalid request parameters or missing files |
| `404` | `NOT_FOUND` | No analytics data available (upload first) |
| `500` | `INTERNAL_ERROR` | Server error during processing |

### No Data State

If no data has been uploaded yet, GET endpoints return `404`:

```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "No analytics data available. Upload datasets first."
  }
}
```

---

## CORS Configuration

The backend allows cross-origin requests from the frontend dev server:

| Header | Value |
|--------|-------|
| `Access-Control-Allow-Origin` | `http://localhost:5173` |
| `Access-Control-Allow-Methods` | `GET, POST, OPTIONS` |
| `Access-Control-Allow-Headers` | `Content-Type` |

---

## Rate Limits

No rate limiting in the MVP. The backend is designed for single-user demo use.

---

## Architecture Notes

| Property | Value |
|----------|-------|
| Forecasting engine | **Meta Prophet** (only) |
| Linear regression | **Prohibited** |
| API versioning | `/api/v1` prefix |
| Pipeline runtime | ~30–40 seconds |
| Max file size | 10 MB per CSV |
| Recommendation engine | Explainable FinOps rules |
