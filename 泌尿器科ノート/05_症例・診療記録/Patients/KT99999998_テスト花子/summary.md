---
type: longitudinal_summary
facility_code: KT
facility_name: 北野病院
patient_id: 99999998
patient_name: テスト 花子
created_at: 2026-01-01T14:42:58.056Z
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
FROM "泌尿器科ノート/05_症例・診療記録/Patients/KT99999998_テスト花子/visits"
SORT visit_date desc
```