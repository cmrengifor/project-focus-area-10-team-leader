# Project Focus Area 10 — Team Leader KPI Dashboard

**Role:** Senior Team Leader — AP/AR & Financial Technology  
**Dataset:** Simulated | 80 records | 10 team members | 8-week sprint cycle  
**Tools:** Excel (dashboard) | CSV (data) | Markdown (documentation)

---

## Purpose

This project tracks weekly KPIs for a 10-member team working across specialized financial technology focus areas. As a senior team leader, the goal is to:

- Monitor individual and team performance at a glance
- Identify members who need coaching vs. those ready for stretch assignments
- Drive continuous improvement through data-backed decisions
- Document patterns that inform next-quarter planning

---

## Repository Structure

```
project-focus-area-10-team-leader/
├── README.md                          ← This file
├── data/
│   ├── team_kpi_data.csv              ← 80-row weekly KPI dataset
│   └── focus_areas_reference.csv      ← 10 focus areas with leadership context
├── docs/
│   ├── kpi_definitions.md             ← KPI formulas, targets, and status logic
│   └── improvement_analysis.md        ← Team analysis and action plans
└── dashboard/
    └── team_kpi_dashboard.xlsx        ← Excel dashboard with charts and slicers
```

---

## Dataset: `team_kpi_data.csv`

| Column | Type | Description |
|---|---|---|
| `record_id` | Integer | Unique row identifier |
| `period` | String | Sprint week (Week-01 to Week-08) |
| `team_member` | String | Team member name |
| `focus_area` | String | Assigned AP/AR technology focus |
| `tasks_assigned` | Integer | Tasks assigned that week |
| `tasks_completed` | Integer | Tasks completed that week |
| `completion_rate_pct` | Float | % of tasks completed |
| `quality_score` | Float | Peer + lead quality review (0–100) |
| `on_time_deliveries` | Integer | Tasks delivered by deadline |
| `on_time_rate_pct` | Float | % of completed tasks on time |
| `hours_logged` | Integer | Hours worked that week |
| `efficiency_index` | Float | Tasks completed per 10 hours |
| `blockers_count` | Integer | Impediments reported that week |
| `status` | String | On Track / At Risk / Behind |

**80 rows** — 10 members × 8 weeks. Compact and ready for reuse.

---

## Team (10 Members)

| Team Member | Focus Area |
|---|---|
| Alice Chen | ERP Integration |
| Bob Martinez | Financial Data Warehouse |
| Carlos Lopez | Invoice Automation |
| Diana Park | Cash Flow Forecasting |
| Ethan Brooks | Power BI Dashboard |
| Fiona Walsh | API Integration |
| George Kim | Compliance Automation |
| Hannah Reyes | Data Governance Framework |
| Ivan Torres | Machine Learning Collections |
| Julia Nguyen | Open Source Contribution |

---

## KPI Targets

| KPI | Target | Team Avg (Q3) |
|---|---|---|
| Completion Rate | ≥ 85% | 83.0% |
| Quality Score | ≥ 80 | 83.4 ✅ |
| On-Time Rate | ≥ 85% | 81.7% |
| Efficiency Index | ≥ 2.0 | 2.25 ✅ |

---

## Dashboard: `team_kpi_dashboard.xlsx`

The Excel dashboard contains:

- **4 KPI Summary Cards** — Team averages at a glance
- **Bar Chart** — Avg Completion Rate by Team Member (ranked)
- **Column Chart** — Avg Quality Score by Focus Area
- **Line Chart** — Weekly Efficiency Index trend (Week-01 to Week-08)
- **Donut Chart** — Status distribution (On Track / At Risk / Behind)
- **Slicers** — Filter by Period and Status
- **Data Table** — Full weekly detail for all 10 members

---

## Key Insights

1. **Top Performers** — Diana Park (95.5%) and Alice Chen (93.2%) set the benchmark
2. **Coaching Active** — Ivan Torres improving week-over-week; Ethan Brooks needs structured support
3. **On-Time Gap** — Julia Nguyen and George Kim complete tasks but miss deadlines — process fix needed
4. **Quality Exceeds Target** — 83.4 avg quality score already above the 80-point floor

Full analysis and action plans in [`docs/improvement_analysis.md`](docs/improvement_analysis.md).

---

## How to Use

1. Open `dashboard/team_kpi_dashboard.xlsx` in Excel
2. Use the **Period** slicer to view a specific week
3. Use the **Status** slicer to filter On Track / At Risk / Behind
4. Review `docs/improvement_analysis.md` for coaching action plans
5. Raw data in `data/team_kpi_data.csv` for custom analysis

---

## Related Projects

Part of the **AP/AR Dashboard Suite** (10 financial dashboards for corporate implementation).
