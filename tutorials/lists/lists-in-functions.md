# Lists in Functions

### @explicitHints true

```python-template
# Your code goes here
```

## A reusable tool @showdialog

A **function** can take a whole list as a **parameter**. Then you can reuse the same code on any list.

## Write the function

``count_above`` counts how many numbers in a list are bigger than ``limit``. It loops over the list and uses an ``if``.

```python
def count_above(nums: List[number], limit: number):
    count = 0
    for n in nums:
        if n > limit:
            count = count + 1
    return count
```

## Call it

Make a list and pass it to the function. Show the result.

```python
def count_above(nums: List[number], limit: number):
    count = 0
    for n in nums:
        if n > limit:
            count = count + 1
    return count

high_scores = [40, 75, 12, 90]
game.splash("Above 50: " + str(count_above(high_scores, 50)))
```

~hint Show the answer

75 and 90 are above 50, so it shows **2**.

hint~

## Reuse it

Call the same function with a **different** list and a different limit.

```python
def count_above(nums: List[number], limit: number):
    count = 0
    for n in nums:
        if n > limit:
            count = count + 1
    return count

high_scores = [40, 75, 12, 90]
game.splash("Above 50: " + str(count_above(high_scores, 50)))
temps = [61, 58, 72, 80, 49]
game.splash("Warm days: " + str(count_above(temps, 60)))
```

~hint Show the answer

61, 72 and 80 are above 60, so it shows **3**. Same function, different list: that is **procedural abstraction**.

hint~

## Done @showdialog

You wrote a function with a list parameter, a loop and an ``if``. That is exactly what the Create task asks you to show.

## Screenshot your code @showdialog

**Checkpoint:** Take a screenshot that shows your ``count_above`` function, the two calls, **and** the simulator showing a result. Turn it in the way your teacher asks.

- Windows: press ``Windows + Shift + S``
- Chromebook: press ``Ctrl + Shift + Show windows``
- Mac: press ``Cmd + Shift + 4``

Then click **Done** to unlock your certificate.
