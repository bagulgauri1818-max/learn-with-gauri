# 02 — Excel Basics

> Data Analyst Beginner Series by Gauri
> Lesson 2 of my learning path

---

## In simple words

**Excel is a table where computer does calculation for us.**

In Lesson 1, we made table by hand.
In Excel, same table becomes smart.
Change one number, answer changes automatically.

That is why data analysts use Excel first.

---

## Our same example

One ordinary day:

| Thing | Hours |
|---|---:|
| Sleep | 7 |
| Phone | 5 |
| Study / Work | 4 |
| Family time | 2 |
| Alone time | 1 |
| Other | 5 |

Total should be 24 hours.
Because one day has only 24 hours.

---

## Try it in Excel / Google Sheets

Open Excel, or Google Sheets (free).

Type this:

|   | A | B |
|---|---|---:|
| 1 | Thing | Hours |
| 2 | Sleep | 7 |
| 3 | Phone | 5 |
| 4 | Study | 4 |
| 5 | Family | 2 |
| 6 | Alone | 1 |
| 7 | Other | 5 |

Now we will ask Excel 3 questions.

---

## 3 formulas every beginner should know

Formula always starts with `=`

### 1. SUM — Total kitna hai?

Click cell `B8`, type:

```text
=SUM(B2:B7)
