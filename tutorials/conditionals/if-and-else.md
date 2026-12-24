# If and Else

### @explicitHints true

```python-template
# Your code goes here
```

## Make a decision @showdialog

A **conditional** lets a program choose. It runs a block of code only when a condition is ``True``. A condition is a **Boolean expression**: it is either ``True`` or ``False``.

## Compare two numbers

Ask for a score and check it with ``>=``. Notice the ``:`` and the indent.

```python
score = game.ask_for_number("Your quiz score?")
if score >= 70:
    game.splash("You passed!")
```

~hint Show the answer

Type 85 and you see **You passed!**. Type 50 and nothing is shown, because the condition is ``False``.

hint~

## Add an else

``else`` runs when the condition is ``False``.

```python
score = game.ask_for_number("Your quiz score?")
if score >= 70:
    game.splash("You passed!")
else:
    game.splash("Try again!")
```

~hint Show the answer

Exactly one of the two messages always shows. In AP Pseudocode this is ``IF (score ≥ 70) { ... } ELSE { ... }``.

hint~

## Equal or not equal

``=`` stores a value. ``==`` **asks** if two values are equal. ``!=`` asks if they are different.

```python
answer = game.ask_for_number("What is 6 x 7?")
if answer == 42:
    game.splash("Correct!")
else:
    game.splash("Not quite.")
```

~hint Show the answer

Writing ``if answer = 42:`` is an error. A single ``=`` is assignment. In AP Pseudocode, equal is ``=`` and not equal is ``≠``.

hint~

## Done @showdialog

You used ``if``, ``else``, and the relational operators ``==``, ``!=``, ``<``, ``>``, ``<=``, ``>=``.

**Optional challenge:** change the passing score to 60, or ask for a number and say whether it is even (hint: ``% 2 == 0``).
