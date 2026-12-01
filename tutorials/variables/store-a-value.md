# Store a Value

### @explicitHints true

```python-template
# Your code goes here
```

## Welcome @showdialog

A **variable** is a named place in memory that holds a value.
In this tutorial you will make variables in Python and show their values on the screen.

Keep your **Variable Notes** from class next to you.

## Make your first variable

Create a variable named ``lives`` and **assign** it the value ``3``.
In Python, ``=`` means "store the value on the right in the variable on the left."

```python
lives = 3
```

## Show the value

Use ``||game:splash||`` to show the value of ``lives`` on the screen.
Click the simulator to see it.

```python
lives = 3
game.splash("Lives: " + str(lives))
```

~hint Why str()?

``"Lives: "`` is text (a string) and ``lives`` is a number. ``str()`` turns the number into text so they can be joined.

hint~

## A second variable

Make a variable named ``player_name`` that holds your name as a string, and show it too.

```python
lives = 3
player_name = "Ada"
game.splash("Lives: " + str(lives))
game.splash("Player: " + player_name)
```

## Done @showdialog

You stored two values in two variables and displayed them.
Next you will **change** a variable while the game runs.
