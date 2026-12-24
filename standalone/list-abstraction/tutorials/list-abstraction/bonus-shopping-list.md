# Bonus: Shopping List

### @explicitHints true

```python-template
# Your code goes here
```

## Optional bonus @showdialog

Not required. Let the player add items until they type ``done``.

## Build it

```python
items = []
item = game.ask_for_string("Add an item (or done)")
while item != "done":
    items.append(item)
    item = game.ask_for_string("Add an item (or done)")
game.splash("You have " + str(len(items)) + " items")
```

~hint Show the answer

The list grows only as big as the player needs. No new variables are needed.

hint~

