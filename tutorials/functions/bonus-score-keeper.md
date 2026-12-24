# Bonus: Score Keeper

### @explicitHints true

```python-template
info.set_score(0)
# Your code goes here
```

## Optional bonus @showdialog

Not required. Use functions in a tiny game. Each press of **A** gives points, and a function decides how many.

## Points function

```python
info.set_score(0)

def points_for(streak: number):
    if streak >= 3:
        return 10
    return 1

streak = 0

def on_a_pressed():
    global streak
    streak += 1
    info.change_score_by(points_for(streak))
controller.A.on_event(ControllerButtonEvent.PRESSED, on_a_pressed)
```

~hint Show the answer

The first two presses give 1 point each. From the third press on, each press gives 10. ``points_for`` is your own procedure. ``on_a_pressed`` is an event handler, which does not count for the Create task.

hint~

## Make it yours @showdialog

Reset ``streak`` to 0 when the player presses **B**, or change the bonus points.
