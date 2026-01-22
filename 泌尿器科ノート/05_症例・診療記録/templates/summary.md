---
type: longitudinal_summary
facility_code: KT
facility_name: 北野病院
patient_id: 123456
patient_name: 山田 太郎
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

## 📌 最新受診
```dataview
TABLE WITHOUT ID
  visit_date AS "日付",
  visit_time AS "時刻",
  visit_type AS "区分",
  chief AS "要点",
  link(file.link, file.name) AS "ノート"
FROM this.file.folder + "/visits"
WHERE type = "visit"
SORT date(visit_date + " " + default(visit_time, "00:00")) DESC
LIMIT 1

🗓 直近10件

TABLE WITHOUT ID
  date(visit_date + " " + default(visit_time, "00:00")) AS "日時",
  visit_type AS "区分",
  chief AS "要点",
  link(file.link, file.name) AS "ノート"
FROM this.file.folder + "/visits"
WHERE type = "visit"
SORT date(visit_date + " " + default(visit_time, "00:00")) DESC
LIMIT 10