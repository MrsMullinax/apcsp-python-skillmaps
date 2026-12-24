# Linear Search

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

A **linear (sequential) search** checks each item in order. It works on **any** list, sorted or not.

## Find a value

```python
def find(items: List[number], target: number):
    for item in items:
        if item == target:
            return True
    return False

game.splash(str(find([8, 3, 9, 4], 9)))
game.splash(str(find([8, 3, 9, 4], 5)))
```

~hint Show the answer

**True** then **False**. A ``return`` inside the loop ends the search as soon as it finds the target.

hint~

## Find the position

```python
def position(items: List[number], target: number):
    for i in range(len(items)):
        if items[i] == target:
            return i
    return -1

game.splash(str(position([8, 3, 9, 4], 9)))
game.splash(str(position([8, 3, 9, 4], 5)))
```

~hint Show the answer

**2** then **-1**. ``-1`` is a common way to say "not found".

hint~

## Count the steps

How many items does ``find`` check for target 9 in ``[8, 3, 9, 4]``? For target 5?

~hint Show the answer

For 9: **3** items (8, 3, 9). For 5: all **4**.

hint~

## Done @showdialog

Next, a faster way for sorted lists.

