# Checkpoint: List Trace

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

Trace each program. After every line write what the list looks like. Predict first, then run.

## Trace 1

```python
nums = [5, 10, 15]
nums.append(20)
nums.insert_at(1, 7)
game.splash(nums.join(", "))
```

~hint Show the answer

After append: [5, 10, 15, 20]. After insert at 1: **5, 7, 10, 15, 20**.

hint~

## Trace 2

```python
nums = [5, 10, 15, 20]
nums.pop()
nums.remove_at(0)
game.splash(nums.join(", ") + " has " + str(len(nums)))
```

~hint Show the answer

After pop: [5, 10, 15]. After remove_at(0): **10, 15 has 2**.

hint~

## Trace 3

A student wants to show the last item of a list with 4 items. Which is right, ``items[4]`` or ``items[3]``?

~hint Show the answer

``items[3]``. A list with 4 items has indexes 0 to 3.

hint~

## Write one

Write code that makes the list ``[1, 2, 3]``, appends 4, removes the first item, and shows the list.

~hint Show the answer

```python
nums = [1, 2, 3]
nums.append(4)
nums.remove_at(0)
game.splash(nums.join(", "))
```

It shows **2, 3, 4**.

hint~

## Screenshot your code @showdialog

**Checkpoint:** Take a screenshot that shows your finished code **and** the game running, then turn it in the way your teacher asks.

- Windows: press ``Windows + Shift + S``
- Chromebook: press ``Ctrl + Shift + Show windows``
- Mac: press ``Cmd + Shift + 4``

Then click **Done** to unlock your certificate.
