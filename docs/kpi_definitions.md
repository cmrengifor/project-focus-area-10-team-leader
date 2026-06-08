# KPI Definitions — Team Leader Dashboard

## Overview

This document defines every metric tracked in `data/team_kpi_data.csv` and explains how each is calculated and interpreted.

---

## KPI Reference Table

| KPI | Column | Formula | Target | Unit |
|---|---|---|---|---|
| Completion Rate | `completion_rate_pct` | `tasks_completed / tasks_assigned × 100` | ≥ 85% | % |
| Quality Score | `quality_score` | Peer + lead review (0–100 scale) | ≥ 80 | Points |
| On-Time Rate | `on_time_rate_pct` | `on_time_deliveries / tasks_completed × 100` | ≥ 85% | % |
| Efficiency Index | `efficiency_index` | `tasks_completed / hours_logged × 10` | ≥ 2.0 | Index |
| Blockers Reported | `blockers_count` | Count of impediments logged per week | ≤ 1 | Count |

---

## Status Logic

| Status | Condition |
|---|---|
| **On Track** | `completion_rate_pct ≥ 85%` |
| **At Risk** | `70% ≤ completion_rate_pct < 85%` |
| **Behind** | `completion_rate_pct < 70%` |

---

## KPI Descriptions

### Completion Rate (%)
Measures the percentage of assigned tasks a team member completes in a given week. The primary indicator of individual productivity. A rate below 70% triggers a coaching conversation.

### Quality Score (0–100)
A composite score from peer review and team lead evaluation. Covers code quality, documentation, and meeting acceptance criteria. High quality at low completion often signals perfectionism — a coaching opportunity.

### On-Time Rate (%)
Percentage of completed tasks delivered by their agreed deadline. Low on-time rate with high completion rate suggests estimation or prioritization issues.

### Efficiency Index
Tasks completed per 10 hours logged. Normalizes productivity against time invested. An index above 2.5 is considered high performance. Below 1.5 signals possible scope creep or blockers.

### Blockers Count
Number of impediments formally reported by a team member per week. Some blockers are expected and healthy (visibility). Consistently 3+ blockers from one person signals systemic issues.

---

## Measurement Periods

Data covers **8 weekly sprints** (Week-01 through Week-08), representing one full quarter of team activity.

| Period | Interpretation |
|---|---|
| Week-01 to Week-02 | Baseline / ramp-up |
| Week-03 to Week-05 | Mid-quarter performance |
| Week-06 to Week-08 | End-quarter sprint |
