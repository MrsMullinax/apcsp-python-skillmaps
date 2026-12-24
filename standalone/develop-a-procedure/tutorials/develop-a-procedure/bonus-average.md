# Bonus: Average of a List

### @explicitHints true

```python-template
# Your code goes here
```

## Optional bonus @showdialog

Not required. Write ``average(nums)`` that returns the average of a list of numbers, then test it with two lists.

## Write it

```python
def average(nums: List[number]):
    total = 0
    for n in nums:
        total += n
    return total / len(nums)

game.splash(str(average([2, 4, 6])))
game.splash(str(average([10, 20])))
```

~hint Show the answer

**4** then **15**.

hint~

