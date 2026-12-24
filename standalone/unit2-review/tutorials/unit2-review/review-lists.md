# Review: Lists

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

Remember: Python indexes start at **0**. (AP Pseudocode starts at 1.)

## Question 1

Predict what the screen shows, then run it.

```python
nums = [4, 8, 12]
nums.append(16)
game.splash(str(nums[1]) + " " + str(len(nums)))
```

~hint Show the answer

**8 4**.

hint~

## Question 2

Predict what the screen shows, then run it.

```python
items = ["a", "b", "c", "d"]
items.remove_at(1)
game.splash(items[1])
```

~hint Show the answer

**c**. After removal the list is [a, c, d].

hint~

## Question 3

Predict what the screen shows, then run it.

```python
nums = [3, 6, 9]
nums.insert_at(1, 4)
game.splash(nums.join(", "))
```

~hint Show the answer

**3, 4, 6, 9**.

hint~

## Question 4

Predict what the screen shows, then run it.

```python
names = ["Ava", "Ben"]
other = names
other.append("Cy")
game.splash(str(len(names)))
```

~hint Show the answer

**3**. ``other`` is the **same** list, not a copy.

hint~

## Your turn: Write your own

Make a list of 4 numbers. Use ``append``, ``insert_at``, and ``remove_at`` once each, writing the list after every line **before** you run it.

~hint Show the answer

Compare your written lists to the real output. Where did they differ?

hint~

## Done @showdialog

Next, loops.

