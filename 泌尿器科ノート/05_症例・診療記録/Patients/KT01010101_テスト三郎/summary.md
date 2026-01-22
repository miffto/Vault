---
type: patient_summary
facility_code: KT
facility_name: 北野病院
patient_id: '01010101'
patient_name: テスト 三郎
created: '2026-01-15T13:37:25.114Z'
tags:
  - patient
---
# 患者サマリ

## 手書きサマリ

- 

## 受診一覧（Dataview）

```dataview
TABLE visit_date, visit_type, chief
FROM "泌尿器科ノート/05_症例・診療記録/Patients/KT01010101_テスト三郎/visits"
SORT visit_date desc
```
