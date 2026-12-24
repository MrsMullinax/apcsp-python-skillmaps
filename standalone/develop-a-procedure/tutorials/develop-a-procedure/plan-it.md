# Plan It

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

Good programmers plan first. Describe the procedure in three parts: **input** (parameters), **process** (what it does), and **output** (what it returns or shows).

## A plan

Here is a plan for a procedure that counts how many scores are passing.

- **Input:** a list ``scores`` and a number ``cutoff``
- **Process:** loop through the scores, and if a score is at least the cutoff, add 1 to a counter
- **Output:** return the counter

What will ``count_passing([50, 80, 90], 70)`` return?

~hint Show the answer

**2**. Only 80 and 90 are at least 70.

hint~

## Plan a test table

A **test table** lists inputs and the answers you expect, **before** you run the code.

| Call | Expected |
|---|---|
| ``count_passing([50, 80, 90], 70)`` | 2 |
| ``count_passing([], 70)`` | ? |
| ``count_passing([70], 70)`` | ? |

Fill in the two blanks.

~hint Show the answer

An empty list gives **0**. A score equal to the cutoff counts, so the last one is **1**.

hint~

## Your own plan

On paper, write the input, process, and output for a procedure ``count_vowels(word)`` that counts vowels in a string.

~hint Show the answer

Input: a string ``word``. Process: loop through each letter and add 1 if it is a, e, i, o, or u. Output: return the count.

hint~

## Your turn: Plan your own

Plan a procedure ``total_price(prices, tax)``. Write the input, process, output, and three test rows.

~hint Show the answer

Input: a list of prices and a tax number. Process: loop adding prices, then multiply by tax. Output: return the total.

hint~

## Done @showdialog

A plan with input, process, output, and a test table makes coding much easier.

