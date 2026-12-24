# What Is an Event Handler?

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

An **event handler** is code that MakeCode runs **when something happens**, such as a button press. You do not call it yourself. The game calls it for you.

## Press a button

```python
def on_a_pressed():
    game.splash("You pressed A!")
controller.A.on_event(ControllerButtonEvent.PRESSED, on_a_pressed)
```

Run it, then click the simulator and press **A** (the Z key on a keyboard).

~hint Show the answer

The splash shows only when you press A. The last line **connects** the function to the event.

hint~

## Count presses

```python
presses = 0

def on_a_pressed():
    global presses
    presses += 1
    game.splash("Presses: " + str(presses))
controller.A.on_event(ControllerButtonEvent.PRESSED, on_a_pressed)
```

~hint Show the answer

The number goes up by 1 each press. ``global`` lets the function change the variable outside it.

hint~

## Other events

```python
def on_b_pressed():
    info.change_score_by(5)
controller.B.on_event(ControllerButtonEvent.PRESSED, on_b_pressed)

def on_up_pressed():
    game.splash("Score: " + str(info.score()))
controller.up.on_event(ControllerButtonEvent.PRESSED, on_up_pressed)
```

Press **B** a few times, then **up**.

~hint Show the answer

Each press of B adds 5. Up shows the score. Both functions are event handlers.

hint~

## Done @showdialog

You can spot an event handler: it is connected to an event, and the game decides when it runs.

