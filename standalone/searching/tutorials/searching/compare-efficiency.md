# Compare Efficiency

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

An **algorithm's efficiency** is how its steps grow as the data grows. Let us count them.

## Count linear steps

```python
def linear_steps(items: List[number], target: number):
    steps = 0
    for item in items:
        steps += 1
        if item == target:
            return steps
    return steps

data = []
for n in range(1, 101):
    data.append(n)
game.splash("Looking for 100: " + str(linear_steps(data, 100)) + " steps")
```

~hint Show the answer

**100 steps**. The worst case checks every item.

hint~

## Binary step count

Binary search halves the list each step. Fill in the table with the most items each search might check.

| List size | Linear | Binary |
|---|---|---|
| 8 | 8 | 4 |
| 16 | 16 | ? |
| 1000 | 1000 | ? |

~hint Show the answer

16 items: **5** checks (16, 8, 4, 2, 1 items left). 1000 items: **10** checks, since 2 to the 10th power is 1024.

hint~

## Pick the better one

A list is **not sorted** and you search it once. Which is better: sort it and use binary search, or just use linear search?

~hint Show the answer

Usually just use linear search. Sorting first costs more than one linear pass. Binary search pays off when you search a sorted list **many** times.

hint~

## Your turn: Predict the steps

A sorted list has 64 items. About how many steps does binary search need at most? What about linear search?

~hint Show the answer

Binary: up to 7. Linear: up to 64.

hint~

## Done @showdialog

Next is the checkpoint.

