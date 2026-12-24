# Checkpoint: Your Procedure

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

Write ``count_big(nums, limit)`` that returns how many numbers in a list are **bigger than** ``limit``. This is practice. It is not your Create task.

## Plan on paper

Write the input, process, output, and a test table with at least three rows.

~hint Show the answer

Input: list ``nums`` and number ``limit``. Process: loop and count each number greater than ``limit``. Output: return the count. Example rows: ``([1, 5, 9], 4)`` gives 2, ``([], 4)`` gives 0, ``([4], 4)`` gives 0.

hint~

## Write it and call it twice

Put your procedure and **two different calls** in the editor. Show each result with ``game.splash``.

~hint Show the answer

```python
def count_big(nums: List[number], limit: number):
    count = 0
    for n in nums:
        if n > limit:
            count += 1
    return count

game.splash(str(count_big([1, 5, 9], 4)))
game.splash(str(count_big([4], 4)))
```

hint~

## Comment your tests

Add a comment above each call with the answer you **expected**, such as ``# expected 2``.

~hint Show the answer

The comments let you compare what you planned to what the program did.

hint~

## Screenshot your code @showdialog

**Checkpoint:** Take a screenshot that shows your finished code **and** the game running, then turn it in the way your teacher asks.

- Windows: press ``Windows + Shift + S``
- Chromebook: press ``Ctrl + Shift + Show windows``
- Mac: press ``Cmd + Shift + 4``

Then click **Done** to unlock your certificate.
