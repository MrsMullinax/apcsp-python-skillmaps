# Write It

### @explicitHints true

```python-template
# Your code goes here
```

## Start here @showdialog

Now code the plan. A strong procedure has a **parameter**, **iteration** (a loop), and **selection** (an ``if``).

## Code count_passing

```python
def count_passing(scores: List[number], cutoff: number):
    count = 0
    for s in scores:
        if s >= cutoff:
            count += 1
    return count

game.splash("Passing: " + str(count_passing([50, 80, 90], 70)))
```

~hint Show the answer

**Passing: 2**. It matches the plan.

hint~

## Label the parts

Find each part in the code above and say its line.

1. The parameters
2. The loop
3. The ``if``
4. The return

~hint Show the answer

1. The ``def`` line, with ``scores`` and ``cutoff``. 2. The ``for`` line. 3. The ``if s >= cutoff`` line. 4. ``return count``.

hint~

## Count vowels

Write ``count_vowels(word)`` from your plan. Test it with ``"banana"``.

```python
def count_vowels(word: str):
    count = 0
    for letter in word:
        if letter == "a" or letter == "e" or letter == "i" or letter == "o" or letter == "u":
            count += 1
    return count

game.splash("Vowels: " + str(count_vowels("banana")))
```

~hint Show the answer

**Vowels: 3**. If your code is shorter, that is fine as long as it gives the same answers.

hint~

## Done @showdialog

You wrote two procedures that each have a parameter, a loop, and an if.

