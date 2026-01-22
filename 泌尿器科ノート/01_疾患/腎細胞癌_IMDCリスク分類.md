---
title: 腎細胞癌 IMDCリスク分類
category: 疾患
disease: 腎細胞癌
tags: [腎細胞癌, IMDC, リスク分類]
---

# 腎細胞癌 IMDCリスク分類（International Metastatic RCC Database Consortium）

進行・転移性腎細胞癌における **予後予測および治療選択の基準**。

---

## 1️⃣ IMDCの6因子

| 因子 | カットオフ |
|------|------------|
| KPS < 80% | Performance status |
| 診断から全身治療まで <1年 | 原発診断日 → 治療開始 |
| Hb 低値 | 下限未満 |
| Ca 高値 | 補正Ca上限超 |
| 好中球高値 | 上限超 |
| 血小板高値 | 上限超 |

---

## 2️⃣ リスク群

| 因子数 | リスク | 予後 |
|-------|--------|------|
| 0 | Favorable | 良好 |
| 1–2 | Intermediate | 中間 |
| ≥3 | Poor | 不良 |

---

## 3️⃣ 治療選択への影響

| IMDC | 一次治療の考え方 |
|------|----------------|
| Favorable | IO+TKI または TKI |
| Intermediate | IO+TKI / IO+IO |
| Poor | **IO+TKI が第一選択** |

---

## 4️⃣ あなたの症例に当てはめる

例：
- KPS 70%  
- 診断→治療 <1年  
- Hb低値  

→ 3点 → **IMDC Poor**

➡ **Ipi+Nivoより IO+TKI が理論的に有利**

---

## 5️⃣ IMDCと腎摘の関係

- Poor risk での upfront腎摘は予後不良
- IO+TKI で病勢コントロール → **deferred cytoreductive nephrectomy** を検討

---

## 6️⃣ 臨床フロー

```mermaid
flowchart TD
    A[転移RCC] --> B[IMDC評価]
    B --> C{Risk}
    C -->|Fav/Int| D[IO+TKI or IO+IO]
    C -->|Poor| E[IO+TKI]
```

---

## 🔗 関連ノート
- [[腎細胞癌]]
- [[泌尿器科ノート/03_治療/進行腎細胞癌_治療アルゴリズム]]
- [[IO_TKIレジメン]]
- [[泌尿器科ノート/03_治療/腎摘除術]]

---

## 📚 参考
- IMDC Heng et al.
- EAU RCC Guidelines
- NCCN Kidney Cancer
