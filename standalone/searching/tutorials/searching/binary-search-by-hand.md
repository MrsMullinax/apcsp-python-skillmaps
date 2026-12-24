# Binary Search by Hand

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

A **binary search** only works on a **sorted** list. Look at the middle item. If it is too big, throw away the upper half. If too small, throw away the lower half. Repeat.

## Trace it

Find **23** in ``[3, 8, 12, 15, 23, 27, 31]``.

1. Middle item is 15 (index 3). 23 is bigger, so keep the right half.
2. Right half is ``[23, 27, 31]``. Middle is 27. 23 is smaller, so keep the left part.
3. Left part is ``[23]``. Found!

How many items were looked at?

~hint Show the answer

**3** (15, 27, 23). Linear search would have taken 5.

hint~

## Try another

Find **8** in ``[3, 8, 12, 15, 23, 27, 31]`` with binary search. List the middle items you check.

~hint Show the answer

Middle 15, then middle of [3, 8, 12] is 8. Found. Items checked: **15, 8**.

hint~

## Why sorted?

Why does binary search need a sorted list?

~hint Show the answer

Throwing away half only makes sense if you know every item on one side is bigger or smaller. In an unsorted list the target could be anywhere.

hint~

## Your turn: Search a new list

Write a sorted list of 9 numbers. Pick a target. List the middle items a binary search would check, then count how many a linear search would check.

~hint Show the answer

Binary search needs at most 4 checks for 9 items.

hint~

## Done @showdialog

Next, count the steps and compare.

