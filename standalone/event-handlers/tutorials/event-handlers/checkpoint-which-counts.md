# Checkpoint: Which Counts?

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

For each program, decide if the **highlighted function** counts as a student-developed procedure for the Create task. Write your answers on paper first.

## Program A

```python
def on_a_pressed():
    info.change_score_by(1)
controller.A.on_event(ControllerButtonEvent.PRESSED, on_a_pressed)
```

Does ``on_a_pressed`` count?

~hint Show the answer

**No.** It is an event handler. The game calls it, and it has no parameter.

hint~

## Program B

```python
def double_score(factor: number):
    info.set_score(info.score() * factor)

info.set_score(4)
double_score(2)
game.splash(str(info.score()))
```

Does ``double_score`` count? What does it show?

~hint Show the answer

**Yes**, it counts. It is your own def with a parameter. It shows **8**.

hint~

## Program C

This one almost counts. What is missing?

```python
def celebrate():
    game.splash("You win!")

celebrate()
```

~hint Show the answer

It has no **parameter**, and it does little. College Board asks for a procedure with parameters that does real work (selection or iteration). Add a parameter and an ``if`` to make it stronger.

hint~

## Fix Program A

Write a procedure ``give_bonus(amount)`` that adds ``amount`` to the score only if it is positive. Call it from your ``on_a_pressed`` handler. Run it and press A.

~hint Show the answer

```python
def give_bonus(amount: number):
    if amount > 0:
        info.change_score_by(amount)

def on_a_pressed():
    give_bonus(2)
controller.A.on_event(ControllerButtonEvent.PRESSED, on_a_pressed)
```

hint~

## Screenshot your code @showdialog

**Checkpoint:** Take a screenshot that shows your finished code **and** the game running, then turn it in the way your teacher asks.

- Windows: press ``Windows + Shift + S``
- Chromebook: press ``Ctrl + Shift + Show windows``
- Mac: press ``Cmd + Shift + 4``

Then click **Done** to unlock your certificate.
