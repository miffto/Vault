---
type: patient_summary
facility_code: KT
facility_name: 北野病院
patient_id: '99999997'
patient_name: 佐々木小次郎
created: '2026-01-18T08:26:28.912Z'
tags:
  - patient
---
# 患者サマリ

## 手書きサマリ

- 

## 受診一覧（Dataview）

```dataview
TABLE visit_date, visit_type, chief
FROM "泌尿器科ノート/05_症例・診療記録/Patients/KT99999997_佐々木小次郎/visits"
SORT visit_date desc
```
