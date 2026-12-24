# While Loops

### @explicitHints true

```python-template
# Your code goes here
```

## Repeat until @showdialog

A ``while`` loop repeats **as long as** its condition is ``True``. Use it when you don't know how many times to repeat. You must change something inside the loop so the condition can become ``False``.

## Count up

```python
n = 1
while n <= 3:
    game.splash("n is " + str(n))
    n = n + 1
```

~hint Show the answer

**n is 1**, **n is 2**, **n is 3**. When ``n`` becomes 4, ``n <= 3`` is ``False`` and the loop stops.

hint~

## Keep asking

Loop until the player gives the right answer.

```python
answer = game.ask_for_number("What is 5 + 4?")
while answer != 9:
    answer = game.ask_for_number("Try again: 5 + 4?")
game.splash("Correct!")
```

~hint Show the answer

It keeps asking until you type 9. The first line asks once, then the loop repeats only if the answer is wrong.

hint~

## Beware the infinite loop

What is wrong with this loop? **Do not run it.** Read it first.

```python
x = 1
while x < 5:
    game.splash("x is " + str(x))
```

~hint Show the answer

``x`` never changes, so ``x < 5`` is always ``True`` and the loop never ends. Fix: add ``x = x + 1`` inside the loop. If you ever get stuck, close the simulator or reload the page.

hint~

## Done @showdialog

You used ``while`` and know how to stop one. Next: loops with conditionals.
