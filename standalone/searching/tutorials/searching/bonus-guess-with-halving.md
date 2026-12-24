# Bonus: Guess With Halving

### @explicitHints true

```python-template
# Your code goes here
```

## Optional bonus @showdialog

Not required. Think of a number from 1 to 100. The computer will find it by halving.

## Build it

```python
low = 1
high = 100
tries = 0
found = False
while not found:
    guess = int((low + high) / 2)
    tries += 1
    answer = game.ask_for_string("Is it " + str(guess) + "? (high/low/yes)")
    if answer == "yes":
        found = True
    elif answer == "high":
        high = guess - 1
    else:
        low = guess + 1
game.splash("Found in " + str(tries) + " tries")
```

~hint Show the answer

It never needs more than 7 guesses for numbers 1 to 100. Each guess cuts the choices in half.

hint~

