# Random Numbers

### @explicitHints true

```python-template
# Your code goes here
```

## Chance in code @showdialog

A **simulation** uses random values to model something real. ``randint(low, high)`` returns a random whole number from ``low`` to ``high``, including both.

## Roll one die

Run it several times. The answer should change.

```python
roll = randint(1, 6)
game.splash("You rolled " + str(roll))
```

~hint Show the answer

You get a whole number from 1 to 6. In AP Pseudocode this is ``RANDOM(1, 6)``.

hint~

## Random choice

Use a random number to pick a list item.

```python
colors = ["red", "green", "blue"]
pick = randint(0, len(colors) - 1)
game.splash("Pick: " + colors[pick])
```

~hint Show the answer

The last valid index is ``len(colors) - 1`` because lists start at 0. Using ``randint(0, len(colors))`` would sometimes crash.

hint~

## A chance event

There is a 30 percent chance of rain. Roll 1 to 10 and treat 1 to 3 as rain.

```python
chance = randint(1, 10)
if chance <= 3:
    game.splash("Rain")
else:
    game.splash("Sunny")
```

~hint Show the answer

Three of the ten numbers mean rain, so the chance is 30 percent. Results vary each run.

hint~

## Done @showdialog

You used random values to make results that change each run.
