<div align="center">

## ▶️ Try This Lesson Live

### [Click Here to Open Interactive Excel Page](https://bagulgauri1818-max.github.io/learn-with-gauri/04-data-analyst-beginner/02-excel-basics/)

Change the hours. See chart and formulas change live.
No need to open code.

</div>

---

# 02 — Excel Basics

> Data Analyst Beginner Series by Gauri
> Lesson 2 of my learning path

---

## In simple words

**Excel is a table where the computer does the calculation for us.**

Change one number, and the answer changes automatically.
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

A formula always starts with `=`

### 1. SUM — What is the total?
Type in cell `B8`:

`=SUM(B2:B7)`

Answer: **24**

### 2. AVERAGE — What is the average?
Type in cell `B9`:

`=AVERAGE(B2:B7)`

Answer: **4**

### 3. MAX — What is the highest?
Type in cell `B10`:

`=MAX(B2:B7)`

Answer: **7** — Sleep is the highest.

### 4. MIN — What is the lowest?
Type in cell `B11`:

`=MIN(B2:B7)`

Answer: **1** — Alone time is the lowest.

### 5. COUNT — How many values are there?
Type in cell `B12`:

`=COUNT(B2:B7)`

Answer: **6** — There are 6 things in the table.

### 6. Percentage — How much percent is phone time?
Phone is 5 hours. Total is 24 hours.

Type in cell `B13`:

`=B3/B8*100`

Answer: **20.83**

Meaning: Almost **21% of the day** went to the phone.
This is a strong insight.

### 7. IF — Check a condition
Is study more than phone?

Type in cell `B14`:

`=IF(B4>B3,"Study is more","Phone is more")`

Answer: **Phone is more**

Meaning: Excel is giving the decision by itself.

### 8. Difference — How much more is phone than study?
Type in cell `B15`:

`=B3-B4`

Answer: **1**

Meaning: Phone is **1 hour more** than study.

---

## Formula list — in one place

| No. | Formula | What it does |
|---|---|---|
| 1 | `=SUM(B2:B7)` | Total |
| 2 | `=AVERAGE(B2:B7)` | Average |
| 3 | `=MAX(B2:B7)` | Highest value |
| 4 | `=MIN(B2:B7)` | Lowest value |
| 5 | `=COUNT(B2:B7)` | How many values |
| 6 | `=B3/B8*100` | Percentage |
| 7 | `=IF(B4>B3,"Study is more","Phone is more")` | Condition check |
| 8 | `=B3-B4` | Difference |

Learn these 8 formulas, and the fear of Excel will go away.

---

## Make your first chart

1. Select the table `A1:B7`
2. Click the **Insert** menu
3. Select **Bar Chart**

Now you can see the data.
Sleep bar is the longest. Alone bar is the shortest.

**Show numbers in a way that the story is understood immediately.**
That is the work of a data analyst.

---

## Try it yourself

Make a table for your yesterday, then use these 4 formulas:

1. `=SUM(...)` — Is the total 24?
2. `=MAX(...)` — Where did most time go?
3. `=MIN(...)` — Where did least time go?
4. Phone percentage — `=Phone/Total*100`

Then write one insight:

> My insight: ___________________________

---

## What I learned

- Excel is a smart table, not difficult software.
- A formula starts with `=`.
- `B2:B7` means all cells from B2 to B7.
- Percentage and IF make the insight strong.
  Not only the number, the meaning becomes clear.

## What was difficult

At first I thought I have to memorize formulas.
Then I understood, the formula name is its work:
SUM means add, MAX means highest, MIN means lowest.

---

## Next lesson

**03 — Charts and Insights**

---

*Learn With Gauri — Beginner today, better tomorrow.*
