---
type: patient_summary
facility_code: HY
facility_name: 兵庫医科大学
patient_id: '99999999'
patient_name: テス敏子
created: '2026-01-19T07:23:46.867Z'
tags:
  - patient
---
# 患者サマリ

## 手書きサマリ

- 

## 受診一覧（Dataview）

```dataview
TABLE visit_date, visit_type, chief
FROM "HY99999999_テス敏子/visits"
SORT visit_date desc
```
