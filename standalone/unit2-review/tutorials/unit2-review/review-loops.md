# Review: Loops

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

Make a table for each loop. Write the variable values after each pass.

## Question 1

Predict what the screen shows, then run it.

```python
t = 0
for i in range(1, 5):
    t += i
game.splash(str(t))
```

~hint Show the answer

**10**. 1+2+3+4.

hint~

## Question 2

Predict what the screen shows, then run it.

```python
n = 1
while n < 20:
    n = n * 3
game.splash(str(n))
```

~hint Show the answer

**27**. 1, 3, 9, 27.

hint~

## Question 3

Predict what the screen shows, then run it.

```python
count = 0
for v in [5, 12, 8, 20, 3]:
    if v > 7:
        count += 1
game.splash(str(count))
```

~hint Show the answer

**3**. 12, 8, and 20.

hint~

## Question 4

Predict what the screen shows, then run it.

```python
best = 0
for v in [4, 9, 2, 7]:
    if v > best:
        best = v
game.splash(str(best))
```

~hint Show the answer

**9**. This is the find-the-largest pattern.

hint~

## Your turn: Write your own

Write a loop that adds up the even numbers from 2 to 10. Predict the total, then run it. Then change the loop to use ``while`` instead of ``for``.

~hint Show the answer

``total`` ends at **30** (2 + 4 + 6 + 8 + 10).

hint~

## Done @showdialog

Next is the mixed checkpoint.

