# Python Week 1: From Small Programs to a Finance Analyser

This repo holds everything I built in my first week of Python. It starts with tiny calculators on Monday and ends with a tool that reads a real bank-statement CSV and tells me where my money goes.

The notebook is `Week_1_Python_Project.ipynb`. The Thursday and Friday code lives in `Finance_lab.py`, with tests in `test_finance_lab.py`.

## The week at a glance

| Day | What I built |
|---|---|
| Mon | A fees calculator and a BMI calculator, both as functions that take user input |
| Tue | A text cleaner (strip, lowercase, remove punctuation) |
| Wed | A shopping dictionary of lists, and a word-frequency counter on transaction descriptions |
| Thu | A CSV loader that categorises transactions, handles bad rows, and has 3 pytest tests |
| Fri | The finance analyser (in progress, see below) |

## Monday: functions and user input

Two small programs, each written as a function so the logic is separate from the `input()` calls.

- **Fees calculator**: asks for school, department and faculty fees in dollars, then returns one total.
- **BMI calculator**: asks for weight in kg and height in metres, then returns the result rounded to 2 decimals.

## Tuesday: cleaning text

Bank descriptions come in with stray spaces, quotes and punctuation. I wrote a cleaner that strips the junk characters and lowercases everything, then counted how many transactions had a usable description. All 100 rows came through.

## Wednesday: dictionaries and counting

- **Shopping dictionary**: loops over the transactions and builds a dictionary of lists, with each category as a key and every amount in that category stored under it.
- **Word-frequency counter**: uses a regular expression to split descriptions into words, then `Counter` to count them. It worked well on one description (`POS: MEDPLUS PHARMACY - Multivitamins & First Aid Kit!`), and a `Counter` over the descriptions helped me spot which merchants show up most.

## Thursday and Friday: the finance analyser

I wanted to know where my money goes each month, so I built a tool that reads a bank-statement CSV, sorts every transaction into a category, and adds it up.

Bank statements are messy. Descriptions are shouty (`POS TRF - SPAR HYPERMARKET; Fresh Produce & Dairy.`), some rows have missing dates, and amounts sometimes aren't numbers. A big part of this project is handling that mess without the whole program falling over.

### What it does right now

- **Loads a CSV** of transactions (100 rows in my sample data).
- **Cleans each row**: strips stray spaces, checks the date isn't missing, and turns the amount into a number.
- **Sorts bad rows aside** instead of crashing. Each bad row is kept with its row number and the reason it failed, so I can go back and fix it.
- **Assigns a category** by looking for keywords in the merchant name and description.
- **Adds a month** to each row by reading dates like `9/1/2026`.
- **Totals spending by category**.
- **Has tests** written with pytest.

### Categories

| Category | Keywords it looks for |
|---|---|
| Groceries | shoprite, spar |
| Transport | bolt, totalenergies |
| Utilities | mtn, eedc |
| Healthcare | medplus |
| Electronics | jumia, slot |
| Education | udemy, coursera |
| Dining | chicken republic, kilimanjaro |
| Income | payroll, upwork |
| Other | anything that doesn't match |

Matching ignores capital letters, so `SHOPRITE` and `Shoprite` both land in Groceries.

### What the CSV needs

The file should have these columns (extra columns are fine):

```
transaction_id, date, transaction_type, merchant_name,
raw_description, total_amount
```

Dates should look like `9/1/2026` (month/day/year).

## How to run it

You need Python 3 and pytest.

```bash
# run the tests
pytest

# load the sample data
python Finance_lab.py
```

The loader works like this:

```python
from Finance_lab import load_clean_rows

good, bad = load_clean_rows('week1_python_labs_transactions.csv')
print(f'Loaded {len(good)} good rows and {len(bad)} bad rows')
```

## Project files

```
Week_1_Python_Project.ipynb         # Monday to Wednesday work and experiments
Finance_lab.py                      # the finance analyser code
test_finance_lab.py                 # pytest tests
week1_python_labs_transactions.csv  # sample transaction data
README.md
```

## Tests

There are three tests:

1. Known merchants get the right category, and unknown ones get `Other`.
2. A clean CSV loads with zero bad rows.
3. A CSV with a missing date and a non-numeric amount puts exactly those two rows into the bad pile.

## What I learned

- A function should do one job. My first category function was also trying to add up totals, and it only worked once I split them apart.
- Capital letters matter. A keyword match fails quietly if you forget to lowercase first.
- Tests catch things I miss by eye. Pytest found three bugs in my code before I noticed any of them.
- A notebook and a `.py` file are separate copies. Fixing one doesn't fix the other.

## Still to do

- Group totals by month as well as by category
- Flag unusual spends (for example, anything well above its category average)
- Export a summary to JSON
- Make it a proper command-line tool, so I can run `python Finance_lab.py transactions.csv`

## Known limits

- Keyword matching is simple. A short keyword like `spar` could match inside an unrelated word.
- Merchants it hasn't seen before fall into `Other` until I add them.
- Only the date format `month/day/year` is supported.
