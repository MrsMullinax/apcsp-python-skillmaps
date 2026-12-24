# Functions Using Functions

### @explicitHints true

```python-template
# Your code goes here
```

## Build bigger programs @showdialog

Big programs are built from small functions. One function can **call** another, and a function can use a built-in library such as ``randint``. Each function does one job, which makes code easier to read and debug.

## Small helpers

``square`` does one job. ``sum_of_squares`` calls it twice.

```python
def square(n: number):
    return n * n

def sum_of_squares(a: number, b: number):
    return square(a) + square(b)

game.splash("Result: " + str(sum_of_squares(3, 4)))
```

~hint Show the answer

**Result: 25**. 9 + 16 = 25.

hint~

## A library function

``randint(low, high)`` returns a random whole number from ``low`` to ``high``, including both. Wrap it in your own function.

```python
def roll_die():
    return randint(1, 6)

first = roll_die()
second = roll_die()
game.splash("Rolls: " + str(first) + " and " + str(second))
```

~hint Show the answer

The numbers change each run. Each is between 1 and 6. Library functions are procedures someone else wrote for you to call.

hint~

## Function with a decision

Write ``grade_message(score)`` so it returns "Pass" for 70 or more and "Retry" otherwise. Then call it twice.

```python
def grade_message(score: number):
    if score >= 70:
        return "Pass"
    return "Retry"

game.splash(grade_message(85))
game.splash(grade_message(40))
```

~hint Show the answer

**Pass** then **Retry**. Because ``return`` stops the function, the second ``return`` only runs when the ``if`` is False.

hint~

## Done @showdialog

You used functions that call functions and a library function. Next is the checkpoint.
