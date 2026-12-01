# Change a Value

### @explicitHints true

## Reassignment @showdialog

A variable can hold only **one** value at a time.
When you assign a new value, the old one is gone.
That is called **reassignment**.

## Start the score

Set the score to ``0`` using ``||info:set score||``.

```python
info.set_score(0)
```

## Add a point on A

When the player presses **A**, add ``1`` to the score.

```python
info.set_score(0)

def on_a_pressed():
    info.change_score_by(1)
controller.A.on_event(ControllerButtonEvent.PRESSED, on_a_pressed)
```

Press **A** in the simulator a few times.

## Your own counter

Now track clicks in your **own** variable. Make ``clicks`` equal ``0``,
then inside the function update it with ``clicks = clicks + 1``.

```python
clicks = 0
info.set_score(0)

def on_a_pressed():
    global clicks
    clicks = clicks + 1
    info.set_score(clicks)
controller.A.on_event(ControllerButtonEvent.PRESSED, on_a_pressed)
```

~hint What does global do?

``clicks`` is created outside the function. ``global clicks`` tells Python that the function should change that same variable instead of making a new one.

hint~

## Think about it @showdialog

``clicks = clicks + 1`` is **not** a math equation. Python evaluates the right side first,
using the current value, then stores the result back in ``clicks``.

```python-template
# Your code goes here
```
