# Checkpoint: Simulations

### @explicitHints true

```python-template
# Answer on paper, then check
```

## Checkpoint @showdialog

Simulations give different results each run, so on the AP exam you reason about **possible** results rather than one answer. **Write each answer on paper first.**

## Question 1

What are all the possible values of ``x``?

```python
x = randint(3, 7)
game.splash(str(x))
```

~hint Show the answer

**3, 4, 5, 6, or 7**. Both ends are included, so there are 5 possible values.

hint~

## Question 2

Which of these could the screen show: 0, 3, 6, 7?

```python
n = randint(1, 6) + 1
game.splash(str(n))
```

~hint Show the answer

**3, 6 and 7** are possible. ``n`` is 2 to 7, so 0 is impossible.

hint~

## Question 3

A student wants to simulate a spinner with 4 equal sections numbered 1 to 4. Which line is correct?

```python
spin_a = randint(1, 4)
spin_b = randint(0, 4)
spin_c = randint(1, 5)
```

~hint Show the answer

``spin_a``. ``spin_b`` can give 0 and has 5 outcomes. ``spin_c`` can give 5.

hint~

## Exit ticket @showdialog

In the code editor, run the Coin Flip Simulation with ``range(50)``, and add a comment with the number of heads you got.

## Screenshot your code @showdialog

**Checkpoint:** Take a screenshot that shows your finished code **and** the game running, then turn it in the way your teacher asks.

- Windows: press ``Windows + Shift + S``
- Chromebook: press ``Ctrl + Shift + Show windows``
- Mac: press ``Cmd + Shift + 4``

Then click **Done** to unlock your certificate.
