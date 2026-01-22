---
title: MOC_腎細胞癌
category: MOC
disease: 腎細胞癌
tags: [MOC, 腎細胞癌, RCC]
---

# 🧭 MOC：腎細胞癌（RCC）

腎細胞癌の **病理・診断・リスク分類・局所治療・全身療法・症例** を  
この1ページから統合的に辿る司令塔。

---

## 🧠 疾患本体
- [[腎細胞癌]]

---

## 🧬 病理・組織型（治療選択の基盤）
- [[泌尿器科ノート/01_疾患/腎細胞癌_病理（WHO_ISUP）]]

> ccRCC / pRCC / chromophobe / sarcomatoid  
> → IOの効きやすさ・TKI選択に影響

---

## 🩺 診断・検査
- [[CT_MRI（腎癌）]]
- 生検・摘出標本

---

## 🗂 リスク分類
- [[腎細胞癌_IMDCリスク分類]]

---

## 🔪 局所治療
- [[腎摘除術]]
- IVC腫瘍栓手術

---

## 💊 全身療法

### 🔹 免疫療法（中核）
- [免疫チェックポイント阻害薬（腎癌)](泌尿器科ノート/03_治療/免疫チェックポイント阻害薬（腎癌）.md)

### 🔹 レジメン
- [[IO_TKIレジメン]]
- [[進行腎細胞癌_治療アルゴリズム]]

### 🔹 薬剤特性
- [[腎細胞癌_薬剤プロファイル（IO_TKI）]]

---

## 🔁 二次治療
- TKIスイッチ
- IO後TKI

---

## 📅 フォローアップ
- [[腎細胞癌フォローアップ]]

---

## 👥 症例（自動抽出）

```dataview
TABLE name, main_disease, last(file.link) AS "最新診療"
FROM "05_症例・診療記録/Patients"
WHERE contains(main_disease, "腎")
SORT name
```

---

## 📊 研究・集計
- IMDC別生存
- 組織型別IO奏効
- 腫瘍栓症例

---

## 📚 ガイドライン
- EAU RCC
- NCCN Kidney Cancer
- JUA 腎癌
