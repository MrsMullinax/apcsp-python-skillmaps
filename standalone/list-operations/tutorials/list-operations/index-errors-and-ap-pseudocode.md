# Index Errors and AP Pseudocode

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

The most common list mistake is using an index that does not exist. And **AP Pseudocode starts at 1**, but **Python starts at 0**.

## An index error

What goes wrong? **Do not run it yet.** Predict first.

Then run it. MakeCode does not always stop for a bad index, so watch what the screen shows.

```python
letters = ["a", "b", "c"]
game.splash(letters[3])
```

~hint Show the answer

The list has indexes 0, 1, 2. Index 3 does not exist. Standard Python and AP Pseudocode stop with an error. MakeCode keeps going and shows a blank message. Fix: use ``letters[2]`` or ``letters[len(letters) - 1]``.

hint~

## Translate the index

The AP exam asks: what is ``list[1]`` for ``list ← [10, 20, 30]``? And in Python, what is ``list[1]``?

~hint Show the answer

In AP Pseudocode ``list[1]`` is **10**. In Python ``list[1]`` is **20**. Always check which language a question uses.

hint~

## Safe reading

Fix the code so it never reads an item from an empty list. Standard Python would crash here. MakeCode shows **undefined**.

```python
stuff: List[number] = []
game.splash(str(stuff[0]))
```

~hint Show the answer

```python
stuff: List[number] = []
if len(stuff) > 0:
    game.splash(str(stuff[0]))
else:
    game.splash("Empty list")
```

hint~

## Your turn: Translate it

Write three Python list lines and rewrite each in AP Pseudocode (remember the first index is 1 there). Swap with a partner and check.

~hint Show the answer

Python ``nums[0]`` is AP ``nums[1]``. Python ``nums.append(5)`` is AP ``APPEND(nums, 5)``.

hint~

## Done @showdialog

Next is the checkpoint.

