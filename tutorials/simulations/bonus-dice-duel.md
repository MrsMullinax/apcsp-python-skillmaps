# Bonus: Dice Duel

### @explicitHints true

```python-template
# Your code goes here
```

## Optional bonus @showdialog

Not required. You and the computer each roll two dice. The higher total wins.

## Play a round

```python
def roll_two():
    return randint(1, 6) + randint(1, 6)

mine = roll_two()
theirs = roll_two()
game.splash("You: " + str(mine), "Computer: " + str(theirs))
if mine > theirs:
    game.splash("You win!")
elif mine < theirs:
    game.splash("Computer wins")
else:
    game.splash("Tie")
```

~hint Show the answer

``roll_two`` is a procedure you wrote. Totals range from 2 to 12, and 7 is the most common.

hint~

## Make it yours @showdialog

Play best of 3 with a loop, and count the wins in a variable.
