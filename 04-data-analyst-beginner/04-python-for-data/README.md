# 04 — Python for Data

Data Analyst Beginner Series by Gauri
Lesson 4 of my learning path

**Try this lesson live:** [Open Interactive Python Page](https://bagulgauri1818-max.github.io/learn-with-gauri/04-data-analyst-beginner/04-python-for-data/)

Change the hours. Click Run. See the Python answer.
No installation needed.

---

## In simple words

**Python is a language to give instructions to the computer.**

In Excel, we used buttons and formulas.
In Python, we write the same thing in words.

Excel formula:

    =SUM(B2:B7)

Python:

    print(sum(hours))

The work is the same. The style is different.

---

## Our data in Python

In Excel, data was in a table.
In Python, data can live in a **list**.

A list means many values in one place, inside square brackets:

    hours = [7, 5, 4, 2, 1, 5]

Meaning: Sleep 7, Phone 5, Study 4, Family 2, Alone 1, Other 5.

Names also in a list:

    things = ["Sleep", "Phone", "Study", "Family", "Alone", "Other"]

Words in Python need quotes. Numbers do not.

---

## 6 Python commands every beginner should know

### 1. print() — Show the answer

    print("Hello Data")

Output: Hello Data

If you do not print, the computer calculates but does not show.

### 2. sum() — Total, like Excel SUM

    hours = [7, 5, 4, 2, 1, 5]
    print(sum(hours))

Output: 24

### 3. max() — Highest, like Excel MAX

    print(max(hours))

Output: 7

### 4. min() — Lowest, like Excel MIN

    print(min(hours))

Output: 1

### 5. len() — How many values, like Excel COUNT

    print(len(hours))

Output: 6

len means length. How long is the list?

### 6. Average — total divided by count

    print(sum(hours) / len(hours))

Output: 4.0

Meaning: Total 24, values 6, average 4.

---

## Excel vs Python — same work

| Work | Excel | Python |
|---|---|---|
| Total | =SUM(B2:B7) | sum(hours) |
| Highest | =MAX(B2:B7) | max(hours) |
| Lowest | =MIN(B2:B7) | min(hours) |
| How many | =COUNT(B2:B7) | len(hours) |
| Average | =AVERAGE(B2:B7) | sum(hours) / len(hours) |
| Show answer | Shows in cell | print(...) |

If you understood Lesson 2, you already understand half of Lesson 4.

---

## Percentage in Python

Phone is the second value. In Python, counting starts from **0**, not 1.

    things = ["Sleep", "Phone", "Study", "Family", "Alone", "Other"]
    hours = [7, 5, 4, 2, 1, 5]

    print(things[1])
    print(hours[1])

Output: Phone, then 5.

Phone percentage:

    print(hours[1] / sum(hours) * 100)

Output: 20.833333333333336

Same insight as Excel: almost **21% of the day** went to the phone.

---

## Try it yourself

Open the live page:

1. Change phone hours to 9
2. Click **Run Python**
3. See total, highest value and phone percentage change
4. Write one insight:

My insight: ___________________________

---

## What I learned

- Python is instructions in simple English-like words.
- A list means many values in one place.
- print() shows the answer.
- sum, max, min and len do the same work as Excel formulas.
- Python counting starts from 0. First item is [0], second is [1].

## What was difficult

At first, Python looked like big coding.
Then I saw: I already know the logic from Excel.
Only the writing style is new. The logic is the same.

---

## Next lesson

**05 — First Mini Project: My Day in Data**

---

*Learn With Gauri — Beginner today, better tomorrow.*
