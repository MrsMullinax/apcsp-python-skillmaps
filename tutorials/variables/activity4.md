# Checkpoint: Trace It

### @explicitHints true

```python-template
# Trace the code in each step
```

## Checkpoint @showdialog

On the AP exam you trace code by hand. For each step, **write your prediction on paper first**,
then run the code to check.

## Trace 1

What will the screen show? Predict, then run it.

```python
a = 5
b = a
a = 10
game.splash("b is " + str(b))
```

~hint Show the answer

``b is 5``. ``b`` got a copy of the value 5. Changing ``a`` later does not change ``b``.

hint~

## Trace 2

Predict the value of ``x`` at the end.

```python
x = 2
x = x * 3
x = x - 1
game.splash("x is " + str(x))
```

~hint Show the answer

``x is 5``. 2, then 6, then 5.

hint~

## Trace 3: swap

This code tries to swap ``first`` and ``second``. Predict what it shows. Does the swap work?
Then fix it by adding a third variable named ``temp``.

```python
first = "red"
second = "blue"
first = second
second = first
game.splash(first + " " + second)
```

~hint Show the answer

It shows ``blue blue``. Once ``first = second`` runs, the old value ``"red"`` is gone.
Save it first:
``temp = first`` then ``first = second`` then ``second = temp``. Now it shows ``blue red``.

hint~

## Exit ticket @showdialog

Show your teacher your three predictions to finish the checkpoint.
