---
type: longitudinal_summary
facility_code: KT
facility_name: 北野病院
patient_id: 99999999
patient_name: テスト太郎
created_at: 2025-12-23T13:00:00+09:00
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
FROM "泌尿器科ノート/05_症例・診療記録/Patients/KT99999999_テスト太郎/visits"
SORT visit_date desc
```