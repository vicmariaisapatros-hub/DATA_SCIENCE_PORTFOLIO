 # Day 05: Python Lists

<!-- ONE-LINE HOOK: Say in one sentence what this day was about and what you can now do. -->
Day 5 of my Python journey was all about lists: how to make them, change them, slice them, and pull useful numbers out of them. I worked through every exercise in the challenge, and this page is my record of how it went.

The code is in [`DAY_05_CHALLENGE.ipynb`](./DAY_05_CHALLENGE.ipynb).

## Why lists matter

<!-- WHY IT MATTERS: Why does a data person need lists? Think about where you will use them later. -->
Almost every real dataset starts life as a list of something: transactions, ages, country names, prices. If I can't comfortably add to, search, sort and slice a list, I can't clean data later. So this day is the groundwork for everything that follows.

## What I practised

<!-- SKILLS: Bullet the main things you learned. Use your own words, not the exercise wording. -->
- Creating lists, including an empty one
- Finding the length and picking items by position (first, middle, last)
- Lists that hold mixed types (text, whole numbers and decimals together)
- Changing items, then adding with `append()` and `insert()`
- Removing with `remove()`, `clear()` and `del`
- Sorting and reversing
- Slicing out the start, the end and the middle
- Joining two lists and copying a list
- Checking if something is in a list with `in`
- Finding the min, max, median, mean and range of a list of numbers
- Unpacking a list into separate variables

## The exercises

### Level 1: list basics (27 tasks)

<!-- LEVEL 1: Describe what you did. Mention the lists you used (foods, mixed data, IT companies, front end / back end). -->
I started with a list of foods and a list of IT companies, and used them for most of the tasks. The same list kept changing as I went: I swapped one name for another, appended a new entry, inserted one in the middle, and later removed items from the front, the middle and the back until the list was empty.

I also joined two lists (`front_end` and `back_end`) into one `full_stack` list, then extended it with Python and SQL.

### Level 2: working with numbers and bigger lists

<!-- LEVEL 2: Describe the ages task and the countries task in your own words. -->
**Ages.** I took a list of student ages and worked out the min, max, median, average and range, then compared how far the min and max sit from the average using `abs()`.

**Countries.** I used the full list of countries to:

- find the middle country
- split the list into two halves (with the extra country going to the first half when the total is odd)
- unpack a list of seven countries so the first three are separate variables and the rest land in a `scandic_countries` list

```python
dev_countries = ['China', 'Russia', 'USA', 'Finland', 'Sweden', 'Norway', 'Denmark']
first, second, third, *scandic_countries = dev_countries
```

## A bit of code I'm proud of

<!-- PROUD MOMENT: Pick one snippet that took you a while to get right and say why. -->
Finding the middle of a list without hard-coding a number, so it works for any list length:

```python
middle_country = countries[len(countries) // 2]
```

## Things that tripped me up

<!-- MISTAKES: Be honest here. This is the part employers like reading most. -->
- **`sort()` returns `None`.** I printed `it_companies.sort()` and got `None`. The method sorts the list in place and gives nothing back, so I had to print the list on the next line.
- **`//` throws away decimals.** I used `sum(ages) // len(ages)` for the average and got a whole number. For these ages the true mean is 22.8, and `//` gave me 22. Using `/` or `statistics.mean()` gives the right answer.
- **Don't name a variable `range`.** I did it by accident, which hides Python's built-in `range()` for the rest of the notebook. Something like `age_range` is safer.
- **Hard-coded positions are fragile.** Writing `foods[6]` for the last item works until the list changes. `foods[-1]` always works.

## What I learned

<!-- TAKEAWAYS: Two or three sentences on what changed in how you think about code. -->
Lists change in place, which is powerful but easy to forget. Half my bugs came from not noticing that a method had already modified the list. I now check what a method returns before I print it, and I try to write code that still works if the data changes.

## Tools used

- Python 3
- Jupyter Notebook
- The built-in `statistics` module

## How to run it

```bash
git clone <your-repo-url>
cd week-01-python-foundations/day-05-lists
jupyter notebook DAY_05_CHALLENGE.ipynb
```

## Credit

<!-- CREDIT: Name where the exercises came from. -->
The exercises come from the 30 Days of Python challenge by Asabeneh. The solutions and notes are my own.

## What's next

<!-- NEXT: What day or topic comes next, and what do you want to try to do better? -->
Next up is Day 6, tuples. I want to compare them with lists and see when it makes sense to pick one over the other.

## Navigation

[Back to Week 1](../) | [Day 4](../day-04) | [Day 6](../day-06)

