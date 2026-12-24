# Your Own Procedure

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

A **procedure you write** is a ``def`` that **you** call by name. For the Create task it needs a **name**, a **parameter**, and a body that does real work.

## Define and call

```python
def add_points(amount: number):
    info.change_score_by(amount)

info.set_score(0)
add_points(10)
add_points(5)
game.splash("Score: " + str(info.score()))
```

~hint Show the answer

**Score: 15**. You called ``add_points`` twice with different arguments.

hint~

## Procedure plus handler

Handlers can **call** your procedure. That is a good design.

```python
info.set_score(0)

def add_points(amount: number):
    if amount > 0:
        info.change_score_by(amount)

def on_a_pressed():
    add_points(3)
controller.A.on_event(ControllerButtonEvent.PRESSED, on_a_pressed)
```

~hint Show the answer

``add_points`` is **your** procedure: it has a parameter and an ``if``. ``on_a_pressed`` only connects the button to it.

hint~

## Why it matters

The Create task asks for a student-developed procedure. College Board says event handlers do **not** count. Which one below would count, ``on_a_pressed`` or ``add_points``?

~hint Show the answer

``add_points``. You named it, gave it a parameter, and call it yourself. ``on_a_pressed`` is called by the game.

hint~

## Done @showdialog

You wrote and called your own procedure with a parameter.

