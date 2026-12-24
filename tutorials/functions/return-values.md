# Return Values

### @explicitHints true

```python-template
# Your code goes here
```

## Send a value back @showdialog

A function can **return** a value to the code that called it. Then you can store it in a variable or show it. After ``return`` runs, the function stops.

## Return a result

```python
def double(n: number):
    return n * 2

result = double(8)
game.splash("Double is " + str(result))
```

~hint Show the answer

**Double is 16**. The call ``double(8)`` is replaced by the returned value, 16.

hint~

## Return with an if

A function can return different values.

```python
def bigger(a: number, b: number):
    if a > b:
        return a
    else:
        return b

game.splash("Bigger: " + str(bigger(4, 9)))
game.splash("Bigger: " + str(bigger(20, 3)))
```

~hint Show the answer

**Bigger: 9** then **Bigger: 20**. Only one ``return`` runs each time.

hint~

## Show vs return

Does this function return anything? What does ``result`` hold?

```python
def show_double(n: number):
    game.splash(str(n * 2))

show_double(5)
```

~hint Show the answer

It shows 10 on screen, but it returns nothing. If you wrote ``result = show_double(5)``, ``result`` would hold no useful value. To use a value later, use ``return``.

hint~

## Done @showdialog

You used ``return`` to send a value back. Next is the checkpoint.

**Warning for the Create task:** event handlers like ``on_button_pressed`` are not your own procedures. Your procedure must be a ``def`` you write.
