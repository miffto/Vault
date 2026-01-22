---
type: longitudinal_summary
facility_code: KT
facility_name: 北野病院
patient_id: 00000001
patient_name: 田中次郎
created_at: 2026-01-01T15:36:17.616Z
---

# 🧾 診療録サマリ

## 疾患概要
-

## 経過要点
-

## 問題点
-

## 直近方針
-

---

## 受診一覧（Dataview）

```dataview
TABLE visit_date, visit_type, chief
FROM "泌尿器科ノート/05_症例・診療記録/Patients/KT00000001_田中次郎/visits"
SORT visit_date desc
```