# Checkpoint: Trace It

### @explicitHints true

```python-template
# Trace the code in each step
```

## Checkpoint @showdialog

On the AP exam you trace loops by hand. A good trick: make a small table with a column for each variable and write the new value each time through the loop. **Write your prediction on paper first**, then run the code.

## Trace 1

What does the screen show?

```python
total = 0
for i in range(4):
    total = total + i
game.splash(str(total))
```

~hint Show the answer

**6**. i is 0, 1, 2, 3, so 0 + 1 + 2 + 3 = 6. Remember ``range(4)`` stops before 4.

hint~

## Trace 2

What does the screen show?

```python
n = 20
steps = 0
while n > 1:
    n = n / 2
    steps = steps + 1
game.splash("Steps: " + str(steps))
```

~hint Show the answer

n goes 20, 10, 5, 2.5, 1.25, 0.625. That is **Steps: 5**. Make a table: n and steps after each pass.

hint~

## Trace 3: off by one

This code should add up the numbers 1 to 5, but it shows 10. Fix it.

```python
total = 0
for k in range(1, 5):
    total = total + k
game.splash(str(total))
```

~hint Show the answer

``range(1, 5)`` stops at 4. Use ``range(1, 6)`` and it shows **15**.

hint~

## Exit ticket @showdialog

In the code editor, type your three predictions as comments, like ``# Trace 1: 6``. You will screenshot them in the next step.

## Screenshot your code @showdialog

**Checkpoint:** Take a screenshot that shows your finished code **and** the game running, then turn it in the way your teacher asks.

- Windows: press ``Windows + Shift + S``
- Chromebook: press ``Ctrl + Shift + Show windows``
- Mac: press ``Cmd + Shift + 4``

Then click **Done** to unlock your certificate.
