# Ask the Player

### @explicitHints true

```python-template
# Your code goes here
```

## Input @showdialog

Programs often get values from the user and store them in variables.

## Ask for a name

Use ``||game:ask for string||`` to ask the player for their name and store it.

```python
name = game.ask_for_string("What is your name?")
```

## Greet the player

Join (concatenate) strings with ``+`` to build a greeting.

```python
name = game.ask_for_string("What is your name?")
game.splash("Hello, " + name + "!")
```

## Ask for a number

``||game:ask for number||`` returns a number. Store it, do math with it, and show the result.

```python
name = game.ask_for_string("What is your name?")
game.splash("Hello, " + name + "!")
age = game.ask_for_number("How old are you?")
next_year = age + 1
game.splash(name + " will be " + str(next_year))
```

## Done @showdialog

You used input, string concatenation, and a variable computed from another variable.
Next is the checkpoint.
