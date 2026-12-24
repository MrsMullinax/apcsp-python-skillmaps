# Parameters

### @explicitHints true

```python-template
# Your code goes here
```

## Give a function input @showdialog

A **parameter** is a variable in the ``def`` line. It lets the same function work with different values. The value you pass when you call it is the **argument**.

## One parameter

``name`` is the parameter. ``"Ava"`` and ``"Sam"`` are arguments.

```python
def greet(name: str):
    game.splash("Hello, " + name + "!")

greet("Ava")
greet("Sam")
```

~hint Show the answer

It shows **Hello, Ava!** then **Hello, Sam!**. Same function, different argument.

hint~

## Two parameters

Arguments are matched to parameters in order.

```python
def show_total(price: number, quantity: number):
    game.splash("Total: " + str(price * quantity))

show_total(3, 4)
show_total(10, 2)
```

~hint Show the answer

**Total: 12** then **Total: 20**. ``price`` gets the first argument and ``quantity`` gets the second.

hint~

## Parameters and conditionals

Put an ``if`` inside a function. Predict what each call shows.

```python
def check_age(age: number):
    if age >= 18:
        game.splash("Adult")
    else:
        game.splash("Minor")

check_age(17)
check_age(30)
```

~hint Show the answer

**Minor**, then **Adult**.

hint~

## Done @showdialog

You wrote functions with one and two parameters. A parameter is required in the Create task, so practice this one.
