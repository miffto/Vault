---
title: UTUC フォローアップ
category: フォローアップ
disease: UTUC
tags: [UTUC, 腎盂尿管がん, フォローアップ]
---

# UTUC（腎盂尿管がん）フォローアップ

腎尿管全摘（RNU）や腎温存治療後の  
**膀胱内再発・局所再発・遠隔転移**を早期に拾い上げるための実務ガイド。

---

## 1️⃣ なぜUTUCはフォローが重要か
- **膀胱内再発率が高い**（30–50%）
- 腎床・リンパ節・遠隔再発も少なくない

---

## 2️⃣ RNU後のフォロー（High-risk想定）

### 画像
- 胸腹部CT
  - 3–6か月ごと × 2年
  - 6–12か月ごと × 3–5年

### 膀胱評価
- 膀胱鏡：3か月 → 6か月 → 年1回
- 尿細胞診 併用

---

## 3️⃣ KSS後（腎温存）のフォロー
- 尿管鏡
- CT排泄相
- 尿細胞診  
→ **より頻回・厳密**

---

## 4️⃣ 術後補助療法中
- 化学療法 or 免疫療法中は
  - 画像（8–12週）
  - CBC, 腎機能, 肝機能

---

## 5️⃣ 再発時の対応
- 膀胱内再発 → TUR-Bt ± 膀注
- 局所再発 → salvage手術 / RT
- 遠隔転移 → 化学療法 / 免疫療法

🔗 [[UTUC_転移治療]]

---

## 6️⃣ 症例（自動抽出）

```dataview
TABLE name, main_disease, last(file.link) AS "最新診療"
FROM "05_症例・診療記録/Patients"
WHERE contains(main_disease, "UTUC") OR contains(main_disease, "腎盂") OR contains(main_disease, "尿管")
SORT name
```

---

## 🔗 関連ノート
- [[腎盂尿管がん（UTUC）]]
- [[MOC_腎盂尿管がん]]
- [[UTUC_リスク分類]]
- [[UTUC_病理（WHO_ISUP）]]
- [[腎尿管全摘除術（RNU）]]
- [[UTUC_周術期化学療法]]

---

## 📚 参考
- EAU UTUC Guidelines
- NCCN Urothelial Carcinoma
