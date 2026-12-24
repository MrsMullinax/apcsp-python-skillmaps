# Elif and Nested Conditionals

### @explicitHints true

```python-template
# Your code goes here
```

## More than two choices @showdialog

Use ``elif`` (else if) to check several conditions in order. Python stops at the first one that is ``True``.

## Letter grades

```python
score = game.ask_for_number("Your score?")
if score >= 90:
    game.splash("A")
elif score >= 80:
    game.splash("B")
elif score >= 70:
    game.splash("C")
else:
    game.splash("Not yet")
```

~hint Show the answer

Score 85 shows **B**. It is not >= 90, but it is >= 80, so Python stops there and never checks the rest.

hint~

## Nested conditionals

A conditional **inside** another conditional is **nested**. The inner one only runs if the outer one is ``True``.

```python
age = game.ask_for_number("Age?")
if age >= 16:
    has_permit = game.ask_for_string("Do you have a permit? (yes/no)")
    if has_permit == "yes":
        game.splash("You can practice driving!")
    else:
        game.splash("Get a permit first.")
else:
    game.splash("Too young to drive.")
```

~hint Show the answer

Age 15 shows **Too young to drive.** without ever asking about a permit. The inner question only runs when ``age >= 16`` is ``True``.

hint~

## Done @showdialog

You used ``elif`` and nested conditionals. Next is the checkpoint.
