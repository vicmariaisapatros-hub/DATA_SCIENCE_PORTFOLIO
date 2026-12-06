# Day 10: Loops

<!-- HOOK: One line on what this day was about and what you can now do. -->
Day 10 was all about loops: making Python repeat work for me so I don't have to. I worked through all three levels of the challenge, from counting to 10 all the way to sorting real country data.

The code is in [`DAY_10_CHALLENGE.ipynb`](./DAY_10_CHALLENGE.ipynb).

## Why loops matter

<!-- WHY: Why does a data person need loops? Think about the bank and customer files you worked on. -->
Real data comes in hundreds or thousands of rows. I can't handle each one by hand, so I need to tell Python "do this to every row". Loops are how I do that, and almost everything I build from here (cleaning data, totalling spending, counting categories) will start with one.

## What I practised

<!-- SKILLS: Keep what you used. Delete anything you didn't. -->
- `for` loops over lists and over `range()`
- `while` loops with a counter
- `break`, `continue` and `pass`
- Nested loops (a loop inside a loop)
- Building patterns with string multiplication, like `'#' * i`
- Printing without a line break using `end=''`
- Even and odd numbers with the modulo operator `%`
- Adding numbers up as I loop
- Looping through a list of dictionaries
- Counting things in a dictionary with `.get()`
- Sorting results with `sorted()` and a `lambda`

## The exercises

### Warm-up: the loop basics

<!-- WARM-UP: What did the first cells teach you? -->
Before the exercises I tried each tool on its own. I looped through a list of numbers, used `range(11)` to count from 0 to 10, and tested `pass` as an empty placeholder. I also tried `continue`, which skips the rest of a loop's turn, and that taught me my first lesson of the day (see "Things that tripped me up").

### Level 1: patterns and counting

<!-- LEVEL 1: Describe what you built in your own words. Add what the output looked like. -->
- **Counting 0 to 10 and back down**, once with a `for` loop and once with a `while` loop, so I could see how they differ.
- **A triangle** that grows by one `#` on each line, with one `print` inside a loop.
- **A grid made with nested loops**, where the outer loop makes the rows and the inner loop makes the columns. I swapped the `#` for a phrase of my own to make it mine.
- **A "times" table** from 0 x 0 to 10 x 10, printed with an f-string.
- **Looping through a list** of tech names and printing each one.
- **Even and odd numbers**, printed with `%`.

```python
# the triangle
for i in range(1, 8):
    print('#' * i)
```

### Level 2: adding things up

<!-- LEVEL 2: Describe your approach and paste your answers. Check these totals against your output. -->
The goal was to use a loop to add up every number from 0 to 100, and then to add up the evens and the odds separately. The answers to check against are 5050 for all of them, 2550 for the evens and 2500 for the odds.

### Level 3: real data

<!-- LEVEL 3: Describe each task. Add the total number of languages from your own output. -->
This level used two real data files, a list of countries and a larger file with each country's capital, languages, population and currency.

- **Countries containing "land".** I looped through the country list and checked each name. Ten came back: New Zealand, Marshall Islands, Netherlands, Thailand, Iceland, Solomon Islands, Ireland, Switzerland, Poland and Finland.
- **Reversing a fruit list** with a loop.
- **Counting languages.** I looped through every country, then through each country's language list, and kept a running count in a dictionary. English is spoken in the most countries (91), then French (45), Arabic (25) and Spanish (24).
- **The 10 most populated countries**, sorted with a `lambda`. China is first with about 1.38 billion, then India, the United States, Indonesia and Brazil. Nigeria comes in seventh. The data is an older snapshot, so these are the figures in the file, not today's.

```python
# counting how many countries speak each language
counts = {}
for country in countries_data:
    for lang in country['languages']:
        counts[lang] = counts.get(lang, 0) + 1

top_sorted = sorted(counts.items(), key=lambda x: x[1], reverse=True)[:10]
```

## A bit of code I'm proud of

<!-- PROUD MOMENT: Pick the snippet that took you longest, and say why. -->
The language counter. It's a loop inside a loop, and the line `counts.get(lang, 0) + 1` handles two cases at once: a language I've seen before gets its count raised, and a new one starts from zero. Sorting the results with `lambda x: x[1]` then gave me the ranking in one line.

## Things that tripped me up

<!-- MISTAKES: Be honest. Employers like reading this part. -->
- **`continue` didn't skip what I expected.** I put `print(number)` before the `if number == 3: continue` check, so 3 still printed. `continue` only skips what comes after it, so the check has to come first.
- **I named a variable `list`.** In `for list in list:` I reused Python's own word `list` for the loop variable. After that, `list` no longer meant the built-in, so any later `list(...)` call would break. Better names are `item` and `tools`.
- **`range(100)` stops at 99.** My even-number loop missed 100 because the end number isn't included. To go from 0 to 100, I need `range(101)`.
- **"land" matched more than I thought.** `'land' in country` looks for the letters anywhere inside the name, so "Marshall Islands" and "Solomon Islands" counted too, because "Islands" contains "land". If I wanted whole words only, I'd need a stricter check.
- **`end=''` needs a `print()` to finish the line.** In the nested loop, I printed each item without a new line, then used an empty `print()` after the inner loop to move down to the next row.

## What I learned

<!-- TAKEAWAYS: Two or three sentences on how your thinking changed. -->
A loop is only as good as its start and end points, and most of my mistakes were off by one or in the wrong order. I now run a loop on a small piece of data first and check the output before trusting it on the whole file. I also saw how much work one short loop can do on real data.

## Tools used

- Python 3
- Jupyter Notebook
- Data files: `countries.py` and `countries_data.py`

## How to run it

```bash
git clone <your-repo-url>
cd week-01-python-foundations/day-10-loops
jupyter notebook DAY_10_CHALLENGE.ipynb
```

Keep the two country data files in the same folder as the notebook.

## Credit

<!-- CREDIT: Name where the exercises came from. -->
The exercises come from the 30 Days of Python challenge by Asabeneh. The solutions and notes are my own.

## What's next

<!-- NEXT: What comes next, and what do you want to do better? -->
Day 11 is functions. I want to wrap my loops in functions, so I can reuse them on other files instead of copying and pasting.

## Navigation

[Back to Week 1](../) | [Day 9](../day-09) | [Day 11](../day-11)
