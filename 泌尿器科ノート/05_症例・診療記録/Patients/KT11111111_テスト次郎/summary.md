---
type: patient_summary
facility_code: KT
facility_name: 北野病院
patient_id: '11111111'
patient_name: テスト次郎
created: '2026-01-03T15:24:30.568Z'
tags:
  - patient
---
# 患者サマリ

## 手書きサマリ

- 

## 受診一覧（Dataview）

```dataview
TABLE visit_date, visit_type, chief
FROM "泌尿器科ノート/05_症例・診療記録/Patients/KT11111111_テスト次郎/visits"
SORT visit_date desc
```
