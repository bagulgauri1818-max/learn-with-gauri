# 08 — SQL Part 2: GROUP BY

Data Analyst Beginner Series by Gauri<br>
Lesson 8 of my learning path

**Try this lesson live:** <a href="https://bagulgauri1818-max.github.io/learn-with-gauri/04-data-analyst-beginner/08-sql-group-by/">Open Interactive GROUP BY Page</a>

Click a question. See the SQL. Watch groups and totals change.<br>
No installation needed.

---

## In simple words

**GROUP BY means: make groups, then calculate for each group.**

In Lesson 7 we asked:<br>
Show me only Work rows.

In Lesson 8 we ask:<br>
What is the total of Work?<br>
What is the total of Rest?<br>
What is the total of Screen?

Not one row. The total of the group.

Think of it like this:<br>
In school, group students by class.<br>
Then count how many students are in each class.<br>
In data also: group by type, then calculate the total.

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

Notice: Rest comes two times, Sleep and Alone.<br>
Work comes two times, Study and Work.<br>
GROUP BY will join them into one group.

---

## Question 1: Total hours by type

    SELECT type, SUM(hours)
    FROM my_day
    GROUP BY type;

- GROUP BY type means: make groups by type
- SUM(hours) means: add hours in each group

Result:

| type | total hours |
|---|---:|
| Rest | 8 |
| Screen | 5 |
| Work | 9 |
| People | 2 |
| Other | 5 |

7 rows went in, 5 groups came out.<br>
Insight: Work is the biggest, 9 hours. Rest is second, 8 hours.

## Question 2: How many things in each type?

    SELECT type, COUNT(*)
    FROM my_day
    GROUP BY type;

- COUNT(*) means: how many rows are in each group

Result:

| type | count |
|---|---:|
| Rest | 2 |
| Screen | 1 |
| Work | 2 |
| People | 1 |
| Other | 1 |

## Question 3: Average hours by type

    SELECT type, AVG(hours)
    FROM my_day
    GROUP BY type;

- AVG means: average of each group

Result:

| type | average hours |
|---|---:|
| Rest | 4 |
| Screen | 5 |
| Work | 4.5 |
| People | 2 |
| Other | 5 |

Work total is biggest, but Screen and Other average is bigger.<br>
Total and average tell different stories. See both.

## Question 4: Groups in order, big total first

    SELECT type, SUM(hours) AS total
    FROM my_day
    GROUP BY type
    ORDER BY total DESC;

- AS total means: give SUM(hours) a new name, total
- ORDER BY total DESC means: big total to small total

Result:

| type | total |
|---|---:|
| Work | 9 |
| Rest | 8 |
| Screen | 5 |
| Other | 5 |
| People | 2 |

Now the ranking is clear in one look.

## Question 5: Only big groups, total more than 5

    SELECT type, SUM(hours) AS total
    FROM my_day
    GROUP BY type
    HAVING SUM(hours) > 5;

- HAVING means: filter after groups are made
- WHERE filters rows, before grouping
- HAVING filters groups, after grouping

Result:

| type | total |
|---|---:|
| Rest | 8 |
| Work | 9 |

Screen and Other total is 5, not more than 5, so they are out.

---

## WHERE vs HAVING, confusion finished

| Word | When it works | Example |
|---|---|---|
| WHERE | Before grouping, on each row | WHERE hours > 4 |
| HAVING | After grouping, on group total | HAVING SUM(hours) > 5 |

Easy way to remember:<br>
WHERE = filter first, then group.<br>
HAVING = group first, then filter.

---

## Remember the SQL order

Every query is written in this order:

1. SELECT — what to show
2. FROM — from which table
3. WHERE — which rows, before grouping
4. GROUP BY — group by what
5. HAVING — which groups, after grouping
6. ORDER BY — in which order

Wrong order, wrong query. Remember these 6 lines.

---

## Try it yourself

Open the live page and click all 5 questions.<br>
Then answer without looking:

1. How did Rest total become 8? Which two rows joined?
2. What is the difference between WHERE and HAVING, in your own words?
3. If we GROUP BY thing instead of type, what will happen?

---

## What I learned

- GROUP BY makes groups, then calculation happens on each group.
- SUM, COUNT, AVG are used with groups.
- AS gives a clean name to the result column.
- WHERE is row filter, HAVING is group filter.
- Query order is fixed: SELECT, FROM, WHERE, GROUP BY, HAVING, ORDER BY.

## What was difficult

At first I did not understand GROUP BY. Why did rows disappear?<br>
Then I understood: rows did not disappear, they joined into groups.<br>
7 rows became 5 groups, because Rest and Work came two times each.

---

## Next lesson

**09 — Coming next**

---

*Learn With Gauri — Beginner today, better tomorrow.*
