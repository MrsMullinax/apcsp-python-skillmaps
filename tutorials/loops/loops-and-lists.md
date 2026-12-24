# Loops and Lists

### @explicitHints true

```python-template
# Your code goes here
```

## Loop through data @showdialog

A loop can visit every item in a list. This is a **traversal**. You can loop over the items directly, or use ``range(len(...))`` to get each index.

## Visit every item

```python
names = ["Ava", "Ben", "Cy"]
for name in names:
    game.splash("Hi, " + name)
```

~hint Show the answer

**Hi, Ava**, **Hi, Ben**, **Hi, Cy**.

hint~

## Use the index

``range(len(scores))`` gives each index. Use it when you need the position.

```python
scores = [70, 85, 92]
for idx in range(len(scores)):
    game.splash("Item " + str(idx) + ": " + str(scores[idx]))
```

~hint Show the answer

**Item 0: 70**, **Item 1: 85**, **Item 2: 92**. Lists start at index 0.

hint~

## Find the biggest

Keep a variable that remembers the best value so far.

```python
nums = [12, 45, 7, 33]
biggest = nums[0]
for value in nums:
    if value > biggest:
        biggest = value
game.splash("Biggest: " + str(biggest))
```

~hint Show the answer

**Biggest: 45**. This is the same ``findMax`` idea you trace in AP Pseudocode.

hint~

## Build a list in a loop

``append`` adds an item to the end.

```python
squares = []
for k in range(1, 5):
    squares.append(k * k)
game.splash(str(squares))
```

~hint Show the answer

**[1, 4, 9, 16]**.

hint~

## Done @showdialog

You traversed lists with loops and built a list in a loop. Next is the checkpoint.
