# Bonus: Countdown Launch

### @explicitHints true

```python-template
# Your code goes here
```

## Optional bonus @showdialog

Not required. Build a rocket countdown with a loop.

## Count down

```python
for t in range(10, 0, -1):
    game.splash(str(t))
game.splash("Liftoff!")
```

~hint Show the answer

``range(10, 0, -1)`` counts down from 10 to 1 (the last number, 0, is not included).

hint~

## Skip some numbers

Only show even numbers while counting down.

```python
for t in range(10, 0, -1):
    if t % 2 == 0:
        game.splash(str(t))
game.splash("Liftoff!")
```

## Make it yours @showdialog

Count down from 20 by 5s, or make the countdown a function that takes the starting number.
