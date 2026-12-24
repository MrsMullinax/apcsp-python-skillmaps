# Checkpoint: Fix Five

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

Each program has **one** bug. Name the type (syntax, logic, or run-time), then fix it. Fix them all in the editor, one after another.

Programs 4 and 5 would stop standard Python. MakeCode keeps going, so look closely at the code and the screen.

## Program 1

Type this in exactly.

```text
if 5 > 3
    game.splash("Yes")
```

~hint Show the answer

Syntax: missing ``:``.

hint~

## Program 2

Type this in exactly.

```text
n = 4
if n = 4:
    game.splash("Four")
```

~hint Show the answer

Syntax: use ``==`` to compare.

hint~

## Program 3

Should show 6 (1+2+3).

```python
t = 0
for i in range(1, 3):
    t += i
game.splash(str(t))
```

~hint Show the answer

Logic (off by one): use ``range(1, 4)``.

hint~

## Program 4

```python
word = "cat"
game.splash(word[3])
```

~hint Show the answer

Run-time: index 3 does not exist, so MakeCode shows a blank message. Use ``word[2]``.

hint~

## Program 5

```python
age = 12
game.splash("Age: " + age)
```

~hint Show the answer

Run-time in standard Python: a string and a number cannot be joined. Use ``str(age)``.

hint~

## Screenshot your code @showdialog

**Checkpoint:** Take a screenshot that shows your finished code **and** the game running, then turn it in the way your teacher asks.

- Windows: press ``Windows + Shift + S``
- Chromebook: press ``Ctrl + Shift + Show windows``
- Mac: press ``Cmd + Shift + 4``

Then click **Done** to unlock your certificate.
