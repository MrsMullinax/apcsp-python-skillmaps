# Coin Flip Simulation

### @explicitHints true

```python-template
# Your code goes here
```

## Run it many times @showdialog

One flip tells you little. A simulation repeats an experiment many times and counts the results. This is the same idea as the coin flip lab in your textbook.

## Flip 10 times

```python
heads = 0
for i in range(10):
    flip = randint(1, 2)
    if flip == 1:
        heads = heads + 1
game.splash("Heads: " + str(heads) + " of 10")
```

~hint Show the answer

It will usually be near 5, but not always exactly 5. Random does not mean even.

hint~

## Save the results in a list

Store each flip, then count.

```python
results = []
for i in range(10):
    results.append(randint(1, 2))

heads = 0
for r in results:
    if r == 1:
        heads = heads + 1
game.splash("Heads: " + str(heads))
game.splash("Tails: " + str(len(results) - heads))
```

~hint Show the answer

Heads and tails always add up to 10. Tails is the list length minus the heads.

hint~

## Try more flips

Change ``range(10)`` to ``range(100)``. Predict: will heads be closer to half, or farther?

~hint Show the answer

With more flips, the **fraction** of heads gets closer to one half, even though the exact count still varies.

hint~

## Done @showdialog

You simulated an experiment with a loop, a list, and a conditional. Next is the checkpoint.
