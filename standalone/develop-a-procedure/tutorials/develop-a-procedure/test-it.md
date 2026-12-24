# Test It

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

Run your procedure on **more than one** input. Include an **edge case** such as an empty list or a value right at the cutoff.

## Run the test table

```python
def count_passing(scores: List[number], cutoff: number):
    count = 0
    for s in scores:
        if s >= cutoff:
            count += 1
    return count

game.splash(str(count_passing([50, 80, 90], 70)))
game.splash(str(count_passing([], 70)))
game.splash(str(count_passing([70], 70)))
```

Do you get **2**, **0**, **1**?

~hint Show the answer

Yes. All three match the plan.

hint~

## Find the bug

A classmate wrote ``s > cutoff`` instead of ``s >= cutoff``. Which test from the table would catch it?

~hint Show the answer

``count_passing([70], 70)``. It would return 0 instead of 1. The edge case found the bug.

hint~

## Why more than one test

Write one sentence: why is one test not enough?

~hint Show the answer

One input may work by luck. Different inputs and edge cases show whether the procedure works in every case.

hint~

## Done @showdialog

Next is the checkpoint, where you write and test your own.

