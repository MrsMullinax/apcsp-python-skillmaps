# With a List

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

A **list** is a **data abstraction**: one name for a whole collection. A loop can then work on any amount of data.

## One list

```python
scores = [80, 92, 75, 88, 64]
total = 0
for s in scores:
    total += s
game.splash("Average: " + str(total / len(scores)))
```

~hint Show the answer

**Average: 79.8**. Same answer as before.

hint~

## Add a sixth score

Add ``95`` to the list. How many other lines had to change?

~hint Show the answer

**None.** The loop and ``len(scores)`` adjust on their own.

hint~

## Add many scores

```python
scores = [80, 92, 75, 88, 64]
for extra in range(10):
    scores.append(randint(50, 100))
total = 0
for s in scores:
    total += s
game.splash("Scores: " + str(len(scores)) + ", Avg: " + str(total / len(scores)))
```

~hint Show the answer

The program now handles 15 scores with the same code. That is the power of a list.

hint~

## Done @showdialog

A list plus a loop manages complexity.

