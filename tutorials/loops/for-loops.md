# For Loops

### @explicitHints true

```python-template
# Your code goes here
```

## Repeat code @showdialog

**Iteration** means repeating code. A ``for`` loop repeats a set number of times. ``range(5)`` gives 0, 1, 2, 3, 4.

## Repeat 3 times

```python
for i in range(3):
    game.splash("Hello!")
```

~hint Show the answer

**Hello!** shows three times. ``i`` counts 0, 1, 2.

hint~

## Use the loop variable

```python
for count in range(1, 4):
    game.splash("Count: " + str(count))
```

~hint Show the answer

**Count: 1**, **Count: 2**, **Count: 3**. ``range(1, 4)`` starts at 1 and stops **before** 4.

hint~

## Add things up

Keep a running total in a variable outside the loop.

```python
total = 0
for num in range(1, 6):
    total = total + num
game.splash("Sum: " + str(total))
```

~hint Show the answer

**Sum: 15**. 1 + 2 + 3 + 4 + 5 = 15.

hint~

## Done @showdialog

You used ``range`` and kept a running total. Next: ``while`` loops.
