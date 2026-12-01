# Traverse a List

### @explicitHints true

```python-template
high_scores = [40, 75, 12, 90]
```

## Traversal @showdialog

To **traverse** a list means to visit every item, one at a time, with a loop.
Your starting code already has the ``high_scores`` list.

## Visit every item

A ``for`` loop gives you each item in turn. Show each score.

```python
high_scores = [40, 75, 12, 90]
for score in high_scores:
    game.splash(str(score))
```

## Add them up

Start a ``total`` at 0 and add each score to it inside the loop. Show the total **after** the loop.

```python
high_scores = [40, 75, 12, 90]
total = 0
for score in high_scores:
    total = total + score
game.splash("Total: " + str(total))
```

~hint Show the answer

The total is 40 + 75 + 12 + 90 = **217**. The splash is not indented, so it runs once, after the loop finishes.

hint~

## Find the best score

Add a **second** loop. Use an ``if`` inside it to keep track of the largest score so far.
Give this loop a **different** variable name (``value``).

```python
high_scores = [40, 75, 12, 90]
total = 0
for score in high_scores:
    total = total + score
game.splash("Total: " + str(total))
best = high_scores[0]
for value in high_scores:
    if value > best:
        best = value
game.splash("Best: " + str(best))
```

~hint Why a different name?

MakeCode Python does not let two loops in the main program reuse the same loop variable. If you see "only a single variable may be used to iterate a collection", rename the second loop variable.

hint~

~hint Why start best at high_scores[0]?

Starting with the first item means ``best`` is always a real score from the list. If you started at 0, a list of all negative numbers would give the wrong answer.

hint~

## Done @showdialog

You traversed a list to add it up and to find the biggest value. These two patterns show up on the AP exam all the time.
