# Run-time Errors

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

A **run-time error** happens while the program is running, such as a bad index or mixing types.

Standard Python stops and shows an error. MakeCode is more forgiving. It often keeps going and shows something strange, such as **undefined**, **Infinity**, or a blank message. Watch for those clues.

## Mixing types

Standard Python stops here, because you can only join a string with another string. MakeCode joins them anyway. Rewrite the line so it works in both.

```python
score = 12
game.splash("Score: " + score)
```

~hint Show the answer

Convert it: ``"Score: " + str(score)``.

hint~

## Index out of range

Run it. The last message is blank, because there is no item at index 3. Fix the error.

```python
items = ["a", "b", "c"]
for i in range(4):
    game.splash(items[i])
```

~hint Show the answer

Use ``range(len(items))`` so the loop only visits real indexes.

hint~

## A crash you can see

This one stops MakeCode too. ``len`` needs a real item, and index 5 does not exist. Run it, read the error, then fix it.

```python
names = ["Ava", "Ben"]
game.splash("Letters: " + str(len(names[5])))
```

~hint Show the answer

Use an index that exists, such as ``names[1]``.

hint~

## Dividing by zero

Standard Python stops when you divide by zero. MakeCode shows **NaN**, which means "not a number". Fix the program so an empty list is safe.

```python
scores: List[number] = []
total = 0
for s in scores:
    total += s
game.splash(str(total / len(scores)))
```

~hint Show the answer

Check the length first: ``if len(scores) > 0:`` before dividing.

hint~

## Your turn: Break it, then fix it

Write a program that goes wrong when the player types 0. Then fix it with an ``if``.

~hint Show the answer

Dividing by the number the player typed is a common example. Check ``if number != 0:`` first.

hint~

## Done @showdialog

Next, learn a routine that finds any kind of bug.

