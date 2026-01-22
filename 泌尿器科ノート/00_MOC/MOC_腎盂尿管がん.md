---
title: MOC_腎盂尿管がん
category: MOC
disease: UTUC
tags: [MOC, UTUC, 腎盂尿管がん]
---

# 🧭 MOC：腎盂尿管がん（UTUC）

UTUCの **診断・リスク分類・治療・フォロー・症例** を一元管理する司令塔。

---

## 🧠 疾患本体
- [[腎盂尿管がん（UTUC）]]

---

## 🧬 病理・悪性度
- [[UTUC_病理（WHO_ISUP）]]

---

## 🩺 診断・検査
- [[CT_MRI（UTUC）]]
- [[尿細胞診]]
- [[尿管鏡検査]]

---

## 🗂 リスク分類
- [[UTUC_リスク分類]]

---

## 🔪 局所治療
- [[腎尿管全摘除術（RNU）]]
- 腎温存手術（KSS）

---

## 💊 全身療法
- [[UTUC_周術期化学療法]]
- [[UTUC_転移治療]]

---

## 📅 フォローアップ
- [[UTUCフォローアップ]]

---

## 👥 症例（自動抽出）

```dataview
TABLE name, main_disease, last(file.link) AS "最新診療"
FROM "05_症例・診療記録/Patients"
WHERE contains(main_disease, "UTUC") OR contains(main_disease, "腎盂") OR contains(main_disease, "尿管")
SORT name
```

---

## 📚 ガイドライン
- EAU UTUC
- NCCN Urothelial Cancer
- JUA 上部尿路癌
