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
x = 7
if x > 5 and x < 10:
    game.splash("A")
else:
    game.splash("B")
```

~hint Show the answer

**A**. Both 7 > 5 and 7 < 10 are True.

hint~

## Trace 2

What does the screen show? Watch the order of the checks.

```python
n = 15
if n % 3 == 0:
    game.splash("Fizz")
elif n % 5 == 0:
    game.splash("Buzz")
else:
    game.splash(str(n))
```

~hint Show the answer

**Fizz**. 15 is divisible by 3, so the first condition is True and the elif is skipped, even though 15 is also divisible by 5.

hint~

## Trace 3: find the bug

This code should show "Hot" for 90 or more, "Warm" for 70 or more, and "Cool" otherwise. Predict what it shows for 95. Then fix it.

```python
temp = 95
if temp >= 70:
    game.splash("Warm")
elif temp >= 90:
    game.splash("Hot")
else:
    game.splash("Cool")
```

~hint Show the answer

It shows **Warm**. The ``>= 70`` check runs first and is True. Fix: check ``temp >= 90`` first.

hint~

## Exit ticket @showdialog

In the code editor, type your three predictions as comments, like ``# Trace 1: A``. You will screenshot them in the next step.

## Screenshot your code @showdialog

**Checkpoint:** Take a screenshot that shows your finished code **and** the game running, then turn it in the way your teacher asks.

- Windows: press ``Windows + Shift + S``
- Chromebook: press ``Ctrl + Shift + Show windows``
- Mac: press ``Cmd + Shift + 4``

Then click **Done** to unlock your certificate.
