# 06 — Cleaning Messy Data

Data Analyst Beginner Series by Gauri
Lesson 6 of my learning path

**Try this lesson live:** <a href="https://bagulgauri1818-max.github.[STRIPPED 68 bytes]">Open Interactive Cleaning Page</a>

See messy data. Click clean. Watch it become usable.
No installation needed.

---

## In simple words

**Cleaning means fixing mistakes in data before using it.**

If data is dirty, the answer will be wrong.
Even if the formula is correct.

Garbage in, garbage out.

---

## 5 common problems in messy data

### 1. Extra spaces and different capital letters

    " Phone"
    "phone"
    "PHONE"

The computer thinks these are 3 different things.
A human knows it is one thing: Phone.

Fix: Remove extra spaces. Make all names the same style.
This is called **trim** and **proper case**.

### 2. Duplicate rows

    Phone | 5
    Phone | 5

The same row two times. The total will become wrong.
Phone will look like 10 hours, not 5.

Fix: Keep one, remove the duplicate.

### 3. Missing values

    Study |
    Family | 2

One box is empty. Total and average will be wrong.

Fix: Do not guess silently.
Mark it, ask, or write 0 only if it truly means zero.
Missing is information. It means data was not recorded.

### 4. Wrong format

    5 hours
    five
    5

All mean 5, but the computer can add only the number 5.
Text cannot be added.

Fix: Make all values the same format. Only numbers in the number column.

### 5. Impossible values

    Sleep | 30

One day has 24 hours. Sleep cannot be 30.
This is a typing mistake or a wrong entry.

Fix: Check the range. Ask: is this value possible?
If not, flag it. Do not use it in the insight.

---

## Cleaning checklist

Before any insight, ask these 5 questions:

1. Are names in the same style? Any extra spaces?
2. Is there any duplicate row?
3. Is any box empty?
4. Are all numbers in the same format?
5. Is there any impossible value?

If all 5 are clean, then start the analysis.

---

## Before and after

Messy data:

| Thing | Hours |
|---|---|
| Sleep | 7 |
| Phone | 5 hours |
| phone | 5 |
| Study |  |
| Family | 2 |
| Alone | 1 |
| Other | five |
| Sleep | 30 |

Clean data:

| Thing | Hours |
|---|---:|
| Sleep | 7 |
| Phone | 5 |
| Study | Missing |
| Family | 2 |
| Alone | 1 |
| Other | 5 |

Now the total and insight can be trusted.
Study is marked missing, not hidden.

---

## Try it yourself

Open the live page:

1. Count how many problems you can find in the messy table
2. Click the clean buttons one by one
3. Watch the table change after every fix
4. At the end, read the clean insight

Write your answer:

Total problems I found: _______

---

## What I learned

- Cleaning is not small work. It is the main work.
- The computer is strict. "Phone" and " phone" are different for it.
- Duplicate and impossible values make the total wrong.
- Do not hide a missing value. Mark it clearly.
- Without clean data, we cannot trust the insight.

## What was difficult

At first I thought data always comes clean, like my table.
Then I understood: my table was clean because I made it.
Real data comes from people, forms and typing.
People make mistakes. So data has mistakes.

---

## Next lesson

**07 — SQL Basics: Asking Questions to Data**

The Excel table was small. The Python list was small.
When data becomes big, we ask questions with SQL.

---

*Learn With Gauri — Beginner today, better tomorrow.*
