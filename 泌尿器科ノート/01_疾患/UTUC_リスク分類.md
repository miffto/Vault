---
title: UTUC リスク分類
category: 疾患
disease: UTUC
tags: [UTUC, 腎盂尿管がん, リスク分類]
guideline: [EAU, NCCN, JUA]
---

# UTUC リスク分類（Low risk / High risk）

腎盂尿管がん（UTUC）における  
**「腎温存（KSS）か、腎尿管全摘（RNU）か」を決める中枢ノード。**

---

## 1️⃣ なぜ重要か
UTUCでは、
- **Low risk → 腎温存が可能**
- **High risk → 原則RNU ± 周術期化学療法**

という **治療の分岐点**になる。

---

## 2️⃣ EAUベースのリスク分類

### 🔹 Low risk（すべて満たす）
| 項目 |
|------|
| 単発 |
| 腫瘍径 < 2 cm |
| Low-grade（細胞診 or 生検） |
| 画像で浸潤なし |
| 水腎なし |
| Variant histologyなし |

→ **KSS（腎温存手術）を検討可能**

---

### 🔹 High risk（いずれかあれば）
| 項目 |
|------|
| 腫瘍径 ≥ 2 cm |
| 多発 |
| High-grade |
| 画像で浸潤 |
| 水腎あり |
| Variant histology |
| リンパ節腫大 |

→ **RNU ± 周術期化学療法**

---

## 3️⃣ 各因子の臨床的意味

| 因子 | なぜ危険か |
|------|----------|
| High-grade | 浸潤・転移リスク高 |
| 浸潤像 | T2以上の可能性 |
| 水腎 | 尿路閉塞＝進行例が多い |
| 多発 | フィールドキャンサリゼーション |
| Variant | chemo/IO反応性が異なる |

---

## 4️⃣ 実臨床フロー

```mermaid
flowchart TD
    A[UTUC診断] --> B[CT排泄相 + 細胞診 + URS生検]
    B --> C{Low risk?}
    C -->|Yes| D[KSS]
    C -->|No| E[RNU ± NAC]
```

---

## 5️⃣ RCCとの鑑別の位置づけ
UTUCを **RCCと誤診して腎摘だけ** を行うと：
- 尿管断端再発
- 膀胱再発
- 不十分なリンパ節郭清

→ **鑑別が治療の質を決める**

🔗 [[腎腫瘍鑑別（RCC vs UTUC）]]

---

## 🔗 関連ノート
- [[腎盂尿管がん（UTUC）]]
- [[MOC_腎盂尿管がん]]
- [[UTUC_病理（WHO_ISUP）]]
- [[泌尿器科ノート/03_治療/腎尿管全摘除術（RNU）]]
- [[UTUC_周術期化学療法]]
- [[泌尿器科ノート/04_フォローアップ/UTUCフォローアップ]]

---

## 📚 参考
- EAU UTUC Guidelines
- NCCN Urothelial Carcinoma
- 日本泌尿器科学会 上部尿路癌ガイドライン
