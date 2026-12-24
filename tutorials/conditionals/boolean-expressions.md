# Boolean Expressions

### @explicitHints true

```python-template
# Your code goes here
```

## True or False? @showdialog

A **Boolean expression** evaluates to ``True`` or ``False``. You can show one on screen with ``str()``. Predict each answer before you run it.

## Relational operators

```python
game.splash("5 > 3 is " + str(5 > 3))
game.splash("4 == 5 is " + str(4 == 5))
game.splash("7 != 7 is " + str(7 != 7))
game.splash("2 <= 2 is " + str(2 <= 2))
```

~hint Show the answer

**True**, **False**, **False**, **True**.

hint~

## Logical operators

```python
a = True
b = False
game.splash("a and b: " + str(a and b))
game.splash("a or b: " + str(a or b))
game.splash("not a: " + str(not a))
```

~hint Show the answer

**False**, **True**, **False**. ``and`` needs both True. ``or`` needs only one. ``not`` flips.

hint~

## Mixed expression

Work out the value by hand, then run it. Evaluate the parts inside first.

```python
x = 6
y = 10
result = (x > 5 and y < 8) or not (x == 6)
game.splash("result: " + str(result))
```

~hint Show the answer

``x > 5`` is True, ``y < 8`` is False, so the ``and`` part is False. ``x == 6`` is True, so ``not`` makes it False. False or False is **False**.

hint~

## Remainders and divisibility

``%`` gives the remainder. A Boolean expression can test divisibility.

```python
n = 12
game.splash("Divisible by 4? " + str(n % 4 == 0))
game.splash("Divisible by 5? " + str(n % 5 == 0))
```

~hint Show the answer

**True** then **False**. 12 % 4 is 0, and 12 % 5 is 2.

hint~

## Done @showdialog

You evaluated relational and logical expressions. Next is the checkpoint, with more tracing.
