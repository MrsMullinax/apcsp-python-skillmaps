# Run-time Errors

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

A **run-time error** happens while the program is running, such as a bad index or mixing types.

## Mixing types

Fix the error. You can only join a string with another string.

```python
score = 12
game.splash("Score: " + score)
```

~hint Show the answer

Convert it: ``"Score: " + str(score)``.

hint~

## Index out of range

Fix the error.

```python
items = ["a", "b", "c"]
for i in range(4):
    game.splash(items[i])
```

~hint Show the answer

Use ``range(len(items))`` so the loop only visits real indexes.

hint~

## Dividing by zero

Fix the error so an empty list does not crash.

```python
scores = []
total = 0
for s in scores:
    total += s
game.splash(str(total / len(scores)))
```

~hint Show the answer

Check the length first: ``if len(scores) > 0:`` before dividing.

hint~

## Your turn: Break it, then fix it

Write a program that crashes when the player types 0. Then fix it with an ``if``.

~hint Show the answer

Dividing by the number the player typed is a common example. Check ``if number != 0:`` first.

hint~

## Done @showdialog

Next, learn a routine that finds any kind of bug.

