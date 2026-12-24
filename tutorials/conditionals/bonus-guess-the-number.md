# Bonus: Guess the Number

### @explicitHints true

```python-template
secret = randint(1, 10)
# Your code goes here
```

## Optional bonus @showdialog

Not required. Use conditionals in a game. The computer picks a secret number from 1 to 10. You have three guesses.

## Check one guess

Ask for a guess and say if it is too high, too low, or right.

```python
secret = randint(1, 10)
guess = game.ask_for_number("Guess 1 to 10")
if guess == secret:
    game.splash("You got it!")
elif guess < secret:
    game.splash("Too low")
else:
    game.splash("Too high")
```

## Three tries

Wrap the check in a loop that runs up to three times.

```python
secret = randint(1, 10)
for attempt in range(3):
    guess = game.ask_for_number("Guess 1 to 10")
    if guess == secret:
        game.splash("You got it!")
        break
    elif guess < secret:
        game.splash("Too low")
    else:
        game.splash("Too high")
```

~hint Show the answer

``break`` leaves the loop early when the guess is right.

hint~

## Make it yours @showdialog

Show the secret number when the player runs out of tries, or change the range to 1 to 20.
