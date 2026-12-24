# And, Or, Not

### @explicitHints true

```python-template
# Your code goes here
```

## Combine conditions @showdialog

Logical operators build a bigger Boolean expression from smaller ones:

- ``and``: both sides must be ``True``
- ``or``: at least one side must be ``True``
- ``not``: flips ``True`` and ``False``

## Use and

A ride needs a rider who is tall enough **and** old enough.

```python
height = game.ask_for_number("Height in inches?")
age = game.ask_for_number("Age?")
if height >= 48 and age >= 8:
    game.splash("You can ride!")
else:
    game.splash("Sorry, not today.")
```

~hint Show the answer

Height 50 and age 6 shows **Sorry, not today.** Both parts must be ``True`` for ``and``.

hint~

## Use or

You get a discount if you are a student **or** a senior.

```python
age = game.ask_for_number("Age?")
if age < 18 or age >= 65:
    game.splash("Discount!")
else:
    game.splash("Full price")
```

~hint Show the answer

Age 70 shows **Discount!**. Age 30 shows **Full price**. Only one side has to be ``True``.

hint~

## Use not

``not`` flips a Boolean. Complete the code so it shows "Open" when ``closed`` is ``False``.

```python
closed = False
if not closed:
    game.splash("Open")
```

~hint Show the answer

``not closed`` is ``True`` when ``closed`` is ``False``, so it shows **Open**.

hint~

## Done @showdialog

You used ``and``, ``or`` and ``not``. These match AP Pseudocode ``AND``, ``OR`` and ``NOT``.
