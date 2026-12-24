# Bonus: To-Do List

### @explicitHints true

```python-template
# Your code goes here
```

## Optional bonus @showdialog

Not required. Use buttons to add and remove tasks.

## Build it

```python
tasks = ["homework"]

def on_a_pressed():
    tasks.append("task " + str(len(tasks) + 1))
    game.splash("Tasks: " + str(len(tasks)))
controller.A.on_event(ControllerButtonEvent.PRESSED, on_a_pressed)

def on_b_pressed():
    if len(tasks) > 0:
        tasks.pop()
    game.splash("Tasks: " + str(len(tasks)))
controller.B.on_event(ControllerButtonEvent.PRESSED, on_b_pressed)
```

~hint Show the answer

A adds a task, B removes the last one. The ``if`` stops B from removing from an empty list.

hint~

