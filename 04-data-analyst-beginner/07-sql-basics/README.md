# 07 — SQL Basics: Asking Questions to Data

Data Analyst Beginner Series by Gauri
Lesson 7 of my learning path

**Try this lesson live:** Coming in the next step

---

## In simple words

**SQL is a language to ask questions to data.**

Excel table was small. Python list was small.
But real data is big. Lakhs of rows.
We cannot open it and search by eyes.

So we ask the data a question.
SQL gives the answer.

Think of it like this:
The table is a big register book.
SQL is you asking: "Show me only this page, only these names."

---

## Our example table

Table name: `my_day`

| thing | hours | type |
|---|---:|---|
| Sleep | 7 | Rest |
| Phone | 5 | Screen |
| Study | 3 | Work |
| Family | 2 | People |
| Alone | 1 | Rest |
| Other | 5 | Other |
| Work | 6 | Work |

Total rows: 7
Every row is one thing. Every column is one detail.

In SQL words:
- Table = full register
- Row = one line
- Column = one detail, like thing, hours, type

---

## 4 questions every beginner asks

### Question 1: Show me everything

```sql
SELECT * FROM my_day;
