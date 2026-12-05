# Python Week 1: From Small Programs to a Finance Analyser

This repo holds everything I built in my first week of Python. It starts with tiny calculators on Monday and ends with a tool that reads a real bank-statement CSV, works out where my money goes each month, flags spends that look unusual, and saves a summary to JSON.

The notebook is `Week_1_Python_Project.ipynb`. The finance analyser code lives in `Finance_lab.py`, with tests in `test_finance_lab.py`.

## The week at a glance

| Day | What I built |
|---|---|
| Mon | A fees calculator and a BMI calculator, both as functions that take user input |
| Tue | A text cleaner (strip, lowercase, remove punctuation) |
| Wed | A shopping dictionary of lists, and a word-frequency counter on transaction descriptions |
| Thu | A CSV loader that categorises transactions, handles bad rows, and has 3 pytest tests |
| Fri | The finance analyser: totals by month and category, unusual-spend flags, JSON export |

## Monday: functions and user input

Two small programs, each written as a function so the logic is separate from the `input()` calls.

- **Fees calculator**: asks for school, department and faculty fees in dollars, then returns one total.
- **BMI calculator**: asks for weight in kg and height in metres, then returns the result rounded to 2 decimals.

## Tuesday: cleaning text

Bank descriptions come in with stray spaces, quotes and punctuation. I wrote a cleaner that strips the junk characters and lowercases everything, then counted how many transactions had a usable description. All 100 rows came through.

## Wednesday: dictionaries and counting

- **Shopping dictionary**: loops over the transactions and builds a dictionary of lists, with each category as a key and every amount in that category stored under it.
- **Word-frequency counter**: uses a regular expression to split descriptions into words, then `Counter` to count them. It helped me spot which merchants show up most.

## Thursday and Friday: the finance analyser

I wanted to know where my money goes each month, so I built a tool that reads a bank-statement CSV, sorts every transaction into a category, and adds it up.

Bank statements are messy. Descriptions are shouty (`POS TRF - SPAR HYPERMARKET; Fresh Produce & Dairy.`), some rows have missing dates, and amounts sometimes aren't numbers. A big part of this project is handling that mess without the whole program falling over.

### What it does

- **Loads a CSV** of transactions (100 rows in my sample data).
- **Cleans each row**: strips stray spaces, checks the date isn't missing, and turns the amount into a number.
- **Sets bad rows aside** instead of crashing. Each one is kept with its row number and the reason it failed, so I can go back and fix it.
- **Assigns a category** by looking for keywords in the merchant name and description.
- **Totals spending by month and category**, for example September groceries versus October groceries.
- **Flags unusual spends**: any non-income transaction that is more than twice the average for its category.
- **Exports a summary** of the monthly totals and flagged spends to `summary.json`.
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

```python
from Finance_lab import load_clean_rows, export_summary

good, bad = load_clean_rows('week1_python_labs_transactions.csv')
print(f'Loaded {len(good)} good rows and {len(bad)} bad rows')

export_summary(good)   # writes summary.json
```

To run the tests:

```bash
pytest
```

### What the JSON looks like

```json
{
  "by_month_category": {
    "2026-09": { "Groceries": 160550.0, "Education": 55350.0 },
    "2026-10": { "Groceries": 61550.0 }
  },
  "unusual_spends": [
    { "transaction_id": "TXN-1002", "merchant_name": "Spar Nigeria", "amount": 39450.0 }
  ]
}
```

The numbers above are examples of the shape. Your real file will have all the months and categories from your data.

## Project files

```
Week_1_Python_Project.ipynb         # Monday to Wednesday work and experiments
Finance_lab.py                      # the finance analyser code
test_finance_lab.py                 # pytest tests
week1_python_labs_transactions.csv  # sample transaction data
summary.json                        # created when you run the export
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
- Look at your output. My unusual-spend list was wrong at first because salary was landing in `Other`, and I only noticed by reading the results.

## Still to do

- Turn it into a proper command-line tool, so I can run `python Finance_lab.py transactions.csv`
- Add more tests for the monthly totals and the unusual-spend rule

## Known limits

- Keyword matching is simple. A short keyword like `spar` could match inside an unrelated word.
- Merchants it hasn't seen before fall into `Other` until I add them.
- "Unusual" is a simple rule (more than 2x the category average), so a category with only a few transactions can give odd results.
- Only the date format `month/day/year` is supported.
