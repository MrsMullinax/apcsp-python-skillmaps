# Make a List

### @explicitHints true

```python-template
# Your code goes here
```

## Lists @showdialog

A **list** stores many values under one name. Each value has an **index** (its position).

**AP exam alert:** On the AP exam, lists start at index **1**. In Python, lists start at index **0**.

## Make a list of scores

Create a list named ``high_scores`` that holds four numbers.

```python
high_scores = [40, 75, 12, 90]
```

## How long is it?

``len()`` gives the number of items in a list. Show it with ``||game:splash||``.

```python
high_scores = [40, 75, 12, 90]
game.splash("Items: " + str(len(high_scores)))
```

## Get one item

Use square brackets to get one item. ``high_scores[0]`` is the **first** item in Python.

```python
high_scores = [40, 75, 12, 90]
game.splash("Items: " + str(len(high_scores)))
game.splash("First: " + str(high_scores[0]))
```

~hint AP pseudocode vs Python

On the AP exam you would write ``high_scores[1]`` to get 40. In Python it is ``high_scores[0]``.

hint~

## Add and change items

``append`` adds an item to the **end** of a list. You can also replace an item by assigning to its index.

```python
high_scores = [40, 75, 12, 90]
high_scores.append(63)
high_scores[2] = 100
game.splash("Items: " + str(len(high_scores)))
game.splash("Third: " + str(high_scores[2]))
```

~hint Show the answer

The list is now ``[40, 75, 100, 90, 63]``. It has 5 items, and the third item (index 2) is 100.

hint~

## Done @showdialog

You made a list, measured it, read an item, and changed it. Next you will **traverse** the list with a loop.
