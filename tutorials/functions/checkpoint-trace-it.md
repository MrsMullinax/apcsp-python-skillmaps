# Checkpoint: Trace It

### @explicitHints true

```python-template
# Trace the code in each step
```

## Checkpoint @showdialog

On the AP exam you trace code by hand. For each step, **write your prediction on paper first**, then run the code to check.

## Trace 1

What does the screen show?

```python
def add(a: number, b: number):
    return a + b

game.splash(str(add(2, 3) * 2))
```

~hint Show the answer

**10**. ``add(2, 3)`` returns 5, then 5 * 2 is 10.

hint~

## Trace 2

What does the screen show?

```python
def mystery(n: number):
    if n % 2 == 0:
        return "even"
    return "odd"

game.splash(mystery(7) + " " + mystery(10))
```

~hint Show the answer

**odd even**. 7 is odd. 10 is even.

hint~

## Trace 3: find the bug

This function should return the area of a rectangle, but it does not work. Predict what goes wrong, then fix it.

```python
def area(w: number, h: number):
    w * h

game.splash("Area: " + str(area(3, 4)))
```

~hint Show the answer

The function never returns the result. Change the line to ``return w * h``. Then it shows **Area: 12**.

hint~

## Exit ticket @showdialog

In the code editor, type your three predictions as comments, like ``# Trace 1: 10``. You will screenshot them in the next step.

## Screenshot your code @showdialog

**Checkpoint:** Take a screenshot that shows your finished code **and** the game running, then turn it in the way your teacher asks.

- Windows: press ``Windows + Shift + S``
- Chromebook: press ``Ctrl + Shift + Show windows``
- Mac: press ``Cmd + Shift + 4``

Then click **Done** to unlock your certificate.
