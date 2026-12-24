# Change a Value

### @explicitHints true

```python-template
# Your code goes here
```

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

**Note: what does ``global clicks`` do?**

``clicks`` is created **outside** the function. A function normally works with its own **private** variables. If you wrote ``clicks = clicks + 1`` inside the function without ``global``, Python would treat ``clicks`` as a new private variable and show an error, and your real ``clicks`` would never change.

``global clicks`` tells Python: *use the ``clicks`` that already exists outside this function, and change that one.* You need it whenever a function **changes** (reassigns) a variable made outside it.

~hint Show the answer

Try it: delete the ``global clicks`` line and run the code, then press **A**. What happens?

Without ``global`` the function cannot change the outside ``clicks``, so you get an error. Put the line back to fix it. (Just **reading** an outside variable does not need ``global``.)

hint~

## Think about it @showdialog

``clicks = clicks + 1`` is **not** a math equation. Python evaluates the right side first,
using the current value, then stores the result back in ``clicks``.
