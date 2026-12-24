# Remove and Read

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

Use an **index** to read an item: ``items[0]`` is the first. You can take items out of a list too.

## Read by index

```python
colors = ["red", "green", "blue"]
game.splash(colors[0])
game.splash(colors[2])
game.splash(str(len(colors)))
```

~hint Show the answer

**red**, **blue**, **3**. The last index is ``len(colors) - 1``.

hint~

## Remove the last item

```python
colors = ["red", "green", "blue"]
colors.pop()
game.splash(str(colors))
```

~hint Show the answer

**[red, green]**. ``pop()`` removes the last item.

hint~

## Remove by position

Remove the item at index 1 with ``remove_at``.

```python
colors = ["red", "green", "blue"]
colors.remove_at(1)
game.splash(str(colors))
```

~hint Show the answer

**[red, blue]**. In AP Pseudocode this is ``REMOVE(colors, 2)`` because AP lists start at **1**.

hint~

## Done @showdialog

You read items and removed them.

