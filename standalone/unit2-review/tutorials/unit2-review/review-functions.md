# Review: Functions

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

Write each answer on paper before you run the code.

## Question 1

Predict what the screen shows, then run it.

```python
def f(n: number):
    return n + 3

game.splash(str(f(2) * f(4)))
```

~hint Show the answer

**35**. f(2)=5, f(4)=7, 5*7=35.

hint~

## Question 2

Predict what the screen shows, then run it.

```python
def check(a: number, b: number):
    if a > b:
        return "first"
    return "second"

game.splash(check(3, 9) + " " + check(9, 3))
```

~hint Show the answer

**second first**.

hint~

## Question 3

Predict what the screen shows, then run it.

```python
def triple(n: number):
    n = n * 3

x = 5
triple(x)
game.splash(str(x))
```

~hint Show the answer

**5**. Changing the parameter inside the function does not change ``x``, and nothing was returned.

hint~

## Question 4

Predict what the screen shows, then run it.

```python
def m(a: number, b: number):
    return a * 2 + b

game.splash(str(m(m(1, 2), 3)))
```

~hint Show the answer

**11**. m(1,2)=4, then m(4,3)=11.

hint~

## Your turn: Write your own

Write a function with **two parameters** and a ``return``. Call it three times with different arguments. Predict all three results, then run it.

~hint Show the answer

Example: ``def pay(rate: number, hours: number): return rate * hours``.

hint~

## Done @showdialog

Next, lists.

