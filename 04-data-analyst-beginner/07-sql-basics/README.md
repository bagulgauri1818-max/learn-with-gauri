# 07 — SQL Basics: Asking Questions to Data

Data Analyst Beginner Series by Gauri
Lesson 7 of my learning path

**Try this lesson live:** <a href="https://bagulgauri1818-max.github.io/learn-with-gauri/04-data-analyst-beginner/07-sql-basics/">Open Interactive SQL Page</a>

Click a question. See the SQL. Watch the result table change.
No installation needed.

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

Table name: my_day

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

## Question 1: Show me everything

    SELECT * FROM my_day;

- SELECT means: show me
- * means: all columns
- FROM my_day means: from this table

Result: all 7 rows.

## Question 2: Show me only two columns

    SELECT thing, hours FROM my_day;

Result: only thing and hours. Type column will not show.
We ask only what we need. Nothing extra.

## Question 3: Show me only big values

    SELECT thing, hours
    FROM my_day
    WHERE hours > 4;

- WHERE means: only those rows where this is true

Result:

| thing | hours |
|---|---:|
| Sleep | 7 |
| Phone | 5 |
| Other | 5 |
| Work | 6 |

Study, Family and Alone are removed. Their hours are not more than 4.
This is called **filtering**. Same as Excel filter, but with words.

## Question 4: Show me in order, big to small

    SELECT thing, hours
    FROM my_day
    ORDER BY hours DESC;

- ORDER BY means: arrange in order
- DESC means: big to small
- ASC means: small to big

Result:

| thing | hours |
|---|---:|
| Sleep | 7 |
| Work | 6 |
| Phone | 5 |
| Other | 5 |
| Study | 3 |
| Family | 2 |
| Alone | 1 |

Now the insight is clear in one look:
Sleep is biggest. Alone time is smallest.

## Question 5: Show me only Work type

    SELECT thing, hours
    FROM my_day
    WHERE type = 'Work';

WHERE can also check words, not only numbers.
Words come in single quotes.

Result:

| thing | hours |
|---|---:|
| Study | 3 |
| Work | 6 |

## Question 6: Count and total

    SELECT COUNT(*), SUM(hours) FROM my_day;

Result: Count is 7 rows. Total hours is 29.
Wait, one day is 24 hours.
29 means my example data has a mistake.
Good catch. This is why Lesson 6 cleaning was important.

SQL answers fast. But clean data is still our job.

---

## SQL vs Excel vs Python

| Work | Excel | Python | SQL |
|---|---|---|---|
| Total | SUM | sum() | SUM() |
| Biggest | MAX | max() | MAX() |
| Filter | Filter button | if condition | WHERE |
| Order | Sort button | sorted() | ORDER BY |

Same logic. Only language changes.
If you understood Excel, SQL is not new. It is the same thinking.

---

## Remember these 5 words

1. **SELECT** — what to show
2. **FROM** — from which table
3. **WHERE** — only which rows
4. **ORDER BY** — in which order
5. **COUNT / SUM** — count rows, add numbers

With these 5 words, a beginner can ask most daily questions.

---

## Try it yourself

Open the live page and click all 6 questions.
Then write the SQL for these, without looking:

1. Show thing and type from my_day.
2. Show only rows where type is Rest.
3. Show thing and hours, small to big order.

---

## What I learned

- SQL is not maths. It is asking questions in fixed words.
- SELECT, FROM, WHERE, ORDER BY — only 4 main words to start.
- WHERE is filtering. ORDER BY is sorting.
- Same logic as Excel and Python. Only language is new.
- SQL is fast, but wrong data still gives wrong answer.

## What was difficult

At first SQL looked like a coding language for big companies.
Then I understood: it is only asking questions.
If I can ask the question in simple English,
I can write it in SQL.

---

## Next lesson

**08 — Coming next**

---

*Learn With Gauri — Beginner today, better tomorrow.*
