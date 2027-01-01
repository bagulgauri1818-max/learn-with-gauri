# 08 — SQL Part 2: GROUP BY

Data Analyst Beginner Series by Gauri
Lesson 8 of my learning path

**Try this lesson live:** <a href="https://bagulgauri1818-max.github.io/learn-with-gauri/04-data-analyst-beginner/08-sql-group-by/">Open Interactive GROUP BY Page</a>

Click a question. See the SQL. Watch groups and totals change.
No installation needed.

---

## In simple words

**GROUP BY means: make groups, then calculate for each group.**

Lesson 7 me we asked:
Show me only Work rows.

Lesson 8 me we ask:
Work ka total kitna? Rest ka total kitna? Screen ka total kitna?

Ek-ek row nahi. Group ka total.

Think of it like this:
School me students ko class ke hisab se group karo.
Phir har class me kitne students hai, count karo.
Data me bhi wahi: type ke hisab se group, phir total.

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

Dhyan do: Rest do baar hai, Sleep aur Alone.
Work do baar hai, Study aur Work.
GROUP BY inko ek group me jod dega.

---

## Question 1: Total hours by type

    SELECT type, SUM(hours)
    FROM my_day
    GROUP BY type;

- GROUP BY type means: type ke hisab se group banao
- SUM(hours) means: har group ke hours jodo

Result:

| type | total hours |
|---|---:|
| Rest | 8 |
| Screen | 5 |
| Work | 9 |
| People | 2 |
| Other | 5 |

7 rows gayi, 5 groups aye.
Insight: Work sabse zyada hai, 9 hours. Rest dusra hai, 8 hours.

## Question 2: How many things in each type?

    SELECT type, COUNT(*)
    FROM my_day
    GROUP BY type;

- COUNT(*) means: har group me kitni rows hai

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

- AVG means: average, har group ka

Result:

| type | average hours |
|---|---:|
| Rest | 4 |
| Screen | 5 |
| Work | 4.5 |
| People | 2 |
| Other | 5 |

Work total zyada hai, lekin average Screen aur Other ka zyada hai.
Total aur average alag story batate hai. Dono dekhna chahiye.

## Question 4: Groups in order, big total first

    SELECT type, SUM(hours) AS total
    FROM my_day
    GROUP BY type
    ORDER BY total DESC;

- AS total means: SUM(hours) ko naya naam do, total
- ORDER BY total DESC means: bade total se chhote tak

Result:

| type | total |
|---|---:|
| Work | 9 |
| Rest | 8 |
| Screen | 5 |
| Other | 5 |
| People | 2 |

Ab ranking clear hai ek look me.

## Question 5: Only big groups, total more than 5

    SELECT type, SUM(hours) AS total
    FROM my_day
    GROUP BY type
    HAVING SUM(hours) > 5;

- HAVING means: group banne ke baad filter karo
- WHERE row ko filter karta hai, group banne se pehle
- HAVING group ko filter karta hai, group banne ke baad

Result:

| type | total |
|---|---:|
| Rest | 8 |
| Work | 9 |

Screen aur Other ka total 5 hai, 5 se zyada nahi, isliye bahar.

---

## WHERE vs HAVING, confusion khatam

| Word | Kab kaam karta hai | Example |
|---|---|---|
| WHERE | Group banne se pehle, ek-ek row par | WHERE hours > 4 |
| HAVING | Group banne ke baad, group ke total par | HAVING SUM(hours) > 5 |

Yaad rakhne ka tareeka:
WHERE = pehle chhano, phir group karo.
HAVING = pehle group karo, phir chhano.

---

## SQL order yaad rakho

Har query is order me likhi jati hai:

1. SELECT — kya dikhana hai
2. FROM — kis table se
3. WHERE — kaunsi rows, group se pehle
4. GROUP BY — kis hisab se group
5. HAVING — kaunse groups, group ke baad
6. ORDER BY — kis order me

Order galat, to query galat. Ye 6 line yaad kar lo.

---

## Try it yourself

Open the live page and click all 5 questions.
Then answer without looking:

1. Rest ka total 8 kaise aya? Kaunsi do rows judi?
2. WHERE aur HAVING me kya farak hai, apne words me?
3. Agar type ki jagah thing par GROUP BY kare to kya hoga?

---

## What I learned

- GROUP BY group banata hai, phir har group par calculation hoti hai.
- SUM, COUNT, AVG group ke saath use hote hai.
- AS se result column ko saaf naam milta hai.
- WHERE row filter hai, HAVING group filter hai.
- Query ka order fixed hai: SELECT, FROM, WHERE, GROUP BY, HAVING, ORDER BY.

## What was difficult

At first GROUP BY samajh nahi aya, rows gayab kyu ho gayi.
Then I understood: rows gayab nahi hui, woh group me jud gayi.
7 rows se 5 groups bane, kyunki Rest aur Work do-do baar the.

---

## Next lesson

**09 — Coming next**

---

*Learn With Gauri — Beginner today, better tomorrow.*
