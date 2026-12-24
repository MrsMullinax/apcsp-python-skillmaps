# Call a Function

### @explicitHints true

```python-template
# Your code goes here
```

## Why functions @showdialog

A **function** (also called a **procedure**) is a named block of code you can run again and again. You **define** it once with ``def``, then **call** it by name.

## Define and call

The code inside ``def`` does not run until you call it. Notice the indent.

```python
def say_hello():
    game.splash("Hello!")

say_hello()
```

~hint Show the answer

The screen shows **Hello!** once. The ``def`` line only defines the function. The last line calls it.

hint~

## Call it twice

Calling a function again reuses the same code. This is **procedural abstraction**.

```python
def say_hello():
    game.splash("Hello!")
    game.splash("Welcome to AP CSP.")

say_hello()
say_hello()
```

~hint Show the answer

Both messages show, then both show again: four splashes in total. You wrote the code once and ran it twice.

hint~

## Order matters

Define a function **before** you call it. Try moving the call above the ``def`` and run it.

```python
def say_hello():
    game.splash("Hello!")

say_hello()
```

~hint Show the answer

If the call comes before the ``def``, the program does not know the name yet and you get an error. Define first, then call.

hint~

## Done @showdialog

You defined a function with ``def`` and called it more than once. Next: parameters.
