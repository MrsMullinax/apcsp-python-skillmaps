# Loops with Conditionals

### @explicitHints true

```python-template
# Your code goes here
```

## Combine them @showdialog

Put an ``if`` inside a loop to check every value. This is a pattern you will use in the Create task.

## Count the evens

```python
evens = 0
for num in range(1, 11):
    if num % 2 == 0:
        evens = evens + 1
game.splash("Evens: " + str(evens))
```

~hint Show the answer

**Evens: 5** (2, 4, 6, 8, 10). ``%`` gives the remainder, so ``num % 2 == 0`` means even.

hint~

## Loop inside a function

Wrap it in a function with a parameter so you can reuse it.

```python
def count_multiples(step: number, limit: number):
    count = 0
    for num in range(1, limit + 1):
        if num % step == 0:
            count = count + 1
    return count

game.splash("Multiples of 3 up to 20: " + str(count_multiples(3, 20)))
```

~hint Show the answer

**6** (3, 6, 9, 12, 15, 18).

hint~

## Your turn

Change the last line to count multiples of 4 up to 30. Predict first.

~hint Show the answer

4, 8, 12, 16, 20, 24, 28 gives **7**. Use ``count_multiples(4, 30)``.

hint~

## Done @showdialog

You combined a loop, a conditional, and a function with a parameter. Next is the checkpoint.
