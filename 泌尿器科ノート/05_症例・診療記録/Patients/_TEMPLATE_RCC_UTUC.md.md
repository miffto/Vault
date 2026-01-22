---
type: patient
name: 
id: 
sex: 
age: 
main_disease: 腎腫瘍（RCC vs UTUC）
suspected: [RCC, UTUC]
created: 
tags: [RCC, UTUC]
---

# {{name}}

## 🧾 基本情報
- 年齢：
- 性別：
- 主訴：
- 発見契機：

---

## 🧠 鑑別
- RCC：
- UTUC：
- 根拠：

🔗 [[腎腫瘍鑑別（RCC vs UTUC）]]

---

## 🩺 画像
- CT所見：
- 排泄相：
- MRI：
- 腫瘍栓（有無/レベル）：

🔗 [[CT_MRI（腎癌）]] / [[CT_MRI（UTUC）]]

---

## 🧪 尿・病理
- 尿細胞診：
- URS生検：
- 腎生検：

🔗 [[UTUC_病理（WHO_ISUP）]] / [[腎細胞癌_病理（WHO_ISUP）]]

---

## 🗂 リスク
- IMDC（RCC）：
- UTUCリスク：

🔗 [[腎細胞癌_IMDCリスク分類]] / [[UTUC_リスク分類]]

---

## 💊 治療戦略
- 方針：
- 一次治療：
- 代替案：

🔗 [[進行腎細胞癌_治療アルゴリズム]] / [[UTUC_転移治療]]

---

## 🔪 手術
- 予定：
- 実施日：
- 術式：

🔗 [[腎摘除術]] / [[腎尿管全摘除術（RNU）]]

---

## 📅 フォロー
- 計画：
- 直近評価：

🔗 [[腎細胞癌フォローアップ]] / [[UTUCフォローアップ]]

---

## 📝 経過ログ
```dataview
TABLE date, summary
FROM "05_症例・診療記録/DailyLogs"
WHERE patient = this.file.name
SORT date desc
```

---

