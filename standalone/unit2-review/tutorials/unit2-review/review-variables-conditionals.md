# Review: Variables and Conditionals

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

Write each answer on paper before you run the code.

## Question 1

Predict what the screen shows, then run it.

```python
a = 4
b = a + 2
a = 10
game.splash(str(a) + " " + str(b))
```

~hint Show the answer

**10 6**. ``b`` was set when ``a`` was 4.

hint~

## Question 2

Predict what the screen shows, then run it.

```python
x = 7
if x % 2 == 0:
    game.splash("even")
elif x > 5:
    game.splash("big odd")
else:
    game.splash("small odd")
```

~hint Show the answer

**big odd**. 7 is not even, and 7 > 5.

hint~

## Question 3

Predict what the screen shows, then run it.

```python
a = True
b = False
if (a or b) and not b:
    game.splash("A")
else:
    game.splash("B")
```

~hint Show the answer

**A**. ``a or b`` is True, ``not b`` is True.

hint~

## Question 4

Predict what the screen shows, then run it.

```python
n = 3
n = n * n - 1
if n > 7 and n < 9:
    game.splash(str(n))
else:
    game.splash("no")
```

~hint Show the answer

**8**. 3*3-1 = 8, and 8 is between 7 and 9.

hint~

## Your turn: Write your own

Write **two** trace questions like these for a partner: one with a variable that changes and one with an ``if``/``elif``/``else``. Write the answer on a separate paper, then trade and solve each other's.

~hint Show the answer

A good question has an answer you can check by running the code.

hint~

## Done @showdialog

Next, functions.

