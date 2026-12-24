# Append and Insert

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

``append`` adds to the **end**. ``insert(index, value)`` adds at a **position** and pushes the rest over.

## Append

```python
fruits = ["apple", "banana"]
fruits.append("cherry")
game.splash(str(fruits))
```

~hint Show the answer

**[apple, banana, cherry]**. In AP Pseudocode this is ``APPEND(fruits, "cherry")``.

hint~

## Insert

```python
fruits = ["apple", "banana"]
fruits.insert(0, "kiwi")
game.splash(str(fruits))
```

~hint Show the answer

**[kiwi, apple, banana]**. Index 0 is the front. The old items slide right.

hint~

## Insert in the middle

```python
nums = [10, 20, 40]
nums.insert(2, 30)
game.splash(str(nums))
```

~hint Show the answer

**[10, 20, 30, 40]**. ``30`` goes into index 2.

hint~

## Done @showdialog

You added items with append and insert.

