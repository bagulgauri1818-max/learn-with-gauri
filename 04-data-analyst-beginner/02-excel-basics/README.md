# 02 — Excel Basics

> Data Analyst Beginner Series by Gauri
> Lesson 2 of my learning path

---

## In simple words

**Excel is a table where computer does calculation for us.**

Change one number, answer changes automatically.
That is why data analysts use Excel first.

---

## Our example table

Type this in Excel / Google Sheets:

|   | A | B |
|---|---|---:|
| 1 | Thing | Hours |
| 2 | Sleep | 7 |
| 3 | Phone | 5 |
| 4 | Study | 4 |
| 5 | Family | 2 |
| 6 | Alone | 1 |
| 7 | Other | 5 |

Total day = 24 hours.

---

## 8 formulas every beginner should know

Formula always starts with `=`

### 1. SUM — Total kitna hai?
Cell `B8` me type karo:

`=SUM(B2:B7)`

Answer: **24**

### 2. AVERAGE — Average kitna hai?
Cell `B9` me type karo:

`=AVERAGE(B2:B7)`

Answer: **4**

### 3. MAX — Sabse zyada kya hai?
Cell `B10` me type karo:

`=MAX(B2:B7)`

Answer: **7** — Sleep sabse zyada hai.

### 4. MIN — Sabse kam kya hai?
Cell `B11` me type karo:

`=MIN(B2:B7)`

Answer: **1** — Alone time sabse kam hai.

### 5. COUNT — Kitni cheezein hain?
Cell `B12` me type karo:

`=COUNT(B2:B7)`

Answer: **6** — Total 6 things hain table me.

### 6. Percentage — Phone kitne percent hai?
Phone 5 hours hai, total 24 hours.

Cell `B13` me type karo:

`=B3/B8*100`

Answer: **20.83**

Meaning: Din ka lagbhag **21% time phone** par gaya.
Ye ek strong insight hai.

### 7. IF — Condition check karo
Study phone se zyada hai kya?

Cell `B14` me type karo:

`=IF(B4>B3,"Study zyada hai","Phone zyada hai")`

Answer: **Phone zyada hai**

Meaning: Excel khud decision de raha hai.

### 8. Difference — Phone aur Study me kitna farak hai?
Cell `B15` me type karo:

`=B3-B4`

Answer: **1**

Meaning: Phone, study se **1 hour zyada** hai.

---

## Formula list — ek jagah

| No. | Formula | Kaam |
|---|---|---|
| 1 | `=SUM(B2:B7)` | Total |
| 2 | `=AVERAGE(B2:B7)` | Average |
| 3 | `=MAX(B2:B7)` | Sabse zyada |
| 4 | `=MIN(B2:B7)` | Sabse kam |
| 5 | `=COUNT(B2:B7)` | Kitni values hain |
| 6 | `=B3/B8*100` | Percentage |
| 7 | `=IF(B4>B3,"Study zyada hai","Phone zyada hai")` | Condition |
| 8 | `=B3-B4` | Difference |

Ye 8 formula yaad kar liye, to Excel ka dar khatam ho jayega.

---

## Make your first chart

1. Select table `A1:B7`
2. **Insert** menu par click karo
3. **Bar Chart** select karo

Ab chart me dikhega:
Sleep bar sabse lamba, Alone bar sabse chhota.

**Numbers ko aise dikhao, ki story turant samajh aaye.**
Yahi data analyst ka kaam hai.

---

## Try it yourself

Apne kal ke din ki table banao, phir ye 4 formula lagao:

1. `=SUM(...)` — total 24 aaya kya?
2. `=MAX(...)` — sabse zyada time kahan gaya?
3. `=MIN(...)` — sabse kam time kahan gaya?
4. Phone percentage — `=Phone/Total*100`

Phir ek insight likho:

> My insight: ___________________________

---

## What I learned

- Excel smart table hai, difficult software nahi.
- Formula `=` se start hota hai.
- `B2:B7` matlab B2 se B7 tak sab cells.
- Percentage aur IF se insight strong banta hai.
  Sirf number nahi, meaning samajh aata hai.

## What was difficult

Pehle laga formula yaad karna padega.
Phir samjha, formula naam hi uska kaam hai:
SUM matlab jodo, MAX matlab sabse bada, MIN matlab sabse chhota.

---

## Next lesson

**03 — Charts and Insights**

---

*Learn With Gauri — Beginner today, better tomorrow.*
