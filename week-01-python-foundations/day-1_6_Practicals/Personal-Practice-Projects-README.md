# Personal Practice Projects

Two small projects I built on my own to test what I'd learned in Python so far. Nobody set these as homework. I wanted to find out whether I could use lists, strings, conditionals, loops and modules on real-looking data without a guided exercise telling me what to do next.

Everything is in one notebook, [`Personal practice projects.ipynb`](./Personal%20practice%20projects.ipynb). The data files are in the `datasets` folder.

<!-- HOOK: In one line, say what the two projects are and what you were proving to yourself. -->

## Why I built these

<!-- WHY: Why did you choose projects instead of more exercises? What did you want to find out? -->
Exercises tell you which tool to use. Real data doesn't. I wanted to practise the harder part: looking at a messy file and deciding for myself how to read it, clean it and make sense of it. So I picked two CSV files of different sizes and different levels of mess, and treated each one like a small job.

## What I wanted to practise

<!-- SKILLS: Tick off what you actually used. Delete anything you didn't. -->
- Lists, tuples, sets and dictionaries, and picking the right one for the job
- Strings: `strip()`, `lower()`, `upper()`, `split()` and f-strings
- Conditionals (`if` / `elif` / `else`)
- Loops
- Functions
- Modules: `csv`, `collections.Counter` and `os`
- Reading files and handling the data inside them

---

## Project 1: Customer sign-up data

### The data

A small file of 16 made-up customers with 7 columns: first name, last name, phone number, email address, city, state and registration date. It's tidy, which made it a good place to start.

### What I did

<!-- PROJECT 1 STEPS: Walk through in your own words, in the order you did things. -->
1. **Loaded the file** with `csv.DictReader` so each row became a dictionary I could read by column name, then checked the row count (16) and the columns (7).
2. **Cleaned each row** by stripping stray spaces, joining first and last name into a full name, and pulling the domain out of each email address by splitting on `@`.
3. **Found the unique values** by using sets. There are 12 different states and 15 different email domains.
4. **Counted customers per state** with `Counter`, then used `if` / `elif` / `else` to label each state: High (3 or more customers), medium (2) or low (1).
5. **Grouped customers by state** into a dictionary of lists, so every state holds the names of the people who live there.
6. **Counted email domains** to find the most common one.

```python
# the cleaning step, turning each row into a (full name, domain) pair
cleaned_data = []
for row in rows:
    full_name = row['First Name'].strip() + ' ' + row['Last Name'].strip()
    domain = row['Email Address'].strip().split('@')[1]
    cleaned_data.append((full_name, domain))
```

### What I found

<!-- FINDINGS: Add anything else that stood out to you. -->
- Texas has the most customers (4), so it's the only state labelled High.
- California has 2 (medium), and the other 10 states have 1 each (low).
- `mail.com` is the most common email domain, with 2 customers. Every other domain appears once.

### Things that tripped me up

<!-- MISTAKES: Be honest. Employers like reading this part. -->
- **An f-string only fills in what's inside the curly braces.** I wrote `State_count` as plain text inside one, so it printed the words instead of the number. Keep the variables inside the braces and the label outside them.
- **Indentation changes what a line does.** I put a `print(len(count))` inside a loop by accident, so it printed 12 over and over instead of once.
- **`.lower()` before comparing.** I made email addresses lowercase before pulling out the domain, so `Gmail.com` and `gmail.com` can't count as two different domains.

---

## Project 2: Bank transactions

### The data

A year of bank transactions: **456 rows** from 1 January to 30 December 2025, with 6 columns (transaction ID, date, description, amount, type and category). There are 9 categories: Rent, Utilities, Entertainment, Shopping, Eating Out, Groceries, Transport, Health and Income. Every month has one rent payment and one salary credit, and everything else is everyday spending.

### The mess in it

Unlike Project 1, this file isn't clean. Out of 456 rows, 12 have problems:

| Problem | Rows | Example |
|---|---|---|
| Amount is blank | 3 | `TX100009` |
| Amount says `N/A` | 3 | `TX100247` |
| Comma used as the decimal point | 2 | `"-208,93"` |
| Impossible date | 2 | `2025-13-45` |
| Category is blank | 2 | `TX100050` |

Any one of these would crash a calculation or quietly give the wrong total, so they're the real test of the project.

### What I did

<!-- PROJECT 2 STEPS: Describe what you actually did with this file. The list below is only a guide. -->
1. **Loaded the file** with `csv.reader`, used `next()` to take the header row out, and confirmed I had all 456 rows.
2. **Looked at the first row** to check the columns lined up the way I expected.

<!-- ADD YOUR OWN STEPS HERE, for example:
3. How you handled the blank and N/A amounts
4. How you fixed the comma decimals
5. What you did with the bad dates
6. How you totalled spending by category or month
-->

### What I found

<!-- FINDINGS: Add your results. Examples: biggest spending category, busiest month, largest single purchase. -->

---

## What I learned

<!-- TAKEAWAYS: Two or three sentences on how your thinking about code changed. -->
- Real data is messier than exercise data, and most of the work is deciding what to do about the mess.
- Choosing the right container matters. Sets gave me unique values for free, and `Counter` did in one line what would have taken a loop.
- Small details like indentation, `.strip()` and where a variable goes in an f-string decide whether code works.
- Printing the output after every step is the fastest way to catch a mistake early.

## Tools used

- Python 3
- Jupyter Notebook
- The built-in `csv`, `collections` and `os` modules

## Project layout

```
week-01-python-foundations/
├── Personal practice projects.ipynb
└── datasets/
    ├── sample_cleaned_data_20.csv
    └── bank_transactions.csv
```

## How to run it

```bash
git clone <your-repo-url>
cd week-01-python-foundations
jupyter notebook "Personal practice projects.ipynb"
```

The notebook reads the CSVs from the `datasets` folder, so keep that folder next to it.

## What's next

<!-- NEXT: What do you want to try with these files? -->
- Clean all 12 problem rows in the bank file and keep a note of what I changed
- Total spending by category and by month
- Turn the repeated steps into reusable functions
