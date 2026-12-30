# 06 — Cleaning Messy Data

Data Analyst Beginner Series by Gauri
Lesson 6 of my learning path

**Try this lesson live:** [Open Interactive Cleaning Page](https://bagulgauri1818-max.github.[STRIPPED 68 bytes])

See messy data. Click clean. Watch it become usable.
No installation needed.

---

## In simple words

**Cleaning means fixing mistakes in data before using it.**

If data is dirty, answer will be wrong.
Even if formula is correct.

Garbage in, garbage out.

---

## 5 common problems in messy data

### 1. Extra spaces and different capital letters
    " Phone"
    "phone"
    "PHONE"

Computer thinks these are 3 different things.
Human knows it is one thing: Phone.

Fix: Remove extra spaces. Make all names same style.
This is called **trim** and **proper case**.

### 2. Duplicate rows
    Phone | 5
    Phone | 5

Same row two times. Total will become wrong.
Phone will look like 10 hours, not 5.

Fix: Keep one, remove duplicate.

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

All mean 5, but computer can add only number 5.
Text cannot be added.

Fix: Make all values same format. Only numbers in number column.

### 5. Impossible values
    Sleep | 30

One day has 24 hours. Sleep cannot be 30.
This is a typing mistake or wrong entry.

Fix: Check range. Ask: is this value possible?
If not, flag it. Do not use it in insight.

---

## Cleaning checklist

Before any insight, ask these 5 questions:

1. Names same style hai? Extra space to nahi?
2. Duplicate row to nahi?
3. Koi box khali to nahi?
4. Sab numbers ek hi format me hai?
5. Koi impossible value to nahi?

If all 5 are clean, then start analysis.

---

## Before and after

Messy data:

| Thing | Hours |
|---|---|
| Sleep | 7 |
|  Phone | 5 hours |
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

Now total and insight can be trusted.
Study is marked missing, not hidden.

---

## Try it yourself

Open the live page:

1. Count how many problems you can find in messy table
2. Click clean buttons one by one
3. Watch table change after every fix
4. At the end, read the clean insight

Write your answer:

Total problems I found: _______

---

## What I learned

- Cleaning is not small work. It is main work.
- Computer is strict. "Phone" and " phone" are different for it.
- Duplicate and impossible values make total wrong.
- Missing value ko chhupana nahi hai, mark karna hai.
- Clean data ke bina insight par trust nahi kar sakte.

## What was difficult

At first I thought data always comes clean, like my table.
Then I understood: my table was clean because I made it.
Real data comes from people, forms and typing.
People make mistakes. So data has mistakes.

---

## Next lesson

**07 — SQL Basics: Asking Questions to Data**

Excel table chhota tha. Python list chhoti thi.
When data becomes big, we ask questions with SQL.

---

*Learn With Gauri — Beginner today, better tomorrow.*
