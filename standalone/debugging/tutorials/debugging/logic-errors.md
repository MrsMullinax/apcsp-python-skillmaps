# Logic Errors

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

A **logic error** is the nastiest bug: the program runs, but the answer is wrong. You only find it by **testing** and checking against what you expected.

## Off by one

This should add 1 through 5 (the answer is 15). What does it show, and how do you fix it?

```python
total = 0
for i in range(1, 5):
    total += i
game.splash(str(total))
```

~hint Show the answer

It shows **10**. ``range(1, 5)`` stops at 4. Use ``range(1, 6)``.

hint~

## Wrong operator

This should show "Adult" for age 18 or more. What is wrong?

```python
age = 18
if age > 18:
    game.splash("Adult")
else:
    game.splash("Minor")
```

~hint Show the answer

It shows **Minor**. Use ``age >= 18``.

hint~

## Order of checks

This should show "Hot" for 90 and up. What is wrong?

```python
temp = 95
if temp >= 70:
    game.splash("Warm")
elif temp >= 90:
    game.splash("Hot")
```

~hint Show the answer

The first test is True for 95, so "Hot" never shows. Check the larger value first.

hint~

## Your turn: Break it, then fix it

Take the passing-score program from Conditionals and add a logic error (for example change ``>=`` to ``>``). Find an input that **shows** the bug.

~hint Show the answer

The input exactly at the cutoff (like 70) shows the difference.

hint~

## Done @showdialog

Logic errors need a test with a known answer.

